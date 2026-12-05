# Machine Learning - SIM BA

Trabalho prático da disciplina de Aprendizado de Máquina (UESB, 2026), Grupo 2.
Classificação de registros de óbito do Sistema de Informações sobre Mortalidade (SIM) de residentes na Bahia.

## Questão de pesquisa

Qual o ganho de desempenho na discriminação de óbitos por causas externas em relação aos demais óbitos registrados no SIM, entre residentes da Bahia de 2022 a 2025, ao acrescentar características demográficas e territoriais a um modelo baseado apenas em sexo e idade?

## Problema

- Tarefa: classificação binária supervisionada
- Alvo: 1 quando a causa básica (CAUSABAS) está no Capítulo XX da CID-10 (V01 a Y98), 0 nos demais casos
- Classe positiva: 53.508 dos 411.933 óbitos da base final (12,99%)

| Conjunto | Atributos |
|---|---|
| M1 | Sexo e idade |
| M2 | M1 + raça/cor, escolaridade (ESC2010) e situação conjugal |
| M3 | M2 + região de saúde de residência (28 regiões) |

## Métodos

- Algoritmos: Regressão Logística, Random Forest, KNN e MLP (scikit-learn), cada um com M1, M2 e M3
- Validação temporal: treino em 2022 e 2023, escolha de hiperparâmetros e limiar em 2024, reajuste com 2022 a 2024 e teste único em 2025
- Métricas: ROC-AUC e PR-AUC; o ganho é a diferença entre conjuntos
- Desbalanceamento: pesos por classe ou subamostragem, aplicados só no treino

## Dados

- Fonte: microdados da Declaração de Óbito por residência (DATASUS, arquivos `DOBA2022` a `DOBA2025.dbc`); 2022 a 2024 definitivos, 2025 preliminar
- Base do estudo (PC2): 412.692 óbitos não fetais de residentes na Bahia com 1 ano ou mais
- Base final (PC3): 411.933 óbitos, após excluir 227 idades acima de 110 anos e 532 óbitos com município de residência ignorado
- Divisão: treino 204.805 (2022 e 2023), validação 103.515 (2024) e teste 103.613 (2025)
- Regiões de saúde: Base Territorial do DATASUS, pacote de junho de 2026
- O dataset final não contém campos que permitam identificar pessoas

## Estrutura

```
data/         arquivos brutos e base do estudo gravados pelo PC2
docs/         relatórios e documentos dos pontos de controle
  artigos/    artigos da revisão bibliográfica e diretrizes TRIPOD+AI e PROBAST+AI
entregaveis/  uma subpasta por ponto de controle, com os entregáveis finais
figs/         figuras geradas pelos notebooks, uma subpasta por ponto de controle
notebooks/    notebooks de cada ponto de controle
```

## Como executar

Os notebooks são executados no Google Colab, em ordem, e trocam arquivos pela pasta compartilhada do grupo no Google Drive (`Drive-Grupo02`). O notebook `PC1_Notebook_Verificacao_Base_Grupo2.ipynb` consultou o servidor do DATASUS para levantar as informações da ficha técnica do PC1 e não precisa ser executado para reproduzir os resultados.

1. `PC2_Notebook_Carregamento_Grupo2.ipynb` baixa os arquivos do servidor do DATASUS, gera a base do estudo e grava os arquivos no Drive
2. `PC3_Notebook_Preparacao_Grupo2.ipynb` lê esses arquivos do Drive, faz a análise exploratória e a preparação e publica no Drive os arquivos com prefixo `pc3_v2_` (também disponíveis em `entregaveis/pc3/`)
3. `PC4_Notebook_Modelagem_Grupo2.ipynb` lê do Drive os arquivos `pc3_v2_`, ajusta a regressão logística, o Random Forest, o MLP e o KNN em M1, M2 e M3, avalia na validação de 2024 e publica no Drive os arquivos com prefixo `pc4_v1_` (os resultados também em `entregaveis/pc4/resultados/`; as probabilidades previstas para cada óbito ficam só no Drive). Com `RETREINAR = False`, os algoritmos já publicados são lidos do Drive em vez de treinados de novo.
4. `PC4_Notebook_Sem_Tratamento_Grupo2.ipynb` (complementar, a pedido do professor) treina de novo as configurações selecionadas no PC4 com a base do PC2, sem o pré-processamento do PC3, e compara o desempenho nos mesmos óbitos de 2024. Lê do Drive os arquivos `pc4_v1_` e publica os arquivos com prefixo `pc4_v1_sem_tratamento_` (os resultados também em `entregaveis/pc4/resultados_sem_tratamento/`).
5. `PC5_Notebook_Avaliacao_Final_Grupo2.ipynb` lê do Drive os arquivos `pc3_v2_` e os resultados `pc4_v1_`, reproduz os modelos selecionados no PC4, reajusta-os com 2022 a 2024, avalia uma única vez no teste de 2025 (métricas, ganhos entre conjuntos, comparação entre algoritmos, calibração e sensibilidade ao reajuste) e publica no Drive os arquivos com prefixo `pc5_v1_` (os resultados e o manifesto da execução também em `entregaveis/pc5/resultados/`; as probabilidades previstas para cada óbito ficam só no Drive)
6. `PC5_Notebook_Conferencia_Integracao_Grupo2.ipynb` (complementar à proposta de integração, `PC5_Proposta_Integracao_Grupo2.pdf`) confere nas fontes oficiais os números e fatos usados na proposta: baixa do FTP do DATASUS os arquivos do SIM (`DOBA2022` a `DOBA2025`) e do SINASC (`DNBA2022` a `DNBA2025`) da Bahia e consulta as tabelas 6579, 9514, 4714, 9543 e 10295 do SIDRA. Não usa o Drive e não depende dos notebooks anteriores; a execução leva cerca de 10 minutos.

Cada pasta de resultados tem um `LEIAME.md` que descreve os seus arquivos. A conta usada precisa ter acesso à pasta `Drive-Grupo02`. Os pré-processadores `.joblib` foram gravados com scikit-learn 1.6.1.

## Integrantes

<table>
<tr>
<td align="center">
<a href="https://github.com/camillamendess">
<img src="https://github.com/camillamendess.png" width="80" alt="Camilla Novaes Mendes"/><br/>
<sub><b>Camilla Novaes Mendes</b></sub>
</a>
</td>
<td align="center">
<a href="https://github.com/gabrielmarcone">
<img src="https://github.com/gabrielmarcone.png" width="80" alt="Gabriel Marcone Magalhães Santos"/><br/>
<sub><b>Gabriel Marcone Magalhães Santos</b></sub>
</a>
</td>
<td align="center">
<a href="https://github.com/Giovana-Fortunato">
<img src="https://github.com/Giovana-Fortunato.png" width="80" alt="Giovana Fortunato Costa Gomes"/><br/>
<sub><b>Giovana Fortunato Costa Gomes</b></sub>
</a>
</td>
<td align="center">
<a href="https://github.com/ItaloSLeao">
<img src="https://github.com/ItaloSLeao.png" width="80" alt="Ítalo de Souza Leão"/><br/>
<sub><b>Ítalo de Souza Leão</b></sub>
</a>
</td>
<td align="center">
<a href="https://github.com/Bytt13">
<img src="https://github.com/Bytt13.png" width="80" alt="Lucas de Menezes Chaves"/><br/>
<sub><b>Lucas de Menezes Chaves</b></sub>
</a>
</td>
</tr>
</table>

Prof. Geraldo Pereira Rocha Filho
