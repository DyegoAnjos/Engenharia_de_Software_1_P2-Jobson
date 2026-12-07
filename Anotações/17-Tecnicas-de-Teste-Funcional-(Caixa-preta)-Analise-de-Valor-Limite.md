# Técnicas de Teste Funcional (Caixa-Preta) Análise de Valor de Limite

Anotação referente aos slide [ES1-2026.2-Parte-17.pdf](../Slides/ES1-2026.2-Parte-17.pdf)

____

A Análise do Valor Limite é uma técnica de teste que complementa o Particionamento em Classes Equivalência. Um grande número de erros tende a ocorrer nos **limites** do domínio da entrada/saída ao invés de no "centro".

Assim, essa técnica explora os **limites dos valores** para projetar os casos de teste.

## Diretrizes:

**a)** Se uma condição de **entrada** define uma **faixa de valores** limitada por **a** e **b**, casos de testes devem ser projetados com: **a, b, imediatamente abaixo de a e imediatamente acima de b.**

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-15-30-38-image.png" title="" alt="" data-align="center">

**Exemplo:**

* **Entrada:** nota do aluno deve ser entre 0 e 10 e tem precisão de uma casa decimal

* **Casos de teste:** 
  
  * CT1: 0
  
  * CT2: -0,1
  
  * CT3: 10
  
  * CT4: 10,1
  
  <img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-15-32-54-image.png" title="" alt="" data-align="center">

**b)** Se uma condição de **saída** define uma **faixa de valores** limitada por **a** e **b**, casos de teste devem ser projetados para gerar **a, b, imadiatamente abaixo de a e imadiatamente acima de b**.

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-15-36-49-image.png" title="" alt="" data-align="center">

**c)** Se uma **estrutura de dados** do sistema tem identificados seus limites, projete casos de teste para exercitar essa estrutura de dados em seus limites.

**Exemplo:**

* **Estrutura:** Turma aceito no máximo 30 alunos matriculados.

* **Casos de teste:**
  
  * CT1: 1
  
  * CT2: 30
  
  * CT3: 31
  
  <img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-15-40-38-image.png" title="" alt="" data-align="center">


