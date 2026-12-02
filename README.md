<p align="center">
  <img src="./Assets/04_Images/Sprites/UI/Icon/AppIcon.png" width="220" alt="Slime Raising App Icon"/>
</p>

<h1 align="center">슬라임키우기 | Slime Raising</h1>

<p align="center">
  <strong>2D Mobile Action Roguelike RPG</strong>
</p>

<p align="center"><a href="https://mjoon31.github.io/mjoon31/projects/slime-raising/">프로젝트 상세 소개</a> | <a href="https://mjoon31.github.io/mjoon31/projects/slime-raising/#gameplay">플레이 영상</a> | <a href="https://github.com/mjoon31/slime-raising/wiki">개발 위키</a></p>

---

## 🎮 프로젝트 소개

**슬라임키우기**는 Unity와 C#을 기반으로 기획부터 게임플레이 시스템 구현까지 단독 개발한 **2D 모바일 뱀서라이크 액션 로그라이크 RPG**입니다.

플레이어는 지속적으로 등장하는 몬스터를 처치해 경험치를 획득하고, 무작위로 제공되는 액티브 스킬과 패시브 능력을 조합하여 캐릭터를 성장시킵니다. 웨이브, 라운드별 전투와 이벤트, 보스전을 거쳐 보상을 획득하며, 이를 활용한 영구 능력 강화가 다음 플레이로 이어지는 **반복 성장형 게임 구조**를 구현했습니다.

개발 과정에서는 **캐릭터, 전투, 스킬, 게임 진행 시스템을 기능별로 분리**했습니다. 스킬과 전투 설정은 ScriptableObject로 관리하고, 반복해서 등장하는 몬스터와 경험치 잼은 오브젝트 풀에서 재사용합니다.

[![슬라임키우기 플레이 영상 썸네일](https://mjoon31.github.io/mjoon31/assets/resources/slime-raising/gameplay-poster.jpg)](https://mjoon31.github.io/mjoon31/projects/slime-raising/#gameplay)

## 📋 프로젝트 정보

| 항목 | 내용 |
|---|---|
| 프로젝트명 | 슬라임키우기 &#124; Slime Raising |
| 개발 형태 | 개인 프로젝트 |
| 담당 범위 | 게임 기획, 클라이언트 구현 |
| 최초 제작 기간 | 2026.03.18 ~ 2026.09.30 |
| 후속 수정 | 2026.10.05 첫 실행 씬 진입, 2026.11.06 몬스터 방향 표시 |
| 장르 | 2D 뱀서라이크 액션 로그라이크 RPG |
| 플랫폼 | Android |
| 엔진 | Unity 2022.3.60f1 |
| 언어 | C# |
| 개발 도구 | Visual Studio, Git, GitHub |

## ⚙️ 주요 구현 기능

- **캐릭터 및 전투 시스템:** 플레이어 조작, 공격, 피격 및 몬스터 AI
- **스킬 및 성장 시스템:** 액티브 스킬, 패시브 능력, 영구 능력 강화
- **게임 진행 시스템:** 웨이브, 라운드, 이벤트 및 보스 전투
- **UI 및 편의 기능:** UI 애니메이션, 사운드 설정, 한국어와 영어 로컬라이제이션
- **데이터 및 최적화:** ScriptableObject 기반 데이터 관리, 오브젝트 풀링, 유저 정보 저장

## 🔄 게임 진행 흐름

타이틀 → 로비 → 전투 → 승리 또는 패배 → 보상 정산 → 로비에서 능력 강화

## 🧩 대표 코드

- [BattleManager](https://github.com/mjoon31/slime-raising/blob/main/Assets/02_Scripts/Manager/BattleManager.cs)에서 전투의 시작과 진행을 확인합니다.
- [SpawnManager](https://github.com/mjoon31/slime-raising/blob/main/Assets/02_Scripts/Manager/SpawnManager.cs)는 몬스터를 종류별로 재사용합니다. 마지막 몬스터 반환과 풀 정리가 겹치지 않도록 다음 프레임에 풀을 제거합니다.
- [DropManager](https://github.com/mjoon31/slime-raising/blob/main/Assets/02_Scripts/Manager/DropManager.cs)는 경험치 잼의 생성, 회수와 재사용을 관리합니다. [풀링 구조](https://github.com/mjoon31/slime-raising/wiki/12-Memory-and-Pooling)

## 🛠️ 개발 중 해결한 문제

- **첫 실행 시 로딩 화면** | 처음 전투에 진입할 때 로딩 화면을 건너뛰어, 안내 문구를 준비한 뒤 다음 씬을 활성화하도록 순서를 수정했습니다. [씬 진입 수정](https://github.com/mjoon31/slime-raising/issues/4)
- **몬스터 좌우 반전** | 몬스터가 이동하는 방향과 바라보는 방향이 일치하도록 스케일 부호를 수정했습니다. [몬스터 방향 수정](https://github.com/mjoon31/slime-raising/issues/5)

[전체 수정 이력](https://github.com/mjoon31/slime-raising/wiki/19-Troubleshooting)

## 📦 실행 환경과 공개 범위

Unity 버전은 [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt)에 기록되어 있습니다. [제외 목록](.gitignore)의 `Assets/00_ThirdParty/`에 해당하는 외부 자산은 별도로 준비해야 합니다. 공개 클론만으로 전체 게임의 실행은 확인되지 않았습니다.
