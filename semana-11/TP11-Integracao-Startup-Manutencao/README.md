# TP11 · Integração, Startup e Manutenção

**Universidade São Judas Tadeu | Engenharia de Software | Sistemas Automatizados | Prof. Calvetti**  
**Aluno:** Kaic Cavalcanti Pereira | **Semana 11 / P11**

## Objetivo
Dossiê técnico da célula didática de **separação e transferência**: a esteira `M1` leva a peça até `B1`; o cilindro `A1` avança comandado por `Y1` até `B3` e retorna por `Y2` até `B2`. Emergência `E0_OK` e proteção `G1_OK` condicionam `SAFE`. A integração é descrita entre processo, CLP, HMI, gateway/broker e histórico.

> **Status honesto:** dossiê, diagramas editáveis, tabelas, especificação Ladder e casos de teste preparados. **Não foram executados testes no PLC Simulator Online e não existe link público de projeto Ladder ou capturas reais.** Não declarar validação de campo ou aceite concluído.

## Processo e GRAFCET
![GRAFCET do ciclo](grafcet/grafcet.png)

- `E0`: parado/seguro; `E1`: transporte (`M1`); `E2`: avanço (`Y1`); `E3`: retorno (`Y2`); `E4`: falha (`FAULT`).
- Transições: `START + AUTO + SAFE + B2`, `B1`, `B3`, `B2`.
- Falha por perda de `SAFE` ou timeout: saídas desenergizadas; recuperação só com **RESET e novo START**.

**[Abrir GRAFCET editável](grafcet/grafcet.drawio)** · **[Versão em PDF](grafcet/grafcet.pdf)**

## Integração HMI e rede
![Arquitetura de integração](hmi_rede/hmi_rede.png)

**[Abrir arquitetura editável](hmi_rede/hmi_rede.drawio)** · **[Versão em PDF](hmi_rede/hmi_rede.pdf)** · [Especificação HMI e MQTT](hmi_rede/especificacao_hmi_mqtt.md)

**Premissa de comunicação:** protocolos indicados são desenho lógico sugerido e não conexões implementadas. MQTT distribui estados e diagnósticos, sem assumir intertravamentos ou segurança.

## Requisitos e rastreabilidade

| Requisito | Descrição resumida | Evidência planejada |
|---|---|---|
| R01 | M1 só com E0 e G1 normais | T01, T03 |
| R02 | B1 para esteira e inicia avanço | T02 |
| R03 | B3 inicia retorno; B2 libera transporte | T07 |
| R04 | Manual com limites e SAFE | T08 |
| R05 | Falhas e timeout levam ao estado seguro | T04 |
| R06 | Recuperação exige RESET + START | T05 |

[Requisitos completos](requisitos/requisitos.csv) · [Tabela E/S](io/tabela_io.csv)

## Núcleo Ladder

[Redes textuais, permissivos e orientações para implementar no PLC Simulator Online](ladder/programa_e_link.md)

```text
SAFE = E0_OK AND G1_OK AND NOT FAULT
RUN  = SAFE AND NOT STOP AND (START OR RUN_anterior)
M1   = SAFE AND RUN AND AUTO AND STEP_T
Y1   = SAFE AND RUN AND STEP_A AND NOT B3 AND NOT Y2
Y2   = SAFE AND RUN AND STEP_R AND NOT B2 AND NOT Y1
```

**Atenção:** representação de especificação. O Ladder precisa ser transcrito, executado e exportado no simulador para atender integralmente à prática. A temporização didática proposta para avanço e retorno é de 3 s.

## Testes e aceite

| Caso | Cenário | Esperado | Status |
|---|---|---|---|
| T01 | Partida segura | M1 e STEP_T ativos | Pendente |
| T02 | B1 detecta peça | M1 para, avanço inicia | Pendente |
| T03 | Abrir G1 durante avanço | SAFE, RUN e saídas = 0 | Pendente |
| T04 | B3 ausente por 3 s | FAULT + alarme + saídas = 0 | Pendente |
| T05 | Reset após falha | Não parte até novo START | Pendente |
| T06 | Perder HMI/broker | Controle local não perde SAFE | Pendente |
| T07 | B3 seguido de B2 | Retorno e novo transporte | Pendente |
| T08 | Comandos manuais | Respeitam limites e SAFE | Pendente |

[Planilha de testes](testes/casos_teste.csv) · [Estados esperados de referência](testes/estados_referencia.csv) · [Checklist comissionamento](comissionamento/checklist.csv) · [Pendências](comissionamento/pendencias.csv)

> A atividade principal exige **quatro casos de teste executados**, incluindo perda de SAFE, e capturas de execução no simulador. Este pacote não inventa esses resultados.

## Manutenção e continuidade

[Plano de manutenção e diagnóstico](manutencao/plano_manutencao.md) · [Manifesto de backup e restauração](versoes/backup_manifest.md)

## Como reproduzir
1. Abrir os dois `.drawio` no [diagrams.net](https://app.diagrams.net/), conferir tags, etapas e exportações PNG/PDF.
2. Abrir [PLC Simulator Online](https://www.plcsimulator.online/) e criar as tags de `io/tabela_io.csv`.
3. Implementar SAFE, RUN, STEP_T e saídas seguindo `ladder/programa_e_link.md`; adicionar falha e temporizadores.
4. Executar T01–T06 (no mínimo quatro, com T03) e preencher **obtido, evidência, conclusão e versão** em `testes/casos_teste.csv`.
5. Salvar capturas em `evidencias/`, adicionar o arquivo nativo ou link público do programa e verificar acessos.

## Estrutura
```text
TP11-Integracao-Startup-Manutencao/
├── README.md
├── requisitos/requisitos.csv
├── io/tabela_io.csv
├── grafcet/                 (drawio, png, pdf, dot)
├── ladder/programa_e_link.md
├── hmi_rede/                (drawio, png, pdf, dot, especificação)
├── testes/                  (casos_teste.csv, estados_referencia.csv)
├── comissionamento/         (checklist.csv, pendencias.csv)
├── manutencao/plano_manutencao.md
├── versoes/backup_manifest.md
└── evidencias/              (capturas reais a incluir)
```

## Limitações
Projeto acadêmico, sem componentes físicos, CLP real ou verificação de segurança funcional. As convenções elétricas devem ser confirmadas antes de qualquer teste de campo. Não publicar senhas, segredos ou dados de acesso.
