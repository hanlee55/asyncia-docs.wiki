# API reference

# Type: OpenAi API

`POST https://api.asyncia.com/v1/api/request/`

- `https://api.asyncia.com/v1/api/request/`으로 `post`요청을 보내 호출합니다.

## Request header

### apikey

Type: string

asyncia API key를 입력합니다.

## Request body

### apikey

Type: string

OpenAi의 API Key 입니다.

#### Example value

`"sk-00000000000000000000000000000000"`

### model

Type: string

OpenAI 요청 방식과 동일합니다.

https://platform.openai.com/docs/api-reference/chat/create#chat/create-model

#### Example value

`"gpt-3.5-turbo"`

### messages

Type: array

OpenAI 요청 방식과 동일합니다.

https://platform.openai.com/docs/api-reference/chat/create#chat/create-messages

#### Example value

`[{"role": "user", "content": "Hello? How are you"}]`

### option (Optional)

Type: Object, Dict

OpenAi API에서 Request body로 넣을 수 있지만 위에 나열되어 있지 않는 항목을 {key(파라미터명): value (파라미터에 대한 값)} 형태로 전달합니다.


단, 다음 파라미터는 사용할 수 없습니다
+ stream

#### Example

```
"option": {
    "temperature": 0.2,
    "top_p": 0.5,
}
```

### userdata (Optional)

Type: array

Webhook으로 처리 결과를 받을 때 돌려받을 body data를 지정할 수 있습니다.

단, 3개까지만 가능하며 초과시 오류가 반환 됩니다.

또한, 정해져 있는 길이를 초과할 시 오류가 반환 됩니다.


#### Example

`"userdata" = [["body_key1", "value1"], ["body_key2","value2"], ["body_key3", "value3"]]`

### userheader (Optional)

userdata 와 동일하지만 해당 값을 header로 보냅니다.

#### Example

`"userheader" = [["header_key1", "value1"], ["header_key2","value2"], ["header_key3", "value3"]]`

## Request Example

### Python

```python
import requests
requests.post('https://api.asyncia.com/v1/api/request/', json={
    "apikey": "<OpenAi API KEY>",
    "option": {
        "temperature": 0.2,
        "top_p": 0.5,
    },
    "messages" :[{"role": "user", "content": "안녕하세요? 기분이 어때요?"}],
    "userdata": [["body_key1", "value1"], ["body_key2","value2"], ["body_key3", "value3"]],
    "userheader": [["header_key1", "value1"], ["header_key2","value2"], ["header_key3", "value3"]],
    }, headers={"apikey": "<Asyncia API KEY>"}
)
```