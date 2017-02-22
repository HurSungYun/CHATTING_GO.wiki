# USER

* String : id

* String : session

* String : roomId

_room 은 base64 인코딩이든 뭐든 INT보다 큰 값을 할 계획이다. INT 는 너무 작다._

# CHATROOM

* String : roomId

* []String : members

* Long : numOfMsg

```여기서 문제점 -> message를 어떻게 구조화하지```