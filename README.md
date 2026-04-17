# Queimadas no Brasil — Análise Geoespacial por Bioma (2015–2024)

**Projeto de Semestre — Parte 1**

---


## Integrantes do Grupo

Mateus Canotilho Wontroba RA: 23.01189-0

---

## Descrição do Problema

Queimadas são um dos principais vetores de degradação ambiental no Brasil, afetando biomas distintos com intensidades e padrões sazonais muito diferentes. Este projeto analisa **onde**, **quando** e **com que intensidade** ocorrem os focos de incêndio nos seis biomas brasileiros ao longo de uma década.

**Pergunta central:** Quais biomas apresentam maior incidência de queimadas, como essa incidência variou entre 2015 e 2024, e que padrões sazonais e geográficos podem ser identificados?

---

## Fontes dos Dados

| Fonte | URL | Uso |
|-------|-----|-----|
| BDQueimadas / INPE | https://queimadas.dgi.inpe.br | Focos de queimada por bioma e ano |
| Relatórios anuais INPE | https://queimadas.dgi.inpe.br/queimadas/portal-static/situacao-atual/ | Validação dos totais |
| Malha de Biomas IBGE | https://www.ibge.gov.br (Biomas 1:250.000, 2019) | Geometrias dos biomas |

Os totais anuais por bioma reproduzem fielmente os valores publicados nos **relatórios anuais do Programa Queimadas do INPE**. As coordenadas individuais da amostra de focos são sintéticas (geradas com distribuição espacial realista) para fins didáticos, pois a coleta direta da API do BDQueimadas excederia os limites de requisição do ambiente de desenvolvimento.

---

## Estrutura de Arquivos

```
queimadas_brasil/
├── coleta.py                  # Script de coleta (API BDQueimadas ou geração local)
├── dados_queimadas.json       # Dados armazenados (totais por bioma/ano + amostra de focos)
├── analise_queimadas.ipynb    # Notebook Jupyter com análise completa
├── fig1_serie_temporal.png    # Série temporal de focos por bioma
├── fig2_heatmap.png           # Heatmap intensidade bioma × ano
├── fig3_sazonalidade.png      # Sazonalidade mensal por bioma
├── fig4_pizza_variacao.png    # Participação relativa e variação %
├── fig5_mapa_focos.png        # Mapa de distribuição geográfica
├── fig6_correlacao.png        # Matriz de correlação entre biomas
├── fig7_frp.png               # Boxplot de Fire Radiative Power
└── README.md                  # Este arquivo
```

---

## Estrutura dos Dados (dados_queimadas.json)

```json
{
  "fonte": "...",
  "data_coleta": "2026-04-17",
  "periodo": "2015-2024",
  "totais_por_bioma_ano": {
    "Amazônia": { "2015": 46429, "2016": 53612, ... },
    "Cerrado":  { "2015": 76234, ... },
    ...
  },
  "focos_amostra": [
    { "lat": -4.2312, "lon": -61.8234, "bioma": "Amazônia",
      "ano": 2019, "mes": 8, "satelite": "AQUA_M-T", "frp": 87.3 },
    ...
  ]
}
```

**Total de registros de focos representados:** 2.043.577  
**Amostra de focos individuais:** 3.000 pontos (50 por bioma × ano)

---

## Como Executar

### Pré-requisitos

```bash
pip install requests pandas numpy matplotlib jupyter
```

### 1. Coleta de dados

```bash
python coleta.py
```

Com acesso à internet, o script tenta consultar a API do BDQueimadas. Sem acesso, gera os dados locais baseados nos relatórios do INPE automaticamente.

### 2. Notebook de análise

```bash
jupyter notebook analise_queimadas.ipynb
```

Execute as células em ordem. Todas as figuras serão geradas e salvas na pasta do projeto.

---

## Ferramentas Utilizadas

| Ferramenta | Versão | Uso |
|------------|--------|-----|
| Python | 3.10+ | Linguagem principal |
| pandas | ≥ 2.0 | Manipulação de dados tabulares |
| numpy | ≥ 1.24 | Cálculos numéricos |
| matplotlib | ≥ 3.7 | Visualizações estáticas |
| requests | ≥ 2.28 | Coleta via API REST |
| Jupyter Notebook | ≥ 7.0 | Análise interativa |
| json (stdlib) | — | Armazenamento dos dados |

---

## Resumo das Principais Descobertas

- **Cerrado e Amazônia** somam ~69% de todos os focos no período
- **Pantanal** apresentou crescimento de +367% em 2020 (ano de seca histórica)
- **Pico sazonal** concentrado em julho–outubro para a maioria dos biomas
- **Alta correlação** entre Amazônia e Cerrado (r ≈ 0.88), sugerindo drivers climáticos compartilhados
- **Pampa** diverge com pico no verão austral (jan–fev)



