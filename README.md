# Deteccao de Fraudes com Machine Learning

Projeto academico da disciplina de Machine Learning focado em deteccao de fraudes em transacoes de cartao de credito.

## Sobre o projeto

Este trabalho analisa um problema real de classificacao altamente desbalanceada e compara diferentes estrategias para detectar fraudes com o menor impacto possivel em transacoes legitimas.

- Dataset: `mlg-ulb/creditcardfraud` (Kaggle)
- Total inicial: 284.807 transacoes
- Dataset apos limpeza de duplicatas: 283.726 transacoes
- Classe alvo: `Class` (`0` = normal, `1` = fraude)
- Desbalanceamento original: ~0,17% de fraudes (1 para 578)

## Objetivo

Construir e avaliar modelos de classificacao para identificar transacoes fraudulentas, equilibrando:

- Alto recall (nao deixar fraudes passarem)
- Boa precision (evitar bloqueios indevidos de clientes)

## Pipeline resumido

1. Carregamento e exploracao inicial dos dados
2. Verificacao de integridade e remocao de duplicatas
3. Analise estatistica e correlacao de features
4. Remocao da variavel `Time` (sem valor preditivo pratico)
5. Analise de outliers em `Amount` (mantidos)
6. Normalizacao com `StandardScaler`
7. Divisao treino/teste estratificada (80/20)
8. Teste de abordagens para desbalanceamento
9. Selecao de features (29 -> 11)
10. Modelo final com XGBoost

## Abordagens comparadas

- Regressao Logistica (baseline)
- Regressao Logistica com `class_weight='balanced'`
- Regressao Logistica + SMOTE
- Regressao Logistica + SMOTETomek
- Regressao Logistica com 11 features selecionadas
- XGBoost com balanceamento por `scale_pos_weight`

## Resultado final (modelo recomendado)

**XGBoost com 11 features selecionadas**

- Accuracy: **99,87%**
- Recall: **77,89%**
- Precision: **59,20%**
- F1-Score: **67,27%**
- Falsos positivos: **51**

Resumo: o XGBoost apresentou o melhor equilibrio geral entre deteccao de fraudes e reducao de bloqueios indevidos.

## Principais insights

- Features com maior relevancia no projeto: `V14`, `V17`, `V12`, `V10`
- `Amount` tem baixa correlacao isolada, mas agrega valor no modelo
- Outliers de valor alto sao majoritariamente transacoes legitimas
- Tratar desbalanceamento melhora muito o recall, mas pode derrubar precision

## Estrutura do repositorio

- `Projeto_Meg_Machine_Learning.ipynb`: notebook completo com toda a analise, graficos e experimentos.

## Como executar

1. Crie e ative um ambiente virtual Python.
2. Instale as dependencias principais:
   - `pandas`
   - `numpy`
   - `matplotlib`
   - `seaborn`
   - `scikit-learn`
   - `imbalanced-learn`
   - `xgboost`
   - `kagglehub`
3. Abra `Projeto_Meg_Machine_Learning.ipynb` e execute as celulas em ordem.

## Autor

Projeto desenvolvido para a disciplina de Machine Learning (FATEC).
