# /

처음에 접속하는 곳. session이 존재하면 /chat 으로 redirection 되고, 존재하지 않으면 /register 로 redirection 된다.

# /register

ID 를 입력받음. ID를 입력하고 전송하면 ID 및 Session 이 만들어진다.

# /chat

채팅으로 연결함. 존재하는 방 중 random 한 방에 redirection 된다.

# /chat/:id

실제 채팅이 이루어지는 곳 PUSH 를 써야 하는데 어떻게 쓸 지 모르겠다.

# /chat/create

새로 채팅방을 만들어서 /chat/:id 로 redirection 된다. delete 의 경우에는 member 가 하나도 없어질 경우 자동 delete 된다.