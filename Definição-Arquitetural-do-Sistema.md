# 🏗️ Arquitetura do Sistema

O **RecicleAí** adota o padrão arquitetural **MVT (Model–View–Template)**, utilizado pelo framework Django.  
Esse padrão organiza a aplicação em três componentes principais, promovendo a separação de responsabilidades e facilitando a manutenção.

---

## 🔹 O que é o MVT?

O MVT é uma adaptação do padrão clássico **MVC (Model–View–Controller)**.  
No lugar do *Controller*, o Django introduz o conceito de **Template**, refletindo a forma como o framework trata a camada de apresentação.

- **Model (Modelo):** representa e gerencia os dados da aplicação.  
- **View (Visão):** implementa a lógica de negócios e atua como intermediária entre o Modelo e o Template.  
- **Template:** é a camada de apresentação, responsável por exibir os dados ao usuário.

---

## 🔹 Componentes do MVT

### 📌 Modelo (Model)
- **Função:** camada de dados.  
- **Responsabilidades:**  
  - Define a estrutura das informações (ex.: usuários, resíduos, coletas).  
  - Interage com o banco de dados para realizar **consultas, inserções, atualizações e exclusões**.  
  - Centraliza regras de integridade dos dados.

---

### 📌 Visão (View)
- **Função:** camada de lógica de negócios.  
- **Responsabilidades:**  
  - Recebe requisições dos usuários.  
  - Processa as regras de negócio.  
  - Interage com os Models para buscar ou manipular dados.  
  - Seleciona o Template apropriado para compor a resposta.  

> 💡 No Django, as Views são funções ou classes em Python que recebem uma requisição e retornam uma resposta HTTP.

---

### 📌 Template
- **Função:** camada de apresentação.  
- **Responsabilidades:**  
  - Define a parte visual da aplicação.  
  - Estrutura como os dados serão exibidos ao usuário.  
  - Utiliza **HTML** em conjunto com a **Django Template Language (DTL)**, permitindo inserir dinamicamente conteúdo fornecido pelas Views.  

---

## 🔹 Fluxo de uma Requisição

1. O **usuário** envia uma requisição através do navegador.  
2. A **View** recebe a requisição, processa a lógica de negócios e, se necessário, consulta os **Models**.  
3. O **Model** retorna os dados para a View.  
4. A **View** passa os dados para o **Template**, que gera o conteúdo HTML final.  
5. O navegador recebe a resposta e exibe a página renderizada ao usuário.  

---
