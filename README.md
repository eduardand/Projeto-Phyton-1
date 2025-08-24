# Calculadora de Média, Variância e Desvio Padrão com NumPy

Este projeto consiste em uma função Python desenvolvida como parte de um exercício de programação. A função `calculate()` utiliza a biblioteca NumPy para realizar diversos cálculos estatísticos em uma lista de nove números, tratando-os como uma matriz 3x3.

## 📜 Descrição do Projeto

O objetivo principal é criar uma função que aceite uma lista de 9 dígitos e retorne um dicionário contendo a média, variância, desvio padrão, valor máximo, valor mínimo e a soma dos elementos. Estes cálculos são executados em três escopos diferentes:
1.  Ao longo das colunas da matriz (axis 0).
2.  Ao longo das linhas da matriz (axis 1).
3.  Para a matriz inteira (achatada/flattened).

A função também inclui uma validação para garantir que a lista de entrada contenha exatamente nove números, lançando um `ValueError` caso contrário.

## ✨ Funcionalidades

-   Converte uma lista de 9 elementos em uma matriz NumPy de 3x3.
-   Calcula a **média**, **variância**, **desvio padrão**, **máximo**, **mínimo** e **soma**.
-   Executa os cálculos para colunas, linhas e para a matriz completa.
-   Valida o tamanho da lista de entrada.
-   Retorna os resultados em um dicionário estruturado.

## 🛠️ Tecnologias Utilizadas

-   **Python 3**
-   **NumPy**: Biblioteca fundamental para computação científica em Python, utilizada para a criação da matriz e para todos os cálculos estatísticos.

## 🚀 Como Usar

### Pré-requisitos

Certifique-se de ter o Python 3 e o NumPy instalados no seu ambiente.

```bash
pip install numpy
```

### Estrutura dos Arquivos

O projeto está organizado da seguinte forma:

-   `mean_var_std.py`: Contém a função principal `calculate()`.
-   `main.py`: Arquivo utilizado para executar a função com um exemplo e rodar os testes.
-   `test_module.py`: Contém os testes unitários para validar a função `calculate()`.

### Execução

Para executar o projeto e ver a saída de exemplo, rode o seguinte comando no seu terminal:

```bash
python3 main.py
```

## 📊 Exemplo de Saída

Ao executar o `main.py` com a entrada `[0, 1, 2, 3, 4, 5, 6, 7, 8]`, a saída será:

```python
{
  'mean': [[3.0, 4.0, 5.0], [1.0, 4.0, 7.0], 4.0],
  'variance': [[6.0, 6.0, 6.0], [0.6666666666666666, 0.6666666666666666, 0.6666666666666666], 6.666666666666667],
  'standard deviation': [[2.449489742783178, 2.449489742783178, 2.449489742783178], [0.816496580927726, 0.816496580927726, 0.816496580927726], 2.581988897471611],
  'max': [[6, 7, 8], [2, 5, 8], 8],
  'min': [[0, 1, 2], [0, 3, 6], 0],
  'sum': [[9, 12, 15], [3, 12, 21], 36]
}
```
