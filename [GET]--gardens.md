Rota que traz os dados das Hortas.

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
    "path": "/gardens"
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
            "name": "UrbanFarm Ipiranga",
            "description": "Um espaço de agricultura urbana orgânica que estimula o consumo local, com mais de 35 canteiros de produção de hortaliças e temperos. A UrbanFarm disponibiliza produtos muito mais frescos tendo em vista que não há entrepostos entre a fazenda e a sua casa. \nO objetivo é aproximar as pessoas de seus alimentos por meio do plantio, cultivo e colheita",
            "addressInfo": {
                "address": "R. Cipriano Barata, 2441 - Ipiranga, São Paulo - SP",
                "cep": "",
                "latitude": -23.591322,
                "longitude": -46.604746
            },
            "tags": [0, 1],
            "images": {
                "coverImage": "UrbanFarmIpiranga_Cover",
                "pageImages": [
                    "UrbanFarmIpiranga_Page0",
                    "UrbanFarmIpiranga_Page1",
                    "UrbanFarmIpiranga_Page2",
                    "UrbanFarmIpiranga_Page3",
                    "UrbanFarmIpiranga_Page4",
                    "UrbanFarmIpiranga_Page5",
                    "UrbanFarmIpiranga_Page6",
                    "UrbanFarmIpiranga_Page7",
                    "UrbanFarmIpiranga_Page8",
                    "UrbanFarmIpiranga_Page9",
                    "UrbanFarmIpiranga_Page10"
                ]
            },
            "contacts": [
                {
                    "type": "Instagram",
                    "contact": "@urbanfarmipiranga",
                    "link": "https://www.instagram.com/urbanfarmipiranga",
                    "description": null // optional
                },
                {
                    "type": "Whatsapp",
                    "contact": "11997141887",
                    "link": "https://wa.me/5511997141887"
                },
                {
                    "type": "Phone",
                    "contact": "11997141887",
                    "link": "tel://11997141887"
                }
            ],
            "hourInfo":  {
                "monday": "09:00 - 17:00",
                "tuesday": "09:00 - 17:00",
                "wednesday": "09:00 - 17:00",
                "thursday": "09:00 - 17:00",
                "friday": "09:00 - 17:00",
                "saturday": "09:00 - 13:00",
                "sunday": null,
                "holidays": null
            },
            "lastUpdate": "2022-10-15"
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
| `data`      | [`array[obj(data)]`](#data-hortas)   | Lista de hortas. |

### pagination
| Campo       | Tipo    | Descrição |
|------------|--------|-----------|
| `page`     | `int`   | Número da página atual. |
| `total`    | `int`   | Total de páginas disponíveis. |
| `nextCursor` | `string` | Cursor para a próxima página. |

### data (Hortas)

| Campo         | Tipo      | Descrição |
|--------------|----------|-----------|
| `id`        | `int`     | Identificador único da horta. |
| `name`      | `string`  | Nome da horta. |
| `description` | `string` | Descrição detalhada da horta. |
| `addressInfo` | [`obj(addressInfo)`](#addressInfo) | Informações do endereço. |
| `tags`      | `array[int]`   | Lista de categorias associadas. |
| `images`    | [`obj(images)`](#images)  | Imagens relacionadas. |
| `contacts`  | [`array(obj(contact))`](#contact)   | Lista de contatos. |
| `hourInfo`  | [`obj(hourInfo)`](hourInfo)  | Horário de funcionamento. |
| `lastUpdate` | `string` | Última data de atualização (ISO 8601). |

### addressInfo

| Campo      | Tipo      | Descrição |
|-----------|----------|-----------|
| `address` | `string`  | Endereço completo. |
| `cep`     | `string`  | Código postal (CEP). |
| `latitude` | `float`  | Coordenada geográfica (latitude). |
| `longitude` | `float` | Coordenada geográfica (longitude). |


### images

| Campo         | Tipo      | Descrição |
|--------------|----------|-----------|
| `coverImage`  | `string`  | URL da imagem de capa. |
| `pageImages`  | `array(string)`   | Lista de URLs de imagens da horta. |

### contact

| Campo       | Tipo      | Descrição |
|------------|----------|-----------|
| `type`     | `string`  | Tipo de contato (`Instagram`, `Whatsapp`, etc.). |
| `contact`  | `string`  | Informações do contato (ex: `@perfil` ou número). |
| `link`     | `string`  | URL para acessar o contato diretamente. |
| `description` | `string` (opcional) | Descrição adicional do contato. |

### hourInfo
> OBS: todos os campos são opcionais. Se caso o dado não vier, quer dizer que não funciona naquele dia.

| Campo       | Tipo    | Descrição |
|------------|--------|-----------|
| `monday`  | `string` | Horário de funcionamento de Segunda|
| `tuesday`  | `string` | Horário de funcionamento de Terça|
| `wednesday` | `string` | Horário de funcionamento de Quarta|
| `thursday` | `string` | Horário de funcionamento de Quinta|
| `friday`   | `string` | Horário de funcionamento de Sexta|
| `saturday` | `string` | Horário de funcionamento de Sábado|
| `sunday`   | `string` | Horário de funcionamento de Domingo|
| `holidays` | `string` | Horário de funcionamento de Feriados|
