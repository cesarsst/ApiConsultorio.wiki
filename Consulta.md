# Consultas Requests

Necessário em todas as request ter feito o login.

**Erro**:  `Status 401`:

> **Campo | Tipo | Descrição**

> * `error`| `String` | `Unauthorized`
> * `status` | `Integer` | `Status 401 - Unauthorized`

***

### Rota `v1/admin/deleteConsultaById/{ID da Consulta}`

**Método**: `DEL`

**Descrição**: Apaga uma consulta com Id fornecido do banco de dados.

**Sucesso**: `Status 200`

**Error**: `Status 40`
> **Campo | Tipo | Descrição**

> * `title` | `String` | `Recurso não encontrado!s`
> * `status` | `Integer` | `404`
> * `details` | `` | `Consulta não encontrada com id {Id fornecido}`
> * `timestamp` | `Integer` | `Dado do instante do erro`
> * `developerMessage` | `String` | `Mensagem do erro`


### Rota: `v1/aux/newConsulta`

**Método**: `POST`

**Descrição**: Realiza cadastro de uma nova consulta. Ao realizar uma nova consulta, automaticamente um pagamento com referência a esta consulta é criado.

**Parametros** - Obrigatório:
> * `medicoId` | `Integer` | `Id do médico responsável pela consulta`
> * `pacienteId` | `Integer` | `Id do paciente`
> * `data` | `String` | `Data da consulta no formato YYYY-MM-DD HH:MM:SS`


**Sucesso**:  `Status 200`:

> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id da consulta`
> * `concluida` | `Boolean` | `Status da consulta`
> * `medicoId` | `Integer` | `Id do médico responsável`
> * `pacienteId` | `Integer` | `Id do paciente`
> * `data` | `Date time` | `Data da consulta no formato YYYY-MM-DD HH:MM:SS`

**Error**:  `Status 400`:

> **Campo | Tipo | Descrição**

> * `title` | `String` | `Atributo inválido!`
> * `status` | `Integer` | `400 - Bad Request`
> * `details` | `String` | `Mensagem do erro`

***

### Rota: `v1/aux/findConsultaByUser`

**Método**: `GET`

**Descrição**: Procura todas as consultas em qual o profissional conectado é responsável. É retornado uma lista com todos os dados da consulta.


**Sucesso**:  `Status 200`:

> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id da consulta`
> * `concluida` | `Boolean` | `Status da consulta`
> * `medicoId` | `Integer` | `Id do médico responsável`
> * `pacienteId` | `Integer` | `Id do paciente`
> * `data` | `Date time` | `Data da consulta no formato YYYY-MM-DD HH:MM:SS`

***

### Rota: `v1/aux/findConsultaByPacienteId/{Id do paciente}`

**Método**: `GET`

**Descrição**: Busca por todas as consultas do paciente com id fornecido. É retornado uma lista com todos os dados da consulta.

**Sucesso**:  `Status 200`:

> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id da consulta`
> * `concluida` | `Boolean` | `Status da consulta`
> * `medicoId` | `Integer` | `Id do médico responsável`
> * `pacienteId` | `Integer` | `Id do paciente`
> * `data` | `Date time` | `Data da consulta no formato YYYY-MM-DD HH:MM:SS`

**Error**:  `Status 404`:

> **Campo | Tipo | Descrição**

> * `title` | `String` | `Recurso não encontrado!`
> * `status` | `Integer` | `404 - Not found`
> * `details` | `String` | `Mensagem do erro`

***


### Rota: `v1/aux/updateConsulta`

**Método**: `GET`

**Descrição**: Atualiza dados de uma consulta.

**Parametros** - Obrigatório:

> * `id` | `Integer` | `Id da consulta`
> * `concluida` | `Boolean` | `Status da consulta`
> * `medicoId` | `Integer` | `Id do médico responsável`
> * `pacienteId` | `Integer` | `Id do paciente`
> * `data` | `String` | `Data da consulta no formato YYYY-MM-DD HH:MM:SS`


**Sucesso**:  `Status 200`:


> * `id` | `Integer` | `Id da consulta`
> * `concluida` | `Boolean` | `Status da consulta`
> * `medicoId` | `Integer` | `Id do médico responsável`
> * `pacienteId` | `Integer` | `Id do paciente`
> * `data` | `Date time` | `Data da consulta no formato YYYY-MM-DD HH:MM:SS`


**Error**:  `Status 404`:

> **Campo | Tipo | Descrição**

> * `title` | `String` | `Recurso não encontrado!`
> * `status` | `Integer` | `404 - Not found`
> * `details` | `String` | `Mensagem do erro`

***

<!-- LEGACY??
### Rota: `v1/admin/deleteConsulta/{ID da consulta}`

**Método**: `DELETE`

**Descrição**: Deleta uma consulta com o id fornecido.

**Sucesso**:  `Status 200`:

**Error**:  `Status 404`:

> **Campo | Tipo | Descrição**

> * `title` | `String` | `Recurso não encontrado!`
> * `status` | `Integer` | `404 - Not found`
> * `details` | `String` | `Mensagem do erro`
-->

### Rota `v1/aux/findConsultaByProfissional/{{Id do Profissional}}`

**Método**: `GET`

**Descrição**: Busca por todas as consultas atribuídas ao profissional com id fornecido e retorna uma lista.

**Sucesso**: `Status 200`; retorna uma lista de objetos.
> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id da consulta`
> * `concluida` | `Boolean` | `Status de concluída ou não`
> * `medicoId` | `Integer` | `Id do profissional responsável pela consulta`
> * `data` | `String` | `Data da consultas no formato YYYY-MM-DD HH:MM:SS`
> * `quitado` | `Boolean` | ``
> * `resumo` | `String` | ``
> * `valor` | `` | `Em reais, o valor da consulta.`
> * `paciente` | `String` | `Nome do paciente`

**Error**: `Status 404`
> **Campo | Tipo | Descrição**

> * `title` | `String` | `Recurso não encontrado`
> * `status` | `Integer` | `404`
> * `details` | `String` | `Profissional não encontrado com id {Id fornecido}`
> * `timestamp` | `Integer` | `Dado do instante do erro`
> * `developerMessage` | `String` | `Mensagem do erro`
