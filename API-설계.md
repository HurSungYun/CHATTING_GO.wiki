# /

처음에 접속하는 곳. 접속할 때 ID 를 받는다. 그 후 /chat 으로 redirection.

# /chat

채팅방의 리스트를 보여준다.

# /chat/:id

실제 채팅이 이루어지는 곳 PUSH 를 써야 하는데 어떻게 쓸 지 모르겠다.

# /chat/:id/say

새로 채팅방을 만들어서 /chat/:id 로 redirection 된다. delete 의 경우에는 member 가 하나도 없어질 경우 자동 delete 된다.