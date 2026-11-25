# TP10 — Modbus, OPC UA e MQTT

**UC:** Sistemas Automatizados | USJT | 2026.2 | Prof. Calvetti

## Objetivo
Documentar a integração industrial do tanque T-101 e da bomba P-101, preservando endereço, significado, qualidade e permissões. A atividade é uma simulação documental, sem conexão real a equipamentos.

## Arquitetura
O servidor Modbus disponibiliza os dados do CLP. O gateway converte registradores em nós OPC UA e o publisher distribui indicadores via broker MQTT. HMI, histórico e alarmes recebem apenas dados autorizados. As zonas de controle, integração e serviços são separadas; o broker não acessa o CLP diretamente.

## Arquivos
- [Mapa Modbus](modbus/mapa_modbus.xlsx)
- [Dicionário OPC UA](opcua/tags_opcua.csv)
- [Diagrama editável](mqtt/mqtt.drawio)
- [Diagrama em PDF](evidencias/diagramas.pdf)
- [Roteamento, MQTT, ACL e riscos](mqtt/roteamento.xlsx)
- [Payload JSON](mqtt/payload.json)
- [Casos de teste](testes/casos_teste.csv)
- [Planilha consolidada](TP10%20Integracao%20T101.xlsx)

## Decisões técnicas
- FC03, offset 0, quantidade 3: SP_NIVEL e TEMP_REAL. O setpoint usa escala 0,1%; a temperatura ocupa dois registradores FLOAT32. A ordem ABCD é uma hipótese didática, a confirmar em equipamento real.
- OPC UA utiliza NodeId estável, tipo, unidade, acesso, StatusCode e SourceTimestamp. Consumidores rejeitam qualidade Bad e avaliam atualidade; Uncertain deve ser tratado como degradado.
- MQTT utiliza a raiz `fabrica/linha1/tanque101/`, QoS 1 e tratamento de duplicidade. RETAIN é usado para estado atual, não eventos transitórios. Nível é publicado em count, pois não há calibração fornecida. Estado da bomba usa 0/1 numérico; comando e setpoint não são publicados.
- Payload: source (string), ts (ISO 8601 UTC), value (number), unit (string), quality (GOOD/UNCERTAIN/BAD) obrigatórios; alarm (string) opcional; schemaVersion (integer) recomendado.
- TLS, certificados confiáveis, identidade individual, ACL e firewall limitam o acesso. Comandos autorizados não contornam permissivos locais.

## Validação
A planilha contém 40 combinações de tópicos e filtros, verificadas por algoritmo de comparação de níveis: `+` ocupa exatamente um nível; `#` final aceita zero ou mais; níveis literais devem coincidir. A tabela de testes T01–T06 registra inspeção documental, não ensaios em rede.

## Limitações
Não foram executados testes de interoperabilidade, latência, reconexão ou certificados reais. A recuperação exige reconectar, reler dados e validar qualidade e timestamp antes de liberar o consumo. Nenhuma credencial real está incluída.

## Referência
Material da Semana 10 e gabarito TP10 — Modbus, OPC e MQTT, Prof. Calvetti, USJT (2026.2).
