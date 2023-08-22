<html>
<body>
<!--StartFragment--><h1>👽 Git Hub 협업 규칙 (커밋 컨벤션)</h1>
<p><a href="https://2jinishappy.tistory.com/337">링크</a>를 참조하여 Pull Request Template를 생성, 양식에 맞게 작성하자!</p>
<p><a href="https://velog.io/@shin6403/Git-git-%EC%BB%A4%EB%B0%8B-%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0">커밋 컨벤션 참조</a> / <a href="https://kdjun97.github.io/git-github/commit-convention/">참조 2</a></p>
<h3>브랜치 명 규칙</h3>
<pre><code class="language-java">작업명/이슈 번호/커밋타입

ex) post_CRUD/1/feature
ex) entity/2/init
</code></pre>
<h3><strong>Commit Message (제목, 본문, 꼬리말)</strong></h3>
<pre><code>type: Subject -&gt; 제목
(한칸 띄우기)
body(생략 가능) -&gt; 본문
(한칸 띄우기)
footer(생략 가능) -&gt; 꼬리말
</code></pre>
<h3>Commit Type (제목)</h3>
<pre><code class="language-jsx">[말머리] 작업 내용

ex) [feature] 게시글 작성 기능
</code></pre>
<ul>
<li><code>feature</code> : 새로운 기능 추가</li>
<li><code>fix</code> : 버그 수정</li>
<li><code>docs</code> : 문서 수정</li>
<li><code>refactor</code> : 코드 리팩토링</li>
<li><code>test</code> :  테스트 코드 추가</li>
<li><code>init</code> : 프로젝트 초기 생성</li>
<li><code>style</code> :코드 포맷팅, 세미콜론 누락, 이후 코드 변경이 없는 경우</li>
<li><code>design</code> :CSS 등 사용자 UI 디자인 변경</li>
</ul>
<h3>Body (본문)</h3>
<ol>
<li>코드를 모르는 사람도 이해할 수 있도록 상세히 작성</li>
<li><code>어떻게</code> 보다는, <code>무엇을</code> , <code>왜</code> 변경했는 지에 대해 작성</li>
</ol>
<h3>Footer (꼬리말)</h3>
<p>1**.** 이슈 트래커 ID를 작성</p>
<p>2**.** 여러개의 이슈 번호는 ,로 구분</p>
<p>3**.** 이슈 트래커 유형은 아래와 같다</p>


Issue Tracker | 설명
-- | --
Fixes: | 이슈 수정 중
(아직 해결되지 않은 경우) |  
Resolves: | 이슈를 해결한 경우
Ref: | 참조할 이슈가 있을 때 사용
Related to: | 해당 커밋에 관련된 이슈 번호
(아직 해결되지 않은 경우) |  


<p>ex) Footer에 <strong><code>Fixes: #1</code></strong> 이라고 작성하고 commit을 할 경우, 자동으로 issue #1과 매칭이 된다.</p>
<p>또한, **<code>Resolves: #1</code>**으로 이슈를 해결했다고 명시하면 그 이슈는 사라진다.</p>
<h3>Pull Request 주의 사항</h3>
<p>&lt;aside&gt;
🐱 1.  <strong>커밋 어느정도 쌓이면 PR 올리기</strong></p>
<p>(커밋은 사소한 단위로 하되, Pull Request는 한 번에 올리는 것이 좋음!</p>
<p>예를 들어 게시글 작성을 구현하면 커밋은 컨트롤러, 서비스, 레퍼지토리 따로 하더라도 PR은 게시글 작성 기능. 이라고 한 번에 올리기)</p>
<blockquote>
<blockquote>
<p>상황에 따라 유동적으로 자주 올리셔도 관계 없음</p>
</blockquote>
</blockquote>
<ol>
<li>
<p><strong>충돌 시 Merge 후 PR 하기</strong></p>
</li>
<li>
<p><strong>한 명이 PR 시 모두 Sync Fork</strong></p>
<p>이때 슬랙에 올릴 테니 Sync 맞춘 뒤 이모지 달아서 확인하기!</p>
</li>
</ol>
<p>&lt;/aside&gt;</p>
<!--EndFragment-->
</body>
</html># 👽 Git Hub 협업 규칙 (커밋 컨벤션)

[[링크](https://2jinishappy.tistory.com/337)](https://2jinishappy.tistory.com/337)를 참조하여 Pull Request Template를 생성, 양식에 맞게 작성하자!

[[커밋 컨벤션 참조](https://velog.io/@shin6403/Git-git-%EC%BB%A4%EB%B0%8B-%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)](https://velog.io/@shin6403/Git-git-%EC%BB%A4%EB%B0%8B-%EC%BB%A8%EB%B2%A4%EC%85%98-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0) / [[참조 2](https://kdjun97.github.io/git-github/commit-convention/)](https://kdjun97.github.io/git-github/commit-convention/)

### 브랜치 명 규칙

```java
작업명/이슈 번호/커밋타입

ex) post_CRUD/1/feature
ex) entity/2/init
```

### **Commit Message (제목, 본문, 꼬리말)**

```
type: Subject -> 제목
(한칸 띄우기)
body(생략 가능) -> 본문
(한칸 띄우기)
footer(생략 가능) -> 꼬리말
```

### Commit Type (제목)

```jsx
[말머리] 작업 내용

ex) [feature] 게시글 작성 기능
```

- `feature` : 새로운 기능 추가
- `fix` : 버그 수정
- `docs` : 문서 수정
- `refactor` : 코드 리팩토링
- `test` :  테스트 코드 추가
- `init` : 프로젝트 초기 생성
- `style` :코드 포맷팅, 세미콜론 누락, 이후 코드 변경이 없는 경우
- `design` :CSS 등 사용자 UI 디자인 변경

### Body (본문)

1. 코드를 모르는 사람도 이해할 수 있도록 상세히 작성
2. `어떻게` 보다는, `무엇을` , `왜` 변경했는 지에 대해 작성

### Footer (꼬리말)

1**.** 이슈 트래커 ID를 작성

2**.** 여러개의 이슈 번호는 ,로 구분

3**.** 이슈 트래커 유형은 아래와 같다

| Issue Tracker | 설명 |
| --- | --- |
| Fixes: | 이슈 수정 중
(아직 해결되지 않은 경우) |
| Resolves: | 이슈를 해결한 경우 |
| Ref: | 참조할 이슈가 있을 때 사용 |
| Related to: | 해당 커밋에 관련된 이슈 번호
(아직 해결되지 않은 경우) |

ex) Footer에 **`Fixes: #1`** 이라고 작성하고 commit을 할 경우, 자동으로 issue #1과 매칭이 된다.

또한, **`Resolves: #1`**으로 이슈를 해결했다고 명시하면 그 이슈는 사라진다.

### Pull Request 주의 사항

<aside>
🐱 1.  **커밋 어느정도 쌓이면 PR 올리기**

(커밋은 사소한 단위로 하되, Pull Request는 한 번에 올리는 것이 좋음! 

예를 들어 게시글 작성을 구현하면 커밋은 컨트롤러, 서비스, 레퍼지토리 따로 하더라도 PR은 게시글 작성 기능. 이라고 한 번에 올리기)

>> 상황에 따라 유동적으로 자주 올리셔도 관계 없음

1. **충돌 시 Merge 후 PR 하기**
2. **한 명이 PR 시 모두 Sync Fork**
    
    이때 슬랙에 올릴 테니 Sync 맞춘 뒤 이모지 달아서 확인하기!
    
</aside>