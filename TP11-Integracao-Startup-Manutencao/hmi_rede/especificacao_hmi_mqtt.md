# Especificação da HMI e integração de rede

## Visão da HMI
- Indicadores somente leitura: `SAFE`, `RUN`, `STEP_T`, `STEP_A`, `STEP_R`, `M1`, `Y1`, `Y2`, `FAULT`, qualidade e horário da última atualização.
- Controles com permissão: `AUTO/MANUAL`, `START`, `STOP`, `RESET`, avanço/recuo manual. `START` e `RESET` são comandos distintos.
- Alarmes com prioridade, estado e orientação: emergência/proteção aberta, timeout avanço, timeout retorno, perda de comunicação.
- A HMI não decide a segurança; o CLP/lógica apropriada toma essa decisão mesmo sem supervisão.
- Modo MANUAL não burla `SAFE` nem fins de curso; operador não tem confirmação até observar retorno.

## Contrato de publicação MQTT proposto (NÃO IMPLEMENTADO)
| Tópico | Campos | QoS proposto | Retenção proposta |
|---|---|---|---|
| `fabrica/celula11/estado` | `mode, step, safe, ts` | 1 | Sim, último estado identificado com timestamp/qualidade |
| `fabrica/celula11/producao` | `count, ts` | 1 | Política a definir |
| `fabrica/celula11/alarme` | `code, active, ts` | 1 | Sim, somente estado ativo atual |
| `fabrica/celula11/manutencao` | `cycleTime, timeoutCount, ts` | A definir por necessidade | Não por padrão |

MQTT é telemetria/diagnóstico: nunca deve ser caminho para contornar emergência. A comunicação offline precisa aparecer como BAD/sem atualização; mensagens retidas são identificadas pelo timestamp e não garantem estado atual.
