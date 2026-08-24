# 08 — Calibração real obtida (dump ELMConfig) — o buraco preenchido

**Data:** 2026-08-18
**Arquivo fonte:** `firmwares/9U75GB_8AFFZZFFC9J289305-2.bin` (2 MiB, dump full via ELMConfig)
**Merge derivado:** `firmwares/9U75GB/9U75GB.MERGED_cal.bin` (código do PHF + buraco preenchido)
**Imagem correta para IDA:** `firmwares/9U75GB/9U75GB.ELMConfig_realcal_IDA_aligned.bin`
**md5 do dump:** `cfd2608211f63e0a662696472892882a`

Este documento supera o "cal gap" dos docs 05/06/07. **Não é mais hipótese: temos a
calibração real do PCM do carro.**

---

## 1. O que mudou

Todos os docs anteriores esbarravam no **buraco de calibração** `0x1556EC–0x16FFDC`
(≈106 KB de `0xFF` no PHF Silver Oak, que é *strategy-only*). O dump full do ELMConfig
**preenche esse buraco com dados reais**.

Verificação (`scripts/check_cal_hole.py`):

```
hole 0x1556EC-0x16FFDC (108784 B): FF=41.3%  -> POPULATED — calibração presente
primeiro dado @0x1556EC: 43 a0 80 00 43 66 00 00 ...  (floats BE: 321.0, 230.0, ...)
```

### 1.1 Alinhamento (validado, não assumido)

Categorização byte-a-byte do dump ELMConfig × PHF alinhado:

| Região | Veredito |
|--------|----------|
| **Buraco `0x1556EC–0x16FFDC`** | same 41% + fill(FF→dado) 59% + **both_differ 0.0%** → **perfeitamente alinhado** (todo diff é o buraco sendo preenchido) |
| `0x100000–0x120000` | 100% idêntico |
| `0x16FFDC–0x1A0000` | 100% idêntico |
| `0x1A0000–0x200000` | fill 43%, both_differ 0% → outra faixa de cal alinhada |
| `0x120000–0x1556EC` | **desalinhado** (both_differ 36%) — os alvos de ponteiro das tabelas vivem aqui; **usar o dump real, não o PHF** |
| `0x0–0x100000` (código) | shift de `+0x10004` no dump cru; o código continua vindo do PHF |

`both_differ=0%` no buraco **prova** que o `0x1556EC` do ELMConfig é o mesmo espaço de
endereço do IDB do PHF. O merge `PHF (código) + ELMConfig (buraco)` é legítimo.

> ⚠️ Ressalva importante: a faixa `0x120000–0x1556EC` (onde ficam os *arrays* apontados
> pelos descritores `interp1d`) **difere** entre PHF e dump real. Leituras de tabela devem
> ser feitas **no dump real** (`9U75GB_8AFFZZFFC9J289305-2.bin`), que é internamente
> consistente. O PHF ali contém dados diferentes/desalinhados.

### 1.2 Imagem correta para IDA

O dump cru do ELMConfig **não deve ser analisado diretamente** como uma imagem linear única.
Ele tem dois domínios de alinhamento:

- código/baixa: aparece deslocado `+0x10004`;
- calibração/alta: deve ficar no endereço real, sem shift.

Foi gerada a imagem de trabalho:

```
firmwares/9U75GB/9U75GB.ELMConfig_realcal_IDA_aligned.bin
```

Construção:

- `0x000000–0x0FFFFF`: bytes do dump cru realinhados de `file_offset + 0x10004`;
- `0x100000–0x1FFFFF`: bytes preservados do dump cru, sem shift.

Validação:

```
low aligned vs PHF      96.92%
upper A vs real        100.00%
hole vs real           100.00%
post-hole vs real      100.00%
sub_15270 @0x15270     OK
descritor @0x15BD20    OK
cal @0x1556EC          OK
```

Importar no IDA como **PPC5xx big-endian**, base `0x0`, imagem binária flat. Esta é a
base correta para seguir a análise de código e achar a função de enable da ventoinha.

Para interpretar referências SDA/TOC no IDB alinhado:

- `r13 = 0x400000` para RAM/SDA;
- `r2 = 0x163110` para constantes/calibração (`r2-0x73F0 = 0x15BD20`,
  `r2-0x73E8 = 0x15BD28`).

---

## 2. `sub_15270` — tabelas e escalares REAIS (índice do dump real)

Fórmula (doc 05): `cmd_pwm = interp1d(TabA, map_x) · interp1d(TabB, acc_pwm)`.

| Endereço | Papel | Valor REAL GB | Doador 7M51 |
|----------|-------|---------------|-------------|
| `0x15BD28` → `0x140FA8` | **TabA** (índice `map_x`), 8 pts | **y = 1.0 em toda a faixa (achatada)** | achatada |
| `0x15BD20` → `0x140FE8` | **TabB** (índice `acc_pwm`), 7 pts | x=[0,4,5,10,11,30,255] y=[0.8,0.8,1,1,1,1,1] | — |
| `0x15BD34` | threshold enable | **2.5** | 2.5 |
| `0x15BD38` | clamp `acc_pwm` | **1350.0** | 1350 |
| `0x15BD3C` | escalar | 255.0 | — |
| `0x15BD40` | escalar | 0.3256 | — |
| `0x15BD48` | escalar | 176.0 | — |
| `0x15BD50` | `f29` base (off) | **0.0** | 0.0 |
| `0x15BD54` | `f28` clamp (full) | **1.0** | 1.0 |
| `0x15C754` | escalar | 149.0 | — |
| `0x15C758` | threshold secundário | **130.0** | ~130 |
| `0x15B198 / 0x15B19C` | limit1 / limit2 (`sub_3264`) | 0.0 / 1.0 | 0 / 1 |

### 2.1 Conclusão corrigida

A calibração do `sub_15270` no GB é **essencialmente idêntica ao doador 7M51**, e **TabA
está achatada em 1.0 também no GB**. Portanto, na faixa observada ao vivo
(`map_x≈13.6`, `acc_pwm≈1344+`):

```
cmd_pwm = TabA(13.6) · TabB(1344) = 1.0 · 1.0 = 1.0   →   duty = f28 − cmd_pwm = 0.0
```

Isto é: a sombra RAM observada pelo logger fica achatada em `cmd_pwm=1.0`, e a chamada
para `sub_3264` recebe `duty = f28 - cmd_pwm = 0.0`. Isso **não** autoriza concluir que a
PCM não controla a ventoinha por PWM. O diagrama elétrico está certo: a PCM tem um fio PWM
direto para o módulo da ventoinha, e `sub_3264(0x306080, ...)` é justamente o commit para
o hardware PWM.

Consequência válida:

> **A cal real confirma que as sombras RAM logadas (`cmd_pwm`, `outb`, `mode_hw`) não
> explicam sozinhas a mudança física observada.** O estágio PWM existe; o que falta é
> identificar a camada anterior que altera/autoriza o PWM físico ou a polaridade/enable
> efetiva do módulo.

---

## 3. O que a cal real descartou

- **Não é tabela `interp1d` de ECT.** Varredura das tabelas de fan → não há curva
  ECT→duty ativa; a modulação por `map_x` está neutralizada (TabA=1.0).
- **Os clusters 95–105 °C encontrados na varredura são mapas de motor**, não fan:
  - `0x1512xx` (`recA`): matriz 2D 14 colunas, −22…130, curvas suaves (spark/torque/VE).
  - `0x1532xx` (`recB`): matriz 2D monotônica 79…269 (airflow/modelo).
  - Descartados como threshold de fan.

---

## 4. O que ainda falta (e por quê)

O gatilho real dos **disparos 97–99 °C** e do **stuck-on** é uma decisão anterior ao
commit PWM físico: duty efetivo, polaridade, enable/arbitragem ou histerese. Para achá-la:

1. É preciso **análise de código** no dump real (achar quem alimenta `hw_src/outb`,
   quem altera o duty físico em `0x306080`, e contra qual escalar/variável térmica compara
   ECT).
2. O dump cru carregado no IDA está no base 0 com o **código deslocado `+0x10004`** na
   metade baixa e **sem auto-análise PowerPC** — as xrefs não resolvem. Precisa ser
   recarregado/analisado no base correto (ou reusar o IDB do PHF, cujo código está certo,
   e cruzar com os dados do dump real).

### Plano de ação
1. **[feito]** Obter cal real e validar alinhamento.
2. **[feito]** Extrair tabelas/escalares reais do `sub_15270` → donor-equivalente.
3. Reanalisar o dump real no IDA com base/segmentação PowerPC corretos **ou** portar as
   xrefs do IDB do PHF; localizar a função de enable do fan.
4. Ler o(s) escalar(es) ECT on/off + histerese dessa função no dump real.
5. Validar contra o comportamento medido (liga ~99, mantém, desliga ~40 °C abaixo).

---

## 5. Executive summary (sem diplomacia)

- **O quê:** conseguimos, enfim, a **calibração real** do PCM do carro (dump ELMConfig
  preenche o buraco de 106 KB). Alinhamento provado (`both_differ=0%` no buraco).
- **Ganho concreto:** as tabelas/escalares do `sub_15270` são **iguais ao doador** e
  **TabA está achatada** → prova que a via PWM comanda `duty=0` (fan off) na faixa
  observada. O doador 7M51 era proxy fiel. A via PWM **não** governa o liga/desliga.
- **O que continua aberto:** o threshold de ECT (liga 99 / histerese ~40 °C) mora numa
  **função de enable separada**; não está nas tabelas do `sub_15270` nem nos mapas 2D
  grandes. Precisa de análise de código no dump real (base PowerPC correto).
- **Se nada for feito:** temos a cal, mas o *número* exato do liga/desliga fica sem
  fechar até rodar o passo 3–4. Nenhum bloqueio de hardware — agora é só RE de código.
