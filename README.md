# Previsão de preço de carros usados

Projeto do bootcamp de Data Science da TripleTen.

## Problema
A Rusty Bargain quer mostrar aos clientes, em um aplicativo, o valor de mercado do carro deles. Importam a qualidade da previsão, a velocidade da previsão e o tempo de treino.

## Dados
Histórico de anúncios com características técnicas, versão e preço.

## Minha abordagem
1. Limpeza e tratamento de valores ausentes, com parâmetros aprendidos só no treino.
2. Divisão em treino (60%), validação (20%) e teste (20%).
3. Comparação de Regressão Linear, Floresta Aleatória e LightGBM, em erro e em tempo.
4. Avaliação final do modelo escolhido no teste.

## Resultado
| Modelo | REQM na validação |
|---|---|
| Regressão Linear (referência) | 2.893 |
| LightGBM | 1.753 |
| **Floresta Aleatória (profundidade 15)** | **1.705** |

Modelo escolhido: Floresta Aleatória, com **REQM de 1.668 euros no teste**.

## Limitações
O erro está em euros e é uma média: pode ser bem maior em carros raros ou muito caros. O LightGBM treina mais rápido, com erro um pouco maior, e pode ser a melhor escolha se o modelo precisar ser atualizado com frequência.

## Como rodar
1. `pip install -r requirements.txt`
2. Os dados são do curso e não são publicados aqui. Arquivo de origem: `https://practicum-content.s3.us-west-1.amazonaws.com/datasets/car_data.csv`
3. Coloque o arquivo em `data/car_data.csv`, ao lado do notebook.
4. Abra `notebook.ipynb` e execute as células em ordem.

As saídas salvas no notebook são as da execução original, no ambiente do curso.

## Tecnologias
Python, pandas, scikit-learn, LightGBM.
