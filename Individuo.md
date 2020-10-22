# Individuo Requests

Necessário em todas as request ter feito o login.

**Erro**:  `Status 401`:

> **Campo | Tipo | Descrição**

> * `error`| `String` | `Unauthorized`
> * `status` | `Integer` | `Status 401 - Unauthorized`

***


### Rota `v1/individuos/findByName/{{Nome do Indivíduo}}`

**Método**: `GET`

**Descrição**: Busca no banco de dados por indivíduos cujo nome satisfazem a busca. Retorna o que.

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

**Error**: `Status 400`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

<!--
### Rota `v1/individuos/` (update indivíduo)

**Método**: `PUT`

**Descrição**: Faz o que. Retorna o que.

**Parametros** - Obrigatório:
> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id do indivíduo`
> * `name` | `String` | `Nome do indivíduo`

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

**Error**: `Status 400`
> **Campo | Tipo | Descrição**

> * `` | `` | ``
-->
### Rota `v1/admin/individuo/{{ID do Indivíduo}}`

**Método**: `DEL`

**Descrição**: Faz o que. Retorna o que.

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

**Error**: `Status 400`
> **Campo | Tipo | Descrição**

> * `` | `` | ``


### Rota `v1/aux/individuo` (get all individuos)

**Método**: `GET`

**Descrição**: Busca no banco de dado por todos os indivíduos. Retorna uma lista com todos os indivíduos.

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

**Error**: `Status 400`
> **Campo | Tipo | Descrição**

> * `` | `` | ``


### Rota `v1/aux/newIndividuo`

**Método**: `POST`

**Descrição**: Cria um novo indivíduo no banco de dados. Retorna o nome do indivíduo e seu ID.

**Parametros** - Obrigatório/Opcional:
> **Campo | Tipo | Descrição**

> * `nome` | `String` | `Nome do indivíduo`

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

**Error**: `Status 400`
> **Campo | Tipo | Descrição**

> * `` | `` | ``
