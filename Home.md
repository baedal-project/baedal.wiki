<h2 align="center"><b>최종 프로젝트</b></h2>

<h4 align="center">📆 2022.11.04 ~ 2022.12.16</h4>
<br>

---

<br>
<h3 align="center"><b>🛠 Tech Stack 🛠</b></h3>
<p align="center">
<img src="https://img.shields.io/badge/Spring-6DB33F?style=for-the-badge&logo=github&logoColor=white">
<img src="https://img.shields.io/badge/github-181717?style=for-the-badge&logo=github&logoColor=white">
<img src="https://img.shields.io/badge/linux-FCC624?style=for-the-badge&logo=linux&logoColor=black">
<img src="https://img.shields.io/badge/aws-232F3E?style=for-the-badge&logo=aws&logoColor=white">
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=Docker&logoColor=white">

---

## apis
| 멤버 | 음식점 | 메뉴 | 평점 | 주문 | 
| :--------: | :--------: | :--------: | :--------: | :--------: |
| [member](#member) | [store](#store) | [item](#item) | [likes](#likes) | [order](#order) |

---

## member
| Members | Descriptions |
|--|--|
| **POST** /api/members/signup | [회원가입](#회원가입-post-apimemberssignup) | 
| **GET** /api/members | [유저전체조회](#유저전체조회-get-apimembers) | 
| **GET** /api/members/{id} | [유저상세조회](#유저상세조회-get-apimembersid) |

## store
| Stores | Descriptions |
|--|--|
| **GET** /api/stores | [전체 상점 조회](#전체상점조회-get-apistores) | 

## order
| Orders | Descriptions |
|--|--|
| **POST** /api/orders | [주문](#주문-post-apiorders) | 
| **GET** /api/orders | [주문전체조회](#주문전체조회-get-apiorders) | 
| **GET** /api/orders/{orderId} | [주문상세조회](#주문상세조회-get-apiordersorderid) | 


## Likes
| Likes | Descriptions |
|--|--|
| **POST** /api/likes | [평점](#평점-post-apilikes) | 

### 회원가입 POST /api/members/signup
- 이름과 주소를 입력해 회원가입 합니다.

**Request**
```
{
  "name": "string",
  "address": "string"
}
```
**Response**
```
{
    "success": true,
    "data": {
        "id": 1,
        "name": "string",
        "address" : "string"
        "createdAt": "2022-10-27T04:04:23.824361179",
        "modifiedAt": "2022-10-27T04:04:23.824361179"
    },
    "error": null
}
```

### 유저전체조회 GET /api/members
- 유저전체를 보여줍니다.

**Response**
```
{
    "success": true,
    "data": {
        "id": 1,
        "name": "string",
        "address" : "string"
        "createdAt": "2022-10-27T04:04:23.824361179",
        "modifiedAt": "2022-10-27T04:04:23.824361179"
    },
    {
        "id": 2,
        "name": "string",
        "address" : "string"
        "createdAt": "2022-10-27T04:04:23.824361179",
        "modifiedAt": "2022-10-27T04:04:23.824361179"
    }
    "error": null
}
```

### 유저상세조회 GET /api/members/{id}
- 한명의유저를 상세조회합니다.

**Response**
```
{
    "success": true,
    "data": {
        "id": 1,
        "name": "string",
        "address" : "string"
        "createdAt": "2022-10-27T04:04:23.824361179",
        "modifiedAt": "2022-10-27T04:04:23.824361179"
    },
    "error": null
}
```

### 전체상점조회 GET /api/stores
- 상점 전체를 보여줍니다.

**Response**
```
{
    "success": true,
    "data": [
        {
            "createdAt": "2022-11-18T22:25:32.570953",
            "modifiedAt": "2022-11-18T22:25:32.570953",
            "id": 1,
            "name": "명동왕족",
            "address": "jecheon-si",
            "category": "JOCKBAL",
            "avgStar": 0.0,
            "items": [
                {
                    "createdAt": "2022-11-18T22:25:44.445495",
                    "modifiedAt": "2022-11-18T22:25:44.445495",
                    "orderHasItems": [
                        {
                            "amount": 0,
                            "id": 1
                        },
                        {
                            "amount": 3,
                            "id": 2
                        },
                        {
                            "amount": 3,
                            "id": 3
                        }
                    ]
                },
                {
                    "createdAt": "2022-11-18T22:25:44.462958",
                    "modifiedAt": "2022-11-18T22:25:44.462958",
                    "orderHasItems": [
                        {
                            "amount": 3,
                            "id": 4
                        }
                    ]
                }
            ],
            "likes": []
        }
}
```

## 주문 생성 POST /api/orders
- 주문을 생성합니다.

**Request**
```
{
    "storeId":1,
    "itemId":[1,2],
    "memberId":1,
    "amount":3
}
```
**Response**
```
{
    "success": true,
    "data": {
        "storeId": 1,
        "itemId": [
            1,
            2
        ],
        "amount": 3,
        "memberId": null,
        "createdAt": "2022-11-18T22:27:04.98856",
        "modifiedAt": "2022-11-18T22:27:04.98856"
    },
    "error": null
}
```

## 주문 전체 조회 GET /api/orders
- 주문 전체를 보여줍니다.

**Response**
```
{
    "success": true,
    "data": [
        {
            "createdAt": "2022-11-18T22:26:26.548063",
            "modifiedAt": "2022-11-18T22:26:26.548063",
            "orderHasItems": [
                {
                    "amount": 0,
                    "id": 1
                }
            ]
        },
        {
            "createdAt": "2022-11-18T22:26:37.41435",
            "modifiedAt": "2022-11-18T22:26:37.41435",
            "orderHasItems": [
                {
                    "amount": 3,
                    "id": 2
                }
            ]
        },
        
    "error": null
}
```

## 주문 전체 조회 GET /api/orders
- 주문을 생성합니다.

**Response**
```
{
    "success": true,
    "data": [
        {
            "createdAt": "2022-11-18T22:26:26.548063",
            "modifiedAt": "2022-11-18T22:26:26.548063",
            "orderHasItems": [
                {
                    "amount": 0,
                    "id": 1
                }
            ]
        },
        {
            "createdAt": "2022-11-18T22:26:37.41435",
            "modifiedAt": "2022-11-18T22:26:37.41435",
            "orderHasItems": [
                {
                    "amount": 3,
                    "id": 2
                }
            ]
        },
        
    "error": null
}
```

## 주문 상세 조회 GET /api/orders/{ordersId}
- 주문 상세를 보여줍니다.

**Response**
```
{
    "success": true,
    "data": {
        "createdAt": "2022-11-18T22:26:26.548063",
        "modifiedAt": "2022-11-18T22:26:26.548063",
        "orderHasItems": [
            {
                "amount": 0,
                "id": 1
            }
        ]
    },
    "error": null
}
```

## 평점 입력 POST /api/likes
- 가게에 대한 평점을 입력합니다.
- Response의 data는 random하게 생성된 평점을 의미합니다.

**Request**
```
{
    "memberId":1,
    "storeId":1
}
```
**Response**
```
{
    "success": true,
    "data": 3,
    "error": null
}
```








