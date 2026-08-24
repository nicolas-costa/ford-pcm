## 01 — Firmware, motor e ECU (contexto do projeto)

### O que é (estado real)

- **Veículo / propulsor (alvo desta pasta de docs)**: linha Ford com **motor Duratec HE** (ex.: 1.8/2.0 L usados em mercados como o Brasil em modelos contemporâneos ao PCM aqui estudado).
- **ECU**: PCM **ESU‑411** (Oak / Silver Oak), firmware distribuído em formato **PHF** (Packed Hex File) Ford.
- **Arquivo trabalhado**: `firmwares/9U75GB/9U75GB.PHF` — código estratégia interno **`9U75GB`** (não é o número Ford de serviço completo da peça).
- **Imagem BIN para IDA**: `firmwares/9U75GB/9U75GB.from_phf.aligned.bin` — **`0x200000`** bytes (2 MiB ROM lógica), alinhamento corrigido após PHF→BIN.

### O que deveria ser entendido na engenharia reversa

- Um **BIN plano** com instruções **PowerPC 32‑bit big‑endian** no fluxo usado no IDA (linha principal da análise).
- **VLE**: no firmware **TCM** `5U75` (Silver Oak), um scan explícito descartou VLE — binário tratado como **PPC puro**; ver `../ford-tcm/4f27e-docs/19-vle-scan-complete.md`. **Neste PCM `9U75GB` esse scan ainda não foi refeito**: não assuma VLE só porque o silício pode suportar (MPC55xx); até haver evidência semelhante aqui, documente como **PPC 32‑bit BE**.
- **SDA**: `r13` inicializado em **`0x00400000`** no boot estudado → variáveis “ globais ” do EABI ficam como `disp(r13)`.
- **Regiões úteis (ordem de grandeza)**:
  - ROM código/calibração: `0x000000`–`0x200000`
  - Periféricos tipo TPU/MIOS (I/O PWM): por volta de `0x0030xxxx`
  - RAM runtime: por volta de `0x003Fxxxx` até `0x00400000`

### Pipeline PHF → BIN (espelho do doc 01 do TCM)

O conversor está no projeto **`ford-tcm`** (`phf_parser`). Para **Silver Oak**, o header do PHF deve ser respeitado: **não** concatenar o payload cru (isso injeta marcadores de record no meio do código). Foi necessário, neste firmware, **forçar plataforma `SILVEROAK`** quando a detecção automática falhar e aplicar o **alinhamento** usado no TCM (shift global quando o BIN reconstruído fica fora de word boundary).

### Artefatos (fato)

| Artefato | Caminho | SHA256 |
|----------|---------|--------|
| PHF original | `firmwares/9U75GB/9U75GB.PHF` | `0afc2bdf779a8af60f087006db5c7226ad7128f581ea89846cc842599a2dd470` |
| BIN alinhado (IDA) | `firmwares/9U75GB/9U75GB.from_phf.aligned.bin` | `83617dd983722d30d1bb020dff2286239d16ea80b910c4a32ccd6d3fe1bffd3c` |

Projeto IDA opcional (se existir): `firmwares/9U75GB/9U75GB.from_phf.aligned.bin.id0` / `.id1` / `.nam` / `.til`.

### Anti‑padrões (não repetir)

- Converter PHF→BIN por **dump sequencial** sem parser de records: gera código falso e destrói xref.
- Abrir BIN no IDA com segmento ROM sem **execute**: a auto‑análise não cria funções (corrigir permissões `r-x` no segmento ROM).

### Próximos passos sugeridos

- (Opcional) Repetir o **scan PPC vs VLE** aplicado ao TCM (`19-vle-scan-complete.md`) sobre `firmwares/9U75GB/9U75GB.from_phf.aligned.bin` e atualizar esta secção se surgir evidência diferente do `5U75`.
- Adicionar **outros PHF** do mesmo motor/mercado em `firmwares/<outro_id>/` e comparar regiões de calibração (~`0x140000`–`0x160000`) e os blocos de mapa de ventoinha documentados em `02-engine-cooling-and-fan-pwm.md`.
