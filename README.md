Sobre o Projeto

Este projeto aplica métodos de Álgebra Linear para analisar uma base de dados de recrutamento e prever quais candidatos possuem maior probabilidade de contratação. A partir da matriz de características (X) e do vetor de decisões reais (y), o modelo calcula pesos via Mínimos Quadrados e Pseudoinversa de Moore-Penrose, gera scores para cada candidato e cria um ranking ordenado.

Além da análise matemática, o projeto discute os impactos éticos do uso de modelos automatizados em processos seletivos.

Objetivos

Analisar estatisticamente o comportamento histórico de contratações.

Aplicar conceitos de Álgebra Linear (Xw ≈ y).

Gerar previsões de score para cada candidato.

Identificar os 5 melhores candidatos com base nos pesos aprendidos.

Classificar um candidato hipotético.

Discutir limitações e riscos éticos do modelo.
________________________________________________________________________________

Estrutura do Código

1. Carregamento e preparação dos dados

Uso de pandas, numpy, pathlib e matplotlib.

Separação da base em:

X: matriz de características

y: variável alvo (HiringDecision)

2. Cálculo dos pesos

Métodos utilizados:

🔹 np.linalg.lstsq() — Mínimos Quadrados

🔹 np.linalg.pinv() — Pseudoinversa de Moore-Penrose

Ambos geram o vetor w, que representa a influência de cada feature sobre a chance de ser contratado.

Resultado: os dois vetores praticamente idênticos (diferença ≈ 1e-16).

3. Geração de Scores e Ranking

Cálculo: Score = X · w

Ordenação dos candidatos do maior para o menor score.

Seleção dos Top 5 candidatos.

Recuperação dos dados originais desses candidatos.

4. Classificação de um novo candidato

Um perfil hipotético é criado e seu score calculado, incluindo sua posição no ranking.

5. Visualizações

O código produz três gráficos:

Distribuição dos scores

Importância dos pesos (w)

Relação entre score e HiringDecision

__________________________________________________________________________

Principais Resultados
🔹 Feature mais relevante:

EducationLevel — maior peso positivo no vetor w.

🔹 Feature com impacto negativo mais forte:

RecruitmentStrategy — reduz a probabilidade de contratação.

🔹 Coerência dos Top 5:

Todos foram contratados e possuem características compatíveis com o que o modelo mais valoriza.

🔹 Score do candidato hipotético:

Modelado para ter alto score, posiciona-se na segunda posição do ranking — sendo provável sua contratação.

_________________________________________________________________________________

Dataset

Utilizado:
Predicting Hiring Decisions in Recruitment Data
Disponível em: [Kaggle (Rabie El Kharoua)](https://www.kaggle.com/datasets/rabieelkharoua/predicting-hiring-decisions-in-recruitment-data/)
