# Relatório

Necessário em todas as request ter feito o login.

**Erro**:  `Status 401`:

> **Campo | Tipo | Descrição**

> * `error`| `String` | `Unauthorized`
> * `status` | `Integer` | `Status 401 - Unauthorized`

***



### Rota `v1/aux/relatorioByPaciente/{{Id do Paciente}}`

**Método**: `GET`

**Descrição**: Busca as informações relevantes e produz um relatório do paciente. Retorna o Id do paciente, seu nome, valor total gasto, valor total ainda devendo, o total de consultas, e o total de consultas não pagas.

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


### Rota `v1/aux/relatorioByProfissional/{{Id do profissional}}`

**Método**: `GET`

**Descrição**: Busca as informações relevantes e produz um relatório do profissional. Retorna o que.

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
