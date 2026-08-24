## 04 — Instrumentação ao vivo (UDS RAM) — ventoinha / arrefecimento

**Dependências:** docs 01–03 (ler **02 atualizado** — latch sticky refutado).  
**Stack:** ELM327 `/dev/ttyUSB0` → HS-CAN → UDS `7E0`/`7E8`, sessão `10 87`.  
**Scripts:** `scripts/pcm_fan_latch_logger.py`, `scripts/pcm_ram_dump.py`, `scripts/pcm_probe.py`, `scripts/pcm_security.py`.

---

### Identidade do firmware

Fonte: [tune-space Ford Focus II](http://tune-space.com/index.php?p=ford_focus2)

| File | Module | Notas |
|------|--------|-------|
| **9U75GB** | **9U75-12A650-GB** | C307 PHI GASOHOL AT BR — **alvo** |
| 9U75HA | 9U75-12A650-HA | Código térmico idêntico; cal parcial diverge; **mesmo buraco PHF** |

---

### O que o live já provou (2026-08-08/09)

| Hipótese antiga | Resultado |
|-----------------|-----------|
| Latch `0x3FAA9C` arma e segura fan | **Falso** — sempre 0 no stuck |
| Duty stuck ≈ 45% (mapa ROM) | **Falso** — `strat`/`duty`/`drv` ≈ **1.0–1.04** |
| `flg_cmd` = ventoinha ligada | **Falso** — fan ON contínua com `flg=0` |
| Flash/TOC legível via `0x23` | **Falso** — `7F 23 31` |
| SDA/RAM via `0x23` sem unlock | **Verdadeiro** para faixa `0x3F8000–0x400000` |

**Enable físico** (IDA): `(en_cmp ∈ banda) OR (en_aux ≥ limiar)`. `en_aux` **faltou** nos dumps stuck — prioridade #1 na próxima sessão.

---

### UDS / Security

| Item | PCM 9U75GB |
|------|------------|
| TX/RX | `7E0` / `7E8` |
| Sessão usada | `10 87` |
| `0x23` Ford no-ALFID | `23 [addr BE 4B] 00 [size≤4]` — **RAM OK** |
| Flash/cal | NRC `0x31` |
| SecurityAccess | `27 03`/`27 04`; key TCM LFSR **não** é requisito para SDA `0x23` neste PCM |

ECT DID: `22 00 05` → °C = A−40. ECT runtime strategy: `0x3FAED8` (°F).

---

### Células do logger (prioridade)

| Abs | Nome | Por quê |
|-----|------|---------|
| `0x3FA720` | **en_aux** | Candidato enable stuck |
| `0x3FC63C` | en_cmp | Outro termo do OR (live=0) |
| `0x3FAA78` / `0x3FAAA8` | duty / strat | Demanda |
| `0x3F80FC` | drv0 | Pós-commit |
| `0x3FA290` | thr | Sobe no overcooling |
| `0x3FAED8` | ECT_F | °F |
| `0x3F9F33` / `0x3FA761` | gate / gate_src | Path frio |
| `0x3F9C64` | op_state | `4` = hold gate |
| `0x3FA8EC` | flg_cmd0 | Ramp only (não HW) |
| `0x3FAA9C` | latch | Confirmar continua 0 |

Profile `ram` em `pcm_ram_dump.py` inclui janela `en_aux_gate_src` (`0x3FA700–0x3FA780`).

---

### Protocolo de sessão (atualizado)

1. **KOEO** — probe flash (esperar `7F 23 31`); dump `ram` baseline.  
2. **Motor on** — logger 1 Hz; **não** FORScan no mesmo ELM.  
3. Faixa **~98 °C** (disparos curtos OK) → observar `en_aux`.  
4. Ao **stuck ON contínuo** → dump `ram` imediato + seguir cool-down ~72–80.  
5. Parar logger quando tiver dump stuck + trecho CSV da transição; ROI de log longo é baixo sem `en_aux`.

Artefatos de referência: `ram_KOEO_baseline.*`, `ram_hot90_fanOFF.*`, `ram_STUCK_*.`, `fan_duty_20260809_*.csv`.

---

### O que NÃO copiar do TCM cegamente

- Seed/key TCM ≠ desbloqueio necessário para SDA neste PCM.  
- Objetivo antigo “byte-flip do latch” está **obsoleto**.  
- Foco: **`en_aux` 0→alto** correlacionado com fan ON contínua e ECT caindo.
