# VRChat Avatar Optimizer

**아바타 루트에 Auto Optimizer를 추가하면 PC용 아바타를 빌드할 때마다 텍스처와 메시를 분석하고 최적화합니다.** 변경은 NDMF 빌드 복사본에만 적용합니다. 원본을 다시 빌드하려면 컴포넌트를 끄거나 제거하세요.

[설치 페이지](https://ddotjui.github.io/vrchat-avatar-optimizer-vpm/) · [베타 다운로드](https://github.com/DDotJui/vrchat-avatar-optimizer-vpm/releases/tag/v0.3.0-beta.1) · [안정판 다운로드](https://github.com/DDotJui/vrchat-avatar-optimizer-vpm/releases/tag/v0.2.0) · [문제 신고](https://github.com/DDotJui/vrchat-avatar-optimizer-vpm/issues)

| 설치할 버전 | 사용 방식 |
| --- | --- |
| **0.3.0-beta.1** | Auto Optimizer를 한 번 추가하면 매 빌드에 자동 적용됩니다. |
| **0.2.0** | 분석 창에서 결과를 비교한 후 빌드 프로필을 직접 저장합니다. |

## VCC에서 설치 또는 업데이트

이미 이 저장소를 등록했다면 **2단계**부터 진행하세요.

1. VRChat Creator Companion의 **Settings → Packages → Add Repository**에서 다음 주소를 등록합니다.

   ```text
   https://ddotjui.github.io/vrchat-avatar-optimizer-vpm/index.json
   ```

2. 자동 최적화 베타를 사용하려면 **Settings → Packages → Show Pre-Release Packages**를 켭니다.
3. **Projects → Manage Project**에서 **VRChat Avatar Optimizer**의 버전 목록을 열고 `0.3.0-beta.1`을 선택해 설치하거나 업데이트합니다. 안정판을 사용하려면 `0.2.0`을 선택하세요.

패키지가 보이지 않으면 **Selected Repos**에서 이 저장소가 켜져 있는지 확인하세요. NDMF를 찾을 수 없다면 [Nadena VPM 목록](https://vpm.nadena.dev/vpm.json)을 추가하세요. [VCC 저장소 등록 안내](https://vcc.docs.vrchat.com/guides/community-repositories/) · [베타 표시 안내](https://vcc.docs.vrchat.com/vpm/packages/#prerelease-packages)

## 자동 최적화 사용법

1. Unity Hierarchy에서 **VRC Avatar Descriptor**가 있는 아바타 루트를 선택합니다.
2. **Add Component → VRChat Avatar Optimizer → Auto Optimizer**를 추가합니다. Inspector에서 텍스처·메시·스킨 본 집계를 확인할 수 있습니다.
3. 평소처럼 VRChat SDK에서 PC용 빌드 또는 업로드를 진행합니다. 별도 분석 버튼을 누르거나 프로필을 저장할 필요가 없습니다.

> **0.2.0 사용자** · 이전 빌드 프로필이 연결돼 있다면 Inspector에서 **Profile → None**으로 비워 자동 모드로 전환하세요. 수동 프로필 방식을 계속 사용하려면 업데이트한 버전으로 프로필을 다시 검증하고 저장하세요.

**복구**하려면 Auto Optimizer를 끄거나 제거하고 다시 빌드합니다. 이미 업로드한 아바타는 다음 업로드 때 바뀝니다.

## 빌드에서 달라지는 점

- 아바타의 비활성 오브젝트와 애니메이션 참조를 포함해 다시 분석합니다. 텍스처 메모리 절감 후보부터 확인하고, 빌드 도중 추가된 재질도 조건에 따라 검사합니다.
- 메시 축소와 중복 메시 공유를 검증합니다. 사용하지 않는 렌더러·메시 필터, 스킨 본 연결과 다른 참조가 없는 말단 본을 정리합니다.
- 토글되는 의상, 휴머노이드 본, PhysBone, 제약과 앵커 등에서 참조하는 항목을 보호합니다. 사용 여부나 품질을 확인할 수 없으면 원래 상태를 유지합니다.

아바타에 따라 빌드 시간이 늘어날 수 있으며, 용량 감소나 성능 등급 상승이 보장되지는 않습니다. Play Mode에서는 자동 탐색을 생략합니다.

## 지원 및 검증 범위

Windows PC용 아바타를 대상으로 합니다. Unity 2022.3.22f1, Built-in Render Pipeline, VRChat SDK Avatars 3.10.6, NDMF 1.15.1에서 합성 아바타로 빌드와 복구를 검사했습니다. AAO 1.9.25가 설치된 환경도 검사했습니다. AAO는 필수 의존성이 아닙니다.

베타에서는 실제 업로드 전에 SDK **Build & Test**로 표정, 의상 전환, 물리 동작을 확인하세요. 모든 아바타의 인게임 동작이나 Android·Quest 빌드는 검증하지 않았습니다.

<details>
<summary>수동 프로필과 세부 분석 메뉴</summary>

기존 프로필 방식은 **Tools → VRChat Avatar Optimizer → Avatar Optimization**에서 분석과 미리 보기를 진행하고 검증한 프로필을 저장해 사용합니다. 자동 모드와 달리 프로필 저장 시에는 씬이나 프리팹의 설정이 바뀔 수 있습니다.

설치 후 Unity 씬에서 아바타 루트를 선택하고 `Tools > VRChat Avatar Optimizer > Validate Preview Build`를 실행하면 NDMF 미리 보기와 메시 참조 변경 기록을 Console에서 확인할 수 있다.

`Tools > VRChat Avatar Optimizer > Analyze Performance`에서 아바타와 PC·Mobile, 목표 등급을 선택한다. 현재 씬의 SDK 등급·측정값, 목표 한도와 초과량을 확인할 수 있다.

`Tools > VRChat Avatar Optimizer > Analyze Dependencies`에서 아바타를 선택하고 스캔한다. References에서 에셋·컴포넌트와 사용 위치를, Protected에서 보호가 필요한 항목과 이유를 확인할 수 있다.

`Tools > VRChat Avatar Optimizer > Validate Quality`에서 원본과 후보를 선택한다. 표정·관절 상태를 검증하려면 각 클립과 시점을, 얼굴·문양을 보호하려면 원본 아바타의 기준 Transform과 반경을 지정한다. Compare를 실행하면 시점별 수치와 기준을 넘은 이유가 표시된다. Quality limits에서 검증 한도를 조정한다.

`Tools > VRChat Avatar Optimizer > Analyze Texture Compression`에서 아바타와 필요한 경우 얼굴·문양의 기준 Transform을 선택한다. Compare compression candidates를 실행하면 텍스처별 참조 수, 압축 전후 포맷·크기·mip 메모리 추정치와 렌더 판정이 표시된다. 결과와 임시 압축본은 Editor 미리 보기에서만 사용한다.

`Tools > VRChat Avatar Optimizer > Analyze Static Meshes`에서 아바타와 목표 삼각형 비율을 선택한다. Compare simplified meshes에서 후보의 삼각형·정점 수, 메시 버퍼 절감량, 표면 오차와 렌더 판정을 확인할 수 있다. 보호 조건에 따라 실제 비율은 목표보다 높을 수 있다.

`Tools > VRChat Avatar Optimizer > Analyze Skinned Meshes`에서 아바타와 목표 삼각형 비율을 선택한다. 머리와 양손은 Humanoid 매핑으로 보호한다. 매핑이 완전하지 않으면 Head anchor, Left hand anchor, Right hand anchor를 지정한다. 필요한 경우 Generic 포즈 클립과 시점을 추가한다. Compare skinned mesh candidates에서 포즈별 베이크·렌더 판정과 삼각형 절감량을 확인할 수 있다.

선택 패키지 AAO 1.9.25를 설치한 경우 `Tools > VRChat Avatar Optimizer > Analyze Avatar Structure`에서 기본 Trace and Optimize 후보와 기준 빌드를 비교할 수 있다. 구조 지표, 보호된 의존성과 렌더 판정을 표시한다. 기존 AAO 컴포넌트가 있는 아바타에서는 추가 후보 생성을 건너뛴다.

`Tools > VRChat Avatar Optimizer > Analyze Hidden Faces`에서 아바타와 줄일 메시, 닫힌 불투명 덮개를 선택한다. 필요한 경우 포즈 클립과 시점을 추가한다. Compare hidden face candidate를 실행하면 포함이 확인된 삼각형 수와 유지하거나 검토해야 하는 이유를 확인할 수 있다.

`Tools > VRChat Avatar Optimizer > Analyze UV Repacking`에서 아바타와 단일 알베도 재질을 쓰는 렌더러를 선택한다. 필요한 경우 보호할 문양의 기준점과 Generic 포즈를 지정한다. Compare repacked UVs에서 기존 섬별 UV 면적, 화면 점유율, 텍셀 밀도와 아틀라스 메모리 추정치 및 검증 결과를 확인할 수 있다.

`Tools > VRChat Avatar Optimizer > Analyze Material Rebaking`에서 같은 해상도와 mip 수의 텍스처가 할당된 렌더러를 선택한다. Standard에서는 Base·Normal·Metallic/Smoothness·AO·Emission을, 기본 불투명 lilToon 2.4.1에서는 Base·Normal·UV0 Emission을 비교할 수 있다. 결과에서 새 아틀라스를 공유하는 슬롯과 전체 mip 메모리 추정치를 확인한다.

`Tools > VRChat Avatar Optimizer > Analyze Decal Extraction`에서 아바타와 기본 불투명 lilToon 2.4.1 렌더러를 선택한다. `Compare decal and UV candidates`는 균일한 배경 위의 작은 글자·로고·문양을 찾아 UV 빈 타일, 별도 데칼 아틀라스, 문양 부분의 고밀도 UV 유지 후보를 비교한다. 각 후보의 전체 mip 메모리와 기본·데칼 샘플 수 추정치, 픽셀·렌더 검사 결과를 확인할 수 있다. 후보는 임시 미리 보기에서 검사한다.

`Tools > VRChat Avatar Optimizer > Analyze Surface Transfer`에서 아바타와 원본 렌더러를 선택한다. `Normal and AO bake`에는 원본과 같은 로컬 좌표의 저해상도 메시 에셋, 케이지 오프셋, AO 레이 길이를 지정한다. `Planar decoration`에는 같은 부모 아래의 장식과 직사각형 받침면, 허용 깊이를 지정한다. 필요하면 Generic 포즈와 시점을 추가한다. `Compare with original`에서 실루엣·깊이·표면 노멀 차이와 삼각형·버퍼·전체 mip 메모리·텍스처 샘플 수 추정치를 확인한다.

### 통합 창의 고급 기능

UV·재질 후보를 검사할 렌더러를 지정할 수 있습니다. Generic 스킨 메시에는 머리와 양손의 기준점을 지정합니다. 필요한 경우 Generic 포즈와 시점을 추가합니다.

검증된 결과에서 삼각형·메시 버퍼·전체 mip 텍스처 비용과 제외 이유를 확인한다. 렌더·와이어프레임·오차 보기는 기준과 후보 빌드의 같은 카메라와 포즈를 사용한다. UV0 보기는 한 렌더러의 단위 타일에 있는 삼각형을 최대 40,000개까지 그린다. `보고서 복사`는 측정값과 후보 판정을 클립보드에 복사한다.

Target Rank에서는 VRChat PC 목표의 항목별 예산과 적용 후 남은 병목을 확인한다. Unity 미리 보기의 CPU 카메라 시간, GPU 불투명 패스 시간, GPU 렌더·읽기 완료 시간도 표시한다. 기존 `Analyze Combined Optimization`과 `Optimize for Target Rank` 메뉴에서도 같은 창을 열 수 있다.

</details>

## 문제 신고와 라이선스

[GitHub Issues](https://github.com/DDotJui/vrchat-avatar-optimizer-vpm/issues)에 Unity, SDK, NDMF, 패키지 버전과 재현 순서, 관련 오류만 남겨 주세요. 개인정보, 로컬 경로, 유료 에셋과 아바타 원본은 공유하지 마세요.

[MIT 라이선스](LICENSE)로 배포합니다. 제3자 라이선스는 패키지의 `THIRD_PARTY_NOTICES.md`를 확인하세요. 개발 과정에서 OpenAI Codex를 코드 구현, 테스트 작성, 문서 작업에 사용했습니다.
