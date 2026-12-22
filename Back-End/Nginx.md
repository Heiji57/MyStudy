> **적은 수의 프로세스가 이벤트 루프로 수많은 연결을 처리하는 웹 서버 · 리버스 프록시 · 로드밸런서**
## Nginx란?
---
> - **웹 서버** : HTML / CSS / JS / 이미지 같은 정적 파일을 직접 응답한다.
> - **리버스 프록시** : 클라이언트 요청을 대신 받아 뒤의 앱 서버(Spring, FastAPI, Go 등)에 전달한다.
> - **로드밸런서** : 여러 서버에 요청을 나눠 보낸다.
> - **TLS 종단, 캐싱, 압축, 요청 제한** 같은 공통 기능을 앱 대신 처리한다.
> - **C10K 문제**(동시 연결 1만 개)를 해결하려고 만들어졌다.
```plain text
                       ┌──> 앱 서버 1 (:8080)
Client ── HTTPS ──> Nginx ──> 앱 서버 2 (:8081)
                       └──> 정적 파일 (디스크)
```
> - **포워드 프록시**는 **클라이언트를 대신**하고(서버는 진짜 클라이언트를 모름), **리버스 프록시**는 **서버를 대신**한다(클라이언트는 진짜 서버를 모름).
## 아키텍처 : Master / Worker
---
```plain text
Master Process (root)   : 설정 읽기 · 검증, 포트 바인딩, worker 관리
 ├─ Worker Process      : 실제 요청 처리 (싱글 스레드 이벤트 루프)
 ├─ Worker Process
 ├─ Cache Loader        : 시작할 때 디스크 캐시 정보를 메모리에 적재
 └─ Cache Manager       : 오래되거나 넘친 캐시 삭제
```
> - **Master**는 요청을 처리하지 않고 관리만 한다. 1024 미만 포트(80, 443)를 열어야 해서 보통 root로 실행하고, **Worker는 권한이 낮은 사용자**로 실행한다.
> - **Worker**는 `worker_processes auto;` 로 CPU 코어 수만큼 두는 것이 일반적이다. 코어당 하나라서 **컨텍스트 스위칭이 적다.**
> - Worker끼리는 메모리를 공유하지 않는다. 캐시 키, rate limit 카운터처럼 같이 봐야 하는 값은 **공유 메모리(zone)**에 둔다.
## 이벤트 루프와 epoll (low level)
---
<table header-row="true">
<tr>
<td>항목</td>
<td>연결당 프로세스 / 스레드 (Apache prefork · worker)</td>
<td>이벤트 기반 (Nginx)</td>
</tr>
<tr>
<td>**연결 1만 개**</td>
<td>프로세스 / 스레드가 그만큼 필요</td>
<td>Worker 몇 개로 처리</td>
</tr>
<tr>
<td>**대기 중인 연결**</td>
<td>스택 메모리를 차지한 채 블로킹</td>
<td>작은 연결 객체만 유지</td>
</tr>
<tr>
<td>**I/O 모델**</td>
<td>Blocking</td>
<td>Non-blocking + I/O 멀티플렉싱</td>
</tr>
</table>
> - 네트워크 연결은 커널에서 **파일 디스크립터(fd)** 하나이다.
> - Worker는 소켓을 **non-blocking**으로 두고, Linux의 **epoll**(BSD는 kqueue)에 fd들을 등록한 뒤 **준비된 이벤트만** 받아서 처리한다.
> - select / poll은 호출할 때마다 전체 fd 목록을 넘기고 훑지만(O(n)), epoll은 커널이 관심 목록을 유지하고 **준비된 것만 돌려줘서** 연결이 많아도 효율적이다.
> - 관련 개념 : [동기/비동기 & 블로킹/논블로킹](https://app.notion.com/p/2f93b7994291803bb718fc11687a9937)
```plain text
while (true) {
    events = epoll_wait();          // 준비된 이벤트가 생길 때까지 대기
    for (event in events) {
        accept / read / write       // 막히지 않는 만큼만 처리하고
        상태 저장 후 다음 이벤트로    // 바로 넘어감 (상태 머신)
    }
}
```
> - **주의** : Worker 하나가 막히면 그 Worker의 **모든 연결이 같이 멈춘다.** 느린 디스크 I/O가 대표적이고, 이럴 때는 `aio threads;` 로 스레드 풀에 넘긴다.
> - **최대 동시 연결** ≈ `worker_processes × worker_connections`. 리버스 프록시는 클라이언트 연결 + 업스트림 연결로 **요청당 2개**를 쓰므로 대략 절반이 된다.
> - fd 제한(`worker_rlimit_nofile`, `ulimit -n`)이 낮으면 **"Too many open files"** 에러가 난다.
> - `listen 80 reuseport;` 를 쓰면 Worker마다 리슨 소켓을 따로 만들고 **커널이 새 연결을 분배**한다.
## 무중단 설정 반영 (reload)
---
```bash
nginx -t          # 설정 문법 검사
nginx -s reload   # = master에 SIGHUP
```
1. Master가 새 설정을 읽고 검증한다. **실패하면 기존 설정으로 계속 동작**한다.
2. 새 설정으로 **새 Worker**를 띄운다.
3. 기존 Worker는 새 연결을 받지 않고, **처리 중인 요청을 끝낸 뒤 종료**한다. (graceful shutdown)
> - WebSocket처럼 긴 연결이 있으면 기존 Worker가 오래 남는다. `worker_shutdown_timeout`으로 상한을 둘 수 있다.
## 설정 파일 구조
---
```javascript
# /etc/nginx/nginx.conf
worker_processes auto;                    # main 컨텍스트

events {
    worker_connections 1024;
}

http {
    include      mime.types;
    default_type application/octet-stream;

    upstream app {
        server 127.0.0.1:8080;
        server 127.0.0.1:8081;
    }

    server {                              # 가상 호스트
        listen 80;
        server_name example.com;
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        http2 on;
        server_name example.com;

        ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

        location /api/ {                  # URI별 처리
            proxy_pass http://app;
            proxy_set_header Host              $host;
            proxy_set_header X-Real-IP         $remote_addr;
            proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location / {
            root /var/www/app;
            try_files $uri $uri/ /index.html;   # SPA 새로고침 404 방지
        }
    }
}
```
> - 구조는 **main → events / http → server → location** 순서이고, 아래 블록은 위의 설정을 상속한다.
> - **server 선택** : `listen`(IP · 포트)이 맞는 것 중에서 `server_name`(Host 헤더)으로 고른다. 맞는 게 없으면 `default_server`(없으면 첫 번째)가 받는다.
> - **상속 함정** : `add_header`, `proxy_set_header`는 하위 블록에 **하나라도 선언하면 상위에 선언한 것이 전부 사라진다.**
## location 매칭 우선순위
---
<table header-row="true">
<tr>
<td>순위</td>
<td>문법</td>
<td>의미</td>
</tr>
<tr>
<td>1</td>
<td>`location = /path`</td>
<td>정확히 일치하면 바로 확정</td>
</tr>
<tr>
<td>2</td>
<td>`location ^~ /path`</td>
<td>가장 긴 접두사가 이것이면 정규식 검사 생략</td>
</tr>
<tr>
<td>3</td>
<td>`location ~ regex` / `~* regex`</td>
<td>정규식(대소문자 구분 / 무시). **파일에 적은 순서대로** 첫 매치</td>
</tr>
<tr>
<td>4</td>
<td>`location /path`</td>
<td>정규식이 안 맞으면 가장 긴 접두사</td>
</tr>
</table>
> - 접두사 매칭은 **가장 긴 것**이 이기고, 정규식은 **먼저 적은 것**이 이긴다.
### proxy_pass 끝의 슬래시
```javascript
# 요청 : /api/users

location /api/ {
    proxy_pass http://app;     # 업스트림 : /api/users  (URI 그대로)
}

location /api/ {
    proxy_pass http://app/;    # 업스트림 : /users      (/api/ 를 / 로 치환)
}
```
## 요청 처리 단계 (Phase)
---
> - Nginx는 설정을 **적은 순서가 아니라 정해진 단계 순서**로 실행한다.
> - post-read → server-rewrite → find-config(location 선택) → rewrite → post-rewrite → preaccess(`limit_req`, `limit_conn`) → access(`allow` / `deny`, `auth_basic`, `auth_request`) → post-access → precontent(`try_files`) → content(`proxy_pass`, 정적 파일) → log
> - 그래서 `return`(rewrite 단계)이 있으면 같은 블록의 `proxy_pass`까지 가지 않는다.
> - `location` 안의 **`if`****는 예상과 다르게 동작**하는 경우가 많다. `return`, `rewrite` 정도에만 쓰고, 나머지는 `map`이나 `try_files`로 푼다.
## 로드밸런싱
---
<table header-row="true">
<tr>
<td>방식</td>
<td>설정</td>
<td>특징</td>
</tr>
<tr>
<td>**Round Robin**</td>
<td>(기본)</td>
<td>순서대로 분배, `weight`로 비중 조절</td>
</tr>
<tr>
<td>**Least Connections**</td>
<td>`least_conn;`</td>
<td>활성 연결이 가장 적은 서버. 처리 시간이 제각각일 때</td>
</tr>
<tr>
<td>**IP Hash**</td>
<td>`ip_hash;`</td>
<td>같은 클라이언트 IP는 같은 서버 (세션 고정)</td>
</tr>
<tr>
<td>**Generic Hash**</td>
<td>`hash $request_uri consistent;`</td>
<td>원하는 키 기준. consistent hashing은 서버 증감 때 재배치가 적음</td>
</tr>
<tr>
<td>**Random**</td>
<td>`random two least_conn;`</td>
<td>둘을 무작위로 뽑아 덜 바쁜 쪽</td>
</tr>
</table>
```javascript
upstream app {
    least_conn;
    server 10.0.0.1:8080 weight=3;
    server 10.0.0.2:8080 max_fails=3 fail_timeout=30s;
    server 10.0.0.3:8080 backup;     # 나머지가 모두 죽었을 때만
}
```
> - 오픈소스 Nginx의 기본 헬스 체크는 **Passive** 방식이다. 실제 요청이 `max_fails`(기본 1)번 실패하면 `fail_timeout`(기본 10초) 동안 제외한다.
> - 실패하면 `proxy_next_upstream`에 따라 **다음 서버로 재시도**한다. POST 같은 **비멱등 요청은 업스트림에 이미 보냈다면 기본적으로 재시도하지 않는다.** (중복 처리 방지)
> - `ip_hash` 같은 세션 고정보다, 세션을 Redis에 두어 **앱 서버를 Stateless**하게 만드는 편이 확장에 유리하다.
## 업스트림 연결과 버퍼링 (low level)
---
### keepalive
> - **1.29.7(2026년 3월)부터** 업스트림에 기본으로 **HTTP/1.1 + keepalive**를 사용한다.
> - 그 이전 버전은 기본이 HTTP/1.0이라 요청마다 TCP 연결을 새로 맺었다. 아래 설정을 직접 해야 한다. 서버에 설치된 버전을 `nginx -v`로 확인한다.
```javascript
# 1.29.7 미만에서 keepalive를 쓰려면
upstream app {
    server 127.0.0.1:8080;
    keepalive 32;                      # Worker당 유지할 유휴 연결 수
}

location /api/ {
    proxy_pass http://app;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
}
```
### 버퍼링
> - `proxy_buffering on`(기본) : Nginx가 앱의 응답을 **버퍼에 빨리 받아두고** 느린 클라이언트에게 천천히 보낸다. 앱 서버의 스레드 / 커넥션이 **빨리 풀려난다.** 버퍼를 넘으면 임시 파일을 쓴다.
> - `proxy_request_buffering on`(기본) : 요청 본문을 다 받은 뒤 업스트림에 보낸다. 덕분에 **Slowloris** 같은 느린 요청이 앱까지 가지 않는다.
> - **SSE / 스트리밍(LLM 응답 등)**은 버퍼링 때문에 한꺼번에 도착할 수 있다. `proxy_buffering off;` 를 건다.
### WebSocket
```javascript
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

location /ws/ {
    proxy_pass http://app;
    proxy_http_version 1.1;
    proxy_set_header Upgrade    $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_read_timeout 3600s;          # 기본 60초면 조용한 연결이 끊김
}
```
> - `Upgrade`, `Connection`은 **hop-by-hop 헤더**라 프록시가 자동으로 넘기지 않는다. 직접 설정해야 한다.
## 정적 파일 · 압축 · 캐시
---
> - **sendfile on** : 파일을 유저 공간으로 복사하지 않고 **커널 안에서 바로 소켓으로 보낸다.** (Zero-copy)
> - **tcp_nopush** : sendfile과 함께 쓰며, 패킷을 꽉 채워서 보낸다.
> - **gzip** : 텍스트(JS, CSS, JSON)를 압축한다. 기본은 `text/html`만 대상이라 `gzip_types`를 지정해야 하고, 이미 압축된 이미지 / 영상에는 효과가 없다.
```javascript
http {
    proxy_cache_path /var/cache/nginx levels=1:2 keys_zone=api:10m
                     max_size=1g inactive=60m;

    server {
        location /api/products/ {
            proxy_cache           api;
            proxy_cache_valid     200 10m;
            proxy_cache_lock      on;      # 같은 키의 동시 MISS는 하나만 업스트림으로
            proxy_cache_use_stale error timeout updating;
            add_header X-Cache-Status $upstream_cache_status;   # HIT / MISS 확인
            proxy_pass http://app;
        }
    }
}
```
> - `proxy_cache_lock`은 캐시가 만료될 때 요청이 한꺼번에 앱으로 몰리는 **Cache Stampede**를 줄인다.
> - **로그인한 사용자별 응답**을 캐시하면 다른 사람에게 노출될 수 있으니 공개 데이터에만 건다.
## Rate Limiting
---
```javascript
http {
    limit_req_zone $binary_remote_addr zone=login:10m rate=5r/s;

    server {
        location /api/login {
            limit_req zone=login burst=10 nodelay;
            limit_req_status 429;          # 기본값은 503
            proxy_pass http://app;
        }
    }
}
```
> - **Leaky Bucket** 알고리즘이다. `rate=5r/s`는 200ms에 1개 꼴로 허용한다.
> - **burst** : 순간적으로 초과한 요청을 담는 대기열 크기
> - **nodelay** : 대기시키지 않고 burst 안에서는 바로 처리한다.
## HTTPS (TLS 종단)
---
> - Nginx에서 TLS를 풀고 내부 앱 서버와는 HTTP로 통신하는 구성이 흔하다. TLS 원리는 [Http & Https](https://app.notion.com/p/3953b79942918044bd1ac5dd77f5d146) 참고.
> - `ssl_protocols TLSv1.2 TLSv1.3;`, `ssl_session_cache shared:SSL:10m;` (handshake 재사용)
> - `add_header Strict-Transport-Security "max-age=31536000" always;` (HSTS)
> - 무료 인증서는 **Let's Encrypt + certbot**으로 발급하고 **자동 갱신 + reload**까지 확인한다.
> - HTTP/3은 `listen 443 quic reuseport;` 를 추가하고 `Alt-Svc` 헤더로 알린다. (UDP 443 방화벽 개방 필요)
## 에러 코드로 원인 찾기
---
<table header-row="true">
<tr>
<td>코드</td>
<td>상황</td>
<td>확인할 것</td>
</tr>
<tr>
<td>**413**</td>
<td>요청 본문이 너무 큼</td>
<td>`client_max_body_size` (기본 1MB)</td>
</tr>
<tr>
<td>**499**</td>
<td>응답 전에 클라이언트가 연결을 끊음 (Nginx 전용)</td>
<td>앱 응답 지연, 클라이언트 timeout</td>
</tr>
<tr>
<td>**502**</td>
<td>업스트림 연결 거부 / 잘못된 응답</td>
<td>앱이 떠 있는지, 포트, keepalive timeout 불일치</td>
</tr>
<tr>
<td>**503**</td>
<td>rate limit 초과 등</td>
<td>`limit_req`, 업스트림 상태</td>
</tr>
<tr>
<td>**504**</td>
<td>업스트림 응답 시간 초과</td>
<td>`proxy_read_timeout` (기본 60초), 느린 쿼리</td>
</tr>
</table>
```bash
nginx -T                               # 실제 적용되는 전체 설정 출력
tail -f /var/log/nginx/error.log       # 원인은 대부분 여기에 있음
ss -ltnp | grep nginx                  # 열려 있는 포트
```
> - access log 형식에 `$request_time`(전체)과 `$upstream_response_time`(앱)을 넣으면 **느린 지점이 Nginx 앞인지 앱인지** 구분할 수 있다.
<details>
<summary>**자주 하는 실수**</summary>
	> - **X-Forwarded-For를 그대로 신뢰** : `$proxy_add_x_forwarded_for`는 클라이언트가 보낸 값 뒤에 덧붙이기 때문에 앞부분은 위조할 수 있다. 앞단에 프록시 / CDN이 있으면 `set_real_ip_from` + `real_ip_header`로 **신뢰하는 프록시만** 지정한다.
> - **Docker에서 502** : 컨테이너 안의 `127.0.0.1`은 자기 자신이다. Compose 서비스 이름(`http://app:8080`)을 쓴다.
> - **업스트림 IP가 바뀌었는데 옛 IP로 접속** : 도메인은 기본적으로 시작 / reload 때 해석한다. `resolver` 설정 + upstream의 `resolve` 옵션(1.27.3부터)을 쓴다.
> - **root와 alias 혼동** : `root`는 경로 뒤에 URI 전체를 붙이고, `alias`는 location 부분을 바꿔치기한다.
</details>
## 최종 정리
---
> - **빠른 이유** : Worker(코어당 1개) + non-blocking I/O + epoll + zero-copy
> - **앱 서버 앞에 두는 이유** : TLS 종단, 정적 파일, 로드밸런싱, 버퍼링으로 느린 클라이언트 흡수, 캐시, rate limit, 무중단 reload
> - **다음에 이어서 볼 것** : Gateway(인증 · 라우팅 정책 중심의 API Gateway와의 차이), docker, CI-CD
