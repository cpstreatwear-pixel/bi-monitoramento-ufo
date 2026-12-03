# 03 — Tratamento e Transformação de Dados | Power Query

## 1. Visão geral

O processo de extração e transformação dos dados do BI de Monitoramento Microbiológico UFO foi desenvolvido utilizando o Power Query e a linguagem M.

As consultas foram estruturadas considerando as características das bases operacionais existentes, preservando os registros originais e realizando as transformações necessárias para sua integração ao modelo semântico.

O processo contempla duas consultas principais:

- Salmonella — análises microbiológicas de produtos.
- Swabs — análises microbiológicas dos pontos de coleta.

As fontes de dados encontram-se atualmente em arquivos Microsoft Excel armazenados em unidade de rede.

## 2. Arquitetura do processo ETL

O processo de ETL (Extract, Transform and Load) foi estruturado em três etapas principais.

### 2.1. Extração — Extract

- Conexão com os arquivos Excel.
- Identificação das planilhas e tabelas estruturadas.
- Extração dos registros das fontes operacionais.

### 2.2. Transformação — Transform

- Remoção de linhas superiores, quando aplicável.
- Promoção de cabeçalhos.
- Definição dos tipos de dados.
- Adequação estrutural das consultas ao modelo semântico.

### 2.3. Carregamento — Load

- Carregamento dos registros no modelo semântico.
- Integração com as tabelas dimensionais.
- Disponibilização dos dados para as medidas DAX.
- Alimentação dos indicadores e visualizações.

```mermaid
flowchart TD
    A[Arquivos Excel] --> B[Extração dos dados]
    B --> C[Power Query]
    C --> D[Tratamento estrutural]
    D --> E[Tipagem dos dados]
    E --> F[Modelo semântico]
    F --> G[Medidas DAX]
    G --> H[Dashboards]
```

## 3. Consulta Salmonella

### 3.1. Características da fonte

| Característica | Descrição |
|---|---|
| Formato | Microsoft Excel — XLSX |
| Armazenamento | Unidade de rede |
| Objeto de origem | Planilha |
| Nome da planilha | Salmonella |
| Quantidade de colunas | 19 |
| Modo de conexão | Importação |
| Quantidade de etapas | 7 |

A planilha de origem possui elementos anteriores ao cabeçalho efetivo da base de dados, exigindo etapas adicionais de tratamento estrutural.

### 3.2. Etapas de transformação

| Etapa | Função | Finalidade |
|---|---|---|
| Fonte | Excel.Workbook / File.Contents | Conexão com o arquivo Excel |
| Salmonella_Sheet | Navegação | Seleção da planilha Salmonella |
| Cabeçalhos Promovidos | Table.PromoteHeaders | Promoção inicial dos cabeçalhos |
| Tipo Alterado | Table.TransformColumnTypes | Tipagem preliminar das colunas |
| Linhas Superiores Removidas | Table.Skip | Remoção de oito linhas |
| Cabeçalhos Promovidos1 | Table.PromoteHeaders | Promoção dos cabeçalhos efetivos |
| Tipo Alterado1 | Table.TransformColumnTypes | Tipagem definitiva dos campos |

### 3.3. Código M

O código apresentado preserva a lógica original da consulta, com anonimização do caminho interno de armazenamento.

```powerquery
let
    Fonte = Excel.Workbook(
        File.Contents("C:\Dados\Base_Salmonella.xlsx"),
        null,
        true
    ),

    Salmonella_Sheet = Fonte{
        [Item="Salmonella", Kind="Sheet"]
    }[Data],

    #"Cabeçalhos Promovidos" = Table.PromoteHeaders(
        Salmonella_Sheet,
        [PromoteAllScalars=true]
    ),

    #"Tipo Alterado" = Table.TransformColumnTypes(
        #"Cabeçalhos Promovidos",
        {
            {"Column1", type any},
            {"Column2", type text},
            {"Column3", type text},
            {"Column4", type text},
            {"Column5", type any},
            {"Column6", type any},
            {"Column7", type any},
            {"Column8", type text},
            {"Column9", type any},
            {"Column10", type text},
            {"Column11", type text},
            {"Column12", type text},
            {"Column13", type text},
            {"Column14", type text},
            {"Column15", type text},
            {"Column16", type text},
            {"Column17", type any},
            {"Mercado Interno", type text},
            {"Brasil", type text}
        }
    ),

    #"Linhas Superiores Removidas" = Table.Skip(
        #"Tipo Alterado",
        8
    ),

    #"Cabeçalhos Promovidos1" = Table.PromoteHeaders(
        #"Linhas Superiores Removidas",
        [PromoteAllScalars=true]
    ),

    #"Tipo Alterado1" = Table.TransformColumnTypes(
        #"Cabeçalhos Promovidos1",
        {
            {"DATA DE PRODUÇÃO", type date},
            {"PRODUTO", type text},
            {"TIPO DA ANÁLISE", type text},
            {"LABORATÓRIO", type text},
            {"HORÁRIO DA COLETA", type datetime},
            {"LACRE", Int64.Type},
            {"CÓDIGO DE ANÁLISE", Int64.Type},
            {"ANÁLISES", type text},
            {"PROTOCOLO (LAUDO)", Int64.Type},
            {"RESULTADO (C/NC)", type text},
            {"RESULTADO LAUDO", type text},
            {"RESULTADO DE CONTAGEM", type text},
            {"RESULTADO LOG", type text},
            {"N° RA (EM CASO DE RESULTADO NC)", type text},
            {"MÊS", type text},
            {"OBSERVAÇÃO", type text},
            {"TIPIFICAÇÃO (QUANDO POSITIVO PARA SALMONELLA)", type any},
            {"MERCADO", type text},
            {"PAÍS DESTINO", type text}
        }
    )

in
    #"Tipo Alterado1"
```

### 3.4. Dependências estruturais

A consulta possui dependência direta da organização física da planilha de origem.

As principais dependências são:

- Caminho e nome do arquivo.
- Nome da planilha Salmonella.
- Quantidade e nomenclatura das colunas.
- Posição dos cabeçalhos.
- Estrutura das linhas superiores.
- Compatibilidade dos valores com os tipos definidos.

A etapa Table.Skip utiliza uma quantidade fixa de oito linhas após a promoção inicial dos cabeçalhos.

Alterações na disposição das informações anteriores ao cabeçalho efetivo podem comprometer a identificação dos campos e as etapas posteriores da consulta.

A tipagem preliminar também depende dos nomes gerados na primeira promoção de cabeçalhos, incluindo os campos Mercado Interno e Brasil.

## 4. Consulta Swabs

### 4.1. Características da fonte

| Característica | Descrição |
|---|---|
| Formato | Microsoft Excel — XLSX |
| Armazenamento | Unidade de rede |
| Objeto de origem | Tabela estruturada |
| Nome da tabela | DADOSGERAL |
| Quantidade de colunas | 18 |
| Modo de conexão | Importação |
| Quantidade de etapas | 3 |

Diferentemente da consulta Salmonella, a consulta Swabs utiliza uma tabela estruturada do Excel.

Essa característica permite a extração direta dos registros, sem necessidade de remoção de linhas superiores ou promoção adicional de cabeçalhos.

### 4.2. Etapas de transformação

| Etapa | Função | Finalidade |
|---|---|---|
| Fonte | Excel.Workbook / File.Contents | Conexão com o arquivo Excel |
| DADOSGERAL_Table | Navegação | Extração da tabela estruturada |
| Tipo Alterado | Table.TransformColumnTypes | Definição dos tipos de dados |

### 4.3. Código M

```powerquery
let
    Fonte = Excel.Workbook(
        File.Contents("C:\Dados\Base_Swabs.xlsx"),
        null,
        true
    ),

    DADOSGERAL_Table = Fonte{
        [Item="DADOSGERAL", Kind="Table"]
    }[Data],

    #"Tipo Alterado" = Table.TransformColumnTypes(
        DADOSGERAL_Table,
        {
            {"PONTO", type text},
            {"EQUIPAMENTO", type text},
            {"GRUPO", type text},
            {"DATA DA COLETA", type date},
            {"HORA DA COLETA", type datetime},
            {"LINHA DE PRODUÇÃO", type text},
            {"LABORATÓRIO", type text},
            {"CODIGO PRODUTO", Int64.Type},
            {"LACRE", Int64.Type},
            {"PROTOCOLO", Int64.Type},
            {"CÓD ANÁLISES", Int64.Type},
            {"ANÁLISE", type text},
            {"RESULTADO LAUDO", type text},
            {"RESUTADO (C/NC)", type text},
            {"MÊS", Int64.Type},
            {"Nº DE RA (Quando aplicável)", type text},
            {"OBSERVAÇÃO", type any},
            {"TIPIFICAÇÃO", type any}
        }
    )

in
    #"Tipo Alterado"
```

### 4.4. Dependências estruturais

A utilização de uma tabela estruturada reduz a dependência da posição física dos registros na planilha.

Entretanto, permanecem as seguintes dependências:

- Existência do arquivo de origem.
- Disponibilidade do caminho de armazenamento.
- Existência da tabela DADOSGERAL.
- Inclusão dos novos registros dentro dos limites da tabela estruturada.
- Preservação dos nomes das colunas.
- Compatibilidade dos valores com os tipos definidos.

Registros inseridos fora da tabela estruturada podem não ser considerados durante a atualização do modelo.

## 5. Comparativo entre as consultas

| Característica | Salmonella | Swabs |
|---|---|---|
| Objeto de origem | Planilha | Tabela estruturada |
| Quantidade de colunas | 19 | 18 |
| Quantidade de etapas | 7 | 3 |
| Promoção de cabeçalhos | Sim | Não |
| Remoção de linhas superiores | Sim | Não |
| Tipagem preliminar | Sim | Não |
| Tipagem definitiva | Sim | Sim |
| Dependência da posição dos cabeçalhos | Maior | Menor |
| Armazenamento atual | Unidade de rede | Unidade de rede |
| Migração para Google Drive | Prevista | Prevista |

A comparação evidencia a influência da estrutura das fontes de dados sobre a complexidade e a manutenção das consultas.

A utilização de tabelas estruturadas reduz a necessidade de transformações relacionadas à organização visual das planilhas.

## 6. Padronização dos tipos de dados

A definição dos tipos de dados foi realizada de acordo com as características dos campos existentes.

| Tipo M | Aplicação |
|---|---|
| type date | Datas de produção e coleta |
| type datetime | Horários de coleta |
| Int64.Type | Identificadores, protocolos, lacres e códigos |
| type text | Classificações, descrições e resultados |
| type any | Campos sem tipagem específica definida |

A tipagem contribui para a compatibilidade dos dados com os relacionamentos, filtros e cálculos do modelo semântico.

Entretanto, a conversão dos campos não substitui a validação da qualidade dos registros.

### 6.1. Campos numéricos

Os campos definidos como números inteiros devem possuir valores compatíveis com o tipo Int64.Type.

A inserção de caracteres especiais, textos ou combinações alfanuméricas pode ocasionar erros de conversão.

Caso os identificadores passem a utilizar zeros à esquerda ou caracteres alfanuméricos, deverá ser avaliada a alteração do tipo para texto.

### 6.2. Campos temporais

As datas de produção e coleta são utilizadas nos relacionamentos com a dimensão Calendario.

O preenchimento incorreto desses campos pode comprometer a segmentação temporal e a distribuição dos indicadores.

Os campos de horário de coleta encontram-se atualmente definidos como datetime. Uma eventual alteração para o tipo time deverá ser avaliada considerando a utilização desses campos no modelo.

### 6.3. Campos de classificação

Os campos de classificação microbiológica são utilizados diretamente pelas medidas DAX.

Principais valores considerados:

- C — Conforme.
- NC — Não conforme.
- AUSÊNCIA.
- PRESENÇA.

Variações de preenchimento, espaços adicionais, caracteres indevidos ou classificações não padronizadas podem comprometer a contabilização dos registros.

## 7. Preservação da nomenclatura original

Os nomes das colunas foram preservados conforme a estrutura das fontes operacionais.

Na tabela Swabs, o campo RESUTADO (C/NC) apresenta uma particularidade de escrita na base original.

A nomenclatura foi mantida para garantir a compatibilidade com as consultas e medidas DAX existentes.

Uma eventual correção deverá ser acompanhada da revisão de todas as referências ao campo no modelo semântico.

## 8. Qualidade e integridade dos dados

As consultas atuais concentram-se na extração, adequação estrutural e tipagem das informações.

Não estão implementadas, nos códigos M apresentados, etapas específicas de:

- Remoção de duplicidades.
- Substituição de erros.
- Tratamento de valores nulos.
- Padronização automática de textos.
- Validação de campos obrigatórios.
- Exclusão de registros incompletos.
- Validação de consistência entre resultados.
- Identificação automática de não conformidades de preenchimento.

Consequentemente, a qualidade dos indicadores permanece diretamente condicionada à integridade dos registros inseridos nas bases operacionais.

Registros incompletos podem permanecer no modelo sem serem contabilizados pelas medidas que utilizam critérios específicos de classificação.

A ausência de um registro em determinado indicador não representa necessariamente a ausência de uma análise realizada.

## 9. Riscos operacionais

| Risco | Impacto potencial |
|---|---|
| Alteração do caminho do arquivo | Falha de conexão |
| Renomeação do arquivo | Falha de localização da fonte |
| Alteração do nome da planilha | Falha na etapa de navegação |
| Alteração do nome da tabela estruturada | Falha na extração dos registros |
| Alteração da posição dos cabeçalhos | Falha estrutural na consulta Salmonella |
| Renomeação de colunas | Erros nas consultas e medidas |
| Valores incompatíveis com a tipagem | Erros de conversão |
| Registros duplicados | Distorção dos indicadores quantitativos |
| Registros incompletos | Sub-representação dos resultados |
| Registros fora da tabela DADOSGERAL | Ausência de informações no modelo |
| Indisponibilidade da unidade de rede | Falha de atualização |
| Transição anual das bases | Necessidade de revisão das conexões |

## 10. Infraestrutura atual de atualização

As fontes de dados são acessadas por meio de caminhos locais de rede utilizando a função File.Contents.

A atualização dos dados no Power BI Service depende da infraestrutura de gateway e das permissões de acesso aos arquivos.

O projeto utiliza atualmente recursos do On-premises Data Gateway nas modalidades Standard e Personal Mode, com atualização manual dos dados.

A indisponibilidade dos arquivos, da rede ou do gateway configurado pode comprometer a atualização do modelo semântico.

## 11. Migração das fontes — Janeiro de 2027

Está prevista para janeiro de 2027 a migração das bases operacionais para o Google Drive.

A transição deverá contemplar a avaliação da utilização do Google Planilhas como fonte de dados em nuvem e a adequação das consultas existentes.

### 11.1. Objetivos da migração

- Centralizar o armazenamento das fontes em nuvem.
- Reduzir a dependência da infraestrutura local.
- Facilitar o gerenciamento das conexões.
- Possibilitar a configuração de atualizações automáticas.
- Melhorar a disponibilidade das fontes de dados.
- Facilitar a manutenção e a continuidade do projeto.

### 11.2. Requisitos estruturais

Durante a migração, deverão ser preservados:

- Nomes das colunas.
- Quantidade de campos utilizados.
- Tipos de dados compatíveis.
- Classificações microbiológicas.
- Identificadores dos registros.
- Informações de rastreabilidade.
- Estrutura necessária aos relacionamentos e medidas DAX.

A conexão com o Google Planilhas exigirá a revisão das etapas de extração, navegação e tratamento estrutural, considerando as diferenças entre os conectores.

### 11.3. Validação pós-migração

Após a alteração das fontes, deverão ser realizados os seguintes testes:

- Validação da conexão com as novas fontes.
- Conferência da quantidade de registros.
- Conferência dos nomes e tipos das colunas.
- Comparação dos indicadores antes e depois da migração.
- Validação dos resultados de conformidade e não conformidade.
- Validação dos resultados de presença e ausência.
- Conferência dos relacionamentos.
- Teste dos filtros e páginas de detalhamento.
- Configuração das credenciais no Power BI Service.
- Teste de atualização manual.
- Configuração e teste das atualizações automáticas.

A redução ou eliminação da dependência dos gateways locais estará condicionada à utilização de conexões em nuvem compatíveis com a infraestrutura do Power BI Service.

## 12. Melhorias futuras no Power Query

Como possibilidades de evolução do processo de tratamento, destacam-se:

- Parametrização dos caminhos das fontes.
- Padronização estrutural das bases.
- Redução da dependência da posição física dos cabeçalhos.
- Implementação de validação de campos obrigatórios.
- Identificação de registros duplicados.
- Monitoramento de erros de conversão.
- Padronização dos campos textuais.
- Identificação de classificações inválidas.
- Consolidação do histórico de diferentes períodos.
- Desenvolvimento de consultas auxiliares para monitoramento da qualidade dos dados.
- Identificação de inconsistências entre resultados microbiológicos e classificações de conformidade.

Essas melhorias representam propostas de evolução e não funcionalidades implementadas nas consultas atuais.

## 13. Considerações finais

O processo de transformação foi desenvolvido considerando as características e limitações das bases operacionais existentes.

A consulta Salmonella apresenta maior dependência da organização física da planilha, enquanto a consulta Swabs possui uma estrutura de extração simplificada em razão da utilização de uma tabela estruturada.

A evolução das fontes de dados deverá priorizar estruturas adequadas ao processamento automatizado, reduzindo a necessidade de transformações relacionadas à apresentação visual das planilhas.

A padronização, a integridade e a representatividade dos registros constituem requisitos fundamentais para a confiabilidade dos indicadores microbiológicos.
