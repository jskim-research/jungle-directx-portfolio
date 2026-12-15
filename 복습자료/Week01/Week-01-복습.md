# Week 01 복습

## 시스템 흐름

```text
WinMain → Win32 창 생성 → Game::Initialize()
  → Game::Run()
      프레임 반복
      1. Win32 메시지 처리 (WM_QUIT이면 루프 종료)
      2. InputManager.Update()로 입력 수집
      3. Game::Update()에서 현재 상태 갱신 및 그리기
      4. SwapBuffer() → Present()
      5. 프레임이 1/60초보다 짧으면 남은 시간 대기
  → Game::ShutDown()
```

## 과일을 떨어뜨려 같은 종류끼리 합치기

![과일을 떨어뜨려 합치는 플레이 장면](fruit-drop-merge.gif)

### 과일의 생성부터 스크린에 이르기까지

1. 매 프레임 입력을 확인한다.
2. 생성 입력이 들어오면 과일 객체를 만들어 `PrimitiveList`에 넣는다.
3. 목록에 있는 과일의 위치를 갱신하고, 과일마다 draw call을 제출한다.

3번에서 **CPU와 GPU의 협력**이 필요해진다. 어떻게 CPU 가 GPU 한테 일을 시킬 수 있을까?

### GPU에게 일 시키기

GPU에게 일을 시키는 과정을 함수에 빗대어 볼 수 있다. 

GPU 의 함수는 렌더링 파이프라인이라고 볼 수 있는데, `IA → VS → RS → PS → OM`의 과정을 거쳐 화면에 표시할 결과가 나온다.  
[Microsoft Learn · Direct3D 11 그래픽스 파이프라인](https://learn.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-graphics-pipeline)

과일이 원하는 위치에 그려지려면 CPU가 렌더링 파이프라인에 적절한 입력을 넘겨줘야 한다. 

### GPU에게 입력 전달하기

컴퓨터 세상의 멋진 추상화 덕분에 평소에는 신경 쓰지 않지만, 함수를 호출할 때도 입력은 레지스터나 메모리 어딘가에 놓인다. 이 게임에선 **GPU에 넘길 입력을 두 버퍼의 메모리에 기록**한다.

우선, 과일은 삼각형 두 개로 이루어진 사각형으로 그린다. 사각형을 이루는 정점 6개는 모든 과일에서 같으므로 `IMMUTABLE` vertex buffer에 한 번 기록하고 **여러 과일을 그릴 때 공유**한다.

과일의 위치는 constant buffer에 기록한다. 위치는 과일마다 달라지므로 버퍼를 `DYNAMIC`과 `CPU_ACCESS_WRITE`로 설정하고, 각 draw call을 제출하기 전에 갱신한다.

그런데, 예를 들어 100개의 과일을 그리면 위치 갱신과 draw call이 각각 100번 일어나는데, **constant buffer는 하나**다. GPU가 첫 번째 과일의 위치를 읽는 도중 CPU가 두 번째 과일의 위치를 쓰면 어떻게 될까?

다행히 `Map(WRITE_DISCARD)`를 쓰면 GPU가 이전 데이터를 사용 중일 때 CPU에 다른 메모리 영역을 내주도록 할 수 있다. GPU는 첫 번째 과일을 그릴 때 이전 영역을 읽고, 두 번째 과일을 그릴 때 새 영역을 읽는다. 버퍼 하나를 재사용하면서도 과일마다 제 위치에 그려지는 이유다. [Microsoft Learn · 동적 리소스 사용](https://learn.microsoft.com/en-us/windows/win32/direct3d11/how-to--use-dynamic-resources)

다만, 이때 GPU가 읽고 있는 이전 영역을 유지하면서 새로 쓸 영역을 관리하는 비용이 생길 수 있다. 동적 constant buffer에서 `WRITE_NO_OVERWRITE`를 지원하는 환경이라면, 큰 버퍼를 잡아 아직 사용 중인 구간을 피해 과일별 값을 이어 쓰고 draw call마다 해당 구간을 바인딩하는 방법도 있다. [Microsoft Learn · `D3D11_MAP`](https://learn.microsoft.com/en-us/windows/win32/api/d3d11/ne-d3d11-d3d11_map)

해당 게임을 만들 때 성능은 크게 고려 사항이 아니었지만, 최적화가 필요하다면 고려해볼법한 사항이다.

## 참고

### `CreateBuffer`의 `Usage` 비교

| Usage | 목적 | 런타임·드라이버의 대응 방식 |
| --- | --- | --- |
| `IMMUTABLE` | 생성할 때 한 번 채우고 GPU가 계속 읽는 데이터 | 생성 시 초기 데이터를 받아 GPU가 이후에도 같은 내용을 읽는다. 생성 후 갱신 경로가 없으므로 GPU 읽기와 CPU 갱신이 겹칠 일이 없다. |
| `DEFAULT` | GPU가 주로 읽거나 쓰고 CPU가 필요할 때 데이터를 갱신하는 리소스 | `UpdateSubresource`로 갱신할 때 이전 GPU 작업이 기존 값을 사용 중이면, CPU가 새 데이터를 임시 공간에 복사하고 GPU가 이전 작업 뒤에 최종 리소스로 복사한다. 경합이 없으면 시스템에 따라 최종 위치에 직접 복사할 수도 있다. |
| `DYNAMIC` | CPU가 자주 갱신하고 GPU가 렌더링에 사용하는 데이터 | `Map(WRITE_DISCARD)` 시 GPU가 이전 값을 읽고 있으면, 같은 버퍼 핸들에 다른 메모리 영역을 내줄 수 있다. 이전 드로우는 옛 값을 계속 읽고, CPU는 새 영역에 다음 드로우에 쓸 값을 쓴다. |
| `STAGING` | CPU와 GPU 사이에서 복사할 데이터를 담는 리소스 | GPU 결과를 CPU에서 읽으려면 `CopyResource`로 옮긴 뒤 `Map(READ)`을 호출한다. 복사가 진행 중이면 CPU가 기다릴 수 있고, `DO_NOT_WAIT`를 쓰면 준비 여부를 나중에 다시 확인할 수 있다. (반대 방향 가능) |

### `Map`과 `Unmap`에서 CPU가 쓰는 주소

`Map()`이 돌려주는 `pData`는 CPU가 변환값을 쓸 때 사용하는 가상 주소다. CPU는 그 주소에 값을 쓴 뒤 `Unmap()`으로 쓰기를 끝낸다. 아래 그림의 RAM과 VRAM 연결은 가능한 매핑의 예시이며, 실제 메모리 배치와 갱신 경로는 시스템 구성과 드라이버에 따라 달라진다. [Microsoft Learn · 동적 리소스 사용](https://learn.microsoft.com/en-us/windows/win32/direct3d11/how-to--use-dynamic-resources)

![D3D11 가상 주소와 실제 메모리의 관계](d3d11-virtual-address-map-update.png)
