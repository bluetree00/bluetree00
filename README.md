<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:2563EB&height=190&section=header&text=Beomkyu%20Kim&fontSize=52&fontColor=FFFFFF&desc=Unity%20Game%20Client%20Developer&descSize=19&descAlignY=70" alt="Beomkyu Kim - Unity Game Client Developer" />
  <a href="https://github.com/bluetree00"><img src="https://img.shields.io/badge/GitHub-bluetree00-181717?style=flat-square&logo=github" alt="GitHub" /></a>
  <a href="https://store.steampowered.com/app/4488270/"><img src="https://img.shields.io/badge/Steam-RelicFairy-171A21?style=flat-square&logo=steam" alt="Steam" /></a>
  <a href="mailto:bg000727@naver.com"><img src="https://img.shields.io/badge/Email-Contact-2563EB?style=flat-square" alt="Email" /></a>
</div>

## About Me

Unity와 C#을 중심으로 게임플레이 시스템을 개발하는 게임 클라이언트 개발자 김범규입니다.
기획, 시스템 설계, 콘텐츠 구현, QA 및 Steam 정식 출시까지 게임 개발의 전 과정을 경험했습니다.
전투 시스템, 데이터 기반 설계, 런타임 상태 관리에 관심을 두고 있으며, C#과 CS 기초 및 독립적인 구현 역량을 지속적으로 강화하고 있습니다.

## Featured Project — RelicFairy

<div align="center">
  <a href="https://store.steampowered.com/app/4488270/">
    <img width="720" src="https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4488270/640633e62d88497df73968585a228d8e0918ce7f/header.jpg?t=1796292130" alt="RelicFairy 공식 Steam 캡슐 이미지" />
  </a>
</div>

**Dark Fantasy · Roguelike Action RPG · Windows / Steam**

[![RelicFairy Steam](https://img.shields.io/badge/Steam-Play%20RelicFairy-171A21?style=for-the-badge&logo=steam)](https://store.steampowered.com/app/4488270/)
[![Source](https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github)](https://github.com/bluetree00/RelicFairy)

전투와 탐험을 통해 룬을 획득하고, 룬 보드와 무기 진화로 자신만의 빌드를 구성하는 싱글 플레이 액션 RPG입니다.

형태 없는 검을 칼리번 또는 클라렌트로 진화시키고, 가웨인과 랜슬롯의 유물, 룬 시너지, 조건과 효과를 조합하는 서약을 통해 매 Run의 전투 방식을 변화시키는 것이 핵심 기획입니다.

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2025.06 ~ |
| 정식 출시 | 2026.12.02 |
| 기술 | Unity 6 · C# · URP · Addressables · UniTask · Steamworks.NET |
| 주요 콘텐츠 | 4개 챕터 · 룬 보드 · 무기 진화 · 서약 · 보스 전투 |

### Engineering Highlights

| System | Implementation | Source |
| --- | --- | --- |
| Combat | 이동/행동 계층 FSM, 입력 버퍼 | [FSM](https://github.com/bluetree00/RelicFairy/tree/main/Assets/RelicFairy/Shared/Characters/PlayerState/LayerFSM) · [InputBuffer](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Shared/Characters/Input/InputBuffer.cs) |
| Weapon | 듀얼 슬롯, 데이터 기반 무기 진화 | [WeaponManager](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Shared/Characters/Weapon/PlayerWeaponManager.cs) · [Evolution](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Weapon/Scripts/WeaponEvolutionSO.cs) |
| Boss AI | 공통 패턴 실행기, 런타임 가중치 분리 | [BossPatternRunner](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Characters/Monster/Monster/Boss/Core/BossPatternRunner.cs) |
| Run Flow | 시드 기반 진행 일정, 방 전환 및 보상 복구 | [RunSequencer](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Systems/Stage/MapGen/RunSequencer.cs) · [RunFlow](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Systems/Stage/MapGen/RunFlowController.cs) |
| Progression | 룬 배치/보관 상태 분리, 이벤트 기반 갱신 | [Inventory](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Systems/Stage/RunGame/RunItemInventory.cs) |
| Resources | 비동기 로딩, 핸들 관리, 오브젝트 풀링 | [Addressables](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Systems/Managers/Scripts/AddressableManager.cs) · [Pooling](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Systems/Managers/Scripts/ObjectPoolerManager.cs) |

[프로젝트 상세 소개](https://github.com/bluetree00/RelicFairy#readme) · [개발 커밋](https://github.com/bluetree00/RelicFairy/commits/main/) · [브랜치](https://github.com/bluetree00/RelicFairy/branches)

## Selected Projects

| Project | Description |
| --- | --- |
| <img width="220" src="https://github.com/user-attachments/assets/5320aaf3-9303-45cc-b9b2-53b718117be3" alt="EVE TERRACIDE" /> | **EVE TERRACIDE** · 3D Action RPG<br/>Unity / C#<br/>플레이어 전투, FSM 기반 보스 패턴, 퀘스트 및 대화 시스템 |
| <img width="220" src="https://github.com/user-attachments/assets/f3c75dcd-1f44-4d29-b0f1-11c2540b763f" alt="StellaWave" /> | **StellaWave** · TPS Defense<br/>Unity / C#<br/>건축과 디펜스를 결합한 팀 게임 개발 프로젝트 |
| <a href="https://github.com/loremtho/SHA_Project"><img width="220" src="https://github.com/user-attachments/assets/b6e56c67-ec80-4e0b-89da-a5ca906afd37" alt="SHA Project" /></a> | **SHA Project** · AI Image Generation<br/>Python / Django / Stable Diffusion<br/>이미지 생성 웹 서비스 및 백엔드 데이터베이스 구현<br/>[Repository](https://github.com/loremtho/SHA_Project) |

## Technical Skills

| Category | Skills |
| --- | --- |
| Core | ![CSharp](https://img.shields.io/badge/C%23-512BD4?style=flat-square) ![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity) |
| Gameplay | FSM · Input System · Animator · Physics · AI Navigation |
| Architecture | ScriptableObject · Service Locator · Interface · Event-driven UI |
| Runtime | Addressables · Object Pooling · UniTask · Save / Load |
| Platform | Steamworks.NET · Windows Build |
| Tools | Git · GitHub · VS Code · Claude Code · Unity MCP |
| Additional / Learning | C · C++ · Python · Django · Unreal Engine · MySQL |

## Development Activity

아래 통계는 외부 서비스가 제공하는 공개 기여 기록이며, 비공개 저장소 및 전체 브랜치의 작업량을 모두 나타내지는 않습니다.

<div align="center">
  <a href="https://github.com/bluetree00?tab=overview"><img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=bluetree00&theme=github-compact&hide_border=true&area=true" alt="Recent GitHub contribution activity" /></a>
</div>

<div align="center">
  <a href="https://github.com/bluetree00?tab=overview"><img width="48%" src="https://github-readme-stats.vercel.app/api?username=bluetree00&show_icons=true&hide_border=true&theme=transparent" alt="GitHub statistics" /></a>
  <a href="https://github.com/bluetree00?tab=overview"><img width="48%" src="https://streak-stats.demolab.com?user=bluetree00&theme=transparent&hide_border=true" alt="GitHub contribution streak" /></a>
</div>

| Development Records | Links |
| --- | --- |
| GitHub contribution history | [Profile activity](https://github.com/bluetree00?tab=overview) |
| RelicFairy commit history | [All main commits](https://github.com/bluetree00/RelicFairy/commits/main/) |
| RelicFairy author-filtered history | [bluetree00 commits](https://github.com/bluetree00/RelicFairy/commits/main/?author=bluetree00) |
| Branch history | [Branches](https://github.com/bluetree00/RelicFairy/branches) |

## Development Workflow

기획 및 요구사항 정의 → 시스템 설계 → 구현 → 컴파일 및 플레이 테스트 → 수정 → 빌드 및 출시

AI 개발 도구를 활용한 코드 작성과 리팩터링, 디버깅을 병행하며 프로젝트 단위 개발 규칙과 검증 절차를 관리합니다.

[개발 지침](https://github.com/bluetree00/RelicFairy/blob/main/CLAUDE.md) · [Editor Debug Tools](https://github.com/bluetree00/RelicFairy/tree/main/Assets/RelicFairy/Editor/Debug)

## Contact

- Email: [bg000727@naver.com](mailto:bg000727@naver.com)
- GitHub: [bluetree00](https://github.com/bluetree00)
- Development Community: [네이버 개발 카페](https://cafe.naver.com/bluetree00)

<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:2563EB&height=90&section=footer" alt="" />
</div>
