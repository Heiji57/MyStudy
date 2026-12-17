> **스레드를 막지 않고 중단(suspend) · 재개(resume)할 수 있는 경량 작업 단위**
## 코루틴이란?
---
> - 실행 도중에 **일시 중단했다가 나중에 이어서 재개**할 수 있는 함수(작업)의 단위이다.
> - OS가 아니라 **언어 / 런타임이 스케줄링**하기 때문에 매우 가볍고, 수만 \~ 수십만 개도 만들 수 있다.
> - **코루틴 ≠ 스레드.** 코루틴은 스레드 위에서 실행되고, 스레드 하나에서 여러 코루틴이 번갈아 실행될 수 있다.
> - Kotlin의 Coroutine, Go의 [Goroutine](https://app.notion.com/p/3c33b799429180cfba8ee023cb1fa293), Python의 asyncio, C#의 async/await 처럼 여러 언어에 비슷한 개념이 있다.
## 스레드 vs 코루틴
---
<table header-row="true">
<tr>
<td>항목</td>
<td>스레드</td>
<td>코루틴</td>
</tr>
<tr>
<td>스케줄링</td>
<td>OS 커널이 담당 (선점형)</td>
<td>런타임이 담당 (Kotlin은 중단점에서 양보하는 협력형)</td>
</tr>
<tr>
<td>생성 비용</td>
<td>큼 (스레드마다 전용 스택 메모리, 보통 1MB 안팎)</td>
<td>매우 작음 (힙의 작은 객체)</td>
</tr>
<tr>
<td>컨텍스트 스위칭</td>
<td>커널 모드 전환 필요</td>
<td>사용자 영역에서 상태 저장 / 복원만</td>
</tr>
<tr>
<td>I/O 대기할 때</td>
<td>스레드를 점유한 채 대기 (블로킹)</td>
<td>코루틴만 중단하고 스레드는 반환 (논블로킹)</td>
</tr>
</table>
## 동작 원리 (suspend / resume)
---
> - **suspend 함수**는 컴파일러가 **상태 머신(State Machine)**으로 변환한다. 중단 지점마다 라벨을 두고, 지역 변수와 진행 위치를 **Continuation** 객체에 저장한다.
> - 중단되면 **스레드를 놓아주기** 때문에 그 스레드는 다른 코루틴을 실행한다. (스레드가 막힌 게 아님)
> - 재개는 디스패처가 정한 스레드에서 이뤄지고, **꼭 중단 전과 같은 스레드는 아니다.**
> - 이 구조가 [동기/비동기 & 블로킹/논블로킹](https://app.notion.com/p/2f93b7994291803bb718fc11687a9937)에서 정리한 **Async + Non-blocking**을 동기 코드처럼 읽히게 써주는 방법이다.
## Kotlin 예시
---
```kotlin
suspend fun fetchUser(id: Long): User {
    delay(1000) // 스레드를 막지 않고 이 코루틴만 중단
    return User(id)
}

fun main() = runBlocking {
    val a = async { fetchUser(1) }
    val b = async { fetchUser(2) }

    println("${a.await()}, ${b.await()}") // 두 작업이 동시에 진행되어 약 1초
}
```
> - 두 번 순차 호출했다면 약 2초가 걸리지만, **async로 동시에 시작**했기 때문에 약 1초에 끝난다.
> - **delay**는 스레드를 재우는 Thread.sleep과 달리 **코루틴만 중단**한다.
                                                                                           🔻
```kotlin
// 스레드 10만 개 : 메모리 부족 / 스레드 생성 실패 위험
repeat(100_000) { thread { Thread.sleep(1000) } }

// 코루틴 10만 개 : 문제 없이 동작
runBlocking { repeat(100_000) { launch { delay(1000) } } }
```
## launch vs async
---
> - **launch** : 결과가 필요 없는 작업 시작 → **Job** 반환 (fire and forget)
> - **async** : 결과가 필요한 작업 시작 → **Deferred** 반환, **await()**로 결과를 받는다.
## 구조적 동시성 (Structured Concurrency)
---
> - 코루틴은 **부모-자식 관계의 스코프(CoroutineScope)** 안에서 실행된다.
> - 부모가 취소되면 **자식도 함께 취소**되고, 자식이 예외로 실패하면 기본적으로 **부모에게 전파**된다.
> - 덕분에 코루틴이 어디선가 계속 살아있는 **누수**를 막고, 취소 / 에러 처리를 한곳에서 관리할 수 있다.
## Dispatcher (어느 스레드에서 실행할까)
---
> - **Dispatchers.Default** : CPU 연산용. 코어 수 기반의 공유 스레드 풀
> - [**Dispatchers.IO**](http://Dispatchers.IO) : 블로킹 I/O용 (파일, JDBC 등). Default보다 큰 스레드 풀
> - **Dispatchers.Main** : UI 스레드 (Android)
> - **주의** : Default에서 JDBC 같은 블로킹 호출을 하면 풀의 스레드를 점유해서 다른 코루틴이 밀린다. 이럴 때는 **withContext(**[**Dispatchers.IO**](http://Dispatchers.IO)**)** 로 감싸서 실행한다.
## 서버 관점에서 정리
---
> - 콜백이나 Reactor 체인 대신 **동기 코드처럼 읽히는 비동기 코드**를 쓸 수 있다. (Spring에서도 suspend 함수 컨트롤러를 지원)
> - **코루틴이 자동으로 논블로킹 I/O를 만들어주지는 않는다.** 블로킹 라이브러리(JDBC 등)를 그냥 호출하면 스레드를 그대로 점유하므로, R2DBC / WebClient 같은 논블로킹 라이브러리를 쓰거나 [Dispatchers.IO](http://Dispatchers.IO)에서 실행해야 한다.
> - Java 21의 **가상 스레드**는 블로킹 코드 스타일을 그대로 쓰면서 JVM이 스케줄링하고, **코루틴**은 suspend로 중단점을 명시한다는 점이 다르다.
