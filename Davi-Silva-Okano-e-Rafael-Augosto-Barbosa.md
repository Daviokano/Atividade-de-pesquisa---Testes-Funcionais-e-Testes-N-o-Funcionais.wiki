# TESTES DE SOFTWARE

## 1. CONCEITO DE TESTE DE SOFTWARE

O teste de software é uma atividade fundamental no desenvolvimento de sistemas, utilizada para avaliar se uma aplicação atende aos requisitos definidos e apresenta o comportamento esperado.

Seu objetivo não é apenas encontrar erros, mas também fornecer informações sobre a qualidade do software e reduzir os riscos associados ao uso do sistema.

Segundo a IBM, o teste de software consiste no processo de avaliar e verificar se um produto ou aplicação funciona corretamente, de acordo com seus requisitos. Os testes podem ocorrer durante diferentes etapas do ciclo de desenvolvimento e também após a implementação do sistema.

Os testes permitem identificar problemas antes que o software seja disponibilizado aos usuários. Dessa forma, contribuem para:

* Aumentar a qualidade do software;
* Identificar erros;
* Reduzir custos de correção;
* Melhorar a confiabilidade;
* Reduzir riscos;
* Aumentar a satisfação dos usuários.

É importante destacar que testar um software não significa apenas verificar se ele "funciona". Um sistema pode executar corretamente suas funções principais e, mesmo assim, apresentar problemas de desempenho, segurança, usabilidade, compatibilidade ou confiabilidade.

Por esse motivo, os testes podem ser divididos em diferentes categorias, entre elas:

* Testes funcionais;
* Testes não funcionais.

---

# 2. TESTES FUNCIONAIS

## 2.1 O que são testes funcionais?

Os testes funcionais verificam se as funcionalidades de um sistema estão funcionando de acordo com os requisitos especificados.

Eles procuram responder principalmente à seguinte pergunta:

> **O sistema faz aquilo que deveria fazer?**

Nesse tipo de teste, são analisadas as entradas fornecidas ao sistema, o processamento realizado e os resultados produzidos. O resultado obtido é então comparado com o resultado esperado.

### Exemplo

Em um sistema de login, existe um requisito determinando que, quando o usuário informar e-mail e senha corretos, o sistema deverá permitir o acesso à sua conta.

O teste poderia verificar:

* Inserção de um e-mail válido;
* Inserção de uma senha válida;
* Seleção do botão "Entrar";
* Verificação do resultado apresentado.

**Resultado esperado:** o sistema autentica o usuário e permite o acesso à sua conta.

Se o resultado apresentado for o esperado, o teste é aprovado. Caso contrário, existe uma falha que deve ser investigada.

---

## 2.2 Qual é o objetivo dos testes funcionais?

O principal objetivo dos testes funcionais é verificar se o software atende aos requisitos funcionais definidos.

Entre seus principais objetivos estão:

* Verificar se cada funcionalidade funciona corretamente;
* Identificar erros nas funções do sistema;
* Confirmar se os requisitos foram implementados;
* Verificar se entradas válidas produzem resultados corretos;
* Verificar o comportamento diante de entradas inválidas;
* Avaliar os principais fluxos de utilização;
* Verificar a integração entre diferentes partes do sistema;
* Garantir que alterações não tenham quebrado funcionalidades existentes.

---

## 2.3 Principais características dos testes funcionais

### Verificação de funcionalidades

Os testes funcionais concentram-se nas funções que o sistema deve executar.

### Baseados em requisitos

Os casos de teste são normalmente criados a partir dos requisitos funcionais definidos para o software.

### Avaliação de entradas e saídas

São fornecidas determinadas entradas ao sistema e o resultado obtido é comparado com o resultado esperado.

### Abordagem de caixa-preta

Muitos testes funcionais podem ser realizados utilizando a abordagem de caixa-preta. Nesse caso, o testador verifica o comportamento externo do sistema sem precisar conhecer detalhadamente sua implementação interna.

### Testes manuais ou automatizados

Os testes funcionais podem ser realizados manualmente por uma pessoa ou automaticamente utilizando ferramentas e scripts.

### Aplicação em diferentes níveis

Podem ser utilizados em diferentes níveis de teste, como testes unitários, de integração, de sistema e de aceitação.

---

# 2.4 EXEMPLOS DE TESTES FUNCIONAIS

## Exemplo 1 — Teste de login

**Entrada:** e-mail e senha corretos.

**Resultado esperado:** o sistema autentica o usuário e permite o acesso à conta.

**Objetivo:** verificar se a funcionalidade de autenticação está funcionando corretamente.

---

## Exemplo 2 — Cadastro de usuário

**Entrada:** nome, e-mail e senha válidos.

**Resultado esperado:** o sistema cadastra o usuário e apresenta uma mensagem de confirmação.

**Objetivo:** verificar se a funcionalidade de cadastro funciona corretamente.

---

## Exemplo 3 — Recuperação de senha

**Entrada:** e-mail cadastrado no sistema.

**Resultado esperado:** o sistema inicia corretamente o processo de recuperação de senha.

**Objetivo:** verificar se o usuário consegue recuperar o acesso à sua conta.

---

## Exemplo 4 — Adicionar produto ao carrinho

**Entrada:** selecionar um produto e clicar em "Adicionar ao carrinho".

**Resultado esperado:** o produto aparece corretamente no carrinho.

**Objetivo:** verificar se o sistema consegue adicionar produtos ao carrinho.

---

## Exemplo 5 — Cálculo do valor total

**Entrada:** adicionar produtos com valores conhecidos ao carrinho.

**Resultado esperado:** o sistema calcula corretamente a soma dos produtos.

**Objetivo:** verificar se os cálculos realizados pelo sistema estão corretos.

---

## Exemplo 6 — Validação de campos obrigatórios

**Entrada:** tentar realizar um cadastro sem preencher o campo "E-mail".

**Resultado esperado:** o sistema informa que o campo é obrigatório e impede a conclusão do cadastro.

**Objetivo:** verificar se os campos obrigatórios estão sendo corretamente validados.

---

## Exemplo 7 — Cancelamento de operação

**Entrada:** solicitar o cancelamento de uma operação permitida pelo sistema.

**Resultado esperado:** a operação é cancelada e seu status é atualizado.

**Objetivo:** verificar se a funcionalidade de cancelamento funciona corretamente.

---

## Exemplo 8 — Pesquisa

**Entrada:** digitar o nome de um produto no campo de pesquisa.

**Resultado esperado:** o sistema apresenta produtos relacionados ao termo pesquisado.

**Objetivo:** verificar se a função de pesquisa retorna resultados corretamente.

---

# 2.5 TIPOS DE TESTES FUNCIONAIS

## Teste unitário

Verifica uma pequena unidade do software de forma isolada, como uma função, método ou classe.

Seu objetivo é verificar se aquela unidade específica apresenta o comportamento esperado.

---

## Teste de integração

Verifica se diferentes módulos ou componentes do sistema funcionam corretamente quando são integrados.

Um exemplo seria verificar a comunicação entre uma aplicação e seu banco de dados.

---

## Teste de sistema

Avalia o sistema de maneira abrangente, verificando seu funcionamento como um todo.

Esse tipo de teste pode avaliar diferentes funcionalidades trabalhando em conjunto.

---

## Teste de aceitação

Verifica se o sistema atende às necessidades e aos requisitos esperados pelo cliente ou usuário.

Normalmente está relacionado à decisão de aceitar ou não uma determinada versão do sistema.

---

## Teste de regressão

Verifica se uma alteração realizada no software provocou problemas em funcionalidades que anteriormente funcionavam corretamente.

É especialmente importante após correções, atualizações ou implementação de novas funcionalidades.

---

## Teste de fumaça (Smoke Test)

É utilizado para realizar uma verificação rápida das principais funcionalidades do sistema após uma alteração ou criação de uma nova versão.

Seu objetivo é verificar se o sistema está em condições de passar por testes mais detalhados.

---

## Teste de API

Verifica se uma API recebe solicitações corretamente e retorna as respostas esperadas.

Pode verificar informações como:

* Código de resposta;
* Dados retornados;
* Formato da resposta;
* Tratamento de erros;
* Autenticação.

---

## Teste exploratório

Consiste em explorar o sistema para tentar encontrar problemas sem necessariamente seguir um conjunto rígido de casos de teste previamente definidos.

O testador utiliza sua experiência para investigar diferentes comportamentos da aplicação.

---

# 3. TESTES NÃO FUNCIONAIS

## 3.1 O que são testes não funcionais?

Os testes não funcionais verificam **como o sistema funciona**, em vez de verificar apenas **o que ele faz**.

Enquanto um teste funcional pode verificar se um usuário consegue realizar login, um teste não funcional pode verificar quanto tempo o sistema leva para realizar esse login ou se ele continua funcionando corretamente quando milhares de usuários acessam a aplicação simultaneamente.

Os testes não funcionais estão relacionados principalmente às características de qualidade do software.

Entre essas características estão:

* Desempenho;
* Segurança;
* Usabilidade;
* Compatibilidade;
* Confiabilidade;
* Escalabilidade.

---

# 3.2 Qual é o objetivo dos testes não funcionais?

O principal objetivo dos testes não funcionais é verificar se o software apresenta características de qualidade adequadas às condições em que será utilizado.

Eles podem responder perguntas como:

* O sistema é rápido?
* O sistema continua funcionando quando muitos usuários acessam simultaneamente?
* O sistema é seguro?
* O sistema é fácil de utilizar?
* O sistema funciona em diferentes dispositivos?
* O sistema permanece estável durante longos períodos?
* O sistema consegue suportar o crescimento da quantidade de usuários?
* O sistema consegue se recuperar de determinadas falhas?

Dessa forma, os testes não funcionais complementam os testes funcionais.

Um sistema pode passar nos testes funcionais e ainda ser considerado inadequado caso seja muito lento, inseguro, instável ou difícil de utilizar.

---

# 3.3 Principais características dos testes não funcionais

## Avaliação de características de qualidade

Os testes não funcionais avaliam aspectos relacionados à qualidade do software, e não somente suas funcionalidades.

## Avaliação do comportamento

Verificam como o sistema se comporta em determinadas condições.

## Utilização de métricas

Dependendo do teste, podem ser utilizadas métricas como:

* Tempo de resposta;
* Número de requisições por segundo;
* Taxa de erros;
* Disponibilidade;
* Consumo de memória;
* Utilização do processador;
* Tempo de recuperação.

## Testes sob diferentes condições

O sistema pode ser submetido a diferentes condições de uso para verificar seu comportamento.

## Complementaridade

Os testes não funcionais não substituem os testes funcionais. Os dois são utilizados de maneira complementar para obter uma avaliação mais completa do software.

---

# 3.4 PRINCIPAIS CATEGORIAS DE TESTES NÃO FUNCIONAIS

## 3.4.1 Testes de desempenho

Os testes de desempenho verificam a capacidade do sistema de responder às solicitações dentro de determinadas condições.

Podem avaliar:

* Tempo de resposta;
* Velocidade;
* Quantidade de requisições processadas;
* Consumo de recursos;
* Capacidade de processamento.

### Exemplo

Uma aplicação possui como requisito responder às solicitações dos usuários em até 2 segundos.

O teste pode simular diversos acessos e verificar se o sistema consegue manter o tempo de resposta dentro do limite estabelecido.

### Teste de carga

Verifica o comportamento do sistema com uma determinada quantidade de usuários ou solicitações.

### Teste de estresse

Submete o sistema a condições superiores às esperadas para descobrir seus limites.

---

# 3.4.2 Testes de segurança

Os testes de segurança verificam se o sistema protege adequadamente seus dados e recursos contra acessos ou ações não autorizadas.

Podem avaliar:

* Autenticação;
* Autorização;
* Controle de acesso;
* Proteção de informações;
* Gerenciamento de sessões;
* Proteção de dados;
* Tratamento de acessos não autorizados.

### Exemplo

Um usuário comum tenta acessar uma área exclusiva de administradores.

**Resultado esperado:** o sistema deve impedir o acesso.

Outro exemplo seria verificar se uma sessão de usuário é encerrada corretamente após o logout.

---

# 3.4.3 Testes de usabilidade

Os testes de usabilidade avaliam a facilidade com que as pessoas conseguem utilizar o sistema.

Podem analisar:

* Facilidade de navegação;
* Clareza das informações;
* Organização das telas;
* Facilidade de aprendizagem;
* Compreensão dos comandos;
* Facilidade para concluir tarefas.

### Exemplo

Solicitar que usuários realizem um cadastro sem receber instruções detalhadas e observar se conseguem concluir o processo.

Se os usuários encontrarem dificuldades para descobrir como preencher ou concluir o cadastro, isso pode indicar um problema de usabilidade.

---

# 3.4.4 Testes de compatibilidade

Os testes de compatibilidade verificam se o software funciona corretamente em diferentes ambientes.

Podem envolver:

* Sistemas operacionais;
* Navegadores;
* Dispositivos;
* Tamanhos de tela;
* Versões de software;
* Configurações de hardware;
* Diferentes ambientes de execução.

### Exemplo

Uma aplicação web pode ser testada em diferentes navegadores, como:

* Google Chrome;
* Microsoft Edge;
* Mozilla Firefox;
* Safari.

O objetivo é verificar se as funcionalidades e a interface continuam funcionando corretamente nesses ambientes.

---

# 3.4.5 Testes de confiabilidade

Os testes de confiabilidade verificam a capacidade do software de funcionar corretamente durante determinado período e sob determinadas condições.

Eles podem avaliar:

* Ocorrência de falhas;
* Estabilidade;
* Disponibilidade;
* Recuperação após falhas;
* Continuidade da operação.

### Exemplo

Um sistema é executado continuamente durante vários dias, realizando operações repetidas.

O objetivo é verificar se ele continua funcionando sem apresentar falhas ou degradação significativa.

---

# 3.4.6 Testes de escalabilidade

Os testes de escalabilidade verificam a capacidade do sistema de continuar atendendo às necessidades à medida que sua demanda aumenta.

O crescimento pode envolver:

* Número de usuários;
* Quantidade de dados;
* Número de requisições;
* Volume de transações;
* Quantidade de operações simultâneas.

### Exemplo

Um sistema inicialmente atende 1.000 usuários simultâneos.

Durante o teste, a quantidade de usuários é aumentada progressivamente para:

* 2.000 usuários;
* 5.000 usuários;
* 10.000 usuários.

O objetivo é verificar como o sistema se comporta conforme a demanda aumenta.

---

# 3.5 EXEMPLOS DE TESTES NÃO FUNCIONAIS

## Exemplo 1 — Tempo de resposta

Verificar se uma página do sistema é carregada em até 2 segundos.

**Categoria:** desempenho.

---

## Exemplo 2 — Muitos usuários simultâneos

Simular milhares de usuários acessando o sistema ao mesmo tempo.

**Objetivo:** verificar se o sistema mantém um desempenho aceitável.

**Categoria:** desempenho e escalabilidade.

---

## Exemplo 3 — Tentativa de acesso não autorizado

Tentar acessar uma área administrativa utilizando uma conta sem permissão.

**Resultado esperado:** o sistema deve bloquear o acesso.

**Categoria:** segurança.

---

## Exemplo 4 — Teste de usabilidade

Solicitar que usuários realizem uma determinada tarefa e verificar se conseguem concluí-la facilmente.

**Categoria:** usabilidade.

---

## Exemplo 5 — Teste em diferentes navegadores

Executar a aplicação em Chrome, Edge, Firefox e Safari.

**Objetivo:** verificar se o sistema apresenta comportamento consistente.

**Categoria:** compatibilidade.

---

## Exemplo 6 — Execução prolongada

Manter o sistema funcionando continuamente durante um período prolongado.

**Objetivo:** verificar se ocorrem falhas ou degradação de desempenho.

**Categoria:** confiabilidade.

---

## Exemplo 7 — Aumento progressivo da demanda

Aumentar gradualmente a quantidade de usuários e requisições.

**Objetivo:** verificar até que ponto o sistema consegue crescer mantendo níveis aceitáveis de qualidade.

**Categoria:** escalabilidade.

---

## Exemplo 8 — Recuperação após falha

Simular uma interrupção de determinado serviço e verificar quanto tempo o sistema leva para retornar ao funcionamento normal.

**Categoria:** confiabilidade.

---

## Exemplo 9 — Consumo de memória

Executar a aplicação durante um período prolongado e monitorar o consumo de memória.

**Objetivo:** verificar se o consumo permanece dentro dos limites aceitáveis.

**Categoria:** desempenho e confiabilidade.

---

## Exemplo 10 — Diferentes dispositivos

Acessar uma aplicação web utilizando computadores, tablets e smartphones.

**Objetivo:** verificar se a aplicação continua funcionando e sendo utilizada adequadamente em diferentes dispositivos.

**Categoria:** compatibilidade e usabilidade.

---

# 4. DIFERENÇA ENTRE TESTES FUNCIONAIS E NÃO FUNCIONAIS

A principal diferença está no foco da avaliação.

## Testes funcionais

Os testes funcionais verificam **o que o sistema faz**.

Eles verificam se as funcionalidades estão funcionando de acordo com os requisitos.

### Exemplos:

* Login;
* Cadastro;
* Pesquisa;
* Cálculos;
* Recuperação de senha;
* Adição de produtos ao carrinho;
* Cancelamento de operações.

---

## Testes não funcionais

Os testes não funcionais verificam principalmente **como o sistema funciona**.

Eles avaliam características relacionadas à qualidade e ao comportamento do software.

### Exemplos:

* Velocidade;
* Segurança;
* Facilidade de utilização;
* Compatibilidade;
* Estabilidade;
* Capacidade de suportar muitos usuários.

---

# 5. RELAÇÃO COM A QUALIDADE DO SOFTWARE

Os testes funcionais e não funcionais possuem uma relação direta com a qualidade do software.

Um sistema de qualidade precisa não apenas realizar corretamente suas funções, mas também apresentar características adequadas ao contexto em que será utilizado.

A ISO/IEC 25010:2023 apresenta um modelo de qualidade de produto de software que pode ser utilizado como referência para especificar, medir e avaliar a qualidade de produtos de software.

O modelo apresenta nove características principais:

* Adequação funcional;
* Eficiência de desempenho;
* Compatibilidade;
* Capacidade de interação;
* Confiabilidade;
* Segurança;
* Manutenibilidade;
* Flexibilidade;
* Segurança física (*safety*).

Essas características possuem subcaracterísticas que ajudam a detalhar a qualidade do software.

A ISO também destaca que o modelo pode auxiliar na definição de requisitos, objetivos de qualidade, objetivos de testes e critérios de aceitação.

---

# 6. IMPORTÂNCIA DOS TESTES FUNCIONAIS E NÃO FUNCIONAIS

A utilização conjunta dos dois tipos de teste é importante porque cada um avalia aspectos diferentes do software.

Os **testes funcionais** ajudam a verificar se as funcionalidades solicitadas foram implementadas corretamente.

Eles podem identificar problemas como:

* Botões que não funcionam;
* Cálculos incorretos;
* Cadastros que não são realizados;
* Informações que não são salvas;
* Problemas de autenticação;
* Funcionalidades que apresentam resultados diferentes dos requisitos.

Já os **testes não funcionais** ajudam a identificar problemas relacionados à qualidade, como:

* Sistema lento;
* Falhas quando há muitos usuários;
* Problemas de segurança;
* Dificuldade de utilização;
* Incompatibilidade com determinados dispositivos;
* Instabilidade;
* Dificuldade de crescimento.

Um software pode, portanto, estar funcionalmente correto e ainda apresentar baixa qualidade em outros aspectos.

### Exemplo

Um sistema de comércio eletrônico pode permitir corretamente que o usuário:

* Faça login;
* Pesquise produtos;
* Adicione produtos ao carrinho;
* Finalize uma compra.

Nesse caso, as funcionalidades podem estar funcionando corretamente.

Entretanto, se a aplicação demorar muito para responder ou parar de funcionar quando muitos usuários acessarem simultaneamente, ela ainda apresentará problemas de qualidade.

Por isso, é necessário utilizar testes funcionais e não funcionais em conjunto.

---

# 7. CONCLUSÃO

Os testes de software são fundamentais para garantir que uma aplicação apresente o comportamento esperado e possua qualidade suficiente para ser utilizada pelos seus usuários.

Os **testes funcionais** concentram-se principalmente na verificação das funcionalidades e dos requisitos do sistema. Eles procuram confirmar se as funções implementadas produzem os resultados esperados.

Entre os exemplos estão:

* Testes de login;
* Cadastro;
* Recuperação de senha;
* Cálculos;
* Pesquisa;
* Integração;
* Aceitação;
* Regressão.

Já os **testes não funcionais** concentram-se nas características de qualidade e no comportamento do software em diferentes condições.

Entre as principais categorias estão:

* Desempenho;
* Segurança;
* Usabilidade;
* Compatibilidade;
* Confiabilidade;
* Escalabilidade.

A utilização dos dois tipos de teste permite uma avaliação mais completa do software. Não basta que uma aplicação tenha suas funções implementadas: ela também precisa apresentar desempenho adequado, segurança, estabilidade, facilidade de utilização e compatibilidade com os ambientes em que será utilizada.

Dessa forma, os testes funcionais e não funcionais são partes complementares do processo de garantia da qualidade de software.

---

# 8. REFERÊNCIAS

**IBM. O que é teste de software?** IBM Think. Disponível em: https://www.ibm.com/br-pt/think/topics/software-testing. Acesso em: 1 set. 2026.

**IBM. O que é teste funcional?** IBM Think. Disponível em: https://www.ibm.com/br-pt/think/topics/functional-testing. Acesso em: 1 set. 2026.

**IBM. O que são testes do sistema?** IBM Think. Disponível em: https://www.ibm.com/br-pt/think/topics/system-testing. Acesso em: 1 set. 2026.

**INTERNATIONAL SOFTWARE TESTING QUALIFICATIONS BOARD (ISTQB). ISTQB Glossary of Testing Terms.** Disponível em: https://glossary.istqb.org/. Acesso em: 1 set. 2026.

**INTERNATIONAL ORGANIZATION FOR STANDARDIZATION (ISO). ISO/IEC 25010:2023 — Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model.** Genebra: ISO, 2023. Disponível em: https://www.iso.org/standard/78176.html. Acesso em: 1 set. 2026.
