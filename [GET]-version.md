Rota que retorna as versões dos dados das hortas e alimentos.

## Parâmetros
| Parâmetro  | Tipo     | Obrigatório | Padrão  | Descrição |
|------------|---------|:-------------:|---------|------------|
| `token`    | `string` | ☑ | `-`     | Token de autenticação básico para evitar acessos não autorizados. |

## 🔴 Falha (3xx, 4xx, 5xx)

<details>
    <summary>Exemplo de retorno</summary>

```json
{
    "code": 401,
    "message": "Token inválido ou ausente.",
    "timestamp": "2024-03-16T14:31:00Z",
    "path": "/version"
}
```
</details>
<br/>

| Campo      | Tipo     | Descrição |
|------------|---------|-----------|
| `code`     | `int`   | Código de erro (Geralmente código HTTP, mas pode ser outros mapeados). |
| `message`  | `string` | Explicação sobre o erro. |
| `location` | `string` | Nova URL para onde o cliente deve ser redirecionado (Em caso de 3xx). |
| `timestamp` | `string` | Data/hora da resposta no formato **ISO 8601 (UTC)**. |
| `path`     | `string` | Caminho da requisição original. |

<br/>

## 🟢 Sucesso (2xx)
<details>
    <summary>Exemplo de retorno</summary>

```json
{
    "gardens": {
        "version": "1.2.3",
        "lastUpdate": "2024-03-16T12:00:00Z",
        "total": 120
    },
    "foods": {
        "version": "1.1.0",
        "lastUpdate": "2024-03-10T09:30:00Z",
        "total": 80
    }
}
```
</details>
<br/>

| Campo     | Tipo    | Descrição |
|-----------|--------|-----------|
| `gardens` | [`obj(versionInfo)`](#versionInfo) | Informações sobre a versão dos dados de hortas. |
| `foods`   | [`obj(versionInfo)`](#versionInfo) | Informações sobre a versão dos dados de alimentos. |

### versionInfo
| Campo        | Tipo     | Descrição |
|-------------|---------|-----------|
| `version`   | `string` | Versão dos dados da categoria. |
| `lastUpdate` | `string` | Data e hora da última atualização (**ISO 8601 UTC**). |
| `total`     | `int`    | Total de registros na categoria. |