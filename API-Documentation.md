# API 명세
> iOS Project Manager API Documentation
<br/>
base_url : http://pm-ggoglru.herokuapp.com/
<br/>

## 할 일 목록 불러오기 
| Path            | Method | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| `/things` | GET    | 할 일 목록                               |

### Response
| 파라미터      | 타입 | 설명 |       |
|-----------------|--------|-------------------------|-----------------------------------------|
| `id` | Number    | 불러올 일의 고유한 id 값 |  |
| `title` | String    | 불러올 일의 제목 |  |
| `description` | String    | 불러올 일의 세부내용 | optional |
| `due_date` | Number   | 불러올 일의 기한(unix_timestamp) | optional |
| `updated_at` | Number   | 불러올 일의 수정된 날짜 |   |

### Response Sample Code
```json
[
        {
            "state": "todo",
            "list": [
                {
                    "id": 1,
                    "title": "UML 작성하기",
                    "description": "UML은 Application의 구조를 표현하고 의사를 전달하는데 아주 훌륭한 도구입니다.\n UML을 작성해 봅시다.",
                    "due_date": 1611523563.719116,
                    "updated_at": 1611523563.719116,
                },
                {
                    "id": 3,
                    "title": "밥 먹기",
                    "description": "영양가 있고 맛있는 밥을 먹읍시다.",
                    "due_date": 1253243563.234236,
                    "updated_at": 1611523563.719116,
                }
            ]
        },
        {
            "state": "doing",
            "list": [
                {
                    "id": 2,
                    "title": "API 설계하기",
                    "description": null,
                    "due_date": 1611523563.719116,
                    "updated_at": 1611523563.719116,
                }
            ]
        },
        {
            "state": "done",
            "list": []
        }
]
```
<br/>

## 할 일 추가하기
| Path    | Method | Description      |                                                                  |
|---------|--------|------------------|------------------------------------------------------------------|
| `/things` | POST   | 할 일 추가하기    | default state="todo" |

### Request
| 파라미터      | 타입 | 필수여부 | 설명 |
|-----------------|--------|-------------------------|-----------------------------------------|
| `title` | String    | Y  | 추가할 일의 제목 |
| `description` | String    | N  | 추가할 일의 세부내용 |
| `due_date` | Number | N | 추가할 일의 기한, unix_timestamp |

### Response Sample Code
추가 성공시 201 Created

추가 실패( title 없이 추가 요청할 때 )
```json
400 Bad Request
{
    "error": true,
    "reason": "title is required"
}
```

추가 실패( title 이 500자 넘어간 경우 )
```json
400 Bad Request
{
    "error": true,
    "reason": "title is greater than maximum of 500 character(s)"
}
```

추가 실패( description이 1000자가 넘어간 경우 )
```json
400 Bad Request
{
    "error": true,
    "reason": "description is greater than maximum of 1000 character(s)"
}
```

<br/>

## 할 일 수정하기

| Path       | Method | Description |
|------------|--------|-------------|
| `/things/:id` | PATCH  | 할 일 수정하기 |

### Request
| 파라미터        | 타입    | 필수여부 | 설명 |
|---------------|--------|---|-----|
| `title`       | String | N | 수정할 일의 제목 |
| `description` | String | N | 수정할 일의 세부내용 |
| `due_date`     | Number | N | 수정할 일의 기한   |
| `state`       | String | N | 수정할 일의 현재 상태 |

### Response Sample Code
수정 성공 204 No Content

수정 실패( 유효하지 않은 id 값 - type 이 integer 가 아님 )
```json
400 Bad Request
{
    "error": true,
    "reason": "Id is not integer"
}
```

수정 실패 ( 유효하지 않은 id 값 - 없는 id )
```json
404 Not Found
{
    "error": true,
    "reason": "Not Found"
}
```

수정 실패 (유효하지 않은 state 값)
```json
400 Bad Request
{
    "error": true,
    "reason": "state is not todo, doing, or done"
}
```

수정 실패( title 이 500자 넘어간 경우 )
```json
400 Bad Request
{
    "error": true,
    "reason": "title is greater than maximum of 500 character(s)"
}
```

수정 실패( description이 1000자가 넘어간 경우 )
```json
400 Bad Request
{
    "error": true,
    "reason": "description is greater than maximum of 1000 character(s)"
}
```
<br/>

## 할 일 삭제하기
| Path            | Method | Description |
|-----------------|--------|-------------|
| `/things/:id`    | DELETE | 할 일 삭제하기 |

### Response Sample Code
삭제 성공 204 No Content

삭제 실패( 유효하지 않은 id 값 - type 이 integer 가 아님 )
```json
400 Bad Request
{
    "error": true,
    "reason": "Id is not integer"
}
```

삭제 실패 (유효하지 않은 id 값 - 없는 id )
```json
404 Not Found
{
    "error": true,
    "reason": "Not Found"
}
```