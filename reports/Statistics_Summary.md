Gerado por IA (ChatGPT 5)

## 📊 Quadro-Resumo — Métricas de Classificação

### 🔹 Base: Matriz de Confusão

* **TP** : Verdadeiro Positivo
* **TN** : Verdadeiro Negativo
* **FP** : Falso Positivo
* **FN** : Falso Negativo

---

### 📌 Métricas Principais

| Métrica                         | O que mede                           | Fórmula                        | Avalia principalmente        | Quando usar                         |
| -------------------------------- | ------------------------------------ | ------------------------------- | ---------------------------- | ----------------------------------- |
| **Accuracy**               | Proporção total de acertos         | (TP + TN) / (TP + TN + FP + FN) | Desempenho global            | Classes balanceadas e custos iguais |
| **Precision**              | Acertos entre os positivos previstos | TP / (TP + FP)                  | Falsos positivos             | Quando errar positivo é caro       |
| **Recall (Sensibilidade)** | Positivos reais identificados        | TP / (TP + FN)                  | Falsos negativos             | Quando perder positivo é crítico  |
| **F1-score**               | Equilíbrio entre precision e recall | 2·(P·R)/(P+R)                 | Qualidade da classe positiva | Classes desbalanceadas              |
| **Support**                | Nº de exemplos reais por classe     | —                              | Confiabilidade da métrica   | Sempre analisar junto às métricas |

---

### 📊 Médias das Métricas

| Média                 | O que representa              | Fórmula (conceito) | Avaliação                  |
| ---------------------- | ----------------------------- | ------------------- | ---------------------------- |
| **Macro avg**    | Média simples entre classes  | (M₁ + M₂ + …)/n  | Trata classes igualmente     |
| **Weighted avg** | Média ponderada pelo support | Σ(Mᵢ·nᵢ)/Σn    | Favorece classe majoritária |
| **Micro avg**    | Métrica global agregada      | ΣTP / Σ(TP+FP+FN) | Performance global           |

---

### 📈 Métricas Baseadas em Probabilidade

| Métrica           | O que mede                   | Fórmula (intuição) | Avalia                    |
| ------------------ | ---------------------------- | --------------------- | ------------------------- |
| **Log Loss** | Qualidade das probabilidades | −Σ[y·log(p)]       | Penaliza erros confiantes |
| **ROC-AUC**  | Capacidade de separação    | Área TPR × FPR      | Ranking entre classes     |
| **PR-AUC**   | Precisão vs Recall          | Área P × R          | Classe positiva rara      |

---

### 🧠 Métricas por Tipo de Problema

| Problema                   | Métricas mais relevantes |
| -------------------------- | ------------------------- |
| Churn                      | Recall, F1, ROC-AUC       |
| Fraude                     | Precision, Recall, PR-AUC |
| Saúde                     | Recall (sensibilidade)    |
| Classificação balanceada | Accuracy, F1              |
| Modelos probabilísticos   | Log Loss, AUC             |

---

### ⚠️ Observações Críticas

* **Accuracy pode enganar** em dados desbalanceados
* **Precision e recall sempre devem ser analisados juntos**
* **Support baixo → métricas menos confiáveis**
* Métrica deve refletir  **custo de negócio** , não só matemática
