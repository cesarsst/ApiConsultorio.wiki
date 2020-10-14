# Pagamentos Requests

Necessário em todas as request estar logado no sistema.

**Erro**:  `Status 401`:

> **Campo | Tipo | Descrição**

> * `error`| `String` | `Unauthorized`
> * `status` | `Integer` | `Status 401 - Unauthorized`

***
### Rota: `v1/aux/findPagamentoByConsultaId/{Id da consulta}`

**Método**: `GET`

**Descrição**: Busca o pagamentos referente a id da consulta fornecida.

**Sucesso**:  `Status 200`:

> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id da consulta`
> * `quitado` | `Boolean` | `Status do pagamento (True = pago, False = não pago)`
> * `resumo` | `String` | `Pequena descrição do metodo de pagamento`
> * `valor` | `Float` | `Valor da consulta`
> * `consultaId` | `Integer` | `Id da consulta de referencia`

**Error**:  `Status 404`:

> **Campo | Tipo | Descrição**

> * `title` | `String` | `Recurso não encontrado!`
> * `status` | `Integer` | `404 - Not Found`
> * `details` | `String` | `Mensagem do erro`

***

### Rota: `v1/aux/updatePagamento`

**Método**: `PUT`

**Descrição**: Atualiza um pagamento a partir da id da consulta fornecido.

**Parametros** - Obrigatório:
> * `quitado` | `Boolean` | `Status do pagamento (True = pago, False = não pago)`
> * `resumo` | `String` | `Pequena descrição do metodo de pagamento`
> * `valor` | `Float` | `Valor da consulta`
> * `consultaId` | `Integer` | `Id da consulta de referencia`


**Sucesso**:  `Status 200`:

> **Campo | Tipo | Descrição**

> * `id` | `Integer` | `Id da consulta`
> * `quitado` | `Boolean` | `Status do pagamento (True = pago, False = não pago)`
> * `resumo` | `String` | `Pequena descrição do metodo de pagamento`
> * `valor` | `Float` | `Valor da consulta`
> * `consultaId` | `Integer` | `Id da consulta de referencia`

**Error**:  `Status 404`:

> **Campo | Tipo | Descrição**

> * `title` | `String` | `Recurso não encontrado!`
> * `status` | `Integer` | `404 - Not Found`
> * `details` | `String` | `Mensagem do erro`

***
