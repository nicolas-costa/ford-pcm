# 14 — Varredura de tabelas de calibração: método e armadilhas

**Data:** 2026-08-22
**IDB:** `firmwares/9U75GB/9U75GB.ELMConfig_realcal_IDA_aligned.bin.i64` (md5 `1f84d6a5c6625512bfcfc34dd933222f`)
**Script:** `scripts/ida_cal_table_sweep.py`
**Saída:** `logs/cal_tables_sweep.json`
**Consumidor:** `scripts/cal_table_classify.py`, [doc 13](13-fan-demand-network-0x43xxx.md)

Este documento existe porque a varredura de calibração **falha silenciosamente produzindo
tabelas estruturalmente válidas e numericamente falsas**. Toda armadilha abaixo foi
encontrada na prática nesta sessão, não é teoria.

---

## 1. Cobertura final (FATO)

```text
callsites interp1d_xy : 431   resolvidos e decodificados: 423  (98.1%)
callsites interp2d    : 212   resolvidos e decodificados: 210  (99.1%)
descritores únicos    : 457   (308 tabelas 1D + 149 mapas 2D)
```

Formas de endereçamento observadas (por callsite):

| Forma | 1D | 2D | Padrão |
|-------|----|----|--------|
| `toc_addi` | 423 | 4 | `addi r3, r2, simm16` |
| `lis_addi` | 0 | 141 | `lis rX, hi; addi rX, rX, lo` (endereço absoluto) |
| `toc_ptr` | 0 | 69 | `lwz r3, disp(r2)` (ponteiro no TOC) |
| `ram_ptr` | 0 | 2 | `lwz r3, disp(r13)` (ponteiro em RAM) |
| não resolvido | 8 | 2 | — |

**Consequência prática:** tabelas 1D e mapas 2D usam formas de endereçamento
**completamente diferentes**. Um resolvedor que só entende `addi rD, r2, simm16` acha 98%
dos 1D e **praticamente nenhum** 2D. Foi exatamente o que aconteceu na primeira tentativa
(65/212 apenas por acidente, via os 69 `toc_ptr`).

---

## 2. GOTCHA #1 (o pior) — erro de sinal produz tabelas falsas plausíveis

### O que aconteceu

Primeira versão do resolvedor extraiu o imediato via `insn.ops[2].value` e aplicou
sign-extend de 16 bits:

```python
imm = insn.ops[2].value
if imm & 0x8000:
    imm -= 0x10000          # ERRADO
```

A API já devolve o valor estendido. O resultado foi subtrair `0x10000` duas vezes.

### Por que é perigoso

O erro **não gera exceção nem endereço inválido**. Ele desloca o descritor `0x10000` bytes
para baixo, caindo **dentro de arrays de float de outras tabelas**. Esses bytes decodificam
como descritores estruturalmente perfeitos.

Evidência concreta. Ground truth em `0x0064C0`:

```text
0064bc  lfs   f1, 0(r30)
0064c0  addi  r3, r2, -0x7E24     ; descritor verdadeiro = 0x15B2EC
0064c4  bl    interp1d_xy
```

Resolvedor com bug devolveu `0x14B2EC` — exatamente `0x10000` abaixo. Naquela varredura,
**9 tabelas passaram por toda a validação estrutural e eram artefato puro**.

### Guarda obrigatória (implementada)

`addi rD, r2, simm16` só alcança `r2-0x8000 .. r2+0x7FFF`, ou seja
`0x15B110 .. 0x16B10F`. Qualquer descritor resolvido por essa forma fora dessa janela é
**bug de extração de imediato**, nunca um descritor exótico. O script agora aborta com
`window_violation`.

```python
if not ADDI_WINDOW_LO <= TOC_R2 + disp <= ADDI_WINDOW_HI:
    return None, "window_violation"
```

### Regra

Extraia imediatos dos **bytes crus** da instrução (`word & 0xFFFF`), não da API. E valide
contra o alcance físico da instrução.

---

## 3. GOTCHA #2 — bytes crus confundem campo de FPR com GPR

Ao trocar tudo para decodificação por bytes crus (reação ao gotcha #1), a cobertura 1D
**caiu de 423 para 393**. Causa: o campo de bits 21–25 é o destino em `addi`/`lwz`, mas é a
**origem** em `stfs`/`stw`. Uma instrução como `stfs f3, 0(r30)` tem esse campo igual a 3 e
foi lida como "escreve r3", abortando a busca no meio.

### Regra

Híbrido deliberado, que é o que está no script:

- **quem escreve o registrador** → API do IDA (`insn.ops[0].type == o_reg`), que separa GPR
  de FPR corretamente;
- **qual o imediato** → bytes crus.

Nenhum dos dois isolado é correto.

---

## 4. GOTCHA #3 — a varredura é inválida no IDB do PHF

O doc 08 §1.1 já avisava que a faixa `0x120000–0x1556EC` **difere** entre PHF e dump real
(`both_differ = 36%`). Agora há o número que importa:

```text
arrays de tabela 1D dentro de 0x120000-0x1556EC : 255 de 308  (83%)
```

**83% das tabelas apontam para dentro da região divergente.** Rodar esta varredura no IDB do
PHF produz curvas plausíveis e erradas, sem nenhum sinal de erro. Só a imagem
`9U75GB.ELMConfig_realcal_IDA_aligned.bin` é internamente consistente.

---

## 5. GOTCHA #4 — `ny == 1` é legítimo

A validação inicial exigia `2 <= ny <= 32` e descartava mapas com uma única linha. Exemplo
real, descritor `0x1506F4`:

```text
raw: 07 01 00 00 0015EBA8 0015EBA8 00150570
     nx=7  ny=1  axisX=0x15EBA8  axisY=0x15EBA8  Z=0x150570
```

É um mapa 2D colapsado em linha única, com os dois eixos apontando para o **mesmo**
descritor. Descartar isso perde tabelas reais. O limite correto é `1 <= n`.

---

## 6. GOTCHA #5 — no 2D, a coluna `y` do eixo é ÍNDICE, não valor físico

Este é o erro de interpretação mais fácil de cometer ao ler o JSON. Nos descritores de eixo
de um mapa 2D, a tabela 1D mapeia **valor físico → índice fracionário do grid**. Exemplo,
mapa `0x1424A4` (`sub_20CD8`):

```text
axisX  x = [3, 12, 18, 20, 22, 25, 30, 38, 50]     <- valor físico
       y = [0,  1,  2,  3,  4,  5,  6,  7,  8]     <- ÍNDICE do grid, não saída
```

Em tabela 1D comum, `y` é a saída física. Em descritor de eixo 2D, `y` é índice. Confundir
os dois faz qualquer classificador automático produzir lixo. É a razão pela qual um filtro
ingênuo "eixo X é temperatura e eixo Y é duty" retornou **zero candidatos** em 308 tabelas
(§8).

---

## 7. GOTCHA #6 — o mesmo offset de TOC é descritor ou escalar dependendo da instrução

`addi r3, r2, -X` seguido de `bl interp1d_xy` → `r2-X` é **descritor**.
`lfs fN, -X(r2)` → `r2-X` é **escalar float**.

Não há nada no dado que distinga. Descritores e escalares são **interleaved** na região de
TOC. Imprimir o float no endereço de um descritor dá um número silenciosamente sem sentido:

```text
0434EC  addi r3, r2, -0x4CF4    -> 0x15E41C   (descritor: n=5, ptr=0x14E580)
        lido como float BE      -> 0x05000000 = 3.8e-36, arredonda para 0.0
```

Um dump de escalares que inclua endereços de descritor vai reportar `0.0` para eles. **A
instrução define o tipo, não o endereço.**

---

## 8. GOTCHA #7 — filtrar por semântica de eixo esperada não funciona

Tentativa inicial: procurar a tabela da ventoinha filtrando "eixo X na faixa de temperatura
e eixo Y na faixa de duty". Resultado: **0 candidatos em 308 tabelas**.

Duas razões, ambas estruturais:

1. Nas curvas de sensor, a temperatura é a **saída**, não a entrada
   (`0x15B700`: `0.137 V → 302 °F` até `4.89 V → −40 °F`).
2. A tabela real da ventoinha (`0x15E414`) é indexada por **erro de temperatura em °F**
   (`0 .. 13.5`), não por temperatura absoluta, e a saída é uma **contagem inteira 0..31**,
   não fração nem percentual.

### Regra

Filtre pelo **domínio de saída** e pela **função consumidora**, não pela faixa esperada de
entrada. Foi o que achou o módulo da ventoinha: procurar consumidores conhecidos e depois
notar que a saída vivia em 0..31.

---

## 9. Idiomas de calibração (interpretação, não bug)

### 9.1 Padding por repetição do último ponto

```text
1D com x duplicado          : 131 de 308
1D com x[-1] == x[-2]       : 109 de 308
```

Os eixos são arrays de tamanho fixo. Pontos não usados são preenchidos repetindo o último
`x`. O número **efetivo** de pontos é menor que `n`.

Exemplo: `0x15E578` (`sub_44F98`) tem `x = [0, 1500, 2000, 2000, 2000, 2000]` — são 3 pontos
reais e 3 de padding.

### 9.2 Tabela achatada = função neutralizada

```text
tabelas 1D com y constante : 126 de 308  (41%)
```

Uma tabela achatada é o idioma de "feature desligada nesta calibração", não um erro de
leitura. Casos relevantes já encontrados: `TabA` do `sub_15270` achatada em 1.0 (doc 08),
`0x15E4C0` achatada em 3.0 e `0x15E3E0` achatada em 1.0 (doc 13). Ao comparar calibrações,
uma tabela achatada num arquivo e viva no outro é diff de alto valor.

### 9.3 Degrau codificado por par de pontos adjacentes

```text
0x15EBA8  x = [40, 40, 42, 90, 91, 100, 101, 164, 222, 240, ...]
          y = [ 4,  4,  3,  3,  2,   2,   1,   1,   1,   0, ...]
```

Pares com 1 unidade de distância (`90/91`, `100/101`) implementam função-degrau com
transição quase vertical. Não é ruído nem erro de escala.

### 9.4 Descritores duplicados apontando para curvas iguais

```text
descritores 1D únicos : 308
curvas (x,y) únicas   : 277
```

31 descritores são duplicatas de curva. O doc 12 já observou o caso de 4 descritores TOC
para 2 curvas distintas. Deduplicar por endereço de descritor **superconta** o número de
calibrações reais.

---

## 10. Semântica provada de `interp1d_xy` (necessária para ler qualquer tabela)

### FATO — satura nas duas pontas, não extrapola

```text
6c3b4  fcmpu cr0, f1, f13       ; x vs x[0]
6c3bc  bgt   loc_6C3C8
6c3c0  lfs   f0, 4(r8)          ; x <= x[0]      -> y[0]
6c3c8  lfs   f12, 0(r11)        ; x[n-1]
6c3cc  fcmpu cr0, f1, f12
6c3d0  blt   loc_6C3E0
6c3d4  lfs   f0, 4(r11)         ; x >= x[n-1]    -> y[n-1]
```

Consequência usada no doc 13: o termo derivativo de `sub_43488` é **exatamente zero** quando
a temperatura cai, porque a entrada fica abaixo de `x[0] = 0` e a tabela retorna `y[0] = 0`.
Sem esta propriedade a conclusão seria diferente.

### FATO — a divisão por zero em eixo com pontos repetidos é impossível

A interpolação divide por `x[i] - x[i-1]`:

```text
6c3dc  addi  r11, r11, -8
6c3e0  lfs   f12, -8(r11)       ; x[i-1]
6c3e4  fcmpu cr0, f1, f12
6c3e8  blt   loc_6C3DC          ; desce enquanto x < x[i-1]
6c3ec  lfs   f13, 0(r11)        ; x[i]
6c3f4  fsubs f13, f13, f12      ; x[i] - x[i-1]
6c400  fdivs f0, f0, f13
```

Invariante da descida: para estar em `i`, já foi provado `x < x[i]`. A parada exige
`x >= x[i-1]`. Logo `x[i-1] <= x < x[i]`, o que força `x[i] > x[i-1]` estritamente. Pontos
repetidos são sempre **pulados** pela descida. Editar eixos com pontos repetidos é seguro
sob este interpolador — mas só por causa desta prova, não por sorte.

---

## 11. Achados novos habilitados pela cobertura 2D completa

Com os 2D visíveis (149 mapas contra 22 antes), três das quatro demandas anônimas do doc 13
§4 ganharam candidato com evidência:

```text
sub_44F98 -> 0x3FB0E4   tabela 0x15E578
   x = [0, 1500, 2000, (padding)]
   y = [0,    0,   31, (padding)]
```

Salto direto de `0` para **31 (100% de demanda)** ao cruzar `2000`. É um forçamento binário
de ventoinha máxima por limiar único. **HIPÓTESE:** pressão de alta do A/C em kPa
(`2000 kPa = 20 bar`), o que é o gatilho clássico de ventoinha por pressão de A/C.

```text
sub_452A8 -> 0x3FB130   tabelas 0x15E5C8, 0x15E5C0, 0x15E5B8
   0x15E5C8  x = [-40, 68, 86, 104, 125, 230]   (°C, lê 0x3F96D4)
             y = [ 70, 90.5, 100, 115, 135, 150]      -> não é demanda (0..31)
   0x15E5C0  x = [-20, 0, 0.1, 15, 40, 80]
             y = [  0, 0,   8, 15, 16, 18]            -> demanda 0..18
   0x15E5B8  y = todos 0                              -> ACHATADA (desligada)
```

`sub_452A8` também lê `0x3FC62C` em `0x45318` — o **mesmo** índice usado pelo threshold de
histerese em `sub_435D8`. Isso reforça a hipótese de que `0x3FC62C` é velocidade do veículo.

```text
sub_44A78 -> 0x3FB0C0   nenhuma tabela; só escalares e lógica
sub_44C1C -> 0x3FB0D0   nenhuma tabela; só escalares e lógica
```

### FATO — o controle da ventoinha neste firmware não usa nenhum mapa 2D

Varredura dos 149 mapas 2D por saída `Z` no domínio `0..31`: os consumidores são
`sub_20CD8`, `sub_31118`, `sub_324D8`, `sub_379A8`, `sub_3D1C8`, `sub_40808`. **Nenhuma
função do módulo `0x43xxx`/`0x44xxx` da ventoinha chama o interpolador 2D.** Toda a rede de
demanda é 1D. Isso fecha a pergunta original "existe um mapa 2D `ECT × algo → duty`?":
neste firmware, **não** — é malha fechada 1D com arbitragem por `max()`.

---

## 12. Checklist antes de confiar num número desta varredura

1. O IDB é o `ELMConfig_realcal_IDA_aligned`? Se for o PHF, 83% dos números estão errados.
2. `r2 = 0x163110` confere? O script assume isso e não valida.
3. Nenhum `window_violation` nas estatísticas?
4. O endereço em questão é descritor (via `addi`+`interp`) ou escalar (via `lfs`)?
5. Se for eixo de mapa 2D, a coluna `y` é índice, não saída física.
6. O `n` do descritor inclui padding? Contar pontos efetivos.
7. A tabela está achatada? Se sim, a feature está neutralizada — não invente significado.

---

## 13. Resumo Executivo BRUTAL

- **O método é sólido e agora quase completo:** 423/431 callsites 1D e 210/212 2D
  resolvidos, 457 descritores únicos dumpados. É a primeira vez que a calibração inteira
  deste PCM está disponível como dado estruturado.
- **O método também é uma armadilha:** um erro de sinal de `0x10000` gerou 9 tabelas que
  passaram por toda a validação estrutural e eram ficção. Não houve exceção, endereço
  inválido nem número absurdo. A única defesa é a guarda de janela do `addi` (§2). Quem
  repetir esta varredura sem essa guarda vai documentar tabelas inexistentes com aparência
  de FATO.
- **O segundo erro anulou parte da correção do primeiro:** trocar para bytes crus derrubou
  a cobertura 1D de 423 para 393 por confusão entre campo de FPR e GPR. A forma correta é
  híbrida, e nenhuma das duas abordagens puras funciona.
- **83% das tabelas ficam na região que diverge do PHF.** Qualquer análise de calibração
  feita no IDB do PHF antes do doc 08 está numericamente comprometida, mesmo quando as
  curvas pareciam razoáveis.
- **Ganho concreto imediato:** a cobertura 2D completa identificou `sub_44F98` como
  forçamento binário de 100% acima de um limiar de ~2000 (candidato: pressão de A/C) e
  provou que o controle da ventoinha **não usa nenhum mapa 2D**. Isso reduz o espaço de
  busca do stuck de "algum mapa em 2 MB" para "seis células de RAM num log".
- **Se nada for feito:** o dataset está pronto e o próximo passo é o log do doc 13 §8. O
  risco real agora não é falta de dado estático, é alguém reusar a varredura sem ler §2 a §8
  e reintroduzir números falsos na documentação.
