# Técnicas de Teste Funcional (Caixa-Preta)

Anotação referente aos slide [ES1-2026.2-Parte-16.pdf](../Slides/ES1-2026.2-Parte-16.pdf)

---

## Classes de Equivalência

Todo item de teste possui entradas, que possuem um **domínio**, que é o **conjunto de valores que podem ser aplicados aquela entrada.**

![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-07-14-00-05-image.png)

As classes de equivalência é uma técnica que consiste em dividir do domínio da entrada em **subconjuntos (classes)** que possuem entradas **equivalentes**.
Com essa divisão, basta selecionar **apenas uma** entrada de cada subconjunto (classe), pois ela é **equivalente** a todas as demais entradas daquele subconjunto.

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-14-04-33-image.png" title="" alt="" data-align="center">

Essa técnica pode ser dividida em **três passos:**

### 1. Identificar as entradas e saídas e suas condições:

Cada entrada pode ter uma ou mais condições que definem as propriedades esperadas para ela

![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-07-14-07-39-image.png)

### 2. Identificar as classes de quivalência (é um processo heurístico):

Com as **entradas e suas condições** aplicamos três diretrizes para identificar as classes de quivalência.

**a)** Se uma condição de entrada especifica uma **faixa de valores**, defina **uma** calsse de quivalência **válida** e duas **inválidas**.

**b)** Se uma condição de entrada especifica um **membro de um conjunto** ou e **lógica**, defina **uma** classe de quivalência **válida** e **uma inválida.**

**c)** Se uma condição de entrada especifica um **conjunto finito de valores discretos,** defina **uma ou mais** classes dequivalência **válidas** e uma **inválida.**

#### Exemplo:

**a) Entrada:** <u>avaliação</u> deve ser valor de **1 a 100.**

* **Faixa de valor** 1 a 100

* **Classe válida:** números 1 a 100

* **Classe inválida:**
  
  * Números menores que 1
  
  * Números maiores que 100

| Condição da Entrada  | Válida                | Inválida      | Inválida        |
|:--------------------:|:---------------------:|:-------------:|:---------------:|
| Avaliação de 1 a 100 | 1 <= avaliação <= 100 | avaliação < 1 | avaliação > 100 |

**b) Entrada:** <u>nome</u> é uma informação obrigatória

* **Classe válida:** Qualquer nome, uma string com pelo menos 1 caractere

* **Classe inválida:** Vazio, uma string vaiza

| Condição de Entrada | Válida                          | Inválida   |
|:-------------------:|:-------------------------------:|:----------:|
| Nome orbigatório    | nome com pelo menos 1 caractere | nome vazio |

**c) Entrada:** <u>estado civil</u> deve ser **<u>S-Solteiro</u>**, **<u>C-Casado</u>**, **<u>V-Viúvo</u>**, **<u>D-Divorciado</u>**.

* **Classe válida:** (Caso não tenha uma diferença entre os valores pode criar apenas uma classe)
  
  * S-Solteiro
  
  * C-Casado
  
  * V-Viúvo
  
  * D-Divorciado

* **Classe inválida:** N-namorando

| Condição de entrada                         | Válida       | Inválida           |
| ------------------------------------------- | ------------ | ------------------ |
| S-Solteiro, C-Casado, V-Viúvo, D-Divorciado | S, C, V ou D | != de S, C, V ou D |

> Caso tenha mais de uma condição em qualquer um dos casos separe cada etapa e crie uma classe separada.

Em alguns casos precisamos considerar as **saídas** ou **resultados esperados** para determinar as classes válidas e inválidas.
Nesse caso, as entradas são definidas de forma a garantir a geração de **todas** as saídas especificadas.

### 3. Definir os casos de teste a partir das classes de equivalência:

* Definir **um caso de teste** para cada condição associada às classes válidas.

* Definir **um caso de teste** para cada condição associada às classes inválidas 

Buscamos definir apenas **um** caso de teste para cada condição, porque queremos minimizar a quantidade de casos de teste. Mas, em alguns casos precisamos definir mais de um caso de teste.

#### Exemplo:

**a) Entrada:** <u>avaliação</u> deve ter valor de **1 a 100**

| Condição da Entrada  | Válida                | Inválida      | Inválida        |
| -------------------- | --------------------- | ------------- | --------------- |
| Avaliação de 1 a 100 | 1 <= avaliação <= 100 | avaliação < 1 | avaliação > 100 |

**Caso de Teste:**

* CT1: avaliação 45

* CT2: -1

* CT3: 105

**b) Entrada:** <u>nome</u> é uma informação obrigatória

| Condição de Entrada | Válida                          | Inválida   |
| ------------------- | ------------------------------- | ---------- |
| Nome orbigatório    | nome com pelo menos 1 caractere | nome vazio |

**Caso de Teste:**

* CT1: "A"

* CT2: ""

**c) Entrada:** <u>estado civil</u> deve ser **<u>S-Solteiro</u>**, **<u>C-Casado</u>**, **<u>V-Viúvo</u>**, **<u>D-Divorciado</u>**.

| Condição de entrada                         | Válida       | Inválida           |
| ------------------------------------------- | ------------ | ------------------ |
| S-Solteiro, C-Casado, V-Viúvo, D-Divorciado | S, C, V ou D | != de S, C, V ou D |

**Caso de Teste:**

* CT1: S-Solteiro

* CT2: N-Namorando
