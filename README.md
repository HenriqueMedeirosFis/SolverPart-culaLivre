# Solver de Partícula Livre em Python

![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

## 📖 Sobre o Projeto
Este repositório contém uma ferramenta computacional open-source desenvolvida em **Jupyter Notebook** para a resolução e simulação da dinâmica de uma partícula livre na Mecânica Quântica. 

O projeto atua como uma ponte entre o rigor do cálculo analítico e a fenomenologia visual, automatizando o cálculo de integrais de normalização, extração de observáveis físicos e a aplicação de Transformadas de Fourier para a evolução temporal de pacotes de ondas genéricos $\Psi(x,t)$.

## ✨ Funcionalidades e Arquitetura

O algoritmo foi arquitetado de forma modular em cinco blocos operacionais, projetados para impor restrições da mecânica quântica e blindar o sistema contra abstrações puramente matemáticas:

1. **Entrada Simbólica:** Inserção de funções de onda iniciais genéricas.
2. **Inspetor Físico de Normalização:** Varredura epistemológica para determinar se a função pertence ao Espaço de Hilbert $L^2$. Bloqueia estados não quadrado-integráveis (ex: Delta de Dirac).
3. **Inspetor de Observáveis (Heisenberg):** Cálculo analítico dos valores esperados de posição e momento, validando numericamente a relação de incerteza ($\Delta x \Delta p \ge \hbar/2$).
4. **Motor de Integração Multicamadas (Fourier):** Motor heurístico de três níveis (Algébrico, Simbólico Nativo e *Fallback* Numérico) para contornar problemas matemáticos complexos e evitar travamentos no cálculo da evolução temporal.
5. **Saída Gráfica:** Vetorização de alta performance para plotagem da densidade espacial inicial, evolução contínua no tempo e densidade de probabilidade no espaço dos momentos.

## 🛠️ Tecnologias e Dependências

O código utiliza inteiramente bibliotecas gratuitas e de código aberto do ecossistema Python:
* **SymPy:** Manipulação analítico-simbólica rigorosa.
* **NumPy:** Processamento numérico e vetorização matricial.
* **Matplotlib:** Renderização e visualização científica bidimensional.
