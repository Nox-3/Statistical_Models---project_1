# Projeto 1 - Análise de Modelos Estatísticos

## 📋 Descrição do Projeto

Este projeto realiza análises de regressão linear múltipla em dois contextos diferentes: análise do impacto de propaganda nas vendas e previsão de preços de automóveis.

## 🎯 Objetivos

### Exercício 1: Análise de Propaganda e Vendas
Analisar o impacto de diferentes tipos de propaganda (TV, Rádio e Jornal) nas vendas, identificando quais canais de mídia têm maior influência.

### Exercício 2: Previsão de Preços de Automóveis
Desenvolver modelos de regressão para prever preços de carros usados com base em suas características, comparando diferentes abordagens de seleção de variáveis.

## 📊 Datasets

### Dataset 1: Propaganda
Contém informações sobre investimentos em propaganda e vendas resultantes:
- **TV**: Investimento em propaganda na TV
- **Radio**: Investimento em propaganda no rádio
- **Jornal**: Investimento em propaganda em jornais
- **Vendas**: Vendas resultantes (variável alvo)

### Dataset 2: Preços de Carros
Contém características de veículos e seus preços:
- **on road old**: Preço original do veículo
- **on road now**: Preço atual de mercado
- **years**: Idade do veículo em anos
- **km**: Quilometragem rodada
- **rating**: Avaliação do veículo
- **condition**: Condição do veículo (1-10)
- **economy**: Economia de combustível
- **top speed**: Velocidade máxima
- **hp**: Potência (cavalos)
- **torque**: Torque do motor
- **current price**: Preço atual (variável alvo)

## 🔧 Tecnologias Utilizadas

- **Python 3.x**
- **Pandas**: Manipulação e análise de dados
- **NumPy**: Computação numérica
- **Matplotlib & Seaborn**: Visualização de dados
- **Scikit-learn**: Modelagem de machine learning
- **Statsmodels**: Análise estatística e regressão
- **SciPy**: Testes estatísticos

## 📁 Estrutura do Projeto

```
Modelos_estatisticos - projeto_1/
│
├── datasets/
│   ├── propaganda (2).csv         # Dataset de propaganda
│   └── preco_carro.csv            # Dataset de preços de carros
│
├── Mod_estatisticos.ipynb         # Notebook principal
│
└── README.md                      # Este arquivo
```

## 🚀 Como Executar

### Pré-requisitos

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy jupyter
```

### Executando o Notebook

1. Clone o repositório ou baixe os arquivos
2. Certifique-se de que os arquivos CSV estão na pasta `datasets/`
3. Abra o Jupyter Notebook:
   ```bash
   jupyter notebook Mod_estatisticos.ipynb
   ```
4. Execute as células sequencialmente

## 📈 Metodologia

### Exercício 1: Análise de Propaganda

#### 1. Análise Descritiva
- Estatísticas descritivas das variáveis
- Distribuição dos investimentos em propaganda

#### 2. Análise de Correlação
- Matriz de correlação entre variáveis
- Matriz de covariância
- Mapa de calor das correlações

#### 3. Modelo de Regressão Múltipla
- Variáveis independentes: TV, Rádio, Jornal
- Variável dependente: Vendas
- Análise de coeficientes e significância estatística

#### 4. Análise de Resíduos
- Gráfico de resíduos vs valores ajustados
- Gráfico Q-Q para verificar normalidade
- Verificação de pressupostos do modelo

#### 5. Análise de Multicolinearidade
- Cálculo do VIF (Variance Inflation Factor)
- Identificação de problemas de multicolinearidade

### Exercício 2: Previsão de Preços de Carros

#### 1. Análise Descritiva
- Estatísticas descritivas das características dos veículos
- Distribuição de preços

#### 2. Análise de Correlação
- Identificação das variáveis mais correlacionadas com o preço
- Matriz de correlação completa
- Matriz de covariância

#### 3. Modelagem Comparativa

**Modelo 1: Todas as Variáveis**
- Utiliza todas as 10 variáveis disponíveis
- Baseline para comparação

**Modelo 2: Top 3 Variáveis**
- Utiliza as 3 variáveis mais correlacionadas com o preço
- Modelo simplificado

**Modelo 3: Top 5 Variáveis**
- Utiliza as 5 variáveis mais correlacionadas com o preço
- Equilíbrio entre simplicidade e precisão

#### 4. Avaliação dos Modelos
- Comparação de R², R² ajustado, AIC e BIC
- Análise de resíduos
- Verificação de multicolinearidade (VIF)
- Detecção de outliers (Z-score)

## 📊 Resultados

### Exercício 1: Propaganda e Vendas

**Correlações com Vendas:**
- **TV**: 0.78 (correlação forte)
- **Rádio**: 0.58 (correlação moderada)
- **Jornal**: 0.23 (correlação fraca)

**Modelo de Regressão:**
- **R²**: 0.897 (89.7% da variância explicada)
- **R² ajustado**: 0.896
- **Coeficientes significativos**: TV e Rádio (p < 0.001)
- **Coeficiente não significativo**: Jornal (p = 0.860)

**Interpretação:**
- TV tem o maior impacto nas vendas (coef: 0.0458)
- Rádio também contribui significativamente (coef: 0.1885)
- Jornal não apresenta efeito estatisticamente significativo

**Multicolinearidade:**
- VIF < 4 para todas as variáveis (sem problemas graves)

### Exercício 2: Preços de Carros

**Variáveis Mais Correlacionadas com Preço:**
1. **km** (quilometragem): -0.936 (correlação negativa forte)
2. **on road now**: 0.283
3. **on road old**: 0.233
4. **condition**: 0.110
5. **rating**: 0.035

**Comparação dos Modelos:**

| Modelo | R² | R² Ajustado | AIC | BIC |
|--------|-----|-------------|-----|-----|
| **Todas as variáveis** | **0.995** | **0.995** | **20,999** | **21,053** |
| Top 3 variáveis | 0.143 | 0.141 | 26,180 | 26,199 |
| Top 5 variáveis | 0.147 | 0.143 | 26,179 | 26,208 |

**Melhor Modelo: Todas as Variáveis**
- Explica 99.5% da variância nos preços
- Melhor desempenho em todas as métricas
- Quilometragem (km) é o preditor mais importante

**Observação sobre Multicolinearidade:**
- Modelos simplificados apresentam VIF alto para "on road old" e "on road now" (>70)
- Indica forte multicolinearidade entre essas variáveis
- Modelo completo gerencia melhor essas relações

## 🔍 Principais Descobertas

### Propaganda
1. TV é o canal mais efetivo para impulsionar vendas
2. Rádio complementa bem a estratégia de TV
3. Jornal não demonstra impacto significativo nas vendas
4. Modelo explica quase 90% da variação nas vendas

### Preços de Carros
1. Quilometragem é o fator mais importante (correlação negativa forte)
2. Preços de mercado (old/now) também são relevantes
3. Condição do veículo tem impacto moderado
4. Modelo com todas as variáveis é superior aos simplificados
5. Não foram detectados outliers significativos

## 📝 Observações

- Pressupostos de regressão linear verificados através de análise de resíduos
- Modelos apresentam boa aderência aos dados
- Multicolinearidade controlada nos modelos finais
- Análises estatísticas completas com testes de significância

## 👨‍💻 Autor

Projeto desenvolvido por Lucas para fins de estudo e aprendizado.

## 📄 Licença

Este projeto é de código aberto e está disponível para fins educacionais.

---

**Nota**: Este projeto demonstra técnicas fundamentais de regressão linear múltipla e análise estatística aplicadas a problemas reais de negócios.
