# VRChat Avatar Optimizer

VRChat 아바타의 삼각형 수와 텍스처 메모리를 줄일 후보를 Unity Editor에서 비교하는 도구입니다. 결과를 검토하고 빌드 프로필을 저장하면 NDMF가 아바타를 빌드할 때 복제본에 교체 에셋을 적용합니다.

[설치 페이지](https://ddotjui.github.io/vrchat-avatar-optimizer-vpm/) · [릴리스](https://github.com/DDotJui/vrchat-avatar-optimizer-vpm/releases/tag/v0.2.0) · [GitHub Issues](https://github.com/DDotJui/vrchat-avatar-optimizer-vpm/issues)

## VCC로 설치

0.2.0의 검증 환경은 Windows, Unity 2022.3.22f1, Built-in Render Pipeline, VRChat SDK Avatars 3.10.6, NDMF 1.15.1입니다. 최적화한 빌드 프로필은 PC 아바타에 적용합니다.

1. **VRChat Creator Companion → Settings → Packages → Add Repository**를 엽니다. 아래 공개 목록 주소를 입력하고 저장소 추가를 확인합니다.

   ```text
   https://ddotjui.github.io/vrchat-avatar-optimizer-vpm/index.json
   ```

2. **Projects → Manage Project**에서 작업할 아바타 프로젝트를 선택하고 `VRChat Avatar Optimizer` 0.2.0을 설치합니다. 목록에서 패키지가 보이지 않으면 **Selected Repos**에서 `VRChat Avatar Optimizer`를 켭니다. [VCC 저장소 추가 가이드](https://vcc.docs.vrchat.com/guides/community-repositories/)
3. NDMF를 찾을 수 없으면 Nadena VPM 목록을 같은 방법으로 등록하고 설치를 다시 시도합니다. [Nadena VPM 목록](https://vpm.nadena.dev/vpm.json)

## 첫 최적화

1. Unity 씬에서 `VRCAvatarDescriptor`가 있는 아바타를 선택하고 **Tools → VRChat Avatar Optimizer → Avatar Optimization**을 엽니다. `Language / 언어`에서 화면 언어를 선택합니다.
2. **분석**으로 PC Rank와 보호 의존성을 확인합니다. 처음에는 **균형** 프리셋으로 시작하고, 얼굴이나 문양을 보호하려면 빌드에 유지되는 렌더러나 본을 **보호 영역**에 지정합니다.
3. **최적화 탐색·검증**을 실행합니다. 삼각형 및 텍스처 비용의 변화와 렌더·와이어프레임·UV0·오차 이미지를 확인합니다.
4. 결과가 적합하면 **검증·저장 및 빌드 적용**을 눌러 프로필을 저장하고 씬이나 프리팹을 저장합니다. 이후 `Validate Configured Build` 메뉴에서 적용 결과를 다시 검증할 수 있습니다.
5. 기본 빌드 설정으로 돌아가려면 **기본 빌드 복구**를 누르고 씬이나 프리팹을 저장합니다.

## 결과 해석과 문제 해결

- **검증을 통과한 후보가 없을 때**는 결과에 표시된 제외 이유를 확인합니다. 투명 재질, 애니메이션으로 바뀌는 재질, 검증하기 어려운 의존성은 별도 검토 대상이 될 수 있습니다.
- **저장 후 아바타나 빌드 설정을 바꿨을 때**는 새 입력으로 탐색·검증을 다시 실행하고 프로필을 저장합니다.
- **Rank와 타이밍**은 Unity Editor의 SDK 지표와 미리 보기 측정값입니다. 실제 VRChat 프레임 시간과 Quest·Android 결과는 별도 검증이 필요합니다.

## 문제 신고와 문의

이슈에는 Unity·VRChat SDK·NDMF·도구 버전, 사용한 프리셋, 재현 단계와 Console의 관련 오류를 적어 주세요. 결과 창에 판정이 표시되면 **보고서 복사**의 내용도 남겨 주세요. [GitHub Issues에 남기기](https://github.com/DDotJui/vrchat-avatar-optimizer-vpm/issues)

## 개발에 사용한 AI

이 Unity Editor 도구는 C#으로 작성했습니다. 개발 과정에서 OpenAI Codex를 사용해 코드 구현, 테스트 작성, 문서 작업의 도움을 받았습니다.

## 기능별 메뉴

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

## 라이선스

VRChat Avatar Optimizer는 MIT 라이선스로 배포됩니다. [MIT 라이선스](LICENSE)
