# 12 — `FANDC` / `0x3F8054` é rotação alvo (RPM), não duty de ventoinha

**Data:** 2026-08-22  
**IDB:** `firmwares/9U75GB/9U75GB.ELMConfig_realcal_IDA_aligned.bin`  
**Supersede parcial:** interpretações de “demanda % de fan” em torno de `0x3F8054` no doc 11.

---

## 1. Resposta curta

| Item | Veredito |
|------|----------|
| Tabela `r2−0x52EC` = **`0x15DE24`** | `interp1d`: eixo **°C**, saída **750 / 800 / 850** |
| Unidade da saída | **RPM**, não duty (0..1) nem % de ventoinha |
| `0x3F8054` (DID `0x1135` / FORScan `FANDC`) | Backend filtrado dessa cadeia = **rotação alvo** |
| Consumo decisivo | `sub_42688`: `0x3F8054` + offset TOC **comparado contra RPM** `0x3FA754` com histerese |

FORScan rotula `FANDC(%)` e escala `raw*100/128` — isso é **rótulo/UI enganoso**. No PCM o float em `0x3F8054` vive em domínio de **RPM**.

---

## 2. Tabela de calibração (`0x15DE24`)

Descritor `interp1d` (formato doc 05: `u8 N` + `u32 ptr`):

```
addr  0x15DE24  (TOC r2−0x52EC, r2=0x163110)
N     = 6
ptr   = 0x14D3C0
```

Quatro descritores TOC apontam para o bloco; **duas curvas distintas** (cada uma duplicada):

| TOC | Desc | ptr | Curva |
|-----|------|-----|-------|
| `r2−0x52EC` | `0x15DE24` | `0x14D3C0` | **lo** (path FANDC / live = 750) |
| `r2−0x52E4` | `0x15DE2C` | `0x14D390` | **lo** (cópia) |
| `r2−0x52DC` | `0x15DE34` | `0x14D360` | **hi** |
| `r2−0x52D4` | `0x15DE3C` | `0x14D330` | **hi** (cópia) |

### Curva lo (FANDC — a que alimenta `0x3F8054` no live)

| i | x (°C) | y (RPM) |
|---|--------|---------|
| 0 | 20 | **800** |
| 1 | 40 | **750** |
| 2 | 55 | **750** |
| 3 | 85 | **750** |
| 4 | 104 | **750** |
| 5 | 120 | **850** |

### Curva hi (mesmos breakpoints, +50 RPM)

| i | x (°C) | y (RPM) |
|---|--------|---------|
| 0 | 20 | **850** |
| 1 | 40 | **800** |
| 2 | 55 | **800** |
| 3 | 85 | **800** |
| 4 | 104 | **800** |
| 5 | 120 | **900** |

### Desired RPM vs temperatura (interp linear entre breakpoints)

| T (°C) | lo (FANDC) | hi |
|--------|------------|-----|
| 20 | 800 | 850 |
| 30 | 775 | 825 |
| 40–104 | **750** | **800** |
| 110 | 788 | 838 |
| 115 | 819 | 869 |
| 120 | 850 | 900 |

Comportamento: idle alto a frio → **patamar flat** na faixa quente normal → sobe de novo só perto de 104→120 °C. Live `0x3F8054=750` = patamar da curva **lo**.

Irmã em `r2−0x52E4` (`0x15DE2C` → `0x14D390`): mesmos pares da curva lo.

---

## 3. Quem escreve `0x3F8054`

Cadeia já mapeada no doc 11 (permanece válida como *pipeline*, muda a *semântica*):

```
sub_3EE18  → max de 11 candidatos → 0x3F8238 (bruto)
sub_3F018  → filtro/slew → 0x3F8054   (r13−0x7FAC)
DID 0x1135 → 0x3F8054                 (FORScan “FANDC”)
```

Um dos produtores (`sub_3F2C8` / `0x3FADD0`) usa `interp1d` nessa família de tabelas (°C→RPM).

---

## 4. Consumo decisivo — `sub_42688`

```
r30 = r13−0x58AC = 0x3FA754   # RPM (mesmo backend de DID 0x000C / falso “FANDC” 0x1165)
r31-path: lfs f13/f10, −0x7FAC(r13)  # 0x3F8054  alvo

# histerese (TOC r2−0x4E24 / r2−0x4E20):
if RPM >= (0x3F8054 + off_hi)  → flag −0x507C = 1
if RPM <= (0x3F8054 + off_lo)  → flag −0x507C = 0
```

**Provado em IDA:** `0x3F8054` entra em comparação aritmética direta com **RPM**, não com comando PWM / `cmd_pwm` / `outb`.

Leitores de `−0x7FAC(r13)` são numerosos (dezenas) espalhados pelo motor — compatível com **setpoint de rotação** compartilhado, não com célula exclusiva de diagnóstico de ventoinha.

---

## 5. O que isso invalida / não invalida

**Invalida**
- Usar `FANDC` / `0x3F8054` / valor ~750 como proxy de **duty** ou “% fan stuck”.
- Tratar a tabela `0x15DE24` como mapa ECT→duty de arrefecimento.

**Não invalida**
- Doc 11: `0x1165` = RPM; sniff `FANDC = 22 1135`; mapping DID→`0x3F8054`; trilha `0x091F`/`0x16AA`→`0x306090` como candidato de atuador.
- Doc 10: polaridade `outb=1`⇒PWM OFF no driver `0x306080`.

**Implicação:** o “~40%” do FORScan com backend 750 é artefato de scaling (`750` mal interpretado / byte DID), não evidência de carga de ventoinha.

---

## 6. Próximos passos (ROI)

1. Nomear no IDB: `rpm_target_fandc_3F8054`, `interp1d_temp_to_rpm_15DE24`, `sub_42688` = comparador RPM×alvo.
2. Mapear **o que a flag `r13−0x507C` autoriza** (idle / dashpot / fan / outro) — sem assumir ventoinha.
3. Continuar a trilha física do fan em `0x306090` / `0x091F` / `0x16AA` (doc 11), **sem** reabrir `FANDC` como duty.

---

## 7. Executive summary

- Tabela `0x15DE24`: **°C → 750/800/850 RPM**.
- `0x3F8054` (`FANDC`): **rotação alvo**, confirmada por comparação com `0x3FA754` em `sub_42688`.
- Continuar a chamar isso de duty de ventoinha é erro de unidade — e explica por que `FANDC` não discriminava o stuck físico.
