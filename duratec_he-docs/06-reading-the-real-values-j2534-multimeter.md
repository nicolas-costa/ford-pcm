## 06 — Como obter os valores reais: J2534, multímetro e escopo

**Contexto:** doc 05 provou que UDS (`0x23`) + estático **não** entregam o duty/enable real
do ventilador do GB (registradores TPU recusados; `f28`/tabelas no buraco `0xFF`).
Este doc detalha os três caminhos que quebram esse muro, o que cada um resolve, e por que
o J2534 vai além do ELM327/OBD.

---

### 1. J2534 — por que vai além do ELM327 que já usamos

**O que "OBD" (ELM327) é hoje neste projeto:** um conversor serial→CAN barato. Ele fala
UDS por cima do CAN, mas com limitações de firmware:

| Limite ELM327 | Efeito prático observado |
|---------------|--------------------------|
| TX single-frame (7 bytes úteis) sem ISO-TP TX automático em muitos clones | `0x35 RequestUpload` com addr+size grande retornou `?` (falha de transmissão) até enxugar p/ caber em 1 frame |
| Sem controle fino de timing ISO-TP (STmin/BS/flow-control) | Transferências multiframe grandes (dump de flash) instáveis |
| Sem P2/P2* configurável e sem sessão robusta | Reentrada de sessão / segurança frágil em janelas longas |

**J2534 (PassThru)** é uma API padrão de interface profissional (ex.: OpenPort/Tactrix,
Mongoose, VCM). O que ele **muda de fato**:

1. **ISO-TP completo em ambas direções.** Monta/desmonta multiframe (First/Consecutive
   Frame, Flow Control, STmin, BlockSize) no nível do driver. Isso é o que permite um
   **dump contínuo de flash** (`0x34/0x35 Request(Down/Up)load` + `0x36 TransferData` +
   `0x37`) de dezenas de KB **de forma confiável** — que o ELM327 clone não sustenta.
2. **Timing determinístico** (P2/P2*, STmin). Serviços sensíveis (SecurityAccess,
   sessão de programação) param de falhar por jitter serial.
3. **Modo de programação / bootloader.** J2534 é a via padrão dos fluxos de reflash. Se o
   PCM aceitar uma **Secondary Bootloader (SBL)** na RAM (fluxo de programação), a SBL
   pode expor **leitura irrestrita de memória** — inclusive:
   - o **buraco de cal** `0x1556EC–0x16FFDC` (→ `f28`, `TabA/TabB`, thresholds reais);
   - o **espaço periférico** `0x306080`/`0x306086` (→ enable/duty físico ao vivo).

**O que o J2534 NÃO garante sozinho:** se a **estratégia stock** simplesmente **não
implementa** `ReadMemoryByAddress` em flash/periférico (foi o caso: `0x23`→`7F 23 31`,
`0x35`→`7F 35 11`), então mesmo com J2534 a leitura direta é negada. A diferença é que o
J2534 **habilita o caminho de programação/SBL** de forma confiável — que é onde a leitura
irrestrita realmente acontece. Resumo:

| Objetivo | ELM327/OBD | J2534 |
|----------|------------|-------|
| Ler RAM SDA via `0x23` (sombras) | ✅ (já feito) | ✅ |
| Ler TPU `0x306080/86` via `0x23` | ❌ NRC | ❌ NRC (mesma estratégia) |
| Dump de flash multiframe estável | ❌ instável | ✅ |
| SecurityAccess/sessão prog. confiável | ⚠️ frágil | ✅ |
| Carregar SBL → leitura irrestrita (buraco + periférico) | ❌ | ✅ (via fluxo de programação) |

**Passo prático (ordem):**
1. Confirmar interface J2534 e conexão HS-CAN ao PCM (`7E0/7E8`).
2. Sessão de programação (`10 85`/`10 87`) + SecurityAccess (`27 03/04`,
   `scripts/pcm_security.py`).
3. Tentar `0x34/0x35` para o **bloco do buraco** com ISO-TP do J2534.
4. Se stock negar, avaliar SBL (fluxo de reflash Silver Oak) para leitura irrestrita.
5. Com o buraco dumpado → aplicar em IDA (`0x1556EC+`) → estático fecha `f28`+tabelas +
   thresholds 97/histerese. **Isso responde os disparos e a curva de uma vez.**

> Risco: fluxo de programação/SBL mexe em estado sensível do PCM. Fazer com backup e fonte
> de tensão estável; erro em reflash pode brickar. Leitura via SBL é bem menos arriscada
> que escrita, mas ainda é caminho de programação.

---

### 2. Multímetro / osciloscópio no fio da ventoinha — medir o físico direto

**Ideia:** em vez de perguntar ao software qual é o comando, **medir o sinal elétrico**
que o PCM manda pro driver/relé da ventoinha. Contorna 100% o muro (não depende de UDS nem
do buraco de cal) e responde *empiricamente* as duas perguntas em aberto.

**O que o `0x306086` (enable, `0x4800`/`0x4000`) e o `0x306080` (PWM) viram no mundo real:**
o pino do MCU vai a um **driver de potência** (MOSFET/relé/módulo de ventoinha). Existem
dois arranjos típicos:
- **Ventoinha on/off (relé):** o enable liga/desliga o relé. Você vê **tensão de bobina**
  do relé mudando de estado (0 ↔ 12 V) nos disparos.
- **Ventoinha PWM (módulo/FAN driver):** o PCM manda um **PWM de baixa corrente** (sinal
  de controle) para um módulo que chaveia a alta corrente. Aí o interessante é o
  **duty do PWM de controle**.

**Multímetro (barato, resolve o grosso):**
- **Modo tensão DC:** no fio de controle/enable — mostra se o PCM **energiza** a saída nos
  97–99 °C e se **mantém** energizada no stuck. Distingue OFF real de ON real (o que a RAM
  não distingue).
- **Modo "duty cycle" / Hz** (muitos multímetros têm): mede **% de duty** e frequência do
  PWM de controle diretamente. É *exatamente* o `duty` do `sub_3264` no mundo físico —
  responde se nos disparos o duty **pulsa** e se no stuck ele **satura**.
- **Modo frequência:** confirma a frequência-base do PWM (bate com `arg1=200000` / `arg3`).

**Osciloscópio (ideal, se tiver):**
- Vê a **forma de onda** do PWM: duty instantâneo, os **4 disparos** (bursts) como
  degraus/pulsos, e a transição disparos→contínuo. Correlaciona no tempo com o `ECT_F`
  logado por UDS (rodar o logger junto e casar timestamps).
- Distingue **enable (0x306086)** de **duty (0x306080)**: dois canais, um no fio de
  enable/relé, outro no fio de PWM.

**Como achar o fio (essencial e sensível):**
- Diagrama elétrico do conector do PCM do modelo (pino de controle da ventoinha / do
  módulo). **Não** medir às cegas em conector de potência — corrente alta.
- Ponto seguro de medição: no **conector do módulo/relé da ventoinha** ou no **fio de
  sinal** (baixa corrente), não na linha de 12 V/alta corrente da ventoinha.
- Referência (massa) firme no chassi.

**Protocolo de captura (casando com UDS):**
1. Rodar `pcm_fan_latch_logger.py --burst --no-ect` (só pra ter `ECT_F` + timestamp).
2. Multímetro/escopo no fio de controle da ventoinha.
3. Aquecer em marcha lenta até os disparos (97–99 °C) e além (stuck).
4. Anotar: em que ECT a tensão/duty **muda**; se nos disparos o duty **pulsa**; se no stuck
   **satura**. Casar com o CSV do logger pelo horário.

**O que o multímetro responde (e o J2534 não precisa):**
- É a ventoinha **on/off** (enable pulsando) ou **PWM** (duty variando)? → resolve a dúvida
  central que a RAM não resolveu.
- Os disparos 97–99 são **elétricos** (PCM pulsando) ou **térmicos** (ventoinha contínua e
  temperatura oscilando por inércia)?
- No stuck: o PCM **está mesmo** mandando 100%?

**Limite do multímetro:** ele mede o **efeito**, não os **thresholds de calibração**. Diz
*o que* o PCM faz em cada ECT, mas não *quais números* (97? histerese?) estão na tabela —
isso continua sendo J2534/buraco. Os dois são **complementares**: multímetro = verdade
física do comportamento; J2534 = os valores de calibração por trás.

---

### 3. Recomendação

- **Rápido e barato, já:** multímetro no modo **duty%/DC** no fio de controle da ventoinha
  + logger rodando. Responde on/off-vs-PWM e a natureza dos disparos **hoje**, sem risco.
- **Definitivo:** **J2534 → dump do buraco** (`0x1556EC–0x16FFDC`). Entrega `f28`, `TabA/
  TabB` e os thresholds reais → estático fecha tudo.
- **Descartado:** mais UDS `0x23` de RAM (sombras congeladas) e leitura direta de TPU por
  estratégia stock (negada).
