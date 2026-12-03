# 08 — Consolidação do Projeto

## 1. Visão geral

O projeto de Business Intelligence para Monitoramento Microbiológico UFO foi desenvolvido com o objetivo de centralizar, estruturar e disponibilizar informações relacionadas às análises microbiológicas dos produtos e dos pontos de coleta da unidade.

A solução integra recursos de extração e transformação de dados, modelagem dimensional, desenvolvimento de indicadores, visualizações interativas e rastreabilidade das ocorrências de não conformidade.

O desenvolvimento considerou as características das bases operacionais existentes, as necessidades de acompanhamento dos resultados laboratoriais e as limitações da infraestrutura disponível.

Este documento consolida os recursos desenvolvidos, as dependências identificadas, as limitações operacionais e as perspectivas de continuidade e evolução do projeto.

## 2. Consolidação do desenvolvimento

| Componente | Desenvolvimento realizado |
|---|---|
| Integração de dados | Conexão com as bases microbiológicas de produtos e swabs |
| Power Query | Extração, tratamento estrutural e tipagem dos dados |
| Modelagem de dados | Estruturação das tabelas fato e dimensões auxiliares |
| Relacionamentos | Configuração de relacionamentos ativos e unidirecionais |
| Medidas DAX | Desenvolvimento de indicadores quantitativos e percentuais |
| Visualização | Desenvolvimento dos painéis gerais |
| Interatividade | Implementação de segmentações e tooltips |
| Navegação | Implementação de páginas de drillthrough |
| Rastreabilidade | Disponibilização dos registros de não conformidade e RA |
| Infraestrutura | Utilização de conexões locais e gateways |
| Publicação | Disponibilização do relatório no Power BI Service |
| Documentação | Consolidação técnica da arquitetura e das regras de negócio |

## 3. Entregáveis técnicos

### 3.1. Estrutura de dados

O projeto contempla duas fontes principais:

- Base de análises microbiológicas de produtos.
- Base de análises microbiológicas de swabs.

As fontes possuem estruturas distintas, exigindo processos específicos de extração e transformação.

| Consulta | Colunas | Etapas de transformação |
|---|---:|---:|
| Salmonella | 19 | 7 |
| Swabs | 18 | 3 |
| Total | 37 | 10 |

As quantidades apresentadas referem-se às duas consultas principais documentadas, não incluindo eventuais consultas auxiliares.

### 3.2. Modelo semântico

O modelo semântico é composto por:

- Duas tabelas fato.
- Três tabelas dimensionais auxiliares.
- Duas tabelas destinadas à organização das medidas DAX.
- Quatro relacionamentos ativos.
- Cardinalidade de um para muitos.
- Direção de filtragem unidirecional.

A dimensão Calendario é compartilhada entre as tabelas Salmonella e Swabs, permitindo a segmentação temporal dos registros conforme suas respectivas datas de referência.

### 3.3. Indicadores

Foram desenvolvidos indicadores relacionados a:

- Quantidade de registros conformes.
- Quantidade de registros não conformes.
- Total de registros classificados.
- Percentual de conformidade.
- Percentual de não conformidade.
- Quantidade de resultados de presença.
- Quantidade de resultados de ausência.
- Percentual de presença.
- Percentual de ausência.

As medidas foram organizadas conforme os contextos analíticos das tabelas Salmonella e Swabs.

### 3.4. Painéis analíticos

O relatório contempla cinco páginas analíticas.

| Página | Finalidade |
|---|---|
| Salmonella Geral UFO | Monitoramento microbiológico dos produtos |
| Swabs Geral UFO | Monitoramento microbiológico dos pontos de coleta |
| Drill Equipamentos | Detalhamento dos resultados por equipamento |
| Drill Pisos | Detalhamento dos resultados relacionados aos pisos |
| Drill Utensílios | Detalhamento dos resultados relacionados aos utensílios |

### 3.5. Recursos de interatividade

- Segmentações temporais.
- Segmentações por mercado.
- Segmentações por tipo de análise.
- Segmentações por linha de produção.
- Segmentações por grupo de coleta.
- Tooltips com informações contextualizadas.
- Navegação por drillthrough.
- Reutilização de medidas em diferentes contextos.
- Tabelas de rastreabilidade das não conformidades.

## 4. Arquitetura consolidada

```mermaid
flowchart TD
    A[Base Excel - Salmonella] --> C[Power Query]
    B[Base Excel - Swabs] --> C
    C --> D[Modelo semântico]
    E[Calendario] --> D
    F[Códigos] --> D
    G[Produtos Descrição] --> D
    D --> H[Medidas DAX]
    H --> I[Salmonella Geral UFO]
    H --> J[Swabs Geral UFO]
    J --> K[Drill Equipamentos]
    J --> L[Drill Pisos]
    J --> M[Drill Utensílios]
    K --> N[Rastreabilidade]
    L --> N
    M --> N
```

A arquitetura representa o fluxo lógico de processamento e disponibilização das informações.

A estrutura permite integrar os registros operacionais, aplicar as regras de cálculo e disponibilizar diferentes níveis de análise microbiológica.

## 5. Resultados do desenvolvimento

### 5.1. Centralização das informações

A solução permite consultar os resultados microbiológicos de produtos e swabs em um único relatório, reduzindo a necessidade de acesso individual às planilhas para acompanhamento dos indicadores contemplados pelo BI.

### 5.2. Padronização dos cálculos

A utilização de medidas DAX estabelece critérios de contabilização e cálculo percentual reutilizáveis.

A separação entre os contextos de conformidade e de presença ou ausência permite respeitar as diferentes características dos registros microbiológicos.

### 5.3. Processamento automatizado

As etapas de extração, transformação, carregamento e cálculo são executadas após o acionamento da atualização do modelo.

Essa estrutura reduz a necessidade de consolidação manual dos indicadores.

O acionamento das atualizações permanece manual na configuração atual.

### 5.4. Aprofundamento analítico

A utilização de segmentações, tooltips e páginas de drillthrough permite aprofundar a análise dos resultados conforme os diferentes contextos operacionais.

O relatório possibilita a comparação entre produtos, tipos de análise, linhas de produção, grupos e equipamentos.

### 5.5. Rastreabilidade

As páginas de detalhamento permitem consultar informações relacionadas às ocorrências de não conformidade, incluindo datas, equipamentos e números de RA, quando disponíveis.

A estrutura contribui para a localização dos registros operacionais e para o acompanhamento das ocorrências.

### 5.6. Identificação de oportunidades de melhoria

O desenvolvimento do projeto evidenciou dependências relacionadas à estrutura das bases, à padronização do preenchimento e à infraestrutura de atualização.

Esses elementos constituem oportunidades de evolução da governança e da qualidade dos dados.

## 6. Contribuições para a gestão da qualidade

| Área | Contribuição |
|---|---|
| Monitoramento microbiológico | Visualização consolidada dos resultados |
| Controle de qualidade | Acompanhamento dos indicadores de conformidade |
| Gestão de informações | Centralização da consulta aos indicadores |
| Rastreabilidade | Identificação das ocorrências e registros de RA |
| Análise operacional | Comparação entre produtos, linhas e grupos |
| Gestão de dados | Identificação de dependências e necessidades de padronização |
| Melhoria contínua | Disponibilização de informações para avaliação técnica |
| Continuidade operacional | Documentação da arquitetura e das dependências |

As contribuições apresentadas correspondem às capacidades funcionais da solução.

Não foram realizadas mensurações específicas de redução de custos, economia de tempo, produtividade ou redução de ocorrências microbiológicas.

## 7. Situação atual do projeto

### 7.1. Funcionalidades implementadas

| Funcionalidade | Situação |
|---|---|
| Conexão com as bases Excel | Implementada |
| Tratamento estrutural das consultas | Implementado |
| Tipagem dos dados | Implementada |
| Modelagem de dados | Implementada |
| Relacionamentos | Implementados |
| Indicadores DAX | Implementados |
| Painéis gerais | Implementados |
| Segmentações | Implementadas |
| Tooltips | Implementados |
| Drillthrough | Implementado |
| Tabelas de rastreabilidade | Implementadas |
| Publicação no Power BI Service | Implementada |
| Atualização manual | Implementada |

### 7.2. Funcionalidades previstas

| Funcionalidade | Situação |
|---|---|
| Migração das bases para o Google Drive | Prevista para janeiro de 2027 |
| Conexão com fontes em nuvem | Dependente da migração |
| Atualização automática | Prevista após a migração |
| Revisão das dependências dos gateways | Pendente de avaliação |
| Validação pós-migração | Pendente de execução |

### 7.3. Melhorias propostas

| Funcionalidade | Situação |
|---|---|
| Monitoramento automatizado de falhas | Proposta |
| Geração automatizada de logs | Proposta |
| Notificações de inconsistências | Proposta |
| Validação preventiva das bases | Proposta |
| Identificação de duplicidades | Proposta |
| Monitoramento de registros incompletos | Proposta |
| Análise de tendências temporais | Proposta |
| Consolidação histórica entre anos | Proposta |
| Indicadores de qualidade dos dados | Proposta |
| Análise de reincidência por equipamento | Proposta |

## 8. Limitações operacionais

### 8.1. Infraestrutura de armazenamento

As fontes de dados encontram-se armazenadas em arquivos Excel em unidade de rede.

Essa configuração estabelece dependências relacionadas a:

- Disponibilidade dos arquivos.
- Permissões de acesso.
- Caminhos de armazenamento.
- Disponibilidade da rede.
- Integridade dos arquivos.
- Infraestrutura de gateway.

### 8.2. Atualização das informações

As atualizações são realizadas manualmente.

A ausência de atualização pode ocasionar a apresentação de indicadores que não correspondem aos registros mais recentes das fontes.

O relatório não opera com conexão em tempo real.

### 8.3. Estrutura das bases

A consulta Salmonella possui dependência da posição dos cabeçalhos e da organização física da planilha.

A consulta Swabs depende da existência e da manutenção da tabela estruturada DADOSGERAL.

Alterações não controladas podem comprometer a execução das consultas.

### 8.4. Qualidade dos registros

As consultas principais não possuem mecanismos específicos de validação preventiva de todas as informações operacionais.

A confiabilidade dos indicadores depende de:

- Preenchimento adequado.
- Padronização das classificações.
- Consistência dos resultados.
- Ausência de duplicidades indevidas.
- Integridade dos campos de rastreabilidade.
- Representatividade das análises registradas.

### 8.5. Granularidade dos indicadores

As medidas quantitativas utilizam a função COUNTROWS.

Consequentemente, os indicadores representam a quantidade de registros que atendem aos critérios de cálculo, não necessariamente a quantidade de amostras físicas únicas.

### 8.6. Ausência de dados

Os indicadores podem apresentar valores zerados em contextos sem registros disponíveis.

Essa condição não comprova automaticamente a ausência de ocorrências microbiológicas.

### 8.7. Limites de atuação

O BI constitui uma ferramenta de monitoramento e análise.

A solução não substitui:

- Avaliações laboratoriais.
- Critérios microbiológicos oficiais.
- Procedimentos de investigação.
- Tratamento das não conformidades.
- Abertura e encerramento de RA.
- Decisões de liberação ou retenção de produtos.
- Avaliações de segurança dos alimentos.

## 9. Matriz consolidada de riscos

| ID | Risco | Impacto potencial | Prioridade proposta |
|---|---|---|---|
| R-01 | Classificação microbiológica incorreta | Interpretação incorreta dos indicadores | Crítica |
| R-02 | Associação incorreta entre análise e resultado | Distorção dos resultados microbiológicos | Crítica |
| R-03 | Registros incompletos | Indicadores não representativos | Alta |
| R-04 | Duplicidade indevida | Distorção quantitativa | Alta |
| R-05 | Falha de atualização | Informações desatualizadas | Alta |
| R-06 | Indisponibilidade do gateway | Interrupção das atualizações | Alta |
| R-07 | Alteração dos caminhos das fontes | Falha de conexão | Alta |
| R-08 | Alteração dos cabeçalhos | Falha nas consultas | Alta |
| R-09 | Alteração dos tipos de dados | Erros de conversão | Alta |
| R-10 | Alteração dos relacionamentos | Comprometimento da filtragem | Alta |
| R-11 | Registros fora da tabela DADOSGERAL | Ausência de informações no modelo | Alta |
| R-12 | Ausência de RA quando aplicável | Comprometimento da rastreabilidade | Alta |
| R-13 | Transição anual sem revisão das fontes | Interrupção ou perda de continuidade histórica | Alta |
| R-14 | Divergência na identificação dos equipamentos | Fragmentação dos resultados | Média |
| R-15 | Ausência de controle de alterações | Dificuldade de manutenção e investigação | Alta |

A classificação apresentada constitui uma proposta de priorização técnica dos riscos relacionados ao BI.

Não substitui a matriz oficial de riscos microbiológicos, operacionais ou de segurança dos alimentos da organização.

## 10. Pendências para continuidade

### P-001 — Migração das bases para o Google Drive

**Previsão:** janeiro de 2027.

**Objetivo:** transferir as fontes de dados para uma infraestrutura em nuvem.

**Dependências:**

- Disponibilidade de acesso ao Google Drive.
- Definição das permissões.
- Preservação das bases históricas.
- Validação da estrutura dos arquivos.

### P-002 — Revisão das conexões no Power Query

**Objetivo:** substituir as conexões locais pelas novas fontes.

**Dependência:** conclusão da migração das bases.

### P-003 — Revisão da transição anual

**Objetivo:** garantir a continuidade do monitoramento após a mudança do ano de referência.

**Atividades:**

- Preservar os registros de 2026.
- Avaliar a inclusão dos registros de 2027.
- Revisar os caminhos e nomes das fontes.
- Conferir a cobertura da dimensão Calendario.
- Definir a estratégia de consolidação histórica.

### P-004 — Validação do modelo semântico

**Objetivo:** garantir a compatibilidade das novas fontes com o modelo existente.

**Atividades:**

- Conferir as tabelas.
- Validar os relacionamentos.
- Revisar os tipos de dados.
- Conferir as medidas DAX.
- Comparar os indicadores.

### P-005 — Configuração das credenciais

**Objetivo:** estabelecer as conexões necessárias no Power BI Service.

**Dependência:** disponibilidade das novas fontes e das permissões de acesso.

### P-006 — Configuração das atualizações automáticas

**Objetivo:** reduzir a dependência de intervenção manual.

**Dependências:**

- Conexões configuradas.
- Credenciais válidas.
- Compatibilidade da infraestrutura.
- Disponibilidade dos recursos da licença utilizada.

### P-007 — Revisão dos gateways

**Objetivo:** identificar quais dependências locais permanecerão após a migração.

A desativação de conexões ou gateways deverá ocorrer somente após a confirmação da estabilidade da nova infraestrutura e da inexistência de outras dependências.

### P-008 — Validação das visualizações

**Objetivo:** preservar o funcionamento dos painéis e recursos interativos.

**Atividades:**

- Conferir os cartões.
- Validar as segmentações.
- Testar os tooltips.
- Testar os drillthroughs.
- Conferir as tabelas de rastreabilidade.

### P-009 — Definição de responsáveis

**Objetivo:** estabelecer responsabilidades relacionadas à manutenção das bases, conexões, modelo semântico e monitoramento das atualizações.

### P-010 — Atualização da documentação

**Objetivo:** registrar a arquitetura definitiva após a migração e as alterações realizadas no modelo.

## 11. Plano de continuidade

| Ordem | Atividade | Prioridade proposta | Previsão |
|---:|---|---|---|
| 1 | Realizar cópia de segurança das bases e do relatório | Alta | Antes da migração |
| 2 | Registrar os indicadores de referência | Alta | Antes da migração |
| 3 | Transferir as bases para o Google Drive | Alta | Janeiro de 2027 |
| 4 | Preservar e validar os registros históricos | Alta | Durante a migração |
| 5 | Adequar as consultas do Power Query | Alta | Após a transferência |
| 6 | Validar o modelo semântico | Alta | Após a adequação |
| 7 | Validar as visualizações | Alta | Após a adequação |
| 8 | Configurar as credenciais no Service | Alta | Após a validação |
| 9 | Configurar e testar as atualizações automáticas | Alta | Após as conexões |
| 10 | Acompanhar a estabilidade das atualizações | Alta | Após a implantação |
| 11 | Revisar as dependências dos gateways | Média | Após a estabilização |
| 12 | Atualizar a documentação técnica | Alta | Após a validação |
| 13 | Avaliar controles preventivos de qualidade dos dados | Alta | Etapa futura |
| 14 | Avaliar mecanismos de monitoramento e notificações | Média | Etapa futura |
| 15 | Desenvolver novos indicadores analíticos | Média | Etapa futura |

As prioridades e a sequência constituem uma proposta técnica de continuidade.

Os prazos específicos e responsáveis deverão ser definidos conforme a disponibilidade de recursos e as necessidades operacionais da organização.

## 12. Arquitetura futura proposta

```mermaid
flowchart TD
    A[Google Drive] --> B[Google Planilhas]
    B --> C[Conexões em nuvem]
    C --> D[Power Query]
    D --> E[Modelo semântico]
    E --> F[Medidas DAX]
    F --> G[Power BI Service]
    G --> H[Relatórios]
    G -.-> I[Monitoramento das atualizações]
    B -.-> J[Validação preventiva das bases]
    I -.-> K[Logs e notificações]
    J -.-> K
```

A arquitetura futura contempla a possibilidade de integração com fontes em nuvem, atualização agendada e desenvolvimento de mecanismos de monitoramento preventivo.

Os elementos representados como propostas de monitoramento, validação e notificação ainda não estão implementados.

## 13. Recomendações para manutenção

### 13.1. Manutenção das fontes

- Preservar os nomes das colunas.
- Preservar os campos utilizados nos relacionamentos.
- Manter a padronização das classificações.
- Evitar alterações estruturais sem avaliação prévia.
- Garantir a inclusão dos registros na estrutura correta.
- Preservar os registros históricos.
- Corrigir inconsistências preferencialmente na fonte de dados.
- Manter o controle de versões e alterações.

### 13.2. Manutenção do Power Query

- Revisar as conexões após alterações nas fontes.
- Validar a execução das etapas.
- Conferir os tipos de dados.
- Identificar erros de conversão.
- Avaliar a necessidade de atualização das consultas.
- Preservar as referências utilizadas pelo modelo.

### 13.3. Manutenção do modelo semântico

- Preservar os relacionamentos.
- Garantir a unicidade das dimensões.
- Revisar a cobertura temporal.
- Avaliar alterações nas medidas DAX.
- Conferir os contextos de filtragem.
- Validar os indicadores após modificações.

### 13.4. Manutenção das visualizações

- Preservar a padronização das classificações.
- Validar os cartões e gráficos.
- Conferir os filtros.
- Testar os tooltips.
- Testar as páginas de drillthrough.
- Preservar as informações de rastreabilidade.
- Evitar alterações que comprometam a interpretação dos indicadores.

### 13.5. Manutenção da infraestrutura

- Acompanhar o histórico de atualização.
- Verificar a validade das credenciais.
- Garantir a disponibilidade das fontes.
- Monitorar as conexões configuradas.
- Registrar falhas e respectivas soluções.
- Revisar as permissões periodicamente.

## 14. Checklist de continuidade operacional

### Fontes de dados

- [ ] Arquivos disponíveis.
- [ ] Permissões de acesso válidas.
- [ ] Estrutura das bases preservada.
- [ ] Registros históricos disponíveis.
- [ ] Campos essenciais preenchidos.
- [ ] Classificações padronizadas.
- [ ] Registros inseridos nas estruturas corretas.

### Power Query

- [ ] Conexões funcionando.
- [ ] Consultas executadas sem erros.
- [ ] Cabeçalhos identificados corretamente.
- [ ] Tipos de dados compatíveis.
- [ ] Quantidade de registros conferida.

### Modelo semântico

- [ ] Relacionamentos ativos.
- [ ] Cardinalidades preservadas.
- [ ] Dimensão temporal atualizada.
- [ ] Integridade referencial conferida.
- [ ] Medidas DAX funcionando.
- [ ] Indicadores validados.

### Visualizações

- [ ] Painel Salmonella Geral UFO validado.
- [ ] Painel Swabs Geral UFO validado.
- [ ] Drill Equipamentos validado.
- [ ] Drill Pisos validado.
- [ ] Drill Utensílios validado.
- [ ] Segmentações funcionando.
- [ ] Tooltips funcionando.
- [ ] Registros de rastreabilidade disponíveis.

### Infraestrutura

- [ ] Conexões configuradas.
- [ ] Credenciais válidas.
- [ ] Atualização manual concluída.
- [ ] Atualização automática configurada após a migração.
- [ ] Execuções automáticas validadas.
- [ ] Dependências dos gateways revisadas.
- [ ] Responsáveis pela manutenção definidos.

### Documentação

- [ ] Alterações registradas.
- [ ] Arquitetura atualizada.
- [ ] Regras de negócio revisadas.
- [ ] Pendências acompanhadas.
- [ ] Evidências de validação registradas.
- [ ] Versão funcional do relatório preservada.

## 15. Controle de alterações

Recomenda-se manter um histórico das alterações realizadas no projeto.

| Campo | Finalidade |
|---|---|
| Data | Identificação do momento da alteração |
| Versão | Identificação da versão do projeto |
| Componente | Consulta, medida, relacionamento ou visualização alterada |
| Descrição | Detalhamento da alteração |
| Justificativa | Motivo da modificação |
| Responsável | Identificação do responsável |
| Impacto | Avaliação das dependências afetadas |
| Validação | Registro dos testes realizados |
| Status | Situação da alteração |

O controle de alterações contribui para a rastreabilidade técnica, a investigação de falhas e a continuidade do desenvolvimento.

Esse controle constitui uma recomendação de governança e deverá ser formalizado conforme os procedimentos da organização.

## 16. Estrutura da documentação técnica

A documentação foi organizada em nove arquivos, contemplando os diferentes componentes do projeto.

```text
bi-monitoramento-ufo/
├── README.md
├── 01-contextualizacao.md
├── 02-modelagem-de-dados.md
├── 03-power-query.md
├── 04-medidas-dax.md
├── 05-regras-de-negocio.md
├── 06-automacao-e-monitoramento.md
├── 07-visualizacao-e-navegacao.md
├── 08-consolidacao.md
├── imagens/
└── demonstracoes/
```

| Documento | Conteúdo |
|---|---|
| README | Apresentação geral do projeto |
| Contextualização | Problemática, objetivos e escopo |
| Modelagem de dados | Estrutura do modelo e relacionamentos |
| Power Query | Consultas, códigos M e transformações |
| Medidas DAX | Indicadores e lógica de cálculo |
| Regras de negócio | Critérios de classificação e interpretação |
| Automação e monitoramento | Infraestrutura, atualização e evolução |
| Visualização e navegação | Painéis, interatividade e rastreabilidade |
| Consolidação | Entregáveis, riscos, pendências e continuidade |

Os diretórios de imagens e demonstrações constituem uma estrutura complementar sugerida para organização das evidências do projeto.

## 17. Confidencialidade e segurança da informação

A documentação técnica possui finalidade de registro, manutenção e apresentação das soluções desenvolvidas.

A disponibilização pública do projeto deverá respeitar os requisitos de confidencialidade e segurança da informação da organização.

Não deverão ser disponibilizados publicamente, sem autorização:

- Bases de dados operacionais originais.
- Resultados microbiológicos reais.
- Credenciais de acesso.
- Caminhos internos de armazenamento.
- Identificadores de registros laboratoriais.
- Números de RA.
- Informações comerciais confidenciais.
- Arquivos PBIX contendo dados industriais.
- Evidências visuais que permitam identificar informações restritas.

As demonstrações públicas poderão utilizar dados fictícios ou anonimizados, preservando a lógica técnica do desenvolvimento.

## 18. Considerações sobre a entrega

A entrega do projeto contempla a documentação dos componentes desenvolvidos, das regras de cálculo, das dependências estruturais e das recomendações de continuidade.

A documentação permite compreender a arquitetura existente e identificar os pontos que deverão ser avaliados durante futuras manutenções.

Entretanto, a documentação não substitui o acesso autorizado ao modelo semântico, às fontes de dados e às configurações do Power BI Service.

A validação integral do funcionamento deverá ser realizada no ambiente operacional.

As expressões DAX reconstruídas a partir dos padrões de desenvolvimento deverão ser conferidas com as medidas existentes no modelo original antes de eventual substituição.

## 19. Conclusão técnica

O desenvolvimento do BI de Monitoramento Microbiológico UFO estabeleceu uma estrutura centralizada de análise dos resultados laboratoriais de produtos e swabs.

A solução integra recursos de tratamento de dados, modelagem dimensional, indicadores DAX, visualizações interativas e rastreabilidade das ocorrências de não conformidade.

A arquitetura desenvolvida permite transformar os registros operacionais em informações analíticas, facilitando o acompanhamento dos indicadores e a identificação de necessidades de melhoria.

As limitações identificadas estão relacionadas principalmente à infraestrutura de armazenamento, à atualização manual, à estrutura das bases e à qualidade dos registros operacionais.

A migração prevista para janeiro de 2027 representa uma etapa importante para a evolução do projeto, possibilitando a redução das dependências locais e a configuração de atualizações automáticas.

A continuidade do desenvolvimento deverá considerar a implementação de controles preventivos, mecanismos de monitoramento e práticas de governança dos dados.

A confiabilidade dos indicadores não depende exclusivamente da tecnologia utilizada, mas da integração entre qualidade das fontes, consistência das regras de negócio, disponibilidade da infraestrutura e manutenção adequada do modelo semântico.

O projeto estabelece uma base técnica para a evolução do monitoramento microbiológico e para o aprimoramento contínuo da gestão das informações de qualidade industrial.

## 20. Autoria

**Anne Caroline Marquez Bragante**

Desenvolvimento de Business Intelligence aplicado à gestão da qualidade industrial.

Áreas de atuação no projeto:

- Integração e tratamento de dados.
- Desenvolvimento em Power Query.
- Modelagem de dados.
- Desenvolvimento de medidas DAX.
- Construção de dashboards.
- Monitoramento de indicadores microbiológicos.
- Rastreabilidade das informações.
- Análise de riscos e dependências.
- Planejamento de automatizações.
- Documentação técnica.

**Referência da documentação:** dezembro de 2026.
