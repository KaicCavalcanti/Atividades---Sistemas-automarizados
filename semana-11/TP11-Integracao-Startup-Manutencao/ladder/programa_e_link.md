# TP11 | Núcleo Ladder (especificação para PLC Simulator Online)

**Versão de projeto:** v1.0.0 (especificação). **Link do simulador:** PENDENTE: publicar link gerado pelo PLC Simulator Online. **Execução no simulador:** NÃO REALIZADA neste pacote. Não confundir o código descritivo com exportação nativa do simulador.

## Redes e prioridades

Convenção: `[TAG]` contato verdadeiro; `[/TAG]` contato negado. Os rungs a seguir são **representação Ladder textual** para transcrever e adaptar às instruções de memória do simulador.

```text
R01 SAFE:      |--[E0_OK]--[G1_OK]--[/FAULT]----------------(SAFE)--|
R02 RUN:       |--[SAFE]--[/STOP]--+--[START]--+-----------(RUN)--|
                |                  +--[RUN]----+                  |
R03 M1:        |--[SAFE]--[RUN]--[AUTO]--[STEP_T]---------(M1)--|
R04 Y1:        |--[SAFE]--[RUN]--[STEP_A]--[/B3]--[/Y2]--(Y1)--|
R05 Y2:        |--[SAFE]--[RUN]--[STEP_R]--[/B2]--[/Y1]--(Y2)--|
```

**Memórias sequenciais (usar SET/RESET com prioridade de RESET e verificar a ordem de scan):**

```text
START AND SAFE AND AUTO AND B2 AND RUN AND NOT STEP_A AND NOT STEP_R
  => SET STEP_T
STEP_T AND B1 => RESET STEP_T; SET STEP_A
STEP_A AND B3 => RESET STEP_A; SET STEP_R
STEP_R AND B2 => RESET STEP_R; SET STEP_T
NOT SAFE OR STOP => RESET RUN, STEP_T, STEP_A, STEP_R
TON_A: IN=STEP_A AND NOT B3; PT=3s
TON_R: IN=STEP_R AND NOT B2; PT=3s
TON_A.Q OR TON_R.Q => SET FAULT; RESET RUN, STEP_T, STEP_A, STEP_R
RESET AND E0_OK AND G1_OK AND STOPPED => RESET FAULT (NÃO SET RUN)
```

**Importante:** para evitar autoacionamento da etapa quando RUN está retido, adotar pulso de START e lógica de primeiro ciclo/inicialização da etapa, conforme recursos do simulador. Se falha limpar RUN, nenhuma etapa ou saída pode reiniciar antes de novo START. A lógica de segurança real não deve depender de Ladder didático isoladamente.

**Modo manual:** M1, Y1 e Y2 exigem SAFE + MANUAL e comando momentâneo; Y1 ainda exige `!B3 && !Y2`; Y2 exige `!B2 && !Y1`. Seleção AUTO e MANUAL é mutuamente exclusiva. Bloquear saídas na troca de modo; retomar somente após ação explícita.

## Como validar
1. Criar tags de `io/tabela_io.csv` no PLC Simulator Online.
2. Implementar e simular SAFE e RUN antes das saídas; depois etapas, intertravamento e timers.
3. Registrar prints de RUN, STEP_T, STEP_A, STEP_R, FAULT e saídas para T01–T06.
4. Inserir link e exportação nativa do programa nesta pasta. Atualizar `testes/casos_teste.csv` com resultados reais.

**Status:** material de implementação preparado; resultados do simulador e evidências ainda pendentes.
