# 16 — Procedimento de log de campo: identificar o vencedor do `max()`

**Objetivo único:** descobrir qual das seis entradas do `max()` em `sub_435D8` sustenta a
demanda durante o regime stuck. Tudo o mais é secundário.

Base: [doc 13](13-fan-demand-network-0x43xxx.md) §7–§8. Ferramenta:
`scripts/pcm_fan_demand_log.py`.

---

## 1. Antes de ligar o motor

```bash
ls /dev/ttyUSB* /dev/ttyACM*          # confirmar o device do ELM
python3 scripts/pcm_fan_demand_log.py --port /dev/ttyUSB0 --fast
```

Critério de aceite do setup, com ignição ligada e motor frio:

- `ECT` deve bater com o scanner dentro de ~2 °F. Se não bater, a base de RAM ou o
  endereço estão errados — **pare e não colete nada**, o log seria lixo.
- `arb`, `raw` e as seis demandas devem ler `0.0`, não `----`. Um `----` significa que o
  PCM negou o `0x23` naquele endereço.
- `duty` calculado deve casar com o `raw * 100 / 31`.

FORScan **fechado** durante a coleta. Duas ferramentas no mesmo barramento produzem
timeout intermitente e amostras faltando.

---

## 2. Coleta

Deixe rodando do motor frio até depois do regime stuck aparecer. O CSV vai para
`logs/fan_demand_<timestamp>.csv` e é gravado com flush a cada amostra — perder energia
não perde o log.

A coluna que responde a pergunta é `winner`. Ela é calculada na hora, na tela:

```
ECT 185.00F( 85.0C)  sp 205.00  arb  13.0  raw  13.0  duty  41.9%
thr  4.0  WINNER=dem_ac_01c   ( 13.0)  ECTloop=  0.0
```

Leitura desse exemplo: a demanda 13 a 85 °C vem de `dem_ac_01c` enquanto a malha de ECT
pede 0. Isso encerraria a investigação apontando pressão de A/C (`sub_43318`).

### Marcos a registrar (anote a hora do relógio, o CSV tem timestamp)

1. Motor frio, A/C desligado — baseline.
2. Primeiro acionamento da ventoinha subindo de temperatura.
3. Ciclo curto perto de 99→97 °C — a condição que precede o stuck.
4. **Stuck confirmado:** ventoinha ativa com ECT em 83–93 °C.
5. Dentro do stuck: **desligue o A/C** e observe `dem_ac_01c` e `dem_0e4` por ~60 s.
6. Dentro do stuck: pare o veículo e depois ande, para mover `thr_idx_62c`.
7. Desligamento: acompanhe até o reset perto de 50 °C, se der tempo.

O passo 5 é o teste discriminante. Se a demanda cair ao desligar o A/C, o culpado é o ramo
de A/C. Se não cair, o culpado é outro.

---

## 3. Árvore de decisão

| `winner` no stuck | Conclusão | Próxima ação |
| --- | --- | --- |
| `dem_ac_01c` | Ramo de A/C (`sub_43318`, tabela `0x15E3F0`) sustenta a demanda | Ler o sensor de pressão de A/C; suspeitar de sinal preso alto |
| `dem_0e4` | Forçamento binário de `sub_44F98` travado em 31 (tabela `0x15E578`) | Achar a entrada de `sub_44F98`; limiar perto de 2000 |
| `dem_ect_03c` | Malha de ECT pedindo demanda sem ECT alta | ECT lido pelo PCM divergente do real: sensor/fiação |
| `dem_0c0` ou `dem_0d0` | Subsistema não nomeado (`sub_44A78` / `sub_44C1C`) | Voltar ao IDA nessas funções, agora com prioridade |
| `dem_130` | `sub_452A8` (ECT °C + `0x3FC62C`) | Verificar `thr_idx_62c` |
| `ovr_en_104 == 1` | Override sem writer identificado está ativo | Caçar o produtor de `0x3FB104` com `ida_ram_xref.py` |
| Nenhuma bate com `arb_044` | Existe caminho de escrita não mapeado em `0x3FB044` | `ida_ram_xref.py` em `0x3FB044` |

A última linha é o resultado mais informativo em caso de surpresa: significa que a
arbitragem que reconstruí não é a única escritora, e a análise estática do doc 13 está
incompleta.

---

## 4. Armadilhas de campo

- **`--fast` omite contexto.** Se o stuck aparecer, rode sem `--fast` por alguns minutos
  para capturar integrador, derivativo e ECT filtrado.
- **Amostra lenta é normal.** Cada célula é uma transação UDS. 20 células ≈ 2–4 s por
  amostra. Para processo térmico é suficiente; não tente acelerar removendo o flush.
- **`raw_0b8` não é o comando final.** O comando físico é `0x3F9D6C` → `0x306090`. Se
  `raw_0b8` cair a 0 e a ventoinha continuar girando, o PCM não é a causa — é o módulo da
  ventoinha ou o próprio hardware.
- **Não confie no `FANDC` do FORScan.** É RPM alvo de marcha lenta, não duty
  ([doc 12](12-fandc-is-target-rpm-not-fan-duty.md)).

---

## 5. Resumo executivo

- O que este log decide: qual entrada do `max()` causa o stuck. É uma pergunta com seis
  respostas possíveis e o script imprime a resposta na tela.
- O que ele não decide: se a causa raiz é sensor, calibração ou hardware da ventoinha. Isso
  vem depois, com o ramo já identificado.
- Se o log não for coletado, a investigação para aqui. A estática já entregou tudo o que
  podia: a topologia está mapeada e os limiares de 97.5/96.9 °C fecham com o observado. O
  que falta é exclusivamente um valor em tempo de execução.
