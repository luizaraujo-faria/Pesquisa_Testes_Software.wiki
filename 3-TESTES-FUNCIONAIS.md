# 3 TESTES FUNCIONAIS

## 3.1 O que são testes funcionais

Os testes funcionais são responsáveis por verificar se as funcionalidades de um sistema estão sendo executadas corretamente, de acordo com os requisitos definidos na etapa de especificação do software. Esse tipo de teste está diretamente relacionado às regras de negócio e às ações que o usuário pode realizar dentro da aplicação, como cadastrar informações, efetuar login, realizar cálculos ou emitir relatórios.

## 3.2 Objetivo
O principal objetivo dos testes funcionais é assegurar que cada funcionalidade do sistema se comporte exatamente como o esperado, comparando as entradas fornecidas com as saídas geradas pelo software. Busca-se, com isso, garantir que os requisitos funcionais levantados durante o levantamento de requisitos sejam efetivamente atendidos pela solução desenvolvida.

## 3.3 Principais características
Baseiam-se nos requisitos funcionais e nas regras de negócio do sistema;
Costumam ser executados por meio da técnica de caixa-preta, sem levar em conta a estrutura interna do código;
Podem ser realizados de forma manual ou automatizada;
Verificam entradas e saídas de dados, fluxos de telas e integrações entre módulos;

## 3.4 Exemplos de testes funcionais

A seguir, são apresentados exemplos de testes funcionais que podem ser aplicados no desenvolvimento de um sistema:
Teste de login: verifica se o sistema permite o acesso apenas mediante usuário e senha válidos, bloqueando tentativas com credenciais incorretas;
Teste de cadastro de usuário: confirma se os dados informados em um formulário de cadastro são corretamente armazenados no banco de dados;
Teste de cálculo do carrinho de compras: valida se o valor total exibido corresponde à soma correta dos itens selecionados, incluindo descontos e frete;
Teste de validação de campos obrigatórios: verifica se o sistema impede o envio de um formulário quando campos essenciais não são preenchidos;
Teste de navegação entre telas: avalia se os links, botões e menus direcionam o usuário para as páginas corretas dentro da aplicação;
Teste de emissão de relatórios: confirma se os relatórios gerados pelo sistema apresentam os dados corretos, conforme os filtros aplicados pelo usuário.

## 3.5 Tipos de testes funcionais que podem ser utilizados

Existem diferentes tipos de testes funcionais, aplicados em momentos distintos do ciclo de desenvolvimento do software:
Teste de unidade: avalia isoladamente pequenas partes do código, como funções ou métodos, verificando se cada uma delas se comporta conforme o esperado;
Teste de integração: verifica se diferentes módulos ou componentes do sistema funcionam corretamente quando combinados entre si;
Teste de sistema: avalia o comportamento do software como um todo, em um ambiente que simula a utilização real;
Teste de aceitação: realizado para confirmar se o sistema atende às necessidades do cliente ou usuário final, geralmente sendo o último teste antes da entrega;
Teste de regressão: garante que alterações ou novas funcionalidades inseridas no sistema não afetem negativamente funcionalidades já existentes e validadas anteriormente.
