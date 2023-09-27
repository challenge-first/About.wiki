# 1 Ground Rule

- 점심 시간 12시 - 1시
- 저녁 시간 6시 - 7시
- 회의가 필요하다고 생각되면 팀원과 상의하여 가급적 빠른 시일 내에 회의 시간 정하기
- 원활한 소통을 위해서 마이크를 항상 켜기.
- 의문점이 있다면 구체적인 질문으로 하기.(본인의 생각, 본인이 시도해본 방법, 그럼에도 의문이 들었던 이유 등을 함께 설명하며 질문한다.)
- 답변을 할때 단답을 하지 않고 그 답변에 대한 이유도 함께 설명하기(의견 동의에서도 단순한 동의가 아닌, 동의를 한 이유를 구체적으로 제시하며 의사소통)
- 일정에 변경이 있거나 문제가 생기면 반드시 먼저 소통하기
- 전화를 해야하는 일이 있다면 이른시간, 늦은시간, 주말 고려하지 않고 전화하기  

* * *  

# 2 Code Convention  

- 카멜케이스 사용
- 메서드, 변수 이름이 짧은 이름보다 명확한 이름으로 명명
- 의존성 주입은 어노테이션을 사용
- 짧은 코드보다 명확한 코드를 작성
- If문에 else if, else 최대한 지양. 만약 불가피하게 사용해야할 필요성을 느낀다면 회의를 통해 결정
- 컨트롤러의 반환값은 dto 사용
- @Data, @Setter 사용 금지
- API 작성 방식을 통일(동사보다는 명사, 소문자 사용, _ 사용하지 않고 - 사용, 복수형 사용, 끝에 / 붙이지 않는다)
- rest controller advice 사용해서 한곳에서 예외처리
- builder패턴 사용
- response entity 사용
- 커스텀 예외를 사용하게 된다면 문서화
  ex) https://developers.kakao.com/docs/latest/ko/reference/rest-api-reference
- indent 4 depth. 세부적인 사항은 https://naver.github.io/hackday-conventions-java/ 를 참고
- 자바17, spring3.x.x 버전 사용
- 환경변수 설정은 생성자 방식을 사용  
- 클래스명: 대문자로 시작
- 메서드, 변수: LowerCamelCase
- 생성자 사용하되, 회원가입부분 빌더패턴 사용
- Setter 사용을 최대한 지양하고, 사용 시 공유하기
- dto(service 계층에서 처리) / controller 에서 의존성 X
- lombok → 생성자주입 (@RequiredArgConstructor)

* * *  

# 3 Commit Convention  

<html>
<body>
<!--StartFragment--><ul>
<li>
<p>백엔드 커밋 컨벤션</p>


태그 이름 | 설명 |  
-- | -- | --
feat: 내용 | 새로운 기능 추가 |  
fix: | 버그 수정 |  
docs | 문서 수정 |  
refactor | 코드 리팩토링 |  
test | 테스트 및 테스트 리팩토링 코드 작성(프로덕션 코드 변경 X) |  
chore | 빌드 업무 수정, 패키지 매니저 설정 및 수정(프로덕션 코드 변경 X) |  
style | 코드 수정은 없지만, 코드 포맷 변경시 작성 |  
design | CSS 등 사용자 UI 디자인 변경 |  
comment | 필요한 주석 추가 및 변경(프로덕션 코드 변경 X) |  
rename | 파일 및 폴더를 수정하는 작업 |  
remove | 파일 및 폴더를 삭제하는 작업 |  
init | 초기 환경설정 |  
!HOTFIX: | 급하게 치명적인 버그를 고쳐야 하는 경우 |  


</li>
</ul>
<!--EndFragment-->
</body>
</html>



