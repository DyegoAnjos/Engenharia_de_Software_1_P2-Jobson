# Teste de Software

Anotação referente aos slide [ES1-2026.2-Parte-15.pdf](../Slides/ES1-2026.2-Parte-15.pdf)

---

## Teste

**Objetivo do teste:** O Objetivo do teste é mostrar que o software **contém** falhar, ou, **refutar** a hipótese de que o software está correto.

Assim temos um **conflito de interesses:**

* **Desenvolvedor:** Quer mostrar que o software está **isento de falhas.**
  
  * Análisar, programar são tarefas **construtivas.**

* **Testador:** Quer mostrar que o software **tem falhas.**
  
  * Testar é uma tarefa **destrutiva.**

### Resultados:

Nos testes possui uma dualidade no resultado.

* **Durante o teste não ocorre falhas no software:** Software é de alta qualidade **ou** o teste é de baixa qualidade e não conseguiram mostrar as falhas.

* **Durante o teste os resultados são apenas falhas fáceis de corrigir:** A qualidade e a confiabilidade do software são aceitáveis **ou** os testes não foram capazes de revelar falhas graves.

## Mitos

* **Testar é fácil:** Testar consome uma parte considerável do esforço de um projeto;

* **Testar é caro:** Qual a comparação? Qual o custo seria maior, testar antes ou achar a falha com o software em produção?

* **O testador é um inimigo do desenvolvedor:** O objetivo do testador é encontrar falhas no software e não avaliar o trabalho do desenvolvedor;

* **Os testadores podem ser desenvolvedores menos qualificados:** Assim como os desenvolvedores os testadores precisam ter um conhecimento técnico para desenvolver testes eficazes;

* **Os testes acontecem apenas no fim o software:** É possivél testar o software a qualquer momento do seu desenvolvimento;

* **Teste pode ser dispensado em projetos de prazo curto ou estourado:** Isso significa que os usuários vão descobrir as falhas quando o software for lançado em produção;

* **Testadores não precisam dos requisitos para testar:** Não é obrigatório os testadores terem os requisitos, mas tendo eles os testes ficam mais rápidos e precisos.

* **Pequenas mofidicações nos requisitos não afetam os testes:** Uma pequena modificação no requisito pode mudar completamente os testes.

## Identificadores de um bom teste

* Possui alta chance de **revelar falhas**;

* Não é **reduntante**;

* Possui um nível adequado de **complexidade**;

* Possui um **custo de execução** adequado.

## Elemento do Teste de Software

Um teste de software está dividido em 7 elementos:

* **Item de teste:** É o **elemento do software que está sob teste** de um determinado caso de teste.

* **Caso de teste:** Descreve uma **condição particular** a ser testada sendo composta por **valores de entrada** e **resultados ou comportamento esperados.**

* **Suíte de teste:** Conjunto de casos de teste a serem aplicados e um item de teste.

* **Procedimento ou Roteiro de teste:** Descrevo os **passos** necessários para a execução de um grupo de casos de teste.

* **Bateria ou Rodada de teste:** Consiste na **execução dos procedientos de teste** para um item de teste em um determinado ambiente de teste.

* **Incidente de teste:** Qualquer **evento ou resultado/comportamento discrepante** que aparece nos testes, podemdo ser **categorizado** ou **classificado** de acordo com o **impacto** para o usuário ou sua **ctiticidade**.

* **Critério de parada:** Regra os padrão que define que **partes** do item devem ser testadas.

## Critério de parada ou aceitação

É a condição que define quando um teste pode ser considerado **liberado** pela equipe. Prazo de entrega **não** é critério de parada.

### Como decidir quando para um teste:

* O critério de parada foi atingido?

* Existe alguma indicação de estabilização (node falhas diminuem de forma consistente ao longo das rodadas)?

* As falhas reveladas na última rodada são consideradas graves? É possível negociar mais prazo para os testes?

* Qual o risco de liberar o item sem realizar mais testes?

* Qual o custo-benefício de continuar a execução dos testes?

## Dimensões do teste

Os teste possuem 3 dimensões:

* **Estádio ou Nível de teste:** Define **quando** testar.

* **Tipo de Teste:** Define **o que** testar.

* **Técnica de Teste:** Define **como** testar.

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-10-51-34-image.png" title="" alt="" data-align="center">

## Níveis de Teste de Software

### Teste de unidade (Unit Test):

* Feito pelo próprio **desenvolvedor**.

* Verifica as **unidades isoladas.**

* Responde à pergunta: a unidade funciona corretamente quando **isolada** das demais?

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-10-55-58-image.png" title="" alt="" data-align="center">

### Teste de Integração (Integration Test):

* Feita pelo próprio **desenvolvedor.**

* Verifica um **conjunto de unidades** para avaliar que elas possuem uma boa **comunicação**.

* Responde à pergunta: as unidades funcionam corretamente quando integradas?

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-10-56-13-image.png" title="" alt="" data-align="center">

### Teste de Sistema (System Test):

* Feito pela **equipe de testes.**

* Deve ser feito em condições que simulem o uso dos usuários no dia a dia.

* Responde à pergunta: o sistema atende aos requisitos funcionais e não funcionais?

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-10-59-05-image.png" title="" alt="" data-align="center">

### Teste de Aceitação/Homologação (Acceptance Test):

* Feito por um grupo restrito de **usuários finais.**

* Tem como objetivo avaliar se o sistema atende aos requisitos do cliente

* Responde à pergunta: o sistema produz o resultado esperado pelo cliente?

* **Teste alfa:** O usuário testa em um <u>ambiente que simula o ambiente real</u> com os desenvolvedores podendo participar para anotar falhas encontradas.

* **Teste beta:** O usuário testa em um  <u>ambiente real</u> onde os próprios usuários registram as falhas encontradas.

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-11-14-25-image.png" title="" alt="" data-align="center">

### Resumo:

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-11-19-39-image.png" title="" alt="" data-align="center">

## Teste x Verificação x Validação

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-11-21-05-image.png" title="" alt="" data-align="center">

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-11-21-25-image.png" title="" alt="" data-align="center">

<img title="" src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-11-21-41-image.png" alt="" data-align="center">

## Técnincas de Teste de Software

Tipos de defeitos revelados por testes funcionais x estruturais:

<img title="" src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-11-35-22-image.png" alt="" data-align="center">

### Funcional:

Testes feitos se baseando nas **funções** desempenhadas pelo item com suas **entradas** e **saídas**, sem levar em consideração o código, como se o tivesse uma **caixa-preta**.
Pode ser adotado em qualquer nível (unidade, integração, sistema
ou aceitação).

Demanda dois passos principais:

1. Identificar as funções que o item de teste deve realizar com suas entradas e saídas.

2. Criar casos de teste capazes de verificar se essas funções estão sendo executadas corretamente.
* **Desvantagem:** Não é possivél garantir que partes essesciais ou críticas do **software** foram executadas.

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-11-28-50-image.png" title="" alt="" data-align="center">

### Estrutural:

Testes feitos com conhecimento da **estrutura do código** usando técnicas de código para a geração dos testes, essas técnica busta garantir que partes do código serão executadas pelos casos de teste. Esses testes são considerados como se tivessem uma **caixa branca**.

* **Desvantagens:** Refatoração leva a um replanejamento do teste, pede uma capacidade elevada para compreender os códigos e não podem revelar falhas de partes não implementadas.

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-11-32-27-image.png" title="" alt="" data-align="center">

## Tipos de Teste de Software

* **Teste de Funcionaldiade:**  Avalia se a funcionalidade desenvolvida atende às definidas.

* **Teste de Desenpenho:** Avalia se o desempenho do sistema está dentro dos parâmetros de uso estabelecidos (número de usuários simultâneos, tempo de
  resposta, requisições por segundo, etc.), ou seja, avalia como o sistema se comporta, em termos de desempenho, em situação **corriqueiras de uso**.

* **Teste de Carga:** Consiste em elevar o volume de carga (número de usuários simultâneos, requisições por segundo, etc.) e avaliar o desempenho do sistema essas condições, ou seja, avalia como o sistema se comporta, em termos de esempenho, em situação de **pico de uso**.

* **Teste de Stress:** Comumente confundido com o Teste de Carga, consiste em elevar o volume de carga até que o sistema ou a infraestrutura de apoio atinjam a **ruptura** (stress). Usado para entender os **limites do sistema.**

* **Teste de Recuperação:** Consiste em provocar diversas situações de falha e avaliar a capacidade de recuperação do sistema.

* **Teste de Usabilidade:** Avalia as condições de usabilidade do sistema, verificando mensagens emitidas para o usuário, clareza na comunicação do estado de execução do sistema, facilidade de operação, dentre outras características, sempre sob a ótica do usuário.

* **Teste de Segurança:** Avalia se os mecanismos de proteçãoconstruídos estão, de fato, protegendo o sistema de utilização imprópria ou intrusão.

* **Teste de Instação:** Avalia se o sistema foi instalado e configurado corretamente, funcionando conforme esperado após esse procedimento. Também envolve avaliar se um sistema foi desinstalado corretamente.

* **Teste de Compatibilidade:** Avalia se o sistema funciona de forma adequada em diferentes ambientes computacionais e plataformas com os quais precisa interoperar (sistemas operacionais, SGBDs, navegadores, dispositivos, etc.).

* **Teste de Configuração:** Avalia se o sistema funciona de forma adequada sob diferentes configurações (memória, tipo da conexão de rede, qualidade da conexão, etc.)

## Estratégias para Resete

**Teste de Regressão (Refression Test):** Consiste na **reaplicação** de todos os teste já aplicados anteriormente a cada nova versão do software, sendo muito importante no **desenvolvimento incremental.**

<img src="file:///C:/Users/dyego/AppData/Roaming/marktext/images/2026-12-07-11-47-02-image.png" title="" alt="" data-align="center">
