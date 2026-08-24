# 20 — Checksum PCM 9U75GB vs mecanismo TCM (Silver Oak)

**Data:** 2026-08-23  
**Status:** **REFUTADO** — o modelo CRC-16/ARC + headers `0000FFFF` do TCM **não** reproduz nenhum checksum armazenado no PCM.  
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

## 7. HIPÓTESE — footers em setores `0x1N00F5` (cal alta)

Nos blocos 64 KB `0x1B0000`, `0x1D0000`, `0x1E0000` há um padrão repetido em `base+0xF5`:

```text
… FF FF FF F0 A5 0F 5A … 73 FE 8C 01  (bloco 0x1B)
…                           93 AB 6C 54  (bloco 0x1D)
…                           B7 50 48 AF  (bloco 0x1E)
```

Testado sem sucesso contra CRC-16/ARC (`init 0/0xFFFF`) e CRC-32 (zlib / MPEG-2) sobre o setor inteiro, prefixo `0..0xF4`, e janelas `0x100..0xFFEF`.

**DESCONHECIDO:** se estes dwords são checksum de setor, assinatura de ferramenta (ELMConfig), ou metadado VBF embutido no dump merge. **Não** são reproduzíveis pelo modelo TCM.

---

## 8. Impacto no patch `dem_130` (doc 19)

| Patch | Região | Checksum necessário |
|---|---|---|
| Dimmer cal (`0x14E910`, `0x15E5C0`, …) | buraco realcal `0x14xxxx–0x15xxxx` | **DESCONHECIDO** — TCM model não aplica |
| Codecave código (`sub_452A8` branch) | strategy `0x0–0x100000` | **DESCONHECIDO** — doc 19 já bloqueava flash |

Até localizar a engine PCM (bootloader ou SBL), **não gerar imagem de gravação**.

---

## 9. Próximo passo de maior ROI *(alinhado ao que funcionou no TCM — doc 25 §25.25)*

No TCM o breakthrough **não** foi RE do secondary bootloader nem upload SBL pelo FORScan
(caminho refutado). Foi:

1. Algoritmo **CRC-16/ARC** já identificado na **imagem de aplicação** (`crc16_arc_update` @ `0x1639C`).
2. Headers `0000FFFF` + ranges na **mesma imagem 2 MB** (não só bootloader).
3. Irreprodutibilidade resolvida por **shift runtime −4**: `byte@runtime A = BIN[A−4]`.
4. Bruteforce / varredura de meta-parâmetros até `calc == stored` em stock AA/BL/CA.

**Portar isso ao PCM** — não “RE do bootloader” como primeira hipótese:

| Passo | Ação no PCM 9U75GB |
|---|---|
| 1 | **Bruteforce CRC-16** (e variantes) sobre faixas de cal conhecidas (`0x120000–0x1E0000`), sweep de **shift −16…+16** e init (`0`, `0xFFFF`) — o GB usa shift **+3** no PHF, não assumir −4. |
| 2 | Localizar na imagem PCM a **tabela de descritores** + headers (equivalente a `0x1047C` / `0x02FBFC` do TCM) — offsets **diferentes** do TCM; varredura já provou que os EAs canônicos do TCM não aplicam. |
| 3 | Se bruteforce falhar: **IDA na região código `0x0–0x100000`** buscando loop de 8 bits + poly (como `0x1639C` no TCM) — pode estar no boot **ou** na app; o critério é a **função**, não o segmento. |
| 4 | **VBF de cal** (doc 07 §5): checksum que o FORScan valida no upload pode estar no **arquivo VBF**, não no strategy BIN — paralelo ao layer container PHF (`FILE CHECKSUM` = soma de bytes, ≠ CRC de bloco). |

**Não** reutilizar `build_patched_firmware.py` / ranges Block3 do TCM até existir `stored == calc` no PCM.

---

## 10. Resumo executivo

- **O mecanismo TCM (CRC-16/ARC, headers `0000FFFF`, shift −4) não reproduz nenhum checksum armazenado no PCM 9U75GB** com shift 0 ou −4 e descritores TCM-style — varredura completa **0 matches**.
- **Isso não prova que o PCM não usa CRC-16/ARC** — só que offsets/ranges/shift do TCM não transferem. O TCM também falhou até encontrar o **−4** (FATO 25.25); o PCM pode exigir outro shift (+3?) ou outra tabela de blocos.
- **“RE do bootloader” foi recomendação mal formulada.** O caminho certo espelha o TCM: bruteforce + localizar engine/descritores na **imagem**, depois VBF se necessário.
- **Flash do doc 19 continua bloqueada** até `calc == stored` em pelo menos um bloco PCM.
