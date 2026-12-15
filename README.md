# MVP - Análise de Dados e Boas Práticas

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ViniTelheiro/mvp_analise_de_dados/blob/main/mvp_analise_de_dados_e_boas_praticas.ipynb)

> **Retail Intelligence: Fraud Detection Dataset Analysis**

Projeto de análise exploratória de dados desenvolvido como MVP da disciplina de Análise de Dados e Boas Práticas. O objetivo é identificar padrões associados a transações fraudulentas no setor varejista e preparar os dados para uma eventual etapa de classificação supervisionada.

**Autor:** Vinícius Telheiro do Nascimento  
**Matrícula:** 4052026000938  
**Versão:** v0.0.1

## Visão geral

O notebook utiliza o [Retail Intelligence: Fraud Detection Dataset](https://www.kaggle.com/datasets/noopurbhatt/retail-intelligence-fraud-detection-dataset), com 100 mil registros de transações comerciais. A análise utiliza `fraud_flag` como variável de referência para distinguir transações fraudulentas e legítimas.

As principais etapas são:

- validação da qualidade e das dimensões do dataset;
- classificação das variáveis por tipo;
- análise descritiva e visualização de distribuições;
- comparação entre características das transações e a ocorrência de fraude;
- divisão estratificada entre treino, validação e teste;
- transformação de categorias nominais com one-hot encoding;
- remoção da variável temporal `transaction_timestamp`;
- normalização e padronização das variáveis numéricas.

## Dataset

Uma cópia local do arquivo utilizado pelo projeto está disponível em:

- [`dataset/retail_fraud_detection_100k.csv`](dataset/retail_fraud_detection_100k.csv)

O conjunto possui 100.000 linhas e 21 colunas. Não foram encontrados valores nulos, duplicatas completas ou identificadores repetidos na coluna `transaction_id`.

Variáveis principais:

| Grupo | Variáveis |
|---|---|
| Identificadores | `transaction_id`, `customer_id` |
| Temporal | `transaction_timestamp` |
| Numéricas | `transaction_amount`, `transaction_frequency_24h`, `avg_transaction_amount_7d`, `failed_transaction_count_24h`, `account_age_days` |
| Categóricas | `payment_method`, `device_type`, `location`, `merchant_category`, `fraud_risk` |
| Binárias | `is_international`, `previous_fraud_flag`, `unusual_amount_flag`, `unusual_location_flag`, `multiple_transactions_short_time`, `high_risk_device_flag`, `velocity_flag`, `fraud_flag` |

O período registrado em `transaction_timestamp` vai de abril de 2025 a abril de 2026, mas todas as transações foram coletadas às 19 horas. Por isso, a análise horária não foi utilizada e a coluna foi removida antes do pré-processamento para um modelo.

## Perguntas analisadas

1. Transações sem falhas recentes tendem a ser não fraudulentas?
2. Existe um método de pagamento associado com maior frequência a transações fraudulentas?
3. Existe uma categoria de produto associada com maior frequência a transações fraudulentas?

## Principais resultados

- Não foram encontrados valores ausentes, registros duplicados ou valores inválidos nas colunas binárias.
- Apenas `transaction_amount` apresentou outliers relevantes, concentrados em valores elevados.
- Todas as amostras de timestamp foram registradas às 19 horas, impedindo uma análise temporal por hora.
- Quando não há transações falhadas nas últimas 24 horas, a proporção observada é maior de transações não fraudulentas.
- Para 3 ou 4 falhas, a proporção de fraudes chega a aproximadamente 60%, contra aproximadamente 20% quando não há falhas.
- Os métodos de pagamento apresentam proporções de fraude próximas de 50%; não houve um método claramente associado a fraude.
- As categorias de produto também apresentaram proporções próximas de 50%; não houve uma categoria claramente dominante em transações fraudulentas.

Estes resultados mostram associações no dataset, não relações causais.

## Pré-processamento

O notebook realiza as seguintes decisões:

- **Divisão dos dados:** 80% para treino e 20% para teste; o conjunto de treino é dividido novamente em 80% treino e 20% validação.
- **Estratificação:** realizada pela variável `fraud_risk` para preservar a distribuição das classes.
- **One-hot encoding:** aplicado às variáveis categóricas nominais, exceto `fraud_risk`, que é ordinal.
- **Remoção temporal:** `transaction_timestamp` é removida por não apresentar variação horária.
- **Escala das variáveis:** normalização Min-Max e padronização com média zero e desvio padrão unitário são demonstradas; a padronização é a decisão adotada no estado final.
- **Prevenção de vazamento:** os transformadores são ajustados apenas com o subconjunto de treino e depois aplicados aos demais subconjuntos.

No estado final, os identificadores e as categorias originais devem ser removidos antes do treino, restando as variáveis transformadas, a coluna `group` para separar os subconjuntos e `fraud_flag` como variável alvo.

## Tecnologias

- Python 3
- Jupyter Notebook
- Polars
- NumPy
- pandas
- Matplotlib
- Seaborn
- scikit-learn
- Tabulate

## Como executar

### Google Colab

Abra o notebook diretamente pelo botão **Abrir no Google Colab** no início deste README. O notebook baixa o CSV diretamente do repositório no GitHub.

### Ambiente local

1. Clone o repositório:

```bash
git clone https://github.com/ViniTelheiro/mvp_analise_de_dados.git
cd mvp_analise_de_dados
```

2. Crie e ative um ambiente virtual:

```bash
python -m venv .venv
source .venv/bin/activate
```

3. Instale as dependências:

```bash
python -m pip install polars pandas numpy matplotlib seaborn scikit-learn tabulate jupyter
```

4. Inicie o Jupyter:

```bash
jupyter notebook
```

5. Abra [`mvp_analise_de_dados_e_boas_praticas.ipynb`](mvp_analise_de_dados_e_boas_praticas.ipynb) e execute as células em ordem.

## Estrutura do projeto

```text
.
├── dataset/
│   └── retail_fraud_detection_100k.csv
├── mvp_analise_de_dados_e_boas_praticas.ipynb
├── LICENSE
└── README.md
```

## Próximos passos

- treinar um modelo de classificação supervisionado, como regressão logística;
- comparar modelos e métricas considerando o balanceamento das classes;
- avaliar o desempenho em dados de teste;
- investigar a importância das variáveis relacionadas a fraudes;
- ampliar a coleta temporal para permitir análises por horário.

## Limitações

- A análise não estabelece causalidade entre as variáveis e a ocorrência de fraude.
- Os dados representam um período limitado e todas as observações têm horário fixo às 19 horas.
- Os resultados podem não ser representativos de outros varejistas ou contextos comerciais.
- O MVP realiza análise exploratória e pré-processamento; ainda não inclui um modelo treinado.

## Licença

Este projeto está licenciado sob a [Apache License 2.0](LICENSE).
