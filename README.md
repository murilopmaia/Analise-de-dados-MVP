# Natal no supermercado: o que muda nas vendas, nos preços e nos descontos

MVP de Análise de Dados e Boas Práticas, da especialização em Ciência de Dados e Analytics da PUC-Rio.

**Autor:** Murilo Patricio Maia

O relatório completo está no notebook [`MVP_Natal_Supermercado.ipynb`](MVP_Natal_Supermercado.ipynb): código, resultados, interpretações, decisões e limitações.

## Objetivo

Descrever e comparar as compras de um supermercado na semana do Natal (18 a 24/12) com as do restante do ano (01/01 a 30/11). A análise é descritiva, sem treino de modelos.

## Perguntas e respostas

| Pergunta | Resposta |
|---|---|
| **H1:** o que vende mais no Natal? | Crescem os itens natalinos e os ingredientes da ceia; a carne bovina cai e o presunto sobe |
| **H2:** os produtos mais comprados ficam mais caros? | Em geral não; o que muda é o desconto de alguns itens |
| **H3:** os descontos vão para categorias diferentes das que mais crescem em procura? | Não: desconto e procura tendem a crescer juntos, com os itens natalinos como exceção |

As evidências e os limites de cada resposta estão na seção 6 do notebook. Os dados cobrem um único Natal, e as associações encontradas não indicam causa.

## Dados

- **Fonte:** *The Complete Journey*, da [84.51°](https://www.8451.com/), pelo pacote R [`completejourney`](https://github.com/bradleyboehmke/completejourney), versão 1.1.1 (licença CC0 declarada pelo pacote).
- **Período:** 01/01/2017 a 01/01/2018, com 2.469 famílias.
- **Tabelas usadas:** `transactions` e `products`.

Os arquivos não estão neste repositório: o notebook os baixa do repositório público do pacote, em um commit fixo, sem conta nem credencial.

## Como executar

1. Abra o notebook no Google Colab.
2. Use **Ambiente de execução → Executar tudo**.

A primeira célula de código instala o `pyreadr` 0.5.9, usado para ler os arquivos do R, e mostra as versões das bibliotecas (pandas, NumPy e Matplotlib).

Para executar no computador (Python 3.12 ou superior), instale as versões usadas no desenvolvimento:

```
pip install -r requirements.txt
```

No Colab esse passo não é necessário.

## Organização do notebook

| Seção | Conteúdo |
|---|---|
| 1 e 2 | Problema, perguntas, fonte, dicionário e diagrama das tabelas |
| 3 | Ambiente e carregamento |
| 4 | Qualidade dos dados, estatísticas e figuras |
| 5 | Pré-processamento e decisões |
| 6 | Respostas, conclusão, referências e uso de IA |
| 7 | Checklist de entrega |
