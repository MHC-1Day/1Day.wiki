## @ExtendWith(Mockito.class)

### @ExtendWith

- 단위 테스트에 공통적으로 사용할 확장 기능을 선언해주는 역할을 한다.
- `SpringExtension.class` 또는 `MockitoExtension.class` 를 많이 사용한다.
    - `SpringExtension.class` : SpringTestContext 프레임 워크와 Junit5 통합해 사용할때
    - `MockitoExtension.class` : Junit5 와 Mockito 를 연동해 테스트를 진행할 때

```java
@ExtendWith(MockitoExtension.class)
class HabitServiceTest {

    @InjectMocks private HabitService sut;
    @Mock private HabitRepository habitRepository;
		...
		..
}
```

### Mockito

- 개발자가 동작을 제어할 수 있는 가짜 객체를 지원하는 프레임워크
- Mock 객체를 이용해 객체의 원하는 결과 값을 Stub 할수 있어 이를 이용하여 단위테스트를 한다.

### @Mock

- 메서드는 갖고있지만 내부 구현이 없는 상태

### @Spy

- 모든 기능을 가지고 있는 완전한 객체
- Stub 하지 않는다면 원본 메소드를 그대로 사용한다.
- 대체서 `@Mock` 을 쓰는 것을 추천하지만, 외부 라이브러리를 이용한 테스트에는 `@Spy` 를 사용하는 것을 추천한다.

### Stub

- 다른 객체 대신에 가짜 객체를 주입하여 어떤 결과를 반환하고 정해진 답변을 준비 시킨다.
- 메소드를 호출해도 실제 코드는 실행하지 않기 때문에, 메소드의 행동을 미리 정해 두어야 한다.

## @SpringBootTest

- 통합 테스트를 위한 어노테이션이다
- **MockMvc 를 빈으로 등록시키지 않기 때문에**, 따로 어노테이션을 붙여줘야한다.
    - @AutoConfigureMockMvc
- 단점으로 스프링이 관리하고 있는 **모든 빈객체**를 등록시키고 통합 테스트를 진행하기 때문에 무겁다.

## @WebMvcTest

- @Controller, @ControllerAdvice 등과 같은 Web 레이어 관련 빈들만 등록하기 때문에 가볍다.
- 옵션을 통해 테스트할 특정 컨트롤러 클래스를 명시할 수 있다.
- Web 레이어 관련 빈들만 등록하기 때문에, Service, Repository 빈은 등록되지 않는다.

```java
@WebMvcTest(HabitController.class)
class HabitControllerTest {

    private final MockMvc mvc;
    @MockBean private HabitService habitService;
		...
		..
		// 생성자 주입 권장
		// 단일 생성자라면 @Autowired 안붙여도 된다.
		public HabitControllerTest(@Autowired MockMvc mvc) { this.mvc = mvc; }
}
```

### 생성자 주입을 권장하는 이유

https://madplay.github.io/post/why-constructor-injection-is-better-than-field-injection