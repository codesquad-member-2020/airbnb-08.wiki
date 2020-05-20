## GET /api/main
메인 화면 출력

### Parameters 
파라미터가 없다면 모든 결과 출력

| 변수명 | 타입 | 설명 |
|--|--|--|
| checkInDate | String | 체크인 날짜 |
| checkOutDate | String | 체크아웃 날짜 |
| numberOfAdults | Integer | 어른의 수 |
| numberOfKids | Integer | 어린이의 수 |
| numberOfBabies | Integer | 유아의 수 |
| lowestPrice | Integer | 최저 요금 |
| highestPrice | Integer | 최고 요금 |

### RESPONSE BODY
```json
{
    "reservationDate": {
        "checkInDate": "2019-01-22",
        "checkOutDate": "2019-01-23"
    },
    "guest": {
        "numberOfAdults": 1,
        "numberOfKids": 0,
        "numberOfBabies": 0
    },
    "budget": {
        "lowestPrice": 100.0,
        "highestPrice": 500.0
    },
    "numberOfHotels": 2,
    "hotel": [
        {
            "hotelId": 1,
            "hotelName": "Downtown Harbourfront Private Room",
            "country": "Canada",
            "reviewScoresRating": 100,
            "price": {
                "originPrice": 470.0,
                "salesPrice": 423.0,
                "totalPrice": 423.0
            },
            "medias": [
                "https://a0.muscache.com/im/pictures/11780344/141c2c88_original.jpg?aki_policy=large"
            ],
            "badge": "슈퍼 호스트",
            "reserved": true
        },
        {
            "hotelId": 2,
            "hotelName": "Beautiful home in amazing area!",
            "country": "Canada",
            "reviewScoresRating": 97,
            "price": {
                "originPrice": 100.0,
                "salesPrice": 100.0,
                "totalPrice": 100.0
            },
            "medias": [
                "https://a0.muscache.com/im/pictures/11780344/141c2c88_original.jpg?aki_policy=large"
            ],
            "badge": "",
            "reserved": true
        }
    ]
}
```

## GET /api/main/budget
해당 날짜의 요금 통계 출력

### Parameter
| 변수명 | 타입 | 설명 |
|--|--|--|
| checkInDate | String | 체크인 날짜 |
| checkOutDate | String | 체크아웃 날짜 |

### Response Body
```json
{
    "lowestPrice": 55.0,
    "highestPrice": 427.0,
    "averagePrice": 153.33,
    "prices": [
        55.0,
        67.0,
        72.0,
        100.0,
        199.0,
        427.0
    ]
}
```

## GET /api/main/reservations
선택한 방의 가격 출력 

### Parameters

| 변수명 | 타입 | 설명 |
|--|--|--|
| roomId | Long | 방 Id |
| checkInDate | String | 체크인 날짜 |
| checkOutDate | String | 체크아웃 날짜 |
| numberOfAdults | Integer | 어른의 수 |
| numberOfKids | Integer | 어린이의 수 |
| numberOfBabies | Integer | 유아의 수 |

### RESPONSE BODY
```json
{
    "bill": {
        "salesPrice": 423.0,
        "lengthOfStay": 1.0,
        "priceWithoutFee": 423.0,
        "cleaningFee": 85.0,
        "securityDeposit": 250.0,
        "priceWithFee": 758.0
    },
    "reply": {
        "numberOfReviews": 2,
        "reviewScoresRating": 100
    }
}
```
## POST /api/main/reservations
선택한 방 예약

### Parameters
| 변수명 | 타입 | 설명 |
|--|--|--|
| roomId | Long | 방 Id |
| checkInDate | String | 체크인 날짜 |
| checkOutDate | String | 체크아웃 날짜 |
| numberOfAdults | Integer | 어른의 수 |
| numberOfKids | Integer | 어린이의 수 |
| numberOfBabies | Integer | 유아의 수 |

### RESPONSE BODY
없음