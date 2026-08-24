# ford-pcm

Engenharia reversa do firmware do **PCM Ford ESU‑411** (motor **Duratec HE**), estratégia interna `9U75GB`.

O objetivo é reconstruir, com evidência objetiva, a lógica de boot, a inicialização de blocos em RAM, a arquitetura de despacho indireto e — no ramo ativo — o controle térmico da ventoinha (rede de demanda `0x43xxx`, latch de histerese, atuador PWM). Análise estática é o caminho principal; dinâmica (UDS `0x23`, logs de campo, Tactrix) entra quando a estática não fecha.

**Não flashar nada disto em veículo.** Pesquisa e análise. Sem lastro de bancada e sem checksum/assinatura resolvidos para patches de strategy, um BIN “quase certo” é um módulo morto.

## Alvo


| Campo             | Valor                                                                                                                                                              |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Módulo            | PCM ESU‑411 (ECU de motor; separado do TCM; ver [duratec_he-docs/README.md](duratec_he-docs/README.md))                                                            |
| Propulsor         | Ford **Duratec HE** (1.8/2.0 L — linha estudada neste repo)                                                                                                        |
| Estratégia        | `9U75GB` (código interno; não é o P/N Ford completo da peça)                                                                                                       |
| PHF de fábrica    | `firmwares/9U75GB/9U75GB.PHF`                                                                                                                                      |
| BIN PHF→BIN (IDA) | `firmwares/9U75GB/9U75GB.from_phf.aligned.bin` — shift **+3** nesta revisão                                                                                        |
| BIN análise (cal) | `firmwares/9U75GB/9U75GB.ELMConfig_realcal_IDA_aligned.bin` — merge com dump real de cal ([08](duratec_he-docs/08-real-calibration-dump-elmconfig.md))             |
| Tamanho           | `0x200000` (2 MiB)                                                                                                                                                 |
| SHA256 (PHF)      | `0afc2bdf779a8af60f087006db5c7226ad7128f581ea89846cc842599a2dd470`                                                                                                 |
| SHA256 (BIN PHF)  | `83617dd983722d30d1bb020dff2286239d16ea80b910c4a32ccd6d3fe1bffd3c`                                                                                                 |
| ISA no IDA        | PowerPC 32‑bit big‑endian, base `0x0`, segmento `ROM 0x000000..0x200000` (`r-x`)                                                                                   |
| Decode            | PPC 32‑bit BE neste PCM; scan VLE explícito **ainda não refeito** aqui (no TCM `5U75` foi descartado — [ford-tcm](../ford-tcm/4f27e-docs/19-vle-scan-complete.md)) |


O BIN **não** é dump linear do PHF: concatenar records injeta marcadores no meio do código (pipeline em `../ford-tcm/phf_parser` e [01](duratec_he-docs/01-firmware-motor-ecu.md)). O **shift de alinhamento é por revisão** — `9U75GB` exige **+3**, `9U75HA` exige **0** ([03](duratec_he-docs/03-firmware-comparison-9U75GB-vs-9U75HA.md)).

Comparação `9U75GB` × `9U75HA`: [03-firmware-comparison-9U75GB-vs-9U75HA.md](duratec_he-docs/03-firmware-comparison-9U75GB-vs-9U75HA.md). Trocar HA por GB **não cura** o fan stuck/overcooling.

## SILVEROAK

No código e na documentação versionada, **SILVEROAK** aparece em **duas camadas** — não são a estratégia nem o part number do módulo:


| Camada                  | Onde                                                                                                              | O que é                                                                                                        |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Plataforma PHF**      | `../ford-tcm/phf_parser/utils.py` (`detect_platform`)                                                             | String `SILVEROAK` no header do PHF; seleciona o extrator em `phf_to_bin.py`.                                  |
| **Container / records** | [01](duratec_he-docs/01-firmware-motor-ecu.md), [ford-tcm/20](../ford-tcm/4f27e-docs/20-phf-byte31-corruption.md) | PHF Silver Oak: records de 38 bytes, carry byte no byte 31, imagem reconstruída de 2 MiB.                      |
| **Buraco estrutural**   | [firmwares/README.md](firmwares/README.md), [08](duratec_he-docs/08-real-calibration-dump-elmconfig.md)           | De ~`0x1556EC` até pelo menos `0x165000` o BIN só do PHF fica `0xFF` — **83% dos arrays de cal** e o TOC real. |


`phf_to_bin.py` assume imagem **2 MiB** para `platform == "SILVEROAK"` (`2097152` bytes).

**Imagem correta para tabelas e IDA:** o merge **realcal** (`9U75GB.ELMConfig_realcal_IDA_aligned.bin`), não o IDB do PHF puro ([15](duratec_he-docs/15-firmware-decoding-primer.md) §1).

**DESCONHECIDO neste repo:** MCU exato e significado de “Silver Oak” fora do PHF/parser — não inferir hardware só pelo rótulo.

## Método (anti-fanfic)

- **FATO** — endereço, bytes, instrução ou dump.
- **HIPÓTESE** — inferência com lastro observável, marcada como tal.
- **DESCONHECIDO** — sem evidência.

Regras: assembly e bytes mandam; XREF sozinho não fecha com `mtlr`/`blrl` ou `mtctr`/`bctr`; nome de função/struct só com assinatura comprovada. **XREF do IDA retorna 0 para toda a RAM** neste IDB — usar `scripts/ida_ram_xref.py` ou varredura por `r13` ([15](duratec_he-docs/15-firmware-decoding-primer.md) §2).

Formato de achado: EA + snippet + interpretação + impacto + 3 bullets provados + um próximo passo de maior ROI.

## O que já está carimbado (entrada)

Âncoras dos docs 01–20; citação completa em cada ficheiro.

- **Boot / SDA:** `r13 = 0x00400000` no boot estudado; heurística `lis r13,0x40 ; addi r13,r13,0` em `0x244` ([01](duratec_he-docs/01-firmware-motor-ecu.md)).
- **TOC:** `r2 = 0x163110` → `disp(r2)` = calibração e descritores ([15](duratec_he-docs/15-firmware-decoding-primer.md) §1).
- **Biblioteca matemática:** `0x6C37C`–`0x6C7FC` — interp 1D/2D, `max`/`min`/`clamp`, filtro passa-baixa ([15](duratec_he-docs/15-firmware-decoding-primer.md)).
- **Varredura de cal:** **457** descritores em `logs/cal_tables_sweep.json` (308 1D, 149 2D); rede da ventoinha inteira em `0x43xxx`, duty inteiro **0..31** ([13](duratec_he-docs/13-fan-demand-network-0x43xxx.md), [14](duratec_he-docs/14-cal-table-sweep-method-and-gotchas.md)).
- **Malha ECT:** `sub_43488` — setpoint **205 °F**, banda medida ~97–99 °C; latch `sub_435D8` em `0x3FB040` ([13](duratec_he-docs/13-fan-demand-network-0x43xxx.md)).
- **Stuck (atribuição fechada):** `dem_130` em `0x3FB130`, `sub_452A8` — proteção de admissão (IAT estimada `0x3FA290`), não malha de ECT; 922 amostras de campo ([17](duratec_he-docs/17-fan-stuck-root-cause-dem130.md)).
- **Atuador físico indicado:** `0x306090` via `sub_F654` → `sub_3264` — não `0x306080`/`sub_15270` como commit final ([13](duratec_he-docs/13-fan-demand-network-0x43xxx.md), [05](duratec_he-docs/05-fan-actuator-chain-and-observation-limits.md)).
- **FANDC / DID:** `0x3F8054` = **rotação alvo em rpm**, não duty de ventoinha ([11](duratec_he-docs/11-forscan-fandc-did-dead-end.md), [12](duratec_he-docs/12-fandc-is-target-rpm-not-fan-duty.md)).
- **Checksum:** modelo CRC-16/ARC do TCM **refutado** no PCM; engine `sub_18F88` parcialmente reproduzida — flash de patch de strategy **bloqueado** ([20](duratec_he-docs/20-pcm-checksum-vs-tcm.md)).

Índice: [duratec_he-docs/README.md](duratec_he-docs/README.md). Ordem sugerida para nova linha: [15](duratec_he-docs/15-firmware-decoding-primer.md) → [14](duratec_he-docs/14-cal-table-sweep-method-and-gotchas.md) → [13](duratec_he-docs/13-fan-demand-network-0x43xxx.md) → [17](duratec_he-docs/17-fan-stuck-root-cause-dem130.md).

No IDA: segmento `ROM` com `r-x`; IDB recomendado sobre o BIN **realcal** ([15](duratec_he-docs/15-firmware-decoding-primer.md)).

## Layout versionado

```
duratec_he-docs/   achados e índice da análise (PCM Duratec HE)
firmwares/         PHF/BIN/IDB por estratégia (ver firmwares/README.md)
scripts/           UDS, logs de campo, varredura IDA, checksum
logs/              saídas de varredura e logs de campo (CSV/JSON)
```

Ferramenta de trabalho: IDA Pro + MCP Python. Renomear no IDB só com assinatura comprovada.

## PHF (`../ford-tcm/phf_parser`)

O conversor PHF→BIN **não** está neste repo — usa o parser do projeto `ford-tcm`.

```python
from phf_parser import read_phf, phf_to_bin, write_phf

phf = read_phf("firmwares/9U75GB/9U75GB.PHF")
print(phf.platform)          # detect_platform: SILVEROAK | SPANISHOAK | BOAK | GOAK

phf_to_bin(phf, "firmwares/9U75GB/9U75GB.from_phf.aligned.bin", apply_alignment_fix=True)
```

Antes de confiar no aligned: validar shift com âncoras ([firmwares/README.md](firmwares/README.md)) — assinatura de floats em `0x14937C`, boot `r13` em `0x244`. Record SILVEROAK e carry byte: [ford-tcm/20](../ford-tcm/4f27e-docs/20-phf-byte31-corruption.md).

## Scripts úteis


| Script                                 | Uso                                                           |
| -------------------------------------- | ------------------------------------------------------------- |
| `scripts/ida_ram_xref.py`              | XREF real de células RAM (`r13`) — o IDA não mostra           |
| `scripts/ida_cal_table_sweep.py`       | Varredura de descritores 1D/2D → `logs/cal_tables_sweep.json` |
| `scripts/pcm_fan_demand_log.py`        | Log de campo da rede `0x43xxx` + vencedor do `max()`          |
| `scripts/pcm_ram_dump.py`              | Dump UDS `0x23` de células RAM                                |
| `scripts/pcm_checksum_verify.py`       | Verificação checksum PCM (modelo parcial — doc 20)            |
| `scripts/pcm_fan_normal_path_patch.py` | Geração de patch cal (dimmer `dem_130` — doc 19)              |


Procedimento de log no carro: [16-field-log-procedure.md](duratec_he-docs/16-field-log-procedure.md).

## Patches de calibração (ventoinha / `dem_130`)

Além da RE de boot/IO/ventoinha, o repo documenta **patches de calibração** para o ramo `sub_452A8` — overcooling após ciclos curtos de resfriamento (~99→97 °C) com duty preso ~32–45% enquanto a ECT cai para ~72 °C ([17](duratec_he-docs/17-fan-stuck-root-cause-dem130.md), [18](duratec_he-docs/18-ram-air-test-and-fix-paths.md)).

**Contexto stock:** gate 2 arma ~38.6 °C; termostato `sp` = 36.5 °C; curva P quase-degrau (`0x14E940`); gate 3 zera acima de **40 mph** sem memória — rodar alivia mas não cura se `0x3FA290` > 101.5 °F ([17](duratec_he-docs/17-fan-stuck-root-cause-dem130.md) §9, [18](duratec_he-docs/18-ram-air-test-and-fix-paths.md) §8).

**Sintomas atacados (causa → patch):**


| Sintoma                                | Alavanca                                         | Doc                                                                                                                  |
| -------------------------------------- | ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| Duty ~32–45% com ECT ~83–93 °C (stuck) | Dimmer Patch 2: curva P `x₂=29` → ~10 % no stuck | [19](duratec_he-docs/19-patch-proposal-dem130.md)                                                                    |
| Proteção acorda cedo (~38.6 °C)        | Gate 2 → ~50 °C (fila)                           | Patch 2b                                                                                                             |
| Alvo de admissão baixo (36.5 °C)       | Termostato → 45 °C (fila)                        | Patch 2c                                                                                                             |
| Piso climático                         | Gate 1 → 30 °C (fila)                            | Patch 2d                                                                                                             |
| Saída por velocidade / ECT             | Gate 3 / cave asm (fila)                         | [18](duratec_he-docs/18-ram-air-test-and-fix-paths.md), [19](duratec_he-docs/19-patch-proposal-dem130.md) apêndice D |


**Fila operacional (doc 19 v3):** 1º **dimmer** (~10 % no stuck). Validar IAT+ECT com `--patch1`. Depois gate 2, termostato, gate 1 — **um tema por flash**. Barra 45 °C descartada.

Qualquer imagem patcheada exige checksum de strategy resolvido — modelo TCM **não** porta; ver [20](duratec_he-docs/20-pcm-checksum-vs-tcm.md). **Não flashar** sem verificar ck.

## Limites atuais

- **Checksum / flash:** modelo CRC-16/ARC do TCM refutado; transporte VBF/PHF e patch de branch em cave **DESCONHECIDO** ([20](duratec_he-docs/20-pcm-checksum-vs-tcm.md)).
- **Leitura stock:** strategy stock não expõe flash/cal por `0x35`/`0x23` — Tactrix OpenPort OK, mas sem read de cal ([07](duratec_he-docs/07-flash-access-tactrix-forscan-sbl.md)).
- **UDS RAM:** sombras RAM idênticas OFF@36 °C vs ON@97 °C; TPU `0x306080`/`0x306086` não legível por `0x23` ([05](duratec_he-docs/05-fan-actuator-chain-and-observation-limits.md)).
- **PHF puro:** buraco `0xFF` em cal — não usar para tabelas; só realcal ou dump ELMConfig ([08](duratec_he-docs/08-real-calibration-dump-elmconfig.md)).
- **VLE:** scan PPC vs VLE neste PCM ainda não executado ([01](duratec_he-docs/01-firmware-motor-ecu.md)).



## Licença / uso

Pesquisa. Sem garantia. Não usar em veículo sem responsabilidade própria e sem fechar checksum, bootloader e hardware.