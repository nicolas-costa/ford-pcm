# 19 — Proposta de patch: proteção de admissão (ventoinha)

**Data:** 2026-08-23 (v3.1 — §7 codecave futura; scan cave `0x074CA8`)  
**Firmware:** 9U75GB realcal (Duratec HE)  
**Status:** nenhum patch aplicado. Flash bloqueado até checksum — ver **[doc 20](20-pcm-checksum-vs-tcm.md)** (modelo TCM **refutado** para PCM).  
**Dependência:** docs 17–18 (o que o carro faz hoje)

Como o catálogo do TCM: eixo **duty desta proteção vs ar estimado, IAT, ECT e km/h**.
Bytes no apêndice A.

> **Fila (operador):** 1º **dimmer** (Patch 2, ~9–10 % no stuck). Validar IAT+ECT em
> campo. Depois gate 2 (~50 °C), termostato (~45 °C), gate 1 (~30 °C) — um tema por flash.
> **Barra 45 °C descartada** (cheating). Sem mexer no retrato de partida (idle 750).

> **Checksum:** sem modelo validado nesta strategy. Não gerar imagem de gravação.

---

## Stock — três camadas (referência)

Com partida congelada **27.5 °C** (`0x3F96D4` = 81.5 °F):

| Camada | Stock | Papel |
|---|---|---|
| Gate 1 (piso absoluto) | 26.7 °C (80 °F) | Irrelevante com motor quente |
| **Gate 2** (relativo) | **arma ~38.6 °C** | `estimado − partida ≥ 20 °F` |
| **Termostato** (`sp`) | **36.5 °C** | `err = estimado − sp` |
| Curva P | relé | 0.1 °F de erro → ~26 % duty |

Ford deixou **~2 °C** entre o ponto de arme (gate 2) e o alvo — por isso o salto 0→32 %
numa amostra. Não é bug.

---

## Patch 2 — Dimmer — **próximo flash** (único neste flash)

### Comportamento

- Gates e termostato **stock**. A proteção **ainda acorda ~38.6 °C**.
- Curva P deixa de ser relé: duty sobe **devagar** com o erro.
- **Alvo de cal:** **~9–10 % duty** no regime stuck (estimado ~43 °C, `err ≈ +11 °F`).
  No arme (~38.6 °C) fica **~3 %** — aceitável; o teste de campo foca no stuck.

### Duty projetado (interp da tabela P, não física)

| Momento | Stock | Patch 2 (x₂=29) |
|---|---|---|
| Arme ~38.6 °C | 31.5 % | **~3.3 %** |
| Stuck ~43 °C | 42.9 % | **~10.1 %** |
| Trigger futuro 50 °C / alvo 45 °C | 39 % | **~8.0 %** |

`duty = P/31 × 100`. Transferência térmica **duty → ΔECT** é física pura — ver §5.

### Aceite (flash)

- `p130` e `dem_130` no stuck: **8–12 %** (não ~32 %).
- `WINNER=dem_130` ainda no stuck — só o volume mudou.
- Falha se duty continuar ~32 % (cal não pegou ou imagem errada).

### Aceite (campo, pós-flash)

Ver §4. Resumo: ECT **não** deve cair para ~72 °C em poucos minutos como stock; IAT
(estimado + sensor) deve **estabilizar** ou subir menos que stock.

**Não misturar** neste flash com gate 2, termostato nem gate 1.

Implementação: apêndice A.

---

## Fila depois do dimmer (não neste flash)

| # | Patch | Comportamento | Bytes (resumo) |
|---|---|---|---|
| 2b | Gate 2 → ~50 °C | Só entra se `estimado − partida ≥ ~40.5 °F` | `0x15E5E4` 20→40.5 |
| 2c | Termostato → 45 °C | Empurra estimado para 45 °C, não 36 °C | `0x14E910` / `y@86` |
| 2d | Gate 1 → 30 °C | Piso climático tropical | `0x15E5E8` 80→86 °F |
| 3 | Teto P=4 | Cap deste ramo ~13 % | `0x15E5EC` |
| 6 | Saída (km/h / ECT) | doc 18 | vários |

**Descartado:** barra/interruptor 45 °C; desligar proteção; encurtar memória de partida.

Com **gate 2 + termostato** (flash futuro), o stuck de ontem nem arma (`dem_130 = 0`).
O dimmer sozinho é o teste honesto da curva P antes de mexer nos gates.

---

## §4 — Protocolo de campo: manutenção IAT e ECT (pós-dimmer)

Objetivo: medir se **~10 % duty** mantém temperaturas aceitáveis sem overcool de ECT.

### Logger

```bash
python3 scripts/pcm_fan_demand_log.py --smoke
python3 scripts/pcm_fan_demand_log.py --patch1
```

Perfil `--patch1`: `dem_130`, `dem_ect_03c`, `ect_f`, `t_a290`, `iat_f`, `iat_filt`,
`iat_pid0f`, `err130`, `p130`, `raw_0b8`, `delta_start`, `winner` + `ect_c_obd` (PID 0x05).

### Sequência (A/C off)

1. Religada a quente, marcha lenta parado até `WINNER=dem_130` (~7 min a partir do KOEO
   doc 18 §3b).
2. **Manter 10 min** com `dem_130` ativo — janela principal.
3. Anotar ECT OBD e `ect_f` no início e fim; idem `t_a290` e `iat_f`.

### Critérios (primeira passagem)

| Métrica | Stock (referência) | Aceite pós-dimmer |
|---|---|---|
| `duty_pct_calc` com `dem_130` | ~32–43 % | **8–12 %** |
| ΔECT em 10 min (stuck) | ~−20 °C (82→72) | **> −10 °C** (menos agressivo) |
| `t_a290` em 10 min | sobe ~0.5 °F/min | **≤ stock** (não piorar) |
| `iat_f` vs termômetro | doc 17 §9 | erro ≤ 3 °C se medir sensor |

Falha duro: ECT < 78 °C com estimado < 45 °C — overcool continua; considerar flash 2b
(gate 2) sem esperar mais cal na curva P.

### O que o log **não** fecha

`duty → °C/min` não é modelado no PCM. Medido em campo (stock ~42 %): **~−2 °C/min**
com ECT ~80 °C; com **~10 %** estimamos **~−0,4 °C/min** (proporcional grosseiro) —
só o log confirma.

---

## §5 — Nota: duty → ECT (física, não spec)

| Duty (medido stock) | ΔECT/min (ECT ~80–95 °C, parado) |
|---|---|
| ~42 % (`dem_130` stuck) | **−2 a −2.5 °C/min** |
| ~34 % (idle quente) | **−3.5 a −4.5 °C/min** |
| ~10 % (projetado) | **~−0,4 a −1 °C/min** (ordem de grandeza) |

Não linear; depende de ECT inicial, ambiente e carga. Não usar para calibrar a tabela P.

---

## Patch 6 — Quando desliga (hoje: 64 km/h)

| ID | Cal? | Comportamento |
|---|---|---|
| **6a** | sim | Escalar `0x15E5E0` em **mph** (ex. 40 mph → **25 mph** ≈ 40 km/h) |
| **6b** | sim* | Trocar comparador de velocidade por `ECT_F` — **perde** gate 3 |
| **6c** | **codecave** | Velocidade **ou** guardrail ECT — ver **§7** |

\*6b sozinho não é o produto desejado se quiser manter corte por velocidade.

---

## §7 — Melhoria futura (pode **não** ser implementada): codecave guardrail ECT

**Status:** especificação de produto apenas. **Não está na fila** de flash. Só entra em
discussão se, **depois** de dimmer + gates de cal (§fila), o log `--patch1` ainda mostrar
overcool (ECT < 78 °C com estimado < 45 °C).

### Intenção (failsafe, não controle normal)

O dimmer e os gates 2b/2c/2d devem evitar que este mecanismo dispare no dia a dia. A
codecave é **rede de segurança** contra super-resfriamento do líquido quando `dem_130`
ainda ganha o `max()`.

| ECT (`0x3FAED8`, °F) | Efeito |
|---|---|
| **< 185 °F (85 °C)** | **Bloqueia** heat-soak (`dem_130` → reset, como gate hoje) |
| **> 194 °F (90 °C)** | **Remove** o bloqueio — gates 1/2/3 normais voltam a decidir |
| **185–194 °F** | **Histerese:** mantém o estado anterior (evita chattering) |

**Não arma** heat-soak ao passar 90 °C — só torna o ramo **elegível** de novo. Quem arma
continua sendo gate 2 + termostato.

No stuck medido (ECT 82 → 72 °C, doc 17): este guardrail **teria cortado** abaixo de 85 °C.

### Limiares chumbados no código (recomendado)

Os valores **85 °C / 90 °C** podem ficar como **immediatos float na codecave** (`lfs` de
pool na própria cave), **sem** entradas de cal:

- **Prós:** failsafe fixo; patch de cal VBF não muda o guardrail; menos superfície.
- **Contras:** retunar exige reflash de **código** + checksum de strategy (não só cal).

Se no futuro quiser calibrável, dois floats no pool da cave bastam — mas para v1 chumbado
é aceitável.

### Estado da histerese (RAM)

A faixa 85–90 °C exige **1 bit de estado** persistente entre amostras de `sub_452A8`:

- **HIPÓTESE:** byte dedicado em SDA (`r13`), ou bit livre num `u8` já mapeado perto de
  `0x3FB040` (latch da ventoinha em `sub_435D8`).
- **DESCONHECIDO até IDA:** varrer com `scripts/ida_ram_xref.py` antes de escolher a célula.
- Inicializar **0** (não bloqueado) em boot — comportamento stock até primeira travessia.

### Onde hookar (assembly conhecido)

`sub_452A8` (`0x452A8`): os três gates fazem **reset** de P/D/I se qualquer um disparar
(doc 17 §2, trecho `0x452F8`–`0x45324`). O guardrail ECT deve convergir para o **mesmo
caminho de reset** (`0x45324` / `*v9 = 0`), não substituir os gates existentes.

Ordem lógica proposta:

```text
1. Gates stock 1/2/3 (cal)
2. Se passou: avaliar guardrail ECT (codecave) → se bloqueado, reset
3. Senão: calcular P/D/I
```

Gate 3 (VSS) pode permanecer em cal; o guardrail ECT é **quarto** critério de reset.

### Espaço de codecave — varredura preliminar no BIN (2026-08-23)

Imagem: `9U75GB.ELMConfig_realcal_IDA_aligned.bin`, região código `0x0–0x100000`.

| Achado | EA | Tamanho | Nota |
|---|---|---|---|
| **Padding `0xFF`** | `0x074CA8`–`0x0FFFFF` | **~557 KiB** | Última insn não-FF antes: `0x074CA0` = `blr` |
| Padding pequeno | `0x000059`, `0x00013A` | dezenas de B | Insuficiente / no boot |
| Buraco cal | `0x1556EC`+ | dados float | **Não** usar para código executável |

**FATO (IDA, 2026-08-23):** `xrefs_to 0x74CA8` = **0**. Última função real: `sub_74BC4`
(`blr` @ `0x74CA0`). Padding `0xFF` a partir de `0x74CA8`. Busca de bytes `07 4C A8` no ROM:
**0 matches**.

**DESCONHECIDO (bloqueia implementação):**

1. ~~**Xrefs** para `0x074CA8+`~~ — **fechado: 0 xrefs.**
2. **Checksum** da strategy após patch de branch `sub_452A8` → cave.
3. **Célula RAM** do latch de histerese.

**Hook (assembly `sub_452A8`):**

```text
0x452F8  gate1  estimado < 80 °F        -> 0x45324 reset
0x4530C  gate2  delta < 20 °F           -> 0x45324 reset
0x4531C  gate3  speed > 40 mph          -> 0x45334 ativo
0x45324  reset P/D/I (f29)
0x45334  path ativo (interp sp, P, …)
```

Codecave ECT: inserir **após** `0x45320` (gate 3 OK), **antes** de `0x45334` — quarto
critério que pode mandar para `0x45324`.

**Próximo passo de maior ROI (quando/se retomar):** escolher byte RAM para `hs_ect_block`
(`ida_ram_xref.py`); esboçar rotina em `0x74CA8`; patch `bl` em `0x45320`.

### Pseudocódigo (produto, não assembly final)

```text
ect = *0x3FAED8   // °F, FATO doc 17
if ect < 185.0:
    hs_ect_block = 1
elif ect > 194.0:
    hs_ect_block = 0
// else: hs_ect_block unchanged

if hs_ect_block:
    goto dem130_reset   // mesmo que gate 3 hoje
// else: fluxo stock (gates + P)
```

### Critério para implementar ou descartar

| Implementar só se… | Descartar se… |
|---|---|
| Cal (dimmer + 2b + 2c) não segura ECT no `--patch1` | Log mostra ECT estável > 80 °C com duty ~10 % |
| Checksum strategy resolvido | Sem IDA para XREF da cave |
| Célula RAM do latch identificada | Cal 6a (VSS mais baixo) já resolve o sintoma |

---

## Ordem de flash

1. **Dimmer** (Patch 2). Log `--patch1`, validar duty ~10 % e ECT menos agressiva.  
2. Se ainda overcool: **gate 2** (~50 °C), um flash.  
3. **Termostato** 45 °C + **gate 1** 30 °C (podem ir juntos).  
4. Teto / gate 6a (VSS) se ainda precisar.  
5. **§7 codecave ECT** — só se cal não bastar; **pode nunca sair do papel**.

---

## Apêndice A — bytes

Imagem: `9U75GB.ELMConfig_realcal_IDA_aligned.bin`. ABORT se o original não bater.

| Patch | EA | Stock | Novo |
|---|---|---|---|
| **2 dimmer** `x[2]` | `0x14E950` | 0.1 | **29.0** |
| 2 dimmer `x[3]` | `0x14E958` | 15 | 40 |
| 2 dimmer `x[4]` | `0x14E960` | 40 | 80 |
| 2b gate 2 | `0x15E5E4` | 20.0 °F | 40.5 |
| 2c termostato | `0x14E918` (`y` @ `x`=86) | 100.0 | ~120.5 (→ sp=113 °F @ 81.5) |
| 2d gate 1 | `0x15E5E8` | 80.0 °F | 86.0 (30 °C) |
| 3 teto | `0x15E5EC` | 31 | 4 |
| ~~1 barra 45~~ | ~~`0x15E5E8`~~ | — | **descartado** |

Faixa `0x14E9xx`: só realcal (PHF mentiu).

---

## Apêndice B — codecave (futuro, §7)

| Item | Valor / status |
|---|---|
| Cave candidata | **`0x074CA8`** (padding `0xFF`) |
| Última função antes | **`sub_74BC4`** @ `0x74BC4`, termina **`0x74CA0` `blr`** |
| Bytes `0x74CA4` | `0x4DD53212` — dword órfão, **0 xrefs** |
| **Xrefs → `0x74CA8`** | **0** (IDA, 2026-08-23) |
| Padrão `07 4C A8` no ROM | **0 matches** (sem ponteiro embutido óbvio) |
| Tamanho rotina estimado | 128–256 B; padding disponível **~557 KiB** |
| `ECT_F` | `0x3FAED8` (°F) |
| Limiares (chumbados) | 185 / 194 °F (85 / 90 °C) |
| Estado histerese | **DESCONHECIDO** — célula RAM a definir |
| Hook proposto | Após gate 3 (`0x45320` `ble loc_45334`), antes do path ativo |
| Reset path | `0x45324` (`stfs f29` em P/D/I) |
| Cave IDA artefato | `sub_7CCF0` gigante em região `0xFF` alta — **não** usar; cave em `0x74CA8` é pré-burro |
| Checksum strategy | **DESCONHECIDO** |

---

## Changelog

| Ver | Nota |
|-----|------|
| v1–v1.4 | Catálogo técnico (EA-first). |
| v2 | Linguagem de comportamento. Barra vs alvo. |
| v3 | Barra 45 °C fora. Dimmer x₂=29 (~10 % stuck). Fila tropical G2/termostato/G1. Log `--patch1`. Duty→ECT empírico, não spec. |
| v3.1 | §7 codecave ECT (futuro, opcional). Cave `0x074CA8` scan bin. Limiares chumbados. Apêndice B. |
| v3.2 | IDA: **0 xrefs** em `0x74CA8`; `sub_74BC4` última função; hook após `0x45320`. |
