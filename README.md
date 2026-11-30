# ANÁLISE EXPLORATÓRIA DE GERAÇÃO DE ENERGIA SOLAR FOTOVOLTAICA
> ## Equipe Ohms ⌨️
> Maria Eduarda de Sousa do Nascimento, Ruan Henrique Pinto Coelho e Tiago Cardoso Ferreira.

Este projeto foi desenvolvido como parte do Programa Trilhas - Trilha de Ciência de Dados. com o objetivo de investigar o comportamento da geração de energia solar fotovoltaica durante um mês, foi utilizado a linguagem de programação Python e técnicas de análise exploratória de dados (EAD).

A análise utiliza registro (horários) de agosto de 2025 para explorar os padrões de geração ao longo do dia, comparar o desempenho entre diferentes datas e observar como os estados operacionais do sistema (online, stand by e offline) se relacionam com a geração diária.

## OBJETIVOS DO PROJETO
- Conhecer e avaliar a qualidade da base de dados antes de iniciar a análise.
- Investigar os horários de maior e menor geração fotovoltaica.
- Identificar os dias com maiores e menores valores de geração.
- Observar a ocorrência dos estados "Stand By" e "Offline" ao longo do mês.
- Comparar a geração diária de dias em operação normal com dias que registraram "Offline" ou "Stand By".
- Aplicar um teste estático para avaliar se a diferença observada entre os grupos é significativa.

## BASE DE DADOS

A base utilizada foi _geração de energia mensal de agosto de 2025_, abrangendo leituras horárias entre 06h e 17h. Foram usadas _372 observações_, distribuídas em quatro colunas:

| Coluna | Descrição |
|---|---|
| `Number` | Identificador sequencial do registro |
| `Time` | Data e horário da leitura |
| `Working State` | Estado operacional registrado (`Online`, `Standby` ou `Offline`) |
| `PV(W)` | Potência fotovoltaica registrada, em Watts (W) |

A escolha dessa base permite explorar tanto a variação temporal da geração quanto os registros de operação do sistema durante o mês.

## FERRAMENTAS E BIBLIOTECAS

1. Python -> Linguagem utilizada para tratamento, análise e exploração dos dados.
2. Google Colab -> Ambiente de desenvolvimento do notebook.
3. Pandas -> Leitura, organização, agrupamento e análise dos dados.
4. NumPy -> Operações numéricas e criação de classificações.
5. Matplotlib -> Construção e personalização de gráficos.
6. Seaborn -> Visualizações Estatísticas.
7. SciPy -> Aplicação do teste estatístico t de Welch.

# ANÁLISE E SEUS PROCEDIMENTOS

## CARREGAMENTO E RECONHECIMENTO DOS DADOS

A planilha foi importada com Pandas. Inicialmente, foram examinadas suas dimensões, colunas, tipos de dados e primeiras observações para entender a estrutura dos registros.

## VERIFICAÇÃO DA QUALIDADE

Foram investigados valores ausentes, registro duplicados e categorias existentes na coluna _"Working State"_.

Essa verificação identificou:
- Nenhum valor ausente.
- Nenhuma linha duplicada.
- Categorias operacionais padronizadas (Online. Stand By e Offline).

## ESTATÍSTICA DESCRITIVA

Foram calculadas medidas de tendência central e dispersão para a potência registrada, incluindo média, mediana, moda, mínimo, máximo, amplitude, variância, desvio padrão, coeficiente de variação e quartis. Também foram construídas tabelas de frequência para os estados operacionais e para faixas de potência, permitindo observar a distribuição dos valores registrados.

## ANÁLISE POR HORÁRIO

Os registros foram agrupados por hora para comparar a potência média, mediana e máxima ao longo do período diário. A análise buscou identificar a faixa horária de maior geração e observar a distribuição da produção durante o dia.

## ANÁLISE POR DIA

Os dados foram agrupados por data para avaliar os resultados diários. Foram explorados os melhores e piores dias em relação aos picos de potência e à energia diária estimada, além da presença de ocorrências operacionais.

## AS VISUALIZAÇÕES

Foram elaborados gráficos para facilitar a identificação de padrões e variações:
- Histograma: distribuição dos valores de potência;
- Boxplot por hora: dispersão e possíveis valores atípicos de potência em cada horário;
- Gráfico de barras: energia diária estimada, com referência à média do mês;
- Mapa de calor (heatmap): distribuição da geração por dia e horário;
- Comparação por boxplot: energia diária nos grupos de dias 100% Online e dias com Offline / Stand By.

## A COMPARAÇÃO ENTRE ESTADOS OPERACIONAIS

Os dias foram separados em dois grupos:
- 100% Online: dias sem registros de Offline ou Stand By;
- Com Offline / Stand By: dias em que ocorreu ao menos um registro em um desses estados.
A energia diária estimada dos dois grupos foi comparada por meio de estatísticas descritivas e gráficos.

## TESTE DE HIPÓTESE

Foi aplicado o teste t para duas amostras independentes de Welch, que permite comparar as médias dos grupos sem assumir que suas variâncias são iguais.

Hipóteses consideradas:
- H₀ (hipótese nula): não há diferença entre as médias de geração diária dos dois grupos;
- H₁ (hipótese alternativa): existe diferença entre as médias de geração diária dos dois grupos.
O nível de significância adotado foi de 5% (α = 0,05). A interpretação foi feita a partir do valor-p obtido, considerando também o tamanho limitado da amostra e as variáveis que não estão disponíveis na base.

# PRINCIPAIS RESULTADOS

## COMPORTAMENTO AO LONGO DO DIA

A geração apresentou crescimento a partir das primeiras leituras da manhã, atingindo seus maiores valores próximo ao meio-dia e diminuindo posteriormente.
- O horário com maior potência média foi 12h, com aproximadamente 86,7 kW;
- Entre 11h e 13h, concentrou-se aproximadamente 44,1% da geração registrada no mês.
Esse padrão é compatível com a variação da disponibilidade de luz solar ao longo do dia.

### Desempenho diário

Considerando a energia diária estimada a partir dos registros:
- Melhor dia: 29/08/2025, com 755,33 kWh;
- Pior dia: 19/08/2025, com 303,21 kWh;
- Média diária no período: aproximadamente 574,11 kWh;
- Energia total estimada no mês: aproximadamente 17.797,52 kWh.
Os picos de potência também apresentaram variação considerável entre as datas, mostrando que a geração não foi uniforme ao longo do mês.

### ESTADOS OPERACIONAIS

| Estado | Registros | Percentual aproximado |
|---|---:|---:|
| `Online` | 361 | 97,04% |
| `Stand By` | 6 | 1,61% |
| `Offline` | 5 | 1,34% |
| **Total** | **372** | **100%** |

Os registros de Stand By ocorreram no início da manhã ou no fim da tarde, enquanto os eventos Offline observados ocorreram em horários de maior potencial de geração. Isso chama atenção para a importância de investigar interrupções durante períodos de maior disponibilidade solar.

### COMPARAÇÃO ENTRE DIAS COM E SEM OCORRÊNCIAS

Na comparação dos grupos, os dias com registros de Offline ou Standby apresentaram geração diária média menor:
| Grupo | Número de dias | Média de energia diária estimada |
|---|---:|---:|
| 100% `Online` | 25 | 608,14 kWh |
| Com `Offline`/`Stand By` | 6 | 432,32 kWh |
A diferença entre as médias foi de aproximadamente _175,82 kWh por dia_, menor no grupo que registrou ocorrências operacionais.

O teste t de Welch apresentou valor-p = 0,0092. Como esse resultado é menor que o nível de significância de 0,05, rejeitou-se a hipótese nula de igualdade das médias. Portanto, neste conjunto de dados, houve evidência estatística de diferença na geração diária entre os grupos — e o grupo com ocorrências apresentou menor média.

> Limitação importante: esse resultado indica associação entre os estados operacionais registrados e a geração diária, mas não demonstra que as ocorrências, isoladamente, causaram toda a redução. A base não inclui variáveis meteorológicas, como irradiância, nebulosidade ou temperatura, nem informações sobre os motivos técnicos das paradas.

# CONCLUSÃO

A análise dos dados de agosto de 2025 permitiu identificar padrões claros na geração fotovoltaica ao longo do dia e do mês. A produção se concentrou principalmente no período próximo ao meio-dia, com a faixa entre 11h e 13h representando cerca de 44,1% da geração registrada. O sistema permaneceu em estado Online na maior parte das observações, aproximadamente 97,04%, indicando alta disponibilidade operacional no período analisado.

Apesar dessa predominância de operação normal, os dias que apresentaram registros de Offline ou Standby tiveram uma geração média diária inferior à dos dias 100% Online. O teste t de Welch apontou uma diferença estatisticamente significativa entre os grupos, com valor-p de 0,0092 e uma diferença média aproximada de 175,82 kWh por dia. Esse resultado reforça a relevância de acompanhar os estados operacionais e investigar ocorrências, principalmente quando elas acontecem durante horários de maior potencial de geração.

Como recomendação, os resultados sugerem priorizar ações de manutenção preventiva fora da faixa de maior geração, aproximadamente entre 10h e 14h, e investigar as ocorrências Offline registradas durante períodos de elevada potência. No entanto, essa recomendação deve ser considerada junto a outras informações, como condições meteorológicas, histórico de manutenção e causas das interrupções.

Por fim, o projeto foi uma oportunidade de aplicar ferramentas de Ciência de Dados em um cenário real de análise, passando pela inspeção e preparação dos dados, estatística descritiva, visualização, agrupamento, comparação entre categorias e teste de hipótese. A experiência demonstra como a análise exploratória pode transformar registros brutos em informações úteis para compreender um sistema, levantar questionamentos e orientar investigações futuras.
