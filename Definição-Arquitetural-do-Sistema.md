# Visão geral

O projeto será construido usando a Arquitetura de software MVT. Essa arquitetura é uma variação da famosa arquitetura MVC e é utilizada pelo framework Django. A arquitetura separa a aplicação em três componentes principais: 

__Model__: Atua como a camada de dados da aplicação. Define a estrutura do banco de dados e lida com a lógica relacionada aos dados. Geralmente representa as tabelas do banco de dados e é responsável por consultar, inserir, atualizar e excluir os dados. 

__View__: Lida com a lógica de negócios e a renderização da interface do usuário. Ela processa solicitações do usuário, inerage com "Model" para buscar dados e passa para "Template" para ser exibido. No Django, visualizações são funções ou classes Python que retornam respostas HTTP.

__Template__: É responsável por apresentar os dados ao usuário. Ele contém as partes estáticas do HTML e a sintaxe especial de modelo para inseriros dados dinamicamente. Geralmente consiste em HTML, CSS e JavaScript.



<img width="452" height="515" alt="visãoGeral_arq_ES2" src="https://github.com/user-attachments/assets/5b809fe2-25dc-4d07-9139-9c14ffa6db49" />


# Definição tecnológica

|     | Tecnologia | Linguagem |
| --- | ---- | ---- |
| Front-end(Client) | React | JavaScript, HTML e CSS |
| Back-end(API) | Django | Python |
| Data base | PostgreeSQL | SQL |
| Conteinerização | Docker |    |
 
* __Back-end(API) - Django com Python__

__Django__ é um framework web de alto nível de desenvolvimento rápido e limpo. É conhecido por sua segurança, capacidade de escalabilidade e e pela inclusão de ferramentas úteis, como um painel de administração pronto pra uso. O framework foi selecionado para esse projeto devido a sua suposta facilidade de aprendizado e também por ser bastante utilizado no mercado de trabalho, sendo então, uma ótima oportunidade para ter contato com um framework em alta.

<https://www.djangoproject.com/> 

* __Banco de Dados - PostgreSQL__

__PostgreSQL__ é um sistema de gerenciamento de banco de dados relacional de código aberto, altamente confiável, rico em recursos e conhecido por sua robusteza e desempenho, especialmente em aplicações de médio a grande porte. Esse SGBD foi o escolhido porque além de ser bastante utilizado no mercado de trabalho, os usuários do framework Django têm preferência pelo PostgreeSQL, pelo fato dele possuir alguns módulos exclusivos e dedicados a funções que estão presentes apenas nesse SGBD. Além disso, o PostgreSQL é muito utilizado para Python em geral, independentemente de framework. 

<https://www.postgresql.org/>

* __Front-end(Cliente) - React__

__React__ é uma das bibliotecas JavaScript mais populares e poderosas do mercado. Ela facilita a criação de interfaces de usuário complexas e dinâmicas, com ótimo desempenho e uma vasta comunidade de suporte e recurso. Foi escolhida devido a grande popularidade e uso em aplicações web. O framework Django pode ser utilizado com qualquer framework/biblitoeca front-end, no entanto, escolher o React parece ser a escolha mais correta.

<https://react.dev/>

* __Conteinerização__

__Docker__ é uma plataforma open-source que permite aos desenvolvedores construir, implementar, executar, atualizar e gerenciar containers.
Uma explicação para contêiner seria uma caixa padronizada e selada que empacota uma aplicação e tudo o que ela precisa para rodar, garantindo que ela funcione de forma idêntica em qualquer lugar.

<https://www.docker.com/>


# Diagrama de implantação
Na implantação do __ReciclaAí__, o Frontend (HTML, CSS, JavaScript e Bootstrap) é executado diretamente no navegador do usuário, após ele acessar o endereço da aplicação.

As páginas são renderizadas pelo __Django__, que atua tanto como servidor web quanto como backend da aplicação, enviando o conteúdo dinâmico ao navegador através do __HTTPS__ (garantindo comunicação segura).

No __Backend (Python e Django)__, temos todo o processamento lógico do sistema, incluindo autenticação, gerenciamento de cadastros (cidadãos, coletores e recicladoras), exibição de pontos de coleta e cálculo de recompensas. Ele se comunica com o __Banco de Dados PostgreSQL__, que realiza o armazenamento persistente das informações.

O sistema também integra serviços externos, como __APIs de Geolocalização__ (para exibir e calcular rotas entre cidadãos, coletores e recicladoras) e serviços de notificação, que permitem o envio de alertas sobre novas coletas, recompensas ou atualizações no sistema.

Essa disposição de funcionalidades garante uma boa __distribuição de responsabilidades e comunicação segura__ entre as camadas da aplicação, permitindo que o sistema cresça de forma organizada, mantenha boa performance e ofereça uma experiência satisfatória aos usuários.

![Diagrama de Implantação](https://raw.githubusercontent.com/alannunes73/C-Projects/refs/heads/main/Diagrama_de_Implanta%C3%A7%C3%A3o.png)

 









