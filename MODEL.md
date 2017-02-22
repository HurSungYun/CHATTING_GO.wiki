# USER

* String : nick

* String : roomId

_room 은 base64 인코딩이든 뭐든 INT보다 큰 값을 할 계획이다. INT 는 너무 작다._

# Message

* String : chatroom

* String : nick

* String : Message

* 몰라 : TimeStamp

# CHATROOM

* String : id

* String : title

* []*User : members  // Hash 를 쓸 필요가 있을까?

* Long : numOfMsg

* []Msg : asdfs // 일정 갯수만 저장

## 기타

```여기서 문제점 -> message를 어떻게 구조화하지```

```Redis 저장은 sorted set 에 timestamp 기준으로. 검색은 timestamp, offset```