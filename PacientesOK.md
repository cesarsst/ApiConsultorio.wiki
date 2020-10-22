# Pacientes Requests

Necessário em todas as request:

**Parametros Basic Auth** - Obrigatório:
> * `username ` | `String` | `Username do operador do sistema logado`


**Erro**:  `Status 401`:

> **Campo | Tipo | Descrição**

> * `error`| `String` | `Unauthorized`
> * `status` | `Integer` | `Status 401 - Unauthorized`

***
### Rota: `v1/aux/newPaciente`

**Método**: `POST`

**Descrição**: Realiza cadastro de um novo paciente

**Parametros** - Obrigatório:
> * `nome` | `String` | `Nome do usuário`
> * `cpf` | `String` | `CPF do usuário`
> * `whatssapp` | `String` | `Numero de celular (whatsaap) com 15 dígitos`
> * `email` | `String` | `Email para contato do paciente`
> * `telefone` | `String` | `Telefone para contato do paciente`
> * `cep` | `String` | `CEP do endereço do paciente`
> * `numero` | `String` | `Numero da residência`
> * `bairro` | `String` | `Nome do bairro`
> * `cidade` | `String` | `Cidade do paciente`
> * `estado` | `String` | `Estado do paciente`
> * `complemento` | `String` | `Complemento do endereço do paciente`

**Sucesso**:  `Status 200`:

> **Campo | Tipo | Descrição**

> * `nome` | `String` | `Nome do usuário`
> * `cpf` | `String` | `CPF do usuário`
> * `whatssapp` | `String` | `Numero de celular (whatsaap) com 15 dígitos`
> * `email` | `String` | `Email para contato do paciente`
> * `telefone` | `String` | `Telefone para contato do paciente`
> * `cep` | `String` | `CEP do endereço do paciente`
> * `numero` | `String` | `Numero da residência`
> * `bairro` | `String` | `Nome do bairro`
> * `cidade` | `String` | `Cidade do paciente`
> * `estado` | `String` | `Estado do paciente`
> * `complemento` | `String` | `Complemento do endereço do paciente`

**Error**:  `Status 400`:

> **Campo | Tipo | Descrição**

> * `title` | `String` | `Atributo inválido!`
> * `status` | `Integer` | `400 - Bad Request`
> * `details` | `String` | `Mensagem do erro`

***

### Rota: `v1/aux/findPacienteByName/{Nome do usuário}`

**Método**: `GET`

**Descrição**: Checa e lista usuários que contém no nome o parâmetro passado. É retornado o nome de todos usuários que satisfazem a condição juntamente com seu id.

**Parametros** - Obrigatório:
> * `nome` | `String` | `Nome do paciente`


**Sucesso**:  `Status 200`:

> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id do usuário`
> * `nome` | `String` | `nome do usuário`

**Error**:  `Status 404`:

> **Campo | Tipo | Descrição**

> * `error` | `String` | `Not found`
> * `status` | `Integer` | `404`

***

### Rota: `v1/aux/updatePaciente`

**Método**: `PUT`

**Descrição**: Atualiza dados  de um cliente

**Parametros** - Obrigatório:
> * `id` | `Integer` | `Id do paciente a ser alterado`
> * `nome` | `String` | `Nome do usuário`
> * `cpf` | `String` | `CPF do usuário`
> * `whatssapp` | `String` | `Numero de celular (whatsaap) com 15 dígitos`
> * `email` | `String` | `Email para contato do paciente`
> * `telefone` | `String` | `Telefone para contato do paciente`
> * `cep` | `String` | `CEP do endereço do paciente`
> * `numero` | `String` | `Numero da residência`
> * `bairro` | `String` | `Nome do bairro`
> * `cidade` | `String` | `Cidade do paciente`
> * `estado` | `String` | `Estado do paciente`
> * `complemento` | `String` | `Complemento do endereço do paciente`

**Sucesso**:  `Status 200`:

> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id do paciente alterado`
> * `nome` | `String` | `Nome do usuário`
> * `cpf` | `String` | `CPF do usuário`
> * `whatssapp` | `String` | `Numero de celular (whatsaap) com 15 dígitos`
> * `email` | `String` | `Email para contato do paciente`
> * `telefone` | `String` | `Telefone para contato do paciente`
> * `cep` | `String` | `CEP do endereço do paciente`
> * `numero` | `String` | `Numero da residência`
> * `bairro` | `String` | `Nome do bairro`
> * `cidade` | `String` | `Cidade do paciente`
> * `estado` | `String` | `Estado do paciente`
> * `complemento` | `String` | `Complemento do endereço do paciente`

**Error**:  `Status 400`:

> **Campo | Tipo | Descrição**

> * `title` | `String` | `Atributo inválido!`
> * `status` | `Integer` | `400 - Bad Request`
> * `details` | `String` | `Mensagem do erro`

***


### Rota: `v1/aux/findPacienteByName/{Nome do paciente}`

**Método**: `GET`

**Descrição**: Checa e lista usuários que contém no nome o parâmetro passado. É retornado o nome de todos usuários que satisfazem a condição juntamente com seu id.

**Parametros** - Obrigatório:
> * `nome` | `String` | `Nome do usuário`


**Sucesso**:  `Status 200`:

> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id do usuário`
> * `nome` | `String` | `nome do usuário`

**Error**:  `Status 404`:

> **Campo | Tipo | Descrição**

> * `error` | `String` | `Not found`
> * `status` | `Integer` | `404`

***

### Rota: `v1/admin/deletePaciente/{ID do paciente}`

**Método**: `DELETE`

**Descrição**: Deleta o paciente da base dados, junto com suas referências de endereço e contato. Deve ser fornecido no parâmetro {id} na rota, o ID do paciente desejado para exclusão. 

**Parametros** - Obrigatório:


**Sucesso**:  `Status 200`


**Error**:  `Status 400`:

> **Campo | Tipo | Descrição**

> * `title` | `String` | `Recurso não encontrado!`
> * `status` | `Integer` | `400 - Bad Request`
> * `details` | `String` | `Mensagem do erro`