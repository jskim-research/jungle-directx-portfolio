# 언리얼 객체 시스템 (Unreal Object System)

## 1. Reflection — 왜 필요한가?

C++에서는 컴파일 이후 객체의 멤버 이름, 타입, 위치 등을 범용적으로 알아내기 어렵다.
이를 해결하기 위해 UHT로 메타데이터를 생성하고 런타임에 활용한다.

- UCLASS, UPROPERTY, UFUNCTION: 리플렉션 대상 지정
- UHT: 리플렉션 지원 코드 생성
- UClass, FProperty, UFunction: 런타임 메타데이터

| 활용 대상 | 메타데이터가 필요한 이유 |
|---|---|
| GC | 어떤 멤버가 UObject를 참조하는지 알아야 함 |
| Serialization | 어떤 타입의 데이터를 어디서 읽고 쓸지 알아야 함 |
| Editor / BP | C++ 코드 없이도 변수에 접근하고 함수를 호출해야 함 |
| Replication | 어떤 변수를 동기화하고 어떤 함수를 원격 호출할지 알아야 함 |
| CDO | 클래스의 기본 상태를 조회·비교·재정의해야 함 |

## 2. Object Management — 왜 별도의 객체 관리 체계가 필요한가?

| 개념 | 문제 → 해결 |
|---|---|
| UObject / NewObject | 일반 new로는 엔진이 객체를 관리하기 어려움 → 엔진의 객체 생성 및 등록 경로 사용 |
| CDO | 기본값이 생성자 코드에만 존재하면 조회·비교·BP 재정의가 어려움 → 클래스마다 기본값 객체 유지 |
| CreateDefaultSubobject | 내부 객체도 BP 클래스별로 기본값을 재정의하고 싶음 → CDO의 기본 구성에 포함 |
| Outer | 독립적으로 할당된 객체들의 논리적 포함 관계가 필요함 → 객체 계층 및 이름 경로 관리. GC 소유권과는 별개 |
| GC | 참조 횟수 기반으로는 순환 참조를 처리하기 어려움 → Root Set으로부터의 도달 가능성 분석 |
| Incremental GC | GC 탐색 비용이 한 프레임에 집중됨 → 여러 프레임으로 분산 |
| Write Barrier | 분산된 GC 탐색 도중 참조가 바뀌면 새 참조를 놓칠 수 있음 → 대입 시 GC에 알림 |

## 3. Object Pointer — 기존 포인터로는 무엇이 부족한가?

| 포인터 | 등장 이유 및 해결 방식 |
|---|---|
| Raw Pointer | 단순 주소 저장. 대상이 사라졌는지 자체적으로 판단 불가 |
| Raw + UPROPERTY | 엔진이 포인터의 위치를 알게 하여 GC 탐색 및 참조 정리 가능 |
| TObjectPtr | Raw Pointer의 대입 연산에는 엔진이 개입할 수 없음 → 연산자 오버로딩으로 Write Barrier 지원. 단, 일반적인 GC 참조 탐색에는 여전히 UPROPERTY 필요 |
| TWeakObjectPtr | 생존에 관여하지 않으면서 대상이 사라졌는지 알고 싶음 → 전역 객체 배열(GUObjectArray)의 Index + Serial 검사 |
| TSoftObjectPtr | 아직 로드하지 않은 객체도 참조하고 싶음 → 객체 경로 저장 |
| TStrongObjectPtr | 일반 C++ 클래스처럼 UPROPERTY를 사용할 수 없는 곳에서도 UObject를 생존시키고 싶음 → 별도의 강한 참조 등록 |

### 헷갈렸던 부분

| 질문 | 답변 |
|---|---|
| CDO가 있는데 생성자는 왜 호출하는가? | 생성자는 개별 객체를 구성하고, CDO는 클래스의 기본 상태를 제공한다. 생성자는 CDO와 일반 인스턴스 모두에서 호출된다. |
| DefaultSubobject는 왜 사용하는가? | 내부 객체까지 클래스별 기본값과 상속 체계에 포함하기 위해서다. |
| TObjectPtr만 쓰면 왜 GC가 추적하지 못하는가? | 포인터 연산에 개입하는 것과 포인터의 위치를 GC에 등록하는 것은 별개다. |
| UPROPERTY 없이 Write Barrier가 가능한 이유는? | C++ 대입 연산자에서 실행되는 코드이기 때문이다. 현재 GC 회차에 영향을 줄 뿐 지속적인 참조 등록은 아니다. |
| ActorComponent는 이미 Actor가 관리하는데 왜 TObjectPtr인가? | GC 생존 유지가 반드시 필요해서가 아니라 지속적인 구성 요소라는 관계를 표현하고 엔진 기능과 연동하기 위해서다. 독점 소유권을 의미하지는 않는다. |
| Weak Pointer는 왜 UPROPERTY가 필요 없는가? | GC가 포인터를 찾아 정리하는 방식이 아니라 포인터가 객체 배열을 조회하여 유효성을 판단하기 때문이다. |

## 참고 문서

- [Objects in Unreal Engine](https://dev.epicgames.com/documentation/unreal-engine/objects-in-unreal-engine?lang=ko)
- [Unreal Object Handling](https://dev.epicgames.com/documentation/unreal-engine/unreal-object-handling-in-unreal-engine?lang=ko)
- [Object Pointers](https://dev.epicgames.com/documentation/unreal-engine/object-pointers-in-unreal-engine?lang=ko)
- [Incremental Garbage Collection](https://dev.epicgames.com/documentation/unreal-engine/incremental-garbage-collection-in-unreal-engine?lang=ko)