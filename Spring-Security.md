- Spring Security 는 스프링 기반의 어플리케이션 보안을 담당하는 프레임워크이다.
- 사용자 인증, 권한, 보안처리를 간단하지만 강력하게 구현할 수 있다.
- Filter 기반으로 동작하기 때문에 Speinf MVC 와 분리되어 동작한다.

### 접근 주체 (Principal)

- 보안 시스템이 작동되고 있는 애플리케이션에 접근하는 유저

### 인증 (Authentication)

- 접근한 유저를 식별하고, 애플리케이션에 접근할 수 있는지 검사

### 인가 (Authorize)

- 인증된 유저가 애플리케이션의 기능을 이용할 수 있는지 검사
<img width="1117" alt="1" src="https://github.com/MHC-1Day/1Day/assets/31503178/94f08036-621f-4d11-99bd-6bdfa54d2177">

## 초기화
<img width="723" alt="2" src="https://github.com/MHC-1Day/1Day/assets/31503178/857e1f75-e24e-41e4-a634-40fc9072ab5e">

- Spring Security 에서는 인증,인가에 대한 처리를 여러개의 연쇄적인 필터를 통해 실행 한다.
- 설정은 `WebSecurityConfigurerAdapter` 를 구현한 설정 파일의 내용을 기반으로 필터를 생성한다.
    - 현재는 `SecurityFilterChain` 을 bean 으로 등록하여 대체한다.
    - 바뀐 사용법
        - 현재 `WebSecurityConfigurerAdapter` 는 Deprecated 되었고 다른 방식으로 사용한다.
        - `SecurityFilterChain` 을 bean 으로 등록하는 것.
        
        ```java
        @Configuration
        public class SecurityConfiguration {
        
            @Bean
            public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
                http
                    .authorizeHttpRequests((authz) -> authz
                        .anyRequest().authenticated()
                    )
                    .httpBasic(withDefaults());
                return http.build();
            }
        
        }
        ```
        
        - 추가로 http security 가 아닌, web security 도 사용 방법이 바뀌었습니다.
        
        ```java
        @Configuration
        public class SecurityConfiguration {
        
            @Bean
            public WebSecurityCustomizer webSecurityCustomizer() {
                return (web) -> web.ignoring().antMatchers("/ignore1", "/ignore2");
            }
        
        }
        ```
        
        - https://spring.io/blog/2022/02/21/spring-security-without-the-websecurityconfigureradapter
- 이때, 실제로 생성하는 클래스가 바로 `HttpSecurity` 이다.
- 설정 파일 별로 필터 목록을 갖게 된 후, 이 필터들은 `WebSecurity` 클래스에게 전달 된다.
- `WebSecurity` 는 각각 설정 클래스로 부터 필터 목록들을 전달받고, 다시 `FilterChainProxy` 를 생성자의 인자로 전달한다.
- 결국 `FilterChainProxy` 는 각각의 설정 클래스 별(`SecurityConfig1`, `SecurityConfig2`) 로 필터 목록들을 갖고 있는 형태가 된다.

## 사용자 요청 후
<img width="652" alt="3" src="https://github.com/MHC-1Day/1Day/assets/31503178/f1261f55-7261-4c8b-bbd5-4d83100f555a">

- 사용자가 요청을 하면 먼저 `DelegatingFilterProxy` 가 가장 먼저 그 요청을 받고, `FilterChainProxy` 에게 요청을 위힘한다.
- `DelegatingFilterProxy` 는 서블릿 필터 이며 위임할 때에는 `springSecurityFilterChain` 이라는 이름을 가진 bean 을 찾게 되는데, 그 bean 이 위에서 등록된(`FilterChainProxy` ← `WebSecurity` ← `HttpSecurity` ← `WebSecurityConfigurerAdapter` ) `FiterChainProxy` 다
- 위임받은 요청을 가지고 각각의 Filter 들에게 순서대로 요청을 맡긴다.
- 이때, 수행되는 메소드가 `doFilter` 이다.

## FilterChain
<img width="1116" alt="4" src="https://github.com/MHC-1Day/1Day/assets/31503178/20ad158c-c2fd-4b0b-b87d-44e8c103d230">

### SecurityContextPersistenceFilter

- `SecurityContextRepository` 에서 `SecurityContext` 를 가져오거나 생성
- `SecurityContextRepository` 는 내부적으로 `HttpSessionSecurityContextRepository` 클래스를 가진다.
- `HttpSessionSecurityContextRepository` 클래스가 `SecurityContext` 객체를 생성하고, 세션에 저장한다. 또, 세션에 저장된 `SecurityContext` 를 조회하고 참조하는 클래스이다.
- `SecurityContextRepository` 에서는 `loadContext` 메소드로 인증을 시도한 사용자가 이전에 세션에 저장한 이력이 있는지 확인다.
    - 처음 인증하거나 혹은 익명 사용자일 경우
        - 세션에 저장된 것이 없으므로, `SecurityContext` 를 생성한다.
        - `SecurityContextHolder` 안에 저장하고 다음 필터를 실행
    - 이력이 있을 경우
        - `SecurityContext` 를 꺼내와서 `SecurityContextHolder` 에 저장
- 모든 작업을 마쳐 최종적으로 클라이언트에게 인증하기 직전에는 항상 `ClearSecurityContext` 를 실행한다.

### LogoutFilter

- 로그아웃 요청을 처리
- 로그아웃 요청 시에만 실행한다.

### UsernamePasswordAuthenticationFilter

- ID , Password 를 사용하는 실제 Form 기반 유저 인증을 처리
- 인증 객체를 만들어서 `Authentication` 객체를 만들어 아이디, 패스워드를 저장하고 `AuthenticationManager` 에게 인증 처리를 맡긴다.
    - Authentication
        - `Authentication` 객체는 인증 시 id 와 password 를 담고 인증 검증을 위해 전달외어 사용된다.
        - 인증 후 최종 인증 결과(user 객체, 권한정보) 를 담고 `SecurityContext` 에 저장되어 전역적으로 참조가 가능하다
        - 사용자의 인증 정보를 저장하는 토큰 개념

- `AuthenticationManager` 가 실질적인 인증 검증 단계를 총괄하는 클래스인 `AuthenticationProvider` 에게 인증 처리를 위임한다.
- `AuthenticationProvider` 가 `UserDetailService` 와 같은 서비스를 사용해서 인증을 검증한다.

- 최종적으로 인증을 성공한 경우, 인증에 성공한 결과를 담은 인증객체(Authentication) 를 생성한 다음 `SecurityContext` 에 저장한다.
- 인증 후 후속처리를 할때, `SessionManagementFilter` 가 가진 `Register` `SessionInfo`, `SessionFixation`, `Concurrentsession` 을 인증을 시도하는 당시 동시에 진행한다.

### ConcurrentSessionFilter

- 동시 세션과 관련된 필터
- 현재 사용자 계정으로 인증을 받은 사용자가 두 명 이상일 때 실행되는 필터
- 이미 로그인을 했는데, 같은 계정으로 다른사람이 로그인을 시도하거나 다른 곳에서 다시 로그인을 시도할 때 세션이 두 개 이상으로 늘어날 수 있다.
- `ConcurrentSessionFilter` 는 위 같은 상황과 동시 세션과 관련된 필터이다.

- 현재 필터는 매 요청마다 현재 사용자가 세션이 만료되었는지 확인한다.
- 이 때 `session.expireNow` 의 값으로 만료 설정을 구분한다.
- 만약 사용자가 리소스 접근 중이다가 `session.expireNow` 값이 `true` 가 되면 해당 사용자를 로그아웃하고 요청 실패를 던집니다.

### RemeberMeAuthenticationFilter

- 세션이 사라지거나 만료 되더라도, 쿠키 또는 DB 를 사용하여 저장된 토큰 기반으로 인증을 처리
- `remember-me` 기능을 활성하고, 이미 인증을 받고 세션이 만료되었을 때 실행되는 필터이다.
- 세션이 만료되거나 무효화되어서 세션안에 있는 `SecurityContext` 내의 인증 객체가 `null` 일 경우 해당 필터가  작동한다.
- 인증 객체가 `null` 일 경우에 현재 사용자가 요청하는 `request header` 에 `remember-me` `cookie` 값을 헤더에 저장한 상태로 왔을 때, 이 필터가 접속한 사용자 대신에 인증처리를 시도한다.

### AnonymousAuthenticationFilter

- 사용자 정보가 인증되지 않았다면 익명 사용자 토큰을 반환
- 익명 사용자 필터는 이 필터가 호출되는 시점까지, 인증 시도를 하지않고 권한도 없이 어떤 자원에 바로 접속을 시도하는 경우 실행됩니다.
- 이 필터는 인증되지 않은 사용자가 접근했을 때 `annonymouseAuthenticationToken`을 만들어서 `SecurityContext` 객체에 저장하는 역할을 한다.

### SessionManagementFilter

- 로그인 후 Session 과 관련된 작업을 처리한다
- 이 필터는 조건이 현재 세션에 `SecurityContext` 이 없거나 세션이 `null` 인 경우에 동작한다.
- 해당 필터에서는 `SessionInfo` 등록, `SessionFixation`, `ConcurrentSession` 을 진행한다.
    - Register SessionInfo
        - 사용자의 세션 정보가 등록된다.
        - 인증에 성공한 이후에 일반적으로 `succsessHandler` 등으로 다음 페이지 (가령 루트페이지) 로 이동할텐데, 다시 시큐리티 필터가 세션에 최종적으로 인증에 성공한 인증객체(SecurityContext) 를 세션에 저장하는 처리를 응답 직전에 처리한다.
        - 처리 후 응답으로 해당 리소스로 이동하게 된다.
    - SessionFixation
        - 세션 고정 보호로 인증에 성공한 시점에 새롭게 쿠키가 발급되며, 인증을 시도하기 전에 이전에 쿠키가 삭제되고 새로운 쿠키가 발급되도록 작동한다.
    - ConcurrentSession
        - 사용자가 인증에 성공했다면 해당 사용자 계정으로 동시점에 세션이 존재하는지 확인한다.
        - 상황 예시
            
            A 라는 사람이 로그인을 하고 후에 B라는 사람이 같은 계정으로 로그인을 했다는 상황을 가정했을 때
            
            먼저, A라는 사람은 성공적으로 인증을 받고 세션에 저장됩니다.
            
            이후에 B라는 사람이 인증을 시도하게 되면 해당 필터에서 동시 세션을 처리하게 되고, Spring Security 설정 내역에 따라 세션 처리를 진행 합니다. 이 때, 두 가지 전략을 따릅니다.
            
        - 현재 시점 사용자 인증 X
            - 인증 자체를 실행하지 못하도록 인증관련 예외를 날립니다.
            - 만약에 이 시스템이 동일한 계정으로 생성할 수 있는 세션의 개수가 하나라고 지정되어 있는 경우, 현재 사용자 인증 시도를 차단합니다.
            - `SessionAuthenticationException` 를 던집니다.
        - 이전 사용자 인증 만료
            - 현재 사용자는 인증을 계속하고, 이전 사용자의 세션을 만료시킨다.
            - B 사용자를 인증하며 첫 번째 사용자의 세션을 만료하는 설정을 합니다.
            - 이전 계정 세션을 `session.expireNow` 를 `false` 로 바꾸게 되고 이때 A 사용자는 리소스에 접근 시 `ConcurrentSessionFilter` 에 걸려 더 이상 해당 인증을 사용하지 못하게 됩니다.

### ExceptionTranslationFilter

- 필터 체인 내에서 발생되는 인증, 인가 예외를 처리
- 인증, 인가 예외가 발생할 경우 실행
- 인증과 인가에 대해 각각 `AccessDeniedException`, `AuthenticationException` 예외를 던진다.
- `chain.doFilter` 로 바로 다음 필터로 넘기는 것을 `try, catch` 로 감싸서 예외를 처리한다.

### FilterSecurityInterceptor

- 권한 부여와 관련한 결정을 `AccessDecisionManager` 에게 위임해 권한 부여 결정 및 접근 제어 처리를 한다.
- Check Authenticated
    - 인증 객체가 존재하는지 확인합니다.
    - 인증 객체가 없으면 즉시 인증 예외를 날리는데, 인증 객체가 없으면 인가 판단이 불가능 하기 때문이다.
    - 인증 객체가 있다면, 아래의 동작을 수행
- AccessDecisionManager
    - Spring Security 의 인가는 `AccessDecisionManager` 가 담당합니다.
    - 인가 처리를 하며 `AccessDecisionManager` 가 내부적으로 `accessDecisionVoter` 를 실행합니다.
    - 권한이 없으면 `AccessDeniedException`을 날립니다.
- accessDecisionVoter
    - 접근하고자하는 자원의 승인과 거부를 판단합니다.

## 참고
* https://bamdule.tistory.com/52
* https://gngsn.tistory.com/160#google_vignette