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
"https://github.com/ES2-UFPI/ReciclAI-grupo-5/wiki/Defini%C3%A7%C3%A3o-Arquitetural-do-Sistema"
"https://diandrasilva.medium.com/como-funciona-a-arquitetura-mtv-django-86af916f1f63"
"https://www.freecodecamp.org/news/how-django-mvt-architecture-works/" 















