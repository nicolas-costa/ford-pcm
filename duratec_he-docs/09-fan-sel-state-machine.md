# 09 — State machine do fan (`sel`) — mapa RE (IDA + live)

**Data:** 2026-08-20 (atualizado 2026-08-21)  
**Firmware:** `9U75GB.ELMConfig_realcal_IDA_aligned.bin`  
**Sessões live:**
- `logs/fan_fast_20260820_033437.csv` — madrugada, idle soak até 99,2 °C (`--fast`)
- `logs/fan_burst_20260820_193325.csv` — noite, pulso + stuck-on (`--burst --no-ect`, 622 linhas, ~21 min)

Este documento consolida o mapa estático da ventoinha descoberto após o doc 08 e a
sessão live de madrugada. **Não é mais hipótese:** existe uma state machine explícita
centrada em `sel` @ `0x3FA51F`.

---

## 1. Resposta curta

| Pergunta | Resposta |
|----------|----------|
| Existe state machine do fan? | **Sim** — `sub_29F38` + rampa `sub_2A430` (RE estática) |
| O que o live provou? | Fan **age fisicamente** (pulso ~99 °C, stuck-on, queda ~5 °C/min) |
| RAM UDS (`sel`/`hw_*`/`outb`) explica isso? | **Não** — flat em **ambas** as sessões, inclusive com `--burst` |
| Próximo passo | **Multímetro no PWM** (doc 06); RE estática **pausada** sem novo input |

---

## 2. Hub do tick

```
sub_168D4 (scheduler)
  └─ sub_29768
       ├─ sub_2A6AC     integradores 0x3FA500/504
       ├─ sub_29F38     ★ state machine (sel)
       ├─ sub_2A780     gate térmico ECT > 200 °F → sel=1
       ├─ sub_2AC44     flags
       ├─ sub_2ACD4     sel → hw_src[4] + mode_hw
       └─ (depois) sub_15270 → pwm_commit_sub_3264 @ 0x306080
```

---

## 3. Mapa RAM (r13 = 0x400000)

| Endereço | SDA off | Nome logger | Papel |
|----------|---------|-------------|-------|
| `0x3FA51F` | −0x5AE1 | `sel` | Estado central da SM |
| `0x3FA51E` | −0x5AE2 | `mode_hw` | 0=PWM (`sub_3264`), 1/2/3=discrete |
| `0x3FA51D` | −0x5AE3 | `flag_51d` | Flag companheira (`sub_2ACD4`) |
| `0x3FA514–17` | −0x5AEC | `hw_src[0..3]` | Padrão por `sel` (`sub_2ACD4`) |
| `0x3FA518/1A` | −0x5AE8 | `hw_en0/1` | Enable burst/rampa (`sub_2A430`, `sub_2A5FC`) |
| `0x3FA4EC/EE` | −0x5B14 | `ramp_ch0/1` | Contador rampa **0..30** (`r2−0x69DC=30`) |
| `0x3FA4E4/6` | −0x5B1C | `latch_ch0/1` | Latch por canal (`sub_2A3A8`) |
| `0x3FA50C/E` | −0x5AF4 | `req_ch0/1` | Request flags → `sub_2A430` |
| `0x3F9F00` | −0x6100 | `outb` | Sombra pós-`sub_182C4` em `sub_15270` |
| `0x3F9EFC` | −0x6104 | `cmd_pwm` | Comando PWM (TabA·TabB, achatado no GB) |

**Armadilha que explicou o live:** `sel=1` e `sel=4` têm **`hw_src[0]=1`** em ambos.
Só `hw_src[1]` e `hw_src[3]` mudam (`1,0,1,0` vs `1,1,1,1`).

---

## 4. Transições `sel` (`sub_29F38`)

| De | Ação | Para | Notas |
|----|------|------|-------|
| init | `sub_29908` | **11** (0xB) | Reset |
| — | `sub_2A780` ECT > **200 °F** (93,3 °C) | **1** | Gate térmico |
| **6** | `sub_2A3A8` (arma latch) | **5** | |
| **5** | **`sub_2A430`** (rampa ON) | **4** | **Burst** |
| **4** | condições canal | **6** | |
| **3** | `sub_2A3A8` + `sub_2A3E8` | **2** | |
| **2** | `sub_2A430` + `sub_2A4F0` | **1** | |
| **8** | `sub_2A4F0` | **7** | |
| **7** | condições | **9** | |
| **1** | condições + gates | **3** | |

Correções em `sub_2A340`: `5|6→4`, `8|9→7`, `2|3→1`.

### Live sessão 1 — madrugada (`fan_fast_20260820_033437.csv`)

- `sel=1` durante subida térmica (~93 °C+)
- `sel=4` após pico **99,2 °C** — consistente com `5→4` pós-burst **no papel**
- `hw_src[0]`, `outb`, `cmd_pwm`, `mode_hw` flat em todo o CSV
- Queda forte pós-pico (até ~68 °C) com fan físico ativo

### Live sessão 2 — noite (`fan_burst_20260820_193325.csv`)

Comando: `--burst --no-ect` @ 1 Hz. Células: `sel`, `hw_src[0..3]`, `hw_en0`, `ramp_ch0`, `latch_ch0`, `outb`, `ECT_F`.

| Fase | ECT | RAM logada |
|------|-----|------------|
| Subida | 51 → **99,5 °C** | tudo flat desde ~51 °C |
| Oscilação ~98–99 °C | pulso físico percebido | `sel=1`, `src=1.1.1.1`, `ramp=0`, `hw_en0=1`, `outb=1` |
| Stuck-on | queda **5,6 °C em 75 s** (~5 °C/min) | **zero mudança** em 622 amostras |
| Parada logger | **88,0 °C** | idem |

**Veredito sessão 2:** a hipótese “burst usa `hw_en`/`ramp_cnt` visíveis por UDS” foi **refutada**.
`hw_en0=1` desde frio — não discrimina ON/OFF. `sel` nem chegou a 4 nesta sessão.

**Comparativo:** `sel` 1→4 na sessão 1 **não correlaciona** de forma confiável com atuação física;
na sessão 2 o fan agiu com `sel=1` fixo.

---

## 5. `sel` → `hw_src` (`sub_2ACD4`)

| sel | hw_src[0..3] | mode_hw |
|-----|--------------|---------|
| default / 1 | 1,1,1,1 | 0 |
| **4** | **1,0,1,0** | 0 |
| 2 ou 0xD | 1,1,1,1 | **3** (discrete) |
| 7 / 8 | alternado | 0 ou 3 |

---

## 6. Burst — `sub_2A430`

Por canal (0, 1):

1. Se latch (`0x3FA4E4`) ou req (`0x3FA50C`) ativo:
   - incrementa `ramp_cnt` @ `0x3FA4EC` até **30**
   - `sub_2A5C4(ch, 0)` copia nível para tabela de saída
2. Senão:
   - **`hw_en[ch]=1`** direto @ `0x3FA518`
   - zera ramp / chama `sub_281A8` no descritor

`sub_2A4F0`: caminho inverso (`sub_2A5C4(ch, 1)`).  
`sub_2A5FC`: quando ramp satura, confirma `hw_en[ch]=1`.

**30 ticks** @ ~2,5 s/sample ≈ 75 s de rampa máxima — bursts curtos podem perder
amostragem lenta.

---

## 7. Commit físico (`sub_15270`, `mode_hw=0`)

1. `sub_182C4` lê descritor em **`hw_src[0]`** → alimenta **`outb`**
2. Se `outb≠0`: `cmd_pwm = interp1d(TabA,map_x)·interp1d(TabB,acc_pwm)` → **1.0** no GB
3. `pwm_commit_sub_3264` → **`0x306080`**, duty = `f28 − cmd_pwm`

O burst provavelmente passa por **`hw_en`** / **`ramp_cnt`**, não por `outb`.

---

## 8. Gate térmico (`sub_2A780`)

| TOC | Valor | °C |
|-----|-------|-----|
| `r2−0x69E8` | 200,0 °F | **93,3** |
| `r2−0x69BC` | 149,0 °F | 65,0 |
| `r2−0x6A5F` | 95 | índice |

`therm_210_*` (doc 08/live) correlaciona com ~99 °C mas é **modelo térmico**, não enable.

---

## 9. Logger atualizado

```bash
# máxima taxa no soak 95→100 °C (recomendado)
python3 scripts/pcm_fan_latch_logger.py /dev/ttyUSB0 --burst --no-ect

# mais células, ~2–3 s/linha
python3 scripts/pcm_fan_latch_logger.py /dev/ttyUSB0 --fast --no-ect
```

Células novas: `hw_src1..3`, `hw_en0/1`, `ramp_ch0/1`, `latch_ch0`, `req_ch0`.

**Status (2026-08-21):** hipótese refutada — ver sessão 2 acima. Logger `--burst` **esgotado**
como ferramenta de diagnóstico neste PCM.

---

## 10. Teto de observação UDS (conclusão live)

| Camada | Evidência |
|--------|-----------|
| Física | Pulso ~99 °C, stuck-on, overcooling forte — **confirmado** (duas sessões) |
| Firmware (IDA) | SM + commit PWM @ `0x306080` — **mapeado** (docs 05/08/09) |
| UDS `0x23` sombras | `sel`, `hw_src`, `hw_en`, `ramp`, `latch`, `outb`, `cmd_pwm` — **não explicam** atuação |
| UDS `0x23` TPU | `0x306080` recusado (NRC) — doc 05 |

O commit efetivo opera **fora** do que o ELM consegue ver nas células testadas, ou numa
sombra atualizada num tick inacessível (~2 s + latência UDS).

**RE estática adicional** nas mesmas células/endereços **não produz ganho** sem novo input
(medição PWM no fio, J2534, ou célula RAM que **mude** num experimento dirigido).

---

## 11. Executive summary

- **Achado estático:** state machine real do fan em `sub_29F38`, burst em `sub_2A430` (`5→4`).
- **Achado live:** fan age; **RAM UDS logada não acompanha** — resultado negativo sólido em duas sessões.
- **Encerrado:** mais logging UDS com células atuais; mais IDA na mesma cadeia sem hardware.
- **Próximo:** multímetro no PWM (doc 06); RE só reabre se medição física apontar alvo novo.
