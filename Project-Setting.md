### 프로젝트 세팅

- Java, Spring 버전
    - Java 17, Spring Boot 3.2.x, 3.3.x
    
- DB
    - RDB - MySQL9

- 배포(CI/CD)
    - github action

```yaml
controller -> **service** -> repository(JpaRepository)
```

- 테스트
    - **단위 테스트(비즈니스 로직만)**
    - ~~통합 테스트~~
    - ~~테스트 X  ⇒ 나중에 힘들어짐~~
- 코드 컨벤션
    - code style
        - https://bestinu.tistory.com/64
        - 위 링크 따라서 naver formatter 적용하기(checkStyle은 선택입니다! 저는 안했음)
    - 생성 패턴
        - 빌더, 생성자, 정적 팩토리
    - 네이밍 규칙(requets, response Dto)
        - request, response
        - 동사 + 명사 + request/response
            - createUserRequest
            - EditUserNameRequest
            - EditUserNameResponse
    - Record
        - 사용해도 좋지 않을까?
    - Test
        - @DisplayName (국문)
    
    ```yaml
    class Example {
    	
    		private final AAAA aaaa;
    		
    		public void execute() {
    				aaaa.aa();
    		}
    }
    
    ```
    
- 브랜치 전략
    - ~~git flow~~
        
        ![Untitled](attachment:9e12a710-8091-4a89-9bc7-8fda270577f6:Untitled.png)
        
    - **trunk base**
        
        ![Untitled](attachment:cb7deecf-0e1b-403f-bde3-e54a73cbe25f:Untitled.png)
        
- 코드 리뷰
    - 코드 컨벤션 관련
    - ~~P1(꼭 반영해주세요), P2(가능하면 반영해주세요), P3(참고만 하세요)~~
    - 알잘딱
- PR 템플릿
    
    ```yaml
    📄 변경 사항
    🤔 고민되는 부분
    ```
    
- 사용하고 싶은 라이브러리
    - **QueryDSL**
    - **Redis**
    - P6spy

---

팀 회의에서 논의할 것

- 프로젝트 관리를 어떤 도구로 할지
    - jira, github, …
- 로그인 수단
    - oauth, email
- 문서화 수단
    - swagger, restdocs