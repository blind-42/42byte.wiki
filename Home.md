# 42Byte Wiki 
> 한 줄 요약
 추가 내용
# 회의록
|날 짜|회 차|
|------|---|
|21.12.09(목)| <a href="https://github.com/blind-42/Blind42/wiki/21.12.09(%EB%AA%A9)-%ED%9A%8C%EC%9D%98%EB%A1%9D-%EC%A0%9C-1%ED%9A%8C">제 1회</a>|
|21.12.22(수)| <a href="https://github.com/blind-42/Blind42/wiki/21.12.22(%EC%88%98)-%ED%9A%8C%EC%9D%98%EB%A1%9D-%EC%A0%9C-2%ED%9A%8C">제 2회</a>|
|21.12.29(수)| <a href="https://github.com/blind-42/Blind42/wiki/21.12.29(%EC%88%98)-%ED%9A%8C%EC%9D%98%EB%A1%9D-%EC%A0%9C-3%ED%9A%8C">제 3회</a>|
|22.01.08(토)| <a href="https://github.com/blind-42/Blind42/wiki/22.01.08(%ED%86%A0)-%ED%9A%8C%EC%9D%98%EB%A1%9D-%EC%A0%9C-4%ED%9A%8C">제 4회</a>|
|22.01.20(목)| <a href="https://github.com/blind-42/Blind42/wiki/22.01.20(%EB%AA%A9)-%ED%9A%8C%EC%9D%98%EB%A1%9D-%EC%A0%9C-5%ED%9A%8C">제 5회</a>|
|22.01.25(화)| <a href="https://github.com/blind-42/Blind42/wiki/22.01.25(%ED%99%94)-%ED%9A%8C%EC%9D%98%EB%A1%9D-%EC%A0%9C-6%ED%9A%8C">제 6회</a>|
|22.02.02(수)| <a href="https://github.com/blind-42/Blind42/wiki/22.02.02(%EC%88%98)-%ED%9A%8C%EC%9D%98%EB%A1%9D-%EC%A0%9C-7%ED%9A%8C">제 7회</a>|
|22.02.12(토)| <a href="https://github.com/blind-42/Blind42/wiki/22.02.12(%EC%88%98)-%ED%9A%8C%EC%9D%98%EB%A1%9D-%EC%A0%9C-8%ED%9A%8C">제 8회</a>|
|22.02.17(목)| <a href="https://github.com/blind-42/Blind42/wiki/22.02.17(%EB%AA%A9)-%ED%9A%8C%EC%9D%98%EB%A1%9D-%EC%A0%9C-9%ED%9A%8C">제 9회</a>|
|22.02.17(목)| <a href="https://github.com/blind-42/42byte/wiki/22.02.24(%EB%AA%A9)-%ED%9A%8C%EC%9D%98%EB%A1%9D-%EC%A0%9C-10%ED%9A%8C">제 10회</a>|


# 화면 설계
- <a href="https://www.figma.com/file/M08ziy1H5bKuj0nHcpTq0U/Blind-WebComunity?node-id=0%3A1">화면 설계도</a>
- <a href="https://www.figma.com/file/SSYkA2SFuFR9vsbMnWToA3/Untitled?node-id=0%3A1">화면 페이지 흐름도 ver1.2</a> (21.12.29)
# 정책정의서
- <a href="https://github.com/blind-42/Blind42/wiki/%EC%A0%95%EC%B1%85-%EC%A0%95%EC%9D%98%EC%84%9C(1.3-update)">정책정의서</a>
    - 참고 -<a href="https://uos.everytime.kr/page/rules">에브리타임</a>
# API 문서
- <a href="https://documenter.getpostman.com/view/17801930/UVeNmNZn#9a7fd981-6edd-4bf2-a082-eb9ce692eb6e"> 4242 API 문서  </a>
# 기술 명세서
- <a href="https://drive.google.com/file/d/1lr79IfLlWuW8rv8i4-KBEOZ7UIV5x_va/view?usp=sharing">Oauth 로그인 과정</a>

> 프론트
- 개발환경
> 백엔드
- 패키지 구조
~~~
com
└── blind
    └── api
        ├── ApiApplication.java
        ├── ServletInitializer.java
        ├── domain
        │   ├── admin
        │   │   ├── contorller
        │   │   │   ├── AdminController.java
        │   │   │   └── AdminControllerImpl.java
        │   │   └── service
        │   │       ├── AdminService.java
        │   │       └── AdminServiceImpl.java
        │   ├── blame
        │   │   ├── controller
        │   │   │   ├── BlameController.java
        │   │   │   └── BlameControllerImpl.java
        │   │   ├── domain
        │   │   │   ├── CommentBlame.java
        │   │   │   └── PostBlame.java
        │   │   ├── dto
        │   │   │   ├── BlameRequestDTO.java
        │   │   │   └── BlameResponseDTO.java
        │   │   ├── repository
        │   │   │   ├── CommentBlameRepository.java
        │   │   │   └── PostBlameRepository.java
        │   │   └── service
        │   │       ├── BlameService.java
        │   │       └── BlameServiceImpl.java
        │   ├── board
        │   │   └── v1
        │   │       ├── controller
        │   │       │   ├── BoardController.java
        │   │       │   └── BoardControllerImpl.java
        │   │       ├── domain
        │   │       │   └── Board.java
        │   │       ├── dto
        │   │       │   ├── BoardDTO.java
        │   │       │   ├── BoardPageResponseDTO.java
        │   │       │   ├── BoardRequestDTO.java
        │   │       │   └── BoardResponseDTO.java
        │   │       ├── repository
        │   │       │   └── BoardRepository.java
        │   │       └── service
        │   │           ├── BoardService.java
        │   │           └── BoardServiceImpl.java
        │   ├── comment
        │   │   ├── controller
        │   │   │   ├── CommentController.java
        │   │   │   ├── CommentControllerImpl.java
        │   │   │   ├── ReCommentController.java
        │   │   │   └── ReCommentControllerImpl.java
        │   │   ├── domain
        │   │   │   └── Comment.java
        │   │   ├── dto
        │   │   │   ├── CommentDTO.java
        │   │   │   ├── CommentMyDTO.java
        │   │   │   ├── CommentRequestDTO.java
        │   │   │   ├── CommentResponseDTO.java
        │   │   │   └── ReCommentDTO.java
        │   │   ├── repository
        │   │   │   └── CommentRepository.java
        │   │   └── service
        │   │       ├── CommentService.java
        │   │       ├── CommentServiceImpl.java
        │   │       ├── ReCommentService.java
        │   │       └── ReCommentServiceImpl.java
        │   ├── like
        │   │   ├── controller
        │   │   │   ├── LikeController.java
        │   │   │   └── LikeControllerImpl.java
        │   │   ├── domain
        │   │   │   ├── CommentLike.java
        │   │   │   └── PostLike.java
        │   │   ├── repository
        │   │   │   ├── CommentLikeRepository.java
        │   │   │   └── PostLikeRepository.java
        │   │   └── service
        │   │       ├── LikeService.java
        │   │       └── LikeServiceImpl.java
        │   ├── post
        │   │   └── v2
        │   │       ├── controller
        │   │       │   ├── PostController.java
        │   │       │   └── PostControllerImpl.java
        │   │       ├── domain
        │   │       │   └── Post.java
        │   │       ├── dto
        │   │       │   ├── PostDTO.java
        │   │       │   ├── PostDetailDTO.java
        │   │       │   ├── PostRequestDTO.java
        │   │       │   └── PostResponseDTO.java
        │   │       ├── repository
        │   │       │   └── PostRepository.java
        │   │       └── service
        │   │           ├── PostService.java
        │   │           └── PostServiceImpl.java
        │   ├── security
        │   │   ├── jwt
        │   │   │   └── v1
        │   │   │       ├── domain
        │   │   │       │   ├── Token.java
        │   │   │       │   └── UserIdMapping.java
        │   │   │       ├── repository
        │   │   │       │   └── TokenRepository.java
        │   │   │       └── service
        │   │   │           ├── TokenService.java
        │   │   │           └── TokenServiceImpl.java
        │   │   └── oauth
        │   │       └── v2
        │   │           ├── config
        │   │           │   ├── properties
        │   │           │   │   ├── AppProperties.java
        │   │           │   │   └── CorsProperties.java
        │   │           │   └── security
        │   │           │       ├── JwtConfig.java
        │   │           │       └── SecurityConfig.java
        │   │           ├── domain
        │   │           │   ├── ProviderType.java
        │   │           │   └── UserPrincipal.java
        │   │           ├── exception
        │   │           │   ├── RestAuthenticationEntryPoint.java
        │   │           │   └── TokenValidFailedException.java
        │   │           ├── filter
        │   │           │   ├── CustomAuthenticationProcessingFilter.java
        │   │           │   └── TokenAuthenticationFilter.java
        │   │           ├── handler
        │   │           │   ├── OAuthAuthenticationFailureHandler.java
        │   │           │   ├── OAuthAuthenticationSuccessHandler.java
        │   │           │   └── TokenAccessDeniedHandler.java
        │   │           ├── info
        │   │           │   ├── OAuthUserInfo.java
        │   │           │   ├── OAuthUserInfoFactory.java
        │   │           │   └── impl
        │   │           │       └── FortyTwoOAuthUserInfo.java
        │   │           ├── repository
        │   │           │   ├── OAuthAuthorizationRequestBasedOnCookieRepository.java
        │   │           │   └── UserRefreshTokenRepository.java
        │   │           ├── service
        │   │           │   ├── CustomOAuth2UserService.java
        │   │           │   ├── CustomUserDetailsService.java
        │   │           │   └── OAuthUserService.java
        │   │           └── token
        │   │               ├── AuthToken.java
        │   │               └── AuthTokenProvider.java
        │   └── user
        │       └── v2
        │           ├── controller
        │           │   ├── UserController.java
        │           │   └── UserControllerImpl.java
        │           ├── domain
        │           │   ├── RoleType.java
        │           │   └── User.java
        │           ├── repository
        │           │   └── UserRepository.java
        │           └── service
        │               └── UserService.java
        ├── global
        │   ├── Trace
        │   │   ├── annotation
        │   │   │   └── Trace.java
        │   │   ├── aspect
        │   │   │   └── TraceAspect.java
        │   │   ├── domain
        │   │   │   ├── TraceId.java
        │   │   │   └── TraceStatus.java
        │   │   ├── pointcut
        │   │   │   └── TracePointcut.java
        │   │   └── service
        │   │       ├── LogTrace.java
        │   │       └── ThreadLocalLogTrace.java
        │   ├── config
        │   │   ├── SwaggerConfig.java
        │   │   ├── ValidateConfig.java
        │   │   └── WebConfig.java
        │   ├── dto
        │   │   ├── PageResponseDTO.java
        │   │   └── ResponseDTO.java
        │   ├── entity
        │   │   ├── BaseTimeEntity.java
        │   │   └── ErrorResult.java
        │   ├── exception
        │   │   ├── BusinessException.java
        │   │   ├── entity
        │   │   │   ├── ExceptionCode.java
        │   │   │   ├── ExceptionEntity.java
        │   │   │   └── ExceptionReponse.java
        │   │   └── handler
        │   │       └── ControllerExceptionAdvice.java
        │   ├── utils
        │   │   ├── ApplicationYmlRead.java
        │   │   ├── CookieUtil.java
        │   │   └── HeaderUtil.java
        │   └── validate
        │       └── ValidateAspect.java
        └── web
            └── management
                └── ManagementController.java
~~~
- 개발환경
  - Spring / JDK Version
  - MySql Version
  - Spring Dependency
  - Server Setting
    - KT Cloud
    - Port-Forwading
    - Spring Server Setting
      - tomcat Install
      - Spring upload
    - Mysql Server Setting
      - Port-Forwarding
      - mysql Install
  - DB ERD
# 참고자료
- <a href="https://okdevtv.com/mib/devprocess" target="_blank">개발 프로젝트 진행 순서</a>
- <a href="https://gist.github.com/ihoneymon/652be052a0727ad59601" target="_blank"> 마크다운 사용법</a>
- <a href="https://opentutorials.org/course/3405/22007" target="_blank"> oauth란 무엇일까? </a>
