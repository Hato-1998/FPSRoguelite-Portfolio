# ProjectEGO 설계 기록

**Unreal Engine 5.8 · C++ · 1인 개발 · 2026.05 ~ 진행 중 · 원본 리포 이름 FPSRoguelite(비공개)**

이 저장소는 개인 프로젝트 ProjectEGO의 설계 기록입니다. 소스 코드는 공개하지 않고, 프로그래밍 구조와 설계 판단을 문서와 다이어그램으로 설명합니다. 기준일은 **2026-12-10**입니다.

## 현행 게임

- 2인(솔로는 두 역할 겸임)이 신체 하나를 번갈아 조종하는 협동 1인칭 퍼즐 플랫포머입니다.
- 교대는 조종하는 사람이 1·2 키로 하며, 교체에는 약 1초가 걸립니다.

## 프로그래머 관점의 요지

**구조·네트워크**

- 조종권은 서버 게임 모드만 쓰는 파티 상태 하나에 두고 GameState로 복제합니다.
- 교체 확정은 한 서버 프레임 안에서 빙의·역할·운전자를 바꾸고 한 번에 복제합니다.
- 원격 기계는 컨트롤러·역할·운전 스냅숏이 모두 도착한 뒤에만 조작을 허용합니다.
- 리슨 서버 2인 협동입니다. 조종권의 커밋과 복제는 [04](docs/04-shared-body-ownership.md)에 있습니다.

**AI 에이전트 개발 환경** ([07](docs/07-ai-assisted-workflow.md))

- 감독·주 작업자·하위 작업자의 모델 3층으로 역할을 나눕니다.
- 작업 명세에 구현 담당·완료 조건·인계 조건을 적습니다.
- 서버 권위·복제 관련 변경은 독립 설계 검토와 구현 검토를 거쳐 병합합니다.
- 자동화 시험 EgoWeapon 516/516 통과(2026-12-09, 커밋 `c36e63864`).

**서버 판정 검증** ([04](docs/04-shared-body-ownership.md), 2026-12-09)

- 교체 중에는 발사·베기·연결 요청을 서버에서도 막습니다.
- 클라이언트 입력 단계에서만 막히던 앵커 회수를 찾아 서버 거절을 추가했습니다.
- 조작된 RPC를 무지연·표준 지연 조건에서 보내는 자동화 시험으로 확인했습니다. 사용자 플레이는 하지 않았습니다.

## 문서 목록

| 문서 | 문제 | 선택 |
|---|---|---|
| [04 공유 신체의 소유권](docs/04-shared-body-ownership.md) | 2인이 하나의 신체를 번갈아 조종할 때 조종권을 어디에 두고 어떻게 넘길지, 교체 중 요청을 서버가 막는지 | 조종권은 서버만 쓰는 파티 상태 하나에 두고 한 서버 프레임에 커밋해 한 번에 복제. 교체 중 회수 요청의 서버 거절 추가 |
| [07 AI 협업 개발 체계](docs/07-ai-assisted-workflow.md) | 구현을 AI에 위임하면서 결과를 믿을 수 있어야 함 | 감독·주 작업자·하위 작업자의 3층, 고위험 변경은 별도 인스턴스의 독립 검토를 거쳐야 병합 |

설계 승인, 구현, 자동 검증, 미검증은 구분해 적었습니다. 04는 진행 중인 설계라 "현재 상태와 미검증 항목"을 따로 두었습니다.

`C++` · `Server Authority` · `Replication` · `Listen Server` · `Automation Framework` · `AI-assisted Development`

**기준일: 2026-12-10.** [공개 범위와 권리 고지](NOTICE.md)

**English overview:** This repository is the design record of *ProjectEGO* (private source repository: FPSRoguelite), a solo Unreal Engine 5.8 / C++ project in progress since 2026.05. The current game is a two-player co-op first-person puzzle platformer in which the players take turns driving a single body (a solo player covers both roles); the driver hands over control with the 1/2 keys, and a handover takes about one second. Control ownership lives in one party state written only by the server game mode and replicated through the GameState; a handover commits possession, roles and the driver in a single server frame and replicates them together, and a remote machine accepts input only after its controller, role and drive snapshot have all arrived. During a handover the server also refuses fire, slash and connect requests; a recall refusal that was enforced only at the client input stage was added on the server and verified by automation tests that send tampered RPCs with no lag and standard lag (2026-12-09, EgoWeapon 516/516 passed, not played by the user). The two documents cover shared-body ownership with this server-side check, and the AI-assisted workflow. No source code or assets are distributed.
