# Cálculo Numérico — UNIFESP

![Python](https://img.shields.io/badge/Python-3-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google-Colab-F9AB00?logo=googlecolab&logoColor=white)

Repositório com as atividades, aulas e tarefas que desenvolvi na disciplina de **Cálculo Numérico** na **Universidade Federal de São Paulo (UNIFESP)**, ao longo de 2026. Cada notebook combina teoria (com demonstrações em LaTeX), implementação própria dos algoritmos em Python, validação contra bibliotecas numéricas e análise crítica dos resultados.

**Profª. Dra. Raquel Jahara Lobosco**

**raquel.lobosco@unifesp.br**

A disciplina percorreu quatro grandes blocos: **erros e aritmética de máquina**, **zeros de funções**, **sistemas lineares** e **interpolação**. Em todos eles, a pergunta que guiou o trabalho foi a mesma: *o número que o computador devolveu é confiável, e por quê?*

## Sumário

- [Linha do tempo](#linha-do-tempo)
- [Conteúdo por unidade](#conteúdo-por-unidade)
  - [Unidade 1 — Erros e estabilidade numérica](#unidade-1--erros-e-estabilidade-numérica)
  - [Unidade 2 — Zeros de funções](#unidade-2--zeros-de-funções)
  - [Unidade 3 — Sistemas de equações lineares](#unidade-3--sistemas-de-equações-lineares)
  - [Unidade 4 — Interpolação e análise de erro](#unidade-4--interpolação-e-análise-de-erro)
- [Mapa de aplicações](#mapa-de-aplicações)
- [Competências desenvolvidas](#competências-desenvolvidas)
- [Principais aprendizados](#principais-aprendizados)
- [Tecnologias](#tecnologias)
- [Como executar](#como-executar)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Autor](#autor)

## Linha do tempo

As datas correspondem aos commits no GitHub (quando cada notebook foi salvo a partir do Colab).

| Período | Tema | Notebook | Colab |
|---|---|---|---|
| 26/08 – 01/09 | Erros, truncamento, arredondamento e propagação | [Atividade_1_CN](Atividade_1_CN.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidgeraldi/Calculo-Numerico-UNIFESP/blob/main/Atividade_1_CN.ipynb) |
| 07/09 | Estabilidade numérica e overflow (float32 × float64) | [Atividade_2_CN](Atividade_2_CN.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidgeraldi/Calculo-Numerico-UNIFESP/blob/main/Atividade_2_CN.ipynb) |
| 28/09 | Bisseção, Newton e secante | [atividade3_calculo_numerico](atividade3_calculo_numerico.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidgeraldi/Calculo-Numerico-UNIFESP/blob/main/atividade3_calculo_numerico.ipynb) |
| 30/09 | Eliminação de Gauss, pivoteamento e fatoração LU | [Atividade_4_Sistemas_Lineares_Gauss_LU](Atividade_4_Sistemas_Lineares_Gauss_LU.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidgeraldi/Calculo-Numerico-UNIFESP/blob/main/Atividade_4_Sistemas_Lineares_Gauss_LU.ipynb) |
| 05/10 | Lista de exercícios de sistemas lineares | [Atividade_5](Atividade_5.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidgeraldi/Calculo-Numerico-UNIFESP/blob/main/Atividade_5.ipynb) |
| 11/11 | Decomposição de Cholesky | [Aula_Cholesky_Calculo_Numerico](Aula_Cholesky_Calculo_Numerico.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidgeraldi/Calculo-Numerico-UNIFESP/blob/main/Aula_Cholesky_Calculo_Numerico.ipynb) |
| 17/11 | Diferenças divididas de Newton, splines e erro de interpolação | [Continuacao_Interpolacao_Calculo_Numerico(2)](Continuacao_Interpolacao_Calculo_Numerico%282%29.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidgeraldi/Calculo-Numerico-UNIFESP/blob/main/Continuacao_Interpolacao_Calculo_Numerico%282%29.ipynb) |
| 18/11 | Interpolação polinomial: conceitos, Runge e comparação de ferramentas | [Atividade_Explanatoria_Interpolacao_Polinomial](Atividade_Explanatoria_Interpolacao_Polinomial.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidgeraldi/Calculo-Numerico-UNIFESP/blob/main/Atividade_Explanatoria_Interpolacao_Polinomial.ipynb) |
| 18/11 | Tarefa investigativa: erros de interpolação em uma barra aquecida | [Tarefa_Interpolacao_Erros](Tarefa_Interpolacao_Erros.ipynb) | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/davidgeraldi/Calculo-Numerico-UNIFESP/blob/main/Tarefa_Interpolacao_Erros.ipynb) |

## Conteúdo por unidade

### Unidade 1 — Erros e estabilidade numérica

**Temas estudados**
- Erro absoluto, relativo e percentual; diferença entre truncamento e arredondamento.
- Representação em ponto flutuante (`float32` × `float64`), perda de significância e cancelamento catastrófico.
- Propagação de erros e aproximação linear de primeira ordem.
- Estabilidade de esquemas explícitos de diferenças finitas (critério `r ≤ 0,5`) e overflow como manifestação computacional da instabilidade.

**Aplicações desenvolvidas**
- **Atividade 1** — funções próprias `Eabs`, `Erel`, `Eper` e `trunc_decimal` para comparar arredondamento e truncamento em 0 a 4 casas decimais; análise estatística de medições de pressão arterial (média e desvio-padrão dos dados originais, arredondados e truncados); sensibilidade da vazão de **Hagen–Poiseuille** ao raio (`Q ∝ r⁴`) e à viscosidade; estudo de um **nanocateter** com a aproximação `ΔQ/Q ≈ 4Δr/r`, comparando duas formulações algebricamente equivalentes do erro relativo para evidenciar o cancelamento catastrófico; síntese visual com animação (GIF).
- **Atividade 2** — simulação da **difusão de velocidade entre duas placas** (`H = 0,01 m`, `ν = 10⁻⁴ m²/s`) por diferenças finitas explícitas. Cálculo de `Δy`, de `Δt_max` teórico e de `r = νΔt/Δy²`; execução em `float32` e `float64` com detecção de overflow; refinamento da malha (21 → 41 pontos) e escolha de um `Δt` estável; comparação do perfil final com a solução estacionária `u(y) = U(1 − y/H)` pelo erro máximo `E∞`.

**Principais conclusões**
- Nos dados testados, o arredondamento nunca produziu erro maior que o truncamento; o truncamento deslocou a média das pressões de forma sistemática.
- Pequenas incertezas em parâmetros de potência alta (como `r⁴`) são amplificadas no resultado.
- Refinar a malha reduz o `Δt_max` permitido: o mesmo `Δt` que era estável pode passar a divergir.
- Precisão aritmética alta não garante validade física do modelo, sobretudo em escalas nanométricas.

### Unidade 2 — Zeros de funções

**Temas estudados**
- Métodos da **bisseção**, de **Newton** e da **secante**.
- Ordem de convergência (linear, quadrática, superlinear), critérios de parada e casos de falha.

**Aplicação desenvolvida**
- **Atividade 3** — implementação dos três métodos com uma estrutura de resultado padronizada (`dataclass`), critério de parada duplo (`|xₖ₊₁ − xₖ| < tol` **e** `|f(xₖ₊₁)| < tol`) e tratamento explícito de falhas: `f(a)·f(b) > 0`, derivada nula, denominador nulo, valores não finitos e estouro de iterações. Testada em quatro funções (`x² − 2`, `x³ − x − 2`, `e⁻ˣ − x`, `x³ − 2x + 2`), com tabela comparativa exportada em CSV e **animações em GIF** do comportamento de cada método.

**Principais conclusões**
- Para `x² − 2` com tolerância `10⁻⁶`, a bisseção precisou de 21 iterações, a secante de 6 e Newton de 4.
- Newton é o mais rápido, mas frágil: em `x³ − 2x + 2` com `x₀ = 0`, o método entra em ciclo e não converge. A bisseção é lenta, porém garantida quando há mudança de sinal.
- A secante dispensa a derivada, ao custo de uma convergência um pouco mais lenta que a de Newton.

### Unidade 3 — Sistemas de equações lineares

**Temas estudados**
- **Eliminação de Gauss** com substituição regressiva; operações elementares; matriz aumentada.
- **Pivoteamento parcial** e por que pivôs nulos ou pequenos comprometem o método.
- **Resíduo** `r = b − Ax̂` como verificação, e seus limites em sistemas mal condicionados.
- **Fatoração LU (Doolittle)**, substituição progressiva e quando preferir LU a Gauss (várias soluções com a mesma matriz).
- Classificação de sistemas por posto: solução única, infinitas soluções ou sistema impossível.
- **Decomposição de Cholesky** (`A = LLᵀ`): simetria, autovalores, **critério de Sylvester** (menores principais líderes), dedução elemento a elemento das fórmulas de `lⱼⱼ` e `lᵢⱼ`, e contraste entre métodos diretos e iterativos (o método de Jacobi aparece como referência conceitual).

**Aplicações desenvolvidas**
- **Atividade 4** — algoritmos implementados do zero: `eliminacao_gauss_sem_pivoteamento`, `gauss_pivoteamento_parcial`, `doolittle_sem_pivoteamento`, `substituicao_regressiva` e `substituicao_progressiva`. Visualizações didáticas: **GIFs passo a passo** da eliminação de Gauss e da fatoração LU, e interpretação geométrica de um sistema 3×3 como **três planos no espaço** (a solução é o ponto de interseção). Exemplo de motivação: balanço térmico em uma rede de nós.
- **Atividade 5** — lista de exercícios: verificação de soluções em forma matricial, classificação de sistemas pelo posto de `A` e de `[A|b]`, Gauss implementado e conferido com `numpy.linalg.solve`, e **modelo de balanço térmico** de três nós (matriz simétrica definida positiva e diagonalmente dominante, resíduo nulo).
- **Aula de Cholesky** — função `cholesky_manual` com substituições progressiva e regressiva, conferência com `numpy.linalg.cholesky` e `numpy.linalg.solve` (sem formar a inversa de `A`), e exercício completo com `A` 3×3: verificação das condições, fatoração, resolução e resíduo.

**Principais conclusões**
- Sem pivoteamento, o método falha quando surge pivô nulo e pode ser instável com pivôs muito pequenos.
- Fatorar uma vez e resolver várias vezes (LU ou Cholesky) é mais eficiente do que refazer a eliminação.
- Cholesky só vale para matrizes simétricas definidas positivas, mas aproveita essa estrutura para fatorar com menos operações do que a LU geral.

### Unidade 4 — Interpolação e análise de erro

**Temas estudados**
- Interpolação × extrapolação; nós, unicidade e grau do polinômio interpolador (`m` nós determinam um único polinômio de grau ≤ `m − 1`).
- **Forma de Newton** e tabela de **diferenças divididas**; atualização do interpolador ao acrescentar um novo nó sem recalcular os coeficientes anteriores.
- **Forma baricêntrica de Lagrange**, **splines** (linear, quadrática e cúbica natural) e interpolação global × por partes.
- **Fenômeno de Runge**, nós equiespaçados × **nós de Chebyshev–Lobatto**.
- Fórmula do erro de interpolação e métricas de erro: erro máximo, **MAE** e **RMSE**.
- Interpolação × regressão.

**Aplicações desenvolvidas**
- **Atividade explanatória** — construção do polinômio com `numpy.polynomial.Polynomial.fit`, conferência numérica nos nós, validação cruzada com **WolframAlpha** e **GeoGebra**, experimento de sensibilidade (alterar uma única medição e observar o efeito global na curva) e demonstração do fenômeno de Runge com até 15 nós equiespaçados.
- **Continuação** — `tabela_diferencas_divididas` e `newton_avaliar` implementadas manualmente; comparação entre interpolação global e `CubicSpline`; interpolação de `eˣ` com os nós 0, 0,5 e 1 e comparação com o valor exato em 0,25 e 0,75 (erros absolutos da ordem de `10⁻²`).
- **Tarefa investigativa** — reconstrução do perfil de temperatura de uma **barra aquecida** de 6 m em regime estacionário (`k·T'' + q‴ = 0`, com temperaturas prescritas nas extremidades, 18 °C e 20,4 °C), usando o perfil analítico como referência. Comparação de Lagrange baricêntrico, spline linear, spline quadrática (implementada manualmente) e spline cúbica natural; estudo de `N = 5, 9, 13, 17` com nós equiespaçados e de Chebyshev; varredura de `N = 4` a `40` em escala logarítmica, com medição de tempo de construção e de avaliação; e **relatório com recomendação técnica** (poucos sensores exatos, muitos sensores, posicionamento nas bordas, extrapolação e limitações).

**Principais conclusões**
- Passar exatamente pelos pontos não prova que o modelo represente bem o que acontece entre eles, nem que os dados sejam livres de ruído.
- Polinômios globais de grau alto em nós equiespaçados oscilam nas bordas; nós de Chebyshev ou splines contornam o problema.
- Na recomendação técnica, com sensores ruidosos o caminho indicado é evitar a interpolação exata e usar mínimos quadrados ou splines de suavização (essa discussão é conceitual: o notebook não simula ruído).
- Extrapolar além do intervalo medido é arriscado, pois os polinômios divergem rapidamente.

## Mapa de aplicações

| Problema de engenharia ou ciência | Conceito numérico aplicado | Notebook |
|---|---|---|
| Medições de pressão arterial | Erro de representação, média e desvio-padrão | Atividade 1 |
| Escoamento em tubos e nanocateter (Hagen–Poiseuille) | Propagação de erro e cancelamento catastrófico | Atividade 1 |
| Difusão de velocidade entre placas | Diferenças finitas explícitas, estabilidade e overflow | Atividade 2 |
| Raízes de funções não lineares | Bisseção, Newton e secante | Atividade 3 |
| Balanço térmico em rede de nós | Gauss, LU e Cholesky | Atividades 4 e 5, Cholesky |
| Geometria de sistemas lineares | Interseção de planos 3D | Atividade 4 |
| Medições de temperatura em barra aquecida | Interpolação (Lagrange, splines, Chebyshev) e métricas de erro | Tarefa de Interpolação |

## Competências desenvolvidas

**Fundamentos de análise numérica**
- Quantificar, classificar e rastrear fontes de erro (modelo, truncamento, arredondamento, propagação).
- Avaliar estabilidade e condicionamento de um método antes de confiar em seu resultado.
- Escolher o método adequado ao problema, comparando custo, convergência e robustez.

**Programação científica**
- Implementar algoritmos numéricos do zero em Python (NumPy, SciPy, Pandas e Matplotlib), com docstrings e tratamento de casos de falha.
- Organizar código reutilizável (funções puras, `dataclass`, parâmetros de configuração no topo do notebook).
- Usar vetorização, detectar overflow com `np.errstate` e medir desempenho com `time.perf_counter`.
- Gerar visualizações e animações (GIF) para explicar o comportamento de algoritmos.

**Verificação e pensamento crítico**
- Validar implementações contra bibliotecas de referência (`numpy.linalg`, `scipy.interpolate`) e ferramentas externas.
- Usar resíduo, erro máximo, MAE e RMSE como critérios objetivos de qualidade.
- Reconhecer os limites de um modelo e de um método, incluindo extrapolação, mau condicionamento e validade física.

**Modelagem aplicada**
- Traduzir problemas de mecânica dos fluidos, transferência de calor e medicina em modelos matemáticos resolvíveis.
- Interpretar fisicamente resultados numéricos, inclusive quando o método falha.

**Comunicação técnica**
- Redigir notebooks autoexplicativos, com demonstrações em LaTeX, tabelas comparativas e conclusões fundamentadas.
- Escrever relatórios e recomendações técnicas a partir de evidência experimental, em atividades individuais e em grupo.

## Principais aprendizados

1. **Mais dígitos não significam mais verdade.** A validade do modelo importa tanto quanto a precisão aritmética.
2. **Truncar erra mais que arredondar**, e o erro do truncamento tem viés.
3. **Estabilidade não é precisão.** Um esquema instável diverge, por mais fina que seja a máquina.
4. **Velocidade e robustez nem sempre andam juntas.** Newton é rápido e frágil; a bisseção é lenta e segura.
5. **Pivoteamento e resíduo são ferramentas de verificação**, não detalhes de implementação.
6. **Interpolar não é modelar.** Passar pelos pontos não é o mesmo que representar o fenômeno.

## Tecnologias

- **Linguagem:** Python 3
- **Bibliotecas:** NumPy, SciPy, Pandas, Matplotlib, imageio
- **Ambiente:** Jupyter Notebook / Google Colab
- **Documentação matemática:** LaTeX nas células Markdown

## Como executar

**No Google Colab (recomendado):** use o botão *Open in Colab* da [linha do tempo](#linha-do-tempo). Nenhuma instalação é necessária.

**Localmente:**

```bash
git clone https://github.com/davidgeraldi/Calculo-Numerico-UNIFESP.git
cd Calculo-Numerico-UNIFESP

python -m venv .venv
source .venv/bin/activate        # no Windows: .venv\Scripts\activate

pip install numpy scipy pandas matplotlib imageio jupyter
jupyter notebook
```

> O notebook `atividade3_calculo_numerico.ipynb` importa `google.colab.files` (usado para baixar os GIFs gerados). Fora do Colab, remova ou comente essa importação.

Os GIFs e o CSV não estão versionados: são gerados ao executar os notebooks (por exemplo, `anim_bissecao_f1.gif`, `tabela_resultados.csv`, `gauss_elimination.gif` e `lu_decomposition.gif`).

## Estrutura do repositório

```text
.
├── Atividade_1_CN.ipynb                                   # Erros e aritmética de máquina
├── Atividade_2_CN.ipynb                                   # Estabilidade numérica (difusão)
├── atividade3_calculo_numerico.ipynb                      # Bisseção, Newton e secante
├── Atividade_4_Sistemas_Lineares_Gauss_LU.ipynb           # Gauss, pivoteamento e LU
├── Atividade_5.ipynb                                      # Exercícios de sistemas lineares
├── Aula_Cholesky_Calculo_Numerico.ipynb                   # Decomposição de Cholesky
├── Continuacao_Interpolacao_Calculo_Numerico(2).ipynb     # Newton, splines e erro
├── Atividade_Explanatoria_Interpolacao_Polinomial.ipynb   # Interpolação: conceitos e Runge
├── Tarefa_Interpolacao_Erros.ipynb                        # Barra aquecida e métricas de erro
└── README.md
```

## Autor

**David Geraldi** — estudante de Ciência da Computação na UNIFESP · [@davidgeraldi](https://github.com/davidgeraldi)
