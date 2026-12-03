# 01 — Contextualização do Projeto

## 1. Contexto operacional

O projeto de Business Intelligence foi desenvolvido para atender às necessidades de monitoramento microbiológico da UFO, considerando as análises laboratoriais realizadas nos produtos e nos pontos de coleta relacionados ao processo industrial.

As informações utilizadas no monitoramento são provenientes de planilhas Excel destinadas ao registro e controle dos resultados laboratoriais.

A construção do BI buscou aproveitar as bases de dados existentes, transformando os registros operacionais em informações analíticas que facilitassem o acompanhamento dos indicadores de qualidade.

## 2. Problemática

A estrutura original das bases de dados foi desenvolvida prioritariamente para preenchimento, controle operacional e consulta manual das informações.

Embora as planilhas atendam às necessidades de registro, apresentam limitações relacionadas à integração, atualização e análise consolidada dos dados.

Entre os principais desafios identificados estão:

- Dependência de arquivos Excel armazenados em unidade de rede.
- Necessidade de consulta individual às bases de dados.
- Dependência da padronização do preenchimento.
- Dificuldade de visualização consolidada dos resultados microbiológicos.
- Necessidade de detalhamento das ocorrências de não conformidade.
- Dependência da infraestrutura local para atualização dos dados.
- Sensibilidade a alterações estruturais nas planilhas de origem.

## 3. Proposta de solução

Desenvolvimento de uma solução de Business Intelligence utilizando Power BI, integrando as bases de análises microbiológicas de produtos e swabs em um único relatório.

A solução foi estruturada para permitir diferentes níveis de análise, desde o acompanhamento consolidado dos indicadores até o detalhamento dos pontos de coleta e registros de não conformidade.

O desenvolvimento considerou a estrutura das bases existentes, preservando o funcionamento dos controles operacionais e estabelecendo uma camada de tratamento e análise por meio do Power Query e das medidas DAX.

## 4. Escopo do projeto

### 4.1. Monitoramento microbiológico de produtos

A primeira frente contempla o acompanhamento das análises de Salmonella spp. e Enterobactérias realizadas nos produtos da UFO.

O monitoramento considera:

- Quantidade de registros classificados como conformes e não conformes.
- Percentuais de conformidade e não conformidade.
- Resultados de presença e ausência de Salmonella.
- Distribuição dos resultados por produto.
- Comparativo por tipo de análise.
- Segmentação por período e mercado.

### 4.2. Monitoramento microbiológico de swabs

A segunda frente contempla o acompanhamento dos resultados microbiológicos obtidos por meio das coletas de swabs.

Os registros são analisados considerando as linhas de produção, os grupos de coleta e os respectivos pontos ou equipamentos.

Os grupos contemplados são:

- Equipamentos.
- Pisos.
- Utensílios.
- Botas.
- Caminhões.
- Mãos.

A solução permite identificar a distribuição das ocorrências microbiológicas entre os diferentes grupos e aprofundar a análise por meio de páginas específicas de detalhamento.

## 5. Rastreabilidade das não conformidades

Foram desenvolvidas páginas de detalhamento destinadas ao acompanhamento dos resultados microbiológicos de equipamentos, pisos e utensílios.

Essas páginas permitem relacionar os resultados de não conformidade aos respectivos registros operacionais, considerando:

- Data da coleta.
- Identificação do equipamento ou ponto de coleta.
- Quantidade de não conformidades.
- Número da RA, quando aplicável.

A disponibilização dessas informações facilita a consulta aos registros e auxilia na investigação das ocorrências identificadas.

O BI atua como ferramenta de acompanhamento e rastreabilidade, não substituindo os procedimentos de investigação, tratamento e registro das não conformidades.

## 6. Objetivos específicos

- Centralizar a visualização dos resultados microbiológicos.
- Facilitar o acompanhamento dos indicadores de qualidade.
- Disponibilizar informações quantitativas e percentuais.
- Identificar grupos e pontos de coleta com ocorrências microbiológicas.
- Facilitar a comparação entre linhas de produção.
- Melhorar a rastreabilidade dos resultados não conformes.
- Padronizar a lógica de cálculo dos indicadores.
- Reduzir a necessidade de consolidação manual das informações.
- Preparar a solução para uma futura arquitetura de dados em nuvem.

## 7. Premissas do desenvolvimento

O desenvolvimento do projeto considerou as seguintes premissas:

- Utilização das bases de dados operacionais existentes.
- Preservação da estrutura original das fontes.
- Separação dos contextos de cálculo de conformidade e de presença ou ausência.
- Padronização das medidas DAX entre os painéis.
- Utilização de relacionamentos ativos e unidirecionais.
- Aplicação de recursos de segmentação, tooltips e drillthrough.
- Dependência da qualidade dos registros inseridos nas fontes de dados.

## 8. Cenário atual

O relatório encontra-se publicado no Power BI Service, utilizando arquivos Microsoft Excel como fontes de dados.

A infraestrutura de atualização utiliza as modalidades Standard e Personal Mode do On-premises Data Gateway.

As atualizações são realizadas manualmente, permanecendo condicionadas à disponibilidade da infraestrutura local e à integridade das fontes de dados.

## 9. Perspectivas de evolução

Está prevista para janeiro de 2027 a migração das bases de dados para o Google Drive.

A alteração da infraestrutura tem como objetivo possibilitar a evolução do projeto para uma arquitetura baseada em fontes de dados em nuvem, reduzindo a dependência dos recursos locais.

Após a migração, deverão ser realizadas adequações nas conexões, validações dos indicadores e testes de atualização.

A automatização das atualizações dependerá da configuração e validação da nova infraestrutura.

## 10. Contribuição para a gestão da qualidade

O projeto representa uma evolução na forma de acompanhamento das informações microbiológicas, disponibilizando uma estrutura centralizada de análise e monitoramento.

Além da apresentação dos indicadores, a solução contribui para a identificação de necessidades de melhoria relacionadas à estrutura, à padronização e à governança das bases de dados.

A confiabilidade das informações apresentadas permanece diretamente relacionada à integridade, à consistência e à representatividade dos registros operacionais.
