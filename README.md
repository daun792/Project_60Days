# DEAD.NET | Project 60Days

맵과 거점을 오가며 생존을 이어가는 Unity 팀 게임 프로젝트입니다. 이 저장소는 팀 원본을 포크하고, 개인 작업을 중심으로 정리한 기록입니다.

[팀 원본 저장소](https://github.com/Project-60Days/Project_60Days) · [작업 커밋](https://github.com/Project-60Days/Project_60Days/commits/master/?author=daun792)

## 프로젝트 소개

| 항목 | 내용 |
| --- | --- |
| 프로젝트 | DEAD.NET |
| 엔진 | Unity 2021.3.15f1 |
| 언어 | C# |
| 형태 | 팀 게임 프로젝트 |
| 주요 작업 | 이벤트 구조, 인벤토리 UI, 타일·맵 기능 리팩터링 |

맵 탐색과 거점 이동, 아이템 관리, 게임 내 날짜 진행 등이 연결되는 게임입니다. 팀 전체가 개발한 프로젝트이며 아래에는 커밋과 코드로 확인한 개인 작업을 중심으로 소개합니다.

## 살펴볼 기능

- 맵과 거점 사이 이동 및 타일 정보 갱신
- 게임 날짜 전환과 UI 표시
- 인벤토리, 장착 아이템 및 자원 표시
- 튜토리얼과 게임 진행 이벤트

## 담당한 구현

### 게임 이벤트 전달 구조

날짜가 바뀔 때 맵, 카메라, UI와 게임 상태가 함께 바뀌어야 합니다. 기존의 날짜 진행 코드에서 여러 관리자를 직접 호출하던 부분을 이벤트를 발행하고 구독하는 흐름으로 정리했습니다.

`EventCode`별 리스너를 `Dictionary<EventCode, List<IListener>>`에 보관하고, `PostEvent`가 같은 코드를 구독한 객체에 이벤트를 전달합니다. 날짜 전환은 시작·중간·완료 이벤트로 나누어 맵 갱신과 UI 표시, 새 날짜 시작이 각각 이어지도록 구성했습니다. 씬이 로드되면 사라진 리스너를 정리하는 처리도 있습니다.

[이벤트 매니저](Assets/02.%20Scripts/000%20Refactoring/Manager/EventManager.cs) · [이벤트 정의](Assets/02.%20Scripts/000%20Refactoring/Manager/EventInterface.cs) · [도입 커밋](https://github.com/Project-60Days/Project_60Days/commit/8a9de64eeda8f068436714b46bf336097959a8aa)

### 인벤토리와 아이템 UI

인벤토리 패널과 장착 아이템 스크립트를 정리하고, 아이템 변경을 `ItemUpdate` 이벤트로 전달해 상단 UI의 아이템 수량을 갱신하도록 연결했습니다. 타일이나 구조물에서 사용하는 아이템 검사도 함께 수정했습니다.

[인벤토리 패널 작업](https://github.com/Project-60Days/Project_60Days/commit/6010c49595b1b468554a0513b15a83c1990bd4e4) · [장착 아이템 리팩터링](https://github.com/Project-60Days/Project_60Days/commit/c8d100120d8c8f9de185963e653b732594e6a9e7)

### 맵과 타일 구조

타일과 컨트롤러의 책임을 나누고 다시 합치는 리팩터링을 진행했으며, 타일 정보 표시와 맵 아이콘 관련 오류도 수정했습니다. 게임 시작, 맵·거점 이동, 타일 업데이트 등의 이벤트를 추가했습니다.

[타일 구조 변경](https://github.com/Project-60Days/Project_60Days/commit/505f18e4481a53fedf7e82d485e71aa208e76740) · [타일 업데이트 이벤트](https://github.com/Project-60Days/Project_60Days/commit/27f9f8920446ec94df26efd1200ded10b1892b0a)

## 프로젝트 열기

1. 저장소를 내려받아 Unity Hub에 저장소 루트를 추가합니다.
2. 프로젝트에 기록된 Unity **2021.3.15f1**로 엽니다.
3. `Assets/01. Scenes`의 씬과 프로젝트 설정을 확인한 뒤 실행합니다.

실행 환경과 외부 에셋 설치 여부에 따라 추가 설정이 필요할 수 있습니다. 이 포크 README 작성 과정에서 게임 실행은 검증하지 않았습니다.

## 참고

- 이 포크에는 원본의 기본 브랜치 `master`를 가져왔습니다.
- 팀 전체 기여와 최신 상태는 [원본 저장소](https://github.com/Project-60Days/Project_60Days)를 참고해 주세요.
