# Resultados do PC5 (teste de 2025)

Arquivos gravados por `PC5_Notebook_Avaliacao_Final_Grupo2.ipynb`, com prefixo `pc5_v1_`. Os 12 modelos selecionados no PC4 foram reajustados com os óbitos de 2022 a 2024 e avaliados uma única vez nos 103.613 óbitos de 2025. As probabilidades previstas para cada óbito ficam só na pasta do grupo no Drive (`pc5_v1_previsoes_teste_<algoritmo>.csv.gz`); o manifesto registra o SHA-256 de todos os arquivos, inclusive desses.

| Arquivo | Conteúdo |
|---|---|
| `pc5_v1_resultados_teste.csv` | ROC-AUC, PR-AUC, precisão, recall e F1 (com o limiar do PC4) e escore de Brier de cada modelo e das referências em 2025, e as métricas nos anos do ajuste |
| `pc5_v1_ganhos_teste.csv` | Ganhos M2 − M1, M3 − M2 e M3 − M1 em 2025, com intervalo de confiança de 95% do bootstrap pareado e conclusão com e sem a correção de Bonferroni (resposta à pergunta do estudo) |
| `pc5_v1_comparacao_algoritmos.csv` | Diferenças entre os quatro algoritmos, dois a dois, em cada conjunto, com intervalo de confiança e conclusão com e sem a correção |
| `pc5_v1_calibracao_resumo.csv` | Escore de Brier, média prevista, proporção observada e diferenças nas faixas de calibração de cada modelo |
| `pc5_v1_calibracao_faixas.csv` | Média prevista e proporção observada em cada uma das 10 faixas de calibração (dados da figura de calibração) |
| `pc5_v1_sensibilidade_reajuste.csv` | Modelos do PC4 (ajustados com 2022 e 2023) e modelos reajustados (2022 a 2024) no mesmo teste de 2025 |
| `pc5_v1_ajustes_<algoritmo>.csv` | Os dois ajustes de cada conjunto: a reprodução dos modelos do PC4, com as métricas de 2024 e a maior diferença para as previsões publicadas no PC4, e o reajuste final, com as métricas nos anos do ajuste e os tempos |
| `pc5_v1_redes_mlp.csv` | Épocas de cada uma das três redes do MLP em cada ajuste |
| `pc5_v1_manifesto.json` | Versões das bibliotecas usadas na execução e SHA-256 de cada arquivo publicado |
