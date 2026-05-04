# API Bancária Assíncrona com FastAPI

Este projeto foi desenvolvido com o objetivo de construir uma API RESTful assíncrona para gerenciamento de operações bancárias, utilizando o framework FastAPI. A aplicação permite realizar depósitos, saques e consultar extratos de contas correntes, seguindo boas práticas de desenvolvimento backend moderno.

---

## Funcionalidades Implementadas

* **Cadastro de Transações**
  Implementação de operações de depósito e saque vinculadas a contas correntes.

* **Exibição de Extrato**
  Endpoint para consulta de extrato, exibindo o histórico completo de transações da conta.

* **Autenticação com JWT**
  Sistema de autenticação baseado em JSON Web Tokens, garantindo acesso seguro aos endpoints protegidos.

---

## Tecnologias Utilizadas

* **FastAPI** — Framework moderno e assíncrono para construção de APIs
* **Python** — Linguagem principal do projeto
* **JWT (JSON Web Tokens)** — Autenticação e autorização
* **OpenAPI / Swagger** — Documentação automática da API

---

## Decisões de Implementação

* Utilização de **programação assíncrona** para melhor desempenho em operações de I/O
* Separação de responsabilidades entre camadas (modelos, regras de negócio e rotas)
* Modelagem de dados garantindo relacionamento entre contas e transações

---

## Regras de Negócio

* Não é permitido realizar depósitos ou saques com valores negativos
* Saques só são permitidos quando há saldo suficiente
* Cada conta pode possuir múltiplas transações associadas

---

## Segurança

A aplicação implementa autenticação via JWT, garantindo que apenas usuários autenticados possam acessar os endpoints protegidos.

---

## Considerações finais

Este projeto foi desenvolvido como prática de construção de APIs modernas, abordando conceitos como autenticação, arquitetura de software e processamento assíncrono, simulando um cenário real de sistema bancário.
