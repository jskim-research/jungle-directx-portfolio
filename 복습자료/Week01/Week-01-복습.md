## Device->CreateBuffer Usage

| Usage | 목적 | 런타임·드라이버의 대응 방식 |
| --- | --- | --- |
| `IMMUTABLE` | 생성할 때 한 번 채우고 GPU가 계속 읽는 데이터 | 생성 시 초기 데이터를 받아 GPU가 이후에도 같은 내용을 읽는다. 생성 후 갱신 경로가 없으므로 GPU 읽기와 CPU 갱신이 겹칠 일이 없다. |
| `DEFAULT` | GPU가 주로 읽거나 쓰고 CPU가 필요할 때 데이터를 갱신하는 리소스 | `UpdateSubresource`로 갱신할 때 이전 GPU 작업이 기존 값을 사용 중이면, CPU가 새 데이터를 임시 공간에 복사하고 GPU가 이전 작업 뒤에 최종 리소스로 복사한다. 경합이 없으면 시스템에 따라 최종 위치에 직접 복사할 수도 있다. |
| `DYNAMIC` | CPU가 자주 갱신하고 GPU가 렌더링에 사용하는 데이터 | `Map(WRITE_DISCARD)` 시 GPU가 이전 값을 읽고 있으면, 같은 버퍼 핸들에 다른 메모리 영역을 내줄 수 있다. 이전 드로우는 옛 값을 계속 읽고, CPU는 새 영역에 다음 드로우에 쓸 값을 쓴다. |
| `STAGING` | CPU와 GPU 사이에서 복사할 데이터를 담는 리소스 | GPU 결과를 CPU에서 읽으려면 `CopyResource`로 옮긴 뒤 `Map(READ)`을 호출한다. 복사가 진행 중이면 CPU가 기다릴 수 있고, `DO_NOT_WAIT`를 쓰면 준비 여부를 나중에 다시 확인할 수 있다. (반대 방향 가능) |

![D3D11 가상 주소와 실제 메모리의 관계](d3d11-virtual-address-map-update.png)
