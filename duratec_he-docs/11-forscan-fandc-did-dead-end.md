# 11 — FORScan `FANDC`: dead end `0x1165` e próximos caminhos

**Data:** 2026-08-21  
**Firmware:** `9U75GB.ELMConfig_realcal_IDA_aligned.bin`  
**Escopo:** investigação do backend diagnóstico que FORScan exporta como `FANDC(%)` / `FANVAR(%)`.

---

## 1. Achado principal

### FATO

`DID 0x1165` não é o backend real de `FANDC`.

Evidência no bloco de descritores:

```text
0x144850: 000c01630202020b0015c0a8003fa754
0x144860: 116503630202020b0015c0a8003fa754
```

Interpretação objetiva:

- EA `0x144850`: descritor `0x000C` aponta para `0x3FA754`.
- EA `0x144860`: descritor `0x1165` aponta para o mesmo `0x3FA754`.
- `0x000C` é o PID OBD de RPM do motor.
- Payload live informado: `22 1165 -> 0x0D75`.
- Conversão RPM padrão: `0x0D75 / 4 = 861.25 rpm`.
- RAM live informada: `0x3FA754 = 0x445741E8`, float big-endian ~= `861`.

Impacto no objetivo:

- `0x1165/0x3FA754` fica descartado como `FANDC`.
- A cadeia `0x3041DC -> sub_95C0 -> 0x3F9C54 -> sub_30E98 -> 0x3FA754` é cadeia de RPM/captura, não duty de ventoinha.

---

## 2. O que foi progresso útil

### FATO

O serviço diagnóstico/tabela DID foi localizado e validado estruturalmente:

- Dispatcher/resolução de DID: `sub_20118`, busca binária na tabela de descritores.
- Tabela principal: região `0x141298..0x146800`.
- Descritores de 16 bytes observados com DID, flags/tipo, ponteiro de calibração/conversão e endereço RAM final.

Descritores úteis já confirmados:

```text
0x144850: DID/PID 0x000C -> 0x3FA754  (RPM)
0x144860: DID     0x1165 -> 0x3FA754  (alias RPM, não FANDC)
0x1463F0: DID     0x1158 -> 0x3F80FC
0x146400: DID     0x1159 -> 0x3F8100
0x143CC0..0x143D60: DID 0x1631 / 0x1605..0x1608 -> 0x3FA50C/14..17 e 0x3F9630..33
```

### FATO

Varredura por ponteiros diretos para células de fan conhecidas não encontrou DID direto para:

```text
0x3FAAA8  strat_out
0x3FAA78  duty_ch0
0x3FA290
0x3FA720  en_aux
0x3F9EFC  cmd_pwm
0x3F9EE4  en_hw
0x3F9F00  outb
```

Impacto no objetivo:

- O FORScan `FANDC(%)` não foi localizado por simples lookup de descritor `0x22 -> RAM`.
- Hipótese com maior ROI: `FANDC` é calculado pelo FORScan a partir de outro PID composto, arquivo de configuração, ou rotina proprietária de scaling.

---

## 3. Cadeia física permanece a referência

### FATO

A cadeia física documentada no doc 05/doc 10 não mudou:

```text
sub_15270
  -> mode_hw 0x3FA51E != 0 -> sub_3464 -> 0x306086
  -> mode_hw 0x3FA51E == 0 -> sub_3264 -> 0x306080
```

Fatos já preservados:

- `sub_15270` é o único driver conhecido do canal da ventoinha.
- `outb=1` significa OFF no caminho PWM/discreto documentado.
- UDS `0x23` recusa leitura direta de `0x306080/0x306086`.
- Sombras RAM já observadas não discriminam OFF físico vs stuck ON.

Impacto no objetivo:

- Sem o DID real de FORScan ou sniff do tráfego, não há base para afirmar que `FANDC(%)` mostrado na UI é uma célula específica do PCM.

---

## 4. Sniff J2534: `FANDC` identificado como DID `0x1135`

### FATO

Comparação entre `pcm-222.txt` e `pcm_sniffing.txt` isola um request extra no loop do FORScan:

`pcm-222.txt` loop-base:

```text
L1097: 00 00 07 e0 22 09 1f  -> L1109: 00 00 07 e8 62 09 1f 2f 98
L1116: 00 00 07 e0 22 16 aa  -> L1128: 00 00 07 e8 62 16 aa 0c
L1135: 00 00 07 e0 22 16 30  -> L1147: 00 00 07 e8 62 16 30 00
```

`pcm_sniffing.txt` com PID extra selecionado:

```text
L4577: 00 00 07 e0 22 11 35  -> L4589: 00 00 07 e8 62 11 35 34
L4596: 00 00 07 e0 22 09 1f  -> L4608: 00 00 07 e8 62 09 1f 2d 40
L4615: 00 00 07 e0 22 16 aa  -> L4627: 00 00 07 e8 62 16 aa 0b
L4634: 00 00 07 e0 22 16 30  -> L4646: 00 00 07 e8 62 16 30 00
```

Interpretação objetiva:

- `DID 0x1135` aparece no loop `pcm_sniffing.txt`.
- `DID 0x1135` não aparece no loop-base equivalente de `pcm-222.txt`.
- Resposta `62 11 35 34` retorna payload bruto `0x34`.
- `0x34 * 100 / 128 = 40.625%`.
- Esse valor bate com o `FANDC(%)` exportado nos CSVs, por exemplo `pcm2.csv` inicia em `40.58%`.

Impacto no objetivo:

- `FANDC(%)` do FORScan está identificado no transporte como `22 11 35`.
- Backend RAM/função de `DID 0x1135` foi mapeado após retorno do IDA MCP: `0x3F8054`.
- A escala observada é `percent = raw * 100 / 128`.

### HIPÓTESE

`DID 0x1135` é um byte escalado em 7 bits para duty percentual.

Base:

```text
raw 0x34 = 52
52 / 128 * 100 = 40.625
FORScan observado ~= 40.58
```

---

## 5. Backend de `DID 0x1135`

### FATO

`DID 0x1135` está no ROM fora da faixa principal inicialmente varrida.

Descritor:

```text
EA 0x14D59C:
1135036301fc020b0015c0a8003f8054
```

Interpretação objetiva:

- DID: `0x1135`.
- Flags/tipo observados: `0x0363 0x01FC 0x020B`.
- Conversor/calibração: `0x15C0A8`.
- Backend RAM: `0x3F8054` (`r13 - 0x7FAC`).

### FATO

`0x3F8054` é escrito por `sub_3F018`.

Trecho relevante:

```text
0x3F030: addi r31, r13, -0x7FAC       ; r31 = 0x3F8054
0x3F050: lfs  f12, 0(r31)             ; valor atual FANDC backend
0x3F054: lfs  f13, 0(r3)              ; r3 = r13-0x7DC8 = 0x3F8238
...
0x3F150: stfs f0, 0(r31)              ; override com 0x3F8014 em janela específica
...
0x3F158: lfs  f3, -0x7DB0(r13)
0x3F15C: lfs  f2, 0(r3)               ; origem 0x3F8238
0x3F160: lfs  f1, 0(r31)              ; estado atual 0x3F8054
0x3F164: bl   sub_6C62C               ; filtro/rampa
0x3F168: stfs f1, 0(r31)              ; grava 0x3F8054
```

Interpretação objetiva:

- `sub_3F018` atualiza o backend de `FANDC`.
- Entrada principal: `0x3F8238` (`r13 - 0x7DC8`).
- Estado filtrado: `0x3F8054`.
- Há um override por `0x3F8014` (`r13 - 0x7FEC`) se `0x3F8014 > 0x3F8054` e `< 0x3FA770`.
- `0x3FA770` entra como limite/comparador, mas `FANDC` não é simplesmente `0x3FA770`.

### FATO

`0x3F8238` é escrito por `sub_3EE18`.

Trecho relevante:

```text
0x3EE3C: addi r29, r13, -0x7FEC       ; 0x3F8014
0x3EE44: addi r27, r13, -0x7DC4       ; 0x3F823C
...
0x3EF44..0x3EF6C: seleciona maior valor entre 11 candidatos locais
...
0x3EFF8: stfs f29, -0x7DC8(r13)       ; grava 0x3F8238
0x3EFFC: stb  r7, -0x7DC0(r13)        ; grava índice/causa em 0x3F8240
0x3F000: bl   sub_3F018               ; filtra para 0x3F8054
```

Interpretação objetiva:

- `sub_3EE18` escolhe um máximo entre múltiplos candidatos de demanda.
- O resultado bruto vai para `0x3F8238`.
- `sub_3F018` converte/filtra esse bruto para o backend diagnóstico `0x3F8054`.

Impacto no objetivo:

- `FANDC` do FORScan está ligado a uma cadeia de demanda agregada/filtrada, não diretamente ao registrador PWM `0x306080`.
- Próximo alvo estático de maior ROI é nomear os 11 candidatos reunidos em `sub_3EE18`.

### FATO

Lista objetiva dos candidatos carregados por `sub_3EE18` antes do máximo em `0x3EF44..0x3EF6C`:

```text
idx  RAM        carga em sub_3EE18   produtor direto observado
0    0x3FADD4   lfs -0x522C(r13)     sub_3F2C8
1    0x3FB000   lfs -0x5000(r13)     sub_42CBC escreve por ponteiro
2    0x3FADD0   lfs -0x5230(r13)     sub_3F2C8
3    0x3FADC8   lfs -0x5238(r13)     sub_3F488
4    0x3FADC4   lfs -0x523C(r13)     sub_3F3A0
5    0x3FADC0   lfs -0x5240(r13)     sub_3F3A0
6    0x3FADB8   lfs -0x5248(r13)     sub_3F488
7    0x3FADB0   stfs via r28         sub_3EE18 interno
8    0x3F8014   lfs -0x7FEC(r13)     sub_763C
9    0x3FAD80   lfs -0x5280(r13)     sub_3F3A0
10   0x3FADAC   lfs -0x5254(r13)     sub_3F3A0
```

Trecho seletor:

```text
0x3EF44: slwi r10, r7, 2
0x3EF48: lfsx f0, r10, r11        ; candidato local[idx]
0x3EF4C: fcmpu cr0, f0, f29
0x3EF50: ble loc_3EF60
0x3EF54: lbzx r8, r31, r7         ; código/causa para idx
0x3EF58: fmr f29, f0              ; novo máximo
0x3EF5C: stb r8, 0(r30)           ; causa selecionada
...
0x3EFF8: stfs f29, -0x7DC8(r13)   ; 0x3F8238
0x3EFFC: stb r7, -0x7DC0(r13)     ; 0x3F8240
```

Interpretação objetiva:

- `0x3F8238` é o maior candidato calculado em `sub_3EE18`.
- `0x3F8240` não é o índice `0..10`; é o código/causa lido de `0x3F8CB8 + idx`.
- O próximo log útil deve ler todos os 11 candidatos, `0x3F8238`, `0x3F8240` e `0x3F8054`.

HIPÓTESE:

- O stuck em `FANDC ~= 40%` será explicado pelo candidato que permanece maior no momento do stuck.
- Sem log dos 11 candidatos, apontar qual subsistema causa a demanda ainda é especulação.

---

## 6. Live probe 2026-08-21: demanda diagnóstica sem disparo físico

### FATO

Probe live com `scripts/pcm_did_probe.py --port /dev/ttyUSB0 --baud 38400 --loop --interval 1` enquanto o motor estava ligado confirmou o backend real de `FANDC` e o candidato vencedor dentro de `sub_3EE18`.

Correção operacional: a ventoinha estava plugada, mas não disparou fisicamente nesse probe. Portanto, este bloco não prova a causa do stuck físico; ele prova uma demanda diagnóstica presente sem atuação física observada.

Bloco representativo:

```text
22 1135 forscan_fandc_raw        did=2e ram@0x3F8054=443b8000
23 3F8054 forscan_fandc          raw=443b8000 value=750
23 3F8238 fandc_raw_pick         raw=443b8000 value=750
23 3F8240 fandc_pick_idx         raw=0d value=13
23 3FADD4 fandc_cand_00          raw=00000000 value=0
23 3FB000 fandc_cand_01          raw=442f0000 value=700
23 3FADD0 fandc_cand_02          raw=443b8000 value=750
23 3FADC8 fandc_cand_03          raw=00000000 value=0
23 3FADC4 fandc_cand_04          raw=00000000 value=0
23 3FADC0 fandc_cand_05          raw=00000000 value=0
23 3FADB8 fandc_cand_06          raw=00000000 value=0
23 3FADB0 fandc_cand_07          raw=00000000 value=0
23 3F8014 fandc_cand_08          raw=00000000 value=0
23 3FAD80 fandc_cand_09          raw=00000000 value=0
23 3FADAC fandc_cand_10          raw=00000000 value=0
```

Interpretação objetiva:

- `DID 0x1135` retornou payload `0x2E`; pela escala já validada, `0x2E * 100 / 128 = 35.9375%`.
- O backend diagnóstico `0x3F8054` estava em float `750`.
- A origem bruta `0x3F8238` também estava em float `750`.
- Entre os 11 candidatos de `sub_3EE18`, o maior valor lido foi `0x3FADD0 = 750`.
- `0x3F8240 = 0x0D` é código/causa selecionado, não índice linear `0..10`.
- `0x3FB000 = 700` estava alto, mas perdeu para `0x3FADD0 = 750`.

Impacto no objetivo:

- Este probe não deve ser usado como evidência de causa do stuck físico.
- Ele ainda prova que o backend `FANDC` do FORScan estava reportando demanda via `0x3FADD0` naquele instante.
- O próximo alvo estático continua sendo decompor `sub_3F2C8` e seus inputs/tabelas, mas a conclusão física exige capturar o momento real de disparo/stuck ou medir o fio.

### FATO

`sub_3F2C8` escreve duas saídas usadas por `sub_3EE18`:

```text
0x3F30C: lfs  f1, 0(r30)              ; r30 = r13-0x692C = 0x3F96D4
0x3F310: addi r3, r2, -0x52DC
0x3F314: bl   interp1d_xy
0x3F318: stfs f1, 0(r29)              ; r29 = r13-0x522C = 0x3FADD4
...
0x3F370: lfs  f1, 0(r30)              ; 0x3F96D4
0x3F374: addi r3, r2, -0x52EC
0x3F378: bl   interp1d_xy
0x3F37C: stfs f1, -0x5230(r13)        ; 0x3FADD0
```

Interpretação objetiva:

- A saída que venceu no live probe é `0x3FADD0`.
- `0x3FADD0` vem de `interp1d_xy(input=0x3F96D4, table=r2-0x52EC)` ou da tabela alternativa `r2-0x52E4`, dependendo do byte `r13-0x51E7`.
- `sub_3F2C8` consulta também `r13-0x42C4` e `r13-0x42C8` antes de habilitar/zerar parte da lógica.

HIPÓTESE:

- `0x3FADD0` representa uma demanda calibrada por tabela, não um feedback físico do fan plug.
- A demanda diagnóstica observada vem de uma condição upstream que mantém `0x3F96D4` e/ou a seleção de tabela em ponto que interpola para `750`.

DESCONHECIDO:

- Nome físico de `0x3F96D4`.
- Conteúdo semântico das tabelas `r2-0x52EC` e `r2-0x52E4`.
- Condição exata que define `r13-0x51E7`.

---

## 7. Live stuck 2026-08-21: sinais que realmente mudaram

### FATO

Durante o evento marcado pelo operador como fan ativo/stuck, `FANDC` permaneceu fixo, mas dois DIDs do loop do FORScan mudaram.

Antes/sem fan físico observado:

```text
22 091F forscan_loop_091f  did=0000
22 16AA forscan_loop_16aa  did=00
22 1135 forscan_fandc_raw  did=2e
23 3F8054 forscan_fandc    value=750
23 3F8240 fandc_pick_idx   value=13
23 3FADD0 fandc_cand_02    value=750
```

Fan ativo/stuck:

```text
22 091F forscan_loop_091f  did=2b6a..2f7c
22 16AA forscan_loop_16aa  did=0b..0c
22 1135 forscan_fandc_raw  did=2e
23 3F8054 forscan_fandc    value=750
23 3F8240 fandc_pick_idx   value=13
23 3FADD0 fandc_cand_02    value=750
```

Temperatura no mesmo trecho:

```text
ECT did caiu de 0x67 para 0x5b..0x5d enquanto a ventoinha permanecia ativa.
```

Interpretação objetiva:

- `DID 0x1135`/`FANDC` não discrimina fan OFF, fan ON normal, nem stuck.
- `0x3FADD0`, `0x3F8238`, `0x3F8054` e `0x3F8240` permaneceram constantes durante o stuck.
- `DID 0x091F` e `DID 0x16AA` são os sinais diagnósticos que acompanharam o fan ativo/stuck.

### FATO

Segundo live com logger atualizado, durante stuck físico já ativo. Observação operacional: o carro não esfriou o suficiente para partir de estado limpo/OFF; portanto este segundo live não captura a transição OFF -> ON, apenas o estado stuck já estabelecido.

```text
22 1135 forscan_fandc_raw     did=2e..2f
22 091F forscan_pwm_091f      did=333f..338f  ram@0x3F9D6C ~= 0.399..0.402
22 16AA forscan_pwm_src_16aa  did=0d          ram@0x3FB0B8 = 13
22 1139 ect_f_control         did=0x54 -> 0x53

23 3F8054 forscan_fandc       ~= 752
23 3F8238 fandc_raw_pick      ~= 752
23 3F8240 fandc_pick_idx      = 1
23 3F9D6C pwm090_did_091f     ~= 0.40
23 3FB0B8 pwm090_src_16aa     = 13
23 3FB0B0 pwm090_scaled       = 41.9355
23 3FB098 pwm090_ramped       = 13
23 3F9419 pwm090_mode         = 2
23 3FB0AF pwm090_flag_af      = 1
23 3FB0B4 pwm090_flag_b4      = 1
23 3FA4B7 pwm090_gate_b7      = 0
23 3FA4B8 pwm090_gate_b8      = 0
23 3FB134 pwm090_gate_134     = 0
```

Interpretação objetiva:

- `0x16AA` expõe `0x3FB0B8 = 13`.
- `0x3FB0B8 = 13` passa por escala para `0x3FB0B0 = 41.9355`.
- `0x3FB0B0` alimenta `0x3F9D6C ~= 0.40`.
- `0x091F` retorna `0x333f..0x338f`, compatível com backend float `0x3F9D6C ~= 0.40` após conversão diagnóstica.
- Durante esse segundo stuck, `FANDC` subiu só marginalmente (`0x2e..0x2f`), enquanto a cadeia `0x16AA/0x091F` ficou claramente ativa.

### FATO

Descritores mapeados no IDA:

```text
EA 0x1409A8:
09 1f 03 63 02 0f 02 0b 00 15 c0 a8 00 3f 9d 6c

EA 0x14E6D8:
16 aa 03 63 01 00 02 0b 00 15 c0 a8 00 3f b0 b8
```

Interpretação objetiva:

- `DID 0x091F -> RAM 0x3F9D6C`.
- `DID 0x16AA -> RAM 0x3FB0B8`.
- Ambos usam conversor/calibração `0x15C0A8`.

### FATO

`0x3F9D6C` é escrito por `sub_F778` e `sub_FABC`; `sub_F654` consome `0x3F9D6C` para commit PWM:

```text
0xF6E0: lis  r3, 0x30
0xF6E4: addi r3, r3, 0x6090       ; 0x306090
0xF6E8: lwz  r4, -0x77D0(r2)
0xF6EC: lfs  f1, -0x6294(r13)     ; 0x3F9D6C
0xF6F0: lfs  f2, -0x77C8(r2)
0xF6F4: li   r5, 0xEE
0xF6F8: bl   pwm_commit_sub_3264
```

`sub_F778` calcula `0x3F9D6C` a partir de `0x3FB0B0`:

```text
0xF810: lfs  f13, -0x4F50(r13)    ; 0x3FB0B0
0xF814: lfs  f12, -0x778C(r2)
0xF81C: fmuls f13, f13, f12
0xF824: stfs f13, -0x6294(r13)    ; 0x3F9D6C
```

`sub_FABC` também pode zerar/sobrescrever `0x3F9D6C`:

```text
0xFAE0: lfs  f13, -0x7794(r2)
0xFAF8: stfs f13, -0x6294(r13)    ; 0x3F9D6C
```

Impacto no objetivo:

- `DID 0x091F` não é só diagnóstico; ele reflete uma célula usada diretamente em commit PWM para `0x306090`.
- Este é o primeiro vínculo live+estático entre fan ativo/stuck e uma cadeia de commit PWM diferente da cadeia inicial `0x306080/0x306086`.

### FATO

`0x3FB0B8` é escrito por `sub_43D78`:

```text
0x43D90: addi r30, r13, -0x4F68    ; 0x3FB098
...
0x43E10: lfs   f0, 0(r30)
0x43E14: fmuls f9, f0, f9
0x43E1C: fdivs f9, f9, f8
0x43E20: stfs  f0, -0x4F48(r13)   ; 0x3FB0B8
0x43E24: stfs  f9, -0x4F50(r13)   ; 0x3FB0B0
```

Interpretação objetiva:

- `DID 0x16AA -> 0x3FB0B8`.
- `0x3FB0B8` e `0x3FB0B0` são par float bruto/escalado produzido por `sub_43D78`.
- `0x3FB0B0` alimenta `sub_F778`, que por sua vez escreve `0x3F9D6C`, backend de `DID 0x091F`.

### FATO

`sub_43E38` é filtro/rampa sobre `0x3FB098`, usando taxa/ganho em `0x3FB094`:

```text
0x43E58: addi r30, r13, -0x4F68    ; 0x3FB098
0x43E5C: addi r29, r13, -0x4F6C    ; 0x3FB094
0x43E60: lfs  f29, 0(r30)
0x43E64: addi r3, r2, -0x4C50
0x43E6C: bl   interp1d_xy
...
0x43EA4: bl   sub_6C6DC
0x43EAC: lfs  f4, -0x4C44(r2)
0x43EB0: lfs  f3, 0(r29)
0x43EB4: lfs  f2, -0x4F64(r13)
0x43EB8: lfs  f1, 0(r30)
0x43EBC: bl   sub_6C62C
0x43EC0: stfs f1, 0(r30)           ; atualiza 0x3FB098
```

`sub_43ED8` atualiza flags em função do modo `0x3F9419` e do valor escalado `0x3FB0B0`:

```text
0x43EF4: addi r9, r13, -0x6BE7     ; 0x3F9419
0x43F04: lfs  f12, -0x4F50(r13)    ; 0x3FB0B0
...
0x43F20: stb  r0, 0(r5)            ; 0x3FB0B4
0x43F24: stb  r0, 0(r6)            ; 0x3FB0AF
...
0x43F6C: lbz  r10, -0x5B49(r13)    ; 0x3FA4B7
0x43F98: lbz  r8, -0x5B48(r13)     ; 0x3FA4B8
```

Interpretação objetiva:

- `0x3F9419` é estado/mode selector compartilhado por `sub_43798`, `sub_43ED8` e `sub_F654`.
- `0x3FB0B0` é comparado contra thresholds calibrados e dirige flags `0x3FB0B4`/`0x3FB0AF`.
- `0x3FA4B7` e `0x3FA4B8` entram como gates externos da lógica.

Impacto no objetivo:

- Cadeia objetiva nova:

```text
sub_168D4 scheduler
  -> sub_43728
     -> sub_43D78
        -> 0x3FB0B8 / DID 0x16AA
        -> 0x3FB0B0
  -> sub_F654
     -> sub_F778
        -> 0x3F9D6C / DID 0x091F
     -> pwm_commit_sub_3264(0x306090)
  -> fan_output_driver_sub_15270
     -> 0x306080/0x306086
```

Forma compacta:

```text
sub_43D78
  -> 0x3FB0B8 / DID 0x16AA
  -> 0x3FB0B0
  -> sub_F778
  -> 0x3F9D6C / DID 0x091F
  -> sub_F654
  -> pwm_commit_sub_3264(0x306090)
```

DESCONHECIDO:

- Qual atuador físico é `0x306090`.
- Se `0x306090` é o fan real no hardware deste PCM ou um canal correlato.
- Se `0x16AA`/`0x091F` são exatamente `FANVAR/FANVAR_F` do FORScan.

---

## 8. Caminhos restantes

### Caminho A — Decompor `sub_3F2C8`

FATO:

- O live probe isolou `0x3FADD0` como candidato vencedor da demanda diagnóstica naquele instante.
- `0x3FADD0` é escrito por `sub_3F2C8`.

Alvo prático:

- Identificar produtor de `0x3F96D4`.
- Dump das tabelas referenciadas por `r2-0x52EC` e `r2-0x52E4`.
- Identificar quem escreve `r13-0x51E7`, `r13-0x42C4` e `r13-0x42C8`.
- Correlacionar `0x3F96D4`, `0x3FADD0`, `0x3F8240` em novo log somente se a análise estática não fechar a assinatura.

### Caminho B — Sniff J2534 via DLL shim

FATO:

- Já existe sniffer J2534 via DLL shim disponível fora deste repo/ambiente.
- O request de `FANDC` agora está identificado como `22 11 35`.

Alvo prático:

- Rodar FORScan com a DLL shim.
- Selecionar o mínimo de PIDs possível:

```text
DSDRPM
FANDC
FANVAR
FANVAR_F
```

- Capturar chamadas J2534 relevantes:

```text
PassThruConnect
PassThruStartMsgFilter
PassThruWriteMsgs
PassThruReadMsgs
```

- Salvar timestamp, CAN ID, payload, direção e nome da thread/processo se a shim expuser.

Comparação esperada:

```text
DSDRPM conhecido: backend 0x3FA754 / PID 0x000C / resposta escalada como RPM
FANDC desconhecido: request que aparece somente quando FANDC está selecionado
FANVAR desconhecido: request que aparece somente quando FANVAR está selecionado
```

Resultado útil:

- Testar `0x1135` no `pcm_did_probe.py` junto com os DIDs do loop.
- Se aparecer serviço diferente (`01`, `21`, `22`, `23`, vendor-specific), mapear o serviço antes de inferir RAM.
- Se nenhum request exclusivo aparecer para `FANDC`, FORScan calcula localmente a partir de PIDs já lidos.

### Caminho C — Mapear candidatos restantes de `sub_3EE18`

FATO:

- `sub_3EE18` monta uma lista local de 11 floats e escolhe o maior.
- A causa selecionada é gravada em `0x3F8240`.

Alvo prático:

- Nomear cada entrada da lista local em `sub_3EE18`:

```text
0x3FADD4 0x3FB000 0x3FADD0 0x3FADC8 0x3FADC4 0x3FADC0
0x3FADB8 0x3FADB0 0x3F8014 0x3FAD80 0x3FADAC
0x3F8238  bruto selecionado
0x3F8240  código/causa selecionada
0x3F8054  FANDC filtrado/diagnóstico
```

Resultado esperado:

- Identificar qual candidato mantém `FANDC` em ~40%.
- Separar demanda térmica real, A/C, torque, proteção ou fallback.

### Caminho D — Configuração interna do FORScan

FATO:

- O CSV exporta nomes `FANDC(%)`, `FANVAR(%)`, `FANVAR_F`, mas não expõe DID.

HIPÓTESE:

- FORScan mantém banco local de PIDs por estratégia/PCM, com mapeamento nome -> serviço -> DID/PID -> fórmula.

Alvo prático:

- Procurar no laptop Windows por arquivos de configuração/cache do FORScan que contenham strings:

```text
FANDC
FANVAR
9U75
ESU-411
PCM
```

Se aparecer mapeamento textual/binário simples, extrair:

```text
service
request bytes
response bytes
formula/scaling
```

### Caminho E — Sniff serial/CAN sem J2534 shim

FATO:

- Este caminho é redundante se a DLL shim J2534 já captura `PassThruWriteMsgs`/`PassThruReadMsgs`.

Alvo prático:

- Capturar tráfego do adaptador enquanto apenas `FANDC`, `FANVAR` e `DSDRPM` estão selecionados.
- Comparar requests repetidos:

```text
DSDRPM conhecido: PID/DID 0x000C / backend 0x3FA754
FANDC desconhecido: request a isolar
FANVAR desconhecido: request a isolar
```

Resultado esperado:

- Se `FANDC` for `22 xxxx`, testar `xxxx` no `pcm_did_probe.py`.
- Se for serviço diferente de `0x22`, mapear separadamente.
- Usar só se a shim J2534 não registrar payload CAN/ISO-TP com clareza.

### Caminho F — RE do executável FORScan

FATO:

- É o caminho mais pesado.

ROI:

- Só vale depois de falhar sniff J2534 e config/cache.

Alvos:

```text
strings: FANDC, FANVAR, 9U75, ESU, PCM
referências cruzadas para tabelas de PID
fórmulas de scaling próximas ao nome do PID
```

---

## 9. Resumo Executivo BRUTAL

> **Atualização 2026-08-22 (doc 12):** `0x3F8054` / tabela `r2−0x52EC` (`0x15DE24`) **não é duty de fan**. Eixo °C → saída **750/800/850 RPM**; `sub_42688` compara `0x3F8054` contra RPM `0x3FA754`. O “%” do FORScan é rótulo falso.

- **Provado:** `0x1165` não é `FANDC`; é alias de RPM, mesmo backend de `0x000C` (`0x144850`, `0x144860`, `0x3FA754`, live `0x0D75 / 4 = 861.25`).
- **Provado:** `FANDC` no sniff J2534 é `22 11 35`; resposta `0x34` escala para `40.625%` por `raw*100/128` (`pcm_sniffing.txt:L4577-L4589`) — **scaling de UI**, não unidade interna.
- **Provado:** `DID 0x1135` aponta para `0x3F8054` (`0x14D59C`), escrito por `sub_3F018`; origem bruta `0x3F8238` é escolhida por `sub_3EE18` entre 11 candidatos.
- **Provado (doc 12):** descritor `0x15DE24` (`r2−0x52EC`) → `0x14D3C0`: pares **(20→800), (40..104→750), (120→850)** = **RPM alvo vs temperatura**.
- **Provado (doc 12):** `sub_42688` soma offsets TOC a `0x3F8054` e compara com **`0x3FA754` (RPM)** sob histerese → `0x3F8054` é **setpoint de rotação**, não comando de ventoinha.
- **Provado:** live probe com motor ligado, sem disparo físico da ventoinha, isolou o vencedor da demanda diagnóstica naquele instante: `0x3FADD0 = 750`, candidato 2 de `sub_3EE18`; `0x3F8238 = 750`, `0x3F8054 = 750`, `0x3F8240 = 0x0D` — valor coerente com o patamar **750 RPM** da tabela.
- **Provado:** `0x3FADD0` é escrito por `sub_3F2C8` via `interp1d_xy` usando entrada `0x3F96D4` e tabela `r2-0x52EC`/`r2-0x52E4`.
- **Provado:** no stuck físico, `FANDC` ficou fixo (`0x1135=0x2E`, `0x3F8054=750`), enquanto `0x091F` mudou para `0x2bxx..0x2fxx` e `0x16AA` mudou para `0x0b..0x0c` — esperado se `FANDC` for RPM alvo, não duty.
- **Provado:** segundo live atualizado confirmou stuck com `0x16AA=0x0d`, `0x3FB0B8=13`, `0x3FB0B0=41.9355`, `0x091F=0x333f..0x338f`, `0x3F9D6C~=0.40`, `0x3F9419=2`, `0x3FB0AF=1`, `0x3FB0B4=1`.
- **Provado:** `DID 0x091F -> 0x3F9D6C` (`0x1409A8`) e `DID 0x16AA -> 0x3FB0B8` (`0x14E6D8`).
- **Provado:** `0x3F9D6C` é consumido por `sub_F654` em `pwm_commit_sub_3264(0x306090)`; cadeia nova: `sub_43D78 -> 0x3FB0B8/0x3FB0B0 -> sub_F778 -> 0x3F9D6C -> sub_F654 -> 0x306090`.
- **Provado:** `sub_168D4` chama `sub_43728`, `sub_F654` e depois `fan_output_driver_sub_15270` no mesmo ciclo de scheduler (`0x16AD4`, `0x16AE4`, `0x16B54`).
- **Provado:** não há DID direto encontrado para as principais sombras RAM da ventoinha (`0x3FAAA8`, `0x3FAA78`, `0x3F9EFC`, `0x3F9EE4`, `0x3F9F00`) na varredura da tabela `0x141298..0x146800`.
- **Próximo passo de maior ROI:** provar a identidade física de `0x306090` e decompor `sub_43D78/sub_F778/sub_F654`; **não** tratar `FANDC 0x1135` como duty (doc 12).
