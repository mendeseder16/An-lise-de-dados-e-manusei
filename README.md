1. Carregar Dados de um Arquivo CSV

Você pode usar a biblioteca `pandas` para carregar o CSV e manipular os dados.

```python
import pandas as pd

 Carregar os dados do arquivo CSV
def load_data(file_path):
    data = pd.read_csv(file_path)
    return data
```

 2. Exibir Informações Básicas

Podemos usar métodos do `pandas` para obter uma visão geral dos dados.

```python
def basic_info(data):
    print("Informações Básicas:")
    print(data.info())
    print("\nPrimeiras linhas dos dados:")
    print(data.head())
```

 3. Tratar Dados Ausentes

Identificaremos e tratamos dados ausentes (NaN).

```python
def handle_missing_data(data):
    print("\nDados Ausentes:")
    print(data.isnull().sum())
    
     Exemplo de preenchimento com média para colunas numéricas
    data.fillna(data.mean(), inplace=True)  # Pode ser alterado conforme a necessidade

    return data
```

4. Detectar e Tratar Duplicatas

Vamos verificar se existem duplicatas e removê-las.

```python
def handle_duplicates(data):
    print("\nNúmero de Duplicatas:")
    print(data.duplicated().sum())
    
    data.drop_duplicates(inplace=True)
    return data
```

 5. Analisar Outliers

Analisamos outliers usando o IQR (Intervalo Interquartil).

```python
def analyze_outliers(data):
    for col in data.select_dtypes(include=['float64', 'int64']):
        Q1 = data[col].quantile(0.25)
        Q3 = data[col].quantile(0.75)
        IQR = Q3 - Q1

        lower_bound = Q1 - 1.5 * IQR
        upper_bound = Q3 + 1.5 * IQR

        outliers = data[(data[col] < lower_bound) | (data[col] > upper_bound)]
        print(f"\nOutliers na coluna {col}:")
        print(outliers)
```

 6. Aplicar Normalização e Encoding

Aqui, normalizamos dados numéricos e aplicamos encoding para variáveis categóricas.

```python
from sklearn.preprocessing import StandardScaler, OneHotEncoder

def normalize_and_encode(data):
     Normalização
    scaler = StandardScaler()
    numerical_cols = data.select_dtypes(include=['float64', 'int64']).columns
    data[numerical_cols] = scaler.fit_transform(data[numerical_cols])
    
    Encoding
    categorical_cols = data.select_dtypes(include=['object']).columns
    data = pd.get_dummies(data, columns=categorical_cols)
    
    return data
```

7. Trabalhar com Datas

Convertendo colunas de data para o formato datetime.

```python
def convert_dates(data, date_column):
    data[date_column] = pd.to_datetime(data[date_column])
    return data
```

8. Gerar Visualizações (Opcional)

Usaremos a biblioteca `matplotlib` e `seaborn` para visualizações.

```python
import matplotlib.pyplot as plt
import seaborn as sns

def plot_data(data):
    plt.figure(figsize=(10, 6))
    sns.boxplot(data=data)
    plt.title('Distribuição dos dados numéricos')
    plt.show()
```

Exemplo Completo de Uso

Aqui está um exemplo completo de como usar as funções definidas.

```python
def main(file_path, date_column=None):
    data = load_data(file_path)
    basic_info(data)
    
    data = handle_missing_data(data)
    data = handle_duplicates(data)
    analyze_outliers(data)
    
    data = normalize_and_encode(data)
    
    if date_column:
        data = convert_dates(data, date_column)
    
    plot_data(data)

if __name__ == "__main__":
    main('seu_arquivo.csv', 'sua_coluna_data')  # Substitua pelo caminho e nome da coluna de data
```

Considerações Finais

1. Instalações prévias: Certifique-se de ter as bibliotecas necessárias instaladas (`pandas`, `scikit-learn`, `matplotlib`, `seaborn`).
   ```bash
   pip install pandas scikit-learn matplotlib seaborn
   ```

2. Dados de Teste: Utilize um arquivo CSV adequado para testar o sistema.

Isso cobre a implementação de um sistema básico de tratamento de dados em Python!
