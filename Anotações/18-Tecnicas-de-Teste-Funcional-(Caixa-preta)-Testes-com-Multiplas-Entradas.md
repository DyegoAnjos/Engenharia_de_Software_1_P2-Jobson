# Técnicas de Teste Funcional (Caixa-Preta) Testes com Múltiplas Entradas

Anotação referente aos slide [ES1-2026.2-Parte-18.pdf](../Slides/ES1-2026.2-Parte-18.pdf)

---

O cenário maos comum no dia a dia é termos múltiplas entradas em um item de teste.

Nessa situação é preciso **combinar** as condições válidas e inválidas dessas entradas e essa combinação muda se as entradas são **independentes** ou **dependentes**.

* **Independentes:** São aquelas entradas cujas condições não dependem de outras entradas.
  
  * Um *endpoint* recebe os dados de um funcionário para cadastramente em formato JSON. Os dados recebidos devem seguir as seguintes regras:
    
    * <u>Nome:</u> String com 5 a 60 caracteres;
    
    * <u>CPF:</u> cpf válido. Não pode haver dois clientes com o mesmo CPF;
    
    * <u>Data de nascimento:</u> Formato DDMMAAAA onde o cliente deve ter ao menos 18 anos na data corrente;
    
    * <u>Cargo:</u> P-Programador, A-Analista, C-Coodernador ou G-Gerente.
  
  * O *endpoint* retorna 201 em caso de sucesso, ou 400 em caso de falha

Note que as condições de uma entrada <u>não dependem</u> dos valores das demais entradas!

* **Dependentes:** São aquelas entradas cujas condições dependem de outras entradas.
  
  * Um *endpoint* recebe os dados de um funcionário para cadastramente em formato JSON. Os dados recebidos devem seguir as seguintes regras:
    
    * <u>Nome:</u> String com 5 a 60 caracteres;
    - <u>CPF:</u> cpf válido. Não pode haver dois clientes com o mesmo CPF;
    
    - <u>Data de nascimento:</u> Formato DDMMAAAA onde o cliente deve ter ao menos 18 anos na data corrente;
    
    - <u>Cargo:</u> P-Programador, A-Analista, C-Coodernador ou G-Gerente;
    
    - <u>Salário:</u> 3000..5000 (Programador), 4500..10000 (Analista), 9000..13000 (Coordenador) e 12000..20000 (Gerente).
  
  * O endpoint retorna 201 em caso de sucesso, ou 400 em caso de falha.

Note que as condições do salário <u>dependem</u> dos valores do cargo!

> Nesse material veremos apenas como tratar as situações com estradas independentes!

## Entradas Independentes

- Um *endpoint* recebe os dados de um funcionário para cadastramente em formato JSON. Os dados recebidos devem seguir as seguintes regras:
  
  - <u>Nome:</u> String com 5 a 60 caracteres;
  
  - <u>CPF:</u> cpf válido. Não pode haver dois clientes com o mesmo CPF;
  
  - <u>Data de nascimento:</u> Formato DDMMAAAA onde o cliente deve ter ao menos 18 anos na data corrente;
  
  - <u>Cargo:</u> P-Programador, A-Analista, C-Coodernador ou G-Gerente.

- O *endpoint* retorna 201 em caso de sucesso, ou 400 em caso de falha

Como as entradas são **independentes**, vamos analisar cada uma delas **separadamente** para descobrir as classes **válidas** e **inválidas**.

* Nome:
  
  * ![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-07-15-57-41-image.png)

* CPF:
  
  * ![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-07-15-57-57-image.png)

* Data de nascimento:
  
  * ![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-07-15-58-32-image.png)

* Cargo:
  
  * ![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-07-15-58-51-image.png)

* Para criar os **CTs válidos**, combine os casos válidos das entradas, até que todas sejam testadas.
  
  * ![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-07-16-02-24-image.png)

* Para criar os **CTs inválidos**, use apenas um caso inválidos de cada vez, combinando com os casos válidos das demais entradas.
  
  * ![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-07-16-02-46-image.png)

Pode ser que seja necessário gerar mais valores válidos para determinadas entradas.
Nesse exemplo, vamos precisar de mais CPFs válido, porque CPFs não podem ser repetidos.
