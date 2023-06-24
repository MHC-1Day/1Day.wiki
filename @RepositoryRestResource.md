@RepositoryRestResource 는 어떤 원리로 RESTful api를 자동으로 만들어 주는가

### Spring Data REST 가 Contoller 를 찾아 실행하는 원리

- Spring Data REST 에서 제공하는 기능 (Spring MVC + Spring Data 가 결합된 프로젝트)
- Spring MVC Controller(@Controller, @RestController) 와 동일하게 작동
- DispatcherServlet 코드를 참고
    
    ```java
    ...
    mappedHandler = getHandler(processedRequest);
    ...
    HandlerAdapter ha = getHandlerAdapter(mappedHandler.getHandler());
    ...
    mv = ha.handle(processedRequest, response, mappedHandler.getHandler());
    ```
    
- Spring Data REST 에서 HandlerMapping(Controller 를 찾는 역할)의 구현체는 `RepositoryRestHandlerMapping`
    - URL 에 해당하는 Controller 가 있는지 체크하기 위한 메소드
    - RepositoryRestHandlerMapping.isHandler
    
    ```java
    @Override
    protected boolean isHandler(Class<?> beanType) {
        return AnnotationUtils.findAnnotation(beanType, RepositoryRestController.class) != null;
    }
    ```
    
- HandlerAdapter(찾은 Controller 를 실행하는 역할) 구현체는 `RepositoryRestHandlerAdapter`

### Repository interface 로 API 가 동작할 수 있는 이유

- Repository interface 가 API 로 동작 가능하도록 이미 만들어진 `@RepositoryRestController` 가 있기 때문
- `@RepositoryRestController` 의 구현체
    - `RepositoryController` : / URL 실행
    - `RepositoryEntityController` : /{Repository} URL 실행
    - `RepositoryPropertyReferenceController` : /{repository}/{id}/{property} URL 실행
    - `RepositorySearchController` : /{repository}/search/{search} URL 실행

- `RepositoryEntityController` 구현체를 참고하여 이해한 내용
    
    ```java
    @ResponseBody
    @RequestMapping(value = BASE_MAPPING, method = RequestMethod.GET)
    public CollectionModel<?> getCollectionResource(@QuerydslPredicate RootResourceInformation resourceInformation,
    			... {
    ...
    RepositoryInvoker invoker = resourceInformation.getInvoker();
    
    ...
    
    		Iterable<?> results = pageable.getPageable() != null //
    				? invoker.invokeFindAll(pageable.getPageable()) //
    				: invoker.invokeFindAll(sort);
    ...
    
    		return toCollectionModel(results, assembler, metadata.getDomainType(), baseLink)
    				.add(getCollectionResourceLinks(resourceInformation, pageable));
    ```
    
    - `getInvoker()` 를 통해 받아온 `RepositoryInvoker` 를 사용
    - invoker 의 `invokeFindAll()` 를 호출하여 result 를 만듦

### 참고

- https://github.com/spring-projects/spring-data-rest/tree/master/spring-data-rest-webmvc/src/main/java/org/springframework/data/rest/webmvc
- https://blog.woniper.net/347