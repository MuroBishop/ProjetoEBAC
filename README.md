# Projeto de Parceria — Análise de Dados e Machine Learning

## Tema do projeto

Este projeto tem como objetivo demonstrar como a análise de dados e o aprendizado de máquina podem auxiliar na compreensão de uma problemática real: a identificação de fatores associados à progressão do diabetes.

A proposta utiliza uma base pública e não confidencial disponibilizada pela biblioteca `scikit-learn`, contendo variáveis clínicas padronizadas de pacientes e uma variável resposta relacionada à progressão da doença.

## 1. Coleta de dados

A base utilizada foi o conjunto de dados `load_diabetes`, disponível na biblioteca `scikit-learn`.

Ela contém 442 observações e 10 atributos preditivos:

- idade;
- sexo;
- índice de massa corporal;
- pressão arterial média;
- seis medidas séricas laboratoriais.

A variável resposta, chamada `target`, representa uma medida quantitativa da progressão do diabetes após determinado período.

Por se tratar de uma base pública, didática e anonimizada, ela atende ao requisito de utilização de fontes não confidenciais.

## 2. Problemática

O diabetes é uma doença crônica que exige acompanhamento contínuo. A análise de dados pode apoiar a identificação de padrões associados à progressão da doença, contribuindo para estudos exploratórios, priorização de variáveis relevantes e construção de modelos preditivos.

A pergunta central do projeto é:

> É possível utilizar dados clínicos para estimar a progressão do diabetes por meio de modelos estatísticos e de aprendizado de máquina?

## 3. Análise exploratória dos dados

Na análise exploratória foram avaliados:

- estrutura geral da base;
- existência de valores nulos;
- estatísticas descritivas das variáveis;
- distribuição da variável resposta;
- relação entre os principais atributos e a variável resposta;
- correlação entre as variáveis.

Os principais pontos observados foram:

1. A base não apresenta valores nulos.
2. As variáveis já estão padronizadas, facilitando o uso em modelos de machine learning.
3. O índice de massa corporal apresenta relação positiva relevante com a variável resposta.
4. Algumas variáveis laboratoriais também demonstram associação com a progressão da doença.
5. A variável resposta possui distribuição contínua, caracterizando um problema de regressão.

## 4. Justificativa dos pontos escolhidos

Foram escolhidas como foco da análise as variáveis com maior associação com a variável resposta, pois elas podem contribuir mais para a capacidade preditiva do modelo.

A análise de correlação foi usada para identificar quais atributos apresentam maior relação com a progressão do diabetes. Essa etapa é importante porque ajuda a compreender o comportamento dos dados antes da modelagem.

Além disso, a verificação de valores nulos e a análise das distribuições são fundamentais para garantir que os dados estejam adequados para o treinamento dos modelos.

## 5. Modelagem

Foram testados dois modelos:

- Regressão Linear;
- Árvore de Decisão Regressora.

A base foi dividida em dados de treino e teste, utilizando 70% para treino e 30% para teste.

A variável `target` foi usada como variável resposta, enquanto as demais colunas foram utilizadas como atributos preditivos.

## 6. Avaliação dos modelos

Os modelos foram avaliados com as métricas:

- RMSE: erro médio quadrático na escala da variável resposta;
- MAE: erro absoluto médio;
- R²: proporção da variação explicada pelo modelo.

Essas métricas permitem avaliar tanto o tamanho médio do erro quanto a capacidade geral de explicação do modelo.

## 7. Resultados e visualizações

As visualizações geradas no notebook incluem:

- distribuição da variável resposta;
- correlação entre as variáveis;
- comparação entre valores reais e previstos;
- comparação de desempenho dos modelos.

Os resultados indicam que a regressão linear apresenta desempenho razoável para este problema, servindo como modelo simples, interpretável e adequado para uma primeira solução.

A árvore de decisão, embora seja capaz de capturar relações não lineares, pode apresentar maior risco de sobreajuste quando utilizada sem controle de profundidade.

## 8. Conclusões

O projeto demonstrou que é possível utilizar dados clínicos públicos para construir uma análise exploratória e um modelo preditivo de regressão.

A análise mostrou que alguns atributos possuem relação mais forte com a progressão do diabetes, especialmente o índice de massa corporal e determinadas medidas laboratoriais.

O modelo de regressão linear se mostrou uma solução inicial relevante por ser simples, interpretável e capaz de gerar previsões quantitativas.

Como próximos passos, seria possível:

- testar novos modelos de machine learning;
- aplicar validação cruzada;
- ajustar hiperparâmetros;
- ampliar a base de dados;
- construir um painel visual para apresentação dos resultados.

## 9. Como executar o projeto

1. Clone este repositório.
2. Instale as dependências:

```bash
pip install -r requirements.txt
```

3. Execute o notebook:

```bash
jupyter notebook projeto_diabetes_ml.ipynb
```

## 10. Arquivos do projeto

- `README.md`: documentação do projeto;
- `projeto_diabetes_ml.ipynb`: notebook com análise exploratória, modelagem e avaliação;
- `diabetes_dataset.csv`: base de dados utilizada;
- `requirements.txt`: bibliotecas necessárias para execução.
