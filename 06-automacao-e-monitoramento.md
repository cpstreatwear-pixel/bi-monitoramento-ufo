# 06 — Automação e Monitoramento

## 1. Visão geral

A infraestrutura do BI de Monitoramento Microbiológico UFO foi desenvolvida considerando as condições de armazenamento, acesso e disponibilização das bases de dados operacionais existentes.

Atualmente, o projeto utiliza arquivos Microsoft Excel armazenados em unidade de rede, com integração ao Power BI por meio do Power Query e utilização de recursos de gateway para atualização no Power BI Service.

O projeto encontra-se em uma etapa de transição de infraestrutura, com previsão de migração das fontes de dados para o Google Drive em janeiro de 2027.

A evolução da arquitetura deverá contemplar a automatização das atualizações, a redução da dependência da infraestrutura local e a implementação de mecanismos preventivos de monitoramento.

## 2. Infraestrutura atual

| Componente | Configuração atual |
|---|---|
| Fontes de dados | Microsoft Excel |
| Armazenamento | Unidade de rede |
| Extração e transformação | Power Query |
| Linguagem de transformação | M |
| Modo de armazenamento | Importação |
| Modelo semântico | Power BI |
| Publicação | Power BI Service |
| Infraestrutura de conexão | On-premises Data Gateway |
| Modalidades utilizadas | Standard e Personal Mode |
| Atualização | Manual |
| Monitoramento automatizado | Não implementado |
| Migração para nuvem | Prevista para janeiro de 2027 |

## 3. Arquitetura atual de atualização

```mermaid
flowchart TD
    A[Base Excel - Salmonella] --> C[Unidade de rede]
    B[Base Excel - Swabs] --> C
    C --> D[Infraestrutura de Gateway]
    D --> E[Power Query]
    E --> F[Modelo semântico]
    F --> G[Medidas DAX]
    G --> H[Power BI Service]
    H --> I[Relatórios e indicadores]
```

A arquitetura representa o fluxo lógico de atualização dos dados no Power BI Service.

A disponibilidade das informações depende da comunicação entre as fontes de dados, a infraestrutura de gateway e o modelo semântico publicado.

## 4. On-premises Data Gateway

O On-premises Data Gateway permite a comunicação entre as fontes de dados armazenadas na infraestrutura local e os serviços em nuvem da Microsoft.

O projeto utiliza recursos das modalidades Standard e Personal Mode.

### 4.1. Gateway Standard

Modalidade destinada à integração de fontes locais com serviços em nuvem, permitindo o gerenciamento compartilhado das conexões e permissões.

Entre suas características estão:

- Gerenciamento centralizado das conexões.
- Possibilidade de compartilhamento das fontes configuradas.
- Administração das permissões de acesso.
- Suporte à atualização de modelos semânticos.
- Dependência da disponibilidade da infraestrutura em que está instalado.

### 4.2. Gateway Personal Mode

Modalidade destinada à utilização individual no Power BI, permitindo a atualização de modelos semânticos conectados a fontes locais.

Entre suas características estão:

- Configuração vinculada ao usuário.
- Utilização direcionada ao Power BI.
- Dependência da disponibilidade do equipamento em que está instalado.
- Dependência das credenciais e permissões configuradas.

### 4.3. Dependências dos gateways

O funcionamento da infraestrutura está condicionado aos seguintes fatores:

- Disponibilidade do equipamento responsável pela execução do gateway.
- Disponibilidade da rede.
- Funcionamento do serviço de gateway.
- Permissões de acesso aos arquivos.
- Validade das credenciais.
- Compatibilidade entre os caminhos configurados e as fontes de dados.
- Disponibilidade dos serviços em nuvem.

A utilização das duas modalidades foi identificada na infraestrutura atual. A vinculação individual de cada conexão ao respectivo gateway deverá ser conferida nas configurações do modelo semântico.

## 5. Processo atual de atualização

As atualizações do modelo semântico são realizadas manualmente.

O processo depende da disponibilidade das fontes de dados e da infraestrutura necessária para estabelecer a conexão.

### 5.1. Fluxo de atualização

```mermaid
flowchart TD
    A[Preenchimento das bases operacionais] --> B[Salvamento dos arquivos]
    B --> C[Solicitação manual de atualização]
    C --> D{Fontes e gateway disponíveis?}
    D -->|Sim| E[Execução das consultas Power Query]
    D -->|Não| F[Falha de atualização]
    E --> G{Processamento concluído?}
    G -->|Sim| H[Atualização do modelo semântico]
    G -->|Não| F
    H --> I[Disponibilização dos indicadores atualizados]
    F --> J[Investigação e correção da falha]
    J --> C
```

### 5.2. Limitações da atualização manual

- Dependência de intervenção humana.
- Possibilidade de atraso na disponibilização das informações.
- Ausência de periodicidade automatizada.
- Necessidade de acompanhamento do status das atualizações.
- Dependência da disponibilidade dos recursos locais.
- Possibilidade de utilização de indicadores desatualizados.
- Necessidade de investigação manual das falhas.

A publicação do relatório no Power BI Service não representa uma conexão em tempo real com os arquivos de origem.

## 6. Automatizações existentes

Embora a atualização do modelo seja realizada manualmente, o projeto possui etapas automatizadas de processamento das informações.

| Processo | Situação |
|---|---|
| Extração dos registros após solicitação de atualização | Implementado |
| Transformações do Power Query | Implementado |
| Tipagem dos dados | Implementado |
| Processamento do modelo semântico | Implementado |
| Cálculo dos indicadores DAX | Implementado |
| Contextualização dos indicadores por filtros | Implementado |
| Atualização das visualizações após processamento | Implementado |
| Agendamento automático de atualização | Não implementado |
| Monitoramento automatizado de falhas | Não implementado |
| Validação preventiva das bases | Não implementado |
| Notificação personalizada de inconsistências | Não implementado |

A automatização existente concentra-se no processamento e na disponibilização das informações após a execução da atualização.

A automatização do acionamento das atualizações e do monitoramento preventivo constitui uma etapa futura de desenvolvimento.

## 7. Monitoramento das atualizações

### 7.1. Histórico de atualização

O histórico de atualização do modelo semântico no Power BI Service constitui um recurso para acompanhamento das execuções realizadas.

Recomenda-se verificar:

- Data e horário da atualização.
- Status da execução.
- Duração do processamento.
- Mensagens de erro.
- Informações disponíveis sobre a origem da falha.
- Data da última atualização concluída com sucesso.

### 7.2. Classificação das falhas

As falhas de atualização podem ser organizadas conforme sua origem.

| Categoria | Possíveis causas |
|---|---|
| Conectividade | Indisponibilidade da rede ou comunicação com a fonte |
| Gateway | Serviço indisponível ou configuração incompatível |
| Credenciais | Autenticação inválida ou alteração de permissões |
| Fonte de dados | Arquivo movido, excluído ou renomeado |
| Estrutura | Alteração de cabeçalhos, colunas ou tabelas |
| Tipagem | Valores incompatíveis com os tipos definidos |
| Processamento | Falhas durante a execução das consultas |
| Modelo semântico | Inconsistências nos relacionamentos ou restrições do modelo |

Essa classificação possui finalidade preventiva e não representa um histórico de falhas efetivamente registradas no projeto.

## 8. Monitoramento da qualidade dos dados

O monitoramento da atualização deve ser diferenciado do monitoramento da qualidade dos dados.

Uma atualização pode ser concluída com sucesso mesmo quando as fontes apresentam registros incompletos, duplicados ou incorretamente classificados.

### 8.1. Monitoramento técnico

Destinado à verificação do funcionamento da infraestrutura.

Principais elementos:

- Disponibilidade das fontes.
- Funcionamento dos gateways.
- Validade das credenciais.
- Execução das consultas.
- Status das atualizações.
- Disponibilidade do modelo semântico.

### 8.2. Monitoramento estrutural

Destinado à verificação da compatibilidade das fontes com o modelo.

Principais elementos:

- Nomes das colunas.
- Existência das tabelas e planilhas.
- Tipos de dados.
- Posição dos cabeçalhos.
- Integridade dos relacionamentos.
- Cobertura da dimensão temporal.

### 8.3. Monitoramento operacional

Destinado à avaliação da qualidade das informações registradas.

Principais elementos:

- Registros incompletos.
- Classificações inválidas.
- Duplicidades indevidas.
- Resultados sem preenchimento.
- Inconsistências entre tipo de análise e resultado.
- Ausência de informações de rastreabilidade.
- Não conformidades sem identificação de RA, quando aplicável.
- Registros não contemplados pelos indicadores.
- Representatividade das análises realizadas.

O monitoramento automatizado desses elementos ainda não está implementado nas consultas principais apresentadas.

## 9. Riscos associados à infraestrutura atual

| Risco | Impacto potencial | Controle recomendado |
|---|---|---|
| Gateway indisponível | Falha de atualização | Verificação do serviço |
| Equipamento desligado | Interrupção da comunicação | Garantia de disponibilidade da infraestrutura |
| Alteração de credenciais | Falha de autenticação | Revisão das conexões |
| Remoção de permissões | Impossibilidade de acesso às fontes | Gestão dos acessos |
| Arquivo renomeado | Falha de localização | Controle de alterações |
| Alteração do caminho de rede | Falha de conexão | Parametrização das fontes |
| Alteração dos cabeçalhos | Erro no Power Query | Padronização estrutural |
| Ausência de atualização manual | Indicadores desatualizados | Definição de rotina de atualização |
| Registros incompletos | Indicadores não representativos | Validação das bases |
| Duplicidade de registros | Distorção quantitativa | Monitoramento de duplicidades |
| Transição anual das bases | Interrupção da atualização ou perda de continuidade histórica | Planejamento da transição |

## 10. Procedimento recomendado para investigação de falhas

Em caso de falha de atualização, recomenda-se seguir uma sequência de verificação.

### Etapa 1 — Identificação da ocorrência

- Consultar o histórico de atualização.
- Identificar a mensagem de erro.
- Registrar a data e o horário.
- Identificar a última atualização concluída com sucesso.

### Etapa 2 — Verificação da infraestrutura

- Conferir a disponibilidade do gateway configurado.
- Verificar a comunicação com a unidade de rede.
- Conferir as permissões de acesso.
- Verificar as credenciais utilizadas.

### Etapa 3 — Verificação das fontes

- Confirmar a existência dos arquivos.
- Conferir os caminhos configurados.
- Verificar os nomes das planilhas e tabelas.
- Identificar alterações recentes nas bases.

### Etapa 4 — Verificação do Power Query

- Identificar a consulta que apresenta erro.
- Localizar a etapa responsável pela falha.
- Verificar os cabeçalhos e tipos de dados.
- Identificar registros incompatíveis com as transformações.

### Etapa 5 — Verificação do modelo semântico

- Conferir os relacionamentos.
- Verificar a unicidade das dimensões.
- Identificar inconsistências nos campos relacionados.
- Avaliar a integridade dos indicadores.

### Etapa 6 — Correção e validação

- Corrigir a causa identificada.
- Executar uma nova atualização.
- Conferir o status do processamento.
- Validar os indicadores.
- Registrar a ocorrência e a solução aplicada.

## 11. Migração para o Google Drive

### 11.1. Planejamento

A migração das bases de dados para o Google Drive está prevista para janeiro de 2027.

A proposta consiste em transferir as fontes atualmente armazenadas em unidade de rede para uma infraestrutura em nuvem, avaliando a utilização do Google Planilhas como fonte de dados para o Power BI.

A migração deverá preservar a continuidade operacional das bases e a compatibilidade com o modelo semântico existente.

### 11.2. Objetivos

- Reduzir a dependência dos arquivos armazenados em unidade de rede.
- Reduzir a dependência da infraestrutura local de gateway.
- Facilitar o gerenciamento das fontes de dados.
- Possibilitar atualizações automáticas.
- Melhorar a disponibilidade das informações.
- Facilitar a continuidade e a manutenção do projeto.
- Estabelecer condições para futuras automatizações.

### 11.3. Arquitetura prevista

```mermaid
flowchart TD
    A[Base Salmonella] --> C[Google Drive]
    B[Base Swabs] --> C
    C --> D[Google Planilhas]
    D --> E[Conexão em nuvem]
    E --> F[Power Query]
    F --> G[Modelo semântico]
    G --> H[Power BI Service]
    H --> I[Relatórios atualizados]
    H -.-> J[Monitoramento das atualizações]
    D -.-> K[Validação preventiva dos dados]
    J -.-> L[Notificações de ocorrências]
    K -.-> L
```

A arquitetura representa uma proposta de evolução.

Os recursos de monitoramento, validação e notificação apresentados não estão implementados na versão atual.

A redução ou eliminação da dependência dos gateways locais dependerá da configuração efetiva das conexões em nuvem e da existência de outras fontes locais utilizadas pelo modelo.

## 12. Plano de migração

### Fase 1 — Preparação

- Identificar todas as fontes utilizadas pelo modelo.
- Realizar cópia de segurança dos arquivos.
- Preservar uma versão funcional do relatório.
- Registrar os indicadores de referência.
- Identificar os responsáveis pela manutenção das bases.
- Definir as permissões de acesso necessárias.

### Fase 2 — Transferência das bases

- Transferir os arquivos para o Google Drive.
- Avaliar a conversão para Google Planilhas.
- Preservar a estrutura dos campos.
- Conferir os registros históricos.
- Validar a integridade das informações transferidas.

### Fase 3 — Adequação do Power Query

- Configurar as novas conexões.
- Substituir as etapas de acesso aos arquivos locais.
- Revisar as etapas de navegação.
- Adequar a promoção dos cabeçalhos.
- Revisar a tipagem dos dados.
- Preservar a nomenclatura das tabelas e colunas utilizadas no modelo.

A consulta Swabs deverá receber atenção específica, pois atualmente utiliza uma tabela estruturada do Excel denominada DADOSGERAL. A conexão com o Google Planilhas poderá exigir uma nova forma de seleção dos registros.

### Fase 4 — Validação do modelo

- Comparar a quantidade de registros.
- Validar os relacionamentos.
- Conferir as medidas DAX.
- Comparar os indicadores quantitativos e percentuais.
- Validar os filtros.
- Testar os tooltips.
- Testar as páginas de drillthrough.
- Conferir os registros de rastreabilidade.

### Fase 5 — Configuração do Power BI Service

- Publicar a versão validada do modelo.
- Configurar as credenciais das fontes.
- Verificar as conexões em nuvem.
- Executar uma atualização manual de teste.
- Configurar o agendamento de atualização.
- Validar as execuções automáticas.

A frequência das atualizações deverá ser definida considerando as necessidades operacionais e os limites da licença e da capacidade utilizadas.

### Fase 6 — Estabilização

- Acompanhar as primeiras atualizações automáticas.
- Identificar eventuais falhas.
- Validar a continuidade dos registros.
- Documentar a nova infraestrutura.
- Revisar as dependências dos gateways.
- Descontinuar conexões locais somente após confirmação da estabilidade da nova arquitetura.

## 13. Automatização das atualizações

Após a migração, recomenda-se configurar o agendamento de atualização do modelo semântico no Power BI Service.

O processo deverá considerar:

- Periodicidade de preenchimento das bases.
- Horários de disponibilização dos resultados laboratoriais.
- Necessidades de acompanhamento dos indicadores.
- Disponibilidade das fontes.
- Validade das credenciais.
- Limites de atualização da licença utilizada.
- Responsáveis pelo acompanhamento das falhas.

A atualização agendada não caracteriza uma conexão em tempo real.

Os indicadores continuarão representando os dados disponíveis na última atualização concluída com sucesso.

## 14. Monitoramento preventivo proposto

A evolução do projeto deverá considerar a implementação de mecanismos capazes de identificar inconsistências antes que comprometam os indicadores.

### 14.1. Validação estrutural

- Verificação da existência das colunas esperadas.
- Identificação de alterações nos cabeçalhos.
- Verificação dos tipos de dados.
- Identificação de campos incompatíveis.
- Conferência da estrutura das fontes.

### 14.2. Validação de preenchimento

- Identificação de registros sem data.
- Identificação de registros sem resultado.
- Identificação de registros sem classificação.
- Identificação de registros sem produto ou ponto de coleta.
- Identificação de registros sem informações essenciais de rastreabilidade.

### 14.3. Validação de consistência

- Identificação de classificações inválidas.
- Identificação de duplicidades indevidas.
- Identificação de divergências entre tipo de análise e resultado.
- Verificação da compatibilidade entre resultado do laudo e classificação de conformidade, conforme os critérios técnicos aplicáveis.
- Identificação de não conformidades sem RA, quando aplicável.

### 14.4. Validação de representatividade

- Comparação entre análises previstas e registradas, quando houver uma fonte de planejamento disponível.
- Identificação de períodos sem registros.
- Monitoramento de variações atípicas na quantidade de análises.
- Identificação de registros excluídos dos indicadores por ausência de classificação.
- Acompanhamento da disponibilidade dos resultados laboratoriais.

A implementação desses controles dependerá da definição das regras de validação e da disponibilidade das informações necessárias.

## 15. Ferramentas para evolução das automatizações

| Ferramenta | Possibilidade de aplicação |
|---|---|
| Power BI Service | Agendamento e histórico de atualização |
| Power Query | Validação estrutural e identificação de inconsistências |
| DAX | Indicadores de qualidade e integridade dos dados |
| Google Apps Script | Validação das planilhas, geração de logs e notificações |
| Power Automate | Integração de fluxos e notificações |
| Power BI REST API | Consulta programática de informações sobre atualizações |
| Python | Desenvolvimento de rotinas de validação e monitoramento |

As ferramentas apresentadas representam possibilidades de desenvolvimento futuro.

A seleção deverá considerar:

- Disponibilidade de licenças.
- Permissões de acesso.
- Infraestrutura disponível.
- Políticas de segurança da informação.
- Compatibilidade com os sistemas utilizados.
- Responsabilidade pela manutenção das automatizações.

A utilização de serviços, APIs e conectores deverá ser previamente avaliada e autorizada conforme os requisitos da organização.

## 16. Proposta de registro de ocorrências

Recomenda-se a implementação de um registro de monitoramento das atualizações e inconsistências identificadas.

| Campo | Finalidade |
|---|---|
| ID da ocorrência | Identificação do registro |
| Data e horário | Momento da identificação |
| Modelo semântico | Identificação do BI afetado |
| Fonte de dados | Identificação da origem |
| Consulta | Identificação da consulta afetada |
| Categoria | Classificação da ocorrência |
| Descrição | Detalhamento do problema |
| Mensagem de erro | Registro técnico da falha |
| Criticidade | Avaliação do impacto |
| Status | Acompanhamento da resolução |
| Responsável | Identificação do responsável pelo tratamento |
| Ação executada | Registro da correção |
| Data de resolução | Encerramento da ocorrência |
| Evidência de validação | Confirmação da correção |

Esse registro poderá ser utilizado para análise de recorrências, identificação de causas frequentes e acompanhamento da estabilidade da infraestrutura.

O log apresentado constitui uma proposta e não um recurso atualmente implementado no BI UFO.

## 17. Indicadores de monitoramento propostos

| Indicador | Finalidade |
|---|---|
| Última atualização bem-sucedida | Identificar a atualidade dos dados |
| Quantidade de atualizações realizadas | Acompanhar a execução das rotinas |
| Quantidade de atualizações com falha | Monitorar a estabilidade |
| Taxa de sucesso das atualizações | Avaliar a disponibilidade do processamento |
| Duração média das atualizações | Acompanhar o desempenho |
| Registros incompletos | Monitorar a qualidade do preenchimento |
| Registros sem classificação | Identificar resultados não contabilizados |
| Duplicidades identificadas | Monitorar a integridade quantitativa |
| Não conformidades sem RA aplicável | Avaliar a rastreabilidade |
| Ocorrências recorrentes | Identificar necessidades de melhoria |

Esses indicadores deverão ser avaliados em uma etapa futura de desenvolvimento.

## 18. Governança e continuidade operacional

A continuidade do projeto depende da definição de responsabilidades relacionadas às fontes de dados, às conexões e ao modelo semântico.

Recomenda-se estabelecer responsáveis pelas seguintes atividades:

| Atividade | Responsabilidade a definir |
|---|---|
| Preenchimento das bases | Registro das informações operacionais |
| Validação dos resultados | Conferência técnica das informações |
| Manutenção das fontes | Preservação da estrutura das bases |
| Gestão de acessos | Administração das permissões |
| Manutenção do modelo | Revisão das consultas e medidas |
| Monitoramento das atualizações | Acompanhamento das execuções |
| Tratamento de falhas | Investigação e correção das ocorrências |
| Controle de alterações | Registro e comunicação das modificações |

As conexões e automatizações deverão ser configuradas de forma a minimizar a dependência de contas individuais e garantir a continuidade do funcionamento em situações de alteração de responsáveis.

A definição formal das responsabilidades deverá ser realizada pela organização.

## 19. Critérios de aceite da migração

A migração poderá ser considerada tecnicamente validada após a verificação dos seguintes requisitos:

- [ ] Bases transferidas integralmente.
- [ ] Registros históricos preservados.
- [ ] Estrutura das colunas validada.
- [ ] Tipos de dados compatíveis.
- [ ] Consultas executadas sem erros.
- [ ] Relacionamentos preservados.
- [ ] Indicadores comparados com a versão anterior.
- [ ] Filtros funcionando corretamente.
- [ ] Tooltips validados.
- [ ] Drillthroughs validados.
- [ ] Registros de rastreabilidade preservados.
- [ ] Credenciais configuradas.
- [ ] Atualização manual concluída com sucesso.
- [ ] Atualização automática configurada.
- [ ] Execuções automáticas validadas.
- [ ] Responsáveis pela manutenção definidos.
- [ ] Documentação técnica atualizada.
- [ ] Dependências locais revisadas.

A desativação das conexões anteriores deverá ocorrer somente após a validação da nova infraestrutura.

## 20. Considerações finais

A infraestrutura atual do BI de Monitoramento Microbiológico UFO permite o processamento automatizado das informações após o acionamento manual das atualizações.

Entretanto, a dependência das fontes armazenadas em unidade de rede e da infraestrutura de gateway constitui uma limitação operacional.

A migração prevista para janeiro de 2027 representa uma oportunidade de evolução da arquitetura, possibilitando a configuração de atualizações automáticas e o desenvolvimento de mecanismos preventivos de monitoramento.

A evolução do projeto deverá priorizar não apenas a disponibilidade dos dados, mas também sua integridade, consistência, representatividade e rastreabilidade.

Uma infraestrutura automatizada não garante, isoladamente, a qualidade das informações.

A confiabilidade dos indicadores depende da combinação entre disponibilidade técnica, qualidade das fontes, regras de negócio consistentes e processos adequados de manutenção e monitoramento.
