# Relatório

Necessário em todas as request ter feito o login.

**Erro**:  `Status 401`:

> **Campo | Tipo | Descrição**

> * `error`| `String` | `Unauthorized`
> * `status` | `Integer` | `Status 401 - Unauthorized`

***



### Rota `v1/aux/relatorioByPaciente/{{Id do Paciente}}`

**Método**: `GET`

**Descrição**: Busca as informações relevantes e retorna um relatório do paciente.

**Parametros** - Obrigatório/Opcional:
> **Campo | Tipo | Descrição**

> * `idPaciente` | `Integer` | `O Id do paciente`
> * `pacienteNome` | `String` | `O nome do paciente`
> * `totalValor` | `Float` | `O total, em reais, referente a todas consultas marcadas e efetuadas pelo paciente`
> * `faltanteValor` | `Float` | `Em reais, o valor ainda não pago pelo paciente`
> * `totalConsultas` | `Integer` | `O número de consultas marcadas e efetuadas pelo paciente`
> * `consultasNaoPaga` | `Integer` | `O número de consultas não pagas pelo paciente`

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `` | `` | ``

**Error**: `Status 400`
> **Campo | Tipo | Descrição**

> * `` | `` | ``


### Rota `v1/aux/relatorioByProfissional/{{Id do profissional}}`

**Método**: `GET`

**Descrição**: Busca as informações relevantes e retorna um relatório do profissional.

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
