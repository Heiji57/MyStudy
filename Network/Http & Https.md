> **HTTP = TCP 위에서 요청 / 응답 메시지를 주고받는 응용 계층 프로토콜, HTTPS = HTTP + TLS (암호화 · 무결성 · 인증)**
## HTTP란?
---
> - HyperText Transfer Protocol. 웹에서 클라이언트(브라우저)와 서버가 데이터를 주고받는 **응용 계층(L7) 프로토콜**이다. ([OSI 7계층](https://app.notion.com/p/3953b7994291803bbb91f5057786b482) 참고)
> - **요청(Request) → 응답(Response)** 구조이고, HTTP/1.x 기준으로 항상 클라이언트가 먼저 요청한다. (서버가 먼저 보내야 하면 WebSocket, SSE 같은 다른 방식을 쓴다)
> - **Stateless** : 서버는 이전 요청의 상태를 기억하지 않는다. 상태가 필요하면 쿠키 / 세션 / 토큰으로 해결한다.
> - HTTP 자체에는 연결 개념이 없지만, 실제 전송은 **TCP 연결** 위에서 이뤄진다. (HTTP/3만 UDP 기반의 QUIC을 사용)
> - 기본 포트는 **HTTP 80, HTTPS 443**
## URL을 입력하면 일어나는 일 (전체 흐름)
---
1. **URL 파싱** : 스킴(https), 호스트([example.com](http://example.com)), 포트(443), 경로(/users/1) 분리
2. **DNS 조회** : 도메인 → IP 주소. 브라우저 캐시 → OS 캐시 → 리졸버 순으로 확인한다. ([DNS](https://app.notion.com/p/3953b79942918024bbc2ca806e92dd4e) 참고)
3. **TCP 3-way handshake** : 서버와 연결을 맺는다. (1 RTT)
4. **TLS handshake** : HTTPS일 때만. 암호화에 쓸 키를 협상하고 서버 인증서를 검증한다.
5. **HTTP 요청 전송** : 요청 라인 + 헤더 + (본문)
6. **서버가 처리 후 HTTP 응답** : 상태 코드 + 헤더 + 본문
7. **브라우저 렌더링** : HTML 안의 CSS / JS / 이미지를 추가로 요청한다. 이때 연결을 재사용(keep-alive)하거나 멀티플렉싱(HTTP/2)한다.
8. **연결 종료(4-way)** 또는 일정 시간 유지
## 데이터가 감싸지는 과정 (캡슐화)
---
> - HTTP 메시지는 그대로 전선을 타는 게 아니라, 내려갈 때마다 **각 계층의 헤더가 붙는다.**
> - HTTPS라면 HTTP 메시지가 먼저 **TLS 레코드**로 암호화된 뒤 TCP로 내려간다.
```plain text
[HTTP 메시지]                        응용 계층 (L7)  : 요청 라인, 헤더, 본문
 └ [TCP 헤더 | HTTP 메시지]            전송 계층 (L4)  : 세그먼트 - 포트, seq / ack, 플래그, 윈도우 크기
    └ [IP 헤더 | 세그먼트]              네트워크 계층 (L3): 패킷 - 출발 / 도착 IP, TTL
       └ [이더넷 헤더 | 패킷 | FCS]      데이터 링크 (L2) : 프레임 - 출발 / 도착 MAC, CRC
          └ 비트 → 전기 / 광 신호        물리 계층 (L1)
```
> - 이더넷의 **MTU는 보통 1500바이트**이다. 여기서 IP 헤더(20B)와 TCP 헤더(20B)를 빼면 한 세그먼트에 담을 수 있는 데이터(**MSS**)는 약 **1460바이트**가 된다. (옵션이 없을 때)
> - 응답 본문이 이보다 크면 TCP가 여러 세그먼트로 **쪼개서 보내고**, 수신 쪽 TCP가 순서대로 다시 조립해서 HTTP에 올려준다.
> - 라우터는 목적지 IP를 보고 **다음 홉(next hop)**으로 패킷을 넘기고, 홉마다 L2 프레임(MAC 주소)은 새로 만들어진다. IP 주소는 끝까지 유지된다.
## TCP 연결 (HTTP의 바닥)
---
### 3-way handshake (연결 수립)
```plain text
Client                                   Server
  |  --- SYN (seq=x) ------------------>  |   클라이언트: SYN_SENT
  |  <-- SYN + ACK (seq=y, ack=x+1) ----  |   서버: SYN_RECEIVED
  |  --- ACK (ack=y+1) ---------------->  |   양쪽 ESTABLISHED
```
> - 목적은 **양쪽의 초기 시퀀스 번호(ISN)를 서로 알리고 동기화**하는 것과, 양방향 모두 통신이 가능한지 확인하는 것이다.
> - 연결 한 번에 **1 RTT**가 든다. HTTP/1.0처럼 요청마다 새 연결을 맺으면 이 비용이 매번 반복된다.
> - 3번째 ACK 패킷에 첫 데이터를 **실어 보낼 수도 있다.**
### 4-way handshake (연결 종료)
```plain text
Client                                   Server
  |  --- FIN ------------------------->  |   클라이언트: FIN_WAIT_1
  |  <-- ACK -------------------------   |   서버: CLOSE_WAIT / 클라이언트: FIN_WAIT_2
  |  <-- FIN -------------------------   |   서버: LAST_ACK
  |  --- ACK ------------------------->  |   클라이언트: TIME_WAIT (2MSL) → CLOSED
```
> - TCP는 **양방향이 각각 독립적으로 닫히기** 때문에 FIN이 양쪽에서 한 번씩 오간다.
> - **TIME_WAIT** : 마지막 ACK가 유실돼 서버가 FIN을 재전송해도 응답할 수 있게 하고, 이전 연결의 **지연된 패킷이 새 연결에 섞이는 것**을 막기 위해 일정 시간(2MSL) 기다린다.
> - 짧은 연결을 대량으로 맺고 끊는 서버에서는 TIME_WAIT 소켓이 쌓이는 것이 흔한 이슈이고, 그래서 **keep-alive / 커넥션 풀**이 중요하다.
<details>
<summary>**TCP가 신뢰성을 보장하는 방법 (더 알아보기)**</summary>
	> - **시퀀스 번호 / ACK** : 보낸 바이트에 번호를 매기고, 받은 쪽이 "여기까지 받았다"고 ACK로 알린다. 순서 뒤바뀜과 중복을 걸러낸다.
> - **재전송** : ACK가 일정 시간(RTO) 안에 안 오면 다시 보낸다. 같은 ACK가 3번 중복으로 오면(3 duplicate ACK) 타임아웃을 기다리지 않고 바로 재전송한다. (Fast Retransmit)
> - **흐름 제어** : 수신 쪽이 자기 버퍼 여유(rwnd, 수신 윈도우)를 알려주고, 송신 쪽은 그만큼만 보낸다.
> - **혼잡 제어** : 네트워크가 막히지 않게 송신량(cwnd, 혼잡 윈도우)을 조절한다. 처음엔 작게 시작해서 빠르게 늘리는 **Slow Start**를 하고, 손실이 감지되면 줄인다.
> - 그래서 **새로 맺은 연결은 처음엔 느리다.** 연결을 재사용(keep-alive)하면 이미 커진 윈도우를 그대로 쓸 수 있다는 이점도 있다.
</details>
## HTTP 메시지 구조
---
> - HTTP/1.x 메시지는 **텍스트**이고, 줄바꿈은 **CRLF(\\r\\n)**이다. 헤더가 끝나면 **빈 줄 하나**로 본문과 구분한다.
> - **시작 줄(start-line) → 헤더(headers) → 빈 줄 → 본문(body)** 순서이다.
```javascript
GET /users/1 HTTP/1.1
Host: example.com
Accept: application/json
Connection: keep-alive

```
                                                                                           🔻
```javascript
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 21

{"id":1,"name":"kim"}
```
> - TCP는 **바이트 스트림**이라 메시지 경계가 없다. 그래서 HTTP가 직접 "어디까지가 본문인지"를 알려줘야 한다.
> - **Content-Length** : 본문 길이를 바이트로 명시한다.
> - **Transfer-Encoding: chunked** : 길이를 모를 때 (스트리밍 응답 등) 조각(chunk)마다 길이를 붙여 보내고, 길이 0인 조각으로 끝을 알린다.
> - 이 경계 처리가 어긋나면 프록시와 서버가 메시지를 다르게 해석하는 **HTTP Request Smuggling** 같은 취약점이 생긴다.
## 메서드 / 상태 코드 / 헤더
---
<table header-row="true">
<tr>
<td>메서드</td>
<td>용도</td>
<td>안전</td>
<td>멱등</td>
</tr>
<tr>
<td>**GET**</td>
<td>리소스 조회</td>
<td>O</td>
<td>O</td>
</tr>
<tr>
<td>**HEAD**</td>
<td>본문 없이 헤더만 조회</td>
<td>O</td>
<td>O</td>
</tr>
<tr>
<td>**POST**</td>
<td>생성 / 처리 요청</td>
<td>X</td>
<td>X</td>
</tr>
<tr>
<td>**PUT**</td>
<td>리소스 전체 교체</td>
<td>X</td>
<td>O</td>
</tr>
<tr>
<td>**PATCH**</td>
<td>리소스 부분 수정</td>
<td>X</td>
<td>보장 안 됨</td>
</tr>
<tr>
<td>**DELETE**</td>
<td>리소스 삭제</td>
<td>X</td>
<td>O</td>
</tr>
<tr>
<td>**OPTIONS**</td>
<td>허용 메서드 확인 (CORS preflight)</td>
<td>O</td>
<td>O</td>
</tr>
</table>
> - **안전(Safe)** : 서버의 상태를 바꾸지 않는다.
> - **멱등(Idempotent)** : 같은 요청을 여러 번 보내도 결과가 같다. 그래서 타임아웃이 났을 때 **재시도해도 안전**하다.
> - POST는 멱등이 아니라서 재시도하면 **중복 생성 / 중복 결제**가 생길 수 있고, 이를 막으려고 **멱등 키(Idempotency-Key)** 같은 방식을 쓴다.
<table header-row="true">
<tr>
<td>구분</td>
<td>상태 코드</td>
</tr>
<tr>
<td>**2xx 성공**</td>
<td>200 OK, 201 Created, 204 No Content</td>
</tr>
<tr>
<td>**3xx 리다이렉트**</td>
<td>301 영구 이동, 302 임시 이동, 304 Not Modified (캐시 사용)</td>
</tr>
<tr>
<td>**4xx 클라이언트 오류**</td>
<td>400 잘못된 요청, 401 인증 안 됨, 403 권한 없음, 404 없음, 409 충돌, 429 요청 과다</td>
</tr>
<tr>
<td>**5xx 서버 오류**</td>
<td>500 서버 내부 오류, 502 Bad Gateway, 503 서비스 불가, 504 Gateway Timeout</td>
</tr>
</table>
> - **401 vs 403** : 401은 "누구인지 모르겠다(인증 실패)", 403은 "누구인지는 알지만 권한이 없다(인가 실패)".
> - **502 vs 504** : 프록시 / 게이트웨이가 업스트림 서버에서 **잘못된 응답**을 받으면 502, **응답이 시간 안에 안 오면** 504.
<details>
<summary>**자주 쓰는 헤더**</summary>
	> - **Host** : 요청 대상 도메인. HTTP/1.1부터 필수이고, 덕분에 IP 하나로 여러 도메인(가상 호스팅)을 처리한다.
> - **Content-Type / Content-Length** : 본문의 형식과 길이
> - **Accept** : 클라이언트가 받을 수 있는 응답 형식
> - **Authorization** : 인증 정보 (Bearer 토큰 등)
> - **Cookie / Set-Cookie** : Stateless인 HTTP에서 상태를 유지하는 수단 (세션 ID 등)
> - **Cache-Control, ETag / If-None-Match** : 서버가 ETag를 주면 클라이언트는 다음 요청에 If-None-Match로 보내고, 안 바뀌었으면 서버가 본문 없이 **304**만 응답해서 전송량을 아낀다.
> - **Location** : 3xx 응답에서 이동할 주소
> - **Connection** : keep-alive / close
</details>
## HTTP 버전별 진화
---
<table header-row="true">
<tr>
<td>버전</td>
<td>전송 방식</td>
<td>핵심 변화</td>
<td>한계</td>
</tr>
<tr>
<td>**HTTP/1.0**</td>
<td>TCP, 요청마다 새 연결</td>
<td>헤더, 메서드, 상태 코드 도입</td>
<td>요청마다 3-way handshake 반복</td>
</tr>
<tr>
<td>**HTTP/1.1**</td>
<td>TCP, 지속 연결(keep-alive)이 기본</td>
<td>Host 필수, chunked 전송, 캐시 제어, 파이프라이닝</td>
<td>응답을 요청 순서대로 보내야 해서 HOL Blocking</td>
</tr>
<tr>
<td>**HTTP/2**</td>
<td>TCP + TLS</td>
<td>바이너리 프레임, 스트림 멀티플렉싱, 헤더 압축(HPACK)</td>
<td>TCP 패킷 하나가 유실되면 모든 스트림이 같이 대기</td>
</tr>
<tr>
<td>**HTTP/3**</td>
<td>QUIC (UDP)</td>
<td>스트림별 독립 손실 복구, TLS 1.3 내장, 연결 마이그레이션</td>
<td>UDP가 막힌 환경에선 폴백 필요, CPU 비용</td>
</tr>
</table>
> - **HOL(Head-of-Line) Blocking** : 줄 맨 앞의 느린 것 때문에 뒤의 것들이 못 나가는 현상. HTTP/1.1은 한 연결에서 앞 요청의 응답이 느리면 뒤 요청이 기다린다. (파이프라이닝은 이 문제 때문에 실제로 거의 쓰이지 않았다)
> - 그래서 HTTP/1.1 브라우저는 한 도메인에 **TCP 연결을 여러 개(보통 6개)** 열어서 병렬로 처리했다.
> - **HTTP/2**는 메시지를 작은 **프레임**으로 쪼개고 스트림 ID를 붙여 **하나의 TCP 연결 위에 섞어서** 보낸다. 연결 하나로 충분해서 handshake 비용이 줄고, 헤더는 이전에 보낸 내용을 표로 기억해 압축한다.
> - 하지만 HTTP/2는 **TCP 레벨의 HOL Blocking**이 남는다. TCP는 순서 보장을 위해 중간 패킷이 유실되면 뒤 데이터를 올려주지 않기 때문에, 서로 무관한 스트림도 함께 멈춘다.
> - **HTTP/3**는 UDP 위에 만든 **QUIC**이 신뢰성 / 혼잡 제어 / 스트림을 직접 구현해서, 한 스트림의 패킷이 유실돼도 **다른 스트림은 계속 진행**된다. 연결을 IP / 포트가 아닌 **Connection ID**로 식별하기 때문에 Wi-Fi에서 LTE로 바뀌어도 연결이 유지된다.
> - 어떤 버전을 쓸지는 HTTPS의 TLS handshake 중 **ALPN**으로 협상한다. (h2, http/1.1) HTTP/3은 서버가 **Alt-Svc** 헤더로 지원 사실을 알려주면 브라우저가 이후에 시도한다.
## HTTPS
---
### HTTP의 문제
> - HTTP는 모든 내용이 **평문**으로 오간다. 그래서 세 가지 공격에 취약하다.
> - **도청** : 같은 와이파이의 패킷 스니핑으로 비밀번호 / 쿠키가 그대로 노출된다.
> - **변조** : 중간 장비가 응답을 고쳐서 광고나 악성 스크립트를 끼워 넣을 수 있다.
> - **위장(MitM)** : 가짜 서버가 진짜 서버인 척할 수 있다.
### TLS가 해결해주는 것
> - HTTPS = **HTTP + TLS**. TLS는 HTTP와 TCP 사이에 끼어서 HTTP 메시지를 암호화한다. (HTTP 자체는 바뀌지 않는다)
> - **기밀성** : 대칭키로 암호화해서 중간에서 못 읽는다.
> - **무결성** : 데이터에 인증 태그(AEAD / MAC)를 붙여서 중간에 바뀌면 복호화가 실패한다.
> - **인증** : 서버 인증서로 "내가 접속한 곳이 진짜 그 도메인"임을 확인한다.
> - SSL은 취약점이 발견되어 폐기됐고 현재는 **TLS 1.2 / 1.3**을 쓴다. (SSL 인증서라고 불러도 실제로는 TLS를 쓴다)
### 대칭키 + 비대칭키 (하이브리드)
<table header-row="true">
<tr>
<td>구분</td>
<td>대칭키 (AES, ChaCha20)</td>
<td>비대칭키 (RSA, ECDSA, ECDH)</td>
</tr>
<tr>
<td>**키**</td>
<td>같은 키로 암호화 / 복호화</td>
<td>공개키 / 개인키 한 쌍</td>
</tr>
<tr>
<td>**속도**</td>
<td>빠름</td>
<td>느림</td>
</tr>
<tr>
<td>**문제**</td>
<td>그 키를 어떻게 안전하게 전달하나</td>
<td>대량 데이터 암호화에는 비효율</td>
</tr>
</table>
> - 그래서 handshake에서는 **비대칭 방식으로 키를 합의 + 서버 신원을 증명**하고, 이후 실제 HTTP 데이터는 합의한 **세션 키(대칭키)**로 암호화한다.
### TLS 1.2 handshake (ECDHE) - 2 RTT
```plain text
Client                                          Server
  |  ClientHello ------------------------------>  |  TLS 버전, cipher suite 목록, client random, SNI, ALPN
  |  <---------------------------- ServerHello    |  선택한 cipher suite, server random
  |  <---------------------------- Certificate    |  서버 인증서 (공개키 포함)
  |  <------------------- ServerKeyExchange       |  서버 ECDHE 공개값 + 서명
  |  <---------------------- ServerHelloDone      |
  |  ClientKeyExchange ------------------------>  |  클라이언트 ECDHE 공개값
  |  ChangeCipherSpec, Finished --------------->  |  여기서부터 암호화 시작
  |  <------------ ChangeCipherSpec, Finished     |
  |  ======== 암호화된 HTTP 요청 / 응답 ========   |
```
### TLS 1.3 handshake - 1 RTT
```plain text
Client                                          Server
  |  ClientHello + key_share ------------------>  |  지원 cipher + 클라이언트 (EC)DHE 공개값을 처음부터 같이 보냄
  |  <------------------ ServerHello + key_share  |  서버 공개값 → 이 시점에 이미 공유 비밀 계산 가능
  |  <---- {EncryptedExtensions, Certificate,     |  이후 메시지부터 암호화 (인증서도 암호화됨)
  |         CertificateVerify, Finished}          |
  |  {Finished} ------------------------------->  |
  |  ======== 암호화된 HTTP 요청 / 응답 ========   |
```
> - 클라이언트와 서버가 서로의 공개값을 교환하면, 각자 (EC)DH 연산으로 **같은 공유 비밀(shared secret)을 계산**한다. 이 값은 네트워크에 직접 흐르지 않는다.
> - 공유 비밀 + client random + server random → 키 유도 함수(1.2는 PRF, 1.3은 HKDF) → **세션 키**
> - 서버는 **자기 개인키로 handshake 내용에 서명**해서 "이 인증서의 공개키 주인이 나"임을 증명한다.
> - **1.3의 변화** : RTT 감소(2→1), 취약한 암호 방식 제거, RSA 정적 키 교환 제거로 항상 PFS 보장, 인증서까지 암호화
> - 이전에 접속했던 서버는 **세션 티켓 / PSK**로 handshake를 줄여 재개할 수 있고, TLS 1.3에서는 **0-RTT(early data)**도 가능하다. 다만 0-RTT 데이터는 **재전송 공격(replay)**에 취약해서 멱등한 요청에만 써야 한다.
### PFS (Perfect Forward Secrecy, 전방향 비밀성)
> - 세션 키를 만드는 (EC)DHE 키는 **접속마다 새로 만드는 임시 키**이고, 서버의 장기 개인키는 **서명에만** 쓴다.
> - 그래서 **나중에 서버 개인키가 유출돼도, 과거에 녹화해둔 트래픽은 복호화할 수 없다.**
### 인증서와 신뢰 체인
> - **인증서 안에는** 도메인(SAN), 서버의 공개키, 유효기간, 발급자(CA), 그리고 **CA의 디지털 서명**이 들어 있다.
> - **체인** : Root CA → Intermediate CA → 서버(Leaf) 인증서. 서버는 Leaf와 Intermediate를 같이 보내고, Root는 브라우저 / OS의 **신뢰 저장소(Root Store)**에 미리 들어 있다.
> - **서명 검증** : CA가 인증서 내용의 해시를 자기 개인키로 서명해 두면, 브라우저는 CA 공개키로 이를 검증한다. 내용을 바꾸면 서명이 깨져서 위조할 수 없다.
> - **브라우저의 검증 항목** : 서명 체인이 신뢰하는 Root까지 이어지는지, 유효기간, 접속한 도메인이 SAN에 있는지, 폐기(Revoke) 여부 (CRL / OCSP, 서버가 미리 받아서 첨부하는 OCSP Stapling)
> - **MitM 방어** : 공격자가 가짜 인증서를 내밀면 CA 서명이나 도메인이 맞지 않아서 브라우저가 경고를 띄운다. 결국 **HTTPS의 신뢰는 CA를 믿는 것**에 기대고 있다.
<details>
<summary>**SNI와 ALPN (ClientHello에 들어 있는 것들)**</summary>
	> - **SNI (Server Name Indication)** : 한 IP에서 여러 도메인을 HTTPS로 서비스할 때, 서버가 어떤 인증서를 보여줄지 알아야 한다. 그래서 ClientHello에 접속하려는 도메인 이름을 담아 보낸다. 이 값은 **평문**이라서 어떤 도메인에 접속하는지는 중간에 보인다. (이를 가리려는 ECH 기술이 있다)
> - **ALPN** : 같은 443 포트에서 h2 / http/1.1 중 무엇을 쓸지 handshake 중에 협상한다.
</details>
### HTTPS로도 보호되지 않는 것 / HSTS
> - HTTPS는 **내용**을 보호할 뿐, **IP, 포트, 접속 도메인(SNI), 트래픽 양과 시점**은 보인다.
> - HTTPS라고 해서 그 서버가 믿을 만하다는 뜻은 아니다. 피싱 사이트도 정상적인 인증서를 받을 수 있다.
> - **HSTS** (Strict-Transport-Security 헤더) : 한 번 받으면 브라우저가 해당 도메인에 대해 앞으로 HTTP 요청도 자동으로 HTTPS로 올려서 보낸다. 첫 평문 요청을 가로채 HTTPS 연결을 막는 **SSL Stripping** 공격을 막아준다.
## 서버 관점에서 정리
---
> - **TLS 종단(TLS Termination)** : Nginx나 로드밸런서에서 TLS를 풀고, 뒤쪽 앱 서버와는 HTTP로 통신하는 구성이 흔하다. ([Nginx](https://app.notion.com/p/4363b799429180fab9f3ceba5a4ba5f1) 참고) 내부망 보안이 필요하면 뒤쪽도 다시 암호화한다.
> - 앱 서버는 프록시 뒤에 있으면 원래의 프로토콜 / 클라이언트 IP를 직접 못 보기 때문에 **X-Forwarded-Proto, X-Forwarded-For** 헤더로 확인한다.
> - HTTP 요청은 **301로 HTTPS에 리다이렉트**하고 HSTS를 함께 건다.
> - **keep-alive 타임아웃 불일치** : 로드밸런서의 idle timeout이 백엔드 앱의 keep-alive timeout보다 길면, 앱이 먼저 연결을 닫은 직후 요청이 들어가서 **간헐적인 502**가 난다. 백엔드 쪽 timeout을 더 길게 잡는다.
> - DB / 외부 API 호출도 **커넥션 풀**로 연결을 재사용해서 TCP / TLS handshake 비용을 줄인다.
## 최종 정리
---
<table header-row="true">
<tr>
<td>항목</td>
<td>HTTP</td>
<td>HTTPS</td>
</tr>
<tr>
<td>**포트**</td>
<td>80</td>
<td>443</td>
</tr>
<tr>
<td>**전송 형태**</td>
<td>평문</td>
<td>TLS로 암호화</td>
</tr>
<tr>
<td>**인증서**</td>
<td>불필요</td>
<td>CA가 발급한 인증서 필요</td>
</tr>
<tr>
<td>**보안**</td>
<td>도청 / 변조 / 위장 가능</td>
<td>전송 구간의 도청 / 변조 / 위장 방지</td>
</tr>
</table>
<table header-row="true">
<tr>
<td>구성</td>
<td>첫 요청의 응답까지 (DNS 제외)</td>
</tr>
<tr>
<td>**HTTP/1.1**</td>
<td>2 RTT (TCP 1 + 요청 / 응답 1)</td>
</tr>
<tr>
<td>**HTTPS + TLS 1.2**</td>
<td>4 RTT (TCP 1 + TLS 2 + 요청 / 응답 1)</td>
</tr>
<tr>
<td>**HTTPS + TLS 1.3**</td>
<td>3 RTT (TCP 1 + TLS 1 + 요청 / 응답 1)</td>
</tr>
<tr>
<td>**HTTP/3 (QUIC)**</td>
<td>2 RTT (QUIC + TLS 1 + 요청 / 응답 1), 재접속은 0-RTT 가능</td>
</tr>
</table>
> - 정리하면 HTTP의 성능 문제는 **연결을 맺는 비용(RTT)과 HOL Blocking** 때문이고, 버전이 올라갈수록 이를 줄이는 방향으로 발전했다. (연결 재사용 → 멀티플렉싱 → TCP를 버리고 QUIC)
> - HTTPS는 **TLS handshake**로 서버를 인증하고 세션 키를 합의한 뒤, 데이터를 대칭키로 암호화하는 구조이다.
