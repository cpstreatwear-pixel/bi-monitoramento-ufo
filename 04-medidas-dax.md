# 04 — Medidas DAX e Desenvolvimento dos Indicadores

## 1. Visão geral

Os indicadores do BI de Monitoramento Microbiológico UFO foram desenvolvidos utilizando a linguagem DAX (Data Analysis Expressions).

As medidas foram estruturadas para permitir o acompanhamento quantitativo e percentual dos resultados microbiológicos, considerando os diferentes contextos de análise das tabelas Salmonella e Swabs.

O desenvolvimento priorizou a padronização dos cálculos, a organização das medidas e a adaptação dinâmica dos indicadores aos filtros aplicados no relatório.

## 2. Organização das medidas

As medidas DAX foram distribuídas em duas tabelas específicas:

| Tabela | Finalidade |
|---|---|
| Medidas Salmonella | Indicadores microbiológicos relacionados aos produtos |
| Medidas Swabs | Indicadores microbiológicos relacionados aos pontos de coleta |

A separação facilita a manutenção dos cálculos, a identificação das dependências e a organização do modelo semântico.

## 3. Contextos de cálculo

O projeto utiliza dois contextos distintos de classificação.

### 3.1. Conformidade

Baseado nos campos de classificação C/NC.

- C — Conforme.
- NC — Não conforme.

Esse contexto permite avaliar a conformidade dos registros de análises microbiológicas.

### 3.2. Presença e ausência

Baseado no campo RESULTADO LAUDO.

- AUSÊNCIA.
- PRESENÇA.

Esse contexto permite avaliar a distribuição dos resultados qualitativos de detecção microbiológica.

Os dois contextos possuem denominadores independentes e não devem ser interpretados automaticamente como equivalentes.

Na tabela Salmonella, essa diferenciação é especialmente importante devido à existência de análises de Salmonella spp. e Enterobactérias.

## 4. Medidas DAX — Salmonella

As expressões desta seção representam a reconstrução da lógica de cálculo conforme o padrão adotado no projeto. A nomenclatura e as expressões devem ser conferidas no modelo semântico antes de eventual substituição das medidas existentes.

### 4.1. Quantidade de registros conformes

Responsável pela contabilização dos registros classificados como conformes.

```dax
Qtd C =
CALCULATE(
    COUNTROWS('Salmonella'),
    'Salmonella'[RESULTADO (C/NC)] = "C"
)
```

### 4.2. Quantidade de registros não conformes

Responsável pela contabilização dos registros classificados como não conformes.

```dax
Qtd NC =
CALCULATE(
    COUNTROWS('Salmonella'),
    'Salmonella'[RESULTADO (C/NC)] = "NC"
)
```

### 4.3. Total de amostras classificadas

Representa a soma dos registros conformes e não conformes.

```dax
Total de Amostras =
[Qtd C] + [Qtd NC]
```

O indicador considera exclusivamente os registros contemplados pelas classificações C e NC.

### 4.4. Percentual de conformidade

```dax
% Amostras C =
DIVIDE(
    [Qtd C],
    [Total de Amostras],
    0
)
```

Representa a proporção de registros conformes em relação ao total de registros classificados.

### 4.5. Percentual de não conformidade

```dax
% Amostras NC =
DIVIDE(
    [Qtd NC],
    [Total de Amostras],
    0
)
```

Representa a proporção de registros não conformes em relação ao total de registros classificados.

### 4.6. Quantidade de resultados de ausência

```dax
Qtd AUSÊNCIA =
VAR Resultado =
    CALCULATE(
        COUNTROWS('Salmonella'),
        'Salmonella'[RESULTADO LAUDO] = "AUSÊNCIA"
    )
RETURN
    IF(
        ISBLANK(Resultado),
        0,
        Resultado
    )
```

A medida contabiliza os registros cujo resultado do laudo corresponde à classificação AUSÊNCIA.

### 4.7. Quantidade de resultados de presença

```dax
Qtd PRESENÇA =
VAR Resultado =
    CALCULATE(
        COUNTROWS('Salmonella'),
        'Salmonella'[RESULTADO LAUDO] = "PRESENÇA"
    )
RETURN
    IF(
        ISBLANK(Resultado),
        0,
        Resultado
    )
```

A medida contabiliza os registros cujo resultado do laudo corresponde à classificação PRESENÇA.

### 4.8. Percentual de ausência

```dax
% Ausência =
VAR Ausencia =
    CALCULATE(
        COUNTROWS('Salmonella'),
        'Salmonella'[RESULTADO LAUDO] = "AUSÊNCIA"
    )
VAR Presenca =
    CALCULATE(
        COUNTROWS('Salmonella'),
        'Salmonella'[RESULTADO LAUDO] = "PRESENÇA"
    )
VAR Total =
    Ausencia + Presenca
RETURN
    DIVIDE(Ausencia, Total, 0)
```

O denominador considera exclusivamente os registros classificados como presença ou ausência.

### 4.9. Percentual de presença

```dax
% Presença =
VAR Ausencia =
    CALCULATE(
        COUNTROWS('Salmonella'),
        'Salmonella'[RESULTADO LAUDO] = "AUSÊNCIA"
    )
VAR Presenca =
    CALCULATE(
        COUNTROWS('Salmonella'),
        'Salmonella'[RESULTADO LAUDO] = "PRESENÇA"
    )
VAR Total =
    Ausencia + Presenca
RETURN
    DIVIDE(Presenca, Total, 0)
```

A medida representa a proporção de resultados positivos em relação ao conjunto de registros classificados como presença ou ausência.

A interpretação como indicador específico de Salmonella depende da correta classificação dos registros e do contexto de análise aplicado no relatório.

## 5. Medidas DAX — Swabs

As medidas desta seção seguem o padrão de cálculo utilizado no painel de monitoramento microbiológico dos pontos de coleta.

### 5.1. Quantidade de registros conformes

```dax
Qtd C Swabs =
CALCULATE(
    COUNTROWS('Swabs'),
    Swabs[RESUTADO (C/NC)] = "C"
)
```

Responsável pela contabilização dos registros classificados como conformes.

### 5.2. Quantidade de registros não conformes

```dax
Qtd NC Swabs =
CALCULATE(
    COUNTROWS('Swabs'),
    Swabs[RESUTADO (C/NC)] = "NC"
)
```

Responsável pela contabilização dos registros classificados como não conformes.

Expressão reconstruída conforme o padrão da medida Qtd C Swabs.

### 5.3. Total de amostras classificadas

```dax
Total de Amostras Swabs =
[Qtd C Swabs] + [Qtd NC Swabs]
```

Representa o total de registros contemplados pelas classificações C e NC.

### 5.4. Quantidade de resultados de ausência

```dax
Qtd AUSÊNCIA Swabs =
VAR Resultado =
    CALCULATE(
        COUNTROWS('Swabs'),
        'Swabs'[RESULTADO LAUDO] = "AUSÊNCIA"
    )
RETURN
IF(
    ISBLANK(Resultado),
    0,
    Resultado
)
```

A utilização da função ISBLANK permite substituir resultados em branco pelo valor zero.

### 5.5. Quantidade de resultados de presença

```dax
Qtd PRESENÇA Swabs =
VAR Resultado =
    CALCULATE(
        COUNTROWS('Swabs'),
        'Swabs'[RESULTADO LAUDO] = "PRESENÇA"
    )
RETURN
IF(
    ISBLANK(Resultado),
    0,
    Resultado
)
```

Expressão reconstruída conforme o padrão da medida Qtd AUSÊNCIA Swabs.

### 5.6. Percentual de ausência

```dax
% Ausência Swabs =
VAR Ausencia =
    CALCULATE(
        COUNTROWS('Swabs'),
        'Swabs'[RESULTADO LAUDO] = "AUSÊNCIA"
    )
VAR Presenca =
    CALCULATE(
        COUNTROWS('Swabs'),
        'Swabs'[RESULTADO LAUDO] = "PRESENÇA"
    )
VAR Total =
    Ausencia + Presenca
RETURN
    DIVIDE(Ausencia, Total, 0)
```

Representa a proporção de resultados de ausência em relação ao total de registros classificados como presença ou ausência.

### 5.7. Percentual de presença

```dax
% Presença Swabs =
VAR Ausencia =
    CALCULATE(
        COUNTROWS('Swabs'),
        'Swabs'[RESULTADO LAUDO] = "AUSÊNCIA"
    )
VAR Presenca =
    CALCULATE(
        COUNTROWS('Swabs'),
        'Swabs'[RESULTADO LAUDO] = "PRESENÇA"
    )
VAR Total =
    Ausencia + Presenca
RETURN
    DIVIDE(Presenca, Total, 0)
```

Expressão reconstruída conforme o padrão da medida % Ausência Swabs.

## 6. Funções DAX utilizadas

| Função | Aplicação |
|---|---|
| CALCULATE | Modificação do contexto de filtragem |
| COUNTROWS | Contabilização dos registros |
| DIVIDE | Cálculo de proporções com tratamento de divisão por zero |
| ISBLANK | Identificação de resultados em branco |
| IF | Aplicação de condições lógicas |
| VAR | Armazenamento de resultados intermediários |
| RETURN | Retorno do resultado da expressão |

A utilização dessas funções permite estruturar cálculos dinâmicos, reutilizáveis e compatíveis com os diferentes contextos analíticos do relatório.

## 7. Estrutura lógica dos indicadores

### 7.1. Indicadores de conformidade

```mermaid
flowchart TD
    A[RESULTADO C/NC] --> B[Conformes]
    A --> C[Não conformes]
    B --> D[Total classificado]
    C --> D
    B --> E[Percentual de conformidade]
    C --> F[Percentual de não conformidade]
    D --> E
    D --> F
```

O total utilizado como referência corresponde à soma dos registros classificados como conformes e não conformes.

### 7.2. Indicadores de presença e ausência

```mermaid
flowchart TD
    A[RESULTADO LAUDO] --> B[Ausência]
    A --> C[Presença]
    B --> D[Total de resultados qualitativos]
    C --> D
    B --> E[Percentual de ausência]
    C --> F[Percentual de presença]
    D --> E
    D --> F
```

O total utilizado como referência corresponde exclusivamente à soma dos resultados classificados como presença e ausência.

## 8. Regras matemáticas

| Indicador | Regra de cálculo |
|---|---|
| Total classificado | C + NC |
| Percentual de conformidade | C / (C + NC) |
| Percentual de não conformidade | NC / (C + NC) |
| Total de resultados qualitativos | Ausência + Presença |
| Percentual de ausência | Ausência / (Ausência + Presença) |
| Percentual de presença | Presença / (Ausência + Presença) |

As medidas percentuais retornam valores proporcionais, devendo ser formatadas como porcentagem no modelo semântico.

Não é necessária a multiplicação adicional por 100 quando a formatação percentual do Power BI é utilizada.

## 9. Contexto de filtragem

As medidas respondem aos contextos de filtragem estabelecidos pelos relacionamentos, segmentações e visualizações do relatório.

### 9.1. Salmonella

Os indicadores podem ser contextualizados por:

- Mês.
- Dia.
- Produto.
- Mercado.
- Tipo de análise.
- Análises microbiológicas.

### 9.2. Swabs

Os indicadores podem ser contextualizados por:

- Mês.
- Dia.
- Linha de produção.
- Grupo de coleta.
- Equipamento.
- Ponto de coleta.

A função CALCULATE estabelece os critérios específicos de classificação, mantendo os demais filtros compatíveis com o contexto da medida.

Filtros existentes sobre a mesma coluna utilizada como critério em CALCULATE podem ser substituídos pela condição definida na expressão.

## 10. Aplicação das medidas nas visualizações

| Visualização | Aplicação |
|---|---|
| Cartões | Apresentação dos indicadores consolidados |
| Gráficos de barras | Comparação entre categorias e classificações |
| Gráficos de rosca | Distribuição de presença e ausência |
| Gráficos de linhas | Comparação dos resultados entre produtos, grupos e equipamentos |
| Tooltips | Exibição contextualizada dos valores quantitativos e percentuais |
| Tabelas | Detalhamento das ocorrências de não conformidade |
| Drillthrough | Análise específica dos grupos e pontos de coleta |

As mesmas medidas podem ser reutilizadas em diferentes visualizações, respeitando os contextos de filtragem estabelecidos.

## 11. Aplicação nas páginas de detalhamento

As medidas relacionadas aos swabs são reutilizadas nas páginas:

- Drill Equipamentos.
- Drill Pisos.
- Drill Utensílios.

A aplicação dos filtros específicos permite apresentar os indicadores referentes aos respectivos grupos de coleta.

A medida Qtd NC Swabs também é utilizada nas tabelas de detalhamento, associada aos campos de identificação dos equipamentos, datas e números de RA.

Essa estrutura permite aprofundar a análise sem a necessidade de desenvolver uma medida independente para cada equipamento ou grupo de coleta.

## 12. Tratamento de resultados em branco

As medidas quantitativas de presença e ausência utilizam a função ISBLANK para identificar resultados em branco e substituí-los por zero.

Esse tratamento contribui para a padronização da apresentação dos indicadores.

Entretanto, é necessário distinguir:

- Ausência de ocorrências.
- Ausência de registros.
- Ausência de preenchimento.
- Ausência de resultados laboratoriais disponíveis.

A apresentação do valor zero não comprova, isoladamente, que todas as análises previstas foram realizadas ou registradas.

As medidas de conformidade apresentadas não possuem tratamento explícito de valores em branco.

## 13. Tratamento de divisão por zero

As medidas percentuais utilizam a função DIVIDE, com zero como resultado alternativo.

```dax
DIVIDE(Numerador, Denominador, 0)
```

Essa configuração evita erros quando o denominador é igual a zero ou está em branco.

Em contextos sem registros classificados, os percentuais podem apresentar zero, não representando necessariamente uma condição microbiológica satisfatória.

A interpretação dos indicadores deve considerar a quantidade de registros disponíveis.

## 14. Granularidade e contabilização

As medidas quantitativas utilizam COUNTROWS como função de contabilização.

Dessa forma, cada linha que atende aos critérios estabelecidos é considerada um registro de análise.

A utilização dessa função pressupõe que a estrutura das bases represente adequadamente os registros que devem ser contabilizados.

Possíveis fatores de distorção:

- Duplicidade de registros.
- Repetição indevida de resultados.
- Múltiplas análises relacionadas à mesma amostra.
- Classificações inconsistentes.
- Registros incompletos.

A contagem de registros não deve ser interpretada automaticamente como contagem de amostras físicas únicas.

## 15. Independência dos contextos de cálculo

Os indicadores de conformidade e os indicadores de presença e ausência são calculados utilizando campos distintos.

Consequentemente, o total de registros classificados como C ou NC pode apresentar diferenças em relação ao total de registros classificados como PRESENÇA ou AUSÊNCIA.

Essa característica é particularmente relevante na tabela Salmonella, que contempla diferentes tipos de análises microbiológicas.

Não deve ser estabelecida uma equivalência automática entre:

- Conforme e ausência.
- Não conforme e presença.
- Total de análises classificadas e total de resultados qualitativos.

Eventuais divergências devem ser avaliadas considerando o tipo de análise, os critérios microbiológicos, os filtros aplicados e o preenchimento dos registros.

## 16. Dependências das medidas

As expressões DAX dependem diretamente da nomenclatura e do conteúdo dos campos utilizados nos cálculos.

### Salmonella

- RESULTADO (C/NC).
- RESULTADO LAUDO.

### Swabs

- RESUTADO (C/NC).
- RESULTADO LAUDO.

A nomenclatura RESUTADO (C/NC) foi preservada conforme a estrutura original da tabela Swabs.

Alterações nesses campos deverão ser acompanhadas da revisão das respectivas medidas.

Também é necessário preservar a padronização das classificações utilizadas:

- C.
- NC.
- AUSÊNCIA.
- PRESENÇA.

## 17. Validação dos indicadores

A validação dos cálculos deverá considerar os seguintes critérios:

- Comparação das contagens com os registros das fontes de dados.
- Conferência dos filtros aplicados.
- Verificação dos denominadores utilizados.
- Identificação de registros sem classificação.
- Verificação de duplicidades.
- Conferência dos resultados por produto.
- Conferência dos resultados por linha de produção.
- Conferência dos resultados por grupo de coleta.
- Validação dos indicadores nas páginas de detalhamento.
- Conferência dos registros de RA associados às não conformidades.

Quando houver registros classificados no respectivo contexto, a soma dos percentuais complementares deverá corresponder a 100%, considerando eventuais diferenças de arredondamento na apresentação.

## 18. Migração das fontes de dados

Está prevista para janeiro de 2027 a migração das bases para o Google Drive.

A alteração da infraestrutura de armazenamento não exige necessariamente a reformulação das medidas DAX, desde que sejam preservadas as estruturas utilizadas pelo modelo semântico.

Após a migração, deverão ser validados:

- Nomes das tabelas e colunas.
- Tipos de dados.
- Classificações microbiológicas.
- Relacionamentos.
- Contextos de filtragem.
- Resultados quantitativos.
- Resultados percentuais.
- Funcionamento dos tooltips e drillthroughs.

Recomenda-se realizar uma comparação dos indicadores antes e depois da alteração das fontes.

## 19. Possibilidades de evolução

Como oportunidades de aprimoramento das medidas DAX, destacam-se:

- Indicadores de registros incompletos.
- Indicadores de resultados sem classificação.
- Monitoramento de registros duplicados.
- Identificação de não conformidades sem número de RA.
- Indicadores de divergência entre resultado do laudo e classificação de conformidade, respeitando os critérios de cada análise.
- Análise de reincidência por equipamento.
- Análise de tendências microbiológicas.
- Comparativos entre períodos.
- Monitoramento da representatividade das coletas.
- Diferenciação visual entre ausência de ocorrências e ausência de dados.

Esses indicadores representam propostas de desenvolvimento futuro e não funcionalidades implementadas na versão atual.

## 20. Considerações finais

A estrutura de medidas DAX permite a construção de indicadores quantitativos e percentuais aplicados ao monitoramento microbiológico de produtos e swabs.

A separação dos contextos de cálculo, a reutilização das medidas e a organização dos indicadores contribuem para a manutenção e a evolução do modelo semântico.

A confiabilidade dos cálculos permanece condicionada à integridade das fontes, à padronização das classificações e à correta interpretação dos contextos analíticos.
