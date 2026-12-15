# Week 01 · DirectX 11로 과일을 그리기

크래프톤 정글 게임테크랩 첫 주에는 입학시험에서 사용한 Win32·Direct3D 11 코드로 2D 게임을 만들었다. 우리 팀은 같은 과일이 만나면 다음 종류로 합쳐지는 게임을 구현했다. 공 하나를 화면에 그리는 실습이 게임으로 이어지려면, 매 프레임 바뀌는 게임 상태를 GPU가 그릴 수 있는 데이터로 전달해야 했다.

<!-- 타이틀 화면 또는 플레이 화면 사진을 여기에 추가 -->

## 이번 주에 배운 것

### 한 프레임이 화면에 나오기까지

Win32의 `WinMain`에서 창을 만들고, `Game::Run`에서 `PeekMessage`로 창 메시지를 처리한다. 그다음 입력을 읽고 게임 상태를 갱신한다. 렌더러는 화면에 필요한 데이터를 바인딩해 `Draw`를 호출하고, DXGI 스왑 체인의 `Present`로 완성한 프레임을 표시한다.

`ID3D11Device`는 버퍼나 텍스처 같은 리소스를 만드는 데 쓰고, `ID3D11DeviceContext`는 리소스를 어느 단계에서 사용할지 설정하고 그리기 명령을 내리는 데 쓴다. 정점 버퍼에는 모양과 UV가 들어간다. Vertex Shader가 정점 위치를 변환하면, 래스터라이저가 삼각형이 덮는 영역의 위치와 UV를 보간한다. Pixel Shader는 그 UV에서 텍스처를 샘플링하고, Output Merger는 알파 블렌딩 상태에 따라 앞서 그린 색과 합성한다. [Microsoft Learn · Direct3D 11 그래픽스 파이프라인](https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-graphics-pipeline)

### Constant buffer로 물체마다 다른 값 전달하기

과일은 화면에서 위치와 반지름이 달라도 같은 원 정점 버퍼로 그릴 수 있다. 원의 기본 모양은 정점 버퍼에 두고, 이번에 그릴 과일의 위치·크기·회전·색조는 constant buffer로 넘긴다. 이 값은 하나의 드로우에서 셰이더 호출들이 공유하므로 정점마다 같은 값을 넣을 필요가 없다. 과일이 떨어질 때 정점 버퍼를 다시 만들 필요도 없다. 여기서 ‘constant’는 한 번의 드로우를 실행하는 셰이더가 공통으로 읽는 값이라는 뜻이다. CPU는 다음 드로우 전에 새 값을 쓸 수 있다.

1. **생성.** `URenderer::CreateConstantBuffer`에서 CPU가 쓸 수 있는 동적 버퍼를 만들고 `D3D11_BIND_CONSTANT_BUFFER`를 지정한다. 바이트 크기는 16의 배수로 맞춘다.
2. **갱신.** `UBall::Render` 같은 호출부에서 `UpdateConstant`에 물체별 값을 전달한다. `Map(D3D11_MAP_WRITE_DISCARD)`로 이전 내용을 보존할 필요가 없다고 알리고, 사용할 값을 채운 다음 `Unmap`한다. 이 패턴은 하나의 버퍼 객체를 여러 드로우에서 갱신해 쓰기 쉽게 해 준다.
3. **바인딩.** 정점·픽셀 셰이더의 0번 슬롯에 각각 버퍼를 연결한다. HLSL의 `register(b0)`이 그 슬롯을 가리킨다. Vertex Shader는 `Scale`, `CosSin`, `Offset`으로 순서대로 크기·회전·위치를 적용하고, Pixel Shader는 샘플링한 색에 `TintColor`를 곱한다.

CPU와 HLSL은 같은 바이트를 각자 정의한 레이아웃으로 읽는다. 그래서 버퍼 전체 크기와 각 필드의 위치가 모두 맞아야 한다. W1의 `FConstants`에서 `Offset`과 `Scale` 뒤에 패딩을 둔 이유다. 최종 셰이더에는 `UseTexture` 필드도 남아 있지만, 단색을 반환하는 분기는 주석 처리되어 실제 출력은 항상 텍스처를 샘플링한다. [Microsoft Learn · Constant buffer 생성](https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-resources-buffers-constant-how-to) · [HLSL 패킹 규칙](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl-packing-rules)

### C++에서 게임 객체와 목록을 관리하기

`UFruit`는 `UBall`의 위치·반지름과 그리기 동작을 사용하고, 과일 종류처럼 게임 규칙에 필요한 상태를 더한다. 초기에는 `TArray<T>`와 `TQueue<T>`를 직접 만들었고, 실제 객체 목록은 `TArray<UPrimitive*>`로 관리했다. 목록에 있는 포인터와 그 포인터가 가리키는 객체의 수명은 따로 봐야 한다. 예를 들어 종료 시 `Game::ShutDown`은 목록의 원소가 가리키는 객체를 삭제한 뒤 목록을 비운다. 이후 주차의 World·Actor 구조를 읽을 때도 누가 객체를 만들고, 목록에 등록하고, 삭제하는지부터 확인할 수 있다. [초기 컨테이너 구현](https://github.com/jskim-research/KraftonJungle_Week01_Team4/commit/87b9b58) · [객체 목록 전환](https://github.com/jskim-research/KraftonJungle_Week01_Team4/commit/b85c258)

## 구현을 되짚으며

### 과일의 모양, 배치, 이미지를 따로 다루기

Fruit System을 맡아 과일 종류와 초기 데이터 구조를 만들었고, 이후 과일과 배경을 그리는 텍스처 경로까지 작업했다. `stb_image`로 읽은 픽셀을 `Texture2D`에 올리고, 셰이더가 그 데이터에 접근하도록 SRV를 만든다. 드로우 시점에는 Pixel Shader의 `t0`에 SRV를 연결하고 `s0`의 샘플러로 UV에 해당하는 색을 읽는다. 이 경로를 한 번 만들고 나니 과일마다 바뀌는 건 UV가 참조할 이미지와 배치 값이었다. 같은 정점 처리와 텍스처 샘플링 코드로 여러 종류의 과일을 그릴 수 있었다. [초기 과일 구조](https://github.com/jskim-research/KraftonJungle_Week01_Team4/commit/87b9b58) · [텍스처 도입](https://github.com/jskim-research/KraftonJungle_Week01_Team4/commit/a02a83e)

### 함께 움직이는 UI에는 상대 좌표를 쓰기

텍스트가 올라간 버튼을 옮길 때 두 요소의 화면 좌표를 따로 수정하면, 버튼 크기나 배치가 바뀔 때마다 두 값을 다시 맞춰야 한다. `UWidget`에 부모–자식 관계와 상대 위치를 두고 부모의 위치와 스케일을 반영하도록 했다. 덕분에 버튼을 옮겨도 자식 텍스트의 배치 관계를 유지할 수 있다. 그림 위젯은 과일과 같은 텍스처 경로를 썼고, 글자는 DirectXTK의 `SpriteBatch`와 `SpriteFont`로 그렸다. [위젯 도입](https://github.com/jskim-research/KraftonJungle_Week01_Team4/commit/0f707c4)

### 입력 장치의 값에서 게임이 필요한 동작만 뽑기

과일 떨어뜨리기는 마우스와 게임패드에서 같은 동작이지만, 조작 값은 장치마다 다르다. 스틱은 손을 뗐을 때도 미세한 값이 들어올 수 있어 데드존을 두고, 버튼을 누른 순간과 누르고 있는 동안을 구분했다. 과일을 한 번 떨어뜨리는 동작에는 입력이 시작된 순간이 필요하고, 메뉴에서 스틱을 계속 밀 때는 간격을 두고 선택이 반복되어야 한다. 이 차이를 `UInputManager`에 두면서 게임 쪽은 장치별 신호를 일일이 처리하지 않아도 됐다. [게임패드 도입](https://github.com/jskim-research/KraftonJungle_Week01_Team4/commit/d89260e) · [스틱 반복 입력](https://github.com/jskim-research/KraftonJungle_Week01_Team4/commit/058b099)

<!-- 재실행 후 과일 위치·크기·이미지가 각각 어떻게 바뀌는지 보여주는 플레이 화면과 실제 회고를 추가 -->

Week 1은 원 정점을 곧바로 2D 화면의 위치에 배치했다. Week 2에서는 이 정점이 3D 물체에 속하고 카메라가 움직일 때, 같은 변환 데이터가 월드·뷰·투영 단계로 어떻게 확장되는지 이어서 살펴본다.

## 참고 자료

- 정글 Week 1 과제와 입학시험 준비 실습 2·3을 참고했다. [정글 LMS · Week 1](https://jungle-lms.krafton.com/learning/2362)
- 최종 코드에서 한 프레임은 `main.cpp`와 `Game.cpp`, constant buffer는 `URenderer.hpp`, `URenderer.cpp`, `ShaderW0.hlsl`에서 확인할 수 있다. [Week 1 소스](https://github.com/jskim-research/KraftonJungle_Week01_Team4/tree/bc3146b893bf6bbc88638c8f588f3cd277da3e7f)
