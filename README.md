# MS Feather

**EFiNA**가 만든 VRChat 아바타 최적화 도구입니다. 이전 이름은 **VRChat Avatar Optimizer**입니다. 기존 사용자는 VCC 저장소와 아바타의 컴포넌트를 그대로 두고 업데이트하면 됩니다.

Windows PC용 VRChat 아바타에 **Auto Optimizer**를 추가하면 SDK 빌드마다 텍스처와 메시를 분석해 NDMF 빌드 복사본을 최적화합니다. Unity에서 결과를 미리 비교하고 별도 프리팹으로 저장할 수도 있습니다.

[설치 페이지](https://ddotjui.github.io/vrchat-avatar-optimizer-vpm/) · [0.3.0-beta.9 변경 사항 및 다운로드](https://github.com/DDotJui/vrchat-avatar-optimizer-vpm/releases/tag/v0.3.0-beta.9) · [문제 신고](https://github.com/DDotJui/vrchat-avatar-optimizer-vpm/issues)

## VCC 설치 및 업데이트

1. **VRChat Creator Companion → Settings → Packages → Add Repository**에서 아래 주소를 등록하세요. 이미 등록했다면 2단계로 넘어가세요.

   ```text
   https://ddotjui.github.io/vrchat-avatar-optimizer-vpm/index.json
   ```

2. **Settings → Packages → Show Pre-Release Packages**를 켜세요.
3. **Projects → Manage Project**에서 **MS Feather**의 버전 목록을 열고 `0.3.0-beta.9` 버전을 설치하세요. 기존 사용자는 설치된 VRChat Avatar Optimizer의 버전 목록에서도 같은 버전을 선택할 수 있습니다.

패키지가 보이지 않으면 **Selected Repos**에서 이 저장소를 선택하세요. NDMF를 찾을 수 없다면 [Nadena VPM 목록](https://vpm.nadena.dev/vpm.json)을 추가하세요. 이전 공개 베타인 `0.3.0-beta.7`과 `0.3.0-beta.1`도 목록에 남아 있습니다.

## 빌드할 때 자동으로 최적화하기

1. Unity의 Hierarchy에서 **VRC Avatar Descriptor**가 있는 아바타 루트를 선택하세요.
2. **Add Component → MS Feather → Auto Optimizer**를 추가하세요.
3. 평소처럼 VRChat SDK에서 PC용으로 빌드하세요. 업로드 전에 **Build & Test**에서 표정, 의상 토글과 물리 동작을 확인하세요.

중복 텍스처와 단색 맵, 사용하지 않는 lilToon 레이어를 검사하고 애니메이션과 물리 참조를 고려해 불필요한 렌더러와 스킨 본을 정리합니다. 검증을 통과한 변경만 적용하므로 아바타에 따라 절감량이 다릅니다.

원본 상태로 빌드하려면 컴포넌트를 끄거나 제거하세요. 이미 업로드한 아바타에는 다시 업로드해야 반영됩니다. 이전 형식의 프로필이 연결돼 있으면 원본 프로필을 보존하고 자체 최적화로 다시 분석합니다. AAO를 자동으로 추가하거나 실행하지 않습니다. 직접 설정한 다른 NDMF 플러그인은 독립적으로 실행될 수 있습니다.

이전에 직접 저장한 프로필에서 빌드 환경이 바뀌었다는 오류가 발생하면 Inspector에서 **Profile → None**으로 전환하세요. 원본 프로필 파일을 유지한 채 다음 빌드에서 자동으로 다시 분석합니다.

## Gesture Manager에서 확인하기

1. 아바타에 **Auto Optimizer**를 추가하고 씬의 **Gesture Manager**를 활성화하세요.
2. **Tools → NDM Framework → Apply on Play**와 **Tools → MS Feather → Optimization Metrics**를 켜세요.
3. 재생 모드에 들어가서 Gesture Manager로 아바타를 제어하세요. 연결된 아바타의 결과가 한 번 표시됩니다. 재생을 종료하면 편집하던 원본으로 돌아옵니다.

NDMF는 아바타를 연결하기 전에 빌드합니다. 활성 Auto Optimizer가 붙은 아바타가 여러 개면 모두 최적화하므로 재생 진입이 느려질 수 있습니다. 로그는 실제로 제어하는 대상에만 표시됩니다. Gesture Manager는 선택 사항이며 설치하지 않아도 SDK 빌드와 프리팹 저장을 사용할 수 있습니다.

## 메모리 비교와 프리팹 저장

아바타를 선택하고 **Tools → MS Feather → Avatar Optimizer**를 여세요. 이 창은 컴포넌트를 추가하지 않아도 사용할 수 있습니다.

| 작업 | 사용 방법 |
| --- | --- |
| 전후 비교 | **최적화 미리보기**를 누르고 텍스처·메시별 원본, 최적화 후, 절감량을 확인하세요. **전체**와 **활성만**을 전환하거나 **변경만 보기**로 좁힐 수 있습니다. |
| 해상도 선택 | **에셋 상세 → 텍스처**에서 중요도에 마우스를 올려 사용처와 근거를 확인하세요. **축소 추천** 또는 드롭다운에서 자동, 원본 유지, 축소 크기를 선택하세요. |
| 프리팹 생성 | **최적화 프리팹 저장**을 누르면 `Assets/VRCAvatarOptimizer` 아래에 새 프리팹이 저장되고 Hierarchy에 인스턴스가 추가됩니다. |

수동으로 지정한 해상도는 현재 Unity 세션에서 해당 아바타의 미리보기와 새 프리팹에만 적용됩니다. 원본 텍스처의 임포트 설정과 자동 업로드 동작은 유지됩니다. 새 프리팹에는 원본의 Blueprint ID와 Auto Optimizer 컴포넌트가 포함되지 않습니다.

## 최적화 결과 로그

**Tools → MS Feather → Optimization Metrics**에서 표시 여부를 바꿀 수 있습니다. 기본값은 켜짐입니다. SDK·NDMF 빌드 또는 프리팹 저장이 성공하면 결과 창과 Unity Console에서 메모리, 삼각형, 본, PhysBone, Constraint 등 17개 지표를 비교할 수 있습니다. 표시를 꺼도 최적화와 메모리 비교는 계속 동작합니다.

SDK 결과는 번들 빌드 성공 시 표시됩니다. 실제 업로드 완료 여부는 SDK에서 확인하세요. 비교에는 다른 빌드 플러그인의 변경도 포함됩니다. 메모리는 추정치이며 SDK 통계, 인게임 측정값과 차이가 있을 수 있습니다.

## 검증 환경과 라이선스

Windows PC, Unity 2022.3.22f1, VRChat SDK Avatars 3.10.6, NDMF 1.15.1, Gesture Manager 3.9.9 환경에서 합성 아바타로 검사했습니다. 실제 업로드와 인게임 동작은 검증하지 않았습니다.

[문제 신고](https://github.com/DDotJui/vrchat-avatar-optimizer-vpm/issues) 시 Unity, SDK, NDMF, 패키지 버전과 재현 순서, 관련 오류를 적어 주세요. 개인정보, 로컬 경로, 유료 에셋과 아바타 원본은 제외해 주세요.

[MIT 라이선스](LICENSE)로 배포합니다. 제3자 라이선스는 패키지의 `THIRD_PARTY_NOTICES.md`를 확인하세요. 코드 구현, 테스트 작성과 문서 작업에 OpenAI Codex를 사용했습니다.
