# 15 — Primer de decodificação do firmware (capacidades transferíveis)

**Data:** 2026-08-22
**IDB:** `firmwares/9U75GB/9U75GB.ELMConfig_realcal_IDA_aligned.bin.i64` (md5 `1f84d6a5c6625512bfcfc34dd933222f`)

Este documento existe para que **qualquer nova linha de investigação comece já com a
capacidade de decodificar o firmware**, em vez de redescobrir o básico. Os docs 01–12 foram
escritos sem estas ferramentas, e é por isso que várias investigações travaram em pontos que
hoje são triviais.

Ler junto: [doc 14](14-cal-table-sweep-method-and-gotchas.md) (armadilhas do método) e
[doc 13](13-fan-demand-network-0x43xxx.md) (aplicação completa).

---

## 0. Resumo em uma tela

| Capacidade | Como | Por que importa |
|---|---|---|
| Dumpar qualquer tabela de calibração | resolver `addi r3, r2, simm16` em cada callsite de `interp1d_xy` e decodificar o descritor | não precisa saber a priori a que subsistema a tabela pertence |
| Achar quem lê/escreve uma célula de RAM | **varredura crua por deslocamento de `r13`** | **XREF do IDA retorna 0 para toda a RAM** |
| Ler qualquer função de controle | reconhecer a biblioteca matemática em `0x6C3xx–0x6C7xx` | `max`, `min`, `clamp`, `lerp`, filtro, interp — 1400+ callsites |
| Provar a unidade física de uma célula | achar função que lê a célula **e** uma referência conhecida, e ver a comparação | foi assim que `0x3F8054` virou RPM em vez de "duty %" |
| Resolver um DID para célula de RAM | descritor de 16 bytes na tabela de DIDs | ver doc 11 §5 |

---

## 1. Bases e imagem correta (pré-requisito absoluto)

```text
imagem  : firmwares/9U75GB/9U75GB.ELMConfig_realcal_IDA_aligned.bin
r2 (TOC): 0x163110    -> constantes e descritores de calibração
r13 (SDA): 0x400000   -> variáveis globais em RAM
ROM     : 0x000000 - 0x200000  (segmento único; código útil até ~0x100000)
```

Conversões que aparecem em toda instrução:

```text
disp(r2)  -> 0x163110 + disp     (calibração / descritor / escalar)
disp(r13) -> 0x400000 + disp     (RAM)
```

**Não usar o IDB do PHF para ler tabelas.** 83% dos arrays de calibração ficam na faixa
`0x120000–0x1556EC`, que divergiu entre PHF e dump real (doc 14 §4). As curvas saem
plausíveis e erradas, sem sinal de erro.

---

## 2. GOTCHA FUNDAMENTAL — XREF do IDA é cego para RAM

### FATO

Teste direto neste IDB:

| Célula | `XrefsTo` do IDA | Varredura crua `r13` |
|---|---|---|
| `0x3FAED8` (`ECT_F`) | **0** | **109** |
| `0x3F8054` (rotação alvo) | **0** | **36** |
| `0x3FB0B0` (duty % da ventoinha) | **0** | **15** |
| `0x3FB0B8` (duty raw 0..31) | **0** | **3** |
| `0x3FB044` (demanda arbitrada) | **0** | **2** |

Causa: o IDB tem **um único segmento** (`ROM 0x0–0x200000`). A RAM em `0x3F8000+` não é
segmento nenhum, então o IDA não cria data xref. Todo acesso é `lfs f1, -0x5128(r13)` —
deslocamento relativo a registrador, que o IDA não resolve para endereço.

### Impacto retroativo

Qualquer afirmação em doc anterior do tipo "esta célula só é escrita por X" ou "não há outro
consumidor" que tenha sido obtida por XREF é **sem valor probatório**. A regra do projeto já
alertava para não confiar em XREF com chamada indireta; a razão real aqui é mais básica e
mais grave: **não há XREF nenhum para RAM**.

### Receita correta

Varrer instruções cruas procurando `RA == 13` e deslocamento igual ao alvo:

```python
disp = target_addr - 0x400000
for f_ea in idautils.Functions(0, 0x100000):
    f = idaapi.get_func(f_ea)
    for ea in idautils.Heads(f.start_ea, f.end_ea):
        w = struct.unpack(">I", idc.get_bytes(ea, 4))[0]
        op = (w >> 26) & 0x3F
        ra = (w >> 16) & 0x1F
        d  = w & 0xFFFF
        if d & 0x8000:
            d -= 0x10000
        if ra == 13 and d == disp and op in (48, 52, 32, 36, 34, 38, 14):
            hit(ea)   # 48 lfs, 52 stfs, 32 lwz, 36 stw, 34 lbz, 38 stb, 14 addi
```

Opcode 14 (`addi`) é obrigatório na lista: o padrão dominante é
`addi rN, r13, -disp` uma vez no prólogo, seguido de `lfs/stfs 0(rN)` no corpo. Se você
procurar só por `lfs/stfs`, **perde os acessos por ponteiro de base** — foi assim que
`sub_3F2C8` não apareceu na primeira busca por leitores de `0x3F96D4`.

Ferramenta pronta: `scripts/ida_ram_xref.py`.

---

## 3. Descritores de calibração

### 3.1 Tabela 1D — `interp1d_xy` @ `0x6C3A0`

```text
desc+0x0 : u8  n
desc+0x4 : ptr -> n pares (x, y) float BE, stride 8
```

Chamada: `f1 = interp1d_xy(desc, x)`.

Semântica provada (doc 14 §10):

- `x <= x[0]` → `y[0]`; `x >= x[n-1]` → `y[n-1]`. **Satura, não extrapola.**
- Pontos com `x` repetido são sempre pulados pela busca; **divisão por zero é impossível**.

### 3.2 Mapa 2D — `sub_6C41C` @ `0x6C41C` (wrapper) e `sub_6C478` @ `0x6C478` (núcleo)

```text
desc+0x0 : u8  nx
desc+0x1 : u8  ny
desc+0x4 : ptr -> descritor 1D do eixo X
desc+0x8 : ptr -> descritor 1D do eixo Y
desc+0xC : ptr -> nx*ny floats BE (Z), row-major
```

Chamada: `f1 = sub_6C41C(desc, x_fisico, y_fisico)`.

**Os descritores de eixo mapeiam valor físico → ÍNDICE fracionário do grid**, não valor de
saída. Confundir isso invalida qualquer leitura:

```text
axisX  x = [3, 12, 18, 20, 22, 25, 30, 38, 50]   <- valor físico
       y = [0,  1,  2,  3,  4,  5,  6,  7,  8]   <- ÍNDICE
```

`sub_6C478` é chamado **direto** em 48 lugares, além dos 212 via `sub_6C41C`. Ao varrer
mapas 2D, cobrir os dois.

### 3.3 Formas de endereçamento do descritor (diferem entre 1D e 2D)

| Forma | 1D | 2D |
|---|---|---|
| `addi r3, r2, simm16` | 423 | 4 |
| `lis rX, hi` + `addi rX, rX, lo` (absoluto) | 0 | 141 |
| `lwz r3, disp(r2)` (ponteiro no TOC) | 0 | 69 |

Um resolvedor que só entende a primeira forma acha 98% dos 1D e **quase nenhum** 2D.

### 3.4 Descritor vs escalar no mesmo espaço

`addi r3, r2, -X` + `bl interp1d_xy` → `r2-X` é **descritor**.
`lfs fN, -X(r2)` → `r2-X` é **escalar float**.

Nada no dado distingue. **A instrução define o tipo.** Ler um descritor como float dá um
número silenciosamente sem sentido (`n=5` no byte alto → `0x05000000` ≈ `3.8e-36` ≈ `0.0`).

---

## 4. Biblioteca matemática do firmware (`0x6C2D8`–`0x6C7FC`)

Reconhecer estas funções é o que transforma assembly ilegível em lógica de controle.
Todas verificadas no assembly.

| Endereço | Callsites | Assinatura | Semântica |
|---|---|---|---|
| `0x6C37C` | 18 | `(a, b)` | `a / (a + b)` — fração segura, com guarda de zero |
| `0x6C3A0` `interp1d_xy` | 431 | `(desc, x)` | tabela 1D, satura nas pontas |
| `0x6C41C` | 212 | `(desc, x, y)` | mapa 2D (wrapper) |
| `0x6C478` | 48 | `(desc, ix, iy)` | mapa 2D (núcleo, índices já normalizados) |
| `0x6C5D4` | 61 | `(velho, novo, alpha)` | `velho*(1-alpha) + novo*alpha` — blend linear; retorna `velho` se `novo` for NaN/Inf |
| `0x6C62C` | **157** | `(estado, alvo, dt, tau)` | **filtro passa-baixa de 1ª ordem**: `alpha = dt/(dt+tau)`, depois blend |
| `0x6C670` | 3 | `(val, lo, hi)` | normaliza para `0..1` entre limites |
| `0x6C6A4` | 103 | `(a, b)` | `min` float |
| `0x6C6C0` | 107 | `(a, b)` | `max` float |
| `0x6C6DC` | 114 | `(lo, val, hi)` | `clamp` float — **note a ordem: limite inferior primeiro** |
| `0x6C708` | 88 | `(a)` | `fabs` |
| `0x6C714` | 3 | `(a, b)` | `min` int com sinal |
| `0x6C730` | 16 | `(a, b)` | `max` int com sinal |
| `0x6C74C` | 41 | `(lo, val, hi)` | `clamp` int com sinal |
| `0x6C778` | 4 | `(a)` | `abs` int |
| `0x6C798` | 53 | `(a, b)` | `min` sem sinal |
| `0x6C7D0` | 6 | `(lo, val, hi)` | `clamp` sem sinal |
| `0x6C7FC` | 2 | `(a, b)` | `min` u8 |
| `0x6C2D8` | 11 | — | **DESCONHECIDO** (160 bytes) |

Notas de uso que já mudaram conclusões:

- `0x6C6DC` com `lo == hi` é o idioma de **desativar** um termo. Em `sub_43488` o integrador
  é `clamp(val, 0.0, 0.0)` → sempre zero, apesar de `Ki = 0.03` existir na calibração
  (doc 13 §5). Sem reconhecer a ordem dos argumentos, a leitura óbvia seria "integrador
  ativo com ganho 0.03" — errada.
- `0x6C62C` é o filtro mais usado do firmware. Ao ver `bl sub_6C62C`, os quatro argumentos
  são `(estado, alvo, dt, tau)` e o resultado normalmente volta para a própria célula de
  estado no `stfs` seguinte. O quarto argumento é a **constante de tempo em segundos**, um
  número de calibração diretamente legível.
- `0x6C6C0` (`max`) encadeado com `fmr f2, f1` entre chamadas é o idioma de **arbitragem
  por máximo** entre N demandas. Foi o que revelou a rede da ventoinha em `sub_435D8`.

---

## 5. Provar a unidade física de uma célula de RAM

Sem isto, qualquer número lido é ambíguo, e foi essa ambiguidade que fez o doc 11 tratar
rotação alvo como duty percentual.

### Receita

1. Varredura crua (§2) para listar todas as funções que tocam a célula alvo.
2. Fazer o mesmo para uma célula de **unidade já conhecida** (`0x3FA754` = RPM,
   `0x3FAED8` = `ECT_F`, validada em campo contra o PID `0x05`).
   **`0x3F96D4` NÃO serve como referência** — é temperatura de partida em °F, congelada por
   projeto, e não ECT em °C como este doc afirmava. Ver doc 17 §8.
3. Interseccionar: funções que leem **as duas**.
4. Ler a comparação. Uma célula que é somada a offsets calibrados e comparada contra RPM
   **está em rpm**.

### Exemplo que virou o jogo (`sub_42688`, doc 13 §2)

```text
426c0  lfs   f12, -0x4E24(r2)     ; offset calibrado
426c4  lfs   f13, -0x7FAC(r13)    ; 0x3F8054 (célula em investigação)
426c8  fadds f13, f13, f12
426cc  lfs   f11, 0(r30)          ; r30 = r13-0x58AC = 0x3FA754 = RPM
426d0  fcmpu cr0, f11, f13        ; RPM vs (célula + offset)
```

Veredito: `0x3F8054` está em rpm. Rotulá-la de "duty %" custou um documento inteiro.

### Heurística complementar: contagem de consumidores

`0x3F8054` tem **36** referências espalhadas por funções de controle de motor. Uma sombra de
diagnóstico de atuador não é consumida por 36 funções; um setpoint de rotação, sim. Contagem
de consumidores é sinal barato de "isto é grandeza de controle" vs "isto é sombra".

---

## 6. Reconhecer domínio de escala inteira (5 bits, 7 bits, etc.)

O duty da ventoinha **não** é fração `0..1` nem percentual: é contagem inteira `0..31`,
convertida para percentual só na saída.

```text
43e0c  lfs   f?, -0x4C0C(r2)    ; 100.0
43e18  lfs   f8, -0x4C08(r2)    ; 31.0
43e14  fmuls f9, f0, f9         ; raw * 100
43e1c  fdivs f9, f9, f8         ; / 31
```

### Sinais de que você está num domínio inteiro escalado

- escalares de calibração `31.0`, `63.0`, `127.0`, `255.0` usados como divisor ou clamp;
- tabelas cuja saída são inteiros exatos (`[0, 1, 4, 9, 15, 21, 28, 31]`);
- passos observados no live que são múltiplos de `100/N` (`100/31 = 3.2258 pp`).

### Por que isso importa

O operador reportou `27 → 30 → 34 → 37 → 40 %`. Interpretado como variável contínua, parece
ruído. Interpretado como contagem `0..31`, é a sequência exata `9, 10, 11, 12, 13`. A escala
é a prova.

---

## 7. Idiomas de calibração (não confundir com bug)

| Idioma | Aparência | Significado |
|---|---|---|
| Padding | último `x` repetido (109 de 308 tabelas) | eixo é array fixo; pontos efetivos < `n` |
| Tabela achatada | `y` constante (126 de 308, 41%) | feature **neutralizada** nesta calibração |
| Degrau | par de `x` a 1 unidade (`90/91`, `100/101`) | função-degrau intencional |
| Descritor duplicado | 308 descritores → 277 curvas únicas | deduplicar por descritor **superconta** |
| `clamp(v, k, k)` | `lo == hi` | termo desativado |
| `ny == 1` | mapa 2D de linha única | legítimo, não descartar |

Tabela achatada num arquivo e viva noutro é **diff de alto valor** ao comparar calibrações.

---

## 8. Ferramental pronto no repo

| Script | O que faz |
|---|---|
| `scripts/ida_cal_table_sweep.py` | varredura completa de tabelas 1D/2D → `logs/cal_tables_sweep.json` |
| `scripts/ida_ram_xref.py` | XREF real de célula de RAM por varredura crua de `r13` |
| `scripts/cal_table_classify.py` | consulta/filtra o JSON da varredura |
| `scripts/check_cal_hole.py` | valida que a imagem tem a cal real |

Estado atual do dataset: **457 descritores únicos** (308 tabelas 1D, 149 mapas 2D),
cobertura 1D 98.1% e 2D 99.1%.

---

## 9. Como atacar um subsistema novo (receita, ~30 min)

1. Achar uma célula de RAM ancorada no subsistema — via DID (doc 11 §5), via registrador de
   periférico (`0x3060xx` para TPU), ou via string/DTC.
2. `ida_ram_xref.py` nessa célula → lista de funções. **Nunca XREF.**
3. Para cada função, listar referências a `r2` (escalares e descritores) e a `r13` (estado).
4. Cruzar os descritores com `logs/cal_tables_sweep.json` para já ter os eixos dumpados.
5. Substituir as chamadas `bl sub_6Cxxx` pela semântica da tabela da §4. A função vira
   pseudocódigo legível em minutos.
6. Provar unidades pela receita da §5 antes de interpretar qualquer número.
7. Verificar se o domínio é inteiro escalado (§6) antes de comparar com percentuais do live.

Aplicando isso ao módulo da ventoinha, a rede inteira de seis demandas, arbitragem por
`max`, latch de histerese e malha fechada com setpoint saiu em uma sessão — depois de quatro
documentos anteriores não acharem o liga/desliga.

---

## 10. Resumo Executivo BRUTAL

- **A cegueira era ferramental, não falta de esforço.** O IDA reporta **zero XREF para toda
  a RAM** deste IDB, porque a RAM não é segmento e todo acesso é relativo a `r13`. Docs
  anteriores concluíram "só existe um writer" e "não há outro consumidor" a partir de uma
  ferramenta que retorna vazio por construção. `ECT_F` tem 109 referências reais.
- **Quatro descobertas destravam o firmware inteiro:** formato dos descritores 1D/2D, a
  varredura crua de `r13`, a biblioteca matemática de `0x6C3xx–0x6C7xx` (1400+ callsites), e
  a prova de unidade por comparação cruzada. Nenhuma delas exige live, hardware ou dump novo.
- **A ordem dos argumentos do `clamp` é material.** `sub_6C6DC(lo, val, hi)` com `lo == hi`
  desativa um termo. Ler na ordem errada faz um integrador desligado parecer ativo com ganho
  0.03 — erro que mudaria a conclusão sobre a causa do stuck.
- **Domínio inteiro escalado é a diferença entre "ruído" e "prova".** `100/31 = 3.2258 pp`
  transformou a observação solta do operador em confirmação numérica da cadeia.
- **Se nada for feito:** a próxima linha de investigação vai reusar XREF, concluir que uma
  célula tem um único writer, e produzir mais um documento com veredito falso. Este primer é
  a única defesa contra isso, e a regra em `.cursor/rules/` existe para carregá-lo
  automaticamente.
