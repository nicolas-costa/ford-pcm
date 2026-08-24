# 10 — Hipóteses estáticas (PWM enable) — veredito IDA 2026-08-21

**IDB:** `firmwares/9U75GB/9U75GB.ELMConfig_realcal_IDA_aligned.bin.i64`  
**Escopo:** hipóteses do chat pós-doc 09 (enable sticky / writers / descritor / `en_aux`).

---

## 1. Resposta curta

| # | Hipótese | Veredito |
|---|----------|----------|
| 1 | `duty≤0` não limpa enable discreto `0x4800/4000` | **Confirmada** — e irrelevante no modo PWM live |
| 2 | Outro writer em `0x306080` | **Refutada** (entre callers de `sub_3264`/`3464`) |
| 3 | Descritor `sub_182C4` é o switch real | **Parcial** — hook de override; não explica ON com `outb=1` |
| 4 | `en_aux` @ `0x3FA720` ainda manda | **Confirmada como predicado** — mas **sempre ≥2.5** no soak |

**Conclusão dura:** no caminho PWM (`mode_hw=0`), **`outb=1` ⇒ `cmd_pwm=Tab` ⇒ `duty=f28−cmd=0` ⇒ OFF**. Live (`fan_fast`, 1800 linhas) tem `outb=1` e `cmd_pwm=1.0` **em todo o soak**, inclusive no pico 210 °F / fan físico. A PCM, neste driver, estava **comandando OFF** enquanto o ventilador agia.

---

## 2. Hipótese 1 — `pwm_commit_sub_3264` (`0x3264`)

```
duty (f1) <= limit1 (0.0)  →  period=0x8000, pulse=0,   ctrl = a3|0x400
duty >= limit2 (1.0)       →  period=0x8000, pulse=0x8001, ctrl = a3|0x400
senão                      →  pulse ∝ duty
```

- **Nunca** escreve `0x4000` / `0x4800` (isso é só `discrete_commit_sub_3464` em `result+6`).
- No fan, `a3=0xAA` → ctrl = **`0x4AA`** sempre no ramo PWM.
- “Enable sticky `0x4800`” **não** se aplica enquanto `mode_hw==0` (live run).

`discrete_commit_sub_3464`: arg≠0 → `0x4800` (ON); arg=0 → `0x4000` (OFF).

---

## 3. Hipótese 2 — writers de `0x306080`

Callers de `pwm_commit` / `discrete_commit` e bases TPU:

| Função | Base TPU | Papel |
|--------|----------|-------|
| `fan_output_driver_sub_15270` | **`0x306080`** | ventoinha |
| `sub_F514` | `0x306018` | outro atuador |
| `sub_F654` | `0x306090` / `0x306088` | outro |
| `sub_FD60` | `0x306008` | outro |

**Único commit no canal do fan = `sub_15270`.** Doc 05 permanece válido nesse ponto.

---

## 4. Polaridade de `outb` (correção)

Em `fan_output_driver_sub_15270`:

**PWM (`mode_hw==0`):**
```
outb != 0  →  cmd_pwm = TabA·TabB (=1.0 no GB)  →  duty = 0  →  OFF
outb == 0  →  cmd_pwm = f29 (=0)                →  duty = 1  →  FULL ON
```

**Discreto (`mode_hw!=0`):**
```
outb != 0  →  discrete(..., 0)  →  0x4000 OFF
outb == 0  →  discrete(..., 1)  →  0x4800 ON
```

O comentário antigo do logger (“`outb` 0/1 → 0x4000/0x4800”) está **invertido**.  
`outb=1` = comando de **desligar** neste driver.

---

## 5. Hipótese 4 — `en_aux` / `en_hw`

| Símbolo | Addr | Quem escreve |
|---------|------|--------------|
| `en_aux` | `0x3FA720` (`r13−0x58E0`) | `sub_30978` via `r25` + `stfs` (filtro/`sub_30B10`) |
| `en_hw`  | `0x3F9EE4` (`r13−0x611C`) | `sub_15270` (e lógica espelhada em `sub_38E78` → `*obj.en`) |

Predicado (cal real `0x15BD34` = **2.5**):

```
en_hw = (en_cmp == 0) || (en_aux >= 2.5)
```

(`en_cmp` @ `0x3FC63C` = `r13−0x39C4`.)

Descritor fan `*(r2−0x73B8)=0x141020` tem em `+8` o ponteiro **`0x3F9EE4`** — `sub_182C4` lê esse flag.

### Live `fan_fast_20260820_033437.csv`

| Célula | Comportamento no soak |
|--------|----------------------|
| `en_aux` | 223→255 (sempre ≫ 2.5) |
| `en_hw` | **sempre 1** |
| `outb` | **sempre 1** |
| `cmd_pwm` | **sempre 1.0** |
| `en_cmp` | alto a frio; **0 fixo** em ECT_F 180–200 °F |

`en_aux`/`en_hw` **não discriminam** o pulso/stuck: estão saturados em “enable true” o tempo todo, enquanto o PWM path ainda manda **OFF** via `outb`.

`--burst` **omitiu** `en_hw`/`en_aux` — por isso a sessão 2 do doc 09 não testou este predicado (e o predicado, no fast, é inútil para ON/OFF).

---

## 6. Hipótese 3 — `sub_182C4`

- Decompilação Hex-Rays **quebra** (switch `0x183FC` incompleto).
- Comportamento: lookup TOC `r2−0x72B4/72B8`; se “handled”, retorna 1 e o caller **não** atualiza `outb` a partir de `hw_src`.
- Pode explicar sombra `outb` stale em outros contextos; **não** resolve a contradição atual (`outb=1` estável + duty teórico 0 + fan ON).

---

## 7. O que a estática ainda pode fazer (ROI baixo)

1. Reparar jump table de `sub_182C4` e listar destinos do switch (cal/diag vs HW).
2. Rastrear init dos objetos em `r13−0x554C` (`obj0/1`) — path A `sub_38E78` grava `*obj.en`, sem chamar `sub_3264`.
3. Diff GB×7M51 só em escalares do predicado `en_cmp` / banda — improvável mudar o fato `outb=1→OFF`.

Sem medição no fio PWM / segundo atuador (relé), mais IDA na SM/`sel` **não** fecha o stuck.

---

## 8. Próximo experimento (não-UDS de sombra)

1. **Multímetro/osciloscópio no PWM** (doc 06) durante stuck: há pulso em `0x306080` ou linha quieta/failsafe do módulo?
2. Se PWM quieto com fan ON → **segundo caminho elétrico** (relé / AC / módulo autônomo) — procurar outro TPU/GPIO no diagrama, não mais `sel`.
3. Se relogar UDS: preferir `--fast` (já tem `en_hw`/`en_aux`); `--burst` só se incluir `en_hw` — expectativa: continuam flat/saturados.

---

## 9. Executive summary

- Enable discreto sticky: confirmado na API PWM, **não** é o mecanismo do live.
- Canal `0x306080`: um writer (`sub_15270`).
- **`outb=1` = OFF.** Live manda OFF o soak inteiro; fan físico ignora esse comando ou não é esse fio.
- `en_aux≥2.5` / `en_hw=1` sempre true no fast — predicado real, mas **não** o gatilho do stuck.
- Estática útil restante: falha elétrica/segundo atuador, não mais state machine.
