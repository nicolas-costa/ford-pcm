# Documentação — Duratec HE / PCM ESU‑411 (`ford-pcm`)

Índice (estilo `../ford-tcm/4f27e-docs`):

| Doc | Assunto | Estado |
|-----|---------|--------|
| [01 — Firmware, motor e ECU](01-firmware-motor-ecu.md) | Contexto, PHF→BIN, SDA/TOC | Válido; buraco PHF em `firmwares/README.md` |
| [02 — Arrefecimento e PWM](02-engine-cooling-and-fan-pwm.md) | Entrada + histórico de investigação; **resolução → doc 17** | **Atualizado 2026-08-23** |
| [03 — 9U75GB × 9U75HA](03-firmware-comparison-9U75GB-vs-9U75HA.md) | Diff binário GB×HA | Válido p/ “HA não cura”; **ignorar** trechos históricos que culpam latch sticky |
| [04 — Instrumentação live](04-live-ram-instrumentation-fan-latch.md) | UDS RAM, células, protocolo sessão | **Atualizado 2026-08-17** |
| [05 — Cadeia do atuador + teto de observação](05-fan-actuator-chain-and-observation-limits.md) | `sub_15270`→`0x306080/86`, doador 7M51, limites UDS+estático | **Novo 2026-08-18** |
| [06 — Valores reais: J2534 / multímetro](06-reading-the-real-values-j2534-multimeter.md) | Como quebrar o muro: dump do buraco, medição física | **Novo 2026-08-18** |
| [07 — Acesso à flash: Tactrix / ForScan / SBL](07-flash-access-tactrix-forscan-sbl.md) | Cliente OpenPort nativo, matriz de leitura definitiva, FEPS×SBL, VBF de cal | **Novo 2026-08-18** |
| [08 — Calibração real (dump ELMConfig)](08-real-calibration-dump-elmconfig.md) | Buraco preenchido, alinhamento validado, tabelas/escalares reais do `sub_15270` | **Novo 2026-08-18 — resolve o cal gap** |
| [09 — State machine `sel` (fan)](09-fan-sel-state-machine.md) | `sub_29F38`/`sub_2A430`, mapa RAM, **live refuta sombras UDS** | **Atualizado 2026-08-21** |
| [10 — Hipóteses estáticas PWM/enable](10-static-pwm-enable-hypotheses.md) | `sub_3264`/`outb` polaridade, writers TPU, `en_aux`/`en_hw` | **Novo 2026-08-21** |
| [11 — FORScan FANDC DID dead end](11-forscan-fandc-did-dead-end.md) | `0x1165` = RPM; `FANDC` sniff = `DID 0x1135 -> 0x3F8054` | **Atualizado 2026-08-22** |
| [12 — FANDC = RPM alvo, não duty](12-fandc-is-target-rpm-not-fan-duty.md) | Tabela `0x15DE24` °C→750/800/850; `sub_42688` vs `0x3FA754` | **Novo 2026-08-22** |
| [13 — Rede de demanda da ventoinha `0x43xxx`](13-fan-demand-network-0x43xxx.md) | 457 tabelas de cal; domínio 0..31; malha fechada de ECT (setpoint 205 °F); latch de histerese `sub_435D8` | **Entrada recomendada; novo 2026-08-22** |
| [14 — Varredura de cal: método e armadilhas](14-cal-table-sweep-method-and-gotchas.md) | Formato dos descritores, semântica do `interp1d`, **gotchas que geram tabelas falsas plausíveis**, checklist | **Leitura obrigatória antes de reproduzir a varredura; novo 2026-08-22** |
| [15 — Primer de decodificação](15-firmware-decoding-primer.md) | **XREF do IDA é cego para RAM**; descritores 1D/2D; biblioteca matemática `0x6C3xx–0x6C7xx`; prova de unidade; domínios inteiros | **PONTO DE PARTIDA para qualquer nova linha de investigação; novo 2026-08-22** |
| [16 — Procedimento de log de campo](16-field-log-procedure.md) | Checklist no carro, critério de aceite do setup, árvore de decisão dos seis candidatos | **Executado 2026-08-22** |
| [17 — Causa do stuck: `dem_130` e `0x3FA290`](17-fan-stuck-root-cause-dem130.md) | Atribuição fechada com 922 amostras de campo; `sub_452A8` é P puro; estimador `0x3FA290` diverge 0.51/min | **LEITURA PRINCIPAL; novo 2026-08-22** |
| [18 — Teste ram-air e vias de fix](18-ram-air-test-and-fix-paths.md) | Campo 2026-08-22: gate 3 confirmado, recaída confirmada; 7 vias de fix | **LEITURA; campo fechado 2026-08-22** |
| [19 — Proposta de patch `dem_130`](19-patch-proposal-dem130.md) | Dimmer ~10 % primeiro; fila tropical; log `--patch1` | **SPEC v3; 2026-08-23** |
| [20 — Checksum PCM vs TCM](20-pcm-checksum-vs-tcm.md) | Modelo CRC-16/ARC do TCM **refutado** no 9U75GB; próximo passo = bootloader/VBF | **Novo 2026-08-23** |

## Veredito curto (ago/2026)

- **RESOLVIDO NA ATRIBUIÇÃO (doc 17):** o stuck é causado **exclusivamente** por `dem_130`
  (`0x3FB130`, `sub_452A8`). No evento medido as outras cinco entradas do `max()` leram
  **0.000**, inclusive a de A/C. A demanda é puro termo P sobre `err = 0x3FA290 − 97.625`; o
  integrador é inerte (`Ki = 0`, clamps `0/0`). A predição estática bateu com o medido em três
  casas: 12.99 previsto contra 12.97 lido.
- **GATILHO IDENTIFICADO (doc 17 §9):** `0x3FA290` é **temperatura de ar estimada, em °F** —
  unidade provada por `fadds` com `ECT_F`, identidade provada pelo descritor `0x142830`
  (`did_hi = 0x0F` = **PID OBD de Intake Air Temperature**), com o layout do descritor validado
  contra quatro DIDs já conhecidos. Escrita só por `sub_22708` (`0x22B34`). **Subiu 0.51/min
  enquanto o líquido caiu 6.5 °C**, e o gate de saída exige `< 101.5`, logo inalcançável.
- **REENQUADRAMENTO:** `dem_130` é **proteção contra heat-soak de admissão**, não bug de
  cálculo. O defeito é **omissão**: o ramo nunca consulta a ECT no seu critério, então mantém
  42–45% de duty enquanto o motor desce a 72 °C. O A/C mascara por adicionar carga térmica.
- **VIA DE SAÍDA ÚNICA (doc 17 §9c):** `0x3FC62C` é **velocidade em mph** — provado por
  `1.609344` → PID `0x0D` em km/h (`sub_68244`, `0x682F0`–`0x68338`). O gate 3 de `sub_452A8`
  **zera `dem_130` acima de 40 mph = 64 km/h**. Nas 922 amostras de campo a velocidade foi
  `0.0`. O ramo não trava: ele só sai por velocidade, critério inalcançável em trânsito urbano.
    **Paliativo testável sem patch: rodar acima de 64 km/h.**
- **PATCHES (doc 19 v3):** **Dimmer primeiro** (~10 % duty no stuck, `x₂=29`). Validar IAT+ECT
  com `--patch1`. Depois gate 2 (~50 °C), termostato (45 °C), gate 1 (30 °C). Barra 45 °C
  descartada. **Checksum:** modelo TCM refutado (doc **20**); flash continua bloqueado.
- **CAMPO 2026-08-22 (doc 18 §8):** 1919 amostras, A/C off. Gate 3 **confirmado** (27/27
  acima de 64 km/h, 0 violações, 17 delas com `a290 > 101.5`). Recaída **na amostra
  seguinte** a 39.3 mph. O primeiro zero foi o gate 2 aos **59 km/h**, não o de velocidade.
  Rodar alivia e não cura. Fix de calibração passou de opcional a obrigatório.
- **RESSALVA CRÍTICA (doc 18 §3):** o gate 3 **não tem memória**. Ele zera `P`, `D` e `I`, mas
  `P` é recalculado da tabela sem estado, então `dem_130` volta ao mesmo valor no instante em
  que a velocidade cai. Rodar só é **cura** se a rodagem derrubar `0x3FA290` abaixo de
  101.5 °F e desarmar o gate 2. Por isso o teste de rodagem exige marcha lenta **depois** do
  trecho rápido — sem ela o log responde a pergunta menos útil das duas.
- **A tabela P é uma quase-degrau (doc 18 §1):** `0x14E940` vai de `y=0` em `x=0` para `y=8`
  em `x=0.1`. Um décimo de grau acima do setpoint já exige 25.8 % de duty. Banda morta zero.
  O termo D está achatado (seis `y` = 0) e o integrador tem `Ki = 0` com clamps `0/0`.
- **Sensor inocente:** PID `0x0F` medido em **51 °C** com `0x3FA290` em 42–43 °C — o modelo fica
  **abaixo** do sensor, e 51 °C de admissão com motor quente e ambiente de ~28 °C é normal.
  A causa é a estratégia de calibração, não hardware.
- **Método reutilizável (regra atualizada):** nomear célula de RAM pelo descritor de
  diagnóstico — `dword(EA_da_célula − 12)` dá `did << 16 | subtipo`, com `0x0163` = PID padrão
  e `0x0363` = DID Ford. Resolveu esta investigação sem log adicional.
- **REFUTADO:** windup de integrador (morto nas duas malhas), pressão de A/C (zero medido, e
  a tabela `0x15E3F0` satura em 4.0 nas pressões reais de 72–102 psi), e o candidato principal
  do doc 13.
- **CORREÇÃO QUE AFETA TODA A BASE (doc 17 §8):** `0x3F96D4` **não** é "ECT em °C". É
  temperatura de partida em **°F**, congelada por projeto (`min` histórico com piso `-40`,
  resemeada após 1680 s de soak). Leu 81.5 em 180/180 amostras com a ECT subindo 29 °C. Docs
  11/15 e a regra do projeto a ofereciam como referência de unidade — corrigido.

- **COMECE PELO DOC 15.** A cegueira das investigações anteriores era **ferramental**: o IDA
  reporta **zero XREF para toda a RAM** deste IDB (RAM não é segmento; acesso é relativo a
  `r13`). `ECT_F` tem 0 XREF e **109** referências reais. Toda conclusão anterior do tipo
  "esta célula tem um único writer" obtida por XREF é sem valor probatório. O doc 15 traz as
  quatro capacidades que destravam o firmware: descritores 1D/2D, XREF real de RAM,
  biblioteca matemática `0x6C3xx–0x6C7xx` (1400+ callsites) e prova de unidade física.
  Carregado automaticamente via `.cursor/rules/silveroak-decoding.mdc`.
- **ARMADILHA DO MÉTODO (doc 14):** a varredura de calibração **falha silenciosamente
  produzindo tabelas válidas e falsas**. Um erro de sinal de `0x10000` gerou 9 tabelas
  fictícias que passaram por toda a validação. Além disso **83% dos arrays ficam na faixa
  `0x120000–0x1556EC`, que diverge do PHF** — qualquer leitura de tabela feita no IDB do PHF
  está comprometida. Ler doc 14 antes de reproduzir ou citar números da varredura.
- **VIRADA (doc 13):** varredura mecânica de descritores de interpolação dumpou **457 tabelas
  de calibração real** (`logs/cal_tables_sweep.json`, cobertura 1D 98% / 2D 99%). Não existe
  mapa 2D no controle da ventoinha: a rede é inteiramente 1D. O duty é inteiro **0..31**
  (`0x3FB0B0 = 0x3FB0B8 * 100 / 31`), a rede de demanda inteira vive em `0x43xxx`, e
  `sub_43488` é **malha fechada de ECT com setpoint 205 °F**, que prediz liga a **97.5 °C** e
  desliga a **96.9 °C** — fecha a banda medida `97–99 °C` **só com estática**. Canal físico
  indicado: **`0x306090` via `sub_F654`**, não `0x306080`/`sub_15270` (docs 05/09/10).
- **Liga/desliga localizado (doc 13 §6):** o latch de histerese está em `sub_435D8`
  (`0x3FB040`), contra threshold tabelado `0x15E450` indexado por `0x3FC62C`, com banda de
  1 contagem. Não é escalar de ECT — por isso docs 05/08/09/10 não o acharam.
- **Alvo atual (doc 13 §7–§8):** no stuck a demanda vale 13 a 83–93 °C, impossível pela malha
  de ECT (exigiria 99.8 °C). Um único log UDS `0x23` das seis entradas do `max()` em
  `sub_435D8` aponta o culpado. Candidato principal: `0x3FB01C` (pressão de A/C, `sub_43318`).
- **Como coletar (doc 16):** `scripts/pcm_fan_demand_log.py` lê a rede inteira, grava CSV e
  **imprime o vencedor do `max()` na tela**, com a previsão da malha de ECT calculada das
  tabelas reais. A estática está esgotada; falta exclusivamente esse valor em runtime.

- **Problema atual (doc 02):** após ciclos curtos de resfriamento perto de `99→97 °C`, a ventoinha entra em regime preso/ativo e causa overcooling até perto de `72–80 °C`. Após desligar o veículo, o estado só reseta quando a temperatura cai para perto de `50 °C` (número exato ainda não medido). Objetivo: identificar o mecanismo de software/sinal externo que mantém o regime stuck e propor patch de menor risco.
- **FANDC reframed (doc 12):** `0x15DE24` é °C→**RPM** (750/800/850); `0x3F8054` é **rotação alvo** comparada a RPM em `sub_42688`. O “%” do FORScan é mentira de unidade — **não usar como duty de fan**.
- **Trilha live mais recente (doc 11):** `FANDC 0x1135` não discrimina o stuck físico (agora entendido: nem é duty). No stuck, os sinais relevantes foram `DID 0x091F -> 0x3F9D6C` e `DID 0x16AA -> 0x3FB0B8`, ligados estaticamente à cadeia `sub_43D78 -> sub_F778 -> sub_F654 -> pwm_commit_sub_3264(0x306090)`.
- **Estática 2026-08-21 (doc 10):** `outb=1` ⇒ PWM **OFF** (`duty=0`). Live `fan_fast`: `outb`/`cmd_pwm=1` o soak inteiro enquanto fan age → PCM **comanda OFF** neste driver. `en_aux`/`en_hw` saturados (≥2.5 / 1) — predicado real, não discrimina stuck. Próximo = **multímetro no fio** / segundo atuador.
- **FORScan `FANDC` (doc 11+12):** `DID 0x1165` = RPM (`0x3FA754`). Sniff `FANDC = 22 1135` → `0x3F8054`, mas semanticamente **setpoint RPM**, não ventoinha.
- **State machine (doc 09):** SM mapeada; sombras `sel`/`hw_*` não explicam atuação. `--burst` omitiu `en_hw`/`en_aux` (já flat no `--fast`).
- **BURACO PREENCHIDO (doc 08):** o dump full via ELMConfig (`9U75GB_8AFFZZFFC9J289305-2.bin`) tem a cal real; alinhamento provado (`both_differ=0%` no buraco). Merge em `9U75GB.MERGED_cal.bin`.
- **Cal real do `sub_15270` (doc 08):** tabelas/escalares **iguais ao doador 7M51** e **TabA achatada em 1.0**. O commit PWM físico existe (`0x306080`); o que não fecha ainda é por que as sombras RAM logadas (`cmd_pwm/outb/mode_hw`) não explicam a mudança física observada.
- **Aberto (doc 08):** threshold ECT liga/histerese mora numa camada anterior de duty/enable/arbitragem — precisa RE do caminho `ECT/derivado → descritor/latch → 0x306080`. Sem bloqueio de HW.

- **Cadeia HW fechada (doc 05):** `sub_15270` é o único driver → `0x306080` (PWM, `duty=f28−cmd_pwm`) e `0x306086` (enable `0x4800`/`0x4000`). `sub_3464`/`sub_3264` só chamados de lá.
- **Teto de observação (doc 05):** UDS `0x23` recusa os registradores TPU; RAM é sombra e fica **idêntica** entre OFF@36 °C e ON@97 °C (idle confirmado). E o `duty` do GB **não é calculável** no estático (`f28`+tabelas no buraco `0xFF`).
- **J2534/Tactrix testado (doc 07):** cliente OpenPort nativo funciona 100%, mas a strategy stock **não tem leitura de flash** — `0x35` serviceNotSupported (até desbloqueado) e `0x23` requestOutOfRange no range de cal. Transporte **nunca foi** o gargalo.
- **Programação exige FEPS/SBL (doc 07):** `10 85 → conditionsNotCorrect` = falta pré-condição. Era FEPS (18 V pino 13, provável para Focus MK2) ou SBL. Tactrix provavelmente **não gera 18 V FEPS**.
- **Melhor caminho (doc 07):** a calibração é um **VBF separado** = o próprio conteúdo do buraco. Obter o cal VBF resolve sem ler o ECU.
- **Doador 7M51:** BIN completo da família com cal populada; curvas extraídas como **referência estrutural** (TabA achatada → não reproduz os disparos do GB).
- **Descartado:** mais UDS `0x23` de RAM; leitura direta de TPU por estratégia stock; `0x35`/`0x23` de flash por strategy stock (provado inviável).

Firmwares: `firmwares/<id>/` — ver `firmwares/README.md`.
