# 13 — Rede de demanda da ventoinha (módulo `0x43xxx`) — mapas reais encontrados

**Data:** 2026-08-22
**IDB:** `firmwares/9U75GB/9U75GB.ELMConfig_realcal_IDA_aligned.bin.i64` (md5 `1f84d6a5c6625512bfcfc34dd933222f`)
**Método novo:** varredura mecânica de descritores de interpolação (não XREF, não palpite).
**Ferramental:** `scripts/ida_cal_table_sweep.py` (roda no IDA) + `scripts/cal_table_classify.py`
**Dados brutos:** `logs/cal_tables_sweep.json` (330 tabelas únicas)

---

## 1. Método (por que este caminho funcionou e os anteriores não)

Docs 05/09/10 partiram do **atuador** (`sub_15270 -> 0x306080`) e andaram para trás. Doc 11
partiu do **DID** e andou para trás. Ambos morreram porque o elo de calibração intermediário
nunca foi enumerado.

Este doc parte da **calibração**. Os dois interpoladores Ford Oak têm formato de descritor
totalmente decodificável no assembly, então todo mapa do firmware pode ser dumpado sem
saber a priori a qual subsistema pertence.

### FATO — formato do descritor 1D (`interp1d_xy` @ `0x6C3A0`)

```text
6c3a0  lwz   r8, 4(r3)      ; r8 = ponteiro do array
6c3a4  lbz   r10, 0(r3)     ; r10 = n (u8)
6c3a8  lfs   f13, 0(r8)     ; x[0]
6c3ac  addi  r11, r10, -1
6c3b0  slwi  r9, r11, 3     ; stride = 8 bytes por ponto
6c3c0  lfs   f0, 4(r8)      ; y[0]
```

```text
desc+0x0 : u8  n
desc+0x4 : ptr -> n pares (x, y) float BE, stride 8
```

### FATO — formato do descritor 2D (`sub_6C41C` + `sub_6C478` @ `0x6C478`)

```text
6c43c  lwz  r3, 4(r31)   -> descritor 1D do eixo X
6c448  lwz  r3, 8(r31)   -> descritor 1D do eixo Y
6c488  lbz  r9,  0(r3)   -> nx
6c48c  lbz  r11, 1(r3)   -> ny
6c494  lwz  r3, 0xC(r3)  -> ponteiro do array Z
```

### FATO — cobertura da varredura

```text
callsites interp1d_xy : 431   -> resolvidos e decodificados: 423 (98.1%)
callsites interp2d    : 212   -> resolvidos e decodificados: 210 (99.1%)
descritores únicos    : 457   (308 tabelas 1D + 149 mapas 2D)
```

Tabelas 1D e mapas 2D usam formas de endereçamento **diferentes**: 1D via
`addi r3, r2, simm16`; 2D via `lis`+`addi` absoluto (141 callsites) ou ponteiro no TOC
(69 callsites). As armadilhas do método — incluindo um erro de sinal que produziu tabelas
falsas plausíveis — estão em [doc 14](14-cal-table-sweep-method-and-gotchas.md), que deve
ser lido antes de reproduzir esta varredura.

Validação do método: as curvas de linearização de sensor saíram corretas e auto-evidentes,
o que prova que estamos lendo a calibração real e não lixo:

```text
desc=0x15B700 -> 0x15DADC (15 pts)
  x = [0.1368, 0.1853, ... 4.8172, 4.8942]      (volts)
  y = [302.0,  278.6,  ... -23.8,  -40.0]       (°F)
```

---

## 2. CORREÇÃO CRÍTICA — o alvo do doc 11 não é ventoinha, é rotação alvo

Esta seção foi obtida de forma **independente** pela varredura de tabelas e chega à mesma
conclusão do [doc 12](12-fandc-is-target-rpm-not-fan-duty.md), que trata o assunto em
profundidade. Convergência de dois métodos distintos sobre o mesmo veredito; mantida aqui
apenas a evidência mínima porque ela é a justificativa para abandonar o doc 11.

### FATO

A tabela que o doc 11 identificou como origem do "FANDC" tem eixo em °C e saída em centenas:

```text
desc=0x15DE24 -> 0x14???? (6 pts)   caller: sub_3F2C8
  x = [20.0, 40.0, 55.0, 85.0, 104.0, 120.0]      (°C)
  y = [800.0, 750.0, 750.0, 750.0, 750.0, 850.0]

desc=0x15DE34 (tabela alternativa)  caller: sub_3F2C8
  y = [850.0, 800.0, 800.0, 800.0, 800.0, 900.0]
```

`750` é exatamente o valor que o live probe do doc 11 leu em `0x3FADD0`, `0x3F8238` e
`0x3F8054`. Não é duty percentual; é **rotação de marcha lenta alvo em rpm vs ECT**.

### FATO — prova direta: `0x3F8054` é comparado contra RPM

`sub_42688` (`0x426A8: addi r30, r13, -0x58AC` → `r30 = 0x3FA754` = RPM, provado no doc 11):

```text
426c0  lfs   f12, -0x4E24(r2)     ; offset superior (cal)
426c4  lfs   f13, -0x7FAC(r13)    ; 0x3F8054
426c8  fadds f13, f13, f12        ; alvo + offset
426cc  lfs   f11, 0(r30)          ; RPM real
426d0  fcmpu cr0, f11, f13
426d4  blt   loc_426E0
426d8  li    r0, 1
426dc  stb   r0, -0x507C(r13)     ; flag "acima da banda"
426e0  lfs   f9,  -0x4E20(r2)     ; offset inferior (cal)
426e4  lfs   f10, -0x7FAC(r13)    ; 0x3F8054
426e8  fadds f10, f10, f9
426ec  lfs   f8, 0(r30)           ; RPM real
426f0  fcmpu cr0, f8, f10
426f4  bgt   loc_42700
426f8  li    r0, 0
426fc  stb   r0, -0x507C(r13)     ; limpa flag (histerese)
```

`0x3F8054` é somado a offsets calibrados e comparado **diretamente contra RPM** com banda de
histerese. A unidade é rpm, sem ambiguidade.

### FATO — perfil de consumo incompatível com diagnóstico de ventoinha

`0x3F8054` tem **35 leitores** espalhados por `sub_EC4C`, `sub_36FDC`, `sub_3C768`,
`sub_3D1C8`, `sub_40808`, `sub_47644`, `sub_64980` e outros. Uma sombra de duty de ventoinha
não é consumida por 35 funções de controle de motor. Uma rotação alvo, sim.

### Impacto no objetivo

- `sub_3EE18` (máximo de 11 candidatos) é a **arbitragem de marcha lenta alvo**, padrão Ford;
  `0x3F8240` é o código de causa da rotação selecionada.
- Doc 11 §4–§6 e o caminho C ("mapear candidatos restantes de `sub_3EE18`") são **beco sem
  saída para ventoinha** e devem ser abandonados.
- A coincidência `0x34 * 100 / 128 = 40.625%` ≈ `FANDC 40.58%` que motivou toda a atribuição
  foi **numérica, não causal**. Por isso `FANDC` nunca discriminou fan OFF / ON / stuck: ele
  nunca foi duty de ventoinha.

---

## 3. FATO — o domínio real de duty da ventoinha é 5 bits (0..31)

`sub_43D78` (o produtor de `0x3FB0B8`/`0x3FB0B0` que o doc 11 já havia alcançado, mas lido
como opaco):

```text
43d90  addi  r30, r13, -0x4F68    ; 0x3FB098  (demanda rampada, 0..31)
43e0c  lfs   f?,  -0x4C0C(r2)     ; 0x15E504 = 100.0
43e18  lfs   f8,  -0x4C08(r2)     ; 0x15E508 =  31.0
43e10  lfs   f0, 0(r30)
43e14  fmuls f9, f0, f9           ; raw * 100
43e1c  fdivs f9, f9, f8           ; / 31
43e20  stfs  f0, -0x4F48(r13)     ; 0x3FB0B8 = raw   (0..31)
43e24  stfs  f9, -0x4F50(r13)     ; 0x3FB0B0 = percentual
```

Escala provada: `0x3FB0B0 = 0x3FB0B8 * 100 / 31`.

Casamento com o live do doc 11 §7:

```text
live stuck: 0x3FB0B8 = 13   0x3FB0B0 = 41.9355
cálculo   : 13 * 100 / 31  = 41.93548...
```

Consequência: o passo mínimo de duty é `100/31 = 3.2258 %`. A observação do operador no doc
02 (`27% → 30% → 34% → 37% → 40%`) tem passos de ~3.2 pp, ou seja, é a **contagem inteira
0..31 desta cadeia**, não uma variável contínua.

---

## 4. FATO — a rede de demanda completa (módulo `0x43xxx`)

```text
sub_43318  -> 0x3FB01C     demanda por pressão de A/C
sub_43488  -> 0x3FB03C     demanda por malha fechada de ECT
sub_44A78  -> 0x3FB0C0     demanda (subsistema não nomeado)
sub_44C1C  -> 0x3FB0D0     demanda (subsistema não nomeado)
sub_44F98  -> 0x3FB0E4     demanda (subsistema não nomeado)
sub_452A8  -> 0x3FB130     demanda (subsistema não nomeado)
      |
      v  max() + latch de histerese
sub_435D8  -> 0x3FB044     demanda arbitrada (0..31)
      |
      v  rampa / rate limit (tabela 0x15E4C0)
sub_43E38  -> 0x3FB098
      |
      v  escala 100/31
sub_43D78  -> 0x3FB0B8 (raw, DID 0x16AA) e 0x3FB0B0 (%)
      |
sub_F778   -> 0x3F9D6C  (DID 0x091F)
sub_F654   -> pwm_commit_sub_3264(0x306090)
```

`sub_6C6C0` é `max(a, b)` — FATO:

```text
6c6c0  fmr   f3, f1
6c6c4  fcmpu cr0, f3, f2
6c6c8  fmr   f1, f2
6c6cc  ble   locret_6C6D4
6c6d0  fmr   f1, f3
```

`sub_6C6DC` é `clamp(val, lo, hi)` com assinatura `(f1=lo, f2=val, f3=hi)` — FATO:

```text
6c6dc  fcmpu cr0, f2, f1
6c6e0  bge   loc_6C6EC
6c6e4  fmr   f0, f1        ; val < lo -> lo
6c6ec  fcmpu cr0, f3, f2
6c6f0  fmr   f0, f2
6c6f4  bge   loc_6C6FC
6c6f8  fmr   f0, f3        ; hi < val -> hi
```

---

## 5. FATO — `sub_43488` é malha fechada de ECT com setpoint calibrado

Registradores (deslocamentos decodificados dos bytes crus, não do texto do decompiler):

```text
r30 = r13-0x5128 = 0x3FAED8   ECT_F        (provado no doc 02)
r29 = r13-0x4FD0 = 0x3FB030   ECT_F atrasado (estado do filtro)
r28 = r13-0x4FDC = 0x3FB024   erro de temperatura (°F)
r10 = r13-0x4FE0 = 0x3FB020   índice do setpoint
r27 = r13-0x4FD4 = 0x3FB02C   estado do integrador
r26 = r13-0x4FD8 = 0x3FB028   termo derivativo
```

```text
434c8  lbz   r11, -0x5E44(r13)   ; 0x3FA1BC seleciona a fonte do índice
434d4  lfs   f13, -0x4CE4(r2)    ; 0x15E42C = 22.3        (índice fixo)
434e0  lfs   f12, -0x6A70(r13)   ; 0x3F9590               (índice variável)
434ec  addi  r3, r2, -0x4CF4     ; tabela 0x15E41C  índice -> setpoint °F
434f0  bl    interp1d_xy
434f8  stfs  f1, -0x4FC8(r13)    ; 0x3FB038 = setpoint
434fc  fsubs f1, f11, f1         ; erro = ECT_F - setpoint
043500 addi  r3, r2, -0x4CFC     ; tabela 0x15E414  erro -> demanda (termo P)
043508 bl    interp1d_xy
04350c stfs  f1, -0x4FCC(r13)    ; 0x3FB034 = termo P
043520 bl    sub_6C62C           ; 0x3FB030 = filtro de ECT_F, taxa 0x15E440 = 5.0
043550 fsubs f29, f29, f10       ; f29 = ECT_F - ECT_F filtrado  (derivada)
043538 fmuls f2, f9, f2          ; erro * Ki (0x15E43C = 0.03)
043540 fmuls f2, f2, f27         ; * dt
043548 fadds f2, f8, f2          ; + estado do integrador
043554 bl    sub_6C6DC           ; clamp(val, 0x15E438=0.0, 0x15E434=0.0)
043560 stfs  f1, 0(r27)          ; 0x3FB02C
043558 lbz   r10, -0x511D(r13)   ; 0x3FAEE3 = forçar demanda máxima
043568 lfs   f7, -0x4CCC(r2)     ; 0x15E444 = 31.0
04356c stfs  f7, -0x4FC4(r13)    ; 0x3FB03C = 31 (100%)
043574 lfs   f5, -0x4CE0(r2)     ; 0x15E430 = 210.0  (gate do termo derivativo)
04357c fcmpu cr0, f6, f5         ; ECT_F >= 210 ?
043590 addi  r3, r2, -0x4CEC     ; tabela 0x15E424  derivada -> demanda
0435a8 fadds f2, f2, f13         ; P + D
0435b0 fadds f2, f2, f12         ; + I
0435b8 bl    sub_6C6DC           ; clamp(soma, 0.0, 0x15E448 = 31.0)
0435bc stfs  f1, -0x4FC4(r13)    ; 0x3FB03C
```

### Tabelas e escalares reais

```text
0x15E41C  índice -> setpoint (°F)   x=[10, 20, 25, 28.5, 31.875]
                                    y=[205, 205, 205, 210, 210]
0x15E414  erro (°F) -> demanda      x=[0, 0.1, 2.5, 5, 7.5, 10, 12.5, 13.5]
                                    y=[0,   1,   4, 9,  15, 21,   28,   31]
0x15E424  derivada -> demanda       x=[0, 1.25, 2.5, 3.75, 5, 6.25, 7.5, 15.5]
                                    y=[0,   10,  20,   30, 31,  31,  31,  31]
0x15E42C = 22.3    índice fixo do setpoint
0x15E430 = 210.0   ECT_F mínimo para habilitar o termo derivativo
0x15E434 = 0.0     clamp superior do integrador
0x15E438 = 0.0     clamp inferior do integrador
0x15E43C = 0.03    ganho integral Ki
0x15E440 = 5.0     taxa do filtro de ECT_F
0x15E444 = 31.0    demanda forçada quando 0x3FAEE3 == 1
0x15E448 = 31.0    clamp superior da soma
```

### FATO — o termo integral está desativado nesta calibração

`clamp(val, lo=0.0, hi=0.0)` retorna sempre `0.0`. O integrador `0x3FB02C` é
matematicamente incapaz de acumular, apesar de `Ki = 0.03` estar presente. Isto **refuta**
a explicação mais óbvia para "duty subindo enquanto a temperatura cai" via windup de
integrador nesta função.

---

## 6. FATO — a arbitragem e o latch de histerese estão em `sub_435D8`

```text
043600 lbz   r11, -0x589F(r13)   ; 0x3FA761 = gate_src (doc 02)
04360c lbz   r10, -0x4EFC(r13)   ; 0x3FB104
043618 fmr   f29, f28            ; demanda = 0.0
043620 lbz   r9,  -0x4EFC(r13)   ; 0x3FB104 == 1 ?
04362c lfs   f29, -0x4EF8(r13)   ; demanda = 0x3FB108  (OVERRIDE DIRETO)
043634 lfs   f2,  -0x4FE4(r13)   ; 0x3FB01C
043638 lfs   f1,  -0x4F40(r13)   ; 0x3FB0C0
04363c bl    sub_6C6C0           ; max
043644 lfs   f1,  -0x4FC4(r13)   ; 0x3FB03C   (malha fechada de ECT)
043650 lfs   f1,  -0x4F1C(r13)   ; 0x3FB0E4
04365c lfs   f1,  -0x4F30(r13)   ; 0x3FB0D0
043668 lfs   f1,  -0x4ED0(r13)   ; 0x3FB130
043670 lbz   r8,  -0x4EF4(r13)   ; 0x3FB10C
043680 addi  r3, r2, -0x4CC0     ; tabela 0x15E450
04369c lfs   f1,  -0x39D4(r13)   ; 0x3FC62C = índice do threshold
0436a8 bl    interp1d_xy         ; thr = interp1d(0x15E450, 0x3FC62C)
0436ac lfs   f13, -0x4CB8(r2)    ; 0x15E458 = 1.0  (banda de histerese)
0436b0 fsubs f1, f1, f13         ; thr - 1
0436b4 fcmpu cr0, f29, f1
0436bc li    r0, 1
0436c0 stb   r0, 0(r30)          ; 0x3FB040 = 1   (LATCH: desliga)
0436d0 bl    interp1d_xy         ; thr novamente
0436d4 fcmpu cr0, f29, f1
0436dc li    r0, 0
0436e0 stb   r0, 0(r30)          ; 0x3FB040 = 0   (LATCH: libera)
0436f0 fmr   f29, f28            ; se latch==1 -> demanda = 0
0436f8 lfs   f3, -0x4CB4(r2)     ; 0x15E45C = 31.0
043700 bl    sub_6C6DC           ; clamp(demanda, 0.0, 31.0)
043704 stfs  f1, -0x4FBC(r13)    ; 0x3FB044
```

Lógica equivalente:

```text
se gate_src == 1 e 0x3FB104 == 0:
    demanda = 0
senão se 0x3FB104 == 1:
    demanda = 0x3FB108                       # override incondicional
senão:
    demanda = max(0x3FB01C, 0x3FB0C0, 0x3FB03C, 0x3FB0E4, 0x3FB0D0, 0x3FB130)
    se 0x3FB10C == 0: demanda = max(demanda, interp1d(0x15E450, 0.0))
    thr = interp1d(0x15E450, 0x3FC62C)
    se demanda <  thr - 1.0: 0x3FB040 = 1
    se demanda >= thr:       0x3FB040 = 0
    se 0x3FB040 == 1: demanda = 0
0x3FB044 = clamp(demanda, 0, 31)
```

Tabela do threshold:

```text
0x15E450  x = [0, 0, 30, 90, 120, 255]
          y = [4, 4,  4, 14,  19,  19]
```

**Este é o liga/desliga que os docs 05/08/09/10 procuraram e não acharam.** Não é um escalar
de ECT: é um threshold sobre a demanda arbitrada, indexado por `0x3FC62C`, com histerese de
1 contagem.

### HIPÓTESE — `0x3FC62C` é velocidade do veículo

Base: a tabela `0x15E450` sobe `4 → 14 → 19` conforme o índice vai a `90` e `120`, o que
reproduz a compensação por VSS descrita como prática de indústria (mais fluxo frontal exige
demanda maior para justificar acionar a ventoinha). `0x3FC62C` é lido por 85+ funções, o que
é compatível com um global de topo como velocidade.

DESCONHECIDO: prova direta da unidade de `0x3FC62C`. Não há escrita direta localizada na
faixa `0x0–0x100000`.

---

## 7. Casamento quantitativo com o comportamento medido

Com `0x3FA1BC != 1` → índice `= 0x3F9590`; com `0x3FA1BC == 1` → índice `= 22.3`, e
`interp1d(0x15E41C, 22.3) = 205.0 °F = 96.11 °C`.

Threshold de acionamento com `0x3FC62C = 0` (parado): `interp1d(0x15E450, 0) = 4`.

| Evento | Cálculo estático | Predição | Observado (doc 02) |
|--------|------------------|----------|--------------------|
| Liga | demanda >= 4 → erro = 2.5 °F | ECT = 207.5 °F = **97.5 °C** | dispara perto de 99 °C |
| Desliga | demanda < 3 → erro ≈ 1.7 °F | ECT = 206.7 °F = **96.9 °C** | cai para perto de 97 °C |
| Duty no stuck | demanda 13 → erro ≈ 6.67 °F | ECT = 211.7 °F = **99.8 °C** | 40% a **83–93 °C** |

As duas primeiras linhas fecham a banda de modulação `97–99 °C` a partir de calibração pura,
sem live. Isto é a validação mais forte de que `0x306090` — e não `0x306080` — é o canal da
ventoinha.

### FATO — a terceira linha é a contradição que resta

No stuck, a demanda vale 13 com ECT entre 83 e 93 °C. A malha fechada de ECT (`0x3FB03C`)
só produz 13 a 99.8 °C. Logo, **no stuck o vencedor do `max()` não é `0x3FB03C`**. O culpado
é obrigatoriamente um destes:

```text
0x3FB01C   sub_43318   pressão de A/C
0x3FB0C0   sub_44A78   sem tabela; só escalares e lógica
0x3FB0D0   sub_44C1C   sem tabela; só escalares e lógica
0x3FB0E4   sub_44F98   forçamento binário 0 -> 31 acima de limiar
0x3FB130   sub_452A8   ECT °C + 0x3FC62C
0x3FB108   override, habilitado por 0x3FB104
```

`sub_43318` é candidato de peso: lê ECT em °C (`0x43448: lfs f1, -0x692C(r13)`) e usa

```text
0x15E3F0  x = [116, 218, 247, 276, 305, 334]      (pressão)
          y = [4, 7.905, 12.152, 18.91, 27.59, 29.45]   (demanda 0..31)
```

Uma pressão de A/C que não cai (condensador, carga de gás, sensor) sustentaria demanda alta
**independentemente da ECT** — exatamente a assinatura observada. Isto permanece **HIPÓTESE**.

`sub_44F98` é o segundo candidato de peso (tabela só visível após a correção do resolvedor
2D, ver doc 14 §11):

```text
0x15E578  x = [0, 1500, 2000, (padding)]
          y = [0,    0,   31, (padding)]
```

Salto direto de `0` para **31 = 100%** ao cruzar `2000`, sem histerese própria e sem
dependência de ECT. Se `2000` for pressão de alta do A/C em kPa (20 bar), este é o caminho
mais curto para duty travado alto com o motor esfriando. **HIPÓTESE.**

`sub_452A8` lê ECT em °C e também `0x3FC62C` em `0x45318` — o **mesmo** índice do threshold
de histerese de `sub_435D8`, o que reforça a leitura de `0x3FC62C` como velocidade.

### FATO — nenhum mapa 2D participa do controle da ventoinha

Varredura dos 149 mapas 2D por saída no domínio `0..31`: os consumidores são `sub_20CD8`,
`sub_31118`, `sub_324D8`, `sub_379A8`, `sub_3D1C8` e `sub_40808`. Nenhuma função do módulo
`0x43xxx`/`0x44xxx` chama o interpolador 2D. A rede de demanda da ventoinha é **inteiramente
1D**: não existe mapa `ECT × algo → duty` neste firmware.

### DESCONHECIDO — `0x3FB104`, `0x3FB108`, `0x3FB10C`

Estas três células são **lidas apenas em `sub_435D8`** e **não têm nenhuma escrita direta**
na faixa `0x0–0x100000`. `0x3FB104 == 1` faz a demanda ser copiada de `0x3FB108` sem passar
por nenhuma arbitragem ou latch. É um caminho de override forçado com produtor não
identificado (escrita indireta por ponteiro, tabela de init, ou código fora da faixa).

---

## 8. Próximo passo de maior ROI

Um único log UDS `0x23` resolve a atribuição de culpa, porque a rede toda é RAM legível:

```text
0x3FB01C  demanda A/C
0x3FB03C  demanda malha fechada ECT
0x3FB0C0  0x3FB0D0  0x3FB0E4  0x3FB130   demandas restantes
0x3FB044  demanda arbitrada
0x3FB040  latch de histerese
0x3FB104  0x3FB108  0x3FB10C             override
0x3FB098  demanda rampada
0x3FB0B8  raw 0..31        (= DID 0x16AA)
0x3FB0B0  percentual
0x3FB038  setpoint em °F
0x3FB024  erro em °F
0x3FC62C  índice do threshold
0x3FAED8  ECT_F
0x3FAEE3  força 31
0x3FA1BC  fonte do setpoint
```

Qualquer amostra no stuck aponta o vencedor do `max()` sem ambiguidade. Não é mais busca:
é leitura de seis células.

---

## 9. Resumo Executivo BRUTAL

- **Provado:** o formato dos descritores de interpolação foi decodificado no assembly
  (`0x6C3A0`, `0x6C478`) e 330 tabelas de calibração real foram dumpadas mecanicamente
  (`logs/cal_tables_sweep.json`). Validação: as curvas de sensor volt→°F saíram coerentes.
- **Provado:** `0x3F8054` é **rotação alvo em rpm**, não duty de ventoinha — comparado
  diretamente contra RPM `0x3FA754` com histerese em `sub_42688` (`0x426C4`–`0x426FC`) e
  alimentado por tabelas `°C → 750/800/850 rpm` (`0x15DE24`, `0x15DE34`). O doc 11 perseguiu
  a arbitragem de marcha lenta do motor achando que era ventoinha. Toda a §4–§6 e o caminho
  C do doc 11 estão mortos.
- **Provado:** o duty da ventoinha vive num domínio inteiro de 5 bits.
  `0x3FB0B0 = 0x3FB0B8 * 100 / 31` (`0x43E10`–`0x43E24`), reproduzindo o live
  `13 → 41.9355` e explicando os passos de 3.2 pp vistos pelo operador.
- **Provado:** existe uma rede de demanda completa em `0x43xxx` com seis entradas
  `max()`-arbitradas, rampa, e um **latch de histerese de 1 contagem** contra threshold
  tabelado (`0x15E450`) em `sub_435D8` — o liga/desliga que quatro documentos anteriores
  procuraram no lugar errado.
- **Provado:** `sub_43488` é malha fechada de ECT com setpoint **205 °F = 96.1 °C**
  (`0x15E41C` @ 22.3) e tabela P `erro → demanda` (`0x15E414`). Isso prediz liga a
  **97.5 °C** e desliga a **96.9 °C** — fecha a banda `97–99 °C` medida, **a partir de
  calibração pura**. Esta é a evidência mais forte de que o canal físico da ventoinha é
  `0x306090` (via `sub_F654`), e não `0x306080`/`sub_15270`, onde os docs 05/09/10 gastaram
  todo o esforço.
- **Provado:** o termo integral de `sub_43488` está **hard-desativado** —
  `clamp(val, 0.0, 0.0)` em `0x43554`, apesar de `Ki = 0.03`. Windup de integrador **nesta
  função** está descartado como causa do stuck.
- **Aberto e acionável:** a demanda 13 observada a 83–93 °C é impossível pela malha de ECT
  (exigiria 99.8 °C). O vencedor do `max()` no stuck é outra entrada — com `0x3FB01C`
  (pressão de A/C, `sub_43318`) como candidato principal — ou o override não rastreado
  `0x3FB104`/`0x3FB108`, que não tem produtor identificado e ignora latch e arbitragem.
- **Se nada for feito:** o patch continuará sendo chutado no atuador errado. O clamp
  proposto no doc 02 (`strat_out` / `*obj.en` em `sub_15270`) atua num canal que a evidência
  agora indica não ser a ventoinha, e não teria efeito nenhum sobre o overcooling.
