# Resultados do PC4 (validação de 2024)

Arquivos gravados por `PC4_Notebook_Modelagem_Grupo2.ipynb`, com prefixo `pc4_v1_`. Todos os modelos foram ajustados com os óbitos de 2022 e 2023 e avaliados nos 103.515 óbitos de 2024. As probabilidades previstas para cada óbito ficam só na pasta do grupo no Drive (`pc4_v1_previsoes_validacao_<algoritmo>.csv.gz`).

| Arquivo | Conteúdo |
|---|---|
| `pc4_v1_comparacao.csv` | Configuração selecionada de cada algoritmo em M1, M2 e M3 e as duas referências (sem informação e taxa por perfil), com ROC-AUC e PR-AUC no treino e na validação, limiar, precisão, recall e F1 |
| `pc4_v1_ganhos.csv` | Ganhos M2 − M1, M3 − M2 e M3 − M1 de cada algoritmo, com intervalo de confiança de 95% do bootstrap pareado e conclusão com e sem a correção de Bonferroni |
| `pc4_v1_resultados_<algoritmo>.csv` | Para cada conjunto, a melhor configuração com e a melhor sem tratamento do desbalanceamento (`selecionada` indica a escolhida), com métricas, limiar e tempos |
| `pc4_v1_resultados_referencias.csv` | As duas referências de comparação |
| `pc4_v1_grade_<algoritmo>.csv` | Todas as configurações testadas na busca e a ROC-AUC e a PR-AUC de cada uma na validação |
| `pc4_v1_grade_logistica_idade_faixas.csv` e `pc4_v1_resultados_logistica_idade_faixas.csv` | Análise de sensibilidade da regressão logística com a idade em faixas |
| `pc4_v1_importancia_random_forest.csv` | Importância dos atributos do Random Forest em M3, por permutação |
| `pc4_v1_sementes_mlp.csv` | Desempenho e épocas de cada uma das três redes (sementes 42, 43 e 44) das configurações do MLP registradas em `pc4_v1_resultados_mlp.csv` |
