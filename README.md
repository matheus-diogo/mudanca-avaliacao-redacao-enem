# 📊 Notas da Redação do Enem 2024 e 2025
### Um Estudo acerca da Redução da Nota Média sob Avaliação mais Rigorosa

**Autor:** Matheus Diogo Rocha da Silva  
**Instituição:** Universidade Federal da Paraíba — Graduação em Estatística  
**Data:** 10 de dezembro de 2026

---

## 📌 Sobre o Projeto

Este repositório contém o código e a análise estatística do estudo **"Notas da Redação do Enem 2024 e 2025: Um Estudo acerca da Redução da Nota Média sob Avaliação mais Rigorosa"**.

O objetivo é verificar, com rigor estatístico, se houve **redução significativa** entre as notas médias da redação do ENEM nas edições de 2024 e 2025, considerando apenas estudantes que **não cometeram erros graves** (que não se enquadraram nas razões para atribuição de nota zero).

---

## 🎯 Pergunta de Pesquisa

> Houve uma redução significativa entre as notas médias das redações das edições 2024 e 2025, com uma avaliação mais rigorosa de corretores?

Formalmente, define-se δ = μ₂₀₂₅ − μ₂₀₂₄ e testam-se as hipóteses:

- **H₀:** δ ≥ 0
- **H₁:** δ < 0

com nível de significância **α = 0,05**.

---

## 📊 Dados

- **Fonte:** Microdados do ENEM disponibilizados pelo INEP (https://www.gov.br).
- **Variáveis utilizadas:**
  - Unidade Federativa da realização da prova (`SG_UF_PROVA`);
  - Situação do estudante no 1º dia (`TP_PRESENCA_LC`);
  - Situação da redação quanto a nota zero (`TP_STATUS_REDACAO`);
  - Nota total da redação (`NU_NOTA_REDACAO`).
- **Tamanhos populacionais:**
  - 2024: **3.002.710** observações
  - 2025: **3.245.696** observações

> ⚠️ **Importante:** Os arquivos CSV dos microdados **não estão incluídos** neste repositório devido ao tamanho. Baixe-os diretamente no site do INEP e coloque-os na raiz do projeto com os nomes:
> - `resultados-enem-2024.csv`
> - `resultados-enem-2025.csv`

---

## 🧪 Metodologia

1. **Filtragem:** Mantêm-se apenas estudantes presentes na prova e com redação "Sem problemas".
2. **Análise exploratória:** Medidas-resumo (média, variância, quartis, etc.).
3. **Verificação de homogeneidade:** Decomposição SQT = SQD + SQE com Unidades Federativas como estratos.
4. **Verificação de normalidade:** Histogramas, assimetria, curtose, gráficos Q-Q, testes de Shapiro-Wilk e Anderson-Darling.
5. **Verificação de homoscedasticidade:** Boxplots, testes de Brown-Forsythe e Fligner-Killeen.
6. **Inferência:**
   - Estimador de Horvitz-Thompson (HT) sob AAS e AAE;
   - Teste de Wald unilateral à esquerda;
   - Cálculo do tamanho amostral: **n = 1.586** por edição.
7. **Comparação AAS vs. AAE:** Efeito do plano amostral (EPA), coeficiente de variação e aproximação relativa.

---

## 📈 Principais Resultados

### Medidas-resumo

| Medida | 2024 | 2025 |
|---|---|---|
| N | 3.002.710 | 3.245.696 |
| Média | 658,97 | 618,72 |
| Variância | 26.729,46 | 24.812,87 |
| Desvio padrão | 163,49 | 157,52 |
| Mediana | 640 | 600 |
| 1º quartil | 540 | 500 |
| 3º quartil | 800 | 720 |

### Decomposição da variância (estratos = UFs)

| Medida | 2024 | 2025 |
|---|---|---|
| Variação dentro dos estratos | 98,59% | 98,61% |
| Variação entre estratos | 1,41% | 1,39% |

> Como apenas ~1,4% da variação ocorre entre estratos, a AAS é tão eficiente quanto a AAE, sendo preferível por praticidade.

### Análise inferencial

| Resultado | AAS | AAE |
|---|---|---|
| Estimativa pontual de δ̂ | -47,4653 | -38,1020 |
| Erro padrão estimado | 5,6041 | 5,6570 |
| Estatística de Wald (W) | -8,4697 | -6,7353 |
| Valor crítico (z_α) | -1,6449 | -1,6449 |
| p-valor | < 2,22 × 10⁻¹⁶ | 8,18 × 10⁻¹² |
| Limite superior do IC unilateral 95% | -38,2474 | -28,7970 |
| **Decisão** | **Rejeita-se H₀** | **Rejeita-se H₀** |

### ✅ Conclusão

Há **evidência estatística** de que a nota média da redação do ENEM 2025 foi **menor** que a de 2024. Contudo, o estudo ressalta que:

- O resultado **não deve ser generalizado** para populações que incluam redações com nota zero por erros graves.
- A redução **não pode ser atribuída exclusivamente** ao rigor dos corretores: a diferença de dificuldade dos temas entre as edições é um fator confundidor que não pode ser descartado.

---

## ⚙️ Requisitos

- **Linguagem:** R
- **Pacotes:**
  - `dplyr` — manipulação de dados
  - `moments` — assimetria e curtose
  - `nortest` — testes de aderência (Anderson-Darling)
  - `car` — testes de Levene e Brown-Forsythe
  - `data.table` — leitura eficiente dos CSVs

Instalação:

```r
install.packages(c("dplyr", "moments", "nortest", "car", "data.table"))
