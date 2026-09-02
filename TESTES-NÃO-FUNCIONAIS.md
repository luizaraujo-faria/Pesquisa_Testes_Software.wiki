# 4 TESTES NÃO FUNCIONAIS

## * 4.1 O que são testes não funcionais

Os testes não funcionais são aqueles que avaliam aspectos do sistema que não estão relacionados diretamente às suas funcionalidades, mas sim à forma como essas funcionalidades são executadas. Enquanto os testes funcionais respondem à pergunta "o sistema faz o que deveria fazer?", os testes não funcionais respondem à pergunta "o sistema faz isso de maneira adequada?", considerando fatores como velocidade, segurança, estabilidade e experiência de uso.

## * 4.2 Objetivo

O objetivo dos testes não funcionais é assegurar que o sistema seja eficiente, seguro, estável e agradável para o usuário, atendendo a requisitos que, embora não estejam ligados a uma função específica, são fundamentais para a qualidade geral do produto e para a satisfação de quem o utiliza.

## * 4.3 Principais características

Avaliam a qualidade geral do sistema, e não uma função isolada;
Costumam exigir ferramentas específicas para simulação de cenários, como grande volume de usuários ou tentativas de invasão;
Complementam os testes funcionais, pois um sistema pode executar corretamente suas funções e, ainda assim, apresentar problemas de desempenho, segurança ou usabilidade;
São aplicados principalmente nas fases de teste de sistema e de homologação do software.

## * 4.4 Exemplos de testes não funcionais

A seguir, são apresentados exemplos de testes não funcionais que podem ser aplicados no desenvolvimento de um sistema:
Teste de carga: verifica como o sistema se comporta ao ser acessado por um grande número de usuários simultaneamente, como mil acessos ao mesmo tempo;
Teste de invasão (penetration test): simula tentativas de ataque para identificar vulnerabilidades de segurança, como falhas que permitam injeção de código;
Teste de usabilidade: avalia se a interface do sistema é intuitiva e de fácil utilização para diferentes perfis de usuários;
Teste de compatibilidade entre navegadores: confirma se o sistema funciona corretamente em navegadores como Chrome, Firefox e Edge;
Teste de disponibilidade: verifica se o sistema permanece operante e acessível durante o período de tempo previsto, sem interrupções inesperadas;
Teste de escalabilidade: avalia se o sistema mantém o desempenho ao ter sua infraestrutura ampliada para suportar o crescimento do número de usuários.

## * 4.5 Principais categorias

Os testes não funcionais podem ser organizados em diferentes categorias, de acordo com o aspecto do sistema que se pretende avaliar. As principais categorias são descritas a seguir.

## * 4.5.1 Desempenho

O teste de desempenho avalia a capacidade de resposta, a velocidade e a estabilidade do sistema quando submetido a diferentes volumes de trabalho. Ele permite verificar, por exemplo, o tempo de resposta do sistema ao processar um grande número de requisições simultâneas. Dentro desta categoria, destacam-se o teste de carga, que avalia o comportamento do sistema sob uma demanda esperada, e o teste de estresse, que leva o sistema além de sua capacidade normal para identificar seu ponto de ruptura.

## * 4.5.2 Segurança

O teste de segurança tem como finalidade identificar vulnerabilidades e possíveis brechas que possam ser exploradas por usuários mal-intencionados, garantindo a proteção dos dados e dos recursos do sistema contra acessos não autorizados. Esse tipo de teste costuma incluir a simulação de ataques, a verificação de mecanismos de autenticação e o exame de configurações que possam comprometer a segurança da aplicação.

## * 4.5.3 Usabilidade

O teste de usabilidade avalia o grau de facilidade, compreensão e satisfação proporcionado ao usuário durante a utilização do sistema. Verifica-se, entre outros pontos, se a navegação é intuitiva, se os textos e ícones são compreensíveis e se o usuário consegue realizar as tarefas propostas sem dificuldades (VERICODE, 2025).

## * 4.5.4 Compatibilidade

O teste de compatibilidade verifica se o sistema funciona corretamente em diferentes ambientes, como navegadores, sistemas operacionais, dispositivos móveis e resoluções de tela distintas. Esse tipo de teste é fundamental para garantir que todos os usuários tenham uma experiência satisfatória, independentemente da configuração utilizada.

## * 4.5.5 Confiabilidade

O teste de confiabilidade avalia a capacidade do sistema de se manter operante e de executar suas funções de forma consistente ao longo do tempo, mesmo diante de falhas ou condições adversas. Está relacionado à disponibilidade do sistema, à sua tolerância a falhas e à sua capacidade de recuperação após um eventual problema.

## * 4.5.6 Escalabilidade

O teste de escalabilidade mede a capacidade do sistema de suportar o crescimento da demanda, seja pelo aumento do número de usuários, seja pelo aumento do volume de dados processados. Esse teste é essencial para verificar se, ao ampliar os recursos de infraestrutura, o sistema consegue absorver esse crescimento sem perda significativa de desempenho.
