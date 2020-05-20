### API Document
| URL | 메소드 | 설명 | 성공 응답 코드 |
|--|--|--|:--:|
| ~/api/main/dates~ | PUT | 머무르는 날짜 입력 | 204 |
| ~/api/main/guests~ | PUT | 머무르는 인원 입력 | 204 |
| ~/api/main/price~ | PUT | 최저 요금, 최고 요금 입력 | 204 |

### Request & Response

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