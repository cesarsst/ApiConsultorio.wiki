# Bem vindo a Wiki da API Consultório!

Neste pagina você encontrará informações de como integrar a Api Consultório em seu projeto.
 
Todas as informações sobre métodos de acesso, rotas e dados que deverão ser enviados estarão separadas por pagina referentes a cada entidade do banco de dados. Para isso, navega entre as paginas e busque os métodos que são de sua necessidade.

**Permissões:**

Todas as requisições tem o seguinte formato:

`htttp//:localhost:8080/<Versão da API>/<Rota>`

Rotas que possuem necessidade de autenticação tem o formato:

`http://localhost:8080/<Versão da API>/<TAG Auth>/<Rota>`

Onde 'TAG Auth' se refere a tag que dita a permissão necessária para realizar a requisição:

_Tags existentes:_

* `prof`  : Usuários com permissão de Profissional do sistema.
* `aux`   : Usuários com permissão de Auxiliar do sistema. 
* `admin` : Usuários com permissão de Administrador do sistema. 

Sempre que uma requisição for feita, em que o usuário não estiver conectado no sistema, receberá o seguinte JSON:

***

**Exemplo de retorno Unauthorized:**

`{`

  `"timestamp": "2020-09-23T06:38:52.721+00:00",`

  `"status": 401,`

  `"error": "Unauthorized",`

  `"message": "Unauthorized",`

  `"path": "/v1/aux/individuo"`

`}`

***

Quando um usuário se encontra conectado, porém não tem a permissão suficiente para executar tal ação, recebera um JSON no seguinte formato:

***

**Exemplo de retorno Forbidden:**

`{`

  `"timestamp": "2020-09-23T06:43:52.007+00:00",`

  `"status": 403,`

  `"error": "Forbidden",`

  `"message": "Forbidden",`

  `"path": "/v1/aux/individuo"`

`}`

***

De forma geral, todas as requisições, com exceção a de login, é necessário ter as credenciais de acesso. 

O método de autenticação é realizado através do envio das credencias "username" e "password" no cabeçalho da requisição HTTP com o método de autenticação Basic Auth.

IMPORTANTE: Até o presente momento (Version 1), não foi implementado o método de JWT para adicionar maior confiabilidade, portanto é recomendado a utilização de certificados SSL na sua aplicação para evitar roubos (Saiba mais em: [Man-in-the-Middle](https://www.kaspersky.com.br/blog/what-is-a-man-in-the-middle-attack/462/) ).