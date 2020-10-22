# Login Requests


***
### Rota: `v1/login`

**Método**: `POST`

**Descrição**: Realiza consulta da existência do username e password fornecido.

**Parametros** - Opicional:
> * `username ` | `String` | `Nome do usuário`
> * `password` | `String` | `Senha do usuário`

**Parametros Basic Auth** - Obrigatório:
> * `username ` | `String` | `Nome do usuário`
> * `password` | `String` | `Senha do usuário`

**Sucesso**:  `Status 200`:

> **Campo | Tipo | Descrição**

> * `id `| `Integer` | `Id do registro de login`
> * `username ` | `String` | `Nome do usuário`
> * `password` | `String` | `Senha do usuário (Bycrypt)`
> * `usuario_id` | `Integer` | `Id do usuário de referência`


**Erro**:  `Status 400`:

> **Campo | Tipo | Descrição**

> * `title`| `String` | `Atributo inválido ou recurso não encontrado`
> * `status` | `Integer` | `Status 400 - Bad Request`
> * `datails` | `String` | `Detalhe do atributo inválido`

***

**Erro**:  `Status 401`:

> **Campo | Tipo | Descrição**

> * `error`| `String` | `Unauthorized`
> * `status` | `Integer` | `Status 401 - Unauthorized`

***
