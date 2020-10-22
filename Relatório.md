# Relatório

Necessário em todas as request ter feito o login.

**Erro**:  `Status 401`:

> **Campo | Tipo | Descrição**

> * `error`| `String` | `Unauthorized`
> * `status` | `Integer` | `Status 401 - Unauthorized`

***


<!-- OK -->
### Rota `v1/aux/relatorioByPaciente/{{Id do Paciente}}`

**Método**: `GET`

**Descrição**: Busca as informações relevantes e retorna um relatório do paciente.

**Sucesso**: `Status 200`
> **Campo | Tipo | Descrição**

> * `idPaciente` | `Integer` | `O Id do paciente`
> * `pacienteNome` | `String` | `O nome do paciente`
> * `totalValor` | `Float` | `O total, em reais, referente a todas consultas marcadas e efetuadas pelo paciente`
> * `faltanteValor` | `Float` | `Em reais, o valor ainda não pago pelo paciente`
> * `totalConsultas` | `Integer` | `O número de consultas marcadas e efetuadas pelo paciente`
> * `consultasNaoPaga` | `Integer` | `O número de consultas não pagas pelo paciente`

**Error**:  `Status 400`:
> **Campo | Tipo | Descrição**

> * `title` | `String` | `Atributo inválido!`
> * `status` | `Integer` | `400 - Bad Request`
> * `details` | `String` | `Mensagem do erro`

**Error**: `Status 404`
> **Campo | Tipo | Descrição**

> * `title` | `String` | `Recurso não encontrado`
> * `status` | `Integer` | `404`
> * `details` | `String` | `Nenhum indivíduo encontrado com id {Id fornecido}`
> * `timestamp` | `Integer` | `Dado do instante do erro`
> * `developerMessage` | `String` | `Mensagem do erro`



### Rota `v1/aux/relatorioByProfissional/`

**Método**: `GET`

**Descrição**: Busca as informações relevantes e retorna uma lista com o relatório de todos os profissionais cadastrados.

**Sucesso**: `Status 200`; retorna uma lista de objetos.
> **Campo | Tipo | Descrição**

> * `profissionalName` | `String` | `Nome do profissional`
> * `profissionalId` | `Integer` | `Id do profissional`
> * `totalValor` | `Float` | `O total, em reais, referente a todas consultas marcadas e efetuadas pelo profissional`
> * `faltanteValor` | `Float` | `Em reais, o valor ainda não pago pelos pacientes desse profissional`
> * `totalConsultas` | `Integer` | `O número de consultas marcadas e efetuadas pelo profissional`
> * `consultasPaga` | `Integer` | `O número de consultas pagas pelos pacientes deste profissional`
