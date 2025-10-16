# Tutorial de Django 

## Preparação do ambiente de desenvolvimento.

0. Se você está usando o sistema operacional Linux, que é o que está sendo utilizado nesse tutorial, o Python já vem instalado por padrão. No entanto, você deve instalar o pip com o seguinte comando(para distribuições Linux baseadas em Debian): 'sudo apt install python3-pip'.  O pip é o gerenciador de pacotes padrão do Python, é através dele que você vai conseguir instalar o Django, por exemplo.


1. _Crie um ambiente virtual._

Por que usar um ambiente virtual? Um ambiente virtual isola as dependências do seu projeto, evitando eventuais conflitos.
Digamos que você tenha um projeto A que usa a biblioteca 'requests v1.0' e um projeto B que usa 'requests v2.0'. Se ambas forem instaladas globalmente, uma vai substituir a outra e vai acabar quebrando uma das aplicações. O ambiente virtual evita isso.

Execute os seguintes comandos para criar, ativar e desativar um ambiente virtual:

```[Python]
python -m venv 'nome_do_ambiente'
source nome_do_ambiente/bin/activate
deactivate
```

Lembrando que esses são os comandos para o sistema opercional 'LINUX'.

2. Instalar as dependências.

Uma vez que você já tenha o Python e o Pip instalados, ative o seu ambiente virtual e digite pip install Django no Terminal. Você instalou o Django! 

3. Teste do Framework.

Entre no diretório que seu ambiente virtual está. 
Ative ele. 
Agora, digite no terminal o seguinte comando: 

```[Python]
"django-admin startproject 'nome_do_seu_projeto'"
```

Parabéns, você criou seu primeiro projeto Django!
Agora, vamos testar se deu tudo certo.

Ative seu ambiente virtual e vá para o diretório que você criou o seu projeto. Tenha certeza que você está com o ambiente virtual ativo e que você esteja no diretório que o arquivo 'manage.py' está. 

Agora, digite no terminal o seguinte comando:

```[Python]
"python manage.py runserver"
```
Deve aparecer várias linhas no seu terminal, uma delas contendo uma URL. 
Copie essa URL e cole no navegador. 
Se aparecer uma tela do Django, funcionou! 

Para desativar o servidor, apenas digital "ctrl + c".


Caso você queira ver um vídeo desse tutorial, segue o link:
 "https://drive.google.com/file/d/1EQ77sFEPqRcvksauQOiQA2To0qc73MRg/view?usp=sharing"

O tutorial em vídeo é um pouco mais completo.

## Dando os primeiros passos no framework...

1. Criar o app

Uma vez que você criou o seu projeto, está na hora de criar seu 'app' com o comando 

```[Python]
"django-admin startapp 'nome_do_seu_app'"
```

Mas antes, o que é um Projeto? O que é um App? Veja a seguinte analogia:

O projeto é o chassi, o motor principal e sistema de gerenciamentro central. Ele define como tudo deve funcionar em conjunto. 

Os apps são os componentes modulares que fazem coisas específicas, como o sistema de navegação GPS, o painel de controle do ar-condicionado etc.

Você pode tirar o sistem de navegação (um App) e colocá-lo em outro carro(outro Projeto), mas não pode tirar o chassi(o Projeto) e reutilizá-lo em outro lugar.

Resumidamente: 
- você terá um Project por site
- você terá vários Apps dentro desse Project, cada um cuidando de uma área funcional(Ex: users, products, orders)

2. Configurar o projeto/app

- Você deve adicionar o app na lista de apps do arquivo settings.py do seu project. 
Segue exemplo:

```[Python]
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    'recicla',
]

```
Adicionei o APP 'recicla' a lista de apps do Project. 

- Com o ambiente virtual ativado, execute o seguinte comando:

```[Python]
"python manage.py migrate"
```
 - Adicione o arquivo urls.py a pasta do seu APP.

- Por fim, inclua as urls do seu APP no seu projeto como um todo, executando as seguintes linhas de código no arquivo urls.py do Project. 

```[Python]
"from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', include('recicla.urls')),
]

"
```

3. Aprofundando na arquitetura MVT

Segue alguns links com a explicação das seguintes camadas: Model, View e Template
- "https://github.com/ES2-UFPI/ReciclAI-grupo-5/wiki/Defini%C3%A7%C3%A3o-Arquitetural-do-Sistema"
- "https://diandrasilva.medium.com/como-funciona-a-arquitetura-mtv-django-86af916f1f63"
- "https://www.freecodecamp.org/news/how-django-mvt-architecture-works/" 

4. Exemplo em código

A partir de agora, fica um pouco mais complexo. 
Para facilitar, assista o seguinte vídeo do tutorial para entender como foi codificado: 
"https://drive.google.com/file/d/1lkvDlCspy46dNWhDAsl5CIP69Emsk1dA/view?usp=sharing"

Aqui está um passo a passo de como entender como tudo se conecta:

Passo 1: O Usuário Acessa o Endereço (O papel do urls.py)
Um usuário digita o endereço da sua homepage no navegador (ex: http://seusite.com/homepage/).

O Django recebe a requisição e consulta o seu arquivo de URLs (urlpatterns no seu código).

Ele encontra a linha:

```[Python]
path('homepage/', views.homepage),
```

Tradução: "Se o caminho for homepage/, chame a função chamada homepage que está no módulo views."

O Django, então, passa a requisição para a função views.homepage.

Passo 2: A Lógica da Página é Executada (O papel do views.py)
A função homepage(request) é chamada e recebe o objeto request.

Dentro da função, a sua lógica é executada:

```[Python]
olá = 'seja bem vindo ao meu website!'
context = {'frase': olá}
```

Aqui, você está preparando os dados que quer mostrar na página. Você cria um dicionário de contexto chamado context, onde a chave é 'frase' e o valor é a sua mensagem. Faça de conta que essa mensagem veio do banco de dados!

A função retorna:

```[Python]
return render(request, 'recicla/homepage.html', context)
```

Tradução: "Pegue o template em 'recicla/homepage.html' e, antes de enviá-lo de volta ao usuário, insira os dados do dicionário context nele."

Passo 3: Os Dados São Inseridos no Visual (O papel do .html)
O Django abre o arquivo HTML.

Ele encontra a tag de template {{frase}}.

O Django substitui a tag {{frase}} pelo valor associado à chave 'frase' que veio do seu context no views.py (que é a string 'seja bem vindo ao meu website!').

O HTML final gerado fica assim:

```[Python]
<html>

    <h1> Homepage! </h1>

    <p>  seja bem vindo ao meu website!  </p>

</html>
```
Este HTML final é enviado de volta ao navegador do usuário.

5. Resumo

Componente | Nome do Arquivo (Exemplo) | O Que Faz? | Como se Conecta?
-- | -- | -- | --
URL | urls.py | É o roteador. Mapeia o caminho da URL ($\text{/homepage/}$) para uma função específica (a View). | Diz ao Django Qual View chamar.
VIEW | views.py | É a lógica de negócios. Pega a requisição, coleta os dados (no seu exemplo, a variável olá) e empacota-os no dicionário context. | Diz ao Django Qual Template usar e Quais dados enviar para ele.
TEMPLATE | homepage.html | É o design. Recebe os dados da View e usa a sintaxe de tags de template ({{frase}}) para exibi-los ao usuário. | Usa a chave do dicionário (frase) para exibir seu valor.













