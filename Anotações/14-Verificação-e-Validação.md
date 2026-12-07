# Verificação e Validação

Anotação referente aos slide [ES1-2026.2-Parte-14.pdf](../Slides/ES1-2026.2-Parte-14.pdf)

---

Verificação e validação englobam atividades de **controle de qualidade**, então elas alaviam o produto que foi gerado. 

Para determinar se há um problema no produto precisamos de um **oráculo**, que serve como uma fonte da verdade a ser seguida.

## Verificação

* A verificação foca nas atividades executadas pela equipe de desenvolvimento, não tendo a parcipação de usuários/clientes.

* O oráculo é a <u>especificação</u>.

* Serve para assegurar uma consistência, completude e correção do produto em cada fase de seu desenvolvimento.

* Comprimento dos requisitos.

## Validação

* Atividades executadas com a participação dos usuários/clientes.

* O oráculo é o <u>cliente</u>.

* O produto final corresponde aos requisitos do cliente.

* Comprimento dos requisitos desejados pelo cliente.

## Atividades

Tanto a verificação e a validação podem ser realizadas de duas formas:

### Avaliação Estática e Dinâmica:

| Estática                                                                                        | Dinâmica                                         |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| Não envolve a execução do software                                                              | Envolva, necessariamente, a execução do software |
| Pode ser aplicada a qualquer artefato intermediário gerado durate o processo de desenvolvimento | Só pode ser aplicada ao produto final            |
| Revela defeitos                                                                                 | Revela falhas                                    |

Revisões e testes são técnicas **complementares** então ambas **podem e devem** ser combinadas para aumentar a confiança do produto

## Erro, Defeito e Falha

Uma informação importante para saber é que:

Erro -> Defeito -> Falha

* **Erro (error):** Ação de um desenvolvedor que leva a um resultado incorreto.

* **Defeito (fault):** Uma impedição ou deficiência em um artefato de software.

* **Falha (failure):** Incapacidade do software de executar as funcionalidades esperadas. A falha é a manifestação do defeito.

## Revisões de Software

Revisões são uma ferramenta de **controle gerencial** para avaliar o progresso de um processo. Porém é preciso uma forma de estabelcer um meio de avaliar a **qualidade do que foi produzido** durante o processo. Surgindo então as **revisões técnicas**. 

As revisões podem ser adotadas em práticamente todos os artefatos de um processo.

### Tipos de Defeitos:

Existem alguns tipos de defeitos que podemos encontrar fazendo a revisão.

* **Omissão:** Informação necessária foi omitida.

* **Fato Incorreto:** Informação contida no artefato contradiz o artefato original.

* **Inconsistência:** Informação contida em uma parte do artefato está inconsistente com outra informação em outra parte do artefato.

* **Ambiguidade:** Informação contida no artefato pode levar à derivação de vários outras informações incosistentes entre si.

* **Informação Estranha:** Informação contiada no artefato não é necessária ou nunca foi solicitada.

## Tipos de Revisão de Software

![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-03-18-32-37-image.png)

### Walkthrough

* Reunião na qual participam o autor do artefato e 3 a 5 revisores.

* O autor "caminha" pelo artefato explicando o material, enquanto os revisores levantam dívidas e questões.

* São **semiestruturadas**:
  
  * Não possuem um processo bem definido.
  
  * Não necessitam de um planejamento mais rigoroso.
  
  * Nem sempre tem o seu resultado reistrato, ou seja, nem sempre os defeitos encontratodos durante o *walkthrough* ficam formalmente registrados.

#### Fases:

1. **Preparação:** Selecinar e convidar os revisores e agendar a reunião

2. **Reunião de Apresentação:** Autor apresenta o artefato, revisores interrompem para dúvidas e correções e o autor registra os defeitos.

3. **Retrabalho:** O autor corrige os defeitos;

### Revisão por Pares

* Revisão da qual participam apenas o autor do artefato e apenas um revisor.

* Tem um processo bastante simples.

* Caso haja discordância entre o autor e o revisos, esse conflito deve ser resolvido pelo superior hierárquico (como qualquer outro conflito).

#### Fases:

1. Autor euvia o artefato para o revisos.

2. O revisor realiza a revisão sem a presença do autor, registra os defeitos e envia para o autor.

3. Autor corrige os defeitos.

4. Revisor verifica se os defeitos registrados foram corrigidos.

### Inspeção de Software

* Termo introduzido por Michael Fagan na década de 70

* Representa o tipo de revisão de software mais estudado e utilizado.

* Características:
  
  * Estruturada, ou seja, possui um processo bem definido e requer planejamento.
  
  * Requer pessoal técnico (treinado).
  
  * Papéis dos membros da equipe são bem definidos.
  
  * Pode usar diferentes abordagens.
  
  * Tem o seu resultado sempre documentado.

#### Fases:

1. **Planejamento:** O moderador define os elementos da inspeção, como:
   
   * O artefato.
   
   * A técnica de inspessão.
   
   * Os inspetores.
   
   * Atribui os artefatos aos inspetores.
   
   * Define o cronograma da inspeção.
   
   * Distribui o material aos inspetores.

2. **Detecção:** O inspeter começa o processo de inspecionar o artefato:
   
   * Le os artefatos e identifica as descrepências usando a técnica definida.
   
   * Registra as discrepâncias na planilha.
   
   * Enva a planilha de discrepâncias para o moderador.

3. **Coleção:** O moderador agrupa as listas de discrepâncias dos inspetores em uma única lista.

4. **Discriminação:** O moderador, autor e os inspetores se reunem para discutirem a lista onde no fim cada discrepância deve ser classificada como defeito ou falso positivo. Essa discussão pode ser feita em qualquer lugar.

5. **Retrabalho:** O autor corrige os defeitos encontrados durante a fase de discrinimação e envia o artefaro corrigido para o moderador.

6. **Continuação:** O moderador verifica as correções realizadas e avalia oque vai ser reinspecionado com base na:
   
   * Opinião dos inspetores sobre a qualidade do artefato.
   
   * Quantidade ou densidade de defeitos.
   
   * Severidade dos defeitos.
   
   * Complexidade da correção.

## Abordagens para inspeção

![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-03-19-18-36-image.png)

### Ad-hoc:

* Não é definida **nenhuma orientação** de como proceder para encontrar os defeitos.

* É a abordagem normalmente utilizada.

* Cada revisor lê o documento de uma forma.

* Muito **dependente das habildiades e conhecimento dos revisores**, ou seja, quando mais experientes os revisores mais defeito serão encontrados.

### Checklist:

* Fornece **diretrizes** (*checklist*) para ajudar o revisor a realizar a inspeção.

* O *checklist* normalmente se baseia em defeitos recorrentes que devem ser verificados.

* Diminui um pouco a dependência do reviro, porque todos vão ler o documento usando o mesmo checklist.

* Não provê uma abordagem sistemática para a detecção de defeitos, ou seja, não define como "procurar" os defeitos no artefato.

#### Checklist para casos de uso:

* Os itens do checklist foram criados a partir de regras de qualidade elaboradas com base em uma comparação de três outros modelos de qualidade:
  
  * **IEEE (1998) e Davis et al. (1993):** Qualidade da especificação (ênfase em "escrever os requisitos certos", ou seja, escrever os requitos <u>verdadeitos</u>)
  
  * **Fabbrini et. al. (2001):** Análise linguística (ênfase em "escrever certo os requisitos", ou seja, escre os requitos <u>da forma correta</u>).

![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-03-19-39-23-image.png)

![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-03-19-39-59-image.png)

## Técnincas de Leitura

Um conjunto de técnicas que fornece um **guia rígido** para a leitura dos artefatos:

* Leitura baseada em Perspectiva (Perspective-based reading -
  PBR)

* Leitura baseada em Checklist (Checklist-based reading-CBR)

* Leitura baseada em Defeitos (Defect-based reading-DBR)

* Leitura baseada em Uso (Usage-based reading-UBR)

### Leitura baseada em Perspectiva

* É uma famílai de técnicas que se propõem a fornercer **perspectivas de leitura para um artefato**.

* Essas perspectivas estão associadas aos diferentes "**consumidores**" do artefato durante o processo de desnevolviento do software.

* De acordo com o "consumidor" a técnica oferece um **conjunto de instruções** que indicam como o artefato deve ser **lido**.

* Quando o artefato não atende às necessidades do seu "consumidor", então uma **discrepânica** é identificada.

Essa leitura tem 3 prespectivas comumente exploradas:

* **Projetista:** Lê o documento analisando se os requisitos são suficientemente completos, consistentes e precisos para permitir a elaboração e implementação de uma solução técnica. Nessa análise podem ser gerados modelos de projeto (OO, ER, etc.)

* **Testador:** Lê o documento visano planejar os **casos de teste.** Avalia se os requisitos são verificáveis e testáveis, buscando ambiguidades, omissões e falta de critétios objetivos de aceitação.

* **Usuário:** Lê o documento avaliando se os requisitos representam corretamente as necessidades e funcionaldiades esperadas, identificando omissões ou descrições incorretas das funcionaldiades.
