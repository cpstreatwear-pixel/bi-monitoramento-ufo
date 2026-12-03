# 02 — Modelagem de Dados

## 1. Visão geral

A modelagem de dados do BI de Monitoramento Microbiológico UFO foi desenvolvida com o objetivo de integrar as informações provenientes das bases de análises laboratoriais de produtos e swabs, permitindo a construção de indicadores e a aplicação de filtros contextualizados.

O modelo semântico foi estruturado utilizando tabelas fato, tabelas dimensionais auxiliares e tabelas específicas para organização das medidas DAX.

A arquitetura apresenta características de um modelo dimensional, com compartilhamento da dimensão temporal entre as duas tabelas fato.

## 2. Estrutura do modelo semântico

O modelo é composto por sete tabelas, distribuídas conforme suas respectivas funcionalidades.

| Tabela | Classificação | Finalidade |
|---|---|---|
| Salmonella | Fato | Registros das análises microbiológicas de produtos |
| Swabs | Fato | Registros das análises microbiológicas dos pontos de coleta |
| Calendario | Dimensão | Organização e segmentação temporal |
| Códigos | Dimensão auxiliar | Informações cadastrais relacionadas aos produtos |
| Produtos Descrição | Dimensão auxiliar | Informações descritivas dos produtos |
| Medidas Salmonella | Tabela de medidas | Organização dos indicadores de produtos |
| Medidas Swabs | Tabela de medidas | Organização dos indicadores de swabs |

## 3. Tabelas fato

### 3.1. Salmonella

Tabela responsável pelo armazenamento dos registros das análises microbiológicas realizadas nos produtos da UFO.

A tabela contempla 19 campos provenientes da base operacional.

| Campo | Tipo de dado no Power Query |
|---|---|
| DATA DE PRODUÇÃO | Data |
| PRODUTO | Texto |
| TIPO DA ANÁLISE | Texto |
| LABORATÓRIO | Texto |
| HORÁRIO DA COLETA | Data/Hora |
| LACRE | Número inteiro |
| CÓDIGO DE ANÁLISE | Número inteiro |
| ANÁLISES | Texto |
| PROTOCOLO (LAUDO) | Número inteiro |
| RESULTADO (C/NC) | Texto |
| RESULTADO LAUDO | Texto |
| RESULTADO DE CONTAGEM | Texto |
| RESULTADO LOG | Texto |
| N° RA (EM CASO DE RESULTADO NC) | Texto |
| MÊS | Texto |
| OBSERVAÇÃO | Texto |
| TIPIFICAÇÃO (QUANDO POSITIVO PARA SALMONELLA) | Any |
| MERCADO | Texto |
| PAÍS DESTINO | Texto |

A tabela permite a construção de indicadores relacionados à conformidade microbiológica, presença e ausência de Salmonella, distribuição por produto e segmentação por mercado.

### 3.2. Swabs

Tabela responsável pelo armazenamento dos registros microbiológicos relacionados aos pontos de coleta da unidade.

A tabela contempla 18 campos provenientes de uma tabela estruturada do Excel.

| Campo | Tipo de dado no Power Query |
|---|---|
| PONTO | Texto |
| EQUIPAMENTO | Texto |
| GRUPO | Texto |
| DATA DA COLETA | Data |
| HORA DA COLETA | Data/Hora |
| LINHA DE PRODUÇÃO | Texto |
| LABORATÓRIO | Texto |
| CODIGO PRODUTO | Número inteiro |
| LACRE | Número inteiro |
| PROTOCOLO | Número inteiro |
| CÓD ANÁLISES | Número inteiro |
| ANÁLISE | Texto |
| RESULTADO LAUDO | Texto |
| RESUTADO (C/NC) | Texto |
| MÊS | Número inteiro |
| Nº DE RA (Quando aplicável) | Texto |
| OBSERVAÇÃO | Any |
| TIPIFICAÇÃO | Any |

A estrutura permite o monitoramento microbiológico por linha de produção, grupo, equipamento e ponto de coleta, além da rastreabilidade das ocorrências de não conformidade.

## 4. Granularidade dos dados

A granularidade adotada pelas medidas de contagem corresponde aos registros individuais das bases de dados.

As medidas quantitativas utilizam a função COUNTROWS para contabilizar as linhas que atendem aos respectivos critérios de classificação.

Dessa forma, a unidade de contagem corresponde ao registro de análise, não necessariamente a uma amostra física única.

A existência de registros duplicados ou de múltiplas análises associadas à mesma amostra deve ser considerada durante a interpretação dos indicadores.

## 5. Tabelas dimensionais

### 5.1. Calendario

Dimensão temporal compartilhada entre as tabelas Salmonella e Swabs.

A tabela permite a aplicação de filtros temporais e a organização dos registros conforme suas respectivas datas de referência.

As datas utilizadas nos relacionamentos são:

- Data de produção, para a tabela Salmonella.
- Data da coleta, para a tabela Swabs.

Embora ambas as tabelas utilizem a mesma dimensão temporal, os campos representam eventos operacionais distintos.

Essa diferenciação deve ser considerada durante a interpretação dos indicadores e em eventuais análises comparativas.

### 5.2. Códigos

Tabela auxiliar destinada à organização das informações cadastrais dos produtos.

Campos identificados:

- CODIGO DO PRODUTO.
- PRODUTO.
- TIPO DA ANÁLISE.

O relacionamento com a tabela Salmonella é realizado por meio do campo PRODUTO.

### 5.3. Produtos Descrição

Tabela auxiliar destinada à organização das informações descritivas relacionadas aos produtos.

Possui relacionamento ativo com a tabela Salmonella, utilizando a identificação do produto como referência.

## 6. Relacionamentos

O modelo possui quatro relacionamentos ativos, com cardinalidade de um para muitos e direção de filtragem unidirecional.

| Tabela dimensão | Tabela fato | Campo na tabela fato | Cardinalidade | Status |
|---|---|---|---|---|
| Calendario | Salmonella | DATA DE PRODUÇÃO | 1:N | Ativo |
| Códigos | Salmonella | PRODUTO | 1:N | Ativo |
| Produtos Descrição | Salmonella | PRODUTO | 1:N | Ativo |
| Calendario | Swabs | DATA DA COLETA | 1:N | Ativo |

A direção de filtragem ocorre das tabelas dimensionais para as respectivas tabelas fato.

Essa configuração permite a propagação dos filtros sem estabelecer relacionamentos diretos entre as tabelas de registros microbiológicos.

## 7. Representação da arquitetura

```mermaid
flowchart TD
    A[Calendario] -->|1:N| B[Salmonella]
    A -->|1:N| C[Swabs]
    D[Códigos] -->|1:N| B
    E[Produtos Descrição] -->|1:N| B
```

A dimensão Calendario é compartilhada entre as duas tabelas fato, enquanto as dimensões Códigos e Produtos Descrição estão relacionadas exclusivamente à tabela Salmonella.

As tabelas de medidas DAX são destinadas à organização dos cálculos e não integram o fluxo de relacionamentos apresentado.

## 8. Organização das medidas DAX

As medidas foram organizadas em tabelas específicas, conforme o contexto analítico de cada painel.

### 8.1. Medidas Salmonella

Responsável pelos indicadores relacionados às análises microbiológicas dos produtos.

Contempla cálculos de:

- Conformidade.
- Não conformidade.
- Total de registros classificados.
- Presença de Salmonella.
- Ausência de Salmonella.
- Indicadores percentuais.

### 8.2. Medidas Swabs

Responsável pelos indicadores relacionados ao monitoramento microbiológico dos pontos de coleta.

Medidas implementadas:

- % Ausência Swabs.
- % Presença Swabs.
- Qtd AUSÊNCIA Swabs.
- Qtd C Swabs.
- Qtd NC Swabs.
- Qtd PRESENÇA Swabs.
- Total de Amostras Swabs.

A separação das medidas facilita a manutenção do modelo, a identificação dos cálculos e a reutilização das respectivas lógicas de negócio.

## 9. Contexto de filtragem

Os indicadores são calculados dinamicamente conforme os filtros aplicados aos respectivos contextos analíticos.

### Salmonella Geral UFO

- Mês.
- Dia.
- Mercado.
- Análises.

### Swabs Geral UFO

- Mês.
- Dia.
- Linha de produção.
- Grupo de coleta.

Os filtros temporais utilizam a dimensão Calendario, enquanto os demais filtros atuam conforme os campos disponíveis nos respectivos contextos de análise.

As páginas de drillthrough permitem o aprofundamento dos resultados de equipamentos, pisos e utensílios.

## 10. Integridade referencial

A manutenção dos relacionamentos depende da consistência dos campos utilizados como referência entre as tabelas.

Entre os principais requisitos estão:

- Unicidade dos valores no lado um dos relacionamentos.
- Compatibilidade dos tipos de dados entre os campos relacionados.
- Padronização da identificação dos produtos.
- Preenchimento adequado das datas.
- Cobertura temporal da dimensão Calendario.
- Ausência de duplicidades indevidas nas tabelas dimensionais.
- Preservação dos nomes dos campos utilizados nos relacionamentos.

Alterações nessas condições podem comprometer a propagação dos filtros e a representatividade dos indicadores.

## 11. Dependências estruturais

O modelo foi desenvolvido considerando a estrutura atual das fontes de dados.

Alterações nos nomes das tabelas, colunas, tipos de dados ou campos utilizados nos relacionamentos podem exigir adequações nas consultas, medidas DAX e configurações do modelo semântico.

A nomenclatura original dos campos foi preservada, incluindo particularidades de escrita existentes nas bases operacionais, visando manter a compatibilidade com as consultas e medidas implementadas.

## 12. Migração das fontes de dados

Está prevista para janeiro de 2027 a migração das bases de dados para o Google Drive.

Durante essa transição, deverão ser preservados os elementos estruturais utilizados pelo modelo semântico.

Após a alteração das conexões, recomenda-se validar:

- Tipos de dados.
- Nomes das colunas.
- Cardinalidade dos relacionamentos.
- Integridade referencial.
- Cobertura da dimensão temporal.
- Funcionamento das medidas DAX.
- Propagação dos filtros.
- Consistência dos indicadores.
- Funcionamento das páginas de detalhamento.

A migração deverá ser acompanhada de testes comparativos entre os resultados obtidos antes e depois da alteração das fontes.

## 13. Possibilidades de evolução

Como oportunidades de aprimoramento da modelagem, destacam-se:

- Avaliação da consolidação das dimensões auxiliares de produtos.
- Desenvolvimento de uma dimensão específica de equipamentos e pontos de coleta.
- Implementação de identificadores únicos para os registros de análise.
- Validação preventiva da integridade referencial.
- Consolidação do histórico entre diferentes períodos.
- Padronização da nomenclatura dos campos.
- Avaliação da granularidade das bases.
- Monitoramento de registros duplicados ou incompletos.

Essas melhorias representam possibilidades de evolução e não funcionalidades implementadas na versão atual do projeto.

## 14. Considerações finais

A modelagem desenvolvida estabelece uma estrutura de integração entre as bases microbiológicas de produtos e swabs, permitindo a construção de indicadores contextualizados e a segmentação das informações.

A separação das tabelas fato, o compartilhamento da dimensão temporal e a organização das medidas DAX contribuem para a manutenção e a evolução do modelo semântico.

A confiabilidade dos resultados permanece condicionada à integridade das fontes de dados e à manutenção dos relacionamentos estabelecidos.
