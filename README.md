# Previsao de Vida Útil Remanescente (RUL) — NASA CMAPSS

## Descrição

Pipeline completo, modular e reproduzivel de manutencao preditiva que preve a Vida Útil Remanescente (Remaining Useful Life - RUL) de motores turbofan aeronauticos simulados, usando o dataset NASA CMAPSS (subset FD001), comparando Random Forest, XGBoost e Deep Learning.

**Categoria:** Machine Learning · **Complexidade:** Alta

## Objetivo

Prever quantos ciclos operacionais restam antes da falha de um motor turbofan (RUL), comparando o desempenho de diferentes abordagens de Machine Learning e Deep Learning sobre dados de sensores simulados da NASA.

## Funcionalidades

- Download automático do dataset CMAPSS (mirror público, sem necessidade de credenciais Kaggle)
- Engenharia de atributos a partir dos sensores multivariados dos motores
- Modelagem com Random Forest Regressor
- Modelagem com XGBoost Regressor
- Modelagem com rede neural profunda (TensorFlow/Keras)
- Explicabilidade dos modelos com SHAP
- Avaliação com MSE, MAE e R2

## Tecnologias

- **tensorflow**
- **xgboost**
- **scikit-learn**
- **pandas**
- **numpy**
- **seaborn**
- **matplotlib**
- **shap**

## Estrutura do repositório

```
turbofan-rul-prediction-cmapss/
├── cmapss_rul_prediction.ipynb
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```

## Dados externos

NASA CMAPSS Jet Engine Simulated Data (subset FD001) — baixado automaticamente via mirror público no GitHub, sem necessidade de credenciais Kaggle.

## Como executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/Igorgaah/turbofan-rul-prediction-cmapss.git
   cd turbofan-rul-prediction-cmapss
   ```
2. (Opcional, recomendado) Crie um ambiente virtual:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```
3. Instale as dependências (veja seção **Instalação**).
4. Abra o notebook com Jupyter ou Google Colab e execute as células em ordem.

## Instalação

```bash
pip install -r requirements.txt
```

## Exemplo de utilização

Execute as células em ordem; o dataset e baixado e descompactado automaticamente. Não e necessário nenhum arquivo local antes da execucao.

## Fluxo do projeto

1. Instalação automática de dependências
2. Download e extração automática do dataset CMAPSS
3. Engenharia de atributos e normalização (MinMaxScaler)
4. Treinamento comparativo: Random Forest, XGBoost e rede neural
5. Avaliação de desempenho e explicabilidade via SHAP

## Resultados

Comparacao de metricas (MSE, MAE, R2) entre Random Forest, XGBoost e a rede neural profunda na previsao de RUL, além de gráficos de importancia de atributos (SHAP) explicando as previsoes do melhor modelo.

## Melhorias futuras

- Testar arquiteturas recorrentes (LSTM/GRU) para capturar dependência temporal entre ciclos
- Validar em outros subsets do CMAPSS (FD002-FD004, com múltiplas condições operacionais)
- Empacotar o melhor modelo para inferencia em produção

## Autor

**Igor Rafael Marcelo Morais**
GitHub: [@Igorgaah](https://github.com/Igorgaah)
