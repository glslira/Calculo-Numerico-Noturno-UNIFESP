# Cálculo Numérico — Turma Noturna · UNIFESP

Repositório com as atividades da disciplina de **Cálculo Numérico** (turma noturna, UNIFESP, 2026). Cada atividade é um notebook Jupyter que combina enunciado, código em Python, resultados e uma interpretação escrita dos números obtidos.

## Visão geral

| # | Atividade | Tema | Arquivo |
|---|---|---|---|
| 1 | Erros e aritmética de máquina | Arredondamento × truncamento, propagação de erro, Hagen–Poiseuille | [`Atividade_1_Calculo_Numerico.ipynb`](Atividade_1_Calculo_Numerico.ipynb) |
| 2 | Estabilidade numérica | Difusão de velocidade entre placas, `float32` × `float64`, overflow | [`atividade_2_calculo_numerico.ipynb`](atividade_2_calculo_numerico.ipynb) |
| 3 | Zeros de funções | Bisseção, Newton e secante | [`Atividade3_Calculo_num.ipynb`](Atividade3_Calculo_num.ipynb) |
| 4 | Sistemas lineares | Forma matricial, eliminação de Gauss, pivoteamento, LU | [`atividade_sistemas_lineares.ipynb`](atividade_sistemas_lineares.ipynb) |
| 5 | Interpolação polinomial | Interpolar × extrapolar, sensibilidade, fenômeno de Runge | [`Atividade_Explanatoria_Interpolacao_Polinomial.ipynb`](Atividade_Explanatoria_Interpolacao_Polinomial.ipynb) |

---

## Atividade 1 — Erros e aritmética de máquina

Estudo de como o computador representa e propaga erros, dividido em cinco tarefas (A a E):

- **A — Arredondar × truncar.** Funções `truncar` e `arredondar` aplicadas a π, 98,76543 e 0,00498765 com 0 a 4 casas decimais, com gráfico dos erros. Conclusão: o arredondamento nunca produziu erro maior que o truncamento.
- **B — Medições de pressão arterial.** Dez medições comparadas com suas versões arredondadas e truncadas: média, mínimo, máximo, amplitude, desvio-padrão, erros absolutos e percentuais, gráficos de barras e histogramas.
- **C — Vazão de Hagen–Poiseuille.** Cenários em que `r`, `μ` e `Δp` são aproximados (isolados e juntos) e análise da sensibilidade de `Q` ao raio. Mostra que o erro relativo na vazão é cerca de 4 vezes o do raio (`dQ/Q ≈ 4·dr/r`), por causa do expoente 4.
- **D — Nanocateter.** Raio de 50 nm: varredura do erro geométrico `Δr` (0,1 a 5 nm), comparação de `r⁴` e `Q` em `float32` e `float64`, duas formas equivalentes do erro relativo para mostrar o cancelamento catastrófico e discussão da razão superfície/volume em escala nanométrica.
- **E — Síntese visual.** Quadro único (1600×1000 px) reunindo parâmetros, erros de truncamento/arredondamento e a comparação `float32` × `float64`.

Também gera a animação [`animacao_nanocateter.gif`](animacao_nanocateter.gif), com o raio variando de 45 a 55 nm e a curva da vazão sendo traçada.

## Atividade 2 — Estabilidade numérica e overflow

Simulação da difusão de velocidade de um fluido entre duas placas (`H = 0,01 m`, `ν = 10⁻⁴ m²/s`) por diferenças finitas explícitas, com a função `simular`. O notebook é organizado em sete itens:

1. **Estabilidade:** `Δy = 0,0005 m` e `Δt_max = 0,00125 s`; com `r = νΔt/Δy²`, o caso `Δt = 0,001 s` (`r = 0,4`) é estável e `Δt = 0,002 s` (`r = 0,8`) é instável.
2. **Overflow:** nos casos instáveis, a falha ocorre na iteração 121 em `float32` e na 917 em `float64`.
3. **Interpretação física:** a velocidade deve ficar entre 0 e 1 m/s, então os valores astronômicos não têm significado físico.
4. **Capacidade de representação:** `float64` apenas adia o overflow, sem corrigir a instabilidade.
5. **Refinamento da malha:** com 41 pontos, `Δt_max` cai para 0,0003125 s; `Δt = 0,001 s` passa a falhar e `Δt = 0,0002 s` é estável.
6. **Perfil de velocidade:** comparação com a solução estacionária `u(y) = U(1 − y/H)` pelo erro máximo `E∞`.
7. **Conclusão:** o overflow é a consequência visível de uma instabilidade que já corrompia a simulação antes.

## Atividade 3 — Zeros de funções

Implementação dos métodos da **bisseção**, de **Newton** e da **secante**, com resultado padronizado em dicionário, critério de parada duplo (variação entre iterações e `|f(x)|` abaixo da tolerância `10⁻⁶`) e mensagens de falha explícitas (sem mudança de sinal, derivada nula, divergência, limite de iterações).

Os métodos são testados em quatro funções e comparados em uma tabela (`pandas`):

| Função | Bisseção | Newton | Secante |
|---|---|---|---|
| `x² − 2` | 21 iterações | 4 | 6 |
| `x³ − x − 2` | 22 | 3 | 7 |
| `e⁻ˣ − x` | 20 | 3 | 5 |
| `x³ − 2x + 2` | falha (sem mudança de sinal) | falha (ciclo entre 0 e 1, 100 iterações) | converge para −1,769292 em 24 iterações |

Newton é o mais rápido quando funciona, mas é o mais frágil; a bisseção é lenta e só exige mudança de sinal. A última parte gera animações em GIF dos três métodos (`bissecao_animacao.gif`, `newton_animacao.gif` e `secante_animacao.gif`), criadas ao executar o notebook.

## Atividade 4 — Sistemas lineares

Lista de exercícios resolvida com a conta feita à mão (LaTeX), o código e uma resposta conceitual em cada item:

1. **Forma matricial** `Ax = b` de dois sistemas (2×2 e 3×3).
2. **Eliminação de Gauss** passo a passo, com multiplicadores e matrizes intermediárias, resultando em `(x, y, z) = (2, 3, −1)`.
3. **Número de soluções** pela redução da matriz aumentada e pelos postos de `A` e `[A|b]`: infinitas soluções, nenhuma solução e solução única.
4. **Implementação** de Gauss sem pivoteamento, comparada com `numpy.linalg.solve`. Inclui um caso de pivô nulo e uma versão com **pivoteamento parcial**.
5. **Balanço térmico** de três nós, com solução `T₁ = T₂ = T₃ = 5`, resolvido à mão e em Python.

Um complemento mostra a **decomposição LU**, em que os multiplicadores da eliminação formam a matriz `L`, e reaproveita a fatoração para um novo vetor `b`.

## Atividade 5 — Interpolação polinomial

Atividade guiada com respostas do grupo, para entender o que a interpolação faz e onde ela engana:

- distinção entre **interpolar** e **extrapolar**;
- construção do polinômio com `numpy.polynomial.Polynomial.fit` para quatro pontos (resultado `P(x) = 1 − 2x + x²`; o coeficiente de `x³` é ruído numérico, da ordem de 10⁻¹⁶) e conferência nos nós;
- comparação com outras ferramentas (WolframAlpha e GeoGebra);
- segundo conjunto de dados: estimativa em `x = 1,5` (≈ 2,3125) e efeito de alterar uma única medição (a estimativa passa a ≈ 2,59375 e a curva muda inteira, não só perto do ponto);
- **fenômeno de Runge**, com 5, 9 e 15 nós equiespaçados;
- comparação entre interpolação e regressão, e síntese final.

> O repositório tem duas cópias deste notebook: `Atividade_Explanatoria_Interpolacao_Polinomial.ipynb` (respostas mais detalhadas) e `Atividade_Explanatoria_Interpolacao_Polinomial (1).ipynb` (com a tabela de ferramentas preenchida).

## Material de apoio

- [`2_page_manual_python.pdf`](2_page_manual_python.pdf): guia de duas páginas com os comandos de Python mais usados na disciplina (NumPy, álgebra linear, gráficos, zeros de funções, interpolação, integração, derivação numérica, Euler e otimização).

## Como executar

**Google Colab:** envie o `.ipynb` desejado em [colab.research.google.com](https://colab.research.google.com) e execute as células.

**Localmente:**

```bash
git clone https://github.com/glslira/Calculo-Numerico-Noturno-UNIFESP.git
cd Calculo-Numerico-Noturno-UNIFESP

python -m venv .venv
source .venv/bin/activate        # no Windows: .venv\Scripts\activate

pip install numpy matplotlib pandas sympy jupyter
jupyter notebook
```

As atividades 1 e 3 geram GIFs ao serem executadas, o que pode levar alguns segundos.

## Estrutura

```text
.
├── Atividade_1_Calculo_Numerico.ipynb
├── atividade_2_calculo_numerico.ipynb
├── Atividade3_Calculo_num.ipynb
├── atividade_sistemas_lineares.ipynb
├── Atividade_Explanatoria_Interpolacao_Polinomial.ipynb
├── Atividade_Explanatoria_Interpolacao_Polinomial (1).ipynb
├── 2_page_manual_python.pdf
├── animacao_nanocateter.gif
└── README.md
```

## Autores

**Gabriel Lira Silva** ([@glslira](https://github.com/glslira)) e **Yago Peixoto Koki** — atividades 1 e 3 feitas em dupla (a divisão de tarefas da Atividade 1 está registrada no próprio notebook).
