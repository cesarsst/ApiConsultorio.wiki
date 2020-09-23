# Login Requests


***
### Rota: `v1/login`

**Método**: `POST`

**Descrição**: Realiza consulta da existência do username e password fornecido.

**Sucesso**:  `Status 200`:

> **Campo | Tipo | Descrição**

> * `id `| `Integer` | `Id do registro de login`
> * `username ` | `String` | `Nome do usuário`
> * `password` | `String` | `Senha do usuário (Bycrypt)`
> * `usuario_id` | `Integer` | `Id do usuário de referência`
***
