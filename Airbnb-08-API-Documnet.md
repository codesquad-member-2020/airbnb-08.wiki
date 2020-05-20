# Airbnb-08 API Documnet
## API
| URL | 메소드 | 설명 | 성공 응답 코드 |
|--|--|--|:--:|
| /api/main| GET | 메인 화면 출력 | 200 |
| /api/main/price | GET | 해당 날짜의 요금 통계 출력 | 200 |
| /api/main/reservations | GET | 선택한 방의 가격 출력 | 200 |
| /api/main/reservations | POST | 선택한 방 예약 | 201 |
| ~/api/main/dates~ | PUT | 머무르는 날짜 입력 | 204 |
| ~/api/main/guests~ | PUT | 머무르는 인원 입력 | 204 |
| ~/api/main/price~ | PUT | 최저 요금, 최고 요금 입력 | 204 |

## [REQUEST & RESPONSE](https://github.com/codesquad-member-2020/airbnb-08/wiki/REQUEST-&-RESPONSE-API)