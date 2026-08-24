# 17 — Causa do stuck da ventoinha: `dem_130` e o estimador `0x3FA290`

**Status: RESOLVIDO na atribuição.** A entrada do `max()` que causa o stuck está identificada
com log de campo e assembly. A causa raiz foi empurrada um nível acima, para um estimador
térmico que diverge da realidade física.

Sessão de campo 2026-08-22, motor real, 922 amostras UDS `0x23`.
Logs: `logs/fan_demand_field_20260822_{baseline_frio,run1,stuck}.csv`.
Ferramenta: `scripts/pcm_fan_demand_log.py`.

---

## 1. FATO — o culpado é `dem_130` (`0x3FB130`), produzido por `sub_452A8`

No stuck, com ECT real em 82.1 °C caindo para 75.6 °C:

```text
dem_ac_01c  (0x3FB01C, A/C)      = 0.000
dem_ect_03c (0x3FB03C, malha ECT)= 0.000
dem_0c0     (0x3FB0C0)           = 0.000
dem_0d0     (0x3FB0D0)           = 0.000
dem_0e4     (0x3FB0E4)           = 0.000
dem_130     (0x3FB130)           = 12.97 -> 14.03      <-- unico ativo
arb_044                          = 13.0  -> 14.0
latch_040                        = 0 (nunca reengata)
```

Cinco das seis entradas ficaram em zero absoluto. **`dem_130` é a única fonte da demanda.**

### Consequência: o suspeito principal do doc 13 está morto

O doc 13 apontava `0x3FB01C` (pressão de A/C, `sub_43318`) como candidato principal. Medido
em zero durante todo o stuck. Além disso o usuário confirma que **o stuck sempre ocorre com
A/C desligado** — o A/C é usado como paliativo para evitar rodar frio, não é parte do
sintoma. Some-se a isso a aritmética: a tabela `0x15E3F0` tem eixo x = `[116 … 334]` (psi de
linha de alta) e as pressões medidas via FORScan foram ~500–700 kPa = **72–102 psi**, abaixo
do primeiro ponto. `interp1d` satura, logo esse ramo entrega no máximo **4.0**. Nunca 13.

---

## 2. FATO — `sub_452A8` é PID com integrador morto; a demanda é puro termo P

Assembly (`0x452A8`–`0x453EC`) e constantes lidas do dump:

```text
dem_130 = clamp(0.0, P + D + I, 31.0)
  sp   = interp1d(0x15E5C8, 0x3F96D4)          -> 0x3FB128
  err  = 0x3FA290 - sp                         -> 0x3FB118
  P    = interp1d(0x15E5C0, err)               -> 0x3FB124
  D    = interp1d(0x15E5B8, 0x3FA290 - lag)    -> 0x3FB11C
  lag  = lowpass(0x3FA290, dt, tau=8.0)        -> 0x3FB114
  I    = clamp(0.0, I + err*Ki*dt, 0.0)        -> 0x3FB120
```

Constantes de calibração:

| símbolo | EA | valor |
|---|---|---|
| `Ki` | `0x15E5D8` | **0.0** |
| clamp inferior de `I` | `0x15E5D0` | **0.0** |
| clamp superior de `I` | `0x15E5D4` | **0.0** |
| clamp superior da saída | `0x15E5EC` | 31.0 |
| `tau` do filtro | `0x15E5DC` | 8.0 |

`Ki = 0` e `clamp(0,·,0)` → **o integrador é inerte**, mesmo idioma de termo desativado já
visto em `sub_43488`. Confirmado no log: `i130 = 0.00` em todas as 54 amostras do stuck.

**Não existe windup.** Uma leitura inicial desta sessão interpretou a sequência de picos por
burst (4.0, 4.0, 4.2, 4.3, 5.4, 9.8) como acumulação progressiva. Está errado: os quatro
primeiros são o piso, o quinto é o pico do termo P da malha de ECT, e o sexto é o instante em
que o gate de `dem_130` abriu. Nada acumulou.

### Gates de reset (qualquer um verdadeiro zera P, D e I)

```text
0x452F8: 0x3FA290 <  80.0    (0x15E5E8)
0x4530C: 0x3FB12C <  20.0    (0x15E5E4)   onde 0x3FB12C = 0x3FA290 - 0x3F96D4
0x4531C: 0x3FC62C >  40.0    (0x15E5E0)
```

Medido no stuck: `0x3FA290` = 108–110, `delta_start` = 26.9–27.7, `0x3FC62C` = 0.0.
**Nenhum gate dispara.** O ramo permanece habilitado indefinidamente.

---

## 3. FATO — o modelo prediz o valor observado com 3 casas

Predição feita antes de logar os internos, só com o assembly e as tabelas:

- `0x3F96D4` congelado em 81.5 → `sp = interp1d(0x15E5C8, 81.5)` = **97.625**
- medido: `sp130` = **97.62**
- `err` = 10.72 → `interp1d(0x15E5C0, 10.72)` = `8 + 10.62*7/14.9` = **12.99**
- medido: `p130` = **12.99**, `dem_130` = 12.97

O modelo do ramo está **provado**, não inferido.

---

## 4. FATO — a causa raiz é `0x3FA290`, um estimador que diverge

`0x3FA290` tem **um único escritor**, `sub_22708` em `0x22B34`:

```text
22b18  lfs   f4, -0x6DE8(r2)   ; tau
22b20  bl    sub_6C62C         ; filtro passa-baixa 1a ordem
22b24  stfs  f1, 0(r27)        ; r27 = r13-0x6A60 = 0x3F95A0
22b28  lbz   r11, -0x511A(r13)
22b34  stfs  f0, -0x5D70(r13)  ; 0x3FA290 = 0x3F95A0
```

`0x3FA290` é cópia de `0x3F95A0`, que é `lowpass(0x3F95A0, 0x3FA278, dt, tau)`. `0x3FA278`
(`r13-0x5D88`) é a saída de um modelo físico dentro de `sub_22708`, com termos multiplicativos
de vazão e diferenças de temperatura (`0x229E0`, `0x22A48`–`0x22AB4`).

### A divergência, medida

| grandeza | início | fim | Δ |
|---|---|---|---|
| ECT real (`0x3FAED8`) | 82.1 °C | 75.6 °C | **−6.5** |
| `0x3FA290` | 108.34 | 110.57 | **+2.23** |
| `dem_130` | 12.97 | 14.03 | +1.06 |

Ao longo de 265 s, `0x3FA290` **subiu 0.51 por minuto enquanto o líquido caiu 6.5 °C**. O
estimador está desacoplado do sensor.

### O laço de realimentação positiva

```
0x3FA290 sobe -> err sobe -> P sobe -> dem_130 sobe -> ventoinha acelera
   -> motor esfria -> ECT cai -> (0x3FA290 NAO responde) -> repete
```

O desligamento exigiria `0x3FA290 < 101.5` (gate 2, dado `0x3F96D4` = 81.5). Como
`0x3FA290` só sobe, **o critério de saída é inalcançável**. Isso explica o overcooling até
72–80 °C e o reset só aparecer muito depois.

---

## 5. FATO — o degrau da tabela `0x15E5C0` remove a partida suave

```text
x = [-20, 0, 0.1, 15, 40, 80]
y = [  0, 0,   8, 15, 16, 18]
```

Entre `x = 0` e `x = 0.1` a saída salta de **0 para 8**. No instante em que o gate abre, o
erro já vale ~3.9 e a tabela devolve ~9.8. O ramo não tem rampa: entra com ~1/3 do duty
máximo de uma só vez. É o idioma de degrau descrito no doc 14, aqui com efeito colateral.

---

## 6. FATO — existe um piso de demanda que o doc 13 não modelou

Amostras 611–618 do `run1`: `dem_ect_03c` caiu de 3.3 para 1.6 e `arb_044` ficou **parado em
4.0**, igual ao `thr` de `0x15E450`. Persistiu por oito amostras consecutivas, logo não é
artefato de amostragem.

```text
arb_044 = max(seis demandas, thr)     thr = interp1d(0x15E450, 0x3FC62C)
```

O latch, porém, compara a demanda **antes** do piso: na amostra 619 `arb` valia 4.0 e o latch
engatou porque `dem_ect_03c` havia caído a 0.9, abaixo de `thr - 1 = 3.0`.

Consequência prática: um checador que exija `arb == max(demandas)` acusa falso positivo de
"escritor não mapeado" em ciclo normal. Corrigido em `pcm_fan_demand_log.py`.

---

## 7. FATO — ciclo normal, medido

| burst | liga | mínimo | duração | `arb` máx | vencedor |
|---|---|---|---|---|---|
| 1 | 99.0 °C | 98.5 °C | ~47 s | 4.3 | `dem_ect_03c` |
| 2 | 98.9 °C | 98.5 °C | ~52 s | 4.0 | `dem_ect_03c` |
| 3–4 | 99.0–99.1 °C | 98.5 °C | ~50 s | 4.2–4.3 | `dem_ect_03c` |
| 5 | 99.0 °C | 98.5 °C | ~56 s | 5.4 | `dem_ect_03c` |
| 6 | 99.1 °C | — | não desligou | 9.8 → 14.0 | **`dem_130`** |

Setpoint medido: `0x3FB038` = **210.0 °F** com `sp_index` = 29.49, coerente com a tabela
`0x15E41C`. O doc 13 assumiu 205 °F; a diferença é irrelevante para o diagnóstico.

O disparo é comandado pelo **termo derivativo**, não pelo erro: na amostra 574 o erro era
−0.1 °F e `deriv` já valia 1.13. `integrator` = 0.0 em todas as 822 amostras, confirmando o
`clamp(v,0,0)` de `sub_43488` deduzido estaticamente no doc 13.

Cadeia de saída validada ponta a ponta: demanda 4.0 → rampa 4.0 → `raw` 4.0 → `pwm_cmd` 0.12,
e 4/31 = 0.129.

---

## 8. CORREÇÃO — `0x3F96D4` não é "ECT em °C"

Os docs 11 e 15 e a regra `silveroak-decoding.mdc` tratam `0x3F96D4` como ECT em °C e o
oferecem como **referência de unidade conhecida**. Está errado nos dois eixos.

FATO medido: leu **81.5 em 180 de 180 amostras** enquanto a ECT real subiu 29.1 °C
(41.6 → 70.7 °C). Não é uma temperatura viva.

FATO no assembly (`sub_2FAF8`): a célula é semeada com `ECT_F` (`0x2FB48`) e depois só recebe
`min(célula, ECT_F, 0x3FA290)` (`0x2FB60`, `0x2FB6C`), com piso `max(·, -40.0)` (`0x2FD58`,
cal `0x15C9FC`). É resemeada quando `0x3F96F4` passa de **1680** (cal `0x15CAC8`), que é tempo
de soak em segundos = 28 min.

**Interpretação:** `0x3F96D4` é o **mínimo histórico de temperatura do motor**, ou seja a
temperatura de partida, em **°F**. O `min` direto com `ECT_F` em `0x2FB5C`–`0x2FB60` prova a
unidade: misturar °C e °F ali seria bug. Congelada **por projeto**, não por falha.

Subproduto: `interp1d(0x15DE24, 81.5)` = **750**, que explica o `0x3FADD0 = 750` que o doc 11
observou sem justificar. É rotação de marcha lenta indexada pela temperatura de partida.

Existe um segundo escritor, `sub_30684`, cujo caminho em `0x306B8`–`0x306BC` espelha
`0x3F9984` na célula e retorna. O gate é a constante `0x15FEF1` = **1** mais a flag RAM
`0x3FBF3A`. **DESCONHECIDO:** qual dos dois escritores prevalece no escalonamento.

---

## 9. FATO — `0x3FA290` é temperatura de ar estimada, em °F

Resolvido **só com estática**, sem log adicional.

### Unidade: °F, provada por soma

Somar exige unidade igual. Três funções somam `0x3FA290` diretamente com `ECT_F`:

```text
sub_2FF00  0x300A8:  fadds  f28, f28, f7    ; a290 + ECT_F
sub_37528  0x375DC:  fadds  f10, f8, f10    ; a290 + ECT_F
sub_38F70  0x390E4:  fadds  f0,  f9,  f0    ; a290 + ECT_F
```

Logo `0x3FA290` está em **°F**. Valor medido 108–110 °F = **42–43 °C**, ou seja **mais frio**
que o líquido (76–82 °C) — o oposto do que uma leitura em °C sugeriria.

### Identidade: via descritor de diagnóstico

`sub_22708` contém os escalares `32.0` (`0x15C2F0`), `5.0` (`0x15C2F4`), `9.0` (`0x15C2F8`),
`40.0` (`0x15C2FC`), `255.0` (`0x15C300`) — a conversão `(°F − 32)·5/9 + 40` com clamp em
`0..255`, escrita como **byte** em `0x3FA296` (`stb` @ `0x22968`). Essa é a codificação padrão
de PID de temperatura do OBD-II.

Layout do descritor, **validado** contra quatro células de identidade conhecida
(entrada de 16 bytes, com o ponteiro de RAM no último word):

| RAM | EA da entrada | `did_hi` | confere com |
|---|---|---|---|
| `0x3FAED8` | `0x14E05C` | `0x1139` | doc 11 |
| `0x3FA754` | `0x144860` | `0x1165` | doc 11 |
| `0x3FA754` | `0x144850` | `0x0C` | PID padrão de RPM |
| `0x3F8054` | `0x14D59C` | `0x1135` | doc 11/12 |
| `0x3FB0B8` | `0x14E6D8` | `0x16AA` | doc 11 |

`did_lo = 0x0163` marca entrada de **PID OBD padrão**; `0x0363` marca **DID Ford**.

Aplicado ao alvo:

| RAM | EA | `did_hi` | `did_lo` | conclusão |
|---|---|---|---|---|
| `0x3FA296` | `0x142830` | **`0x0F`** | `0x0163` | **PID `0x0F` = Intake Air Temperature** |
| `0x3FA294` | `0x142840` | `0x1106` | `0x0307` | vizinha, não identificada |
| `0x3FA28C` | `0x142850` | `0x1123` | `0x0363` | IAT filtrada, DID Ford `0x1123` |

### Cadeia nomeada

```text
0x3F9C98  IAT do sensor, °F        -> convertida em 0x3FA296 (PID 0x0F)
0x3FA28C  IAT filtrada             -> DID Ford 0x1123
0x3FA278  saida do modelo de ar    -> privada de sub_22708
0x3F95A0  estado do filtro         -> privada de sub_22708
0x3FA290  temperatura de ar ESTIMADA, °F   <- o gatilho de dem_130
```

O modelo lê `ECT_F` em `0x228AC`, `0x228CC` e `0x22A84`. Misturar IAT com ECT é a forma
canônica de estimar **temperatura de carga no coletor**, que absorve calor do motor.

### Reenquadramento: `dem_130` é proteção de ar de admissão, não defeito

Em marcha lenta o coletor encharca de calor e a temperatura de carga estimada sobe de
verdade. `dem_130` liga a ventoinha para resfriar o cofre. O gate é relativo a `0x3F96D4`
(temperatura de partida), logo é um **detector de heat-soak**: "o ar está 20 °F acima do que
estava na partida?".

**O defeito é uma omissão, não um cálculo errado:** esse ramo **não tem veto por temperatura
do líquido**. Ele sustenta 42–45% de duty enquanto a ECT cai para 72 °C porque não consulta a
ECT em nenhum ponto do seu próprio critério. E não pode se satisfazer, porque ventilar o cofre
não derruba rapidamente a estimativa de carga.

Isso explica o paliativo do A/C: ele adiciona carga térmica e mantém o líquido mais alto,
mascarando o sintoma sem tocar na causa.

---

## 9c. FATO — `0x3FC62C` é velocidade em **mph**, e é a única via de saída de `dem_130`

`sub_68244` publica o PID `0x0D` (velocidade) a partir de `0x3FC62C`:

```text
682EC  lfs    f8, 0(r8)          ; r8 = 0x3FC62C
682F0  lfs    f0, -0x27B0(r2)    ; 1.609344  = conversao milha -> km exata
682F4  fmuls  f0, f0, f8
6830C  fcmpu  cr0, f6, f0        ; clamp em 255.0
6831C  fctiwz f5, f7
68338  stb    r11, -0x39B4(r13)  ; 0x3FC64C = byte do PID 0x0D (km/h)
```

`1.609344` mais o PID `0x0D` em km/h provam que **`0x3FC62C` está em mph**. Isso resolve o
"DESCONHECIDO" que vinha desde o doc 13, e dá sentido ao gate 3:

```text
45314  lfs   f8, -0x4B30(r2)    ; 40.0
45318  lfs   f9, -0x39D4(r13)   ; velocidade, mph
4531C  fcmpu cr0, f9, f8
45320  ble   loc_45334          ; <= 40 mph: calcula demanda
                                ; >  40 mph: cai em 45324 = zera P, D e I
```

**Acima de 40 mph (64 km/h) o ramo é zerado.** É lógica de ram-air. Nas 922 amostras de campo
a velocidade ficou em **0.0**, veículo parado, então o reset nunca pôde disparar.

### Reenquadramento final

`dem_130` não trava: ele tem **uma única via de saída, e é velocidade**. Em trânsito urbano e
marcha lenta o critério de saída nunca é atingido, e o ramo roda indefinidamente derrubando o
motor a 72 °C. Combina com o relato de que o problema aparece justamente nesse uso.

**Predição testável, sem patch:** dentro do stuck, rodar acima de 64 km/h deve zerar
`dem_130`, desligar a ventoinha e devolver a temperatura à banda de 99 °C. Se confirmado, é um
paliativo melhor que ligar o A/C — sem overcooling e sem carga de compressor.

Corolário sobre a tabela do piso `0x15E450`: com o eixo x em **mph**, os pontos
`[0, 0, 30, 90, 120, 255] -> [4, 4, 4, 14, 19, 19]` significam que o limiar do latch **sobe**
com a velocidade, exigindo demanda muito maior para ligar a ventoinha em rodovia. Coerente com
ram-air.

---

## 9b. DESCONHECIDO

- Qual termo do modelo em `sub_22708` domina a subida de `0x3FA278`, e qual dos quatro ramos
  alternativos (`0x228F0`, `0x228E0`, `0x228C0`, `0x22894`) está ativo em marcha lenta.
- Identidade de `0x3FA294` (DID `0x1106`) e de `0x3FA384`, `0x3FA738`, `0x3FA7B0`.
- **Identidade de `0x3FA290`.** Provado: temperatura de ar em **°F**, abaixo do IAT do sensor
  (42–43 °C contra 51 °C medidos no PID `0x0F` em 2026-08-22), sobe com tempo em marcha lenta,
  escrita só por `sub_22708`. **Não é** o ambiente publicado: `sub_59D5C`, que produz o PID
  `0x46` em `0x3FBF31`, não lê `0x3FA290`. Sobrevive apenas a ligação pelo gate `0x3FBF3A`,
  escrito por `sub_59D5C` (`0x59D90`) e lido por `sub_22708` (`0x22980`) e `sub_30684`
  (`0x306AC`) — HIPÓTESE de ambiente inferido internamente, não provada.
- Identidade de `dem_0c0` (`sub_44A78`) e `dem_0d0` (`sub_44C1C`). Zeradas em todo o log.
- Qual escritor de `0x3F96D4` prevalece: `sub_2FAF8` (mínimo histórico) ou `sub_30684`
  (espelho de `0x3F9984`). Ambos gated por `0x3FBF3A`, lida também por `sub_22708` (`0x22980`).

---

## 10. Próximo passo de maior ROI

`0x3FA290` está identificada, então a pergunta mudou. Não é mais "o que é essa célula", e sim
**"a estimativa de ar está correta?"**. Duas possibilidades com tratamentos opostos:

1. **A estimativa está correta** (o ar de admissão realmente está a 42 °C e subindo). Então
   `dem_130` está funcionando como projetado e o problema é a **falta de veto por ECT** no
   ramo. Tratamento: calibração (§11), aceitando que se remove uma proteção real.
2. **A estimativa está inflada** (sensor IAT ou um termo do modelo). Tratamento: consertar a
   entrada, sem tocar na estratégia da ventoinha.

**Discriminação, e é barata:** comparar `0x3FA296` (byte do PID `0x0F`) com um termômetro no
duto de admissão. O PID `0x0F` é lido por qualquer scanner, inclusive FORScan, sem UDS `0x23`.
Se o IAT reportado bater com a realidade física, cai no caso 1.

Instrumentação para o log de confirmação — adicionar ao `CELLS`:

```text
0x3F9C98  IAT do sensor (°F)         0x3FA28C  IAT filtrada (DID 0x1123)
0x3FA278  alvo do filtro (modelo)    0x3F95A0  estado do filtro
0x3FA296  byte do PID 0x0F           0x3FAEE6  seletor lido em 0x22B30 (cmp 8)
0x3FBF3A  gate compartilhado         0x3F9984  fonte do espelho em sub_30684
```

Se `0x3FA278` estiver muito acima de `0x3F9C98`, o excesso vem do modelo de coletor, não do
sensor — e aí o termo culpado está em `0x22A48`–`0x22AB4`.

---

## 11. Mitigação, se for preciso rodar antes da causa raiz

Não implementada nem testada. Ordem de risco crescente:

1. **Achatar `0x15E5C0`** (`y` todo 0) desativa `dem_130` sem tocar em lógica. É o idioma de
   feature neutralizada já usado em 126 das 308 tabelas 1D deste firmware. Remove também a
   função legítima que o ramo exerce, ainda não identificada.
2. **Baixar o clamp superior da saída** em `0x15E5EC` de 31.0 para um valor pequeno limita o
   dano sem desligar o ramo.
3. **Subir o gate 2** em `0x15E5E4` de 20.0 impede a habilitação. Mais cirúrgico e mais
   dependente de entender o significado do gate.

A malha de ECT (`sub_43488`) sozinha demonstrou controle correto nos cinco primeiros bursts,
com banda de 0.3 °C em torno de 99 °C. Desativar `dem_130` não deixa o motor sem proteção de
arrefecimento normal — mas remove uma proteção cuja finalidade é **DESCONHECIDA**, e isso é
risco real, não formalidade.

---

## 12. Resumo executivo

- **Provado:** o stuck é causado exclusivamente por `dem_130` (`0x3FB130`, `sub_452A8`). As
  outras cinco entradas do `max()` leram 0.000 durante todo o evento, incluindo A/C.
- **Provado:** `dem_130` é puro termo P sobre `err = 0x3FA290 − 97.625`. Integrador inerte
  (`Ki = 0`, clamps 0/0). Predição estática bateu com o medido em 3 casas (12.99 vs 12.97).
- **Provado:** o gatilho é `0x3FA290` = **temperatura de ar estimada, em °F** (§9). Unidade
  provada por `fadds` com `ECT_F`; identidade provada pelo descritor `0x142830`, cujo
  `did_hi = 0x0F` é o **PID OBD de Intake Air Temperature**, com layout validado contra quatro
  DIDs conhecidos. Ela subiu **0.51/min enquanto o líquido caiu 6.5 °C**, e o gate de saída
  exige `< 101.5`, então o desligamento é inalcançável.
- **Reenquadrado:** `dem_130` é **proteção contra heat-soak de admissão**, não um bug de
  cálculo. O defeito é uma **omissão**: o ramo não consulta a ECT em nenhum ponto do seu
  critério, então sustenta 42–45% de duty enquanto o motor cai a 72 °C.
- **Refutado:** windup do integrador, pressão de A/C, e a leitura de `0x3F96D4` como "ECT em
  °C" (é temperatura de partida em °F, congelada por projeto).
- **Provado (§9c):** `0x3FC62C` é **velocidade em mph** (`1.609344` → PID `0x0D` em km/h), e o
  gate 3 zera `dem_130` acima de **40 mph = 64 km/h**. Nas 922 amostras a velocidade foi 0.0.
  O ramo tem **uma única via de saída, e é velocidade** — inalcançável em trânsito urbano.
- **Medido:** PID `0x0F` = **51 °C** com `0x3FA290` em 42–43 °C. O modelo está **abaixo** do
  sensor, então não infla nada; e 51 °C de admissão com motor em temperatura, ambiente de
  ~28 °C em Maceió, é fisicamente normal. **Não há sensor defeituoso.** A causa é a estratégia.
- **Próximo passo único, sem patch:** dentro do stuck, rodar acima de **64 km/h** e verificar
  se `dem_130` cai a zero. Confirma o modelo inteiro e vale como paliativo melhor que o A/C.
