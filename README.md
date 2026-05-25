# 🔐 Análise de URLs de Phishing
Este projeto consiste em uma **análise exploratória de dados (EDA)** com o objetivo de identificar padrões em URLs associadas a ataques de phishing.

A ideia do projeto foi baseada em um **documento de proposta de estudo**
(https://docs.google.com/document/d/1K4Mty1jyWmgB1pGFuSZFYsoxYDHctQTPPk2pkOPspi8/edit?tab=t.0), 
que descrevia o problema e as perguntas de análise. A partir disso, toda a **implementação, exploração dos dados e interpretação dos resultados foram realizadas por mim**, utilizando Python.

---

## 🎯 Objetivo
Analisar características estruturais de URLs para responder perguntas como:
- URLs de phishing são mais longas?
- Quais caracteres aparecem com mais frequência em URLs maliciosas?
- Quais atributos têm maior relação com o indicador de phishing?
- Esses padrões poderiam ser usados futuramente em um modelo de Machine Learning?

---

## 📊 Dataset
- **Fonte:** Web Page Phishing Dataset (Kaggle)
- **Total de registros:** 100.077
- **Total de variáveis:** 20
- **Variável alvo:** `phishing`
  - `0` → URL legítima
  - `1` → URL de phishing

As colunas representam características extraídas diretamente das URLs, como:
- Comprimento da URL
- Quantidade de barras (`/`)
- Pontos, hífens e parâmetros
- Número de redirecionamentos

---

## 🧪 Metodologia
Com base no documento de referência, foram realizadas as seguintes etapas:
1. Carregamento e exploração inicial dos dados
2. Análise estatística descritiva
3. Comparação entre URLs legítimas e phishing
4. Análise de correlação entre variáveis
5. Visualização de dados com boxplots e heatmap
6. Interpretação dos resultados

Toda a análise foi desenvolvida em **Python**, utilizando as bibliotecas `pandas`, `matplotlib` e `seaborn`.

---

## 📊 Visualizações

### Comprimento da URL
![Boxplot URL Length](imagens/boxplot_url_length.png)
> URLs de phishing tendem a ser significativamente mais longas que URLs legítimas.

### Quantidade de barras /
![Boxplot N Slash](imagens/boxplot_n_slash.png)
> URLs de phishing apresentam maior quantidade de barras, indicando mais redirecionamentos.

### Correlação entre variáveis
![Heatmap Correlação](imagens/heatmap_correlacao.png)
> O heatmap mostra quais variáveis têm maior relação com o indicador de phishing.

---

## 📈 Principais Insights
- URLs de phishing tendem a ser **significativamente mais longas**
- Apresentam maior quantidade de barras (`/`) e parâmetros
- Algumas variáveis possuem correlação positiva com phishing
- Nenhuma característica isolada é suficiente para identificar phishing com total precisão

Esses resultados indicam que a **combinação de múltiplas features** é essencial para a detecção de URLs maliciosas.

---

## 🗃️ SQL (conceitual)
O documento de referência propõe que os dados estejam distribuídos em duas tabelas relacionais:

- **web_page_phishing** — armazena as características estruturais de cada URL
- **phishing_dataset** — armazena o identificador único e o rótulo de classificação

```sql
SELECT *
FROM web_page_phishing w
JOIN phishing_dataset p
  ON w.unique_id = p.unique_id;
```

Essa estrutura permite separar as features da variável alvo, facilitando a construção futura de um pipeline de Machine Learning.

---

## 🔮 Conclusão
A análise mostrou que URLs de phishing possuem padrões estruturais distintos das URLs legítimas.
Características como comprimento da URL e quantidade de barras `/` se mostraram as mais relevantes
para diferenciar os dois tipos de URL.

No entanto, nenhuma feature isolada é suficiente para uma classificação precisa — o que sugere
que um modelo de Machine Learning combinando múltiplas variáveis teria um desempenho muito superior
a qualquer regra manual.