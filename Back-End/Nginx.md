> **적은 수의 프로세스로 수많은 연결을 처리하는 이벤트 기반 웹 서버 ( = 리버스 프록시)**
> <table_of_contents/>
## Nginx란?
---
> - 클라이언트와 앱 서버(Spring, FastAPI 등) **사이**에서 요청을 대신 받아주는 서버이다.
> - 정적 파일 응답, HTTPS 처리, 로드 밸런싱처럼 **비즈니스 로직이 아닌 일**을 앱 서버 대신 해준다. → 앱 서버는 로직에만 집중할 수 있다.
> > **Nginx가 왜 나왔냐?**
> 기존 서버는 연결 하나에 프로세스나 스레드 하나를 붙였다. 그래서 동시 연결이 1만 개쯤 되면 버티지 못했다. ( = **C10K 문제**)
> → 이걸 **이벤트 기반 구조**로 해결하려고 나온 것이 Nginx다.
## 왜 이벤트 기반인가?
---
> - 서버가 요청 하나를 처리하는 시간은 대부분 **일하는 시간이 아니라 기다리는 시간**이다.
> - Nginx는 데이터를 받아서 넘기는 일이 대부분이라 CPU는 거의 안 쓰고, 앱 서버의 응답과 네트워크를 기다린다.
> > **ex**
> 요청 하나에 100ms가 걸리는데, 그중 CPU가 일하는 시간은 0.1ms라고 가정하자.
> 스레드가 끝까지 기다리면 스레드 하나는 1초에 **10개**밖에 처리하지 못한다. 1초에 1만 개를 받으려면 스레드가 **1,000개** 필요하다.
> → 그런데 이 1,000개는 99.9%의 시간 동안 **아무 일도 안 하고 기다리기만** 한다.
```c
// 스레드 방식 : 연결마다 스레드 하나
void handle(conn) {
    read(conn);           // 요청이 올 때까지 멈춤
    write(app);           // 앱 서버로 전달
    read(app);            // 응답이 올 때까지 멈춤  ← 대부분의 시간
    write(conn);          // 클라이언트에게 전송
}
```
                                                                                           🔻
```c
// 이벤트 방식 : Worker 하나가 모든 연결을 처리
while (true) {
    events = epoll_wait();          // 준비된 연결들만 받아옴
    for (e : events) {
        e.handler(e.conn);          // 지금 할 수 있는 만큼만 하고 바로 돌아옴
    }
}
```
> - 스레드 방식은 **"어디까지 했는지"를 스레드의 스택이 기억**한다. 그래서 기다리는 동안에도 스레드를 놓아줄 수 없다.
> - 이벤트 방식은 **"어디까지 했는지"를 연결 객체에 저장**한다. ( = 상태 머신) 그래서 Worker는 그 연결을 두고 다른 연결로 갈 수 있다.
> - 연결마다 드는 비용이 스레드 하나에서 **작은 객체 하나**로 줄어들고, 스레드를 번갈아 실행하는 **컨텍스트 스위칭**도 줄어든다.
> 그런데 여기서 의문이 들 수 있다. - "**Worker는 하나인데 어떻게 여러 업무를 처리하지?**"
	→ 동시에 하는 것이 아니라, **A가 기다리는 시간에 B의 일을 끼워 넣는 것**이다.
```plain text
A 요청 도착  →  A를 앱 서버로 전달  →  A의 다음 할 일을 '응답 받기'로 저장
B 요청 도착  →  B를 앱 서버로 전달  →  B의 다음 할 일을 '응답 받기'로 저장
A 응답 도착  →  저장된 할 일 확인   →  A에게 전송
B 응답 도착  →  저장된 할 일 확인   →  B에게 전송
```
> - Worker 하나는 한순간에 한 가지 일만 한다. → **병렬성이 아니라 동시성**
> - 진짜 병렬 처리는 Worker를 **CPU 코어 수만큼** 띄워서 얻는다.
> - 같이 보면 좋은 개념 : [동기/비동기 & 블로킹/논블로킹](https://app.notion.com/p/2f93b7994291803bb718fc11687a9937)
## epoll
---
> - 수많은 연결 중 **어떤 연결이 준비됐는지 커널이 알려주는** Linux의 기능이다.
> - Linux에서 소켓은 **fd(파일 디스크립터)**라는 번호로 다룬다. epoll에는 이 fd를 등록한다.
> > **epoll이 왜 필요하냐?**
> 연결이 1만 개 있을 때 Worker가 "데이터 왔어?"를 하나씩 물어보면, 대부분 "아니"라서 CPU만 낭비한다.
> 기존의 select / poll이 이 방식이다. 호출할 때마다 **전체 목록을 넘기고 전부 훑는다.**
> → epoll은 목록을 **커널에 한 번만 등록**해두고, **준비된 것만** 돌려받는다.
### 커널 안의 구조
> - epoll은 커널 안에 목록을 2개 가지고 있다.
> > **관심 목록 (interest list)** : 감시할 fd 전체. **레드-블랙 트리**라서 1만 개가 있어도 추가 / 삭제가 빠르다.
> **준비 목록 (ready list)** : 지금 읽거나 쓸 수 있는 fd만. **연결 리스트**라서 그대로 꺼내면 된다.
> - **epoll_create** → 두 목록을 만든다.
> - **epoll_ctl** → 관심 목록에 fd를 추가 / 수정 / 삭제한다.
> - **epoll_wait** → 준비 목록에 있는 것을 가져온다. 비어 있으면 잠든다. ( = CPU를 쓰지 않음)
### 데이터가 도착하면
> 1. 네트워크 카드가 패킷을 메모리에 쓰고, CPU에 **인터럽트**로 알린다.
> 2. 커널의 TCP 스택이 데이터를 해당 **소켓의 수신 버퍼**에 넣는다.
> 3. 소켓에 미리 걸어둔 **콜백**이 실행되어 그 fd를 준비 목록에 넣는다.
> 4. epoll_wait에서 자고 있던 Worker가 깨어나 준비 목록을 받는다.
> → 핵심은 3번이다. Worker가 찾아다니는 것이 아니라 **데이터가 도착한 소켓이 스스로 목록에 올라간다.** 그래서 전체 연결 수가 아니라 **준비된 연결 수**만큼만 일한다.
### Non-blocking과 같이 써야 하는 이유
> - epoll은 "준비됐다"고 알려줄 뿐, **얼마나 읽을 수 있는지는 보장하지 않는다.**
> - Blocking 소켓이면 데이터를 다 읽고 한 번 더 read 하는 순간 Worker가 멈춘다. → 그 Worker가 맡은 **수천 개의 연결이 같이 멈춘다.**
> - Non-blocking 소켓은 읽을 것이 없으면 멈추지 않고 **EAGAIN**을 돌려준다. → "여기까지구나" 하고 다음 연결로 넘어가면 된다.
```c
while (true) {
    n = read(fd, buf);
    if (n > 0)  { 처리; continue; }            // 읽었으면 계속
    if (n == 0) { 연결 종료; break; }           // 상대가 연결을 닫음
    if (errno == EAGAIN) { 상태 저장; break; }  // 더 읽을 게 없음 → 다음 연결로
}
```
> > **Level Trigger vs Edge Trigger**
> **LT (기본값)** : 버퍼에 데이터가 **남아 있는 동안** 계속 알려준다.
> **ET** : **새 데이터가 도착했을 때만** 알려준다. 알림이 적은 대신, EAGAIN이 나올 때까지 읽지 않으면 남은 데이터를 놓칠 수 있다.
> → Nginx는 클라이언트 연결에 **ET**를 사용한다.
### 이벤트 기반의 약점
> - Worker 하나가 오래 걸리는 일을 잡으면 **그 Worker의 모든 연결이 밀린다.**
> - 대표적인 예가 **디스크 읽기**다. 일반 파일은 epoll로 감시할 수 없어서, 디스크가 느리면 Worker가 그대로 멈춘다.
> → `aio threads;` 를 켜면 파일 읽기를 별도의 **스레드 풀**에 맡길 수 있다.
> - Nginx는 계산이 적고 기다림이 많아서 이 구조가 잘 맞는다. 반대로 **CPU를 많이 쓰는 작업**에는 맞지 않는다.
## Master / Worker 구조
---
> - **Master** : 요청을 처리하지 않는다. 설정을 읽고, 포트를 열고, Worker를 관리한다.
> - **Worker** : 실제 요청을 처리한다. 각자 epoll과 이벤트 루프를 하나씩 가진다.
> - 80 / 443 포트를 열려면 권한이 필요해서 Master는 보통 root로 실행하고, 외부 요청을 받는 Worker는 **권한이 낮은 사용자**로 실행한다. → Worker가 뚫려도 피해가 줄어든다.
> > **최대 동시 연결 수** = worker_processes × worker_connections
> 리버스 프록시는 요청 하나에 **클라이언트 쪽 + 앱 서버 쪽** 연결 2개를 쓴다. → 실제로 받을 수 있는 클라이언트는 절반 정도다.
### 무중단 reload가 되는 이유
> 1. `nginx -s reload` 를 하면 Master가 새 설정을 검증한다. 틀렸으면 **기존 설정으로 계속 동작**한다.
> 2. 새 설정을 가진 **새 Worker**를 띄운다.
> 3. 기존 Worker는 새 연결을 받지 않고, **처리하던 요청만 끝내고** 종료한다.
> → 포트를 Master가 계속 열고 있기 때문에 Worker가 바뀌는 동안에도 연결을 받을 수 있다.
## 리버스 프록시
---
> - **포워드 프록시**는 클라이언트를 숨기고, **리버스 프록시**는 서버를 숨긴다.
> - 클라이언트 ↔ Nginx, Nginx ↔ 앱 서버는 **서로 다른 TCP 연결**이다. 버퍼링, 연결 재사용, HTTPS 처리가 가능한 이유가 이것이다.
```javascript
upstream app {
    server 127.0.0.1:8080;
    server 127.0.0.1:8081;
}

server {
    listen 443 ssl;
    server_name example.com;
    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    location /api/ {
        proxy_pass http://app;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
> - 연결이 분리되어 있어서 앱 서버가 보는 접속 IP는 **클라이언트가 아니라 Nginx의 IP**다. → 원래 정보를 X-Forwarded-\* 헤더로 넘겨준다.
> - X-Forwarded-For는 클라이언트가 **위조해서 보낼 수 있다.** 앱 서버는 믿을 수 있는 프록시가 붙인 값만 사용해야 한다.
### 버퍼링
> - 앱 서버의 응답을 Nginx가 **먼저 빠르게 받아두고**, 클라이언트에게는 그 속도에 맞춰 보낸다.
> > **ex**
> 앱 서버가 응답을 50ms 만에 만들었는데, 클라이언트의 네트워크가 느려서 받는 데 5초가 걸린다고 가정하자.
> **Nginx가 없으면** 응답이 큰 경우 앱 서버의 스레드가 최대 5초 동안 묶인다.
> **Nginx가 있으면** 앱 서버는 Nginx에 바로 넘기고 풀려난다. 5초를 기다리는 것은 Nginx다.
> → 스레드가 비싼 앱 서버 대신, **연결을 싸게 유지하는 Nginx가 기다려준다.** 이벤트 기반 구조가 여기서 이득이 된다.
> - **SSE나 LLM 스트리밍**은 버퍼에 모였다가 늦게 도착할 수 있다. → `proxy_buffering off;`
### 연결 재사용 (keepalive)
> - 요청마다 앱 서버와 새로 연결하면 매번 **3-way handshake**가 발생하고, 끊은 연결은 **TIME_WAIT**로 쌓인다.
> - 한 번 맺은 연결을 남겨두고 다음 요청에 다시 쓰면 이 비용이 없어진다.
> - **1.29.7부터는 기본으로 켜져 있다.** 그 전 버전은 HTTP/1.0이 기본이라 아래처럼 직접 설정해야 한다.
> > **가끔씩만 502가 뜨는 이유**
> 앱 서버의 keepalive 시간이 Nginx보다 **짧으면**, 앱 서버가 연결을 닫는 순간에 Nginx가 그 연결로 요청을 보낼 수 있다.
> → 앱 서버의 keepalive 시간을 Nginx(기본 60초)보다 **길게** 잡는다.
```javascript
upstream app {
    server 127.0.0.1:8080;
    keepalive 32;                      # Worker마다 남겨둘 유휴 연결 수
}

location /api/ {
    proxy_pass http://app;
    proxy_http_version 1.1;
    proxy_set_header Connection "";    # 기본값 close를 지움
}
```
## 요청이 location을 찾는 과정
---
> - 먼저 포트(listen)와 도메인(server_name)으로 **server**를 고르고, 그 안에서 URI로 **location**을 고른다.
> >
> 1. `=` 로 **정확히 일치**하는 것이 있으면 바로 확정
> 2. 접두사가 맞는 것 중 **가장 긴 것**을 기억해둔다
> 3. 기억해둔 것이 `^~` 면 확정
> 4. 아니면 정규식(`~`, `~*`)을 **적은 순서대로** 검사해서 처음 맞는 것으로 확정
> 5. 맞는 정규식이 없으면 2번에서 기억해둔 것을 사용
> → 접두사가 더 길어도 **정규식이 이길 수 있다**는 점이 가장 헷갈린다.
```javascript
# 요청 : /images/logo.png

location /images/ { ... }          # 접두사로 맞지만
location ~ \.png$ { ... }          # 정규식이 이겨서 여기로 간다
```
                                                                                           🔻
```javascript
location ^~ /images/ { ... }       # ^~ 를 붙이면 정규식을 검사하지 않고 여기로 간다
location ~ \.png$ { ... }
```
> > **proxy_pass 끝의 / 하나 차이**
> location /api/ 에 /api/users 요청이 왔을 때
> `proxy_pass http://app;` → 앱 서버는 **/api/users** 를 받는다. (그대로)
> `proxy_pass http://app/;` → 앱 서버는 **/users** 를 받는다. (/api/ 를 / 로 바꿈)
#### **+ 더 알아보기**
<details>
<summary>**로드 밸런싱 방식**</summary>
	> - **Round Robin** (기본) : 순서대로 분배. weight로 비중을 조절한다.
> - **least_conn** : 연결이 가장 적은 서버로. 요청마다 처리 시간이 다를 때 좋다.
> - **ip_hash** : 같은 IP는 같은 서버로.
> - 실제 요청이 실패해야 서버가 죽은 것을 안다. ( = Passive 헬스 체크)
> - 개념은 [로드 밸런싱](https://app.notion.com/p/3973b7994291804c87f5fb9771d7137a) 참고
</details>
<details>
<summary>**WebSocket 설정**</summary>
	> - Upgrade / Connection 헤더는 프록시가 자동으로 넘기지 않아서 직접 넣어야 한다.
	```javascript
location /ws/ {
    proxy_pass http://app;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_read_timeout 3600s;     # 기본 60초 동안 조용하면 끊김
}
	```
</details>
<details>
<summary>**정적 파일 / 캐시 / 요청 제한 / HTTPS**</summary>
	> - **sendfile** : 파일을 유저 공간으로 복사하지 않고 커널 안에서 바로 소켓으로 보낸다. ( = Zero-copy)
> - **proxy_cache** : 앱 서버의 응답을 저장해두고 재사용한다. 사용자별 응답은 다른 사람에게 노출될 수 있어서 캐시하면 안 된다.
> - **limit_req** : IP별 요청 속도를 제한한다. burst는 순간적으로 넘친 요청을 받아주는 여유분이다.
> - **HTTPS** : Nginx에서 TLS를 풀고 앱 서버와는 HTTP로 통신한다. ( = TLS 종단) 원리는 [Http & Https](https://app.notion.com/p/3953b79942918044bd1ac5dd77f5d146) 참고
</details>
<details>
<summary>**에러 코드별 원인**</summary>
	> - **413** : 요청 본문이 너무 큼 → client_max_body_size (기본 1MB)
> - **499** : 응답 전에 클라이언트가 연결을 끊음 → 앱 서버가 느린지 확인
> - **502** : 앱 서버에 연결하지 못했거나 잘못된 응답을 받음 → 앱 서버가 떠 있는지, 포트가 맞는지 확인
> - **504** : 앱 서버의 응답이 시간 안에 안 옴 → proxy_read_timeout (기본 60초), 느린 쿼리 확인
> - **Docker에서 502** : 컨테이너 안의 127.0.0.1은 자기 자신이다. → 서비스 이름(http://app:8080)을 사용
	```bash
nginx -t                            # 설정 검사
nginx -T                            # 적용되는 전체 설정 출력
tail -f /var/log/nginx/error.log    # 에러 원인 확인
	```
</details>
