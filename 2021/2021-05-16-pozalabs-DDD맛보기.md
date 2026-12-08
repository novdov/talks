DDD를 이해하는데 필요한 기본 구성 요소를 간단하게 살펴봅니다.

## 참고 자료

| 이름 | 예제 언어 | 비고 | 추가 자료 | 발간 정보 |
| --- | --- | --- | --- | --- |
| 도메인 주도 설계 |  |  |  | 에릭 에반스, 이대엽 역, 위키북스(2011, 원저 발간연도 2003) |
| 도메인 주도 설계 핵심 |  |  |  | 반 버논, 박현철/전장호 역, 에이콘(2017) |
| DDD Start! | Java |  |  | 최범균, 지앤선(2016) |
| 도메인 주도 설계 철저 입문 | C# |  |  | 나루세 마사노부, 심효섭 역, 위키북스(2020) |
| Architecture Patterns with Python | Python | DDD에서 사용되는 아키텍처 패턴을 익힐 수 있음 | https://www.cosmicpython.com/book/preface.html | Harry Percival, Bob Gregory, O'Reilly(2020) |
| 파이썬으로 살펴보는 아키텍처 패턴 | Python | Architecture Patterns with Python 번역본 |  | Harry Percival, Bob Gregory, 오현석 저, 한빛미디어(2021) |

# 도메인 주도 설계란?

- 소프트웨어 개발 = 비즈니스 문제 해결
    - 비즈니스 문제가 무엇인지 파악하고 이를 해결할 수 있는 최선의 수단을 생각하는 고찰을 반복하는 설계를 통해 이용자의 세계와 소프트웨어 구현을 연결 짓기 위한 설계 방법론
- 도메인 지식에 초점을 맞춘 설계 기법
    - 소프트웨어가 사용될 분야(도메인)의 지식에 초점을 맞춘 방법
- 바운디드 컨텍스트 (Bounded Context)내에서  보편언어 (Ubiquitous Language)를 모델링하는 것
    - 바운디드 컨텍스트: 의미적으로 동일한 컨텍스트의 범위를 표현
    - 보편 언어: 도메인 전문가, 개발자 등 모두가 사용하는 동일한 언어
        - 예) 사용자명 변경하기
            - 보편언어를 사용하지 않는 경우 번역 비용 발생
                - change (도메인 언어) → update (구현 내용 그대로를 반영한 언어)
                - 보편 언어를 사용해야 번역 비용을 없애고, 도메인을 코드에 자연스럽게 반영할 수 있음
        
        ```python
        # 보편언어를 사용하지 않는 경우
        
        class User:
            def update_name(self, name: UserName): ...
        ```
        
        ```python
        # 보편언어를 사용하는 경우
        
        class User:
            def change_name(self, name: UserName): ...
        ```
        
- MSA (Micro Service Architecture)와 궁합이 잘맞는 설계 방법이라 최근 더 주목 받고 있음

## Why?

- 비즈니스 문제 해결과 소프트웨어 개발 사이의 간극을 줄이고, 문제 해결을 위한 방법을 탐색
- 소프트웨어는 항상 진화하는 존재
    - 현실 세계의 변화에 유연하게 대처하고, 안정적인 프로그램을 개발하기 위한 수단
    - 비즈니스 문제를 코드로 그대로 반영

## 도메인 모델

- 모델: 현실에 일어나는 사건 혹은 개념을 추상화한 개념
- 도메인 모델: 도메인 개념을 모델링한 모델

## 도메인 객체

- 도메인 모델을 소프트웨어 형태로 동작하는 모듈로 나타낸 것
- 도메인 개념과 도메인 객체는 도메인 모델을 통해 연결되며, 서로 영향을 주고 받음
    - 도메인 개념 ↔ 도메인 모델 ↔ 도메인 객체

# DDD의 구성 요소

![](https://khalilstemmler.com/img/blog/ddd-intro/ddd-diagram.svg)

이미지 출처: https://khalilstemmler.com/articles/domain-driven-design-intro/

## Value Object

- 특유의 값 (개념적으로 하나의 값)을 정의할 때 사용하는 객체

```python
@dataclass
class FullName:
	  first_name: str
    last_name: str
```

- 불변 객체
    - 값을 변경하고 싶으면 새로운 객체를 생성해야 함
- 원시 객체 vs Value Object?
    - 규칙이 존재하는가 (성명: 성/이름으로 구성) → Value Object
- 행동을 정의할 수 있음

```python
@dataclass
class Money:
		amount: int
		currency: str

		def add(self, other: Mondy) -> Money:
        return Money(amount=self.amount + other.amount, currency=curreny)
```

### Value Object 사용 상 이점

- 표현력 증가 (123-123-123 → ModelNumber)
- 무결성 유지
    
    ```python
    # 사용자명은 세 글자 이상일 것
    
    @dataclass
    class UserName:
    		name: str
    
    		def __post_init__(self):
            if len(self.name) < 3:
                raise InvalidNameError("사용자명은 3글자 이상이어야 합니다.")
    ```
    
- 잘못된 대입 방지
    
    ```python
    @dataclass
    class User:
        user_id: str
    
    # 잘못 대입해도 원시 객체를 비교하기 때문에 에러를 파악할 수 없을 수 있음
    user = User(user_id="user_id")
    ```
    
    ```python
    @dataclass
    class UserId:
    		value: str
    
    @dataclass
    class User:
        user_id: UserId
    
    # 타입 에러 발생
    user = User(user_id="user_id")
    ```
    
- 로직이 흩어지는 것을 방지
    - DRY (Don't Repeat Yourself): 주요 로직이 여기저기 흩어지는 것은 바람직하지 않음
    
    ```python
    # 주요 로직이 반복됨
    
    def create_uesr(name: str) -> User:
        if name is None:
            raise InvalieNameError()
        if len(name) < 3:
            raise InvalidNameError()
    		...
    
    def update_uesr(name: str):
        if name is None:
            raise InvalieNameError()
        if len(name) < 3:
            raise InvalidNameError()
    		...
    ```
    
    ```python
    # 이름 유효성 검사 로직을 반복하지 않아도 됨
    
    @dataclass
    class UserName:
    		name: str
    
    		def __post_init__(self):
            if name is None or len(name) < 3:
    						raise InvalidNameError()
    ```
    

## Entity

![](./ddd-entity.webp)

- 도메인 모델을 구현한 도메인 객체
- ≠ Database Model
    - 영속성 정보는 포함되지 않음 (Domain Model ←Mapper→  Database Model)
    - 순수 도메인 모델은 어떠한 것 (외부 기술, 예) 데이터베이스)에도 의존하지 않음
- 속성이 아닌 동일성 (identity)으로 식별되는 객체
    
    ```python
    # 속성이 같지만 (name) id (identity)가 다르므로 다른 객체
    
    User(id=1, name="james") == User(id=2, name="james") -> False
    ```
    

### Entity의 성질

- 가변성
- 속성이 같아도 구분할 수 있음
    - 동명이인, ...
- 동일성
    - 속성이 달라지더라도 동일한 대상으로 판단
    
    ```python
    @dataclass
    class User:
    		id: int
    		name: str
    
    		def change_name(self, new_name: str) -> None:
            self.name = new_name
    		
    		# 다른 속성이 아닌 id만 이용해 비교
    		def __eq__(self, other: User) -> bool:
    				return self.id == other.id
    ```
    

### Entity의 판단 기준

- 생애주기의 존재 여부, 생애주기의 연속성 여부
    - 사용자: 회원 가입시 생성 → 회원 탈퇴시 삭제
- 생애주기를 갖지 않거나 생애주기를 나타내는 것이 무의미하다면 Value Object를 사용하는 것이 좋음
- 최대한 Value Object를 사용하는 것이 시스템 개발에 유리 (불변성 때문에)

### 도메인 객체 (Entity, Value Object) 사용의 장점

- 자기 서술적인 코드
    - 문서를 보지 않고 코드만 보고도 소프트웨어를 이해할 수 있음
    - 도메인 모델과 관련된 규칙을 도메인 객체에 정의함으로써 이들 규칙이 도메인 객체의 유효성을 보장
    
    ```python
    # 사용자명에 대한 어떤 정보도 얻을 수 없음
    
    @dataclass
    class User:
    		name: str
    ```
    
    ```python
    # 사용자명에 대한 제한 사항을 이해할 수 있음
    
    @dataclass
    class UserName:
    		name: str
    		
    		def __post_init__(self):
    				if name is None:
    						raise InvalieNameError("사용자명은 반드시 입력해야 합니다.")
    				
    				if len(name) < 3:
                raise InvalidNameError("사용자명은 3글자 이상이어야 합니다.")
    ```
    
- 도메인에 일어난 변경을 코드에 반영하기 쉬움
    - 예) 사용자명의 최소 길이: 3 → 6으로 변경
        - 원시 객체를 사용할 경우 해당 규칙을 서술한 코드를 모두 찾아 변경해야 함
        - 도메인 객체에 해당 규칙을 적용하면 도메인 객체의 규칙만 수정하면 됨

## Aggregate

- 관련 객체를 하나의 그룹으로 묶는 방법
    - 여러 객체를 애그리거트로 묶어서 바라보면 상위 수준에서 도메인 모델 간의 관계를 파악할 수 있음
        - 예) 온라인 쇼핑몰
            - **`주문`**: 장바구니, 배송 정보, 수취인, 발송인, ...
            - **`회원`**: 회원 정보, 멤버십, ...
            - **`상품`**
            - **`결제`**
- 한 애그리거트에 속한 객체는 유사하거나 동일한 라이프사이클을 가짐
- 모인 객체는 어떠한 불변 조건을 유지해야 함
    - 애그리거트는 불변 조건을 유지하는 단위, 객체 조작의 질서를 유지함
- 애그리거트는 경계와 루트 (Aggregate Root)를 가짐
    - 한 애그리거트는 자신만 관리하며, 다른 애그리거트는 관리하지 않음
    - 경계를 설정할 때 기본이 되는 것은 도메인 규칙과 요구 사항

### Aggregate의 기본 구조

- 서로 연관된 객체를 감싸는 경계를 통해 정의됨

```python
---------------
User
-> UserId
-> UserName
---------------
```

- 외부에서는 애그리거트 내부에 있는 객체를 조작할 수 없음
- 애그리거트 조작은 오직 애그리거트 루트를 통해야 함

```python
# Don't
user.name = UserName(name="NewName")

# Do
user.change_name(UserName(name="NewName"))
```

예시

- Aggregate: Circle, Member (Circle -(0.. n)→ Member)
    
    ```python
    ---------------
    Circle (Aggregate)
    -> CircleId
    -> CircleName
    -> List[Member]
    ---------------
    
    ---------------
    User (Aggregate)
    -> UserId
    -> UserName
    ---------------
    ```
    
    - 애그리거트 규칙 위반 (`circle.members`에 직접 접근)
    
    ```python
    # 애그리거트 규칙 위반
    circle.members.add(member)
    ```
    
    - 올바른 방법 (Circle 객체의 메서드인 `circle.join` 호출)
    
    ```python
    class Circle:
    		def __init__(self, members: List[User]):
    				self._members = members
    		
    		def join(self, member: User) -> None:
    				# 유효성 검사 (최대 인원, null 검사 등)
    				...
    				self._members.add(member)
    
    circle.join(member)
    ```
    

### 객체를 다루는 조작의 기본 원칙

- 디미터의 법칙 활용 (어떤 컨텍스트에서 다음 객체의 메서드만을 호출할 수 있게 제한. 객체 내부 구조를 외부로 노출시키지 않을 것)
    - 객체 자신
    - 인자로 전달받은 객체
    - 인스턴스 변수
    - 해당 컨텍스트에서 직접 생성한 객체
    
    ```python
    # Don't
    Object.get_item().get_item().do()...
    
    # Do
    Object.do()
    ```
    

### Aggregate의 경계는 어떻게 정해야 할까?

- 가장 흔히 쓰이는 것은 변경의 단위

예시 (위의 예시 사용)

- Circle과 User는 별개의 애그리거트
- 따라서 Circle 변경의 범위는 Circle, User 변경의 범위는 User로 제한되어야 함

### Aggregate 참조

- ID를 사용한 컴포지션

예시

- Product →(0..n)→ Review
    - Product에서 리뷰를 List[Review]로 직접 참조하면 리뷰가 많아질수록 시스템에 부하가 많이 걸림
    - 이 경우 Product에서는 Review를 직접 참조하지 않고 Review의 ID만 참조
        - Product 생성/변경 (쓰기 작업)등에 Review는 필요 없으므로 성능상 이점을 가져올 수 있음
        - 읽기 작업이 필요할 경우 읽기 작업용 모델 별도 관리 → 관련 주제: CQRS

### Aggregate의 크기와 조작의 단위

- 가능한 작게 유지
    - 트랜잭션은 데이터에 락을 걸기 때문

## Domain Service

- 서비스: 클라이언트를 위해 무언가를 해주는 객체
    - DDD에서의 서비스는 크게 도메인/어플리케이션 서비스로 나뉨
- 도메인 서비스: Value Object, Entity로 구현하기 어색한 행동을 해결해주는 객체
    - 예: 사용자 중복 여부 확인
    
    ```python
    class User:
    		def exists(self, user: User) -> bool:
    				...
    ```
    
    - 위와 같이 User entity를 구현하면 자기 자신에게 중복을 묻는 어색한 상황이 발생
    
    ```python
    user = User(id=1, name="james")
    user.exists(user)
    ```
    
    - 이러한 부자연스러움을 해결하기 위해 도메인 서비스 객체 사용
    
    ```python
    class UserService:
        def exists(self, user: User) -> bool:
    				...
    ```
    
    ```python
    user_service = UserService(...)
    user_exists = user_service.exists(user)
    ```
    
- 도메인 서비스를 남용하면 도메인 모델이 빈약해질 수 있음
    - 빈약한 도메인 모델 (Anemic Domain Model)은 피해야 함
- 도메인 서비스는 최대한 피하고, 도메인 행위는 도메인 모델에 구현해야 함

## Application Service

- 어플리케이션: 이용자의 목적에 부응하는 프로그램
- 유스케이스를 구현하는 객체 (일종의 Facade 객체)
    - 도메인 객체를 조합해 실행하는 스크립트
    - 예) 사용자 등록하기, 사용자 정보 수정하기, ...

예시: 사용자 등록

1. User 도메인 모델을 생성하고
2. 데이터베이스에 저장 (`UserRepository.save()`)

```python
class UserRegistrationHandler:
		def __init__(self, user_repository: UserRepository):
				self.user_repository = user_repository
		
		# 검증 등 기타 사항은 예시에서 제외
		def handle(self, user_name: str) -> None:
				user = User(name=user_name)
				self.user_repository.save(user)
```

### 주의사항

- 서비스에 도메인 규칙을 기술하면 안됨
    - 이 경우 도메인 규칙이 여러 서비스에서 중복됨

예시: 사용자명 중복 금지 여부 확인

- 사용자명 중복 금지는 도메인 규칙
- 서비스에서 사용자명 중복 금지를 구현하면 관련 서비스에서 해당 규칙이 중복됨

```python
# 사용자 등록

class UserRegistrationHandler:
		def handle(self, user_name: str) -> None:
				user = User(name=user_name)
				
				if self.user_repository.find_by_name(user.name) is not None:
						raise DuplicatedNameEror()
			
				self.user_repository.save(user)
```

```python
# 사용자 정보 수정

class UserProfileUpdateHandler:
		def handle(self, user_profile_update_command: UserProfileUpdateCommand):
        user = self.user_repository.find_by_name(user_profile_update_command.name)
				
				if self.user_repository.find_by_name(user.name) is not None:
						raise DuplicatedNameEror()

				...
```

- 이 경우 도메인 규칙이 중복될 뿐만 아니라,
- 규칙 변경 시 (중복 검사: 이름 → 이메일) 해당 규칙이 사용된 곳을 모두 수정해야 함 → 비효율, 에러 야기
