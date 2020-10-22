# Gerenciador

Necessário em todas as request ter feito o login.

**Erro**:  `Status 401`:

> **Campo | Tipo | Descrição**

> * `error`| `String` | `Unauthorized`
> * `status` | `Integer` | `Status 401 - Unauthorized`

***


### Rota `v1/admin/getAllUser`

**Método**: `GET`

**Descrição**: Busca no banco de dados por todos os usuários cadastrados no sistema. Retorna uma lista com nome e id dos usuários.

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

**Error**: `Status 400`
> **Campo | Tipo | Descrição**

> * `` | `` | ``


### Rota `v1/admin/updateUser`

**Método**: `PUT`

**Descrição**: Atualiza os dados cadastrados de um usuário. Retorna o que.

**Parametros** - Obrigatório/Opcional:
> **Campo | Tipo | Descrição**

> * `nome` | `String` | `Nome do usuário`
> * `categ` | `String` | `Categoria (permissões) do usuário`
> * `username` | `String` | `Username do usuário`
> * `password` | `String` | `Senha do usuário`

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

**Error**: `Status 400`
> **Campo | Tipo | Descrição**

> * `` | `` | ``


### Rota `v1/admin/newUser`

**Método**: `POST`

**Descrição**: Cadastra um novo usuário no sistema. Retorna o que.

**Parametros** - Obrigatório/Opcional:
> **Campo | Tipo | Descrição**

> * `nome` | `String` | `Nome do usuário`
> * `categ` | `String` | `Categoria (permissões) do usuário`
> * `username` | `String` | `Username do usuário`
> * `password` | `String` | `Senha do usuário`

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

**Error**: `Status 400`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

### Rota `v1/aux/getAllProfissional`

**Método**: `GET``POST``DEL``PUT`

**Descrição**: Busca no banco de dados por todos os usuários com categoria "profissional". Retorna o que.

**Parametros** - Obrigatório/Opcional:
> **Campo | Tipo | Descrição**

> * `` | `` | ``
> * `` | `` | ``
> * `` | `` | ``

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

**Error**: `Status 400`
> **Campo | Tipo | Descrição**

> * `` | `` | ``
