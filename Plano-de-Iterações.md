# 1ª Iteração

---

## Informações Gerais da Sprint
| **Descrição** | **Valores** |
|----------------|-------------|
| **Data de início** | 09/10/2025 |
| **Data de término** | 23/10/2025 |
| **Duração** | 15 dias |
| **Pontos totais** | 40 |
| **Líder da sprint** | Anthony Amorim |

---

## Papéis da Equipe
| **Nome** | **Papel** |
|-----------|------------|
| Anthony | Desenvolvedor e Líder |
| Alan | Desenvolvedor |
| Douglas | Desenvolvedor |
| Guilherme | Desenvolvedor |

---

## Histórias Planejadas da Sprint
| **Caso de Uso** | **Tarefa** | **Issues** | **Pontos** | **Responsável** | **Finalizada** |
|------------------|-------------|-------------|--------------|------------------|----------------|
| Autenticação | Login | [#24](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/24) | 5 | Anthony | [x] |
| Autenticação | Logout | [#25](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/25) | 5 | Anthony | [x] |
| Cadastro | Cadastro de residência | [#1](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/1) | 5 | Anthony | [ ] |
| Cadastro | Cadastro de condomínio | [#11](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/11) | 5 | Guilherme | [ ] |
| Cadastro | Cadastro do ponto de coleta | [#21](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/21) | 5 | Guilherme | [ ] |
| Autenticação/Cadastro | Desenvolvimento das telas | [#28](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/28) | 8 | Douglas | [ ] |
| Autenticação/Cadastro | Consumo das APIs | [#29](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/29) | 7 | Alan | [ ] |


---

## Avaliação de Desempenho
| **Aluno** | **O que realizou** | **Nota** |
|------------|--------------------|-----------|
| **Anthony** | Desenvolveu todas as *issues* do back-end e criou os *mockups* do front-end | 3.0 |
| **Guilherme** | Estudou o framework **Django** | 0.4 |
| **Douglas** | Responsável pela criação das telas | 0.3 |
| **Alan** | Fez o redirecionamento das URLs | 0.3 |

---

## Sprint Review

### O que foi planejado
- Desenvolvimento das funcionalidades de autenticação (login e logout);  
- Implementação dos cadastros (residência, condomínio e ponto de coleta);  
- Criação das telas de autenticação e cadastro;  
- Integração com as APIs do sistema.  

### O que foi implementado
- Funcionalidades em desenvolvimento.  
- Telas e endpoints principais parcialmente concluídos.  

---

## Sprint Retrospective

### Problemas Identificados
- Dificuldade inicial com o framework **Django**;  
- Comunicação entre os membros precisa ser aprimorada;  
- Ajustes no cronograma devido ao aprendizado de novas tecnologias.  

### Ações de Melhoria
- Realizar estudos coletivos sobre Django;  
- Promover reuniões de alinhamento mais frequentes;  
- Planejar as próximas sprints com mais detalhamento.  

---

## Observações Finais
Esta iteração focou na base do projeto, com a equipe adquirindo familiaridade com o framework e definindo a estrutura das funcionalidades principais.  
A próxima sprint buscará consolidar as implementações e iniciar os testes integrados.

---

# 2ª Iteração

## Informações Gerais da Sprint
| **Descrição**       | **Valores**                                                     |
| ------------------- | --------------------------------------------------------------- |
| **Data de início**  | 06/11/2025                                                      |
| **Data de término** | 25/11/2025                                                      |
| **Duração**         | 20 dias                                                         |
| **Pontos totais**   | 45                                                              |
| **Líder da sprint** | [Guilherme Oliveira Desidério](https://github.com/guidesiderio) |

---

## Papéis da Equipe
| **Nome** | **Papel** |
|-----------|------------|
| **Guilherme** | Líder da sprint e desenvolvedor |
| **Anthony** | Desenvolvedor |
| **Douglas** | Desenvolvedor |
| **Alan** | Desenvolvedor |

---

## Histórias Planejadas da Sprint
| **Caso de Uso** | **Tarefa**                                               | **Issues**                                                                                                                                                                                                                                                                                                                                                                          | **Pontos** |
| --------------- | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| **Gerador**     | Registrar resíduos                                       | [#53](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/53) [#54](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/54) [#55](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/55)                                                                                                                                                                                           | 8          |
| **Gerador**     | Visualizar status das solicitações de coleta             | [#40](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/40)                                                                                                                                                                                                                                                                                                                       | 8          |
| **Coletor**     | Visualizar e aceitar coletas pendentes                   | [#41](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/41)                                                                                                                                                                                                                                                                                                                       | 8          |
| **Recicladora** | Registrar recebimento de resíduos                        | [#42](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/42)                                                                                                                                                                                                                                                                                                                       | 8          |
| **Sistema**     | Criar dashboards e redirecionamentos por tipo de usuário | [#44](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/44) [#45](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/45) [#46](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/46) [#47](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/47) [#48](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/48) [#49](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/49) | 6          |
| **Gerador**     | Sistema de gamificação                                   | [#50](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/50) [#51](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/51) [#52](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/52) [#53](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/53)                                                                                                                             | 7          |

Total planejado: **45 pontos**.

---

## Histórias Implementadas da Sprint

| **Caso de Uso** | **Tarefa**                                         | **Issues**                                                                                                                                                                                                                                                                                                            | **Pontos** | **Finalizada** |
| --------------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | -------------- |
| Gerador         | Registrar resíduos (lógica, telas e integração)    | [#38](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/38) [#53](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/53) [#54](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/54) [#55](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/55)                                                               | 8          | [x]            |
| Gerador         | Visualizar status das solicitações de coleta       | [#40](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/40)                                                                                                                                                                                                                                                         | 8          | [x]            |
| Gerador         | Dashboard do gerador                               | [#44](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/44) [#52](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/52)                                                                                                                                                                                           | 8          | [x]            |
| Coletor         | Visualizar e aceitar coletas pendentes             | [#41](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/41) [#69](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/69)                                                                                                                                                                                           | 8          | [x]            |
| Coletor         | Fluxo completo de gerenciamento de coletas         | [#67](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/67)                                                                                                                                                                                                                                                         | 8          | [x]            |
| Recicladora     | Registrar recebimento de resíduos                  | [#42](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/42) [#58](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/58)                                                                                                                                                                                           | 8          | [x]            |
| Recicladora     | Finalização e pontuação                            | [#50](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/50)                                                                                                                                                                                                                                                         | 8          | [x]            |
| Sistema         | Dashboards e redirecionamentos por tipo de usuário | [#45](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/45) [#46](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/46) [#47](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/47) [#48](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/48) [#49](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/49) | 6          | [x]            |
| Sistema         | Redirecionamentos de login e cadastro              | [#39](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/39)                                                                                                                                                                                                                                                         | 6          | [x]            |
| Sistema         | Landing page                                       | [#59](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/59) [#57](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/57)                                                                                                                                                                                           | 6          | [x]            |
| Sistema         | Melhorias de telas e UX                            | [#80](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/80) [#81](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/81)                                                                                                                                                                                           | 6          | [x]            |
| Gamificação     | Sistema de pontos                                  | [#51](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/51) [#4](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/4)                                                                                                                                                                                             | 7          | [x]            |
| Gamificação     | Tela de recompensas                                | [#75](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/75)                                                                                                                                                                                                                                                         | 7          | [x]            |
| Estrutural      | Modelagem e banco de dados                         | [#60](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/60) [#86](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/86)                                                                                                                                                                                           | 5          | [x]            |
| Estrutural      | Signals/Models                                     | [#84](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/84) [#85](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/85)                                                                                                                                                                                           | 5          | [x]            |
| Estrutural      | Revisão geral do fluxo principal                   | [#79](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/79)                                                                                                                                                                                                                                                         | 5          | [x]            |
| Correções       | Testes                                             | [#82](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/82) [#43](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/43)                                                                                                                                                                                           | 5          | [x]            |
| Correções       | Ajustes no fluxo do Coletor                        | [#78](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/78)                                                                                                                                                                                                                                                         | 3          | [x]            |
| Correções       | Correções de consistência                          | [#83](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/83)                                                                                                                                                                                                                                                         | 3          | [x]            |

Total necessário: **120 pontos**.

---

# Sprint Review

## O que foi planejado

A 2ª Iteração teve como foco implementar os principais fluxos funcionais do ReciclAI, envolvendo Gerador, Coletor e Recicladora, além de consolidar a estrutura interna e iniciar o sistema de gamificação.

- Registro de resíduos
- Visualização do status das solicitações de coleta
- Aceitação e gerenciamento de coletas
- Registro de recebimento de resíduos
- Implementação de dashboards e redirecionamentos por tipo de usuário
- Desenvolvimento inicial do sistema de gamificação

## O que foi implementado

Todas as histórias planejadas foram concluídas. A sprint entregou um incremento completo, abrangendo tanto o fluxo principal quanto melhorias internas importantes.

- Implementação completa dos fluxos funcionais do sistema
- Dashboards e navegação revisados e unificados
- Sistema de pontos, recompensas e gamificação
- Melhorias na experiência do usuário e nas interfaces
- Ajustes estruturais, consistência interna e refatorações
- Base inicial de testes automatizados
- Correções de bugs e aperfeiçoamento do fluxo principal

---

# Sprint Retrospective

## Problemas Identificados

- Complexidade maior do que o esperado nos fluxos principais.
- Sobrecarga de tarefas estruturais (models, signals, refatorações).
- Ajustes recorrentes de UX ao longo da sprint.
- Dependências entre tarefas dificultando paralelização.
- Rotas, nomes e componentes inconsistentes em alguns momentos.
- Comunicação entre membros poderia ter sido mais frequente.

## Ações de Melhoria

- Realizar reuniões rápidas de alinhamento para reduzir retrabalho.
- Dividir histórias grandes em subtarefas menores e mais objetivas.
- Estabelecer padrões claros de nomenclatura de rotas, models, views e signals.
- Padronizar protótipos de UI/UX antes de implementar telas grandes.
- Ampliar cobertura da base de testes, incluindo cenários críticos.
- Documentar modificações internas relevantes para sincronização da equipe.

---

## Testes Implementados

| Membro                                                          | Issues                                                                                                                      |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| [Guilherme Oliveira Desidério](https://github.com/guidesiderio) | [#43](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/43) [#82](https://github.com/ES2-UFPI/ReciclAI-grupo-5/issues/82) |

---

## Avaliação de Desempenho

| **Aluno**     | **O que realizou**                                                       | **Nota** |
|---------------|---------------------------------------------------------------------------|----------|
| **Guilherme** | Concluiu todas as suas tarefas relacionadas ao backend e frontend         | 1.7      |
| **Anthony**   | Concluiu todas as suas tarefas relacionadas ao backend, CI/CD e deploy    | 1.7      |
| **Douglas**   | Responsável pela criação das telas                                        | 0.3      |
| **Alan**      | Estudou o framework Django                                                | 0.3      |

---

# Observações Finais — 2ª Iteração

A 2ª Iteração representou um avanço significativo no desenvolvimento do ReciclAI. A equipe conseguiu entregar todas as histórias planejadas, consolidando os fluxos principais do sistema e estruturando as funcionalidades dos perfis de Gerador, Coletor e Recicladora. Além das entregas previstas, foram implementadas refatorações importantes que corrigiram inconsistências internas.

Apesar dos desafios encontrados, a equipe mostrou evolução em colaboração, autonomia e entendimento da base tecnológica. A experiência adquirida nesta sprint estabelece uma base para as próximas iterações, que poderão focar no refinamento da experiência do usuário, melhoria de testes e expansão das funcionalidades.
