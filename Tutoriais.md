# Tutorial de Django 

## Preparação do ambiente de desenvolvimento.

1. _Crie um ambiente virtual._

Por que usar um ambiente virtual? Um ambiente virtual isola as dependências do seu projeto, evitando eventuais conflitos.
Digamos que você tenha um projeto A que usa a biblioteca 'requests v1.0' e um projeto B que usa 'requests v2.0'. Se ambas forem instaladas globalmente, uma vai substituir a outra e vai acabar quebrando uma das aplicações. O ambiente virtual evita isso.

Execute os seguintes comandos para criar, ativar e desativar um ambiente virtual:

'''

python -m venv 'nome_do_ambiente'
source nome_do_ambiente/bin/activate
deactivate


\```[python]
python -m venv 'nome_do_ambiente'
source nome_do_ambiente/bin/activate
deactivate
\```

