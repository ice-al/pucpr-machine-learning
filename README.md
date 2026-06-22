# Técnicas de Machine Learning

Disciplina do curso de Análise e Desenvolvimento de Sistemas da PUCPR (2026/1). Previsão do vencedor de rounds de CS:GO (CT ou T) a partir de snapshots de partidas profissionais.

## Dados

Os notebooks leem o arquivo `csgo_round_snapshots.xlsx`, versão em Excel do dataset público "CS:GO Round Winner Classification" (Kaggle). Ele não está no repositório por causa do tamanho: coloque-o na mesma pasta dos notebooks para executá-los. As versões `.html` mostram os notebooks já executados, com todos os resultados.

## Atividade Somativa 1

Análise exploratória, preparação dos dados e treino de um primeiro modelo de classificação, avaliado pela acurácia na base de teste.

- Notebook: [AS1_CSGO_ML.ipynb](AS1_CSGO_ML.ipynb)

## Atividade Somativa 2

Continuação da Parte I: fluxo de trabalho reorganizado em um Pipeline do scikit-learn e avaliação com métricas mais completas (matriz de confusão, precisão, revocação e curva ROC/AUC), incluindo comparação com LightGBM.

- Notebook: [AS2_CSGO_ML.ipynb](AS2_CSGO_ML.ipynb)
