# Predição do Tempo de Permanência em UTI com Aprendizado de Máquina

Projeto de Iniciação Científica (PVIC) da Universidade Estadual de Feira de Santana (UEFS), realizado entre setembro de 2024 e agosto de 2025 por Davi Jatobá Galdino, com orientação de Tiago Amador Coelho.

O projeto estima, em dias, quanto tempo um paciente adulto permanece na UTI (*Length of Stay*, LOS), a partir dos dados de admissão e das primeiras 24 horas de monitoramento. Os dados vêm da MIMIC-III v1.4, e o modelo final usa LightGBM.

## Resultados

Desempenho do modelo final, com 70% das internações para treino e 30% para teste:

| Conjunto | R² | RMSE (dias) |
| --- | --- | --- |
| Treino | 0,79 | 1,58 |
| Teste | 0,42 | 2,57 |

No teste, o modelo explica cerca de 42% da variação do tempo de permanência. A diferença entre treino e teste sugere algum grau de *overfitting*.

### Comparação entre algoritmos e janelas de tempo

Antes do modelo final, foram comparados LightGBM, XGBoost e Random Forest com dados de 24, 36, 48, 72 e 96 horas e de toda a internação. O LightGBM teve o melhor resultado em todas as janelas.

| R² no teste | RMSE no teste |
| --- | --- |
| ![R² por janela de tempo](docs/figuras/r2_por_janela.png) | ![RMSE por janela de tempo](docs/figuras/rmse_por_janela.png) |

O desempenho melhora conforme aumenta o tempo de coleta. O modelo final usa a janela de 24 horas para permitir uma predição antecipada.

Os notebooks deste repositório reproduzem apenas o modelo final. Os experimentos com os outros algoritmos e janelas não estão incluídos.

## Método

1. **Seleção das internações:** ficam apenas adultos, sem óbito na internação hospitalar e com permanência de 1 a 21 dias na UTI. Das 61.532 internações da base, restam 38.824.
2. **Dados de admissão:** tipo de admissão, primeira unidade de UTI e quantidade de diagnósticos por grupo da CID-9.
3. **Dados de monitoramento:** medições numéricas das primeiras 24 horas, sem registros com erro, alerta ou interrupção. Cada medição é resumida pela média, normalizada por *z-score*, e pelo desvio padrão.
4. **Seleção de atributos:** ficam os 5% mais importantes, segundo um LightGBM com parâmetros padrão.
5. **Modelo final:** LightGBM ajustado com `GridSearchCV` e validação cruzada de 3 partes.

## Dificuldades e trabalhos futuros

- O tempo de permanência depende de muitos fatores, e os resultados variam conforme o grupo de pacientes, a duração da internação e a janela de coleta.
- As restrições de hardware limitaram alguns testes, como o preenchimento de dados com KNN e buscas maiores de hiperparâmetros.
- Trabalhos futuros podem integrar outras bases, analisar melhor cada atributo e testar mais técnicas de tratamento dos dados.

## Estrutura

```text
.
├── icu-admissions/
│   └── data-preprocessing.ipynb   # 1. Seleção das internações e dados de admissão
├── chartevents/
│   └── data_preprocessing.ipynb   # 2. Monitoramento, atributos e seleção
├── model_create.ipynb             # 3. Ajuste e avaliação do modelo final
├── docs/figuras/                  # Gráficos de resultados
└── data/                          # Arquivos da MIMIC-III (não versionados)
```

## Como executar

### 1. Obter os dados

A MIMIC-III tem acesso controlado e não é distribuída neste repositório. Solicite o acesso à [MIMIC-III v1.4 na PhysioNet](https://physionet.org/content/mimiciii/1.4/) e coloque estes arquivos, descompactados, na pasta `data/`:

```text
ADMISSIONS.csv
CHARTEVENTS.csv
DIAGNOSES_ICD.csv
ICUSTAYS.csv
PATIENTS.csv
```

Não versione arquivos com dados de pacientes, nem os gerados pelos notebooks.

### 2. Criar o ambiente

```bash
conda create -n uti-los python=3.13
conda activate uti-los
pip install "pandas<3" scikit-learn lightgbm scipy jupyter
```

### 3. Executar os notebooks

Execute nesta ordem, pois cada um usa o arquivo gerado pelo anterior:

1. `icu-admissions/data-preprocessing.ipynb`
2. `chartevents/data_preprocessing.ipynb`
3. `model_create.ipynb`

A tabela `CHARTEVENTS` tem cerca de 33 GB e é lida em partes. O projeto foi desenvolvido em um notebook com 16 GB de RAM.

## Referências

- Johnson, A. E. W. et al. (2016). MIMIC-III, a freely accessible critical care database. *Scientific Data*, 3, 160035.
- Ke, G. et al. (2017). LightGBM: A highly efficient gradient boosting decision tree. *Advances in Neural Information Processing Systems*, 30.
- Hempel, L., Sadeghi, S., & Kirsten, T. (2023). Prediction of intensive care unit length of stay in the MIMIC-IV dataset. *Applied Sciences*, 13(12), 6930.
- Cummings, D. (2018). Predicting hospital length-of-stay at time of admission. *Towards Data Science*.

## Licença

O código está disponível sob a licença [MIT](LICENSE). Os dados da MIMIC-III seguem os termos de uso da PhysioNet.
