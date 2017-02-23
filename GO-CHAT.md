Golang 으로 만드는 채팅 서버

## SPEC

1. HTTP 사용 (HTTP/2 사용할지는 결정 안함)

2. 채팅방 생성 / 조인 기능

3. 채팅 기록 저장 ( 나갔다 들어와도 채팅 기록 유지, 저장에는 REDIS 사용 )

4. POLLING 사용 금지 (HTTP/2 PUSH 사용) [참고](https://en.wikipedia.org/wiki/HTTP/2_Server_Push)

5. USER REGISTER 는 필요없음. 그냥 ID 만 치면 들어갈 수 있도록