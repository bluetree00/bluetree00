
<div align="center">

# Beomkyu Kim | 김범규

### Unity Game Client Developer

**Gameplay Systems · Game Architecture · Steam Release**

<a href="https://github.com/bluetree00">
  <img src="https://img.shields.io/badge/GitHub-bluetree00-181717?style=flat-square&logo=github&logoColor=white"/>
</a>
<a href="https://store.steampowered.com/app/4488270/">
  <img src="https://img.shields.io/badge/Steam-RelicFairy-171A21?style=flat-square&logo=steam&logoColor=white"/>
</a>
<a href="mailto:bg000727@naver.com">
  <img src="https://img.shields.io/badge/Email-Contact-2563EB?style=flat-square&logo=gmail&logoColor=white"/>
</a>

</div>

---

## About Me

Unity와 C#을 중심으로 게임플레이 시스템을 개발하는 게임 클라이언트 개발자입니다.

게임 기획부터 시스템 설계, 콘텐츠 구현, QA 및 Steam 정식 출시까지 게임 개발의 전 과정을 경험했습니다.

- Unity 기반 게임 클라이언트 및 게임플레이 시스템 개발
- 데이터 기반 전투 시스템 및 게임 아키텍처 설계
- 런타임 상태 관리 및 리소스 관리
- Steam 플랫폼 연동 및 게임 정식 출시
- AI 개발 도구를 활용한 개발 및 검증 워크플로우

---

## 01. Featured Project

### RelicFairy

<div align="center">
  <a href="https://store.steampowered.com/app/4488270/">
    <img width="460" src="https://shared.fastly.steamstatic.com/store_item_assets/steam/apps/4488270/640633e62d88497df73968585a228d8e0918ce7f/header.jpg?t=1796292130" alt="RelicFairy"/>
  </a>

  <br/>

  <a href="https://store.steampowered.com/app/4488270/">
    <img src="https://img.shields.io/badge/Steam-Play%20Now-171A21?style=for-the-badge&logo=steam&logoColor=white"/>
  </a>
  <a href="https://github.com/bluetree00/RelicFairy">
    <img src="https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>

  <br/>

  <img src="https://img.shields.io/badge/Status-Released-238636?style=flat-square"/>
  <img src="https://img.shields.io/badge/Release-2026.12.02-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=flat-square"/>

</div>

#### Dark Fantasy Roguelike Action RPG

기사의 유물과 무기 진화, 룬 보드, 서약 시스템을 조합하여 자신만의 전투 빌드를 구성하는 다크 판타지 로그라이크 액션 RPG입니다.

매 플레이마다 달라지는 방의 구성과 보상, 성장 선택을 통해 새로운 전투 경험을 제공하며, 총 4개의 챕터와 보스 전투를 중심으로 진행됩니다.

| Project Information | Details |
| :--- | :--- |
| Development | 2025.06 ~ |
| Release | 2026.12.02 |
| Genre | Roguelike Action RPG |
| Platform | PC / Steam |
| Engine | Unity 6 |
| Language | C# |
| Developer | Bluetree Games |

### Core Gameplay

- **Action Combat** — 무기별 공격, 회피 및 스킬을 활용한 실시간 전투
- **Weapon Evolution** — 무기 강화와 진화에 따른 전투 스타일 변화
- **Rune Board** — 룬 배치 및 시너지 조합을 통한 빌드 구성
- **Vow System** — 조건과 효과를 조합하는 성장 시스템
- **Procedural Run** — 시드 기반 방 구성 및 진행 경로 선택
- **Boss Battle** — 챕터별 보스와 고유 전투 패턴

### Engineering Highlights

| System | Technical Implementation |
| :--- | :--- |
| Combat | Layered FSM, Input Buffer, 무기별 전투 처리 |
| Weapon | 듀얼 무기 슬롯, ScriptableObject 기반 무기 데이터 및 진화 |
| Boss AI | 공통 패턴 실행기, 패턴 선택 및 런타임 가중치 관리 |
| Run Flow | 시드 기반 방 진행, 보상 및 저장 상태 관리 |
| Progression | 룬 인벤토리, 배치 상태 및 성장 효과 관리 |
| Resource | Addressables, Object Pooling, UniTask |
| UI | Provider / Presenter / View, 이벤트 기반 갱신 |
| Platform | Steamworks.NET, Windows Build |

<details>
<summary><b>Explore Source Code — 주요 시스템 코드 살펴보기</b></summary>

<br/>

| System | Source Code |
| :--- | :--- |
| Input Buffer | [InputBuffer.cs](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Shared/Characters/Input/InputBuffer.cs) |
| Layered FSM | [LayerFSM](https://github.com/bluetree00/RelicFairy/tree/main/Assets/RelicFairy/Shared/Characters/PlayerState/LayerFSM) |
| Weapon Management | [PlayerWeaponManager.cs](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Shared/Characters/Weapon/PlayerWeaponManager.cs) |
| Weapon Evolution | [WeaponEvolutionSO.cs](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Weapon/Scripts/WeaponEvolutionSO.cs) |
| Boss AI | [BossPatternRunner.cs](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Characters/Monster/Monster/Boss/Core/BossPatternRunner.cs) |
| Run Sequence | [RunSequencer.cs](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Systems/Stage/MapGen/RunSequencer.cs) |
| Run Flow | [RunFlowController.cs](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Systems/Stage/MapGen/RunFlowController.cs) |
| Rune Inventory | [RunItemInventory.cs](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Systems/Stage/RunGame/RunItemInventory.cs) |
| Addressables | [AddressableManager.cs](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Systems/Managers/Scripts/AddressableManager.cs) |
| Object Pooling | [ObjectPoolerManager.cs](https://github.com/bluetree00/RelicFairy/blob/main/Assets/RelicFairy/Systems/Managers/Scripts/ObjectPoolerManager.cs) |

</details>

> 상세 게임 기획, 시스템 아키텍처 및 기술 구현 내용은 프로젝트 저장소에서 확인할 수 있습니다.

[**Project Documentation →**](https://github.com/bluetree00/RelicFairy#readme)

---

## 02. Selected Projects

<table>
  <tr>
    <td width="40%" align="center">
      <img width="300" src="https://github.com/user-attachments/assets/5320aaf3-9303-45cc-b9b2-53b718117be3" alt="EVE TERRACIDE"/>
    </td>
    <td width="60%">
      <h3>EVE TERRACIDE</h3>
      <b>3D Action RPG</b>
      <br/><br/>
      Unity / C#
      <br/><br/>
      • 플레이어 전투 및 스킬 시스템<br/>
      • FSM 기반 보스 전투 패턴<br/>
      • 퀘스트 및 대화 시스템
    </td>
  </tr>
  <tr>
    <td width="40%" align="center">
      <img width="300" src="https://github.com/user-attachments/assets/f3c75dcd-1f44-4d29-b0f1-11c2540b763f" alt="StellaWave"/>
    </td>
    <td width="60%">
      <h3>StellaWave</h3>
      <b>TPS Defense</b>
      <br/><br/>
      Unity / C#
      <br/><br/>
      • TPS 기반 전투 시스템<br/>
      • 건축과 디펜스를 결합한 게임플레이<br/>
      • 팀 기반 게임 개발
    </td>
  </tr>
  <tr>
    <td width="40%" align="center">
      <a href="https://github.com/loremtho/SHA_Project">
        <img width="300" src="https://github.com/user-attachments/assets/b6e56c67-ec80-4e0b-89da-a5ca906afd37" alt="SHA Project"/>
      </a>
    </td>
    <td width="60%">
      <h3>SHA Project</h3>
      <b>AI Image Generation Service</b>
      <br/><br/>
      Python / Django / Stable Diffusion
      <br/><br/>
      • AI 이미지 생성 웹 서비스<br/>
      • 백엔드 및 데이터베이스 구현<br/>
      • 생성형 AI 활용 프로젝트
      <br/><br/>
      <a href="https://github.com/loremtho/SHA_Project">View Repository</a>
    </td>
  </tr>
</table>

---

## 03. Technical Skills

### Core Technologies

<p>
  <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/Unity-222222?style=for-the-badge&logo=unity&logoColor=white"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
</p>

### Unity & Game Development

<p>
  <img src="https://img.shields.io/badge/URP-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Addressables-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/UniTask-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Input%20System-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Cinemachine-2563EB?style=flat-square"/>
  <img src="https://img.shields.io/badge/Steamworks.NET-171A21?style=flat-square&logo=steam"/>
</p>

| Area | Knowledge & Experience |
| :--- | :--- |
| Gameplay | FSM, Animator, Physics, Input System, AI Navigation |
| Architecture | OOP, Interface, ScriptableObject, Service Locator |
| Runtime | Object Pooling, Async Programming, Resource Management |
| UI | uGUI, TextMeshPro, Event-driven UI |
| Data | CSV, JSON, Save / Load, Runtime Data |
| Platform | Steam Integration, Windows Build |

### Development Tools

<p>
  <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square"/>
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square"/>
  <img src="https://img.shields.io/badge/Unity%20MCP-222222?style=flat-square&logo=unity"/>
  <img src="https://img.shields.io/badge/Unity%20Profiler-222222?style=flat-square"/>
</p>

### Additional Experience & Learning

<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white"/>
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white"/>
  <img src="https://img.shields.io/badge/Unreal%20Engine-313131?style=flat-square&logo=unrealengine&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
</p>

---

## 04. Development Activity

### Contribution Graph

<div align="center">
  <a href="https://github.com/bluetree00?tab=overview">
    <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=bluetree00&amp;bg_color=0d1117&amp;color=c9d1d9&amp;line=58a6ff&amp;point=58a6ff&amp;area=true&amp;hide_border=true" alt="GitHub Contribution Graph"/>
  </a>
</div>

### Development Records

| Activity | Link |
| :--- | :--- |
| GitHub Contribution History | [View Activity](https://github.com/bluetree00?tab=overview) |
| RelicFairy Main Branch | [View Commits](https://github.com/bluetree00/RelicFairy/commits/main/) |
| RelicFairy Author History | [View My Commits](https://github.com/bluetree00/RelicFairy/commits/main/?author=bluetree00) |
| RelicFairy Branches | [View Branches](https://github.com/bluetree00/RelicFairy/branches) |
| RelicFairy Pull Requests | [View Pull Requests](https://github.com/bluetree00/RelicFairy/pulls?q=is%3Apr) |

<sub>공개 기여 그래프는 비공개 저장소 및 모든 브랜치의 작업량을 포함하지 않을 수 있습니다.</sub>

---

## 05. Development Workflow

<div align="center">

**Game Design → Architecture → Implementation → Validation → Release**

</div>

| Phase | Description |
| :--- | :--- |
| Planning | 게임 기획 및 기능 요구사항 정의 |
| Architecture | 시스템 책임 분리 및 데이터 구조 설계 |
| Implementation | 게임플레이 및 콘텐츠 구현 |
| Validation | 컴파일 확인, 플레이 테스트, 디버깅 |
| Release | 빌드, 플랫폼 연동 및 출시 |

### AI-Assisted Development

Claude Code와 Unity MCP 등 AI 개발 도구를 활용하여 코드 작성, 리팩터링, 디버깅 및 반복적인 개발 작업을 보조합니다.

프로젝트 개발 규칙과 검증 절차를 문서화하고, 컴파일 및 플레이 테스트를 통해 변경 사항을 확인하는 개발 방식을 지향합니다.

- [Project Development Guidelines](https://github.com/bluetree00/RelicFairy/blob/main/CLAUDE.md)
- [Unity Editor Debug Tools](https://github.com/bluetree00/RelicFairy/tree/main/Assets/RelicFairy/Editor/Debug)

---

## Contact

<div align="center">

<a href="mailto:bg000727@naver.com">
  <img src="https://img.shields.io/badge/Email-bg000727%40naver.com-2563EB?style=flat-square"/>
</a>
<a href="https://github.com/bluetree00">
  <img src="https://img.shields.io/badge/GitHub-bluetree00-181717?style=flat-square&logo=github"/>
</a>
<a href="https://cafe.naver.com/bluetree00">
  <img src="https://img.shields.io/badge/Naver-Development%20Community-03C75A?style=flat-square&logo=naver&logoColor=white"/>
</a>

<br/><br/>

<sub>Game Client Developer · Bluetree Games</sub>

</div>
