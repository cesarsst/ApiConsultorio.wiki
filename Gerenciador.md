# Gerenciador

Necessário em todas as request ter feito o login.

**Erro**:  `Status 401`:

> **Campo | Tipo | Descrição**

> * `error`| `String` | `Unauthorized`
> * `status` | `Integer` | `Status 401 - Unauthorized`

***


### Rota `v1/admin/getAllUser`

**Método**: `GET`

**Descrição**: Busca no banco de dados por todos os usuários cadastrados no sistema e retorna uma lista.

**Sucesso**: `Status 200` (retorna uma lista de objetos)
> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `id do usuário`
> * `nome` | `String` | `Nome do usuário`
> * `categ` | `String` | `Categoria (permissões) do usuário`
> * `password` | `null` | `dado não é enviado por questões de segurança`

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

> * `nome` | `String` | `Novo nome do usuário`
> * `categ` | `String` | `Nova categoria (permissões) do usuário`
> * `username` | `String` | `Novo username do usuário`
> * `password` | `String` | `Nova senha do usuário`

**Error**:  `Status 404`:

> **Campo | Tipo | Descrição**

> * `title` | `String` | `Recurso não encontrado!`
> * `status` | `Integer` | `404 - Not Found`
> * `details` | `String` | `Mensagem do erro`


### Rota `v1/admin/newUser`

**Método**: `POST`

**Descrição**: Cadastra um novo usuário no sistema. Retorna o que.

**Parametros** - Obrigatório:
> **Campo | Tipo | Descrição**

> * `nome` | `String` | `Nome do usuário`
> * `categ` | `String` | `Categoria (permissões) do usuário`
> * `username` | `String` | `Username do usuário`
> * `password` | `String` | `Senha do usuário`

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id atribuído ao usuário pelo sistema`
> * `nome` | `String` | `Nome do usuário`
> * `categ` | `String` | `Categoria (permissões) do usuário`
> * `username` | `String` | `Username do usuário`
> * `password` | `String` | `Senha do usuário`

**Error**: `Status 400`
> **Campo | Tipo | Descrição**

> * `title` | `String` | `Atributo inválido !`
> * `status` | `Integer` | `400 - Bad Request`
> * `details` | `String` | `Descrição do erro`
> * `timestamp` | `Integer` | `Instante do erro`
> * `developerMessage` | `String` | `Mensagem do erro`

### Rota `v1/aux/getAllProfissional`

**Método**: `GET`

**Descrição**: Busca no banco de dados por todos os usuários com categoria "profissional". Retorna o que.

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id do profissional`
> * `nome` | `String` | `Nome do profissional`
> * `categ` | `String` | `Categoria (permissões) do profissional`
> * `password` | `null` | `dado não é enviado por questões de segurança`
