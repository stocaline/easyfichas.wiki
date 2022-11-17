# 3 ESPECIFICAÇÃO DE REQUISITOS

Esta seção descreve, de forma organizada os itens que caracterizam a finalidade de uso do sistema como, por exemplo, os atores, os requisitos funcionais (RFs), os requisitos não funcionais (RNFs), as regras de negócio (RNs) e o diagrama de casos de uso. O objetivo do documento é fornecer aos desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização dos testes e homologação da aplicação.

A prioridade de cada RF e RNF pode ser classificada como “essencial”, “importante” e “desejável”, de acordo com a descrição abaixo:

* Essencial: Um RF ou RNF essencial, se não for atendido, impede que a aplicação entre em funcionamento. RFs ou RNFs essenciais são imprescindíveis, isto é, têm de ser implementados impreterivelmente.

* Importante: Se um RF ou RNF importante não for atendido, a aplicação pode até entrar em funcionamento, mas de forma não satisfatória. RFs ou RNFs importantes deveriam ser implementados, mas, se não forem, não impedirão a implantação e utilização da aplicação.

* Desejável: Um RF ou RNF desejável, por fim, é aquele cuja ausência de implementação não compromete a operacionalização da aplicação, isto é, a aplicação pode funcionar de forma satisfatória mesmo sem sua implementação. Esses RFs ou RNFs podem ser deixados para versões posteriores da solução, caso não haja tempo hábil para implementá-los na versão que está sendo especificada.

## 3.1	ATORES
Esta seção apresenta cada ator que desempenha um papel particular de usuário da aplicação.

| Ator| Descrição |
| ------------- | ------------- |
| Usuário  | O usuário pode criar, editar, consultar e deletar fichas com seus atributos, ainda com a funcionalidade de gerar rolagens de dados dentro do sistema da ficha.  |

## 3.2	REQUISITOS FUNCIONAIS
Esta seção apresenta as necessidades, características ou funcionalidades esperadas nos processos que são atendidos pelo software proposto.

| Requisito Funcional | Descrição | Prioridade |
| ------------- | ------------- | ------------- |
| RF01| O usuário deve conseguir se cadastrar.  | Essencial |
| RF02| O usuário deve conseguir a alteração dos dados cadastrais.  | Essencial |
| RF03| O usuário deve conseguir sair do sistema.  | Essencial |
| RF04| O sistema deve permitir ao usuário criar suas fichas.  | Essencial |
| RF05| O sistema deve permitir ao usuário editar suas fichas.  | Essencial |
| RF06| O sistema deve permitir ao usuário visualizar suas fichas.  | Essencial |
| RF07| O sistema deve permitir ao usuário deletar suas fichas.  | Essencial |
| RF08| O sistema deve auxiliar na criação de fichas.  | Importante |
| RF09|  O sistema deve conter no mínimo 2 tipos de fichas criadas (Dungeons & Dragons, Ordem Paranormal)  | Importante |
| RF10| A ficha do personagem deve conter sistema de RPG da ficha, imagens do personagem, nome do personagem, ATRIBUTOS DA FICHA.| Essencial |
| RF11| O sistema deve comportar a criação de ficha de inimigos.  | Importante |
| RF12| O sistema deve disponibilizar informações (sobre e contato) na área pública do sistema.  | Importante |

## 3.3	REQUISITOS NÃO FUNCIONAIS
Nesta seção, estão especificados os requisitos não funcionais ou atributos de qualidade que não estão diretamente relacionados à funcionalidade de um sistema

| Requisito Não Funcional | Descrição | Prioridade |
| ------------- | ------------- | ------------- |
| RNF01| O sistema deve ser desenvolvido para plataformas web.  | Essencial |
| RNF02| O sistema será desenvolvido com o ambiente de execução Node.JS com o framework Express para o back-end.  | Essencial |
| RNF03| O sistema será desenvolvido com framework React.JS para o front-end.  | Essencial |
| RNF04| O sistema deve ser desenvolvido utilizando SGBD em MySQL.  | Essencial |
| RNF05| O sistema deve utilizar a API do google para fazer a autenticação.  | Essencial |
| RNF06| O sistema deve ser integrado com Google ADS.  | Desejável |

## 3.4	REGRAS DE NEGÓCIO
Esta seção apresenta as regras de negócio, que são declarações que definem ou restringem algum aspecto do negócio e que podem ser implementadas por um sistema computacional.

| Regra de Negócio | Descrição | Prioridade |
| ------------- | ------------- | ------------- |
| RN01| Os dados do sistema deve retornar números aleatórios de roladas de dados  | Essencial |
| RN02| O sistema deve ter senhas criptografadas  | Essencial |
| RN03| O sistema deve conter dois diferentes tipos de ficha(inimigo e jogador)  | Essencial |
| RN04| O sistema deve pedir o uso de cookies no site  | Importante |
| RN05| O sistema deve permitir a criação de dados customizados ( 1 dado de 10 + 5)  | Essencial |
