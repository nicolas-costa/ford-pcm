## 05 — Cadeia do atuador da ventoinha + teto de observação (9U75GB)

**Escopo:** `firmwares/9U75GB/9U75GB.from_phf.aligned.bin` (estático via IDA MCP) +
BINs doadores `firmwares/_extra/7M51YE.bin` / `7M51ABA.bin` + live 2026-08-17/18.
**Base:** `r13 = 0x400000` (SDA), `r2 = 0x163110` (TOC/cal — payload `0xFF` no PHF stock).

> **Estado (2026-08-18):** cadeia de HW **fechada**. Valor exato do duty/enable do GB
> **não é obtível** por UDS+estático (dois bloqueios independentes — ver §4). Supera doc 02
> nos pontos de atuação; doc 02 permanece como histórico da camada de *estratégia/demanda*.

---

### 1. Cadeia do atuador (fechada por xref)

`sub_15270` (`0x15270`) é o **único** escritor do canal do ventilador (xref em
`sub_3264`/`sub_3464` → só chamados de lá). Não há driver alternativo.

```
sub_15270 (0x15270)
  ├─ mode_hw (0x3FA51E) != 0  → DISCRETO → sub_3464(0x306080, on/off)
  └─ mode_hw == 0             → PWM      → sub_3264(0x306080, ..., duty, cal)
```

**`sub_3464` (`0x3464`) — enable discreto, registrador `0x306086`:**
| arg1 | escreve em `0x306086` | efeito |
|------|------------------------|--------|
| `0`  | `0x4000`               | **DESLIGA** |
| `!=0`| `0x4800`               | **LIGA** (bit `0x0800`) |

**`sub_3264` (`0x3264`) — PWM, largura de pulso em `0x306080`:**
- `duty = f28 − cmd_pwm`  (em `sub_15270`: `fsubs f1, f28, v19`; `v19` = `cmd_pwm`)
- Mapeamento (limites do doador 7M51: `limit1=0.0`, `limit2=1.0`):
  - `duty ≤ 0.0` → pulso `0` → **0% (off)**
  - `duty ≥ 1.0` → **máximo (full)**
  - `0 < duty < 1` → proporcional a `arg1` (`0x30D40 = 200000`)
- **Polaridade confirmada empiricamente:** a 36 °C, `cmd_pwm=1.0 → duty=0 →` ventoinha
  parada. Logo `duty=0 = OFF` (não invertido).

---

### 2. Tabelas `interp1d_xy` (formato + endereços)

`interp1d_xy` (`0x6C3A0`) lê um **descritor de 8 bytes**:
```
struct { u8 N; u8 pad[3]; u32 ptr; }   // ptr → array de N × {f32 x, f32 y}
```

Duas tabelas alimentam `cmd_pwm` no ramo PWM:
```
v17 = interp1d_xy(TabA, map_x)             // map_x @ 0x3FA704  (r13-0x58FC)
v19 = v17 * interp1d_xy(TabB, acc_pwm)     // acc_pwm @ 0x3F9EF0 (r13-0x6110)
if (v19 > f28) v19 = f28                    // clamp
cmd_pwm = v19                               // *v3 @ 0x3F9EFC
```

**Bloco de cal (endereços GB, todos no buraco `0xFF`):**
| Campo (rel. `r2`) | GB abs | Papel |
|-------------------|--------|-------|
| `−0x73F0` | `0x15BD20` | descritor **TabB** (índice `acc_pwm`) |
| `−0x73E8` | `0x15BD28` | descritor **TabA** (índice `map_x`) |
| `−0x73C0` | `0x15BD50` | `f29` = base (off) |
| `−0x73BC` | `0x15BD54` | `f28` = clamp (full) |
| `−0x73DC` | `0x15BD34` | threshold enable (doador = 2.5) |
| `−0x73D8/D4/D0` | `0x15BD38/3C/40` | escalares PWM |
| `−0x73B8` | `0x15BD58` | ptr (dispatcher `sub_182C4`) |
| `−0x69B8` | `0x15C758` | threshold secundário (doador ~130 em `−0x69B0`; offset difere +8 entre builds) |
| `sub_3264 −0x7F78/74` | `0x15B198/9C` | `limit1=0`, `limit2=1` |

`sub_182C4` (`0x182C4`) **não** é histerese — é um *dispatcher genérico de escrita
tipada* (procura chave numa tabela → grava byte/half/word/float num slot). Hook de
calibração/override, não o gate.

---

### 3. Doador 7M51 (mesma família Silver Oak 2.0 L)

`7M51YE.bin` / `7M51ABA.bin` = **BINs raw 2 MB completos, com calibração populada**
(buraco só 42.9% `FF`, vs 100% `FF` no GB). **Estratégia diferente** (`r2=0x162D60`,
não `0x163110`), mas função da ventoinha **estruturalmente idêntica** — bloco de cal
relocaliza **+0x3B0** (GB = 7M51 + 0x3B0). YE e ABA têm cal de ventoinha **idêntica**.

**Curvas reais extraídas (referência estrutural — NÃO são os números do GB):**

`TabB` (índice `acc_pwm`):
| x | 0 | 4 | 5 | 10 | 30 | 255 |
|---|---|---|---|----|----|-----|
| y | 0.8 | 0.8 | 1.0 | 1.0 | 1.0 | 1.0 |

`TabA` (índice `map_x`): **achatada em 1.0** (0 → 63.75). No 7M51 a modulação por `map_x`
está neutralizada — por isso o doador **não reproduz** os disparos 97–99 do GB.

Escalares 7M51: `f29(base)=0.0`, `f28(clamp)=1.0`, threshold `=2.5`, `acc clamp=1350`,
`scale=0.3256`, secundário `=130`; `sub_3264 limit1=0.0, limit2=1.0`.

---

### 4. Teto de observação (dois bloqueios que convergem)

**(a) Não observável ao vivo.** O atuador são os registradores TPU `0x306080`
(velocidade) e `0x306086` (enable `0x4800`/`0x4000`). UDS `0x23` **recusa** lê-los
(`--tpu` → colunas vazias / NRC). As células de RAM são **sombras** e ficam congeladas:

| Estado | ECT | outb | mode_hw | cmd_pwm | map_x | acc_pwm |
|--------|-----|------|---------|---------|-------|---------|
| OFF (aquecendo) | 36 °C | 1 | 0 | 1.0 | 13.6 | 44 |
| OFF (aquecendo) | 99 °C | 1 | 0 | 1.0 | 13.6 | 1344 |
| **ON (resfriando, idle)** | 97→85 °C | 1 | 0 | 1.0 | 13.6 | 1517→1691 |

ON (idle, confirmado parado) e OFF têm **RAM idêntica**. Diff do conjunto `--fast`
inteiro no mesmo ECT (~95 °C): só diferem `acc_pwm` (integrador correndo) e `thr`
(acompanha temperatura). **Nenhum flag de atuação.**

**(b) Não calculável no estático.** `duty = f28 − cmd_pwm` exige `f28` (clamp) e as
tabelas — **todos no buraco `0xFF` do GB**. Usar `f28=1.0` do doador é chute: se o `f28`
do GB ≠ 1.0, a conta muda. Com `cmd_pwm=1.0` e `f28` desconhecido, **não dá pra afirmar
se o duty do GB é 0% ou 100%**.

> A "contradição" (fan resfriando com `cmd_pwm=1.0`) **não é bug do carro** — é o limite
> da observação: falta `f28`/tabelas reais do GB.

`acc_pwm` corre monotonicamente até ~1691 (passa do clamp doador 1350) e nunca reseta —
integrador de sobre-temperatura; satura `TabB`, então não modula duty.

---

### 5. Artefatos de sessão (2026-08-17/18)

| Arquivo | Conteúdo |
|---------|----------|
| `fan_pathb_20260817_235606.csv` | Aquecimento frio 29 → 99 °C; `outb` liga a 70 s/29 °C e trava; termina oscilando 98–99 (log cortado antes do engate) |
| `fan_fast_002230.csv` | Continuação `--fast`; **resfriamento idle 97 → 85 °C**; RAM idêntica ao estado OFF; `--tpu` vazio (NRC) |
| `firmwares/_extra/7M51YE.bin`, `7M51ABA.bin` | Doadores completos c/ cal |
| `scripts/pcm_fan_latch_logger.py` | `--fast` / `--burst` (6 células) / `--no-ect` / `--tpu` |

---

### 6. Caminhos que dão o número real (únicos que quebram o muro)

1. **J2534 lendo o buraco** (`0x1556EC–0x16FFDC`): pega `f28` + tabelas do GB → estático
   fecha o duty exato + thresholds 97/histerese. (Ver doc 06.)
2. **Escopo/multímetro no fio da ventoinha**: mede o PWM/enable físico direto, sem depender
   de UDS nem do buraco. (Ver doc 06.)
3. **J2534/bootloader lendo espaço periférico**: lê `0x306080`/`0x306086` ao vivo.

**Descartado:** mais logging de RAM via UDS `0x23` (sombras congeladas, TPU recusado).
