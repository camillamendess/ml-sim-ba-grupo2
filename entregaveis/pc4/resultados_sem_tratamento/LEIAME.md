# Resultados da análise complementar sem o pré-processamento do PC3

Arquivos gravados por `PC4_Notebook_Sem_Tratamento_Grupo2.ipynb`, com prefixo `pc4_v1_sem_tratamento_`. As 12 configurações selecionadas no PC4 foram ajustadas de novo com a base do PC2, sem o pré-processamento do PC3, e comparadas com os modelos do PC4 nos mesmos 103.515 óbitos de 2024. As probabilidades previstas ficam só na pasta do grupo no Drive.

| Arquivo | Conteúdo |
|---|---|
| `pc4_v1_sem_tratamento_comparacao.csv` | ROC-AUC e PR-AUC de cada modelo com e sem o pré-processamento, com a diferença, o intervalo de confiança de 95% do bootstrap pareado e a conclusão com e sem a correção de Bonferroni |
| `pc4_v1_sem_tratamento_ganhos.csv` | Ganhos entre conjuntos com e sem o pré-processamento, e se a conclusão muda |
| `pc4_v1_sem_tratamento_validacao_completa.csv` | Métricas nos 103.515 óbitos comuns às duas versões e em todos os 103.690 óbitos de 2024 da base do PC2 |
| `pc4_v1_sem_tratamento_ajustes.csv` | Colunas usadas, avisos de convergência, épocas do MLP, empates do KNN e tempo de cada ajuste |
