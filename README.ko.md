[English](README.md) · [日本語ポートフォリオ](https://hato-1998.github.io/GGOResume/ja/)

# ProjectEW 설계 기록

**Unreal Engine 5.8 · C++ · 1인 개발 · 2026.05 ~ 진행 중 · 원본 리포 이름 FPSRoguelite(비공개)**

이 저장소는 개인 프로젝트 ProjectEW의 설계 기록입니다. 소스 코드는 공개하지 않고, 프로그래밍 구조와 설계 판단을 문서와 다이어그램으로 설명합니다. 기준일은 **2026-12-21**입니다.

## 현행 게임

- 2인(솔로는 두 역할 겸임)이 신체 하나를 번갈아 조종하는 협동 1인칭 퍼즐 플랫포머입니다.
- [Windows 시험판 다운로드](https://hato-1998.itch.io/project-ew) · 2026년 12월 17일 공개. 검과 앵커 총을 번갈아 사용해 거대한 기둥을 오르는 스테이지 하나를 플레이할 수 있습니다.
- 12월 18일 개발판에서는 교대 대기를 없애고 조종권 이전 후 0.5초 동안 재교대를 막았습니다. 즉시 교대 자동화 시험 21건을 통과했습니다.

## 프로그래머 관점의 요지

**구조·네트워크**

- 조종권은 서버 게임 모드만 쓰는 파티 상태 하나에 두고 GameState로 복제합니다.
- 교대를 확정할 때 서버는 한 프레임 안에 빙의 대상과 역할, 신체의 조종자를 함께 바꾸고 그 결과를 복제합니다.
- 클라이언트는 컨트롤러와 역할, 서버가 보낸 조종자 정보가 모두 적용된 뒤에 입력을 받습니다.
- 리슨 서버 2인 협동입니다. 조종권의 커밋과 복제는 [04](docs/04-shared-body-ownership.md)에 있습니다.

**AI 에이전트 개발 환경** ([07](docs/07-ai-assisted-workflow.md))

- 감독·주 작업자·하위 작업자의 모델 3층으로 역할을 나눕니다.
- 작업 명세에 구현 담당·완료 조건·인계 조건을 적습니다.
- 서버 권위·복제 관련 변경은 독립 설계 검토와 구현 검토를 거쳐 병합합니다.
- 자동화 시험 EgoWeapon 516/516 통과(2026-12-09, 커밋 `c36e63864`).

**서버 판정 검증** ([04](docs/04-shared-body-ownership.md), 2026-12-09)

- 당시 교체에 걸리던 약 1초 동안 서버가 발사·베기·연결 요청을 거절했습니다.
- 클라이언트 입력 단계에서만 막히던 앵커 회수를 찾아 서버 거절을 추가했습니다.
- 조작된 RPC를 무지연·표준 지연 조건에서 보내는 자동화 시험으로 확인했습니다. 사용자 플레이는 하지 않았습니다.

## 문서 목록

| 문서 | 문제 | 선택 |
|---|---|---|
| [04 공유 신체의 소유권](docs/04-shared-body-ownership.md) | 2인이 하나의 신체를 번갈아 조종할 때 조종권을 어디에 두고 어떻게 넘길지, 교체 중 요청을 서버가 막는지 | 조종권은 서버만 쓰는 파티 상태 하나에 두고 한 서버 프레임에 커밋해 한 번에 복제. 교체 중 회수 요청의 서버 거절 추가 |
| [07 AI 협업 개발 체계](docs/07-ai-assisted-workflow.md) | 구현을 AI에 위임하면서 결과를 믿을 수 있어야 함 | 감독·주 작업자·하위 작업자의 3층, 고위험 변경은 별도 인스턴스의 독립 검토를 거쳐야 병합 |

설계 승인, 구현, 자동 검증, 미검증은 구분해 적었습니다. 04는 진행 중인 설계라 "현재 상태와 미검증 항목"을 따로 두었습니다.

`C++` · `Server Authority` · `Replication` · `Listen Server` · `Automation Framework` · `AI-assisted Development`

**기준일: 2026-12-21.** [공개 범위와 권리 고지](NOTICE.md)

**English overview**

ProjectEW is a solo-developed first-person puzzle platformer built with Unreal Engine 5.8 and C++. Two players share one body, or one player can control both roles. The [Windows prototype](https://hato-1998.itch.io/project-ew) includes one stage. The server transfers control and updates both roles in one frame. The client waits until its controller, role and driver state agree before accepting input. The December 18 development build removed the handover delay and added a 0.5-second lock before the next swap. This change came after the December 17 public build.
