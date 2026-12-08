# 관련 문서

https://pydantic.dev/docs/validation/latest/get-started/migration/

# `pydantic_core` 기본 구조

- pydantic 코어 검증 로직을 구현한 패키지로, Rust로 작성

## 코드 구조

### Rust 코드 (`src`)

- 코드: src
- 참조: `pydantic._pydantic_core`
- pydantic의 코어 검증 로직 구현

### Python 코드

- 코드: python
- pydantic 코어 로직을 호출하는데 필요한 상위 객체 및 함수 구현
- `Schema`: 코어 검증 로직을 호출하는데 필요한 정보를 담고 있는 객체 (`TypedDict`)
    - 외부에서는 `CoreSchema`를 참조 (https://github.com/pydantic/pydantic-core/blob/main/python/pydantic_core/core_schema.py#L3789)
        - `CoreSchema`: 사용할 수 있는 모든 스키마를 정의한 Union 타입
        
        ```python
        CoreSchema = AnySchema | NoneSchema | BoolSchema ...
        ```
        
    - 예시
    
    ```python
    class IntSchema(TypedDict, total=False):
        type: Required[Literal['int']]
        multiple_of: int
        le: int
        ge: int
        lt: int
        gt: int
        strict: bool
        ref: str
        metadata: Any
        serialization: SerSchema
    ```
    

## 핵심 코드

### `SchemaValidator` (Rust)

- 검증 로직 최상위 객체. 데이터 검증 및 검증 결과 리턴
- 실제 검증은 타입별 검증 구현체 사용
    - 검증 구현체는 `validate` 메서드를 구현하는 구조체
    - `pydantic_core.core_schema`에는 Rust로 구현한 검증 구현체를 호출하는데 필요한 정보를 구현한 스키마 객체가 모여있음 (예: `IntSchema`)
- 주요 메서드
    - `validate_python`: 데이터 검증

# 검증

# 커스텀 타입

## 주요 변경점

- v1: `__get_validators__` 클래스 메서드를 구현하는 클래스 구현
- v2
    - pydantic에서 지원하는 타입: `typing.Annotated` + functional validator
    - pydantic에서 지원하지 않는 타입: `__get_pydantic_core_schema__` 클래스 메서드를 구현하는 클래스 구현
        - 예
            - `pendulum.DateTime`
            - `bson.ObjectId`

## `core_schema` 모듈 함수

### `no_info` vs `info` (`field`)

- `no_info_xxx`: Field 정보를 입력하지 않는 검증
    - `no_info_before_validator_function`
- `field_xxx`: Field 정보를 입력하는 검증
    - `field_before_validator_function`

### no_info_before_validator_function

# 복사

- v2에서는 `model_copy()` 메서드 호출시 `update` 인자에 모델에 정의되지 않은 필드를 무시합니다. v1과 달리 신규 속성을 할당하지 않습니다.

# v2에서 불가능한 것

## 필드 순서 변경

<aside>
💡 `BaseModel.model_fields`의 순서를 변경해도 모델 속성 할당 순서를 변경할 수는 없지만 JSON 스키마의 필드 순서는 변경할 수는 있습니다. 

그러나 `model_fields` 필드 순서를 변경해서 얻을 수 있는 이득이 거의 없다고 판단하여 pydantic v2를 사용하는 compose 버전 (v1)에서는 더이상 필드 순서를 변경하지 않습니다.

</aside>

- pydantic v2에서는 `__init_subclass__` 훅 호출 이후에 필드 정보를 수집하고 모델에 필드 속성 할당
- `__pydantic_init_subclass__` 혹을 정의하여 pydantic 모델 서브클래스 생성 이후에 `__init_subclass__` 훅을 구현할 수는 있으나, 이 때는 이미 모델에 속성이 할당된 후
- 이 때문에 `__pydantic_init_subclass__`에서 `model_fields` 필드 순서를 변경할 수는 있지만 실제 속성 할당 순서를 변경할 수는 없음

### 참고 코드

- `pydantic._internal._model_construction.ModelMetaClass`
    - `BaseModel`을 상속하는 사용자 정의 모델은 `if bases` 조건문에서 모델 생성
    - `__pydantic_init_subclass__`은 클래스 생성 가장 마지막 단계에 호출
    - 모델에 입력 데이터가 속성으로 할당되는 시점은 조건문 중간의 `set_model_fields`
        - `set_model_fields`는 내부에서 `pydantic._internal._fields.collect_model_fields` 함수를 호출해 필드 정보를 얻음
        - 필드 정보는 Python이 타입 힌트 정보를 저장하는 `__annotations__` 속성을 기반으로 구성
        - `collect_model_fields` 함수는 `__mro__` 순서대로 클래스의 `__annotations__` 속성을 참조하여 필드 속성 정보를 구성. 이 때문에 상속 순서대로 필드 순서가 정의됨
