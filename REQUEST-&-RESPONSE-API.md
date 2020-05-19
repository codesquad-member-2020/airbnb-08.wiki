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
| lowestPrice | Double | 최저 요금 |
| highestPrice | Double | 최고 요금 |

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

## PUT /api/main/dates
머무르는 날짜 입력

### REQUEST BODY
```json
{
	"checkInDate" : "2020-05-23",
	"checkOutDate" : "2020-05-24"
}
```

### RESPONSE BODY
없음

## PUT /api/main/guests
머무르는 인원 입력

### REQUEST BODY
```json
{
	"numberOfAdults" : 1,
	"numberOfKids" : 0,
	"numberOfBabies" : 0
}
```

- 세 가지 필드 중  없는 필드는 0으로 인식
어린이, 유아가 아무도 없다면 
```json
{
	"numberOfAdults" : 1
}
```

만 보내도 된다

### RESPONSE BODY
없음

## GET /api/main/budget
해당 날짜의 요금 통계 출력

### Parameters
| 변수명 | 타입 | 설명 |
|--|--|--|
| todayDate | String | 오늘날짜 |

### RESPONSE BODY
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

## PUT /api/main/budget 
방의 최저 요금, 최고 요금 입력

### REQUEST BODY
```json
{
	"lowestPrice" : 100.00,
	"highestPrice" : 200.00
}
```

### RESPONSE BODY
없음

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