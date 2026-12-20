# mlops-pipeline

Autor: Igor Camara

Pipeline modularizado de clustering geográfico com KMeans para o exercício de modularização da disciplina de MLOps.

## Estrutura do projeto

```
mlops-pipeline/
├── data/
│   └── raw/
│       └── points.csv       # 300 pontos sintéticos (lat/lng)
├── src/
│   ├── data.py              # leitura do CSV e normalização com StandardScaler
│   ├── train.py             # treino do KMeans
│   ├── evaluate.py          # cálculo de inertia e silhouette_score
│   └── predict.py           # classificação de ponto e distância geodésica em km
├── outputs/
│   └── metrics.json         # métricas e predição de exemplo
├── generate_data.py
├── main.py
└── requirements.txt
```

## Como rodar

Instale as dependências:

```bash
pip install -r requirements.txt
```

Gere os dados sintéticos e execute o pipeline:

```bash
python generate_data.py
python main.py
```

O script `main.py` carrega `data/raw/points.csv`, normaliza as coordenadas, treina o `KMeans` com 5 clusters (`random_state=42`), calcula as métricas e salva o resultado em `outputs/metrics.json` junto da predição para o ponto `(-23.55, -46.63)`.
