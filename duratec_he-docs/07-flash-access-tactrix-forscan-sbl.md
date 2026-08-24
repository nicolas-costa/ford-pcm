## 07 — Acesso à flash: Tactrix nativo, matriz de leitura definitiva, e ForScan/SBL/FEPS

**Contexto:** doc 06 propôs J2534 como via pra ler o buraco de calibração
(`0x1556EC–0x16FFDC`). Este doc registra o **resultado real** de ter feito isso com
um Tactrix OpenPort 2.0, e a pesquisa sobre como o ForScan realmente destrava a flash
do PCM. Conclusão adiantada: **o transporte nunca foi o gargalo**; a strategy stock não
expõe leitura de flash em nenhuma sessão acessível, e o caminho de programação exige
FEPS/SBL — não um transporte melhor.

---

### 1. Cliente OpenPort 2.0 nativo em Python (Linux, sem Wine)

O Tactrix no Linux **não** é SocketCAN nem ELM: enumera como CDC-ACM (`/dev/ttyACM0`) e
fala o **protocolo AT do OpenPort 2.0** sobre bulk endpoints. Implementamos um cliente
nativo (`scripts/pcm_tactrix_read.py`) a partir do protocolo (ref. `emdzej/j2534`, MIT):

```
ati                       -> "ari <fw>"        identify   (fw 1.17.4877)
ata                       -> "aro"             attach
ato6 0 500000 0 <seq>     -> "aro"             abre canal ISO15765 (byte 0x36='6')
atf6 3 64 4 \r\n <mask><patt><fc>  -> "arf"    filtro flow-control (pad 0x40)
att6 <n> 64 2000000 <seq> \r\n <canid4><uds>   transmite
RX: 61 72 <chan> <plen> <ptype> <ts4> <canid4> <uds...>
```

Isso é ganho permanente: temos J2534/ISO-TP nativo, multiframe por hardware, timing
determinístico — tudo que o ELM327 não dava. **Sanity ao vivo:** `23 @3F9F00 → 63 00 00
00 00` e SecurityAccess `27 03/04 → 67 04`. O stack funciona 100%.

---

### 2. Matriz de leitura — resultado definitivo (2026-08-18, KOEO)

Com transporte perfeito e security desbloqueado ao vivo:

| Serviço / alvo | Sessão estendida `10 87` (unlocked) | Sessão programação `10 85` |
|----------------|-------------------------------------|----------------------------|
| `0x23` @`0x1556EC` (buraco) | `7F 23 31` requestOutOfRange | `7F 23 33` (locked) / sessão não entra |
| `0x35` RequestUpload (buraco)| `7F 35 11` **serviceNotSupported** | `7F 35 11` serviceNotSupported |
| `0x23` @`0x3F9F00` (RAM) | `63 …` **OK** | — |
| `10 03` (extended UDS padrão) | `7F 10 12` (este PCM usa `10 87`) | — |
| `85 02` ControlDTCSetting | `C5 02` OK | — |
| `28 03 01` CommunicationControl | `7F 28 12` subFunctionNotSupported | — |

**Provado:**
1. **`0x35 RequestUpload` não existe** nesta strategy (serviceNotSupported mesmo
   desbloqueado). Nenhum transporte cria um serviço ausente.
2. **`0x23` para a região de cal é bloqueado por endereço** (requestOutOfRange), não por
   security — na sessão estendida.
3. `10 85` só entrou **uma vez** (janela transitória) e, mesmo dentro dela, `0x35`
   seguiu serviceNotSupported e `0x27 03` deu timeout. Nas demais tentativas: `7F 10 22`
   **conditionsNotCorrect** — falta uma **pré-condição de hardware** (ver §4, FEPS).
4. `10 03`, `28 03`, `0x14`, `0x19` não são suportados: PCM Ford legado (não-GGDS puro).

---

### 3. Incidente: "Motor avariado" (MIL) e recuperação

As trocas repetidas de sessão + tentativas de `CommunicationControl` fizeram o PCM
registrar **DTC U1900 (falha de comunicação CAN)** → lâmpada "Motor avariado".

Recuperação (via `scripts/pcm_tactrix_read.py --recover`): este PCM **não** implementa
UDS `0x14`/`0x19`. O clear correto é **OBD legado, sessão default (`10 81`), endereço
funcional `0x7DF`**:

```
10 81                 -> 50 81      (sessão default Ford)
01 01 (antes)         -> 41 01 01 … (1 DTC)
03                    -> 43 01 D9 00 (DTC U1900)
04                    -> 44          (clear)
01 01 (depois)        -> 41 01 00 … (MIL OFF, 0 DTC)
```

**Lição operacional:** não usar `0x28`/`85 02` sem necessidade; e o clear deste PCM é
mode `04` funcional em sessão default, não UDS `14/19`.

---

### 4. Como o ForScan realmente destrava a flash (pesquisa web)

O ForScan **não** tem bootloader próprio: ele depende do que já existe no módulo. Duas
gerações de FMFU (Ford Module Firmware Update):

| Geração | Época | Destrava a flash via |
|---------|-------|----------------------|
| **1ª (FEPS)** | EEC-V, fim dos anos 90 → ~2011-2012 (só PCM/TCM) | **FEPS = 18 V no pino 13** do OBD-II. Sinal físico que habilita erase/program. |
| **2ª (SBL/GGDS)** | ~2010-2011+ | **Secondary Boot Loader** carregado na RAM em modo de programação; a SBL destrava erase/program. |

Fluxo ForScan (2ª geração): entra em modo de programação → **sobe a SBL na RAM** →
SBL destrava → erase setor → upload dos blocos VBF com checksum → sai.

**Implicação para o NOSSO PCM (Focus MK2 Duratec HE, Silver Oak, 9U75):**
- O `10 85 → conditionsNotCorrect` é **exatamente o sintoma** de faltar a pré-condição de
  programação. Se for geração **FEPS**, falta **18 V no pino 13**; sem isso o PCM nunca
  aceita modo de programação por CAN.
- **Teste decisivo e barato:** olhar se o **pino 13 do conector OBD tem contato metálico**.
  Presente → PCM da era FEPS. Ausente → era SBL.
- **Caveat do Tactrix:** a lista de adaptadores FEPS recomendada (vLinker FS, Scanmatik
  SM-2 Pro, Ford VCM II) **exclui o OpenPort 2.0**. Forte indício de que o Tactrix **não
  gera os 18 V** de FEPS. A API J2534 expõe `atv 13 <mV>` (controle de tensão no pino 13),
  mas o hardware do OpenPort 2.0 provavelmente não chega a 18 V. A confirmar medindo
  (`atv 13 18000` + `atr 13`), sem o PCM, antes de qualquer coisa.

---

### 5. O achado que muda o jogo: a calibração é um ARQUIVO separado (VBF)

No fluxo de programação Ford, cada partição é um **VBF** (Versatile Binary Format)
distinto: **strategy (código)** e **calibration** são **arquivos diferentes**. O bloco
de calibração — justamente o que falta no PHF (o buraco `0xFF`) — é **um VBF próprio**,
identificado pelo *calibration level* / part number do módulo (ForScan mostra isso na
tela de programação: Part Number, Calibration Level, hardware Id, SBL, e os arquivos).

**Consequência prática:** não é obrigatório *ler o ECU* pra obter o buraco. O conteúdo do
buraco **é** a calibração de fábrica, distribuída como VBF (blocos podem estar
LZSS-comprimidos). Obter o **VBF de calibração correspondente** a este PCM entrega os
`f28`/tabelas/thresholds sem tocar em programação/SBL/FEPS.

- PHF (tune-space) = **strategy**, por isso sempre tem o buraco `0xFF`.
- VBF de cal (Ford / cache do ForScan durante MFU) = **o buraco preenchido**.

**Identidade confirmada deste PCM (ElmConfig, 2026-08-18):**
`Part# = Calibration level = 9U75-12A650-GB`, Strategy `9U75GB`, HW `ESU-411/418`,
Visteon 2010, VIN `8AF...9J...` (Ford Brasil, MY2009). Nesta geração Ford/Visteon a
strategy **e** a cal vêm sob **um único part number de assembly** (`12A650`).

**Fonte de bins full:** `civil.techserviceford.com/ELMConfig/pcm_frw.htm` (mesma origem
dos bins `7M51YE`/`7M51ABA` que já temos). O `9U75GB` está listado
(`C307 PHI GASOHOL AT BRAZIL E22, 05.02.2010`). **Ressalva:** os arquivos marcados
"BIN FILE (w/o VID-block)" (cal presente) são majoritariamente das strategies **europeias
7M51**; as brasileiras (`9U75GB/GA`, `9M55CD/AD`) aparecem só com descrição — podem estar
como **PHF (buraco)**. Só o download confirma o formato.

**Verificador:** `scripts/check_cal_hole.py <arquivo>` reporta o %FF no buraco
`0x1556EC–0x16FFDC`. Validado: PHF do GB = **100% FF** (vazio); `7M51YE/ABA.bin` = **42.9%
FF** (cal presente, dado real inicia `00 15 BD 00…` = descritores `interp1d_xy`). Rodar em
qualquer candidato baixado decide na hora se serve.

---

### 6. Caminhos remanescentes (ordenados por risco/esforço)

1. **VBF de calibração (menor risco):** achar o cal VBF do part/cal-level deste PCM
   (ForScan MFU mostra o número; o VBF é distribuído por Ford/mirrors). Descomprimir e
   ler o bloco `0x1556EC+`. **Não** exige ECU, FEPS nem SBL.
2. **FEPS + programação (se for era FEPS):** adaptador com 18 V real no pino 13 (não o
   Tactrix), entrar em modo de programação, e ler via o mecanismo de programação. Risco
   médio-alto (é caminho de reflash).
3. **SBL/kernel custom (se for era SBL):** subir um kernel de leitura na RAM (o que
   ferramentas comerciais fazem). Esforço alto, específico do ECU.
4. **Leitura de bancada (BDM/boot):** dado garantido, precisa hardware/dessolda.
5. **Aproximação do doador 7M51 (já extraída):** referência estrutural, não reproduz os
   disparos do GB.

---

### 7. Veredito

O transporte foi resolvido (Tactrix nativo funciona). Mas a strategy stock **não tem via
de leitura de flash** — `0x35` não existe e `0x23` recusa o range. Modo de programação
(única porta pra memória irrestrita) exige **FEPS (18 V pino 13)** ou **SBL**, nenhum dos
dois trivial com o OpenPort 2.0. **O caminho mais inteligente agora não é ler o ECU: é
obter o VBF de calibração** — ele é, literalmente, o conteúdo do buraco.
