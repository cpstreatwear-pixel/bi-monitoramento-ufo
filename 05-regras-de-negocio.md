# 05 — Regras de Negócio

## 1. Visão geral

As regras de negócio do BI de Monitoramento Microbiológico UFO estabelecem os critérios utilizados para contabilização, classificação, apresentação e interpretação dos resultados provenientes das bases de análises microbiológicas de produtos e swabs.

A definição dessas regras tem como objetivo garantir a consistência dos indicadores, facilitar a manutenção do modelo semântico e estabelecer requisitos para a continuidade do projeto.

As regras estão diretamente relacionadas à estrutura das fontes de dados, às medidas DAX, aos relacionamentos e aos contextos de filtragem das visualizações.

## 2. Classificação das regras de negócio

As regras foram organizadas nos seguintes grupos:

- Classificação microbiológica.
- Contabilização dos registros.
- Cálculo dos indicadores.
- Segmentação temporal.
- Identificação dos produtos.
- Identificação dos pontos de coleta.
- Rastreabilidade das não conformidades.
- Qualidade e integridade dos dados.
- Atualização das informações.
- Manutenção das fontes de dados.

## 3. Regras de classificação microbiológica

### RN-001 — Classificação de conformidade

Os indicadores de conformidade devem considerar os valores registrados nos campos específicos de classificação das bases operacionais.

| Classificação | Significado |
|---|---|
| C | Conforme |
| NC | Não conforme |

Campos utilizados:

- Salmonella: RESULTADO (C/NC).
- Swabs: RESUTADO (C/NC).

Registros que não apresentem uma dessas classificações não integram diretamente os indicadores de conformidade e não conformidade.

### RN-002 — Classificação dos resultados qualitativos

Os indicadores de presença e ausência devem considerar os valores registrados no campo RESULTADO LAUDO.

| Classificação | Significado |
|---|---|
| AUSÊNCIA | Resultado qualitativo de ausência |
| PRESENÇA | Resultado qualitativo de presença |

A interpretação microbiológica deve respeitar o tipo de análise associado ao registro.

### RN-003 — Independência das classificações

Os indicadores de conformidade e os indicadores de presença e ausência possuem critérios de contabilização independentes.

Não deve ser estabelecida automaticamente uma equivalência entre:

- Conforme e ausência.
- Não conforme e presença.

A classificação de conformidade deve respeitar os critérios microbiológicos aplicáveis a cada análise.

### RN-004 — Diferenciação dos tipos de análise

A base Salmonella contempla registros relacionados às análises de Salmonella spp. e Enterobactérias.

Os resultados devem ser interpretados considerando as características e os critérios aplicáveis a cada tipo de análise.

Os indicadores de conformidade podem contemplar ambos os tipos de análise, enquanto os indicadores específicos de detecção de Salmonella devem considerar o contexto correspondente.

Os limites microbiológicos e critérios laboratoriais de aceitação não são definidos pelo BI.

## 4. Regras de contabilização

### RN-005 — Unidade de contabilização

A contabilização dos resultados é realizada por meio da função COUNTROWS.

Cada linha que atende aos critérios estabelecidos pelas medidas representa um registro contabilizado.

A quantidade de registros não deve ser interpretada automaticamente como quantidade de amostras físicas únicas.

### RN-006 — Total de registros classificados

O total de registros classificados deve corresponder à soma dos registros conformes e não conformes.

```text
Total classificado = C + NC
```

Registros sem classificação válida não integram esse total.

### RN-007 — Total de resultados qualitativos

O total utilizado para cálculo dos indicadores de presença e ausência deve corresponder à soma dos registros classificados nesses dois grupos.

```text
Total qualitativo = AUSÊNCIA + PRESENÇA
```

Resultados que não correspondam a essas classificações não integram o denominador.

### RN-008 — Independência dos totais

O total de registros classificados quanto à conformidade pode apresentar diferenças em relação ao total de resultados qualitativos.

Essas diferenças devem ser avaliadas considerando:

- Tipo de análise.
- Contexto de filtragem.
- Classificações existentes.
- Preenchimento dos registros.
- Critérios microbiológicos aplicáveis.

A divergência entre os totais não caracteriza, isoladamente, uma falha de cálculo.

## 5. Regras de cálculo dos indicadores

### RN-009 — Percentual de conformidade

```text
% Conformidade = C / (C + NC)
```

O indicador representa a proporção de registros conformes em relação ao total de registros classificados.

### RN-010 — Percentual de não conformidade

```text
% Não conformidade = NC / (C + NC)
```

O indicador representa a proporção de registros não conformes em relação ao total de registros classificados.

### RN-011 — Percentual de ausência

```text
% Ausência = AUSÊNCIA / (AUSÊNCIA + PRESENÇA)
```

### RN-012 — Percentual de presença

```text
% Presença = PRESENÇA / (AUSÊNCIA + PRESENÇA)
```

### RN-013 — Complementaridade dos percentuais

Quando houver registros classificados no respectivo contexto, os indicadores complementares deverão totalizar 100%.

```text
% Conformidade + % Não conformidade = 100%

% Ausência + % Presença = 100%
```

Eventuais diferenças de apresentação podem ocorrer em razão do arredondamento dos valores.

### RN-014 — Tratamento de divisão por zero

As medidas percentuais utilizam a função DIVIDE, retornando zero quando o denominador não permite a realização do cálculo.

O retorno de zero constitui um tratamento matemático da medida e não representa necessariamente uma condição microbiológica satisfatória.

### RN-015 — Interpretação de resultados zerados

A apresentação de zero em determinado indicador pode estar relacionada a:

- Ausência de ocorrências.
- Ausência de registros disponíveis.
- Registros ainda não preenchidos.
- Ausência de classificações válidas.
- Filtros que não possuem registros correspondentes.

A interpretação deve considerar a quantidade de registros disponíveis e o contexto de análise.

## 6. Regras de segmentação temporal

### RN-016 — Referência temporal das análises de produtos

A tabela Salmonella utiliza o campo DATA DE PRODUÇÃO como referência para relacionamento com a dimensão Calendario.

Os filtros temporais baseados nessa dimensão representam a data de produção dos produtos analisados.

### RN-017 — Referência temporal das análises de swabs

A tabela Swabs utiliza o campo DATA DA COLETA como referência para relacionamento com a dimensão Calendario.

Os filtros temporais baseados nessa dimensão representam a data de realização das coletas.

### RN-018 — Diferenciação dos eventos temporais

Embora as tabelas compartilhem a mesma dimensão temporal, suas datas de referência representam eventos operacionais distintos.

Uma comparação entre os painéis deve considerar essa diferença.

### RN-019 — Cobertura do calendário

A dimensão Calendario deverá contemplar todo o intervalo de datas utilizado pelas tabelas fato.

Registros com datas ausentes, inválidas ou não contempladas pela dimensão temporal podem apresentar limitações de segmentação.

A cobertura do calendário deverá ser revisada durante a inclusão de novos períodos.

## 7. Regras relacionadas aos produtos

### RN-020 — Identificação dos produtos

A identificação dos produtos deve respeitar a nomenclatura utilizada nas bases operacionais e nas tabelas auxiliares.

O campo PRODUTO da tabela Salmonella é utilizado nos relacionamentos com as tabelas:

- Códigos.
- Produtos Descrição.

### RN-021 — Padronização cadastral

As descrições dos produtos devem permanecer consistentes entre as tabelas relacionadas.

Alterações de nomenclatura, abreviações ou descrições divergentes podem comprometer a integridade referencial e a propagação dos filtros.

### RN-022 — Segmentação por mercado

Os registros de análises de produtos podem ser segmentados conforme o mercado informado na base operacional.

O preenchimento desse campo deve representar corretamente a classificação comercial associada ao registro.

### RN-023 — Informações de destino

A base Salmonella contempla os campos MERCADO e PAÍS DESTINO.

Essas informações devem ser preservadas durante alterações estruturais e migrações das fontes.

O BI utiliza as informações registradas, não realizando automaticamente a validação dos requisitos microbiológicos específicos de cada mercado ou país.

## 8. Regras relacionadas aos swabs

### RN-024 — Identificação da linha de produção

Os registros de swabs devem possuir identificação consistente da linha de produção correspondente.

As categorias identificadas no painel incluem:

- Linha de Víscera.
- Linha de Pena.
- UFO.

A classificação deve respeitar a estrutura operacional adotada na base de dados.

### RN-025 — Classificação dos grupos de coleta

Os registros devem ser classificados conforme o grupo de coleta correspondente.

| Grupo | Contexto de monitoramento |
|---|---|
| Equipamento | Equipamentos industriais |
| Swab Piso | Pisos |
| Utensílio | Utensílios operacionais |
| Bota | Botas |
| Caminhão | Caminhões |
| Mãos | Mãos |

A nomenclatura dos grupos deve permanecer compatível com os filtros e as páginas de detalhamento.

### RN-026 — Identificação dos pontos de coleta

Os campos PONTO e EQUIPAMENTO devem representar adequadamente a identificação dos locais ou objetos submetidos às coletas microbiológicas.

Descrições divergentes para um mesmo equipamento podem ocasionar fragmentação dos resultados nas visualizações.

### RN-027 — Detalhamento dos grupos

O relatório possui páginas específicas de detalhamento para:

- Equipamentos.
- Pisos.
- Utensílios.

As páginas utilizam medidas relacionadas à tabela Swabs, contextualizadas conforme os filtros aplicáveis.

### RN-028 — Preservação do contexto de análise

A navegação entre o painel geral e as páginas de detalhamento deve apresentar informações compatíveis com o grupo de coleta correspondente.

Alterações nos filtros das páginas ou nas configurações de drillthrough devem ser acompanhadas de testes de navegação e conferência dos indicadores.

## 9. Regras de rastreabilidade

### RN-029 — Identificação dos registros laboratoriais

Os campos de identificação laboratorial devem ser preservados nas fontes de dados.

Entre os principais campos estão:

- Laboratório.
- Lacre.
- Código de análise.
- Protocolo.
- Data de referência.
- Horário da coleta.

Essas informações contribuem para a identificação e a rastreabilidade dos registros.

### RN-030 — Registro de RA

Os registros de não conformidade devem contemplar a identificação da RA quando aplicável, conforme os procedimentos operacionais vigentes.

Campos disponíveis:

- Salmonella: N° RA (EM CASO DE RESULTADO NC).
- Swabs: Nº DE RA (Quando aplicável).

A ausência do número de RA deve ser avaliada considerando a aplicabilidade do registro e os procedimentos internos.

### RN-031 — Rastreabilidade nas páginas de detalhamento

As tabelas das páginas de detalhamento dos swabs apresentam informações relacionadas às ocorrências de não conformidade.

Os campos utilizados incluem:

- Data.
- Equipamento ou ponto de coleta.
- Quantidade de registros não conformes.
- Número de RA, quando aplicável.

A disponibilidade dessas informações depende do preenchimento da base operacional.

### RN-032 — Independência entre monitoramento e tratamento

O BI atua como ferramenta de monitoramento e rastreabilidade das informações.

A solução não substitui:

- A investigação das ocorrências.
- A avaliação técnica dos resultados laboratoriais.
- A abertura dos registros de RA.
- A definição das ações corretivas.
- A avaliação da eficácia das ações.
- Os procedimentos de liberação ou retenção de produtos.

## 10. Regras de qualidade dos dados

### RN-033 — Padronização das classificações

Os campos utilizados nas medidas DAX devem apresentar classificações compatíveis com os critérios de cálculo.

Valores esperados:

```text
C
NC
AUSÊNCIA
PRESENÇA
```

Variações de escrita, caracteres adicionais e valores não padronizados podem comprometer a contabilização dos registros.

### RN-034 — Preenchimento dos campos essenciais

Os registros devem apresentar preenchimento suficiente para identificação, classificação e contextualização das análises.

Entre os campos relevantes estão:

- Data de referência.
- Produto ou identificação do ponto de coleta.
- Tipo de análise.
- Resultado do laudo.
- Classificação de conformidade.
- Linha de produção, quando aplicável.
- Grupo de coleta, quando aplicável.
- Identificadores de rastreabilidade.

A obrigatoriedade de cada campo deve respeitar os procedimentos operacionais e as características da análise.

### RN-035 — Integridade dos campos numéricos

Os campos definidos como números inteiros devem possuir valores compatíveis com a tipagem estabelecida no Power Query.

A inserção de caracteres especiais ou informações textuais pode ocasionar erros de conversão.

### RN-036 — Integridade dos campos temporais

As datas e os horários devem possuir valores compatíveis com os tipos de dados definidos nas consultas.

Datas incorretas podem comprometer a segmentação temporal e a interpretação dos indicadores.

### RN-037 — Controle de duplicidades

A duplicação indevida de registros pode ocasionar aumento artificial das quantidades contabilizadas.

As consultas principais apresentadas não possuem etapas específicas de remoção de duplicidades.

O controle deve considerar a granularidade da base e a possibilidade de existência legítima de múltiplas análises relacionadas à mesma amostra.

### RN-038 — Representatividade das informações

Os indicadores representam os registros disponíveis nas fontes de dados e contemplados pelos critérios de cálculo.

A ausência de preenchimento pode comprometer a representatividade dos resultados.

O BI não comprova automaticamente que todas as coletas ou análises previstas foram realizadas.

### RN-039 — Consistência entre os campos de resultado

A classificação de conformidade e o resultado do laudo devem respeitar os critérios técnicos aplicáveis ao tipo de análise.

Eventuais divergências devem ser avaliadas conforme os requisitos microbiológicos e os procedimentos internos.

As consultas principais apresentadas não possuem validação automática dessa consistência.

## 11. Regras de integridade estrutural

### RN-040 — Preservação dos nomes das colunas

Os nomes das colunas utilizadas nas consultas, medidas e relacionamentos devem ser preservados.

A nomenclatura original inclui particularidades de escrita, como o campo RESUTADO (C/NC) da tabela Swabs.

Alterações devem ser acompanhadas da revisão das referências existentes no modelo semântico.

### RN-041 — Estrutura da planilha Salmonella

A consulta Salmonella depende da organização física da planilha de origem.

O processo utiliza:

- Promoção inicial de cabeçalhos.
- Tipagem preliminar.
- Remoção de oito linhas.
- Promoção dos cabeçalhos efetivos.
- Tipagem definitiva.

Alterações na posição dos cabeçalhos ou nas linhas superiores devem ser acompanhadas de revisão do Power Query.

### RN-042 — Estrutura da tabela Swabs

A consulta Swabs utiliza a tabela estruturada DADOSGERAL.

Os novos registros devem ser inseridos dentro dos limites dessa tabela.

Registros inseridos fora da estrutura podem não ser importados pelo Power Query.

### RN-043 — Integridade dos relacionamentos

Os campos utilizados nos relacionamentos devem possuir tipos de dados compatíveis e valores consistentes.

As tabelas dimensionais devem preservar a unicidade dos campos utilizados no lado um dos relacionamentos.

## 12. Regras de atualização

### RN-044 — Disponibilidade das fontes

A atualização do modelo depende da disponibilidade dos arquivos de origem e das permissões de acesso.

Alterações nos caminhos ou nomes dos arquivos podem ocasionar falhas de conexão.

### RN-045 — Disponibilidade da infraestrutura

A arquitetura atual depende da infraestrutura de gateway para acesso às fontes armazenadas em unidade de rede.

A indisponibilidade do gateway configurado pode comprometer a atualização do modelo semântico.

### RN-046 — Atualização manual

As atualizações são realizadas manualmente na configuração atual do projeto.

A publicação do relatório não garante que as informações apresentadas correspondam aos registros mais recentes das fontes.

### RN-047 — Validação da atualização

Após a atualização, recomenda-se verificar:

- Status da atualização.
- Disponibilidade dos registros mais recentes.
- Integridade dos indicadores.
- Funcionamento dos filtros.
- Ausência de erros nas consultas.
- Consistência dos resultados apresentados.

Uma atualização concluída com sucesso não comprova, isoladamente, a integridade dos dados de origem.

## 13. Regras para migração das fontes

### RN-048 — Planejamento da migração

Está prevista para janeiro de 2027 a migração das bases operacionais para o Google Drive.

A migração deverá considerar a compatibilidade das novas fontes com o modelo semântico existente.

### RN-049 — Preservação da estrutura

Durante a migração, deverão ser preservados:

- Nomes das colunas.
- Campos utilizados nas medidas.
- Campos utilizados nos relacionamentos.
- Classificações microbiológicas.
- Identificadores dos registros.
- Informações de rastreabilidade.
- Tipos de dados compatíveis.

### RN-050 — Validação comparativa

Antes e depois da migração, deverão ser comparados:

- Quantidade de registros.
- Totais de conformidade.
- Totais de não conformidade.
- Quantidades de presença e ausência.
- Indicadores percentuais.
- Distribuição dos resultados por produto.
- Distribuição dos resultados por linha de produção.
- Distribuição dos resultados por grupo.
- Registros de RA.

A comparação deverá utilizar o mesmo conjunto de dados e os mesmos contextos de filtragem.

### RN-051 — Configuração das atualizações automáticas

A implementação das atualizações automáticas dependerá da configuração das novas conexões, credenciais e recursos disponíveis no Power BI Service.

A funcionalidade deverá ser considerada implementada somente após a realização dos testes correspondentes.

## 14. Matriz de criticidade

A classificação abaixo representa uma avaliação técnica qualitativa dos impactos potenciais sobre o funcionamento do BI.

| Ocorrência | Criticidade proposta | Impacto potencial |
|---|---|---|
| Classificação microbiológica incorreta | Crítica | Interpretação incorreta dos resultados |
| Resultado associado ao tipo de análise incorreto | Crítica | Distorção dos indicadores microbiológicos |
| Registros não preenchidos | Alta | Sub-representação das análises |
| Duplicidade indevida | Alta | Distorção quantitativa |
| Falha de atualização | Alta | Apresentação de informações desatualizadas |
| Alteração dos cabeçalhos | Alta | Falha nas consultas |
| Alteração dos relacionamentos | Alta | Comprometimento da filtragem |
| Registros fora da tabela estruturada | Alta | Ausência de informações no modelo |
| Ausência de RA quando aplicável | Alta | Comprometimento da rastreabilidade |
| Divergência na nomenclatura dos equipamentos | Média | Fragmentação dos indicadores |
| Inconsistência de mercado | Média | Segmentação comercial incorreta |
| Erros de formatação visual | Baixa | Comprometimento da apresentação |

A criticidade proposta refere-se ao impacto sobre o BI e não substitui a classificação de riscos microbiológicos ou de segurança dos alimentos estabelecida pela organização.

## 15. Controles preventivos recomendados

Como possibilidades de evolução, recomenda-se avaliar a implementação dos seguintes controles:

- Validação de campos obrigatórios.
- Listas padronizadas de classificação.
- Identificação de registros duplicados.
- Monitoramento de resultados sem classificação.
- Identificação de não conformidades sem RA, quando aplicável.
- Validação de consistência entre resultado e classificação.
- Monitoramento de falhas de atualização.
- Controle de alterações estruturais.
- Conferência da representatividade das análises.
- Identificação de registros não contemplados pelos indicadores.
- Monitoramento da data da última atualização.

Esses controles constituem recomendações de melhoria e não representam funcionalidades integralmente implementadas na versão atual.

## 16. Responsabilidade sobre as informações

A confiabilidade dos indicadores depende da atuação integrada entre as atividades de registro, manutenção das fontes, gestão dos resultados laboratoriais e manutenção técnica do BI.

O modelo semântico processa as informações disponíveis conforme as regras de cálculo estabelecidas.

A correção de inconsistências operacionais deve ocorrer preferencialmente nas fontes de dados, preservando a rastreabilidade e a integridade dos registros originais.

Alterações nas regras microbiológicas devem ser avaliadas pelos responsáveis técnicos antes de sua incorporação ao modelo.

## 17. Considerações finais

As regras de negócio estabelecem os critérios necessários para a manutenção, interpretação e evolução do BI de Monitoramento Microbiológico UFO.

A separação dos contextos de cálculo, a preservação da integridade estrutural e a padronização dos registros constituem elementos fundamentais para a confiabilidade dos indicadores.

A evolução do projeto deverá considerar não apenas a automatização das atualizações, mas também a implementação de mecanismos preventivos de controle da qualidade dos dados.

A automatização do processamento não elimina a necessidade de validação das informações utilizadas como fonte.
