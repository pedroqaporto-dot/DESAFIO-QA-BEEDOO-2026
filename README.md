# DESAFIO-QA-BEEDOO-2026
TESTE- DESAFIO-TECNICO

 Aplicação analisada

Creative Sherbet Course App

 1. Objetivo

Este documento apresenta a análise inicial de qualidade da aplicação, identificando problemas de usabilidade, inconsistências de desenvolvimento e limitações funcionais.

O objetivo é registrar:

* comportamento atual do sistema
* problemas identificados
* decisões tomadas para elaboração dos cenários de teste
* sugestões de melhoria


2. Análise inicial da aplicação

Durante a avaliação exploratória da aplicação foi possível identificar que o sistema **não segue padrões claros de desenvolvimento** e apresenta algumas inconsistências funcionais e visuais.

Principais observações:

O site **não apresenta padronização clara de componentes ou layout**
As **regras de aceite não funcionam corretamente**
A **renderização visual da aplicação não é adequada**
Falta de feedback visual para ações do usuário

3. Estratégia adotada para criação dos cenários de teste

Para elaboração dos cenários de teste foram adotadas as seguintes estratégias:

Testes exploratórios

Foi realizada uma **validação exploratória inicial**, com o objetivo de compreender o funcionamento da aplicação e identificar os principais fluxos de uso.

Validação de campos obrigatórios

Os cenários também consideram a necessidade de validar:

* campos obrigatórios
* fluxo de cadastro
* consistência dos dados inseridos

Escrita dos cenários em Gherkin (BDD)

A documentação de testes foi escrita seguindo o padrão **BDD (Behavior Driven Development)** utilizando a sintaxe **Gherkin**, baseada em comportamento esperado da aplicação.

Estrutura utilizada:

Given
When
Then

Essa abordagem permite:

* melhor comunicação entre QA, Dev e Produto
* cenários mais claros
* maior facilidade para automação de testes

 4. Observações da análise e sugestões de melhoria

Durante a análise funcional da aplicação foram identificadas algumas limitações e oportunidades de melhoria.

 Falta de feedback ao usuário

A aplicação **não apresenta mensagens de erro ou pop-ups** quando ocorre falha em alguma ação.

**Sugestão:**

* implementar mensagens de erro
* exibir alertas ou feedback visual para ações inválidas

Falta de validação de dados

Não há validação adequada para:

* preenchimento de campos obrigatórios
* entrada de dados inválidos

**Sugestão:**

* limitar preenchimento de campos
* validar formatos de dados
* bloquear envio de formulários incompletos

Fluxo de cadastro incompleto

Mesmo com campos obrigatórios não preenchidos, o sistema **não bloqueia o fluxo de cadastro**.

**Sugestão:**

* implementar validação antes do envio
* impedir avanço no fluxo sem preenchimento obrigatório

 Ausência de funcionalidades essenciais

O sistema não possui funcionalidades importantes para gerenciamento de cursos:

* não é possível **editar cursos**
* não é possível **excluir cursos**
* não há **filtros ou busca**
* não é possível **validar corretamente os cards exibidos**

**Sugestão:**

* implementar botão de **editar curso**
* implementar botão de **excluir curso**
* adicionar **filtro de busca**
* melhorar a validação e renderização dos **cards**

Problemas de layout e responsividade

Foram identificados problemas relacionados à apresentação visual da aplicação.

**Sugestão:**

* padronização de títulos e layout
* melhor enquadramento dos cards
* melhoria na **responsividade da interface**

5. Defeitos identificados

Os defeitos identificados durante a análise podem ser consultados no seguinte link:

(https://docs.google.com/document/d/1Soov25jFXpGe1ASeLwYodCmHZMUSdIMMMDS9weoegvw/edit?usp=drive_link)

6. Cenários de teste

Os cenários de teste documentados em **BDD / Gherkin** estão disponíveis nos seguintes links:

https://docs.google.com/document/d/10GtbczSKjOv4w19Vu3mfbZRGf9hhdVdAPeRCIpG3b1I/edit?usp=sharing

https://docs.google.com/spreadsheets/d/1vtPCbbG0IuJt4A1_t4le1fpxkrmXlSVkaNZ-A5V7z1s/edit?usp=drive_link

7. Conclusão

A aplicação apresenta funcionalidades básicas de cadastro e listagem de cursos, porém possui **limitações importantes em validação, usabilidade e gerenciamento de dados**.

A implementação das melhorias sugeridas poderá aumentar significativamente:

* qualidade da experiência do usuário
* confiabilidade do sistema
* capacidade de manutenção e evolução da aplicação

8. Uso da IA
A IA auxiliou na criação de casos de teste, cenarios, e ajuda na descrição de defeitos mantendo um padrão de escrita passo a passo. A IA coopera no ganho de produtividade
visto que posso usa la com um suporte nas atividades que são repetitivas e propensas a erro, além de auxiliar com olhar tecnico apurado. Como por exemplo, na escrita de casos de testes e
descrição de defeitos além de validar criterios de aceite e erros de escrita, lembrando de manter a segurança de dados sensiveis.
