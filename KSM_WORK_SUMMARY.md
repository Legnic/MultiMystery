# MultiMystery — KSM(고수민) 작업 정리

작성: 2026-12-07 · 대상 기간: 2026-10-06 ~ 2026-11-27 · 기준 커밋: `cfd3e83` (Develop = main)

다른 PC에서 이어서 작업할 때 맨 먼저 읽는 요약본입니다. 자세한 근거와 수치는 저장소의 `CLAUDE.md`(날짜별 상세 기록)에 있고, 이 문서는 그 위에 얹는 지도 역할입니다. 둘이 다르면 `CLAUDE.md`가 정확합니다.

---

## 1. 지금 상태

| 항목 | 값 |
|---|---|
| 프로젝트 | Unity 6000.6.0f1, URP 17.6, Forward+, Input System, Netcode for GameObjects 2.13.3 + Multiplayer Services 2.3.3 |
| 브랜치 | `Develop` = `origin/Develop` = `origin/main` = `cfd3e83` (11/27에 main을 fast-forward로 올림) |
| 마지막 커밋 | 망원경 별자리 지도 탐색 + `DebugEscapeTrigger`를 개발 빌드 전용으로 + 원격(KJH 황금상 사운드) 병합 |
| 빌드 | `C:\Users\mbc\Desktop\MeetYouFinal\MeetYou.exe` (StandaloneWindows64, 개발 빌드 아님, 에러 0·경고 534, 1.5GB, `Develop` 씬만) |
| 치트 | 일반 빌드에서는 전부 빠짐 (아래 6번 참고) |
| 작업 폴더 | 깨끗함. 이 문서만 새 파일(미추적) |

**사람 소유 영역**: `KSM`=고수민, `KJH`=김진호, `LGH`=이건호, `LCW`=이채원, `KWJ`=고우진, `LHJ`=이현지. 공용이 아니면 각자 이니셜 폴더에만 파일을 둔다. 다른 사람 폴더를 고칠 때는 최소 변경으로 하고 알린다.

---

## 2. 다른 PC에서 시작하는 법

1. 저장소 받기: `git clone https://github.com/Legnic/MultiMystery.git` 후 `Develop` 체크아웃.
2. Unity Hub로 **6000.6.0f1** 설치(Windows Standalone 빌드 모듈 포함) 후 프로젝트 열기. 처음 열 때 임포트가 오래 걸린다(VARCO 모델·라이트맵 때문에).
3. **UnityYAMLMerge 병합 설정 (PC마다 한 번)** — 충돌 마커가 박힌 채 커밋되는 사고(10/27)를 막는다:
   ```
   git config --local include.path ../.gitconfig-unitymerge
   ```
4. Claude Code로 작업할 경우: 저장소 루트의 `CLAUDE.md`를 자동으로 읽는다. Unity 에디터를 먼저 연 뒤 Unity CLI(베타)의 MCP(`unity mcp`)가 연결돼야 씬을 직접 조작할 수 있다(`.mcp.json`에 등록됨, `unity --version`으로 확인).
5. 에디터에서 씬 작업 중에는 **다른 터미널에서 그 씬이 들어 있는 브랜치를 체크아웃/풀하지 않는다.** 디스크의 `.unity`가 바뀌면 저장·커밋 전 작업이 통째로 날아간다(10/16 실제 사고).
6. 커밋 전 `grep -rn "^<<<<<<< " .`로 충돌 마커가 없는지 확인한다.

이 PC에서만 있는 것(복사해야 함): `C:\Users\mbc\.claude\projects\...\memory\`의 Claude 메모리, `Builds/` 같은 gitignore 대상, `CLAUDE.local.md`가 있다면 그것.

---

## 3. 날짜별 작업 요약

### 10/6 — Develop 통합의 시작
- Develop의 `FPSPlayer`에 KJH 상호작용(E키), 사진 촬영, 단서 보기를 연결. 이동·시점 잠금은 `IPlayerLock` 인터페이스로 일반화.
- E키가 안 먹던 원인: 입력 액션 참조 2개가 null, 플레이어 태그가 `Untagged`. 입력 액션은 `AssetDatabase.LoadAllAssetsAtPath("Assets/InputSystem_Actions.inputactions")`의 영속 서브에셋으로 연결해야 프리팹에 저장된다.
- 프리팹은 씬 오브젝트(Canvas UI 등)를 참조할 수 없다 → 런타임 주입(`ConfigureForOwner` 패턴).
- KJH의 암전·파형 중앙 이동·`PlayerAbilities`를 Develop에 반영.
- (이 플레이어 체계는 10/8 `164d8d4`에서 LGH `NetworkPlayer`/`PlayerInteractor`로 교체돼 지금은 없다. CLAUDE.md의 10/6 섹션 3개는 과거 기록.)

### 10/16
- 편집 중 씬이 git 체크아웃으로 덮어써져 작업이 사라진 사고 → 위 2번의 5번 규칙.

### 10/21 — 네트워크 정책
- "전면 재구축" 대신 **규칙 + 검사**: 씬의 `NetworkObject`는 프리팹이어야 하고 `DefaultNetworkPrefabs.asset`에 등록돼 있어야 한다. 검사 메뉴 `Tools/Network/Validate Scene NetworkObjects`.
- 브랜치를 Develop에 병합할 때마다 이 검사를 돌린다.
- `DayNightCycle`을 `NetworkVariable`로 동기화(지금은 밤 고정).

### 10/22 — 옵션 · 게임 흐름 · 대기방
- 옵션(P0/P1): 음량, 밝기, 마우스 감도, 전체화면, 해상도, 마이크/스피커 선택, 조준점(크기·색·모양). 로컬 전용이며 `Time.timeScale`을 쓰지 않는다. 저장은 PlayerPrefs(`KSM_PlayerOptions_v1`).
- 일시정지(커서 풀림) 동안 이동·상호작용이 안 멈추던 문제 수정: 판단 기준은 `Cursor.lockState != Locked`.
- 게임 흐름 `GameFlowSync`: Lobby → Intro → Playing → Ending → Result. 대기방 준비 버튼 + 3초 카운트다운. 대기방에서는 저택을 불투명 캔버스로 가림.
- GIM-005(정원 미로) Develop 통합. `GameFlowSync`가 `DefaultNetworkPrefabs`에서 빠져 있던 것 복구.
- VARCO 모델 교체 1차: 인형극 무대, 도르래(로프 스케일 코드 수정 포함), 믹서.

### 10/23 — 기믹 통합 · 대량 검증
- Develop에 GIM-004, GIM-007, GIM-008(다락 보상), 별 상자 + `LockBoxNetworkSync`, `GimmickDoors`(기믹 완료 시 문 잠금) 반영.
- GIM-001~005를 Develop에서 판정 로직 호출로 끝까지 통과시켜 검증.
- 버그: 타이틀 화면이 안 보임(`IsSpawned` 가드), 방 만들기 화면 뒤로가기 버튼 사라짐, 방을 나가면 로비 캔버스가 안 꺼짐.
- GIM-002 열쇠를 손에 드는 방식에서 **인벤토리 방식**으로 변경(`Item_Gim002*` 아이템, `ItemNetworkSync.RequestConsume`).
- 약품 재료·분쇄기·가루 접시·장난감 상자·열쇠·피아노 벤치/건반 문양 등 VARCO 교체 2~4차.
- 플레이테스트 버그 5건: 음악실 문 재잠금, 책상 서랍 9개, 장난감 상자, 침대 콜라이더, 왼손 들기.
- 병합 사고 복구: `ItemDatabase_LGH`의 GIM-002 열쇠 항목이 병합으로 사라짐 → 끝에 다시 추가. 목록형 에셋(`DefaultNetworkPrefabs`, `ItemDatabase_LGH`)은 병합 후 항목이 다 살아 있는지 직접 확인.

### 10/26 — 플레이 피드백 대량 수정
- 왼손 아이템을 상대 화면에도 표시(`HoldableNetworkSync`), 웅크리기(Ctrl)·달리기(Shift), 플레이어끼리 통과 방지, 아바타 손 부착과 웅크림 동기화.
- 인형·상자·책상·랙 위치/콜라이더 버그, 서재 비밀문 벽지 패치, 쓰레기통 모델.
- 다락을 계단 ↔ 사다리로 오가며 시도 → 최종적으로 `Door_Attic`과 펜스는 비활성화 상태. (다락 접근 형태는 지금 기획 확정이 아님.)

### 10/27~29
- 감정표현 손(`EmoteHand`): 마우스 가운데 버튼 도넛 메뉴, 상대 화면 동기화. LHJ의 손 5종 연결.
- 병합 안전장치(UnityYAMLMerge) 설정.
- 게스트가 호스트 물건을 못 보던 버그: `GetPlayerNetworkObject`는 서버에서만 동작 → `LGH.NetworkPlayer.All`에서 `OwnerClientId`로 찾도록 수정.
- LCW 사운드 61개 연결(`LcwSoundBank`, `LcwSoundDirector`).
- 층별 지도 액자(1층·2층).

### 10/30~31 — 라이팅 · 연출
- 안방 시범 베이크 → 건물 나머지 31개 공간 베이크(GPU 베이커), 반사 프로브, 창가 달빛 스포트 37개.
- 야외 밤 조명(스카이박스·달·가로등·분수), 방향광을 렌더링 레이어로 야외 전용 분리.
- 상대 플레이어 타원형 접지 그림자(깊이 기반 데칼).
- 오프닝·엔딩 스킵 버튼, 결과 화면을 타이틀 스타일로.
- 방이 끝나면 씬을 다시 불러옴(`RoomSceneReloader`). 손 양초 과노출 수정. 개발자 모드 `develop` 커맨드 추가.

### 11/5 — 규칙 개편 · 외곽선 · 최적화 · 옵션
- 문은 기믹이 끝나도 저절로 열리지 않고 **잠금만 풀린다**. 방 이름은 게임 속 지도 기준(Kitchen=약품 재료실, Guest2=약품 조제실, Guest1=손님방 등).
- 별 상자(금고) 숫자를 마우스 휠로 입력. 안방은 처음부터 열림.
- 밝은 초록 외곽선(열쇠는 집을 수 있을 때만): `OutlineRendererFeature` 등.
- 1차 최적화(목표 GTX 1650 / RAM 8GB): 그림자 캐스터 제한, 품질 단계(낮음/높음/자동), 오클루전 컬링, 미사용 권총 의존 제거. 스폰 지점 드로우콜 5,434 → (낮음 단계) 573.
- 옵션: 해상도 즉시 미리보기(저장 안 하면 복귀), 전체 음량 70%를 현재 수준으로 정정(최대 약 1.43배, 예전 저장값 자동 변환). 그래픽 탭 안내 문구는 품질 한 줄만.

### 11/27 — 망원경 · 빌드 · main 반영
- **망원경 기믹을 새로 구현**: 접안경(링+십자)은 고정, 뒤의 2×2 별자리 지도를 마우스로 훑는다. 한 칸이 스코프 크기라 칸 하나를 맞추면 힌트 한 장이 꽉 찬다. (이전에 "넓히고 움직이는 버전"을 기억한다는 문의가 있었으나 모든 브랜치·stash·백업에 없었음.)
- ESCAPE 치트(`DebugEscapeTrigger`)를 개발 빌드 전용으로 막고 일반 빌드를 `MeetYouFinal`에 생성.
- `Develop`을 `origin/main`에 fast-forward로 반영(454커밋, 충돌 없음).

---

## 4. 시스템별 빠른 참조

| 시스템 | 핵심 파일 / 메뉴 | 알아둘 것 |
|---|---|---|
| 옵션 | `Assets/Scripts/KSM/Options/` (`PlayerOptions`, `OptionsManager`, `OptionsMenuController(.Designed)`) | 필드 추가는 안전(`FromJsonOverwrite`로 기본값 위에 덮음). `optionsVersion`으로 저장 형식 마이그레이션. |
| 게임 흐름 | `Assets/Scripts/KSM/GameFlow/` (`GameFlowSync`, `GameFlowUI`, `RoomSceneReloader`) | `IsSpawned` 가드와 "꺼질 때 정리" 경로를 같이 챙길 것. 메뉴 `Tools/KSM/GameFlow/Build All`. |
| 외곽선 | `Assets/Scripts/KSM/Outline/`, `Assets/Shaders/KSM/Outline*.shader` | 렌더링 레이어 5(값 32) 전용. 새 종류는 `OutlineAutoApply.Apply()`에 한 줄. |
| 최적화 | `GraphicsQuality`, `IndoorShadowDistance`, 메뉴 `Tools/KSM/Optimization/Occlusion - Set Flags And Bake` | 맵을 바꾸면 오클루전 재베이크. 베이크 결과는 바이너리라 한 명만 굽고 커밋. |
| 라이팅 | `Assets/Scripts/KSM/Lighting/`, 메뉴 `Tools/KSM/Lighting/*` | 건물 구조·창이 바뀌면 달빛(`Moonlight - Place On Windows`)과 베이크를 다시. 새 야외 오브젝트는 `Exterior - Apply Night Look`. |
| 감정표현 | `Assets/Scripts/KSM/Avatar/` (`EmoteHandView`, `EmoteWheelUI`), 메뉴 `Tools/KSM/EmoteHand/Build All` | `Assets/Animations/KSM/EmoteHand`는 Build All이 지움. 다른 폴더를 쓸 것. |
| 사운드 | `LcwSoundBank`(`Assets/Resources/KSM`), `LcwSoundDirector`, `Tools/KSM/Audio/*` | 상대 소리는 상대 컴퓨터가 낸다. |
| 개발자 모드 | `Assets/Scripts/KSM/DevMode/DevMode.cs` | D-E-V-E-L-O-P. 개발 빌드/에디터 전용. |
| 망원경 | `Assets/Scripts/LGH/Telescope.cs` | `panSpeed`(기본 1.4), 별 데이터 `quadrants`(uv 0..1)를 칸에 맞춰 자동 확대. |
| 네트워크 검사 | `Tools/Network/Validate Scene NetworkObjects` | 병합 직후와 빌드 전에 실행. |

---

## 5. 반복해서 밟은 함정 (먼저 의심할 것)

1. **호스트 혼자 테스트하면 멀쩡해 보인다.** 게스트 쪽 버그(`GetPlayerNetworkObject`, 맨몸 `NetworkObject`, 미등록 프리팹)는 두 번째 접속이 있어야 드러난다. 임시 게스트 봇 빌드(`-guestbot`, 127.0.0.1:7777)로 에디터 1개로도 재현할 수 있다.
2. **`simulate_key`/마우스 입력은 이 환경에서 Game 뷰 포커스 문제로 안 들어간다.** 실제 키 입력 경로는 대부분 메서드 직접 호출로 대신 확인했다 → "직접 플레이로 확인 필요" 항목이 많다.
3. **Play 중 필드 값 편집은 Stop하면 되돌아간다**(새 오브젝트 추가/삭제는 남는다). 값 수정은 Edit 모드에서.
4. **이 Unity는 `CreateInstance` ScriptableObject의 생성자·필드 초기값을 건너뛴다**(null 리스트, 0 값, 검은 화면).
5. **프리팹은 씬 오브젝트를 참조하지 못한다.** 저장 시 null로 날아간다.
6. **목록형 에셋은 병합 때 한쪽이 조용히 덮인다.** `DefaultNetworkPrefabs.asset`, `ItemDatabase_LGH.asset`.
7. **`PlayerInventory`는 KJH 쪽 클래스와 이름이 겹친다.** 새 코드에서는 `LGH.PlayerInventory`로 완전한 이름을 쓸 것.
8. **LGH의 `PistolLoader`가 매 프레임 `SpeedMultiplier`를 1로 되돌린다.** `IPlayerLock`만으로 이동이 안 멈추면 이걸 의심.
9. **KWJ 모델 임포트 회전**: 대부분 `(270,0,0)` 보정, 평평하게 눕는 모델(은잎사귀·조리법 책·놀이책)은 identity.
10. **Unity MCP `eval`은 메인 스레드 5초 제한.** 무거운 전수 비교는 타임아웃 후에도 에디터가 한동안 멈춘다.
11. 스크린샷 도구는 어두운 씬이나 캐시 때문에 같은 그림을 줄 수 있다. 밝은 테스트 환경에서 먼저 갱신되는지 확인.
12. `TitleCanvas/TitleRoot/ButtonPanel` 버튼 3개의 RectTransform이 diff에 0으로 찍히는 것은 정상(Layout Group이 구동).
13. `NetworkPlayer_LGH.prefab`이 줄바꿈 문자만 바뀐 채 "수정됨"으로 보일 수 있다. 내용 차이가 없으면 `git checkout`으로 되돌린다.

---

## 6. 치트 · 개발자 기능 (일반 빌드에서 빠지는 것)

- `DevMode`(D-E-V-E-L-O-P): `#if UNITY_EDITOR || DEVELOPMENT_BUILD`
- KJH `DevGimmickPanel`(F9 기믹 완료): 같은 조건
- `DebugEscapeTrigger`(E-S-C-A-P-E 탈출 성공): 11/27부터 같은 조건. 컴포넌트는 씬에 남아 있고 `Update`만 컴파일에서 빠진다.
- `GameFlowSync.ServerDevSkipToPlaying`: 같은 조건
- 일반 빌드 확인은 `Build Settings`의 `Development Build`가 꺼져 있는지로.

---

## 7. 아직 확인 못 한 것 / 남은 일

**직접 플레이로 확인해야 함**
- 두 컴퓨터 동시 접속 전반: 문 동기화, 별 상자, 감정표현·그림자·들기 표시, 대기방 레이아웃과 클릭, 게스트 끊김 후 씬 재로드.
- 실제 Relay 방 생성·참가(이 환경에서는 불가). 방 나가기 후 재생성.
- 실제 키 입력: 웅크리기/달리기, GIM-007 W/A/S/D, 감정표현 마우스 가운데 버튼, 망원경 마우스 이동 속도.
- 빌드(`MeetYouFinal`)에서의 외곽선·해상도 변경·품질 단계 모습, 저사양 PC(GTX 1650/RAM 8GB) 실측.
- 오디오 믹서 BGM/SFX 그룹은 아직 없음(옵션 슬라이더는 숨김 상태).

**의도적으로 안 한 것**
- 텍스처 예산(2번): 사용자가 허락하지 않음. 텍스처 VRAM 약 2.1GB가 저사양의 가장 큰 위험으로 남음.
- IL2CPP: 이 PC에 C++ 빌드 도구가 없어 불가. 가구·책 LOD: 효과 대비 비용이 커서 보류.
- 다락 접근 형태: 현재 `Door_Attic`·펜스 비활성화 상태라 GIM-007을 풀지 않아도 다락에 걸어서 들어갈 수 있다. 기획 확정 필요.
- 모델링이 필요한 목록(붉은 뿌리, 숙성기, 분수·러그, 카드 랙 등)은 `CLAUDE.md` 10/26 "모델링 필요 목록" 참고.

**LGH 쪽 확인 요청 사항(수정하지 않음)**
- `FinalDevice_Dial`의 CapsuleCollider가 별 상자를 감싸 조준을 막을 수 있음(10/23 기록). 이후 Develop에서 콜라이더를 제거했다는 커밋이 있으니 최신 상태를 확인.
- 망원경 `Telescope.cs`는 LGH 담당 파일이다. 11/27 수정 내용을 LGH님에게 알릴 것.

---

## 8. 자주 쓰는 명령

```bash
# 원격 최신 확인 후 Develop 갱신 (에디터에서 씬을 열어 둔 상태면 하지 말 것)
git fetch origin && git pull origin Develop

# main 반영 (main에 Develop에 없는 커밋이 없을 때, fast-forward)
git push origin Develop:main

# 충돌 마커 검사
grep -rn "^<<<<<<< " Assets ProjectSettings CLAUDE.md
```

Unity 메뉴: `Tools/Network/Validate Scene NetworkObjects`(병합 후), `Tools/KSM/GameFlow/Build All`, `Tools/KSM/Lighting/*`, `Tools/KSM/Optimization/*`, `Tools/KSM/Audio/*`, `Tools/KSM/EmoteHand/Build All`.

---

## 9. 같이 볼 문서

- 저장소 `CLAUDE.md`: 날짜별 상세 기록(검증 방법, 수치, 원인 분석).
- Notion "📋 팀 프로젝트 진행 기록": 최신 기획 결정.
- Artifact "릴레이 호스트 아키텍처": 네트워크 설계 근거.
- 각 기믹의 설계 명세는 KJH 폴더와 `GIM-00x_*.md` 명세서.
