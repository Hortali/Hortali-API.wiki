Rota que traz os dados dos alimentos.

## Parâmetros
| Parâmetro  | Tipo     | Obrigatório | Padrão  | Descrição |
|------------|---------|:-------------:|---------|------------|
| `token`    | `string` | ☑| `-`     | Token de autenticação básico para evitar acessos não autorizados. |
| `limit`    | `int`   |  | `80`    | Define a quantidade máxima de registros retornados na requisição. Valor padrão: `80`, máximo: `100`. |
| `cursor`   | `int`   |  | `null`  | ID do último registro recebido. Se fornecido, retorna os próximos registros após esse ID (paginação baseada em cursor). |

## 🔴 Falha (3xx, 4xx, 5xx)

<details>
    <summary>Exemplo de retorno</summary>

```json
{
    "code": 401,
    "message": "Token inválido ou ausente.",
    "timestamp": "2024-03-16T14:31:00Z",
    "path": "/foods"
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
    "version": "1.0.0",
    "pagination": {
        "page": 0,
        "total": 10,
        "nextCursor": "11"
    },
    "count": 10,
    "data": [
        {
            "id": 0,
            "name": "Abacate",
            "category": "Fruta",
            "benefits": "O abacate contribui com a redução da pressão arterial graças à sua riqueza em potássio...",
            "minerals": "E minerais como cobre, manganês, magnésio, fósforo, potássio e zinco.",
            "vitamins": ["C", "B", "K"],
            "images": {
                "coverImage": "Abacate_Cover",
                "pageImages": ["Abacate_Page"]
            },
            "seasonality": {
                "allYear": true,
                "periods": [],
                "description": "Por haver muitos tipos de abacate, ele tem boa disponibilidade durante o ano todo."
            }
        }
    ]
}
```
</details>
<br/>

| Campo        | Tipo      | Descrição |
|-------------|----------|-----------|
| `version`   | `string`  | Versão dos dados. |
| `pagination` | [`obj(pagination)`](#pagination) | Informações de paginação. |
| `count`     | `int`     | Quantidade de itens retornados. |
| `data`      | [`array[obj(data)]`](#data-alimentos)   | Lista de alimentos. |

### pagination
| Campo       | Tipo    | Descrição |
|------------|--------|-----------|
| `page`     | `int`   | Número da página atual. |
| `total`    | `int`   | Total de páginas disponíveis. |
| `nextCursor` | `string` | Cursor para a próxima página. |

### data (Alimentos)

| Campo         | Tipo      | Descrição |
|--------------|----------|-----------|
| `id`        | `int`     | Identificador único do alimento. |
| `name`      | `string`  | Nome do alimento. |
| `category` | `string` | Categoria do alimento (ex: Fruta, Verdura, Legume). |
| `benefits` | `string` | Benefícios nutricionais do alimento. |
| `minerals` | `string` | Minerais presentes no alimento. |
| `vitamins` | `array[string]` | Lista de vitaminas presentes no alimento. |
| `images`    | [`obj(images)`](#images)  | Imagens relacionadas ao alimento. |
| `seasonality`  | [`obj(seasonality)`](#seasonality)  | Informações sobre a sazonalidade do alimento. |

### images

| Campo         | Tipo      | Descrição |
|--------------|----------|-----------|
| `coverImage`  | `string`  | Link da imagem de capa. |
| `pageImages`  | `array[string]`   | Lista de links de imagens da página (obs: sempre vai ter ao menos uma foto). |

### seasonality

| Campo       | Tipo      | Descrição |
|------------|----------|-----------|
| `allYear`  | `bool`    | Indica se está disponível o ano todo (`true`) ou não (`false`). |
| `periods`  | `array[string]`   | Lista de meses da sazonalidade (caso `allYear` seja `false`). |
| `description` | `string` | Descrição sobre a sazonalidade. |

