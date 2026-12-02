# Manifesto de versão, backup e restauração

Baseline inicial de documentação: **v1.0.0-especificacao**. **Não aprovada em comissionamento.**

| Artefato | Versão | Verificação de restauração |
|---|---|---|
| Lista E/S e requisitos | v1.0.0 | Abrir CSV e conferir tags |
| GRAFCET `.drawio` | v1.0.0 | Abrir no diagrams.net e comparar com PNG/PDF |
| HMI/rede `.drawio` | v1.0.0 | Abrir no diagrams.net e conferir protocolos e zonas |
| Ladder | PENDENTE | Exportar do simulador; importar em projeto vazio e executar |
| Testes e comissionamento | v1.0.0-modelo | Reabrir CSV e verificar status, resultados e evidências |
| README | v1.0.0 | Verificar links internos e instruções |

Procedimento: (1) baixar repositório/ZIP e conferir integridade; (2) abrir fontes editáveis e validar IDs; (3) importar Ladder exportado quando existir; (4) executar plano de testes; (5) salvar evidências; (6) somente então marcar uma versão como aprovada.

Rollback: antes de alterar uma versão validada, manter cópia identificada da versão anterior; para reverter, reinstalar arquivos da baseline e repetir os testes críticos. Anotar parâmetros alterados e eventuais dados perdidos.

**Pendências:** não há backup real de CLP, exportação nativa de programa, checksum certificado ou restauração comprovada. O material refere-se a uma célula didática simulada.
