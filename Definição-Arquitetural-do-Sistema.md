# 🏗️ Arquitetura do Sistema

A arquitetura do **RecicleAí** foi projetada para garantir **organização, escalabilidade e clareza**, seguindo o padrão **MTV (Model–Template–View)** do Django, complementado pelo uso do **React** no frontend e **MySQL** como banco de dados.

---

## 🔹 Padrão MTV (Model–Template–View)

- **Model (M):**  
  Representa os dados e as regras de negócio da aplicação.  
  No RecicleAí, os models incluem entidades como **Usuário**, **Resíduo**, **Coleta** e **Recompensa**.  
  São mapeados em tabelas do banco MySQL pelo ORM do Django.

- **Template (T):**  
  Responsável pela apresentação.  
  Diferente do uso tradicional do Django (templates HTML), o RecicleAí utiliza o **React** como camada de interface.  
  O React consome as informações vindas do backend e renderiza interfaces interativas.

- **View (V):**  
  Camada intermediária entre o usuário e os dados.  
  Implementada pelo **Django REST Framework (DRF)**, as views processam requisições HTTP, chamam os serviços correspondentes, acessam os models e retornam respostas em JSON.

---

## 🔹 Arquitetura em Camadas

O sistema segue a separação clássica em **3 camadas**:

1. **Camada de Apresentação (Frontend)**  
   - Desenvolvida em **React**.  
   - Comunicação com backend via chamadas **HTTP/JSON**.  
   - Responsável pela interface gráfica e pela experiência do usuário.  

2. **Camada de Aplicação (Backend)**  
   - Implementada com **Django + DRF**.  
   - Contém regras de negócio, autenticação, validações e serviços.  
   - Exposição de APIs RESTful para o frontend.  

3. **Camada de Dados (Persistência)**  
   - Banco de dados **MySQL**.  
   - Armazena informações de usuários, resíduos, coletas e recompensas.  
   - Garante **integridade relacional** e suporte a relatórios.  

---

## 🔹 Comunicação entre os Componentes

- O **usuário** interage com o sistema via React.  
- O **frontend** envia requisições HTTP (REST) para o **backend Django/DRF**.  
- O **backend** interpreta a requisição, executa regras de negócio e acessa os **models**.  
- O **ORM** converte as operações dos models em consultas SQL para o **MySQL**.  
- O resultado é retornado em **JSON** para o frontend.  

---

## 🔹 Padrões de Projeto Utilizados

Para aumentar a qualidade arquitetural e a reutilização do código, foram aplicados os seguintes **padrões de projeto**:

- **Factory Method (Resíduos):** criação de diferentes tipos de resíduos de forma padronizada.  
- **Strategy (Logística e Recompensas):** estratégias diferentes para cálculo de rotas e pontuação.  
- **Facade (Autenticação e Recompensas):** simplificação de chamadas complexas em serviços centralizados.

---

## 📂 Navegação
- [⬅️ Voltar para Home](./Home) | [➡️ Módulos do Sistema](./Modulos-do-Sistema)
