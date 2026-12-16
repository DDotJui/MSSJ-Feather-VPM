# MSSJ-Feather

**Windows PC용 VRChat 아바타 최적화 도구** · EFiNA

아바타에 **Auto Optimizer** 하나만 추가하세요. VRChat SDK로 빌드할 때마다 MSSJ-Feather가 텍스처와 메시를 분석하고, 검증을 통과한 변경만 빌드 복사본에 적용합니다. 원본 아바타와 에셋은 그대로 남습니다.

[**VCC로 설치하기**](https://ddotjui.github.io/MSSJ-Feather-VPM/) · [릴리스 1.0.1](https://github.com/DDotJui/MSSJ-Feather-VPM/releases/tag/v1.0.1) · [문제 신고](https://github.com/DDotJui/MSSJ-Feather-VPM/issues)

## VCC로 설치하기

1. [설치 페이지](https://ddotjui.github.io/MSSJ-Feather-VPM/)에서 **VCC에 저장소 추가**를 누르고 VRChat Creator Companion에서 확인하세요. 직접 등록하려면 **Settings → Packages → Add Repository**에 아래 주소를 입력하세요.

   ```text
   https://ddotjui.github.io/MSSJ-Feather-VPM/index.json
   ```

2. **Projects**에서 아바타 프로젝트의 **Manage Project**를 여세요.
3. **MSSJ-Feather**를 검색하고 **1.0.1**을 설치하세요.

패키지가 보이지 않으면 **Selected Repos**에서 **MSSJ-Feather**가 선택되어 있는지 확인하세요. NDMF를 찾을 수 없다면 [Nadena VPM 목록](https://vpm.nadena.dev/vpm.json)을 등록하세요.

### SDK와 NDMF 호환성

MSSJ-Feather 1.0.1은 VRChat SDK Avatars 3.10.6 이상 3.11.0 미만과 NDMF 1.15.1 이상 1.16.0 미만의 정식 버전을 지원합니다. SDK Base와 Avatars는 같은 버전을 사용하세요.

**패키지 버전 충돌이 표시된다면** 변경을 취소하고 저장소 목록을 새로 고친 뒤 MSSJ-Feather를 먼저 **1.0.1**로 업데이트하세요. 그다음 SDK와 NDMF 업데이트를 다시 선택하세요.

## 빌드할 때 자동으로 최적화하기

1. Unity의 Hierarchy에서 **VRC Avatar Descriptor**가 있는 아바타 루트를 선택하세요.
2. **Add Component → MSSJ-Feather → Auto Optimizer**를 추가하세요.
3. VRChat SDK에서 Windows PC용으로 빌드하세요. 업로드 전에는 **Build & Test**로 표정, 의상 토글과 물리 동작을 확인하세요.

중복 텍스처를 공유하고 단색 맵의 해상도를 줄입니다. 사용하지 않는 lilToon 레이어를 확인하고 애니메이션과 물리 동작에 필요한 참조를 검사해 불필요한 렌더러와 스킨 본을 정리합니다. 절감량은 아바타마다 다릅니다.

**원본 상태로 빌드하려면** Auto Optimizer를 끄거나 제거하고 다시 빌드하세요. 이미 업로드한 아바타에는 다시 업로드해야 반영됩니다.

## 메모리 비교와 프리팹 저장

아바타를 선택하고 **Tools → MSSJ-Feather → Avatar Optimizer**를 여세요. 컴포넌트를 추가하기 전에도 이 창에서 결과를 미리 볼 수 있습니다.

| 작업 | 사용 방법 |
| --- | --- |
| 전후 비교 | **최적화 미리보기**를 누르고 텍스처·메시별 원본, 최적화 후, 절감량을 확인하세요. **전체**와 **활성만**을 전환하거나 **변경만 보기**로 좁힐 수 있습니다. |
| 해상도 선택 | **에셋 상세 → 텍스처**에서 중요도에 마우스를 올려 사용처와 근거를 확인하세요. **축소 추천** 또는 드롭다운에서 자동, 원본 유지, 축소 크기를 선택하세요. |
| 프리팹 생성 | **최적화 프리팹 저장**을 누르면 프로젝트의 `Assets` 폴더 안에 새 프리팹을 저장하고 Hierarchy에 인스턴스를 추가합니다. |

수동으로 지정한 해상도는 현재 Unity 세션에서 해당 아바타의 미리보기와 새 프리팹에만 적용됩니다. 원본 텍스처의 임포트 설정과 자동 업로드 동작은 유지됩니다. 새 프리팹에는 원본의 Blueprint ID와 Auto Optimizer 컴포넌트가 포함되지 않습니다.

## 최적화 결과 로그

**Tools → MSSJ-Feather → Optimization Metrics**에서 표시 여부를 바꿀 수 있습니다. 기본값은 켜짐입니다. SDK·NDMF 빌드 또는 프리팹 저장이 성공하면 결과 창과 Unity Console에서 메모리, 삼각형, 본, PhysBone, Constraint 등 17개 지표를 비교할 수 있습니다. 표시를 꺼도 최적화와 메모리 비교는 계속 동작합니다.

SDK 결과는 번들 빌드 성공 시 표시됩니다. 실제 업로드 완료 여부는 SDK에서 확인하세요. 비교에는 다른 빌드 플러그인의 변경도 포함됩니다. 메모리는 추정치이며 SDK 통계, 인게임 측정값과 차이가 있을 수 있습니다.

## Gesture Manager에서 확인하기

1. 아바타에 **Auto Optimizer**를 추가하고 씬의 **Gesture Manager**를 활성화하세요.
2. **Tools → NDM Framework → Apply on Play**와 **Tools → MSSJ-Feather → Optimization Metrics**를 켜세요.
3. 재생 모드에 들어가서 Gesture Manager로 아바타를 제어하세요. 연결된 아바타의 결과가 한 번 표시됩니다. 재생을 종료하면 편집하던 원본으로 돌아옵니다.

NDMF는 아바타를 연결하기 전에 빌드합니다. 활성 Auto Optimizer가 붙은 아바타가 여러 개면 모두 최적화하므로 재생 진입이 느려질 수 있습니다. 로그는 실제로 제어하는 대상에만 표시됩니다. Gesture Manager는 선택 사항이며 설치하지 않아도 SDK 빌드와 프리팹 저장을 사용할 수 있습니다.

## 검증 환경과 라이선스

Windows PC와 Unity 2022.3.22f1에서 합성 아바타로 검사했습니다. SDK Avatars·Base 3.10.6과 NDMF 1.15.1, SDK 3.10.7과 NDMF 1.15.3을 각각 확인했습니다. 실제 업로드와 인게임 동작은 검증하지 않았습니다.

[문제 신고](https://github.com/DDotJui/MSSJ-Feather-VPM/issues) 시 Unity, SDK, NDMF, 패키지 버전과 재현 순서, 관련 오류를 적어 주세요. 개인정보, 로컬 경로, 유료 에셋과 아바타 원본은 제외해 주세요.

[MIT 라이선스](LICENSE)로 배포합니다. 제3자 라이선스는 패키지의 `THIRD_PARTY_NOTICES.md`를 확인하세요. 코드 구현, 테스트 작성과 문서 작업에 OpenAI Codex를 사용했습니다.
