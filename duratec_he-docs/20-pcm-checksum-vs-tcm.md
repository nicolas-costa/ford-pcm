# 20 — Checksum PCM 9U75GB vs mecanismo TCM (Silver Oak)

**Data:** 2026-08-24
**Status:** **PARCIALMENTE RESOLVIDO** — o modelo TCM continua refutado, mas a engine
PCM `sub_18F88`, os 64 checksums do journal/NVM e o checksum runtime da partição
CAL foram reproduzidos. O checksum de transporte VBF/PHF ainda é **DESCONHECIDO**.
**Referência TCM (não revalidada neste repo):** `../ford-tcm/4f27e-docs/30-checksum-state-and-open-questions.md`  
**Imagem PCM:** `firmwares/9U75GB/9U75GB.ELMConfig_realcal_IDA_aligned.bin` (2 MB, merge realcal)

---

## 1. O que o TCM provou (só leitura da doc)

Do doc 30 do ford-tcm, sem tocar no binário TCM:

| Item | Valor |
|---|---|
| Algoritmo | **CRC-16/ARC** (`poly=0xA001`, LSB-first) |
| Init reproduzível | `0xFFFF` para Block1/2/3 |
| Stream de dados | `BIN[start−4 : end−4+1]` por range (shift **−4**) |
| Header de bloco | `0000FFFF` + `ck:2` + `type:2` + ranges + `FFFFFFFF` |
| Offsets canônicos (AA) | Block2 header `@0x02FBFC`, Block3/Master `@0x18000C` |
| Recálculo pós-patch | `new_ck = old_ck XOR CRC16(delta_buf, 0)` (linearidade) |

---

## 2. FATO — offsets canônicos do TCM não existem no PCM

Leitura direta dos dois primeiros words nos mesmos EAs:

| EA | TCM (`5U75-14C337-AA`) | PCM (`9U75GB` realcal) |
|---|---|---|
| `0x00B6FC` | `0000FFFF 3B67` | código PPC (`7CEA5850…`) |
| `0x0103FC` | `0000FFFF 2562` | código PPC |
| `0x02FBFC` | `0000FFFF 26A5` | `4803C7A5 C17F…` (não é header) |
| `0x18000C` | `0000FFFF 73A1` | `FFFFFFFF FFFFFFFF` (buraco/padding) |
| `0x180010` | `73A1 0007 00180100…` | `FFFFFFFF…` |

O PCM **não** replica o layout de block headers do TCM nos endereços runtime equivalentes.

---

## 3. FATO — varredura completa do PCM: zero match CRC-16/ARC TCM

Script ad-hoc (Python, imagem realcal):

1. Varredura de descritores `[ck:2][count:2][start,end]×count[FFFFFFFF]` em **toda** a imagem 2 MB.
2. Para cada candidato com `total ≥ 0x1000`, teste `CRC16_ARC(concat(ranges), init=0xFFFF)` com shift **0** e **−4** (modelo TCM).
3. Varredura alternativa: marker `0000FFFF` imediatamente antes do dword `ck|type`.

**Resultado: 0 matches** em ambos os modos.

Tentativa adicional com ranges **idênticos** ao Block2/Block3 do TCM aplicados ao PCM:

| Bloco TCM aplicado ao PCM | `stored` no offset TCM | `calc(−4, 0xFFFF)` |
|---|---|---|
| Block2 (19 ranges `0x020400–0x17FFFF`) | `0xC17F` @ `0x02FC00` | `0xCC6E` |
| Block3 (7 ranges `0x180100–0x1EEF7F`) | `0xFFFF` @ `0x180010` | `0xC874` |

Nenhum bate. O word `0xC17F` em `0x02FC00` do PCM é **código/instrução**, não checksum de bloco.

---

## 4. FATO — código PCM não contém o idioma CRC-16/ARC do TCM

Busca IDA na região código `0x0–0x100000`:

- `search immediate 0xA001` → 3 hits, todos em **dados** (`0x143FCE`, `0x146BD3`, `0x15BDE3`), não em instruções `xoris/ori`.
- `find_insns [andi., srwi, xoris]` → **0** ocorrências.
- Mesmos EAs das rotinas TCM (`0x1632C`, `0x1639C`, `0x16DE8`, `0x6548`) no PCM contêm **outras funções** (`sub_16294`, `sub_6544`, …) — homonímia de offset, semântica diferente.

**Conclusão:** não há evidência de que o PCM 9U75GB reutilize a mesma engine `crc16_arc_update` @ `0x1639C` do TCM.

---

## 5. FATO — marcadores `0000FFFF` no PCM são raros e não formam tabela de blocos

| Imagem | Contagem `0000FFFF` |
|---|---|
| TCM AA | 74 |
| PCM 9U75GB realcal | 10 |

Localizações PCM (amostra): `0x00003A` (header PHF ASCII), `0x161424`, `0x162A3A`, `0x1656EE`, `0x1B00F5`… — nenhuma passa no parser TCM + CRC.

---

## 6. FATO — PHF `FILE CHECKSUM` ≠ CRC de bloco de flash

O campo ASCII `FILE CHECKSUM > 0x2E7F` no `9U75GB.PHF` segue o esquema **SILVEROAK container** documentado em `ford-tcm/phf_parser/bin_to_phf.py`:

```text
FILE CHECKSUM = (sum(bin_data) - 0x03B2) & 0xFFFF
```

Aplicado ao `9U75GB.from_phf.aligned.bin` (shift +3 do GB): calculado **`0x4991`**, header diz **`0x2E7F`**.

**Interpretação:** ou o bias/shift do GB difere do TCM, ou o PHF foi gerado sobre outra revisão da imagem. Em qualquer caso, isto é checksum do **container PHF**, não do gate de boot nem da sessão de calibração VBF.

---

## 7. FATO — engine PCM e checksums do journal/NVM reproduzidos

### 7.1 Engine em assembly: `sub_18F88 @ 0x18F88`

O MCP do IDA foi usado sobre o input confirmado
`9U75GB.ELMConfig_realcal_IDA_aligned.bin` (MD5
`1f84d6a5c6625512bfcfc34dd933222f`, PPC, ROM `0x0–0x200000`). O loop real é:

```asm
18F98  andi. r11,r7,0xFF       ; low byte do estado
18F9C  lbz   r10,0(r6)         ; próximo byte
18FA0  srwi  r7,r7,8
18FA4  xor   r11,r11,r10
18FA8  slwi  r9,r11,1
18FAC  lis   r8,0x14
18FB0  addi  r8,r8,0x1F8       ; tabela u16 @ 0x1401F8
18FB4  lhzx  r10,r9,r8
18FBC  xor   r7,r10,r11        ; table[(crc^byte)&0xFF] ^ crc>>8
18FC0  andi. r7,r7,0xFFFF
18FC4  addi  r6,r6,1
18FC8  addi  r5,r5,-1
18FD0  bgt   0x18F98
18FD4  not   r9,r7
18FD8  slwi  r8,r9,16
18FDC  add   r3,r7,r8           ; (~crc<<16) | crc
```

Os primeiros words da tabela `@0x1401F8` são
`0000 1189 2312 329B 4624 57AD 6536 74BF`. Eles são gerados pelo polinômio
refletido **`0x8408`** (família CRC-16/CCITT/KERMIT). Parâmetros consumidos aqui:

| Parâmetro | Valor provado |
|---|---|
| Update | LSB-first/table-driven, `poly_reflected=0x8408` |
| Init | `0x096D` (`lwz r20,-0x737C(r2)` → `0x15BD94 = 0017096D`; `andi 0xFFFF`) |
| Xorout do CRC-16 | `0x0000` |
| Stored de 32 bits | `((~crc & 0xFFFF) << 16) \| crc` |
| Shift runtime→BIN | **0** dentro do dump realcal; ponteiro passado é `slot+0x14` |

### 7.2 Estrutura e ranges exatos

O descritor `@0x141F70` contém os bytes
`001B0000 00010000 0004FF00 ...`: setor inicial `0x1B0000`, tamanho
`0x10000`. Ponteiros em `0x15BF04/0x15BF24/0x15BF2C/0x15BF44` selecionam
`0x141F60` ou `0x141F70`.

Os três headers de setor (`0x1B0000`, `0x1D0000`, `0x1E0000`) têm:

```text
+0x06: 09 6D       init CRC
+0x0A: 0B 00       stride dos slots
```

Cada slot começa em `sector+0x100+n*0xB00` e tem:

```text
slot+0x04: F0 A5 0F 5A              magic
slot+0x10: [~crc:2 BE][crc:2 BE]     stored_ck
slot+0x14..slot+0xA5B inclusive      stream, 0xA48 bytes
```

O tamanho não foi inferido do dump: `sub_1978C @ 0x1982C–0x19878` carrega o
init de `header+6`, calcula `slot = header+0x100+index*header[+0x0A]`, chama
`sub_18F88(slot+0x14, 2632)` e compara o resultado com `slot+0x10`.
`2632 = 0xA48`. `sub_19948 @ 0x19AD0–0x19B14` mostra a origem lógica
concatenada em RAM: `0x3F8FB0–0x3F93F7` (`0x448`) e
`0x3F93F8–0x3F99F7` (`0x600`).

### 7.3 Validação stock reproduzível

Script: `scripts/pcm_checksum_verify.py`.

| Imagem | Registros encontrados | `calc == stored` |
|---|---:|---:|
| `9U75GB.ELMConfig_realcal_IDA_aligned.bin` | 64 | **64/64** |
| `9U75GB.from_phf.aligned.bin` | 0 | N/A — setores são `0xFF` |

Amostras exatas:

| Slot | Range inclusiva | stored @ | CRC-16 calculado | dword calculado/gravado |
|---|---|---|---|---|
| `0x1B0100` | `0x1B0114–0x1B0B5B` | `0x1B0110` | `0x8C01` | `0x73FE8C01` |
| `0x1D0100` | `0x1D0114–0x1D0B5B` | `0x1D0110` | `0x6C54` | `0x93AB6C54` |
| `0x1E0100` | `0x1E0114–0x1E0B5B` | `0x1E0110` | `0x48AF` | `0xB75048AF` |

O resultado anterior de CRC-16/ARC e CRC-32 sobre “setor inteiro” falhava
porque o objeto correto é um **slot de `0xB00` com payload em `+0x14` e
comprimento `0xA48`**, e o algoritmo é `0x8408`, não `0xA001`.

### 7.4 FATO — recálculo pós-patch e linearidade

Self-test sem gravar arquivo: flip `0x01` em `0x1B015C`.

```text
old_crc                         = 0x8C01
CRC16_8408(delta[0xA48], init=0) = 0xED5D
old_crc XOR delta_crc           = 0x615C
recálculo direto do payload     = 0x615C
novo stored dword               = 0x9EA3615C
```

Logo a identidade usada no TCM continua válida para esta transformação linear,
mas com a engine/range PCM provada. O script recalcula o dword de todos os slots
afetados e nunca modifica a imagem de entrada; `--output` é obrigatório para
escrever uma cópia.

### 7.5 FATO — sweep ARC solicitado continua negativo

Na imagem realcal, a varredura de descritores
`[ck:2][count:2][(start,end)×count][FFFFFFFF]`, ranges válidas no espaço de
2 MB e total `>=0x4000`, encontrou **0 candidatos**. Consequentemente, o sweep
CRC-16/ARC (`init 0/0xFFFF`, shift `-64…+64`) produziu **0 matches**.

Nas três faixas fixas, os 33 shifts `-16…+16` produziram 33 resultados distintos
por init. Pontos de auditoria (`shift` = índice BIN menos EA runtime):

| Range | init | shift −4 | shift 0 | shift +3 |
|---|---:|---:|---:|---:|
| `0x120000–0x17FFFF` | `0x0000` | `0x44AA` | `0xA875` | `0xDB4B` |
| idem | `0xFFFF` | `0x46CE` | `0xAA11` | `0xD92F` |
| `0x140000–0x16FFFF` | `0x0000` | `0x08F9` | `0xC680` | `0xD518` |
| idem | `0xFFFF` | `0x13F9` | `0xDD80` | `0xCE18` |
| `0x1556EC–0x1EEF7F` | `0x0000` | `0xDED0` | `0xAF76` | `0x4E79` |
| idem | `0xFFFF` | `0xE08E` | `0x9128` | `0x7027` |

---

## 8. FATO — layout e checksum runtime da partição CAL

### 8.1 O layout PCM não é Master/Block0/Block1/Block2/Block3 do TCM

O mapa do linker está embutido em `0x6CE70–0x6CF30`, em registros
`[flags:4][nome:8][start:4][size:4]`. Entradas relevantes:

| Registro | Start | Size / limite |
|---|---:|---:|
| `CAL_Beg` @ `0x6CE70` | `0x140000` | `0x000008` |
| `.rodata` @ `0x6CE98` | `0x140008` | `0x01B104` |
| `.sdata2` @ `0x6CEC0` | `0x15B110` | `0x0059A4` |
| `CAL_End` @ `0x6CEE8` | `0x180000` | `0` |
| `EFLASH_E` @ `0x6CF24` | `0x200000` | `0` |

Logo a partição lógica de calibração do PCM é
**`0x140000–0x17FFFF`**, incluindo `0x14E940` e `0x15E5C0`. Não há headers
PCM nos offsets Block0/1/2/3/Master do TCM; os nomes e limites PCM acima vêm do
próprio linker da aplicação.

### 8.2 Algoritmo aditivo sobre a CAL inteira

`sub_23FC @ 0x24A8–0x250C` carrega `r7=0x140000`, calcula
`0x180000-0x140000`, percorre `0x10000` dwords e acumula cada word big-endian
de 32 bits com wrap módulo `2^32`. No final grava `neg r12` junto do marcador
`GoodData` em RAM:

```text
cal_runtime_ck = -sum(u32_BE(BIN[0x140000:0x180000])) mod 2^32
```

`sub_2548 @ 0x2594–0x2624` percorre os mesmos `0x40000` bytes e aceita quando:

```text
sum32_BE(CAL) + cal_runtime_ck == 0 mod 2^32
```

Validação reproduzível na imagem realcal:

| Imagem | `sum32_BE(CAL)` | checksum `−sum` | soma final |
|---|---:|---:|---:|
| realcal stock | `0x3FF6F7CE` | **`0xC0090832`** | `0x00000000` |
| PHF stock com buraco | `0x3420B4EE` | `0xCBDF4B12` | `0x00000000` |

O valor é **gerado em RAM** durante a cópia; `sub_23FC/sub_2548` não leem um
`stored_ck` estático da CAL no BIN.

### 8.3 Recálculo do patch de calibração

Para trocar um dword `old` por `new`:

```text
new_ck = (old_ck + old - new) mod 2^32
```

Teste em `0x14E940`, `0xC1A00000 → 0x41E80000` (`29.0f`):

```text
stock runtime ck = 0xC0090832
delta recalc     = 0x3FC10832
direct recalc    = 0x3FC10832
```

O script agora reporta este valor antes/depois do patch, mas não o grava em um
offset inventado porque o firmware o cria em RAM.

---

## 9. Impacto no patch `dem_130` (doc 19)

| Patch | Região | Checksum necessário |
|---|---|---|
| Dimmer cal (`0x14E910`, `0x15E5C0`, …) | CAL `0x140000–0x17FFFF` | **Runtime resolvido:** `−sum32_BE`; transporte VBF/PHF desconhecido |
| Codecave código (`sub_452A8` branch) | strategy `0x0–0x100000` | **DESCONHECIDO** — doc 19 já bloqueava flash |

Teste explícito no script: `--patch 0x14E940:41E80000` reporta
`0xC0090832 → 0x3FC10832`, sem gravar checksum estático. Os oito callsites MCP de
`sub_18F88` (`0x186B8`, `0x186D8`, `0x18908`, `0x18928`, `0x19870`,
`0x19AEC`, `0x19B10`, `0x19BD8`) pertencem ao mesmo journal/NVM; nenhum aponta
para a calibração principal. O caminho CAL usa `sub_23FC/sub_2548`. Ainda assim,
**não gerar imagem de gravação do doc 19** até fechar o checksum de transporte.

---

## 10. Próximo passo de maior ROI

No TCM o breakthrough **não** foi RE do secondary bootloader nem upload SBL pelo FORScan
(caminho refutado). Foi:

1. Algoritmo **CRC-16/ARC** já identificado na **imagem de aplicação** (`crc16_arc_update` @ `0x1639C`).
2. Headers `0000FFFF` + ranges na **mesma imagem 2 MB** (não só bootloader).
3. Irreprodutibilidade resolvida por **shift runtime −4**: `byte@runtime A = BIN[A−4]`.
4. Bruteforce / varredura de meta-parâmetros até `calc == stored` em stock AA/BL/CA.

**Portar isso ao PCM** — não “RE do bootloader” como primeira hipótese:

| Passo | Ação no PCM 9U75GB |
|---|---|
| 1 | Obter o **VBF de calibração** (doc 07 §5) e extrair header/ranges/checksum. O checksum runtime da aplicação já está fechado; o bloqueio restante é a layer de transporte/programação. |
| 2 | No MCP, rastrear assembly dos handlers UDS `RequestDownload/TransferData/TransferExit` até a comparação final, buscando função indireta/tabela (XREF simples pode perder `mtctr/bctrl`). |
| 3 | Determinar se o `FILE CHECKSUM 0x2E7F` do PHF usa soma sobre o stream codificado/comprimido, não sobre o aligned BIN; o modelo `sum(aligned)-0x03B2` deu `0x4991` e está refutado para este GB. |

**Não** reutilizar `build_patched_firmware.py` / ranges Block3 do TCM até existir `stored == calc` no PCM.

---

## 11. Resumo executivo

- **Engine PCM provada:** `sub_18F88 @0x18F88`, CRC refletido `poly=0x8408`,
  init `0x096D`, stored `(~crc<<16)|crc`; **64/64 slots** fecham no realcal.
- **Ranges provadas:** por slot, `+0x14–+0xA5B` (`0xA48` bytes), stored
  `+0x10`, shift BIN/runtime **0**. Exemplos: `0x73FE8C01 @0x1B0110`,
  `0x93AB6C54 @0x1D0110`, `0xB75048AF @0x1E0110`.
- **Modelo TCM continua refutado:** 0 descritores plausíveis e 0 matches ARC em
  shifts `−64…+64`; não portar offsets/ranges.
- **CAL PCM provada:** linker delimita `0x140000–0x17FFFF`; `sub_23FC/sub_2548`
  usam `−sum32_BE`, stock `0xC0090832`. Patch-exemplo em `0x14E940` produz
  `0x3FC10832`, igual por delta e recálculo direto.
- **Flash do doc 19 continua bloqueada somente na layer ainda não fechada:**
  checksum/container de transporte VBF/PHF; o checksum runtime CAL é gerado em RAM.
