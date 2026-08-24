## 02 — Arrefecimento e PWM da ventoinha (9U75GB) — estado atual

**Escopo:** `firmwares/9U75GB/9U75GB.ELMConfig_realcal_IDA_aligned.bin` + instrumentação live 2026-08-08/09, 2026-08-21 e 2026-08-22.  
**SDA:** `r13 = 0x400000`. **TOC:** `r2 = 0x163110` (usar dump realcal — ver doc **08**).

---

## Resolução (2026-08-22) — leitura canônica: doc **17**

**Status: RESOLVIDO na atribuição.** O overcooling por ventoinha stuck é causado **exclusivamente**
por `dem_130` (`0x3FB130`, `sub_452A8`). Detalhes, evidência de campo (922 amostras) e assembly:
**[17 — Causa do stuck: `dem_130` e `0x3FA290`](17-fan-stuck-root-cause-dem130.md)**.

| Pergunta | Resposta (doc 17) |
|---|---|
| Quem mantém a ventoinha no stuck? | Só `dem_130`; as outras cinco entradas do `max()` = 0 |
| Gatilho | `0x3FA290` = temperatura de ar **estimada** (°F), sobe enquanto ECT cai |
| Por que não desliga? | Gate de saída exige `0x3FA290 < 101.5`; estimador sobe → critério inalcançável |
| Via de saída sem patch | Velocidade **> 40 mph (64 km/h)** zera o ramo (doc 17 §9c) |
| Mitigação cal | **[19 — Proposta de patch `dem_130`](19-patch-proposal-dem130.md)** — flash bloqueado até checksum (doc **20**) |

**Teste ram-air confirmado:** doc **18**. Paliativo operacional: rodar acima de 64 km/h no stuck.

O restante deste documento descreve o **histórico da investigação** (pipeline PWM, dead ends,
instrumentação). Não trate as seções marcadas *histórico* como perguntas abertas.

---

### Premissa operacional

A ventoinha é controlada por um módulo escravo via sinal PWM vindo do PCM. Portanto, a análise precisa separar três camadas:

1. **Demanda de software:** valores internos e DIDs/PIDs, como `FANDC`, `FANVAR` ou aliases FORScan.
2. **Commit do PCM:** escrita em registradores TPU/eTPU, por exemplo `pwm_commit_sub_3264(...)` e `discrete_commit_sub_3464(...)`.
3. **Atuação física:** tensão/PWM no fio e resposta real do módulo/ventoinha.

Valor diagnóstico diferente de zero **não prova**, sozinho, fan físico ativo. O problema é o mecanismo que mantém a atuação física em regime indevido.

### Problema observado *(histórico — sintoma confirmado, causa atribuída no doc 17)*

O comportamento aceitável observado é modulação curta entre aproximadamente `99 °C` e `97 °C`. Após alguns ciclos/disparos, a ventoinha fica **ON contínua**, causando overcooling: a ECT cai acentuadamente e estabiliza perto de `72–80 °C`.

Observação FORScan/operador durante o overcooling:

```text
Após dois ou três ciclos: duty fixo em 27%, temperatura caindo, tensão ~2.x V
93 °C: duty 30%, tensão 2.8 V
90 °C: duty 34%, tensão 3.4 V
88 °C: duty 37%, tensão 3.2 V
83 °C: duty 40%, tensão 2.9 V
```

Interpretação objetiva: no regime defeituoso, o duty diagnóstico reportado aumenta enquanto a temperatura cai. Isso é assinatura útil para processamento automático, mas ainda não prova sozinho qual registrador/pino físico está comandando o módulo.

### Contexto adicional *(histórico)*

- Se o veículo for desligado, a ventoinha só reseta do estado de overcooling quando a temperatura está próxima de `50 °C`.
- Overcooling é **software** (doc 17): ramo `dem_130` sem veto por ECT; A/C mascara por carga térmica.
- `FANDC` (`DID 0x1135`) **não** indica stuck físico — é RPM alvo (doc **12**), não duty.
- Cadeia `0x091F/0x16AA/0x306090` mapeia **commit PWM**; útil para instrumentação, não causa primária do stuck (doc **11**).

### Objetivo *(atualizado 2026-08-22)*

| Fase | Estado |
|---|---|
| Atribuição de causa | **FECHADA** — doc **17** |
| Paliativo sem flash | Ram-air > 64 km/h — doc **18** |
| Patch de cal | Spec doc **19**; flash bloqueado — checksum doc **20** |

### Coleta automática *(opcional — pré-doc-17; preferir `pcm_fan_demand_log.py`)*

Para evitar marcação manual repetitiva, usar:

```bash
python3 scripts/pcm_fan_cycle_capture.py --port /dev/ttyUSB0 --baud 38400
```

Comportamento:

- grava CSV em `logs/fan_cycle_capture_YYYYMMDD_HHMMSS.csv`;
- deriva `fandc_pct`, `pwm090_091f_frac`, `pwm090_091f_pct`, `ect_delta_c`, `fandc_delta_pct` e flag `cooling_while_fandc_rises`;
- detecta ciclos curtos por padrão em `ECT >= 98.5 °C` seguido de `ECT <= 97.2 °C`;
- considera stuck quando há pelo menos `2` ciclos, `ECT <= 94 °C` e a cadeia `0x091F/0x16AA/0x306090` está ativa;
- encerra automaticamente quando a temperatura cai `8 °C` após detecção do stuck ou abaixo de `86 °C`.

Parâmetros úteis:

```bash
--cycle-high-c 98.5
--cycle-low-c 97.2
--stuck-below-c 94
--stop-drop-c 8
--stop-below-c 86
--min-cycles 2
```

---

### Resumo executivo *(histórico pré-doc-17)*

1. **Pipeline de software (mapeado):**
  ```
   fan_strategy_calc (0x38F70) → strat_out @ 0x3FAAA8
        → fan_duty_select (0x395A0) → duty @ 0x3FAA78[ch]
        → fan_output_commit (0x38E78) → *obj.en + io_typed_write (0x182C4)
   fan_ch_ramp_update (0x33688) → flg_cmd[ch] @ 0x3FA8EC  (status de ramp, NÃO enable HW)
  ```
2. **Latch sticky** `0x3FAA9C` **NÃO é a causa do stuck.** Live: sempre `0` no overcooling. Hipótese antiga (doc 02/03/04 pré-ago) **refutada**.
3. **Enable físico** (o que liga a saída) em `fan_output_commit`:
  ```
   *obj[ch].en = (en_cmp ∈ banda TOC)  OR  (en_aux >= limiar TOC)
  ```
  - `en_cmp` @ `0x3FC63C` — live stuck: **0** o tempo todo  
  - `en_aux` @ `0x3FA720` — atualizado por `fan_en_aux_update` (`0x30978`); **não foi capturado** na sessão stuck (janela de dump faltava)
4. **Dois regimes live:**


| Regime          | gate `0x3F9F33` | mode0      | duty/strat | Quando               |
| --------------- | --------------- | ---------- | ---------- | -------------------- |
| Gate / residual | 1               | `0xF`      | ~0.80–0.85 | KOEO / frio residual |
| Normal / stuck  | 0               | 0 (ou 4→0) | **~1.04**  | Motor on             |


1. Gate é **sombra** de `gate_src` (`0x3FA761`), copiada no scheduler (`0x16134`). `op_state==4` (`0x3F9C64`) força `flt_754=0` e impede clear do gate.

---



### Modulação ~97–99 °C — o que sabemos / não sabemos

**Observado (2026-08-09):**

- ECT oscila ~98–99 °C com **disparos curtos** da ventoinha (comportamento “bom”).
- `strat_out` / `duty_ch0` ficam **fixos ~1.04** o tempo todo — a demanda de estratégia **não** é o modulador on/off nessa faixa.
- `flg_cmd0` mostra **pulsos curtos** `0→1→0` (correlaciona com ramp, não necessariamente com HW).
- `thr` (`0x3FA290`) sobe continuamente nessa fase.
- Depois: fan **ON contínua**, ECT desce (99→95→90→83…), `thr` continua subindo (~107–114).

**Conclusão:**

- O mecanismo de **demanda** (strategy/maps) está mapeado e, no motor on, pede ~100% cedo.
- A modulação 97–99 °C quase certamente está no **enable de saída** (`en_aux` / banda `en_cmp` + limiares TOC), **não** em variar `strat_out`.
- **Não** está live-provado *qual* comparação ECT↔threshold arma/desarma `en_aux` nessa banda. Próximo experimento: logar `en_aux` (+ enable em `*(obj+8)` se possível) na transição modulação→stuck.

---



### Funções (nomes IDA atuais)


| Addr                              | Nome                 | Papel                                                         |
| --------------------------------- | -------------------- | ------------------------------------------------------------- |
| `0x38E78`                         | `fan_output_commit`  | Clamp duty, **seta enable físico**, `sub_182C4`               |
| `0x38F70`                         | `fan_strategy_calc`  | Gate path → mode `0xF`; normal → mapas 2D, mode `0x4`/`0x5`/… |
| `0x39344`                         | (latch helper)       | Sticky `0x3FAA9C` — **morto live**                            |
| `0x395A0`                         | `fan_duty_select`    | Copia strat→duty; mode bytes `0x3F812C`                       |
| `0x33688`                         | `fan_ch_ramp_update` | Ramp + `flg_cmd`                                              |
| `0x30978`                         | `fan_en_aux_update`  | Escreve `en_aux`                                              |
| `0x30CA8` / `0x30E98`             | gate set/clear       | `gate_src` vs ECT_F / `flt_754`                               |
| `0x160E4`                         | scheduler tick       | Copia `gate_src→gate`, chama tasks                            |
| `0x6C3A0` / `0x6C41C` / `0x6C478` | interp 1D/2D         | Ford Oak                                                      |


---



### Células RAM críticas


| Abs        | Nome         | Tipo | Notas live                     |
| ---------- | ------------ | ---- | ------------------------------ |
| `0x3FAAA8` | `strat_out`  | f32  | ~1.04 motor on                 |
| `0x3FAA78` | `duty_ch0`   | f32  | espelha strat no path default  |
| `0x3F80FC` | `drv_ch0`    | f32  | ~1.0 no stuck contínuo         |
| `0x3FA290` | `thr`        | f32  | sobe no stuck enquanto ECT cai |
| `0x3FAED8` | `ECT_F`      | f32  | ECT em °F                      |
| `0x3F9F33` | `gate`       | u8   | sombra                         |
| `0x3FA761` | `gate_src`   | u8   | latch real do path frio        |
| `0x3F9C64` | `op_state`   | u8   | `4` = hold gate                |
| `0x3FC63C` | `en_cmp`     | f32  | 0 no stuck                     |
| `0x3FA720` | `en_aux`     | f32  | **candidato #1 enable stuck**  |
| `0x3FA8EC` | `flg_cmd0`   | u8   | ramp only                      |
| `0x3FAA9C` | latch sticky | u8   | sempre 0 live                  |


Objeto I/O: `fan_io_obj0` @ `0x3FAAB4` → live apontava `0x1499E8` (região flash/descritor); enable byte em `*(obj+8)`.

---



### Cal / PHF (limitação dura)

- Headers de mapa 2D existem em `0x148xxx` (`nx,ny` + ptrs).
- Eixos (`0x160xxx`) e Z (`0x158xxx`) + TOC (`r2` → `0x15Dxxx`) caem no buraco `0x1556EC–0x165000` **=** `0xFF` no PHF stock (GB e HA).
- Não é bug do `phf_to_bin`: records do PHF já trazem `FF`.
- UDS `0x23` em flash → `7F 23 31`. Sem dump alternativo, **números de cal offline estão esgotados**.

Blob orphan em `0x14937C` (`[15,25,40,45,…]`) existe; **não** use como “duty stuck = 45%” — live stuck é demanda ~1.0 (fração), não 45.

---



### Artefatos de sessão (2026-08-09)


| Arquivo                                      | Conteúdo                                     |
| -------------------------------------------- | -------------------------------------------- |
| `ram_KOEO_baseline.*`                        | Gate on, duty 0.80, ECT~29 °C                |
| `ram_hot90_fanOFF.*`                         | Pré-ciclo, duty 1.04, flg 0                  |
| `ram_STUCK_now.*` / `ram_STUCK_continuous.*` | Overcooling; flg 0, duty 1.04                |
| `fan_duty_20260809_135720_run.csv`           | Aquecimento 30→91 °C                         |
| `fan_duty_20260809_141415_run2.csv`          | Faixa ~98 °C + início stuck                  |
| `scripts/pcm_fan_latch_logger.py`            | CELLS atualizadas (`en_aux`, gate cluster)   |
| `scripts/pcm_fan_normal_path_patch.py`       | Patch prova: normal path `×0.5` em `0x391B8` |


---



### Próximos passos *(substituídos pelo doc 17/19/20)*

1. ~~Live: `en_aux` na transição 98 °C → stuck~~ → **obsoleto**; causa = `dem_130`.
2. ~~Patch em `strat_out` / `*obj.en`~~ → **obsoleto**; ver dimmer cal doc **19**.
3. **Aberto:** checksum PCM para flash — doc **20** (modelo TCM **não** aplica).

