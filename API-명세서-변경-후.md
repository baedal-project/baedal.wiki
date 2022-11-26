## API 명세서
멤버 | 음식점 | 메뉴 | 평점 | 주문 | 
| :--------: | :--------: | :--------: | :--------: | :--------: |
| [member](#member)| [store](#store) | [item](#item) | [likes](#likes) | [order](#order) | 

---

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
| **POST** /api/likes | [평점](#평점-입력-post-apilikes) | 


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

### 주문 생성 POST /api/orders
- 주문을 생성합니다.

**Request**
```
{
    "storeId":1,
    "itemId":[1,2],
    "memberId":1,
    "amount":[5,3]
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
        "amount": [
            5,
            3
        ],
        "memberId": 1,
        "createdAt": "2022-11-19T02:54:55.524188",
        "modifiedAt": "2022-11-19T02:54:55.524188"
    },
    "error": null
}
```

### 주문 전체 조회 GET /api/orders
- 주문 전체를 보여줍니다.

**Response**
```
{
    "success": true,
    "data": [
        {
            "storeId": 1,
            "storeName": "명동왕족",
            "itemName": "족발",
            "itemId": 1,
            "amount": 5,
            "itemPrice": 1500,
            "memberId": 1,
            "memberName": "yeongmin1",
            "createdAt": "2022-11-24T21:41:38.243895"
        },
        {
            "storeId": 2,
            "storeName": "오향족발",
            "itemName": "족발",
            "itemId": 3,
            "amount": 4,
            "itemPrice": 2500,
            "memberId": 1,
            "memberName": "yeongmin1",
            "createdAt": "2022-11-24T21:41:38.243895"
        },
        {
            "storeId": 1,
            "storeName": "명동왕족",
            "itemName": "족발",
            "itemId": 1,
            "amount": 5,
            "itemPrice": 1500,
            "memberId": 1,
            "memberName": "yeongmin1",
            "createdAt": "2022-11-24T22:33:25.020768"
        },
        {
            "storeId": 2,
            "storeName": "오향족발",
            "itemName": "족발",
            "itemId": 3,
            "amount": 4,
            "itemPrice": 2500,
            "memberId": 1,
            "memberName": "yeongmin1",
            "createdAt": "2022-11-24T22:33:25.020768"
        },
        {
            "storeId": 1,
            "storeName": "명동왕족",
            "itemName": "족발",
            "itemId": 1,
            "amount": 5,
            "itemPrice": 1500,
            "memberId": 1,
            "memberName": "yeongmin1",
            "createdAt": "2022-11-24T23:10:27.477935"
        },
        {
            "storeId": 1,
            "storeName": "명동왕족",
            "itemName": "족발",
            "itemId": 2,
            "amount": 4,
            "itemPrice": 1500,
            "memberId": 1,
            "memberName": "yeongmin1",
            "createdAt": "2022-11-24T23:10:27.477935"
        },
        {
            "storeId": 1,
            "storeName": "명동왕족",
            "itemName": "족발",
            "itemId": 1,
            "amount": 5,
            "itemPrice": 1500,
            "memberId": 1,
            "memberName": "yeongmin1",
            "createdAt": "2022-11-24T23:10:31.780769"
        },
        {
            "storeId": 1,
            "storeName": "명동왕족",
            "itemName": "족발",
            "itemId": 2,
            "amount": 4,
            "itemPrice": 1500,
            "memberId": 1,
            "memberName": "yeongmin1",
            "createdAt": "2022-11-24T23:10:31.780769"
        },
        {
            "storeId": 1,
            "storeName": "명동왕족",
            "itemName": "족발",
            "itemId": 1,
            "amount": 5,
            "itemPrice": 1500,
            "memberId": 1,
            "memberName": "yeongmin1",
            "createdAt": "2022-11-24T23:11:23.91337"
        },
        ...
    ],
    "error": null
}
```

### 주문 상세 조회 GET /api/orders/{ordersId}
- 주문 상세를 보여줍니다.

**Response**
```
{
    "success": true,
    "data": [
        {
            "storeId": 1,
            "storeName": "명동왕족",
            "itemName": "족발",
            "itemId": 1,
            "amount": 5,
            "itemPrice": 1500,
            "memberId": 1,
            "memberName": "yeongmin1",
            "createdAt": "2022-11-24T21:41:38.243895"
        },
        {
            "storeId": 2,
            "storeName": "오향족발",
            "itemName": "족발",
            "itemId": 3,
            "amount": 4,
            "itemPrice": 2500,
            "memberId": 1,
            "memberName": "yeongmin1",
            "createdAt": "2022-11-24T21:41:38.243895"
        }
    ],
    "error": null
}
```

### 평점 입력 POST /api/likes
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


