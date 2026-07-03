# Introdução ao framework Struts 1.x

👉 **Curso on-line:**
[Introdução ao framework Struts 1.x com exemplos (dezembro de 2003)](https://stahe.github.io/br-struts1x-dec-2003/)

---

## Objetivos

Este projeto tem como objetivo explorar a metodologia de desenvolvimento **Struts 1.x**, derivada do projeto Jakarta Struts da **Apache Software Foundation**.

O Struts oferece um framework padrão para o desenvolvimento de aplicativos web em Java com base no **modelo de arquitetura MVC (Model – View – Controller)**.

Os objetivos de aprendizagem são:

* Compreender os princípios do modelo MVC
* Estruturar corretamente uma aplicação web em Java
* Separar claramente a apresentação, a lógica da aplicação e o acesso aos dados
* Implementar essa arquitetura com Servlets e JSP

---

## O modelo MVC

O **modelo MVC (Model–View–Controller)** tem como objetivo separar o seguinte:

| Camada             | Função                  |
| ------------------ | --------------------- |
| **View (V)**        | Interface do usuário |
| **Controller (C)** | Lógica da aplicação   |
| **Model (M)**     | Acesso aos dados     |

Essa arquitetura também é conhecida como **arquitetura de três camadas**.

### 1️⃣ View – Interface do usuário

* Geralmente, um navegador da web
* Também pode ser um aplicativo independente
* Envia solicitações HTTP e exibe os resultados de maneira organizada;```
;```
### 2️⃣ Controlador – Lógica da aplicação;```
;```
* Processa as solicitações do usuário;```
* Coordena os processamentos;```
* Utiliza classes de negócios e fontes de dados;```
;```
### 3️⃣ Modelo – Fontes de dados

Pode consistir em:

* Bancos de dados
* Arquivos de texto simples
* Serviços web
* Diretório LDAP
* Qualquer outra fonte persistente

O principal objetivo do modelo MVC é manter uma **forte independência** entre essas três camadas para limitar o impacto em caso de alterações.

---

## MVC com Servlets e JSP

Quando o MVC é aplicado com as tecnologias clássicas do Java EE (Servlets + JSP), a arquitetura é estruturada da seguinte forma:

### 🔹 Controlador

* Um **Servlet** atua como porta de acesso à aplicação
* Ele centraliza as solicitações HTTP

### 🔹 Lógica de negócios

* Um conjunto de **classes de negócios**
* Implementa as regras funcionais

### 🔹 Acesso aos dados

* **Classes de acesso aos dados (DAO)**
* Comunicam-se com bancos de dados ou outros sistemas

### 🔹 Visualizações

* Páginas **JSP**
* Responsáveis pela apresentação

---

## Por que o Struts?

O Struts formaliza essa organização ao:

* Centralizar o controle sobre as solicitações
* Padronizar o gerenciamento de ações
* Facilitar a separação de responsabilidades
* Estruturar aplicações web em Java de maneira industrializada

Dessa forma, oferece uma estrutura robusta para o desenvolvimento de aplicativos web que cumprem rigorosamente a arquitetura MVC.

---

## Público-alvo

* Estudantes de Ciência da Computação
* Desenvolvedores web Java
* Pessoas que desejam compreender a arquitetura MVC aplicada a aplicativos web

---

## Tecnologias envolvidas

* Java
* Servlets
* JSP
* Arquitetura MVC
* Framework Struts 1.x

---

## Licença

Material didático destinado ao uso acadêmico.
