# Evolução e Manutenção do Software

Anotação referente aos slide [ES1-2026.2-Parte-19.pdf](../Slides/ES1-2026.2-Parte-19.pdf)

---

Após o térmido do desenvolvimento de um sistema de software ele entra em fase de **produção**, que geralmente dura muitos anos.

Durante essa fase, o sistema **perde o seu valor** porque:

* Falhas são descobertas,

* Requisitos mudam,

* Tecnologias de software e hardware evoluem.

Assim, para que o sistema **mantenha o seu valor** para a organização é necessário que:

* Falhas sejam corrigidas,

* Novos requisitos sejam atendidos,

* Atualizações tecnológicas sejam acomodadas.

Essa terefa faz parte do que chamamos de **evolução e manutenção do software**.

## Evolução - Leis de Lehman

Existem 8 **leis de Lehman**. Publicadas de 1974 a 1996, procuam explicar a **necessidade** e a **inevitabilidade** da evolução de software. As 8 leis foram feitas com base nas obervações do autor sobre os processos de evolução de sistemas.

### 1. Lei da Mudança Contínua (1974)

O contexto no qual um software atua evolui e, portanto, o software tem que evoluir para **permanecer útil** para a organização e seus usuários. A evolução é necessária para evitar **obsolescência** do software, prolongando sua vida útil.

### 2. Lei da Complexidade Crescente (1974)

À medida que um programa evolui, sua **complexidade inerente aumenta**, porque as correções feitas podem deteriorar sua organização interna.
Conforme as mudanças são introduzidas no software, a estrutura interna do software se torna menos organizada (**deterioração arquitetural**), aumentando gradativamente o custo de manutenções poesteriores. 
A **refaoração** é o mecanismo adotado para tentar conter essa desorganização interna.

### 3. Lei Fundamental da Organização de Programas (1974)

O processo de evolução de um sistema tende à autorregulação. Medidas de esforço, tamanho, quantidade de defeitos, dentre outras, são **estatisticamente previsíveis** (distribuição normal). Em outras palavras, a evolução apresenta tendências e padrões que podem ser observados e previstos.

Isso acontece porque fatores estruturais e organizacionais criam forças que se equilibram. A complexidade do sistema, o tamanho da equipe, os processos de qualidade e as restrições de orgamento limitam quanto o software consegue mudar a cada versão.

Para os gestores, essa lei é muito útil: os dados históricos de um projeto podem servir de base para estimar o ritmo de crescimento, planejar versões e identificar comportamentos fora do padrão que pedem atenção.

### 4. Lei da Conservação da Estabilidade Organizacional (1978)

A taxa média de atividade efetiva de um sistema em evolução tende a se manter constante ao longo de sua vida. Também é chamada de lei da “taxa de trabalho invariante”.

Ela diz que a produtividade global de um projeto não depende tanto dos recursos aplicados quanto se imagina. Colocar mais pessoas ou mais dinheiro em um sistema maduro não acelera sua evolução de forma proporcional. A sobrecarga de comunicação, a complexidade acumulada e o tempo necessário para coordenar mudanças absorvem boa parte do esforço adicional.

Essa lei se relaciona diretamente com a Lei de Brooks (“adicionar pessoas a um projeto atrasado o atrasa ainda mais”). Ela reforça que decisões de gestão precisam levar em conta os limites estruturais do sistema e da organização.

### 5. Lei da conservação da Familiaridade (1978)

Durante a vida ativa de um programa, o conteúdo das sucessivas versões do programa (mudanças, adições e remoções) é estatisticamente invariante. Isso ocorre porque, para que um sistema evolua de forma saudável, todos os agentes relacionados a ele devem manter a **familiaridade** com suas características e funções. Se o sistema crescer demais, essa familiaridade será **perdida**, e leva tempo para recuperá-la.

Essa lei expressa também o fato de que a **taxa de crescimento** de um sistema é **limitada** pela capacidade dos indivíduos envolvidos em **absorver as novidades** coletiva e individualmente. Os dados observados sugerem que, se certo valor-limite de novidades for excedido, mudanças comportamentais ocorrerão de forma a baixar novamente a taxa de crescimento.

À medida que um software evolui, todos os envolvidos com ele — desenvolvedores, usuários, gerentes, etc. — precisam manter o conhecimento sobre seu conteúdo e comportamento para que a evolução seja satisfatória. Um crescimento excessivo compromete esse conhecimento. Por isso, o crescimento incremental médio permanece **invariável** conforme o sistema evolui.

### 6. Lei do Crescimento Conítuo (1997)

O conteúdo funcional de um sistema precisa **crescer continuamente** ao longo do tempo para manter a **satisfação** dos usuários. Ela é diferente da Lei 1: aqui o foco não é adaptar o que já existe, e sim acrescentar novas capacidades.

Na primeira versão, as limitações de tempo, orçamento e conhecimento obrigam a deixar requisitos de fora. Com o uso, os usuários percebem essas lacunas e passam a **exigir novas funcionalidades** para continuar considerando o sistema útil.

Como consequência, o tamanho do software (linhas de código, módulos, funcionalidades) cresce de forma constante ao longo do tempo. Esse crescimento alimenta a complexidade descrita na Lei 2, e a arquitetura precisa estar preparada para acomodar a expansão.

### 7. Lei da Qualidade Descrescente (1996)

A qualidade de um sistema vai parecer **diminuir com o tempo**, a não ser que medidas rigorosas sejam tomadas para mantê-lo e adaptá-lo. Mesmo que o código não seja lterado, o mundo à sua volta muda, e o software vai ficando defasado.

Novas plataformas, padrões de segurança, expectativas de usabilidade e requisitos de desempenho fazem com que um sistema antes considerado excelente passe a parecer lento, inseguro ou ultrapassado. A qualidade é sempre **relativa** ao contexto em que o sistema é usado.

Para preservar a qualidade, é preciso **investir de forma contínua** em testes, atualização de dependências, revisão de segurança e melhoria da experiência do usuário. A qualidade é um esforço **permanente**, e não algo que se conquista uma vez só.

### 8. Lei do Sistema Realimentado (1996)

Os processos de evolução de software são sistemas de realimentação com vários níveis, vários ciclos e vários agentes. Eles precisam ser tratados dessa forma para que se consiga alguma melhoria significativa. Esta lei é a base que explica todas as outras.

As informações que vêm dos usuários, do ambiente de negócios, da produção, dos defeitos encontrados e da própria equipe criam **ciclos de *feedback*** que influenciam as decisões sobre o que muda, quando muda e como muda. Alguns ciclos reforçam o crescimento, outros o limitam.

Para entender e gerenciar a evolução de um software, não basta olhar para o código: é preciso considerar o sistema sociotécnico inteiro, que inclui pessoas, processos, organização e ambiente e o *feedback* gerado por eles.

## Hardware x Software

### Hardware:

* Manufaturado (fabricado)

* Desgasta

* Montado a partir de componentes existentes

* Requisitos definidos anres de fabricar

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-16-57-17-image.png" title="" alt="" data-align="center">

### Software:

* Desenvolvido

* Deteriora

* Feito sob medida (na maioria dos casos)

* Requisitos mudam durante o desenvolvimento

![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-07-16-57-31-image.png)

![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-07-16-58-03-image.png)

## Tipos de manutenção

### Reativas:

**Corretiva:** Atividade de manutenção que visa corrigir erros ou defeitos do software.

**Adaptativa:** Atividade que visa adaptar as características do software a requisitos que mudaram, seja novas funções, sejam quesstões tecnológicas.

### Proativas:

**Percectiva:** Atividades que visa melhorar o desempenho os outras qualidades do software sem alterar necessariamente sua funcionalidade.

**Preventiva:** atividade que visa melhroar as qualdiades do software de forma que erros potenciais sejam descobertos e mais facilmente resolvidos.

## Ciclo de Vida da Manutenção

Rejlich e Bennet (2000) propõem um ciclo de vida **pós desenvolvimento** (produção) dividida em **3 fases**:

* **Fase de Evolução:**
  
  * Correção de falhas, adição de novas funcionalidades, refatoração
  
  * Com o passar do tempo, as alterações se tornam mais caras (2ª Lei de Lehman)

* **Fase de Atendimento:**
  
  * Custo de mudanças significaticas torna-se quase inviável.
  
  * Apenas mudanças corretivas e adaptativas essenciais.
  
  * Organização avalia a substituição do sistema.

* **Fase de Desativação:**
  
  * Preparação para o fim da vida útil do sistema.
  
  * Apenas mudanças corretivas essenciais.
  
  * Desligamento definitivo do sistema e migração de usuários e dados.

## Evolução e Manutenção de Software

Como a evolução de um software é **inevitável**, é preciso conhecer os fatores críticos que afetam de forma direta esse processo:

### Manutenibilidade:

**O que é?** É a facilidade com que um sistema pode er modificado para corrigir defeitos, melhorar o desempenho ou outros atributos, ou se adaptar a um ambiente que mudou.

**Não se acrescenta no fim:** Manutenibilidade não é uma característica que se acrescenta no fim do projeto. Ela resulta de decisões tomadas ao longo de todo o desenvolvimento:

![](C:\Users\dyego\AppData\Roaming\marktext\images\2026-12-07-17-11-21-image.png)


