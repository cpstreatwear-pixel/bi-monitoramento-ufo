# BI — Monitoramento Microbiológico UFO

## 1. Sobre o projeto

Projeto de Business Intelligence desenvolvido em Power BI para monitoramento dos resultados das análises microbiológicas de produtos e swabs da Unidade de Farinhas e Óleos (UFO).

A solução foi desenvolvida com o objetivo de centralizar informações laboratoriais, facilitar o acompanhamento dos indicadores de qualidade e proporcionar maior visibilidade sobre os resultados microbiológicos dos processos industriais.

O projeto contempla duas frentes de monitoramento: análises microbiológicas de produtos e análises de swabs, permitindo a avaliação quantitativa e percentual dos resultados, bem como o detalhamento das não conformidades identificadas.

## 2. Objetivos

- Centralizar informações provenientes das bases de controle microbiológico.
- Facilitar o acompanhamento dos indicadores de qualidade.
- Monitorar resultados de presença e ausência de Salmonella.
- Acompanhar a conformidade das análises de Salmonella spp. e Enterobactérias.
- Identificar pontos de coleta e equipamentos com ocorrências microbiológicas.
- Facilitar a rastreabilidade das não conformidades e dos respectivos registros de RA.
- Reduzir a necessidade de consolidação manual dos indicadores.
- Estruturar uma solução preparada para futura integração com fontes de dados em nuvem.

## 3. Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Power BI Desktop | Desenvolvimento dos relatórios |
| Power BI Service | Publicação e disponibilização dos painéis |
| Power Query | Extração, transformação e tipagem dos dados |
| Linguagem M | Estruturação das consultas |
| DAX | Desenvolvimento de medidas e indicadores |
| Microsoft Excel | Fontes de dados |
| On-premises Data Gateway | Infraestrutura de conexão com fontes locais |
| On-premises Data Gateway — Personal Mode | Infraestrutura de atualização de dados |

## 4. Estrutura dos painéis

### 4.1. Salmonella Geral UFO

Painel destinado ao acompanhamento das análises microbiológicas realizadas nos produtos da unidade.

**Principais indicadores:**

- Total de amostras classificadas.
- Quantidade de amostras conformes.
- Quantidade de amostras não conformes.
- Percentual de conformidade.
- Percentual de não conformidade.
- Quantidade de resultados de presença e ausência de Salmonella.

**Recursos analíticos:**

- Comparativo de conformidade por tipo de análise.
- Distribuição percentual de presença e ausência de Salmonella.
- Comparativo de resultados microbiológicos por produto.
- Segmentação por mês, dia, mercado e análise.

### 4.2. Swabs Geral UFO

Painel destinado ao monitoramento microbiológico dos pontos de coleta relacionados ao processo industrial.

**Principais indicadores:**

- Total de amostras classificadas.
- Quantidade de amostras conformes e não conformes.
- Percentual de presença de Salmonella.
- Percentual de ausência de Salmonella.

**Recursos analíticos:**

- Comparativo de resultados por linha de produção.
- Distribuição de presença e ausência de Salmonella.
- Comparativo microbiológico por grupo de coleta.
- Tooltips com informações quantitativas e percentuais contextualizadas.
- Segmentação por mês, dia, linha de produção e grupo.

### 4.3. Páginas de detalhamento — Drillthrough

Foram desenvolvidas três páginas complementares de detalhamento, acessíveis a partir do gráfico de resultados por grupo de coleta:

- Drill Equipamentos.
- Drill Pisos.
- Drill Utensílios.

As páginas permitem aprofundar a análise dos resultados microbiológicos, apresentando indicadores específicos, comparativos por ponto de coleta e tabelas de rastreabilidade das não conformidades.

As tabelas de detalhamento contemplam:

- Data da ocorrência.
- Identificação do equipamento ou ponto de coleta.
- Quantidade de não conformidades.
- Número da RA, quando aplicável.

## 5. Arquitetura de dados

O modelo semântico é composto por duas tabelas principais de dados, tabelas auxiliares e tabelas destinadas à organização das medidas DAX.

**Tabelas principais:**

- Salmonella.
- Swabs.

**Tabelas auxiliares:**

- Calendario.
- Códigos.
- Produtos Descrição.

**Tabelas de medidas:**

- Medidas Salmonella.
- Medidas Swabs.

A modelagem utiliza relacionamentos ativos com cardinalidade de um para muitos e direção de filtragem unidirecional.

## 6. Tratamento e transformação dos dados

O processo de tratamento é realizado por meio do Power Query, utilizando a linguagem M.

As principais operações incluem:

- Conexão com arquivos Excel armazenados em unidade de rede.
- Extração de planilhas e tabelas estruturadas.
- Remoção de linhas superiores, quando aplicável.
- Promoção de cabeçalhos.
- Definição dos tipos de dados.
- Preparação das bases para integração com o modelo semântico.

As consultas foram desenvolvidas considerando a estrutura existente das bases operacionais.

## 7. Desenvolvimento dos indicadores

Os indicadores foram desenvolvidos utilizando medidas DAX, organizadas separadamente conforme o contexto analítico de cada painel.

A lógica de cálculo contempla:

- Contagem condicional de registros.
- Classificação por conformidade e não conformidade.
- Classificação por presença e ausência.
- Cálculo de indicadores percentuais.
- Tratamento de resultados em branco.
- Prevenção de erros de divisão por zero.
- Reutilização e padronização das medidas entre os painéis.

Os indicadores de conformidade e os indicadores de presença e ausência possuem contextos de cálculo distintos, respeitando os respectivos campos de referência das bases de dados.

## 8. Infraestrutura e atualização

Atualmente, as fontes de dados são arquivos Microsoft Excel armazenados em unidade de rede.

A infraestrutura de atualização utiliza as modalidades Standard e Personal Mode do On-premises Data Gateway.

As atualizações são realizadas manualmente, dependendo da disponibilidade da infraestrutura local, das conexões configuradas e da integridade dos arquivos de origem.

## 9. Limitações e pontos de atenção

- Dependência da disponibilidade dos gateways locais.
- Dependência dos caminhos e permissões de acesso aos arquivos.
- Sensibilidade a alterações na estrutura das bases.
- Dependência da padronização do preenchimento dos registros.
- Possibilidade de erros de conversão em campos numéricos e temporais.
- Impacto de registros incompletos ou duplicados sobre os indicadores.
- Necessidade de revisão das conexões na transição anual das bases.

A confiabilidade dos indicadores está diretamente relacionada à qualidade e à representatividade das informações registradas nas fontes de dados.

## 10. Melhorias futuras

Está prevista para janeiro de 2027 a migração das bases de dados para o Google Drive, com avaliação da utilização do Google Planilhas como fonte de dados em nuvem.

A evolução da arquitetura contempla:

- Redução da dependência dos gateways locais.
- Configuração de atualizações automáticas.
- Monitoramento de falhas de atualização.
- Parametrização das fontes de dados.
- Consolidação do histórico de análises.
- Implementação de validações preventivas nas bases.
- Aprimoramento da governança e da qualidade dos dados.

## 11. Documentação técnica

- Contextualização do projeto.
- Modelagem de dados.
- Tratamento e transformação — Power Query.
- Medidas e indicadores DAX.
- Regras de negócio.
- Automação e monitoramento.
- Visualização e navegação.
- Consolidação do projeto.

## 12. Confidencialidade

Este repositório possui finalidade exclusivamente técnica e documental.

Informações industriais confidenciais, bases de dados originais, credenciais, caminhos internos de armazenamento e registros operacionais não integram a versão pública do projeto.

## 13. Autoria

**Anne Caroline Marquez Bragante**

Desenvolvimento de soluções de Business Intelligence aplicadas ao controle de qualidade industrial, com foco em monitoramento de indicadores, modelagem de dados, rastreabilidade e melhoria contínua.
