# 김지수 · C++ / DirectX 11 자체 엔진 포트폴리오

크래프톤 정글 게임테크랩 Week 1~14 팀 프로젝트에서 제가 구현한 렌더링, 엔진 시스템, 게임 클라이언트 기능을 정리했습니다. 공개 코드 링크는 당시 커밋의 변경사항과 해당 버전의 소스 파일로 연결됩니다.

## 대표 기여

### Week 5 · Hi-Z 가림 컬링과 상수 버퍼 최적화

5만 개 오브젝트 장면을 PIX 등으로 프로파일링했습니다. Deferred Context를 이용한 병렬 명령 기록 실험에서 개선이 거의 없었고, 이후 Draw Call 수와 오브젝트별 상수 버퍼 갱신 비용을 줄이는 데 집중했습니다.

- Depth Prepass에서 만든 깊이 텍스처의 mip과 오브젝트의 화면 공간 AABB를 비교해 가려진 오브젝트를 판정했습니다. [Hi-Z 구현 커밋](https://github.com/kim-kihoon/cpp-gametechlab-project-w05/commit/a78e7798394dd3dacc3f1954099f17fd5f6a1cdb)
- 오브젝트별 상수 버퍼 `Map`/`Unmap`을 프레임 단위 일괄 갱신으로 바꾸고, `VSSetConstantBuffers1`의 오프셋으로 각 오브젝트 데이터를 바인딩했습니다. [Ring Buffer 커밋](https://github.com/kim-kihoon/cpp-gametechlab-project-w05/commit/db8905eb77cc79b03bf5d4e80ac4fd68b6c49125) · [Renderer.cpp](https://github.com/kim-kihoon/cpp-gametechlab-project-w05/blob/db8905eb77cc79b03bf5d4e80ac4fd68b6c49125/src/Graphics/Renderer.cpp)
- GPU 가시성 결과를 늦게 읽을 때 카메라 이동으로 생기던 깜빡임을 줄이기 위해, 여러 프레임의 가시성 결과와 카메라 이동 속도를 판정에 반영했습니다. [깜빡임 대응 커밋](https://github.com/kim-kihoon/cpp-gametechlab-project-w05/commit/38890c33dbb3bf379edb745a7ca64cdbd22ae2e4)

팀은 최적화 게임잼에서 종합 1위를 기록했습니다. 위 커밋은 제가 담당한 구현입니다.

### Week 11 · GPU Skinning과 렌더 패스 간 일관성

CPU에서 계산한 Bone Matrix를 Structured Buffer로 업로드하고, Vertex Shader가 원본 정점 버퍼를 읽어 변형하도록 GPU Skinning 경로를 구현했습니다. CPU와 GPU가 같은 정점을 두 번 변형하는 문제를 수정하고, 공통 HLSL과 Vertex Factory 바인딩을 정리해 각 렌더 패스에서 같은 포즈를 사용하도록 했습니다. CPU Skinning 경로는 비교와 폴백에 사용할 수 있습니다.

- [GPU Skinning 구현](https://github.com/jskim-research/jungle-engine-team-archive/commit/2cbae1db58a111fd7cf6bb831a312d318e1a4a6c) · [CPU/GPU 중복 변형 수정](https://github.com/jskim-research/jungle-engine-team-archive/commit/c01990fede7ff94be79cd40d957ff9a30bd73e8c)
- [렌더 패스에 공통 Vertex Factory 적용](https://github.com/jskim-research/jungle-engine-team-archive/commit/565955c50ce231af868cc7f09d93c108e5d2a31f) · [Skinning.hlsli](https://github.com/jskim-research/jungle-engine-team-archive/blob/0a4ce56d25a3f0878e3ef358c9103f9e3e54836d/JSEngine/Shaders/Common/Skinning.hlsli)
- [Shadow Pass의 GPU Skinning 적용](https://github.com/jskim-research/jungle-engine-team-archive/commit/9271fdf85b587a8a081e9f769f522a27a1499000) · [ID Picking 수정](https://github.com/jskim-research/jungle-engine-team-archive/commit/aab3575aa5f8ffabd9480bc327df7aab6746c8e1)

### Week 8 · Directional Shadow와 Cascaded Shadow Maps

공통 Shadow Pass와 리소스 구조를 만들고, Directional Light의 카메라 Frustum을 세 구간으로 나눠 각 구간에 맞는 Shadow Map을 렌더링했습니다. Lighting 패스에서 픽셀 깊이에 맞는 Cascade를 선택하고, 3×3 PCF와 Slope Bias로 그림자 경계와 표면의 자체 그림자 오류를 보완했습니다.

- [Shadow Pass와 리소스 구조](https://github.com/jskim-research/Jungle_Week8_Team1/commit/c51e0834d2fcd743ef4bf41e53d2b0c189d8fce6)
- [Cascade 선택과 렌더링 연결](https://github.com/jskim-research/Jungle_Week8_Team1/commit/af276aed56d36a54165a9afb5102cf7a2bafd3a2) · [UberLit.hlsl](https://github.com/jskim-research/Jungle_Week8_Team1/blob/af276aed56d36a54165a9afb5102cf7a2bafd3a2/NipsEngine/Shaders/UberLit.hlsl)
- [Slope Bias 적용](https://github.com/jskim-research/Jungle_Week8_Team1/commit/f58706cfd9589ea1c4f491c22149a85571ba54bc)

### Week 14 · Project Katana 플레이어 액션

자체 엔진에서 5단 콤보와 탭·홀드 회피/차징을 구현했습니다. 입력 버퍼와 Animation Notify를 연결해 콤보와 타격 판정이 각 애니메이션 구간에서 소비되도록 했습니다. 키보드·마우스와 Xbox 패드가 같은 액션 이름을 사용하도록 C++ 입력 바인딩과 Lua 호출 경로를 연결했습니다.

- [액션 상태와 입력 처리 변경](https://github.com/yoonjiii218/Jungle_Week14_Team3/commit/044c0f5fff305f0f46a48f3390e3d7d31d3139ea)
- [Xbox 패드 입력 지원](https://github.com/yoonjiii218/Jungle_Week14_Team3/commit/68cbc814cbf56ec95eec1ff98a87d47248607c8a) · [PlayerAction.lua](https://github.com/yoonjiii218/Jungle_Week14_Team3/blob/68cbc814cbf56ec95eec1ff98a87d47248607c8a/KraftonEngine/Content/Script/PlayerAction.lua)

## Week 1~14 기여 목록

Week 9~11의 코드와 커밋은 [공개 팀 아카이브의 개인 계정 포크](https://github.com/jskim-research/jungle-engine-team-archive)에서 확인할 수 있습니다.

| Week | 개인 기여 | 코드 근거 |
| --- | --- | --- |
| 1 | 과일 생성·낙하·합체 시스템 | 팀 저장소 비공개 |
| 2 | DirectX 11 엔진 루프, 렌더링 데이터, 객체·메모리 관리 | 팀 저장소 비공개 |
| 3 | 에셋 탐색 및 OBJ·텍스처 가져오기, AABB Line Trace | [팀 저장소](https://github.com/HaXX0rBunny/Week3_Team5_DinoEngine) · [개인 커밋](https://github.com/HaXX0rBunny/Week3_Team5_DinoEngine/commit/6ef27f616729372e75cca0601553ad8b7bcf6fa6) |
| 4 | OBJ Viewer, Material Import, UV Scroll | [팀 저장소](https://github.com/jskim-research/Week4_Team5_DinoEngine) · [개인 커밋](https://github.com/jskim-research/Week4_Team5_DinoEngine/commit/750d51057ce549cc0de87d314c4c3c486923ff82) |
| 5 | 프로파일링, Hi-Z, 상수 버퍼 일괄 갱신 | [팀 저장소](https://github.com/kim-kihoon/cpp-gametechlab-project-w05) · [Ring Buffer 변경](https://github.com/kim-kihoon/cpp-gametechlab-project-w05/commit/db8905eb77cc79b03bf5d4e80ac4fd68b6c49125) |
| 6 | 멀티패스 렌더링, Height Fog, FXAA | [W8 이력에 남은 W6 Light Pass 커밋](https://github.com/jskim-research/Jungle_Week8_Team1/commit/849cc2e25d92e6c484bf15477a59ef84b77c8877) |
| 7 | Viewport 객체화, 타일 기반 Light Culling | [팀 저장소](https://github.com/jskim-research/Jungle_Week7_Team4) · [Viewport 구조 변경](https://github.com/jskim-research/Jungle_Week7_Team4/commit/f5477f5d11a84266b1a1b5946abd1aab1f133387) |
| 8 | Shadow Pass, Directional CSM, PCF 및 Bias | [팀 저장소](https://github.com/jskim-research/Jungle_Week8_Team1) · [CSM 변경](https://github.com/jskim-research/Jungle_Week8_Team1/commit/af276aed56d36a54165a9afb5102cf7a2bafd3a2) |
| 9 | 런타임 메시 절단, 충돌과 근접 전투 연동 | [런타임 절단 구현](https://github.com/jskim-research/jungle-engine-team-archive/commit/3c63aaa35514ec918f2e7cf46b18ab7271c79ed7) · [회전된 메시의 절단 오류 수정](https://github.com/jskim-research/jungle-engine-team-archive/commit/7f5e3858d5d6f2b4abd1f142b7a95ab1b791c922) |
| 10 | 독립 World와 렌더 리소스를 갖는 Skeletal Mesh Multi-Viewer | [Viewer World 분리](https://github.com/jskim-research/jungle-engine-team-archive/commit/97ff5f136bc6dd6774356bbd712309e240525fb0) · [Viewport 간 리소스 공유 오류 수정](https://github.com/jskim-research/jungle-engine-team-archive/commit/2d68deb88dc7cef8370df41a7d4f827158f80194) |
| 11 | GPU Skinning, Render Proxy, Vertex Factory | [GPU Skinning 구현](https://github.com/jskim-research/jungle-engine-team-archive/commit/2cbae1db58a111fd7cf6bb831a312d318e1a4a6c) · [Vertex Factory 바인딩](https://github.com/jskim-research/jungle-engine-team-archive/commit/a2ba6045e4bc38ffb54d755ac7f01188c9e0f13c) |
| 12 | 모듈형 CPU 파티클, Distribution, 충돌 이벤트 | [팀 저장소](https://github.com/Chanil-Chong/Jungle_Week12_Team5) · [Particle Module 변경](https://github.com/Chanil-Chong/Jungle_Week12_Team5/commit/f9224ee3af3ca70e369e8e27e08eae36348ec044) |
| 13 | Physics Asset과 Ragdoll, 애니메이션·물리 Pose 동기화 | [팀 저장소](https://github.com/jskim-research/Jungle_Week13_Team7) · [Physics Asset 변경](https://github.com/jskim-research/Jungle_Week13_Team7/commit/06e0c6ad7b7437945ad4fa476c3006271fd3c756) |
| 14 | 플레이어 액션, 타격 판정·HitStop, PC/Xbox 입력 | [팀 저장소](https://github.com/yoonjiii218/Jungle_Week14_Team3) · [액션 처리 변경](https://github.com/yoonjiii218/Jungle_Week14_Team3/commit/044c0f5fff305f0f46a48f3390e3d7d31d3139ea) |
