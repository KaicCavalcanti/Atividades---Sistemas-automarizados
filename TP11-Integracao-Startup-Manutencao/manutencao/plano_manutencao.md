# Plano didático de manutenção e diagnóstico

| Ativo | Modo de falha | Política | Evidências e ações |
|---|---|---|---|
| M1 | Rolamento, sobrecarga | Preventiva + preditiva | Inspeção, corrente e tendência de vibração |
| A1 | Vazamento, atrito, demora | Preditiva por tempo de curso | Tempos de avanço/retorno, pressão e inspeção |
| B1/B2/B3 | Desalinhamento, cabo | Preventiva + teste funcional | Contagem de falhas e reação dos bits |
| Y1/Y2 | Travamento, bobina | Preventiva + corretiva planejada | Tempo de resposta e diagnóstico elétrico |
| HMI/rede | Qualidade BAD / dados congelados | Monitoramento + corretiva | Timestamp, eventos, logs de comunicação |

## Diagnóstico: M1 não parte
1. Registrar modo, horário, versão, alarmes e bits sem alterar o estado original.
2. Verificar `SAFE`; se 0, examinar `E0_OK`, `G1_OK`, `FAULT`.
3. Se `SAFE=1`, verificar `RUN` e `STEP_T`; se 0, examinar START/STOP, modo e transição.
4. Se bobina lógica `M1=1`, mas saída não atua: comparar LED do módulo e borne de saída.
5. Se saída energizada e contator não atua: verificar comando e bobina, por profissional habilitado.
6. Se contator atua mas motor não gira: analisar proteção e circuito de potência por profissional habilitado.
7. Corrigir somente a causa confirmada; repetir partida, parada, emergência e regressão. Registrar ação e versão.

**Limite:** diagnóstico é acadêmico e não autoriza intervenção em instalação energizada.
