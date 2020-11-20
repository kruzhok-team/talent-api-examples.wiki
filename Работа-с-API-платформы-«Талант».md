## Обзор
Это краткое руководство по работа с API «Таланта». Платформа обладает REST-подобным API, при помощи которого можно получить доступ к таким сущностям, как:
* данные пользователя
* его ачивки
* команды
* организации
* мероприятия
...и прочее.
 
Полный список доступных методов размещен доступен по ссылке «[Методы API](https://talent.kruzhok.org/api/docs/)».

Доступ к API осуществляется по протоколу [OAuth2](https://oauth.net/2/). OAuth провайдер «Таланта» представляет из себя реализацию  [RFC6749](https://tools.ietf.org/html/rfc6749), [RFC7636](https://tools.ietf.org/html/rfc7636) с поддержкой следующих грантов:
* authorization_code;
* authorization_code_with_pkce;
* refresh_token;
* client_credentials.

`access_token` являются JWT-токенами и могут быть верифицированы публичными ключами платформы «Талант» (`https://talent.kruzhok.org/api/oauth/.well-known/jwks.json`) любой принимающей стороной (необходимо в случае, если сторона, предоставляющая ресурс и получающая токен — не одна и та же). Структура токена:
```
HEADER:
{
  alg — алгоритм шифрования
  typ — тип токена (JWT)
  kid — идентификатор ключа, которым подписан токен
}

PAYLOAD:
{
  iss — издатель токена
  sub — идентификатор пользователя
  aud — ресурс, для которого запрашивается доступ
  azp — client_id приложения, которое запросило токен
  gty — тип гранта
  scope — запрашиваемые scope
  exp — дата выписки токена
  iat — дата истечения токена
}
```

### Точка входа
Точка входа для методов API — `https://talent.kruzhok.org/api/`. 

OIDC:
- конфигурация — `https://talent.kruzhok.org/api/oauth/.well-known/openid-configuration`
- публичные ключи (JWK) — `https://talent.kruzhok.org/api/oauth/.well-known/jwks.json`

## Методы аутентификации

OAuth2-провайдер Таланта поддерживает следующие способы авторизации
* [**Authorization Code Flow**](https://tools.ietf.org/html/rfc6749#section-1.3.1) — двухэтапный вариант с дополнительной аутентификацией вашего сервера. Ключ доступа возвращается непосредственно на сервер и может быть использован для автоматизации запросов в клиентском или серверном приложении.

* [**Authorization Code Flow with PKCE**](https://tools.ietf.org/html/rfc7636) — это дополнение для Authorization Code Flow, которое направлено для усиления безопасности. Этот flow подходит для мобильных приложение и SPA-приложений

* [**Client Credential**](https://tools.ietf.org/html/rfc6749#section-4.4) — авторизация по секретному ключу приложения. Этот flow необходимо использовать только для доступа server-to-server запросам.

## Scopes
Поддерживаемые `scopes`:
- **openid** — предоставление информации о владельце ресурса в рамках спецификации OIDC
- **personal_data** — возможность получать по API персональный данные пользователей младше 14 лет, приватный scope, выставляется только администратором
- **email** — эл. почта пользователя
- **user** — доступ к API методам пользователя
- **teams** — доступ к API методам работы с командами
- **achievements** к API методам работы с ачивками
- **events** — доступ к API методам работы с мероприятиями и заявками

## OpenID Connect, OIDC
Провайдер «Таланта» поддерживает спецификацию [OpenID](https://openid.net/connect/). Для использования расширения OpenID Connect, необходимо в оба запроса добавить параметр  `scope`, содержащий строку  `openid`. Как и в случае с грантами и типами ответов, скоуп должен быть зарегистрирован для клиента. В случае успешной авторизации, ответ от  `issue-token`  включает в себя  `id_token`, являющийся закодированным в base64 JWT.

OpenID Connect позволяет реализовывать сценарии, когда единственный логин можно использовать во множестве приложений, — этот подход также известен как **single sign-on** (SSO).

## Создание приложения
Кабинет разработчика, где он может управлять своим приложениями, располагается по адресу http://talent.kruzhok.org/developer/.  

Необходимо нажать на кнопку «Создать», и заполнить все обходимые поля:
* **Название** — название вашего приложения (напр. — «Олимпиада НТИ»)
* **Иконка приложения** — лого вашего приложения, которое будет высвечиваться в окне авторизации платформы Талант
* **Описание** — описание так же будет выводиться в информационном окне авторизации пользователя
* **URL перенаправления по умолчанию** — URL, на который пользователь будет перенаправлен после авторизации доступа к своим данным вашему приложению. Вы должны указывать только корневую часть URL, GET-атрибуты, которые вы укажете в URL перенаправления при авторизации доступа к приложению пользователем и получению токена, не учитываются. В тестовых примерах мы будем использовать URL `http://localhost/api/return`
* **Дополнительные URLs перенаправления** — дополнительные URL, сюда можно прописать адреса вашего локального и тестового окружения
* **Скоупы** — см. секцию [scopes](#scopes)
* **Типы ответов** — выберите `code` для авторизации через токен
* **Типы грантов** — гранты, которые доступны для вашего приложенияю `authorization_code` - для авторизации токеном, `refresh_token` - для обновления токена, `client_credentials` - для доступа к ресурсам клиента.
* **Метод аутентификации запросов**-   — метод, при помощи которого oauth-бекенд будет ожидать получения credential-данных
  * `client_secret_basic` — передача через Authorization заголовок, в случае выбора этого типа аутентификации запросов, вы должны передавать ваши credentials следующим образом: `curl -X POST -d "grant_type=client_credentials" -u "YOUR_CLIENT_ID:YOUR_CLIENT_SECRET" https://talent.kruzhok.org/api/oauth/issue-token/`
  * `client_secret_post` — передача через POST-параметры, в случае выбора этого типа аутентификации запросов, вы должны передавать ваши credentials следующим образом: `curl -X POST -d "grant_type=client_credentials&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET" https://talent.kruzhok.org/api/oauth/issue-token/`
  * `none` — клиент публичный и не имеет client_secret, используется для Authorization Code + PKCE

После получения заполнения формы и создания приложения, вы получите Credentials вашего приложения: 
* `ClientID` — идентификатор приложения, вида `I1ZLvyDbUQl6pzdXXXJaBH4gGqOBUNHMyyyyQqJ8zRKlHtfr`
* `ClientSecret` — секретный ключ приложения, вида `MPzryxT0ar19mAnXXxxxXXXys1pVV44PXOEVKuwYYyYygdTN`
Они необходимы для получения токена, которым ваше приложение будет подписывать запросы к API.

## Получение и обновление токена
Рассмотрим примеры использования различных Flow получения токена.

### Authorization Code Flow
При создании приложения, вы должны указать соответствующий типа грантов (`client_credentials`) в настройках приложения.

Первым шагом, нам нужно запросить у пользователя авторизацию доступа к нашему приложению:
```bash
open https://talent.kruzhok.org/oauth/authorize/?response_type=code\&client_id=YOUR_CLIENT_ID\&redirect_uri=http://localhost/api/return
```
В браузере нажмите на кнопку «Разрешить», после чего вы будет перенаправлены по `redirect_uri` с GET-аргументом `code`: `http://localhost/api/return?code=YOUR_CODE`

Теперь необходимо обменять полученный `YOUR_CODE` на `access_token` и `refresh_token`, выполним запрос на метод `/api/oauth/issue-token/`, передав следующие параметры:

|||
|--|--|
| **client_id** | Идентификатор вашего приложения |
| **client_secret** | Секретный ключ вашего приложения |
| **grant_type** | Тип гранта, передайте  `authorization_code` |
| **redirect_uri** | URI, на который вы запрашивали перенаправление |
| **code** | Секретный код, который вам пришел в GET-аргументах на `redirect_uri`|

```bash
curl -X POST -d "grant_type=authorization_code&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET&redirect_uri=http://localhost/api/return&code=YOUR_CODE" https://talent.kruzhok.org/api/oauth/issue-token/
```
Вы получите ответ вида:
```json
{
    "token_type":"Bearer",
    "access_token":"YOUR_ACCESS_TOKEN",
    "expires_in":864000,
    "refresh_token":"YOUR_REFRESH_TOKEN",
    "grant_type":"authorization_code"
}
```

И с полученным токеном можете осуществить запрос к методу API, например, `/api/user`:
```bash
curl -H "Authorization: Bearer ACCESS_TOKEN" https://talent.kruzhok.org/api/user/
```

В качестве ответа, нам придет следующее:
```json
{
    "id": 1,
    "is_valid": true,
    "adult_confirmed": "",
    "adult_confirm_comment": null,
    "last_login": "2020-09-24T16:39:17.205839+03:00",
    "email": "paramon.paramonov@site.com",
    "first_name": "Парамон",
    "middle_name": "Парамонов",
    "last_name": "Парамонов",
    "country": {
        "id": 2,
        "title": "Российская Федерация"
    },
    "region": {
        "id": 168,
        "title": "Свердловская область",
        "country": 2
    },
    "city": null,
    "city_text": "",
    "sex": "m",
    "birthday": "1911-11-11",
    "is_kd": true,
    "phone": "",
    "about": "",
    "first_grade_year": null,
    "avatar": "https://storage.yandexcloud.net:443/talent-media/user/20200731105520-HNsOHuiTxB.jpeg?AWSAccessKeyId=VAmCfpkzpJLvBXLAh_rR&Signature=cm%2FJtFp7RQqEF%2BCKhcYp506C51w%3D&Expires=1602255035",
    "score": {
        "e": 0.0,
        "p": 0.0,
        "r": 0.0
    }
}
```

Стоит отметить, что полный набор данных по пользователю младше 14 лет возможно только в случае получения `scope:personal_data`.

### Authorization Code Flow with PKCE
Authorization Code Flow with PKCE Flow — это современная альтернатива для Implicit Flow, которая подходит для случае, когда вам необходимо получить `access_token`, но у вас нет `client_secret`, например, в случае, если клиентом является JS-приложение (на клиенте запрещается хранить `client_secret`,  т.к. он может быть получен злоумышленником). Он подходит для мобильных приложений и SPA-сайтов, когда вы не хотите прибегать к использованию бекенда для получения доступа к API.

Как это работает:
1.  Клиент генерирует рандомную строку и хеширует ее ( SHA256 + BASE64URL). Это называется code_verifier, после на основе его генерируется code_challenge, используя code_challenge_method. Дальше Клиент делает запрос на авторизацию (/authorize), включая code_challenge и code_challenge_method.
2.  IDP валидирует запрос на авторизацию, сохраняет code_challenge и code_challenge_method. Если валидация прошла успешно, то клиенту по return url возвращает код в строке запроса
3.  Когда клиенту будет нужен access token, клиент запрашивает токен по адресу /token и в запрос включает code_verifier
4.  IDP валидирует запрос и генерирует code_challenge, используя code_challenge_method на основе присланного code_verifier
5.  IDP сравнивает code_challenge, который пришел во время авторизации и только что сгенерированный на основе code_verifier. Если они совпадают, то IDP выдает access token клиенту.

Для начала, в настройках приложения вам необходимо оставить единственный грант `authorization_code`, а «Метод аутентификации пользователя» установить в значение `none`. В качестве эксперимента, определим следующие значения для PKCE:

|||
|--|--|
|**code_verifer**|iZzU6K55tpTgcobCxB4he2TeE6xGFXFYCEsSv8WQ8SyXjKBu|
|**code_challenge**|ntS_qw7UCqoA9MPY8tO3PrAO1AkpIVYwOmlx-q0Iuec|
|**code_challenge_method**|S256|

Теперь авторизуем наше приложение, передав в URL параметры, такие же, как и в Authorization Code Flow, но с добавлением переменных `code_challenge` и `code_challenge_method`:
```bash
open https://talent.kruzhok.org/oauth/authorize/?response_type=code\&client_id=YOUR_CLIENT_ID\&code_challenge=ntS_qw7UCqoA9MPY8tO3PrAO1AkpIVYwOmlx-q0Iuec\&code_challenge_method=S256\&redirect_uri=http://localhost/api/return
```

В браузере нажмите на кнопку «Разрешить», после чего вы будет перенаправлены по `redirect_uri` с GET-аргументом `code`: `http://localhost/api/return?code=YOUR_CODE`

Теперь необходимо обменять полученный `YOUR_CODE` на `access_token` и `refresh_token`, выполним запрос на метод `/api/oauth/issue-token/`, передав следующие параметры:

|||
|--|--|
| **client_id** | Идентификатор вашего приложения |
| **code_verifier** | ваш `code_verifier`, который мы определили выше |
| **grant_type** | Тип гранта, передайте  `authorization_code` |
| **redirect_uri** | URI, на который вы запрашивали перенаправление |
| **code** | Секретный код, который вам пришел в GET-аргументах на `redirect_uri`|

```bash
curl -X POST -d "grant_type=authorization_code&client_id=YOUR_CLIENT_ID&code_verifier=iZzU6K55tpTgcobCxB4he2TeE6xGFXFYCEsSv8WQ8SyXjKBu&code=YOUR_CODE&redirect_uri=http://localhost/api/return" https://talent.kruzhok.org/api/oauth/issue-token/
```
По сути, вместо `client_secret` мы передаем `code_verifier`, на основании которого OAuth-сервер сверит запрос. Запрос вернет следующий токен:
```json
{
  "token_type":"Bearer",
  "access_token":"YOUR_ACCESS_TOKEN",
  "expires_in":864000,
  "grant_type":"authorization_code",
}
```

### Client Credential
Client Credential Flow позволяет вам осуществлять доступ к методам API без контекста пользователя, непосредственно от имени вашего приложения с соответствующими правами доступа. При создании приложения, вы должны указать соответствующий типа грантов (`client_credentials`) в настройках приложения.

Для получения сервисного ключа доступа необходимо выполнить POST-запрос к `/api/oauth/issue-token/`, передав следующие параметры:

|||
|--|--|
| **client_id** | Идентификатор вашего приложения |
| **client_secret** | Секретный ключ вашего приложения |
| **grant_type** | Тип гранта, передайте  `client_credentials` |

```bash
curl -X POST -d "grant_type=client_credentials&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET" https://talent.kruzhok.org/api/oauth/issue-token/
```
В качестве ответа получим json, содержащий `access_token`, при помощи которого вы можете осуществлять доступ к API-методам:
```json
{"token_type":"Bearer","access_token":"ACCESS_TOKEN","expires_in":864000,"grant_type":"client_credentials"}
```

И с полученным токеном может осуществить запрос к методу API, например, `/api/user`:
```bash
curl -H "Authorization: Bearer ACCESS_TOKEN" https://talent.kruzhok.org/api/user/
```

### Обновление токена
Время жизни `access_token` по умолчанию составляет 10 суток, после этого периода его можно обновить, если вы указали соответствующий тип грантов для вашего приложения. 

Для обновления токена вам нужно выполнить запрос на метод `/api/oauth/issue-token/`, содержащий следующие параметры:
Для получения сервисного ключа доступа необходимо выполнить POST-запрос к [/api/oauth/issue-token/](https://talent.kruzhok.org/api/oauth/issue-token/), передав следующие параметры:

|||
|--|--|
| **client_id** | Идентификатор вашего приложения |
| **client_secret** | Секретный ключ вашего приложения |
| **grant_type** | Тип гранта, передайте `refresh_token` |
| **refresh_token** | refresh_token, который вы получили при первичном запросе токена |

```bash
curl -X POST -d "grant_type=refresh_token&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET&refresh_token=YOUR_REFRESH_TOKEN" https://talent.kruzhok.org/api/oauth/issue-token/
```
После этого, вам в ответе придет обновленные `access_token` и `refresh_token`.

### OpenID Connect (OIDC)
OpenID Connect Flow выглядит так же, как и в случае OAuth. Единственная разница в том, что в первичном запросе используемый конкретный scope — `openid`, — а **Client** в итоге получает как **Access Token**, так и **ID Token** — это особым образом отформатированная строка символов, известная как JSON Web Token или JWT.

Scope `openid` доступен для Flow `Authorization Code Flow` и `Authorization Code Flow with PKCE`. Рассмотрим на примере `Authorization Code Flow`. Для работы вам нужно добавить в `scope` приложения значение `openid`. По сути, вы должны выполнять запросы на авторизацию приложение и получение токена так же, как и в остальных flow, но в параметрах к запросам на `/oauth/authorize/` и `/api/oauth/issue-token/` нужно добавить две дополнительные переменные:

|||
|--|--|
| **sope** | openid |
| **nonce** | Уникальный код, который специфичен каждому запросу |

Первым шагом, нам нужно запросить у пользователя авторизацию доступа к нашему приложению:
```bash
open https://talent.kruzhok.org/oauth/authorize/?response_type=code\&scope=openid\&nonce=$(date +s)\&client_id=YOUR_CLIENT_ID\&redirect_uri=http://localhost/api/return
```
В браузере нажмите на кнопку «Разрешить», после чего вы будет перенаправлены по `redirect_uri` с GET-аргументом `code`: `http://localhost/api/return?code=YOUR_CODE`

Теперь необходимо обменять полученный `YOUR_CODE` на `access_token` и `refresh_token`, выполним запрос на метод `/api/oauth/issue-token/`:
```bash
curl -X POST -d "grant_type=authorization_code&scope=openid&nonce=$(date +s)&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET&redirect_uri=http://localhost/api/return&code=YOUR_CODE" https://talent.kruzhok.org/api/oauth/issue-token/
```

Вы получите ответ вида:
```json

{
     "token_type":"Bearer",
     "access_token":"YOUR_ACCESS_TOKEN",
     "expires_in":864000,
     "scope":"openid",
     "grant_type":"authorization_code",
     "id_token":"eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJodHRwczovL3RhbGVudC5rcnV6aG9rLm9yZyIsImF1ZCI6WyJzNFoyeUlZR2cxYUY2N2tUM3lHejZmWWNCSjY2Vzh1alBocHBnb0hzMGZIVlp4ZjMiXSwiaWF0IjoxNjAyNDMzMzMzLCJleHAiOjE2MDI0MzY5MzMsImF1dGhfdGltZSI6MTYwMjQzMzMxMSwibm9uY2UiOiIxNjAyNDMzMzA5IiwiYXRfaGFzaCI6IktnakdfWEoySXRUVkp1SjFVTDlwN2ciLCJzdWIiOiIxMjQyMTQiLCJlbWFpbCI6ImFkbWluQGRvbWFpbi5jb20iLCJuYW1lIjoi0JDQtNC80LjQvSIsImZhbWlseV9uYW1lIjoi0JDQtNC80LjQvdC-0LIiLCJtaWRkbGVfbmFtZSI6ItCY0LLQsNC90L7QstC40YcifQ.m7laZptpVKTiy8VR59JIRoxU-oS7MKXyiAjHe1wZ1I7I8fvqe6sk7C3UkEQGSmJteUqgQ523vdJ5s3iOS2NOMLVL4xUTUvMynCabisNeFi1YN3i7Ydbq3g9SC70TcjQTFPXqTQN8kNh6WfrwSRE7ZGcqe4g5CGmOuzCbKNqGiQtQYPnGtTyjAdLZl2h_W4YYouD0R2wXkhsJpOKNVc5khhsIJizrYT1py6jW0UlgNqvg7v8r7LcNcByb_AE9qV06NMt6Ru95kqH00DtIKpNYrhm5UVQ194RWyOcCZZgP4h041OHJCu1WRT6HNsak_DBB4Qz1bvgMMo-7skGKUTZMt1p-yqBcjFQXHqwMBkPWMLaGynvgHnVX5orz1jgCP0MDXH3YECYFH4U-aW7r8dvUrTf8FLcM6tmaWeR4tqwgqVlmnpJDYTFJciVTnp3HgZhVm_oonz5aynUECtb-APytwTII-LAo_bPHAIXV2HIeCvfRK3rABPhyrEvvagMMm7NDgqIHL9Wf22-6KeKefzCn3kPj4RdWMAv0M-TCRD6ebxKJ7-af5XwSEuYTqeeYoWAb21x5T819v5ZJ1Gw75iR6C4pnWLxOUiE8PyUv5eQdxxW41h1DuXNw8nb1H7QIs166FtMYoSK7MRed7LP5NSvOlE1vwpJerfUAZJqy_OnVaxc"
}
```

Полный набор данных в `id_token` по пользователю младше 14 лет возможно только в случае получения `scope:personal_data`.

Список публичных ключей, которыми вы можете верифицировать полученный токен, находится здесь:
```bash
https://talent.kruzhok.org/api/oauth/.well-known/jwks.json
```

## Запрос к API 
Полный список доступных методов API содержится здесь — [https://talent.kruzhok.org/api/docs](https://talent.kruzhok.org/api/docs).

Пример вызова метода «Список мероприятий» при помощи `access_token`:
```bash
curl -H "Authorization: Bearer ACCESS_TOKEN" https://talent.kruzhok.org/api/events/
```

Стоит иметь ввиду, что все запросы выполняются либо от `acceess_token` пользоваться в случае Authorization Code Flow, и в таком случае, ресурсы, которые будет возвращать API, будут доступны этому пользователю, либо, в случае Client Credential Flow, они будут доступны пользователю, которому принадлежит приложение, от ключей которого выполняются запросы.

### Пагинация
Пагинация реализована по моделе [limit/offset](https://www.django-rest-framework.org/api-guide/pagination/#limitoffsetpagination).  Например:
```
GET https://api.example.org/accounts/?limit=100&offset=400
```

Вернет результат вида:
```json
HTTP 200 OK
{
    "count": 1023,
    "next": "https://api.example.org/accounts/?limit=100&offset=500",
    "previous": "https://api.example.org/accounts/?limit=100&offset=300",
    "results": [
       …
    ]
}
```

## Права доступа
@todo

## Примеры
Примеры реализации разных flow авторизации на python:
* [Authorization Code Flow](https://github.com/kruzhok-team/talent-api-examples/blob/master/examples/authorization_code_flow.py)
* [Authorization Code Flow with PKCE and OIDC](https://github.com/kruzhok-team/talent-api-examples/blob/master/examples/authorization_code_flow_with_pkce.py)
* [Client Credential Flow](https://github.com/kruzhok-team/talent-api-examples/blob/master/examples/client_credential.py)

## @todo
- eсли пользователь единожды авторизовал приложение в интерфейсе, то это не мешало бы запомнить и не спрашивать у него каждый раз апрув.
- реализовать роуты
  - /.well-known/openid-configuration (возможно)