Welcome to the daily-report-back wiki!
### 2023-06-15
* DB board_data 테이블에 image(CLOB) 추가하여 Board DTO, Board 등 수정, CLOB 1MB 이상이기 때문에 max size 조정 (기본설정: 1MB)

### 2023-06-16
* Comment DTO 에서 @Builder 주석처리, board_id 변수 추가
* `incompatible types: int cannot be converted to String 에러 발생 `
`원인: @Builder` `해결: @Builder 주석처리 `