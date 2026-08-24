## 03 — Comparação 9U75GB × 9U75HA

> **Nota de escopo:** este documento responde uma pergunta específica: trocar `9U75GB` por `9U75HA` explica ou cura o overcooling/fan stuck?  
> A definição canônica do problema, funcionamento da ventoinha PWM, objetivo atual e critérios de investigação ficam no doc **02**. O estado mais recente dos DIDs `FANDC`/`FANVAR` e da trilha `0x091F/0x16AA/0x306090` fica no doc **11**.


> **2026-08-17:** “HA não cura o stuck” **continua válido**. A causa **não** é o latch sticky (`0x3FAA9C` = 0 no live). Enable físico = `en_cmp` ∪ `en_aux` — ver doc **02**. Trechos que culpam o latch são contexto histórico do diff.

### Artefatos

| Firmware | PHF | BIN alinhado | SHA256 BIN |
|---|---|---|---|
| 9U75GB | `firmwares/9U75GB/9U75GB.PHF` | `firmwares/9U75GB/9U75GB.from_phf.aligned.bin` | `83617dd983722d30d1bb020dff2286239d16ea80b910c4a32ccd6d3fe1bffd3c` |
| 9U75HA | `firmwares/9U75HA/9U75HA.PHF` | `firmwares/9U75HA/9U75HA.from_phf.aligned.bin` | `1f8bb5cb1efec5e04c67aff4c821e1784544ce5adc24778b897dca7dc8a8ef05` |

Ambos com 0x200000 bytes (2 MiB ROM).

### Detalhe importante: alinhamento PHF→BIN é **por revisão**

- `9U75GB`: shift `+3` (raw → aligned).
- `9U75HA`: shift `0` (raw já alinhado).

Heurística usada: assinatura de mapa de ventoinha `[15.0, 25.0, 40.0, 45.0, 55.0, 100.0, 100.0, 100.0]` deve cair em endereço alinhado `% 4 == 0`. Em HA isso só ocorre com shift 0; em GB exige shift +3.

> Conclusão prática: **nunca aplique shift fixo cego** a um BIN Silver Oak novo. Sempre validar com 2 ou 3 âncoras (mapa de ventoinha em `0x14937C`, instrução `lis r13,0x40 ; addi r13,r13,0` em `0x244`, e a presença de `lbz r?, -21860(r13)` em `0x39378`).

---

### Resultado do diff (16 KiB páginas)

| Faixa | Bytes diff |
|---|---|
| `0x000000`–`0x001000` | 4 (string `9U75GB` → `9U75HA`) |
| `0x132000`–`0x133000` | 11 |
| `0x134000`–`0x13C000` | 1688 |
| `0x13D000`–`0x13F000` | 177 |
| `0x140000`–`0x141000` | 28 |
| `0x145000`–`0x147000` | 917 |
| `0x14B000`–`0x151000` | 146 |

**Zonas iguais** (byte‑perfect): `0x008000`–`0x00F000`, `0x00F000`–`0x075000` (todo o código analisado), `0x075000`–`0x132000`, `0x156000`–`0x16F000` e `0x170000`–`0x200000`.

### Código de gestão térmica é idêntico

Verificado byte a byte:

- `sub_38F70` (selector) — `0x38F70..0x39340` → 0 diffs
- `sub_39344` (latch helper) — `0x39344..0x393E0` → 0 diffs (incluindo `stb r0,-21860(r13)` em `0x393C0`)
- `sub_22708` (threshold writer) — `0x22708..0x22B70` → 0 diffs (incluindo `stfs ...,-23920(r13)` em `0x22B34`)

**Implicação direta**: trocar GB por HA **não remove o latch**. A causa raiz do "fan stuck ON" é a **mesma** em ambos.

### Mapa de duty `[15,25,40,45,55,100]` em `0x14937C` — idêntico

`0x14937C..0x149800` → 0 diffs. Os "degraus 45 %" estão fixos entre revisões.

---

### Diferenças notáveis em calibração (sample)

> Endereços ROM e valores `>f` BE. Lista parcial; ver scan completo em `.ida-mcp/`.

| EA | GB | HA | Hipótese (heurística) |
|---|---|---|---|
| `0x132740` | 1.200 | 0.900 | ganho |
| `0x132748` | 1.200 | 0.790 | ganho |
| `0x13274C` | **1300** | **1200** | RPM (−100) |
| `0x132750` | 1.200 | 0.700 | ganho |
| `0x1342F4` | 850 | 550 | RPM/torque |
| `0x1342F8` | 1021 | 721 | RPM/torque |
| `0x134698`,`0x13469C` | 0.050 | 0.000 | small offset removido |
| `0x134D44..0x134D64` | `[1, 2, 6, 30, 90]` | `[3, 6, 30, 60, 120]` | eixo de **tempo/rate** alargado em HA |
| `0x134EAC` | −20 | −256 | sentinel |
| `0x134EB0`,`0x134EB8` | 1.300 | 1.000 | gain trim |
| `0x134EBC` | **70.0** | 0.000 | provável temperatura (zerada) |
| `0x134EC4` | **100.0** | **50.0** | provável temperatura |
| `0x134ECC` | **125.0** | **100.0** | provável temperatura |
| `0x134EDC` | 190 | 200 | provável temperatura |
| `0x1354C4..0x1354EC` | `-0.15` constante | `[0.35,0.35,0.35,0.28,0.20,0.08,0.05,0.05,...]` | **bias/histerese reformulado** |

> Atenção: rótulos "temperatura/RPM/ganho" são heurísticos a partir das ordens de grandeza. Validar com xref no IDA quando interessar.

## 03 — Comparação firmware `9U75GB` × `9U75HA`

> **Atualização 2026-08-17:** a conclusão “HA não remove o stuck” **permanece**. A narrativa de que a causa raiz é o **latch sticky `0x3FAA9C`** foi **refutada em live** (sempre 0 no overcooling). Ver doc **02** atualizado: enable físico = `en_cmp` ∪ `en_aux`. Trechos abaixo que tratam o latch como mecanismo do stuck são **históricos** — úteis só para o diff GB/HA de cal.

**Objetivo original:** ver se HA altera código/cal térmica o bastante para explicar ou curar o fan stuck.

---

### Por que isto importa para o "fan stuck ON"

~~A função do latch (`sub_39344`)…~~ **Obsoleto como causa raiz.**

O que o diff GB↔HA ainda implica:

1. Código do pipeline de ventoinha (strategy/commit/duty) é o **mesmo**.
2. Descritores tocados pela família térmica em `0x147xxx–0x149xxx` são **idênticos**.
3. Divergências em `0x130000–0x136000` **não** são consumidas diretamente por essas funções.
4. Ambos os PHFs têm o **mesmo buraco** `0xFF` em eixos/Z/TOC (`0x1556EC+`).

**Implicação:** trocar GB→HA **não** é caminho de cura. Cura exige patch de código (ex. clamp/`en_aux`) ou cal completa via dump flash — não outro PHF Silver Oak da mesma família.

A função antiga do latch (`sub_39344`) ainda existe e compara `0x3F80B0` vs threshold `0x3FA290`, mas **live não arma** no stuck. Threshold `0x3FA290` **sim** sobe no overcooling — continua interessante como sintoma, não como prova do latch.

<!-- texto histórico sobre latch one-shot mantido abaixo só como contexto do diff -->

A função do latch (`sub_39344`) (análise estática pré-live) lia:

1. `*0x003F80B0` — entrada do lookup 1D (alimentado por `sub_379A8`).
2. `*0x003FA290` — *threshold* dinâmico (alimentado por `sub_22708`).

Ambas as funções produtoras **leem constantes da zona `0x130000–0x150000`**, que **mudou** entre GB e HA. Isso pode alterar dinâmica de threshold, mas **não** explica o stuck via latch (refutado).

Em outras palavras: **HA não cura.** Para tratar: ver doc 02 (enable `en_aux`, patch clamp, dump flash).

---

### Verificação cruzada: descritores consumidos pela ventoinha são idênticos

Carregamos o BIN `9U75HA` em segmento próprio (`ROM_HA` em `0x200000..0x400000`) e auto‑analisámos. Cobertura: **1973 funcs (GB)** + **1678 funcs (HA)**.

Reverse trace (scanner `lis`+`addi`/`ori` por função) das **10 funções da família térmica/ventoinha** mostra que elas tocam **apenas** descritores em `0x147xxx`, `0x148xxx`, `0x149xxx`:

| Função | Endereços compostos (GB) |
|---|---|
| `sub_37528` | `0x147810`, `0x1479A0`, `0x1474F0`, `0x147680`, `0x147AA0` |
| `sub_379A8` | `0x147FD8` |
| `sub_38F70` | `0x148550`, `0x148748`, `0x148898`, `0x148A28`, `0x148BB8`, `0x148D48`, `0x148ED8`, `0x149068`, `0x1491F8`, `0x149388`, `0x149518`, `0x1496A8`, `0x149838` |
| `sub_39344` (LATCH) | `0x1499C8` |
| `sub_3976C` | `0x147AA0`, `0x1499D8` |
| `sub_22708`, `sub_224D8`, `sub_38E78`, `sub_393DC`, `sub_395A0`, `sub_39894` | sem `lis+addi` direto na zona |

**Para os 21 endereços listados, byte‑diff GB↔HA = 0.** Todos os descritores que a ventoinha realmente lê são idênticos entre as duas calibrações.

### Os 1219 bytes diff são de OUTROS subsistemas

Scan reverso: das 1973 funções do GB, **apenas 4** tocam diretamente `0x130000–0x136000` (cluster com 1688 bytes diff):

- `sub_7CCF0` → `0x130440`, `0x130470`, `0x1318A8`
- `sub_122B68` → `0x132BC4`
- `sub_122E14` → `0x132E64`
- `sub_122F58` → `0x132FA8`

**Nenhuma é da família térmica.** Estão em zonas (`0x07Cxxx`, `0x122xxx`) que não pertencem ao pipeline da ventoinha.

Diferenças mais agressivas observadas (provavelmente outros subsistemas):

| Faixa | Diffs | Exemplo |
|---|---|---|
| `0x132740..0x132770` | tabela RPM/ganho | par `(1.2, 1300)` → `(0.7, 1200)` |
| `0x140C80..0x140CA0` | 8 floats | `1.7→3.2`, `0.8→2.0`, `0.3→1.5`, `0.1→0.75` (tau/smoothing dobrado em HA) |
| `0x145000..0x147000` | 314 floats | bloco de `255` "uniforme" em GB → tabela calibrada `[1.2, 0.45, …]` em HA |
| `0x14CFD0..0x14D00C` | introdução de hysteresis | GB `0.0/0.0/0.5/0.4` → HA `±0.015 / 0.1/0.9` |

São prováveis: **ignição, idle, mistura, lambda**. Não são da ventoinha.

### Veredicto definitivo

**Não há, entre `9U75GB` e `9U75HA`, nenhuma alteração que corrija o overcooling.** Trocar PHF na mesma família não preenche o buraco TOC nem muda o pipeline. Cura: patch (enable/`strat`) ou dump flash completo — ver doc **02**.

Opções históricas (latch) estão **obsoletas**. Preferir:

1. Log live de **`en_aux`** na transição 98→stuck.
2. Patch de clamp / enable após (1).
3. Firmware de **outra família/ano** só se o pipeline de enable divergir em código (não outro Silver Oak 9U75* com mesmo buraco).

### Próximos passos sugeridos

1. Adicionar mais PHF em `firmwares/` (preferivelmente revisões de **anos diferentes** — 2009/2011/2012) e refazer a verificação automática:
   - Bytes idênticos em `0x39344`, `0x38F70`, `0x22708`?
   - Bytes idênticos em descritores `0x147xxx`/`0x148xxx`/`0x149xxx`?
2. Se algum firmware mostrar **diff** nesses pontos, é candidato real a "patch sem patch" (substituição limpa).
3. Documentar formato de descritor Silver Oak (em `0x149xxx`) para permitir edição cirúrgica do threshold/input.
