# 18 — Teste de rodagem (ram-air) e vias de fix para `dem_130`

Pré-requisito: doc 17. Aqui só o que decide o teste e o que se faz depois.

---

## 1. FATO — os nove escalares de `sub_452A8`, lidos byte a byte

`r2 = 0x163110`. Todos fora da faixa `0x120000–0x1556EC` que divergiu entre PHF e dump,
logo estes valores são confiáveis lidos do IDB.

| EA | `disp(r2)` | valor | papel no assembly |
|---|---|---|---|
| `0x15E5B8` | `-0x4B58` | desc 1D, n=6 → `0x14E970` | tabela do termo D (`0x4538C`) |
| `0x15E5C0` | `-0x4B50` | desc 1D, n=6 → `0x14E940` | tabela do termo P (`0x45354`) |
| `0x15E5C8` | `-0x4B48` | desc 1D, n=6 → `0x14E910` | tabela do setpoint (`0x4533C`) |
| `0x15E5D0` | `-0x4B40` | **0.0** | clamp inferior do integrador (`0x45394`) |
| `0x15E5D4` | `-0x4B3C` | **0.0** | clamp superior do integrador (`0x453B0`) |
| `0x15E5D8` | `-0x4B38` | **0.0** | **Ki** (`0x4539C`) |
| `0x15E5DC` | `-0x4B34` | **8.0** | `tau` do filtro de lag, em s (`0x45364`) |
| `0x15E5E0` | `-0x4B30` | **40.0** | gate 3: limiar de velocidade, mph (`0x45314`) |
| `0x15E5E4` | `-0x4B2C` | **20.0** | gate 2: limiar de `delta_start`, °F (`0x45304`) |
| `0x15E5E8` | `-0x4B28` | **80.0** | gate 1: piso absoluto de `0x3FA290`, °F (`0x452F4`) |
| `0x15E5EC` | `-0x4B24` | **31.0** | clamp superior da saída (`0x453CC`) |
| `0x15E5F0` | `-0x4B20` | **0.0** | `f29`: valor de reset e clamp inferior da saída (`0x452E4`) |

Correção de um erro meu de leitura: o primeiro dump agrupado sugeriu `Ki = 8.0` e
`clamp hi = 0.0`. A contagem de zeros estava errada — são **doze** zeros consecutivos, não
oito. Confirmado com leitura individual de cada word.

### As três tabelas (do dataset alinhado, não do IDB)

```
setpoint  0x15E5C8 -> 0x14E910   x = [-40, 68, 86, 104, 125, 230]
                                 y = [ 70, 90.5, 100, 115, 135, 150]
P         0x15E5C0 -> 0x14E940   x = [-20, 0, 0.1, 15, 40, 80]
                                 y = [  0, 0,   8,  15, 16, 18]
D         0x15E5B8 -> 0x14E970   x = [-0.3, 0, 0.2, 0.3, 0.4, 0.8]
                                 y = [   0, 0,   0,   0,   0,   0]   <- ACHATADA
```

**A tabela D é toda zero.** Pelo idioma do projeto (126/308 tabelas achatadas = feature
neutralizada), o termo D está desativado. Com `Ki = 0` e clamps `0/0`, o integrador também.
Confirma o veredito do doc 17: `sub_452A8` é **P puro**.

Setpoint com `0x3F96D4 = 81.5 °F`: entre `x=68` e `x=86`, `t = 13.5/18 = 0.75`, logo
`y = 90.5 + 0.75·9.5 = ` **97.625**. Bate com o medido.

**A tabela P é uma quase-degrau:** `x = 0` dá `y = 0` e `x = 0.1` dá `y = 8`. Erro de
**um décimo de grau** acima do setpoint já exige `8/31 = 25.8 %` de duty. Não há banda morta.

O clamp superior é `31.0` mas o máximo da tabela é `18`, logo **o clamp nunca atua** na
calibração atual.

---

## 2. As três saídas possíveis do ramo

```
0x452F4  gate 1:  0x3FA290 <  80.0 °F              -> reset
0x45304  gate 2:  (0x3FA290 - 0x3F96D4) < 20.0 °F  -> reset
0x45314  gate 3:  0x3FC62C >  40.0 mph             -> reset
```

Com `0x3F96D4 = 81.5` congelado, o gate 2 exige `0x3FA290 < 101.5 °F`. Medido em campo:
108–110 °F e **subindo** 0.51 °F/min. Gate 1 exige `< 80 °F` = 26.7 °C, inalcançável com
motor quente. Sobra o gate 3: **> 40 mph = 64.4 km/h**.

**Nenhum dos três consulta a ECT.** É a omissão que causa o sintoma.

---

## 3. O teste de rodagem responde DUAS perguntas, não uma

Isto é o ponto que decide se rodar é cura ou anestesia.

**Pergunta A — o gate 3 realmente zera `dem_130` acima de 64 km/h?**
Valida a leitura estática. Falso se `dem_130 > 0` em qualquer amostra acima de 40 mph.

**Pergunta B — `0x3FA290` cai abaixo de 101.5 °F durante a rodagem?**
Esta é a pergunta que importa. O gate 3 **não tem memória**: ele zera `P`, `D` e `I`, mas `P`
é recalculado da tabela na amostra seguinte, sem estado. Ao desacelerar, `dem_130` volta ao
mesmo valor **imediatamente**, porque `0x3FA290` e `delta_start` não mudaram.

- Se `0x3FA290` **não** cai abaixo de 101.5: rodar alivia só enquanto a velocidade se
  sustenta. Em trânsito urbano não resolve nada. O ramo é efetivamente **sem saída**.
- Se cai abaixo de 101.5: o gate 2 desarma e **permanece** desarmado depois de parar. Aí
  rodar é cura de fato, e o problema se reduz a "o carro precisa de um trecho rápido".

Por isso o protocolo exige **marcha lenta registrada depois** do trecho rápido. Sem essa
parte final o teste responde só a pergunta A, que é a menos útil das duas.

---

## 3b. FATO — baseline KOEO 2026-08-22 17:42, 24 amostras

Ignição on, motor off, ECT já em 56.8 °C (religada a quente, não partida fria).
`logs/koeo_baseline_174256.csv`.

| célula | valor | deriva |
|---|---|---|
| `0x3F96D4` startup | **81.5 °F** | congelado (idêntico à sessão anterior) |
| `0x3FA290` | **98.309 °F** | +0.054 °F/min |
| `delta_start` | **16.806 °F** | +0.060 °F/min |
| `ect_f` | 134.31 °F (56.8 °C) | −0.548 °F/min |
| `dem_130`, `p130`, `arb_044` | 0.0 | — |
| piso por velocidade @ 0 mph | 4.0 | — |

### Três confirmações independentes

**1. Aritmética das células fecha exata.** `delta_start = 0x3FA290 − 0x3F96D4`:
`98.309 − 81.5 = 16.806`. Bate na quarta casa. Confirma as duas identidades de célula.

**2. `err130` é fóssil e denuncia o limiar.** `err130 = 3.9436` em 24/24 amostras, sem variar
enquanto `0x3FA290` variava — porque `0x3FB118` só é escrito **dentro** do caminho ativo
(`0x45350`), depois dos gates. É o último valor de quando o ramo rodou. Logo, naquele instante
`0x3FA290 = 97.625 + 3.9436 = ` **101.5686 °F**, contra limiar do gate 2 de **101.5 °F**:
margem de **+0.069 °F**. O ramo desarmou no exato instante em que cruzou o limiar para baixo.
Isso confirma `setpoint = 97.625` **e** `gate 2 = 101.5` por um caminho totalmente diferente
das leituras estáticas — uma célula de RAM fossilizada, não a tabela.

**3. `p130 = 0.0` no reset confirma minha releitura de `0x15E5F0`.** O primeiro dump agrupado
me deu `5.0` nessa posição. Se fosse `5.0`, o reset (`0x4532C`) gravaria `5.0` em `p130`.
Gravou `0.0`. A releitura word por word estava certa.

### O ramo está armado e esperando

`err130` atual seria `98.309 − 97.625 = 0.684`, o que pela tabela P dá **8.27 = 26.7 % de
duty**. O termo P **já quer ligar a ventoinha agora**. A única coisa que segura é o gate 2,
por uma margem de **3.19 °F**.

### Predições falsificáveis para esta sessão

- Marcha lenta faz `0x3FA290` subir. Ao cruzar **101.5 °F**, `delta_start` cruza 20.0 e
  `dem_130` salta de `0.0` para **≈ 9.8 (31.5 % de duty) em uma única amostra** — degrau, não
  rampa, porque a tabela P não tem banda morta. A 0.51 °F/min isso leva **~6.3 min**.
- Gate 1 é irrelevante hoje: `98.3 ≫ 80.0`.
- Acima de 64.4 km/h, `dem_130 → 0.0`.
- Ao desacelerar, retorno ao mesmo valor em **uma amostra**, exceto se `0x3FA290` tiver caído
  abaixo de 101.5 durante a rodagem.

**Correção de protocolo que isto força:** o ramo começa **desarmado** (`delta = 16.8 < 20`).
Os 3 min de marcha lenta da versão anterior deste doc são insuficientes. É preciso esperar
`WINNER=dem_130` aparecer, o que exige **~7 min**, não 3.

---

## 4. Protocolo

Perfil novo no logger: `--drive`. Reduz para 10 células, o que dá amostra a cada ~1.6 s em
vez de ~4.9 s — necessário para acompanhar transição de velocidade.

```bash
python3 scripts/pcm_fan_demand_log.py --smoke          # antes de sair
python3 scripts/pcm_fan_demand_log.py --drive
```

Células do perfil: `speed_mph`, `dem_130`, `arb_044`, `raw_0b8`, `latch_040`, `ect_f`,
`t_a290`, `err130`, `p130`, `delta_start`.

Sequência, **ar condicionado desligado do início ao fim**:

1. Marcha lenta parado **até `WINNER=dem_130` aparecer**. Não é tempo fixo: o ramo começa
   desarmado e precisa que `delta_start` cruze 20.0. Estimado **~7 min** partindo do baseline
   de 16.8 (ver § 3b). Se não armar em 12 min, encerre e me mande o CSV — significa que
   `0x3FA290` não sobe em marcha lenta e o modelo do doc 17 precisa de revisão.
2. Rodar e sustentar **acima de 70 km/h** (margem sobre os 64.4), sem A/C. **4 min contínuos.**
   Trecho contínuo importa: o filtro tem `tau = 8 s`, mas o modelo a montante em `sub_22708`
   é lento.
3. Parar, marcha lenta. **2 min.** Esta etapa é obrigatória — é ela que responde a pergunta B.
4. `Ctrl-C`. O script imprime o veredito automático.

O veredito cobre os quatro desfechos: gate 3 confirmado ou refutado, gate 2 alcançado ou não,
e recaída ou não após desacelerar.

Operacional: não olhe a tela dirigindo. Laptop no assento do passageiro, ou passageiro
operando. O log é gravado com `flush()` por amostra, então perder o terminal não perde dados.

---

## 5. Vias de fix, ordenadas por risco

Catálogo numerado, status e bytes: [doc 19](19-patch-proposal-dem130.md). Abaixo o mapa
rápido. **Patch 2 (dimmer) é o próximo flash; Patch 1 na fila.** Nada aplicado.

Todas as opções de calibração são **um ou dois floats**. Nenhuma toca código (exceto 6).

### Patch 1 / A. Piso absoluto do gate 1: `0x15E5E8`, `80.0` → `113.0` °F (45 °C) — FILA

Spec dos patches no [doc 19](19-patch-proposal-dem130.md). Sem flash até checksum.

Desarma o ramo abaixo de 54 °C de carga estimada. Medido 108 °F, logo desarma agora.
Heat-soak genuinamente extremo (> 130 °F) continua acionando a ventoinha.

Por que é a melhor: é um limiar **absoluto**, não depende de `0x3F96D4`. O gate 2 depende, e
`0x3F96D4` é o mínimo histórico congelado — em religada a quente ele continua no valor frio,
inflando `delta_start` artificialmente. Corrigir o gate 1 evita essa dependência podre.

Risco: perde proteção na faixa 108–130 °F. Nessa faixa o líquido está sendo controlado pela
malha própria de ECT (`sub_43488`), que continua intacta.

### B. Banda morta na tabela P: `0x14E940`, `x[2]` `0.1` → `25.0`

Mantém proporcionalidade, elimina a quase-degrau. Com o erro medido de ~10.6 °F a saída cai
de `12.9` para `8·10.6/25 = 3.4`, ou seja **11 % de duty** em vez de 42 %. A proteção
continua existindo e escala com a severidade.

Mais cirúrgica que A, mas mexe em tabela dentro da faixa que divergiu entre PHF e dump —
exige escrever no arquivo alinhado correto e reconferir.

### C. Clamp superior da saída: `0x15E5EC`, `31.0` → `4.0`

Teto duro de `4/31 = 12.9 %`. O ramo age, mas nunca resfria demais.
Atenção: hoje o clamp **não atua** (tabela vai só até 18). Isto é um limitador de dano
independente, não um ajuste do gatilho — pode ser combinado com A ou B.

### D. Limiar do gate 2: `0x15E5E4`, `20.0` → `45.0` °F

Exige `0x3FA290 ≥ 126.5` com o startup atual. Efeito parecido com A, mas herda a fragilidade
de `0x3F96D4`. **Inferior a A**, listada por completude.

### E. Achatar a tabela P: `0x14E940`, todos os `y` → `0.0`

Desliga `dem_130` por completo, usando o idioma nativo do firmware. Previsível e
trivialmente reversível. Perde a proteção inteira. Use como referência de comparação, não
como fix definitivo.

### F. Veto por ECT — patch de código, 2 instruções + 1 escalar

O fix conceitualmente correto: o ramo deveria não agir com líquido frio.

```
0x45318  lfs   f9, -0x39D4(r13)   ->  lfs   f9, -0x5128(r13)    ; 0x3FC62C -> 0x3FAED8 (ECT_F)
0x4531C  fcmpu cr0, f9, f8        ->  fcmpu cr0, f8, f9         ; inverte o sentido do ble
0x15E5E0 40.0                     ->  199.0                     ; 92.8 °C
```

Resultado: o ramo só roda com `ECT_F ≥ 199 °F`. Ambos os patches são **in-place, 4 bytes**,
sem mudança de tamanho — trocar o campo de deslocamento e trocar a ordem dos operandos do
`fcmpu`. Inverter a ordem do compare é preferível a trocar `ble` por `bge`: mesmo efeito, e
não mexe no campo `BI`.

**Custo: perde o reset por velocidade.** Você troca a única saída atual pela saída correta.
Ressalva de rigor: `fcmpu` com NaN seta o bit *unordered*, e `ble` (= "não GT") é verdadeiro
nesse caso. Se `ECT_F` puder ser NaN, o ramo roda. Não verifiquei se isso é alcançável.

### G. Reduzir o heat-soak fisicamente — sem tocar no firmware

Blindagem térmica no coletor, ou reposicionar a tomada de ar. O firmware está agindo como
projetado sobre uma entrada genuinamente alta.

Aritmética honesta: o gatilho é `0x3FA290 ≥ 101.5 °F` (38.6 °C). O modelo roda ~9 °C **abaixo**
do sensor (modelo 42–43 °C contra PID `0x0F` em 51 °C). Para ficar abaixo do gatilho o sensor
teria de cair para ~47 °C, ou seja **4 °C de redução**. É plausível com blindagem, e é
**marginal** — fica em cima da linha. Não conte com isso como solução isolada.

---

## 6. Pré-requisitos de qualquer alteração de firmware

- **Checksum.** Não validei se `pcm_flash_upload.py` recalcula. Alterar um float e regravar
  sem corrigir o checksum resulta em PCM que não dá partida. Verificar **antes** de gravar.
- **Backup completo e verificado por leitura** antes de qualquer escrita.
- Um fix por vez, com log de confirmação entre eles. Duas mudanças simultâneas destroem a
  atribuição de causa.
- A ventoinha é proteção térmica. Reduzir a autoridade dela sem manter a malha de ECT
  (`sub_43488`) intacta é risco de superaquecimento real, não de conforto.

---

## 7. Resumo executivo

- **Provado:** `sub_452A8` é P puro. Termo D achatado (`0x14E970`, seis `y` = 0), `Ki = 0`
  (`0x15E5D8`), integrador com clamps `0/0` (`0x15E5D0`/`0x15E5D4`). Não existe windup.
- **Provado:** a tabela P (`0x14E940`) salta de `y=0` em `x=0` para `y=8` em `x=0.1`. Um
  décimo de grau acima do setpoint já pede 25.8 % de duty. Zero banda morta.
- **Provado:** os três gates de saída (`0x452F4`, `0x45304`, `0x45314`) leem `0x3FA290`,
  `0x3F96D4` e `0x3FC62C`. **Nenhum lê a ECT.**
- **O teste de rodagem só vale se incluir marcha lenta DEPOIS.** O gate 3 não tem memória:
  `P` é recalculado sem estado, então `dem_130` volta ao mesmo valor ao desacelerar. Sem a
  etapa 3 do protocolo você mede a pergunta errada.

**Próximo passo de maior ROI:** Patch 2 (dimmer, três x na tabela P), um flash, `--drive`.
com checksum verificado, um log `--drive` de confirmação. O teste de 2026-08-22 tornou
o fix obrigatório: rodar não cura.

---

## 8. FATO — campo 2026-08-22, `logs/ramair_test_20260822_174653.csv`

1919 amostras, 17:46:58–18:19:16, A/C off. `--drive`.

| evento | iso | evidência |
|---|---|---|
| Arme do ramo | 18:04:04 | `a290` 101.493 → **101.508**, `delta` 20.001 → **20.007**, `dem_130` 0 → **9.776** numa amostra. `p130` medido 9.777 contra tabela P 9.777. Degrau. |
| Primeiro zero | 18:14:54 | **59.2 km/h = 36.8 mph** (abaixo de 40). `a290` 101.94 → **101.11**, `delta` 19.99 → **19.30**. **Gate 2**, não gate 3. |
| Gate 3 | 18:15:44–18:16:10 | 27/27 amostras `mph > 40`, `dem_130 = 0`, **0 violações**. Destas, **17** com `a290 > 101.5` (gate 2 já rearmado) e mesmo assim demanda zero — o comparador de velocidade sozinho segura. |
| Recaída | 18:16:11 | **39.28 mph** (≤ 40, `ble` libera o ramo). `dem_130` 0 → **10.08**, `a290` **102.18**, `delta` **20.67**. 182/183 amostras seguintes com demanda. |
| Fim, parado | 18:19:16 | `a290` **103.61**, `dem_130` **10.76**, ECT **73.1 °C**, duty 32 %. |

Extremos: `a290` 95.3–109.8 °F, `delta` 13.4–28.3 °F, `dem_130` até 13.68, velocidade até 72.9 km/h, ECT até 211 °F (99.4 °C) no arme e **71 °C** no fundo do stuck.

### O que a hipótese acertou e o que errou

- **Acertou:** gate 3 zera acima de 40 mph; não tem memória; tabela P é degrau; `dem_130` é o único vencedor; ECT cai com a ventoinha ligada e o ramo ignora isso.
- **Errou no mecanismo do primeiro zero:** a ventoinha não esperou 64 km/h. O ram-air derrubou o estimador e o **gate 2** desarmou aos 59 km/h. O gate 3 só foi isolado depois, nas 17 amostras rápidas com `a290 > 101.5`.
- **Pergunta B, refutada como cura:** o estimador caiu até 95.3 °F em movimento e **subiu de volta acima de 101.5 antes de parar**. Rodar alivia; parado o ramo volta.

O veredito automático do logger marcou gate 2 "inconclusivo" porque `delta` já estava < 20 antes do primeiro `mph > 40`. Correto como atribuição ao trecho ≥ 64 km/h. A queda do estimador **é** atribuível à rodagem — ocorreu aos 59 km/h, ainda abaixo do gate 3.
