# 07 — Visualização e Navegação

## 1. Visão geral

A estrutura visual do BI de Monitoramento Microbiológico UFO foi desenvolvida com o objetivo de facilitar a interpretação dos resultados laboratoriais, proporcionando diferentes níveis de análise das informações relacionadas aos produtos e aos pontos de coleta microbiológica.

O relatório utiliza recursos nativos do Power BI para apresentação dos indicadores, segmentação dos registros, contextualização das informações e navegação entre páginas.

A organização visual prioriza a identificação das ocorrências microbiológicas, a comparação entre categorias e a rastreabilidade dos resultados não conformes.

## 2. Estrutura do relatório

O relatório é composto por cinco páginas analíticas, distribuídas entre painéis gerais e páginas de detalhamento.

| Página | Categoria | Finalidade |
|---|---|---|
| Salmonella Geral UFO | Painel geral | Monitoramento microbiológico dos produtos |
| Swabs Geral UFO | Painel geral | Monitoramento microbiológico dos pontos de coleta |
| Drill Equipamentos | Detalhamento | Análise dos resultados por equipamento |
| Drill Pisos | Detalhamento | Análise dos resultados relacionados aos pisos |
| Drill Utensílios | Detalhamento | Análise dos resultados relacionados aos utensílios |

A estrutura permite iniciar a análise pelos indicadores consolidados e aprofundar a investigação dos resultados por meio das páginas específicas de detalhamento.

## 3. Identidade visual

A identidade visual foi desenvolvida considerando a padronização institucional e a necessidade de diferenciação dos resultados microbiológicos.

### 3.1. Paleta de cores

| Cor | Aplicação |
|---|---|
| Vermelho institucional | Cabeçalhos e identificação visual |
| Verde | Resultados conformes e ausência |
| Vermelho | Resultados não conformes e presença |
| Branco | Fundo das áreas analíticas |
| Tons neutros | Textos e elementos complementares |

A utilização das cores verde e vermelha facilita a identificação visual das classificações apresentadas nos indicadores e gráficos.

A associação visual entre conformidade e ausência não representa equivalência técnica entre essas classificações.

Os indicadores devem ser interpretados conforme os respectivos contextos de cálculo.

### 3.2. Padronização dos elementos

A estrutura visual contempla:

- Cabeçalhos de identificação das páginas.
- Organização dos indicadores em cartões.
- Agrupamento dos filtros.
- Padronização das cores dos resultados.
- Utilização de títulos descritivos.
- Distribuição das visualizações conforme sua finalidade analítica.
- Apresentação de informações complementares por meio de tooltips.
- Utilização de tabelas nas páginas de rastreabilidade.

## 4. Painel Salmonella Geral UFO

### 4.1. Objetivo

Apresentar uma visão consolidada dos resultados microbiológicos relacionados aos produtos da UFO, considerando as análises de Salmonella spp. e Enterobactérias.

O painel permite acompanhar os indicadores de conformidade e não conformidade, além dos resultados qualitativos de presença e ausência de Salmonella.

### 4.2. Segmentações de dados

| Segmentação | Finalidade |
|---|---|
| Mês | Seleção do período mensal |
| Dia | Seleção de datas específicas |
| MERCADO | Contextualização por mercado |
| ANÁLISES | Seleção das análises microbiológicas |

As segmentações permitem restringir o contexto dos indicadores conforme as informações selecionadas pelo usuário.

A referência temporal da tabela Salmonella corresponde à data de produção.

### 4.3. Cartões de indicadores

O painel apresenta cinco indicadores consolidados:

- Quantidade de registros conformes.
- Quantidade de registros não conformes.
- Total de amostras classificadas.
- Percentual de conformidade.
- Percentual de não conformidade.

Os cartões permitem identificar rapidamente a distribuição geral dos resultados classificados no contexto selecionado.

### 4.4. Gráfico de conformidade por tipo de análise

**Tipo de visualização:** gráfico de barras.

**Finalidade:** apresentar a distribuição dos registros conformes e não conformes conforme o tipo de análise microbiológica.

Categorias contempladas:

- Salmonella spp.
- Enterobactérias.

A visualização permite identificar a distribuição das ocorrências de não conformidade entre os tipos de análise disponíveis.

### 4.5. Gráfico de presença e ausência

**Tipo de visualização:** gráfico de rosca.

**Finalidade:** apresentar a distribuição quantitativa e percentual dos resultados qualitativos de Salmonella.

Classificações apresentadas:

- AUSÊNCIA.
- PRESENÇA.

O denominador utilizado corresponde ao conjunto de registros classificados como presença ou ausência.

A quantidade de registros apresentada nessa visualização pode diferir do total de registros classificados quanto à conformidade.

### 4.6. Comparativo microbiológico por produto

**Tipo de visualização:** gráfico de linhas.

**Finalidade:** comparar a distribuição dos resultados de presença e ausência entre os produtos analisados.

Categorias identificadas:

- Farinha de pena hidrolisada e sangue.
- Farinha de vísceras de aves (frango).

A visualização permite identificar diferenças quantitativas entre os resultados microbiológicos dos produtos.

Como o eixo representa categorias de produtos, o gráfico possui finalidade comparativa e não representa uma tendência temporal.

## 5. Painel Swabs Geral UFO

### 5.1. Objetivo

Apresentar uma visão consolidada dos resultados microbiológicos relacionados às coletas de swabs, permitindo o acompanhamento das ocorrências por linha de produção e grupo de coleta.

### 5.2. Segmentações de dados

| Segmentação | Finalidade |
|---|---|
| Mês | Seleção do período mensal |
| Dia | Seleção de datas específicas |
| Linha de Produção | Contextualização por linha |
| Grupo | Seleção do grupo de coleta |

A referência temporal da tabela Swabs corresponde à data da coleta.

### 5.3. Cartões de indicadores

O painel apresenta cinco indicadores consolidados:

- Quantidade de registros conformes.
- Quantidade de registros não conformes.
- Total de amostras classificadas.
- Percentual de presença.
- Percentual de ausência.

A organização permite acompanhar simultaneamente os resultados quantitativos de conformidade e os resultados percentuais de detecção microbiológica.

### 5.4. Comparativo por linha de produção

**Tipo de visualização:** gráfico de barras.

**Finalidade:** apresentar a distribuição dos resultados de presença e ausência conforme as linhas de produção.

Categorias identificadas:

- Linha de Víscera.
- Linha de Pena.
- UFO.

A visualização permite comparar a quantidade de resultados microbiológicos entre as diferentes categorias operacionais.

A comparação das quantidades absolutas deve considerar o volume de coletas realizadas em cada linha.

Uma quantidade superior de ocorrências não representa necessariamente uma taxa superior de presença microbiológica.

### 5.5. Distribuição de presença e ausência

**Tipo de visualização:** gráfico de rosca.

**Finalidade:** apresentar a distribuição quantitativa e percentual dos resultados microbiológicos classificados como presença ou ausência.

A visualização utiliza as medidas DAX relacionadas aos resultados qualitativos da tabela Swabs.

### 5.6. Comparativo por grupo de coleta

**Tipo de visualização:** gráfico de linhas.

**Finalidade:** apresentar a distribuição dos resultados microbiológicos entre os grupos de coleta.

Grupos contemplados:

- Equipamento.
- Swab Piso.
- Utensílio.
- Bota.
- Caminhão.
- Mãos.

A visualização permite identificar os grupos com maior quantidade de resultados positivos e negativos, considerando o contexto selecionado.

O gráfico também constitui um ponto de acesso às páginas de detalhamento por meio do recurso de drillthrough.

Como o eixo representa categorias de coleta, a visualização possui finalidade comparativa, não caracterizando uma análise de tendência temporal.

## 6. Tooltips

### 6.1. Conceito

Os tooltips são recursos de contextualização que permitem apresentar informações complementares ao posicionar o cursor sobre determinados elementos das visualizações.

A utilização desse recurso possibilita disponibilizar informações adicionais sem aumentar permanentemente a quantidade de elementos apresentados no painel.

### 6.2. Aplicação no monitoramento de swabs

Os tooltips permitem visualizar informações relacionadas ao grupo de coleta selecionado.

Entre os indicadores apresentados estão:

- Quantidade de resultados de ausência.
- Quantidade de resultados de presença.
- Percentual de ausência.
- Percentual de presença.

As informações são contextualizadas conforme o elemento da visualização e os filtros aplicáveis.

### 6.3. Exemplo de funcionamento

Ao posicionar o cursor sobre a categoria Swab Piso, o tooltip apresenta os resultados quantitativos e percentuais relacionados às coletas desse grupo.

Essa estrutura permite identificar tanto o volume de ocorrências quanto a proporção dos resultados em relação ao conjunto de registros classificados.

### 6.4. Benefícios

- Redução da quantidade de informações permanentemente exibidas.
- Contextualização dos resultados.
- Complementação dos gráficos.
- Disponibilização de indicadores quantitativos e percentuais.
- Facilidade de comparação entre categorias.
- Melhoria da experiência de utilização do relatório.

## 7. Navegação por drillthrough

### 7.1. Conceito

O drillthrough permite acessar páginas específicas de detalhamento a partir de elementos presentes nas visualizações do relatório.

O recurso foi utilizado para aprofundar o monitoramento dos resultados microbiológicos relacionados aos equipamentos, pisos e utensílios.

A navegação possibilita a transição entre uma visão consolidada e uma visão detalhada dos registros.

### 7.2. Estrutura de navegação

```mermaid
flowchart TD
    A[Swabs Geral UFO] --> B[Gráfico por grupo de coleta]
    B --> C[Menu de drillthrough]
    C --> D[Drill Equipamentos]
    C --> E[Drill Pisos]
    C --> F[Drill Utensílios]
    D --> G[Indicadores e rastreabilidade]
    E --> H[Indicadores e rastreabilidade]
    F --> I[Indicadores e rastreabilidade]
```

### 7.3. Procedimento de utilização

1. Acessar a página Swabs Geral UFO.
2. Localizar o gráfico de resultados por grupo de coleta.
3. Clicar com o botão direito sobre um elemento da visualização.
4. Acessar a opção de drillthrough.
5. Selecionar a página de detalhamento desejada.
6. Consultar os indicadores e registros disponíveis.
7. Aplicar as segmentações disponíveis na página de destino.

### 7.4. Contexto das páginas de destino

As páginas de detalhamento apresentam informações relacionadas aos respectivos grupos de coleta.

A disponibilidade de uma página no menu de drillthrough não significa necessariamente que o grupo selecionado na origem será utilizado como filtro na página de destino.

As configurações de transmissão e preservação dos filtros devem ser verificadas no modelo original durante eventuais manutenções.

## 8. Página Drill Equipamentos

### 8.1. Objetivo

Permitir o acompanhamento detalhado dos resultados microbiológicos relacionados aos equipamentos industriais.

### 8.2. Indicadores apresentados

- Quantidade de registros conformes.
- Quantidade de registros não conformes.
- Total de amostras classificadas.
- Percentual de presença.
- Percentual de ausência.

### 8.3. Recursos analíticos

- Comparativo dos resultados microbiológicos por equipamento.
- Segmentação temporal.
- Segmentação por linha de produção.
- Tabela de detalhamento das não conformidades.
- Identificação dos registros de RA, quando aplicável.

A página permite identificar equipamentos associados às ocorrências microbiológicas registradas e consultar as informações disponíveis para rastreabilidade.

## 9. Página Drill Pisos

### 9.1. Objetivo

Permitir o acompanhamento detalhado dos resultados microbiológicos relacionados às coletas realizadas nos pisos.

### 9.2. Indicadores apresentados

- Quantidade de registros conformes.
- Quantidade de registros não conformes.
- Total de amostras classificadas.
- Percentual de presença.
- Percentual de ausência.

### 9.3. Recursos analíticos

- Comparativo dos resultados por ponto de coleta.
- Segmentação temporal.
- Segmentação por linha de produção.
- Tabela de detalhamento das não conformidades.
- Identificação dos registros de RA, quando aplicável.

A visualização permite aprofundar a análise das ocorrências microbiológicas relacionadas aos pisos, considerando os registros disponíveis na fonte de dados.

## 10. Página Drill Utensílios

### 10.1. Objetivo

Permitir o acompanhamento detalhado dos resultados microbiológicos relacionados aos utensílios utilizados no processo industrial.

### 10.2. Indicadores apresentados

- Quantidade de registros conformes.
- Quantidade de registros não conformes.
- Total de amostras classificadas.
- Percentual de presença.
- Percentual de ausência.

### 10.3. Recursos analíticos

- Comparativo dos resultados microbiológicos por utensílio.
- Segmentação temporal.
- Contextualização pelo grupo de coleta.
- Tabela de detalhamento das não conformidades.
- Identificação dos registros de RA, quando aplicável.

A página utiliza um contexto específico para apresentação dos registros relacionados ao grupo Utensílio.

## 11. Tabelas de rastreabilidade

As páginas de detalhamento possuem tabelas destinadas à identificação das ocorrências de não conformidade.

### 11.1. Informações apresentadas

| Campo | Finalidade |
|---|---|
| Date | Referência temporal do registro |
| EQUIPAMENTO | Identificação do equipamento ou ponto de coleta |
| Qtd NC Swabs | Quantidade de registros não conformes |
| Nº DE RA (Quando aplicável) | Identificação do registro de RA |

A combinação desses campos permite contextualizar as ocorrências e facilitar a localização dos respectivos registros operacionais.

### 11.2. Finalidade operacional

As tabelas contribuem para:

- Identificação das datas das ocorrências.
- Localização dos equipamentos e pontos de coleta.
- Consulta aos registros não conformes.
- Identificação dos números de RA disponíveis.
- Apoio à investigação das ocorrências.
- Acompanhamento da rastreabilidade das informações.

O relatório não realiza automaticamente a abertura, investigação ou encerramento dos registros de RA.

## 12. Hierarquia das informações

A estrutura visual foi organizada em diferentes níveis de aprofundamento analítico.

| Nível | Contexto | Recursos |
|---|---|---|
| 1 | Visão consolidada | Cartões de indicadores |
| 2 | Análise comparativa | Gráficos de barras, rosca e linhas |
| 3 | Contextualização | Segmentações e tooltips |
| 4 | Detalhamento | Páginas de drillthrough |
| 5 | Rastreabilidade | Tabelas de não conformidades e RA |

Essa organização permite que o usuário avance da identificação de um resultado consolidado até a consulta das informações específicas relacionadas às ocorrências.

```mermaid
flowchart TD
    A[Indicadores consolidados] --> B[Comparação entre categorias]
    B --> C[Contextualização dos resultados]
    C --> D[Detalhamento dos grupos]
    D --> E[Rastreabilidade das ocorrências]
```

## 13. Interatividade

O relatório utiliza recursos interativos do Power BI para contextualização dos resultados.

Entre os recursos utilizados estão:

- Segmentações de dados.
- Contextos de filtragem.
- Tooltips.
- Drillthrough.
- Reutilização de medidas DAX.
- Atualização dinâmica dos indicadores conforme os filtros aplicáveis.

As medidas são recalculadas considerando o contexto analítico estabelecido pelas visualizações e pelos filtros.

A configuração individual das interações entre os elementos visuais deverá ser preservada ou validada durante alterações no relatório.

## 14. Padronização dos indicadores

Os indicadores foram organizados de forma a manter consistência visual entre os painéis gerais e as páginas de detalhamento.

A padronização contempla:

- Nomenclatura dos indicadores.
- Utilização das classificações microbiológicas.
- Aplicação das cores.
- Formatação percentual.
- Organização dos cartões.
- Reutilização das medidas DAX.
- Apresentação dos resultados conforme o contexto de análise.

As diferenças de precisão decimal entre cartões, gráficos e tooltips devem ser interpretadas considerando o arredondamento aplicado às visualizações.

## 15. Interpretação dos resultados

### 15.1. Quantidade e proporção

A interpretação dos resultados deve considerar simultaneamente as quantidades absolutas e os indicadores percentuais.

Grupos com maior quantidade de coletas podem apresentar maior quantidade de ocorrências sem necessariamente possuir maior percentual de presença microbiológica.

### 15.2. Contextos de classificação

Os indicadores de conformidade e os indicadores de presença e ausência devem ser interpretados separadamente.

A utilização de cores semelhantes para essas classificações constitui uma padronização visual e não estabelece equivalência entre os resultados.

### 15.3. Ausência de registros

Indicadores zerados podem representar ausência de ocorrências ou ausência de registros disponíveis para cálculo.

A apresentação visual de zero não comprova, isoladamente, a inexistência de contaminação ou a realização integral das análises previstas.

### 15.4. Comparação entre categorias

Os gráficos de linhas utilizados para comparação entre produtos, grupos e equipamentos possuem eixos categóricos.

Essas visualizações não devem ser interpretadas como séries temporais ou evidências de evolução cronológica dos resultados.

## 16. Manutenção das visualizações

Alterações nas visualizações devem considerar as dependências existentes entre os campos, medidas e configurações de navegação.

| Alteração | Possível impacto |
|---|---|
| Renomeação de campos | Comprometimento das referências utilizadas |
| Exclusão de medidas | Indisponibilidade dos indicadores |
| Alteração dos filtros | Modificação do contexto de análise |
| Alteração dos relacionamentos | Comprometimento da propagação dos filtros |
| Alteração das categorias | Fragmentação ou ausência de resultados |
| Alteração dos tooltips | Perda de informações complementares |
| Alteração do drillthrough | Comprometimento da navegação |
| Alteração dos filtros de página | Apresentação de resultados fora do contexto esperado |
| Alteração da formatação percentual | Interpretação incorreta dos valores |

A manutenção deve ser acompanhada de testes funcionais das páginas afetadas.

## 17. Validação das visualizações

Recomenda-se utilizar o seguinte checklist durante alterações no relatório:

- [ ] Cartões apresentam os resultados esperados.
- [ ] Indicadores quantitativos correspondem às fontes.
- [ ] Percentuais utilizam os denominadores corretos.
- [ ] Segmentações temporais funcionam corretamente.
- [ ] Filtros por mercado e análise funcionam corretamente.
- [ ] Filtros por linha de produção e grupo funcionam corretamente.
- [ ] Gráficos apresentam as categorias esperadas.
- [ ] Cores correspondem às classificações.
- [ ] Tooltips apresentam informações contextualizadas.
- [ ] Menu de drillthrough apresenta as páginas esperadas.
- [ ] Páginas de detalhamento apresentam os grupos correspondentes.
- [ ] Tabelas apresentam os registros de não conformidade esperados.
- [ ] Informações de RA estão disponíveis quando registradas na fonte.
- [ ] Contextos sem registros são interpretados adequadamente.
- [ ] Relatório publicado apresenta comportamento compatível com a versão validada.

## 18. Validação após a migração das fontes

A migração das bases para o Google Drive, prevista para janeiro de 2027, deverá ser acompanhada de testes das visualizações existentes.

A alteração das conexões não deverá comprometer a estrutura visual, desde que sejam preservados os campos, medidas e relacionamentos utilizados pelo relatório.

Deverão ser avaliados:

- Funcionamento dos painéis gerais.
- Integridade dos indicadores.
- Disponibilidade das categorias.
- Funcionamento das segmentações.
- Contextualização dos tooltips.
- Navegação por drillthrough.
- Filtros das páginas de detalhamento.
- Informações de rastreabilidade.
- Consistência entre os resultados anteriores e posteriores à migração.

## 19. Possibilidades de evolução

Como oportunidades de aprimoramento da experiência analítica, destacam-se:

- Desenvolvimento de uma página de visão geral integrada.
- Implementação de análises de tendência temporal.
- Comparativos entre períodos.
- Indicadores de reincidência por equipamento.
- Comparação percentual entre linhas de produção.
- Utilização de gráficos de barras para comparações categóricas.
- Indicadores de representatividade das coletas.
- Diferenciação visual entre ausência de ocorrências e ausência de dados.
- Indicadores de registros incompletos.
- Monitoramento de não conformidades sem RA, quando aplicável.
- Exibição da data da última atualização.
- Desenvolvimento de uma página específica de qualidade dos dados.
- Avaliação da acessibilidade visual e do contraste entre as classificações.
- Utilização de títulos dinâmicos conforme os filtros selecionados.

Essas funcionalidades representam propostas de evolução e não recursos implementados na versão atual.

## 20. Evidências visuais

As evidências do projeto poderão ser organizadas em um diretório específico do repositório.

Estrutura sugerida:

```text
imagens/
├── salmonella-geral-ufo.png
├── swabs-geral-ufo.png
├── tooltip-swabs.png
├── menu-drillthrough.png
├── drill-equipamentos.png
├── drill-pisos.png
├── drill-utensilios.png
└── modelo-semantico.png
```

A publicação das evidências deverá respeitar os requisitos de confidencialidade da organização.

Imagens destinadas à divulgação pública deverão ser previamente autorizadas ou anonimizadas, evitando a exposição de resultados microbiológicos reais, identificadores operacionais, registros de RA e informações industriais confidenciais.

## 21. Considerações finais

A estrutura visual do BI de Monitoramento Microbiológico UFO permite a apresentação consolidada dos resultados laboratoriais e o aprofundamento das análises relacionadas aos produtos e pontos de coleta.

A utilização de cartões, gráficos, segmentações, tooltips e drillthrough estabelece diferentes níveis de acesso às informações, facilitando a interpretação dos indicadores e a rastreabilidade das ocorrências.

A continuidade do projeto depende da preservação das medidas, dos relacionamentos, das configurações de filtragem e da integridade das fontes de dados.

A evolução das visualizações deverá priorizar a clareza das informações, a consistência dos indicadores e a correta interpretação dos resultados microbiológicos.
