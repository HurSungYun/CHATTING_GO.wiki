# CHATROOM

* String : id

* String : title

* []*User : members

* Long : numOfMsg

* []Msg : asdfs // 일정 갯수만 저장

## Public Methods

* Join ( params : User )

* Leave ( params : User ) // 실제로 언제 Leave 시킬 진 모르겠다.

* getMessage ( params : Message ) // Message를 실제로 받는다.

* getOlderMessage ( params : time.Time, offset )

