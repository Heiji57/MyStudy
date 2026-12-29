> **색깔 규칙으로 균형을 유지하는 이진 탐색 트리 ( = 최악의 경우에도 탐색 / 삽입 / 삭제가 O(log n))**
> <table_of_contents/>
## Red-Black Tree란?
---
> - 노드마다 **RED / BLACK 색**을 하나씩 가지는 이진 탐색 트리(BST)이다.
> - 삽입이나 삭제로 색깔 규칙이 깨지면 **색 변경과 회전**으로 고치고, 그 과정에서 균형이 맞춰진다. ( = 자가 균형 이진 탐색 트리)
> > **Red-Black Tree가 왜 나왔냐?**
> BST는 왼쪽에 작은 값, 오른쪽에 큰 값을 두어서 탐색할 때마다 범위를 좁혀간다. 그래서 탐색 속도는 **트리의 높이**가 결정한다.
> 그런데 1, 2, 3, 4, 5처럼 **정렬된 순서**로 넣으면 한쪽으로만 길어져서 연결 리스트와 똑같아진다. → 탐색이 **O(n)**왼쪽은 일반 BST, 오른쪽은 Red-Black Tree에 1부터 5까지 순서대로 넣은 결과
![](../assets/de4d2b31837d.svg)
> - 같은 1 \~ 5를 순서대로 넣어도 Red-Black Tree는 높이가 낮게 유지된다.
> - 100만 개를 정렬된 순서로 넣으면 일반 BST는 높이가 **100만**이지만, Red-Black Tree는 아무리 커도 **40을 넘지 않는다.**
## 5가지 규칙
---
> >
> 1. 모든 노드는 RED 또는 BLACK이다.
> 2. 루트는 BLACK이다.
> 3. 모든 NIL(비어 있는 자식)은 BLACK이다.
> 4. **RED의 자식은 BLACK이다.** ( = RED가 연속으로 나올 수 없다)
> 5. **어떤 노드에서 그 아래 NIL까지 가는 모든 경로에는 같은 개수의 BLACK이 있다.** ( = Black Height가 같다)
> → 외울 때는 4번과 5번이 핵심이다. 균형은 이 두 규칙에서 나온다.
![](../assets/2f3cb6af031e.png)
### 규칙만 지키는데 왜 균형이 맞을까?
> - 5번 때문에 모든 경로의 **BLACK 개수는 같다.** 경로마다 길이가 다르다면 그 차이는 **RED의 개수**뿐이다.
> - 4번 때문에 RED는 연속될 수 없다. 그래서 RED는 많아야 **BLACK 사이사이에 하나씩**만 낄 수 있다.
> > **ex** - 경로마다 BLACK이 3개라면
> 가장 짧은 경로 : B - B - B → **3**
> 가장 긴 경로 : B - R - B - R - B - R → **6**
> → 가장 긴 경로가 가장 짧은 경로의 **2배를 넘을 수 없다.** 그래서 한쪽으로만 길어지는 일이 생기지 않는다.
> - 이걸 식으로 쓰면 노드가 n개일 때 높이는 **2 × log₂(n + 1) 이하**이다. → O(log n)
## 회전 (Rotation)
---
> - 노드의 부모 - 자식 관계를 바꿔서 **높이를 조절**하는 연산이다.
> - 포인터 몇 개만 바꾸면 되기 때문에 **O(1)**이다.
![](../assets/5b9476723c7d.svg)
> - 오른쪽 회전을 하면 17이 올라가고 50이 내려온다. 이때 **23은 17의 오른쪽에서 50의 왼쪽으로** 옮겨진다. 왼쪽 회전은 정확히 반대다.
> > **23을 옮겨도 되는 이유**
> 23은 17보다 크고 50보다 작다. 회전 전후 모두 순서가 **9 → 17 → 23 → 50 → 76** 으로 같다.
> → 회전은 **모양만 바꾸고 정렬 순서는 그대로** 둔다.
## 삽입
---
> - BST처럼 자리를 찾아서 **RED로** 넣고, 깨진 규칙이 있으면 고친다.
> > **왜 하필 RED로 넣을까?**
> BLACK으로 넣으면 그 경로만 BLACK이 하나 늘어나서 **5번 규칙이 무조건 깨진다.** 트리 전체와 관련된 규칙이라 고치기 어렵다.
> RED로 넣으면 BLACK 개수가 그대로라 5번은 안 깨진다. 부모가 RED일 때만 **4번이 깨지고**, 그 주변만 고치면 된다.
> - 부모가 BLACK이면 아무것도 깨지지 않는다. → 바로 끝
> - 부모가 RED이면 **삼촌(부모의 형제)의 색**을 보고 3가지로 나뉜다.
> - 아래 그림에서 **N**은 새 노드, **P**는 부모, **G**는 조부모, **U**는 삼촌이고, 번호가 붙은 삼각형은 서브트리다. **회색 노드가 BLACK**이다.
### Case 1 : 삼촌이 RED → 색만 바꾼다
![](../assets/ab22d5a198bd.png)
> - G의 BLACK을 P와 U에게 **하나씩 내려준다**고 생각하면 된다. 경로마다 BLACK 개수는 그대로다.
> - G가 RED가 되면서 G의 부모와 또 RED가 연속될 수 있다. → G를 새 노드처럼 보고 **위로 올라가며 반복**한다.
### Case 2 : 삼촌이 BLACK + 꺾인 모양 → 펴준다
![](../assets/1aed4af6d514.png)
> - G → P → N이 꺾여 있으면 P를 기준으로 회전해서 **일직선으로** 만든다. 아직 RED가 연속이라 끝난 것이 아니고, **Case 3으로 이어진다.**
### Case 3 : 삼촌이 BLACK + 일직선 모양 → 회전하고 끝낸다
![](../assets/afb61398d133.png)
> - G를 기준으로 회전해서 가운데 값인 P를 올리고, P는 BLACK / G는 RED로 바꾼다.
> - 맨 위가 원래대로 BLACK이라서 위쪽에는 영향이 없다. → **여기서 끝난다.**
> - 그래서 삽입할 때 회전은 **최대 2번**이다. (Case 2에서 1번 + Case 3에서 1번)
### 직접 넣어보기 : 10, 20, 30, 15, 12
![](../assets/6840f90e6aa3.svg)
> - **30** : 10 - 20 - 30이 일직선이고 삼촌이 없다. ( = NIL이라 BLACK) → 회전해서 20이 루트가 된다.
> - **15** : 부모 10과 삼촌 30이 모두 RED → 둘을 BLACK으로 바꾼다. 20은 RED가 되지만 루트라서 다시 BLACK이 된다.
> - **12** : 10 - 15 - 12가 꺾인 모양 → 먼저 펴고, 다시 회전한다.
## 삭제
---
> - 삭제할 노드의 자식이 2개면 **후임자(오른쪽 서브트리의 최솟값)**의 값을 가져오고, 실제로는 후임자를 지운다. → 실제로 사라지는 노드의 자식은 항상 1개 이하이다.
> - **RED가 사라지면** BLACK 개수가 그대로라서 고칠 것이 없다.
> - **BLACK이 사라지면** 그 경로만 BLACK이 하나 부족해져서 5번 규칙이 깨진다.
> → 삽입은 "RED 연속"을, 삭제는 **"BLACK 부족"**을 고치는 과정이다.
> > **BLACK이 부족해졌을 때**
> 그 자리에 올라온 자식이 RED이면 **BLACK으로 바꾸면 끝**이다.
> BLACK이면 **형제에게서 BLACK을 빌려온다.** 그래서 삽입은 삼촌을 보고, 삭제는 **형제**를 본다.
<details>
<summary>**삭제의 4가지 경우 (부족한 노드가 왼쪽일 때)**</summary>
	> - 그림에서 **N**은 BLACK이 부족한 노드, **P**는 부모, **S**는 형제, **SL / SR**은 조카(가까운 쪽 / 먼 쪽)이다. **회색 노드가 BLACK**이다. (출처 : Wikimedia Commons, Public domain)
> - **1. 형제가 RED** : 형제와 부모의 색을 바꾸고 부모를 왼쪽으로 회전한다. → 형제가 BLACK인 아래 경우로 바뀐다.
> ![형제가 RED인 경우](../assets/967c8ab8ec35.png)
> - **2. 형제가 BLACK, 조카가 둘 다 BLACK** : 빌려올 것이 없다. 형제를 RED로 바꿔서 양쪽을 똑같이 부족하게 만들고, 문제를 **부모로 올린다.** 부모가 RED였으면 BLACK으로 바꾸고 끝난다.
> ![부모가 BLACK → 부모에서 다시 반복](../assets/612a1430b788.png)
> ![부모가 RED → 색만 바꾸고 끝](../assets/565ac1fccb7b.png)
> - **3. 형제가 BLACK, 가까운 조카만 RED** : 형제와 가까운 조카의 색을 바꾸고 형제를 오른쪽으로 회전한다. → 4번으로 바뀐다.
> ![가까운 조카만 RED (형제 S 아래쪽만 그린 그림)](../assets/988ecaf85dae.png)
> - **4. 형제가 BLACK, 먼 조카가 RED** : 형제가 부모의 색을 물려받고, 부모와 먼 조카는 BLACK이 된다. 부모를 왼쪽으로 회전하면 **끝난다.**
> ![먼 조카가 RED (흰색 노드는 RED / BLACK 둘 다 가능)](../assets/55f5073d30a9.png)
> → 회전은 최대 3번이다. 부족한 노드가 오른쪽이면 방향만 반대로 하면 된다.
</details>
## 구현 방법 (삽입)
---
```java
class RedBlackTree {
    static final boolean RED = true, BLACK = false;

    static class Node {
        int key;
        boolean color = RED;            // 새 노드는 항상 RED
        Node left, right, parent;
        Node(int key) { this.key = key; }
    }

    Node root;

    void insert(int key) {
        Node parent = null, cur = root;
        while (cur != null) {           // 1. BST처럼 자리를 찾는다
            parent = cur;
            if (key == cur.key) return; // 중복은 무시
            cur = key < cur.key ? cur.left : cur.right;
        }
        Node node = new Node(key);
        node.parent = parent;
        if (parent == null) root = node;
        else if (key < parent.key) parent.left = node;
        else parent.right = node;

        fixInsert(node);                // 2. 깨진 규칙을 고친다
    }

    void fixInsert(Node n) {
        while (n.parent != null && n.parent.color == RED) {
            Node p = n.parent, g = p.parent;    // 부모가 RED면 조부모는 반드시 있다
            boolean left = (p == g.left);
            Node u = left ? g.right : g.left;

            if (u != null && u.color == RED) {  // Case 1 : 삼촌이 RED
                p.color = BLACK;
                u.color = BLACK;
                g.color = RED;
                n = g;                          // 조부모에서 다시 검사
                continue;
            }
            if (n == (left ? p.right : p.left)) { // Case 2 : 꺾인 모양
                if (left) rotateLeft(p); else rotateRight(p);
                p = n;                          // 회전 후 n이 부모 자리로 올라옴
            }
            p.color = BLACK;                    // Case 3 : 일직선 모양
            g.color = RED;
            if (left) rotateRight(g); else rotateLeft(g);
            break;
        }
        root.color = BLACK;
    }

    void rotateLeft(Node x) {
        Node y = x.right;
        x.right = y.left;                       // y의 왼쪽 자식을 x에게 넘김
        if (y.left != null) y.left.parent = x;
        replace(x, y);
        y.left = x;                             // x가 y의 왼쪽 자식이 됨
        x.parent = y;
    }

    void rotateRight(Node x) {
        Node y = x.left;
        x.left = y.right;
        if (y.right != null) y.right.parent = x;
        replace(x, y);
        y.right = x;
        x.parent = y;
    }

    void replace(Node x, Node y) {              // x 자리에 y를 연결
        y.parent = x.parent;
        if (x.parent == null) root = y;
        else if (x == x.parent.left) x.parent.left = y;
        else x.parent.right = y;
    }
}
```
## 어디에 쓰일까?
---
> - **epoll의 관심 목록** : fd를 자주 추가 / 삭제하면서 빠르게 찾아야 한다. ([Nginx](https://app.notion.com/p/4363b799429180fab9f3ceba5a4ba5f1)의 epoll 부분 참고)
> - **Java TreeMap / TreeSet** : key가 정렬된 상태로 유지된다.
> - **Java HashMap** : 한 버킷에 충돌이 많이 쌓이면 연결 리스트를 Red-Black Tree로 바꾼다. (Java 8부터, 노드 8개 이상 + 테이블 크기 64 이상) → 최악의 탐색이 O(n)에서 O(log n)으로 줄어든다.
> - **Linux CPU 스케줄러** : 다음에 실행할 작업을 고를 때 사용한다.
> 그런데 여기서 의문이 들 수 있다. - "**해시 테이블은 O(1)인데 왜 굳이 트리를 쓰지?**"
	→ 해시는 순서가 없다. **정렬된 순회, 범위 검색, 최솟값 찾기**가 필요하면 트리를 써야 한다. 또 해시는 크기를 늘리는 순간 느려지지만, 트리는 항상 O(log n)이 보장된다.
### AVL Tree / B-Tree와의 차이
> > **AVL Tree**
> 양쪽 높이 차이를 1 이하로 유지해서 **더 엄격하게 균형**을 맞춘다. → 탐색은 조금 더 빠르지만, 삭제할 때 회전이 O(log n)번까지 생길 수 있다.
> Red-Black Tree는 균형을 조금 양보하고 **회전 횟수를 상수로 제한**했다. → 삽입 / 삭제가 잦으면 유리하다.
> > **B-Tree**
> 노드 하나에 key를 여러 개 담아서 높이를 훨씬 낮춘다. → 노드 하나를 읽는 비용이 큰 **디스크**에 유리해서 DB 인덱스에 쓰인다.
> Red-Black Tree는 **메모리** 안에서 쓰기 좋다.
## 시간 복잡도
---
<table header-row="true">
<tr>
<td>연산</td>
<td>일반 BST (최악)</td>
<td>Red-Black Tree (최악)</td>
<td>회전 횟수</td>
</tr>
<tr>
<td>**탐색**</td>
<td>O(n)</td>
<td>O(log n)</td>
<td>없음</td>
</tr>
<tr>
<td>**삽입**</td>
<td>O(n)</td>
<td>O(log n)</td>
<td>최대 2번</td>
</tr>
<tr>
<td>**삭제**</td>
<td>O(n)</td>
<td>O(log n)</td>
<td>최대 3번</td>
</tr>
</table>
