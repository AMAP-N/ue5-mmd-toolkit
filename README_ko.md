![ue5-mmd-toolkit](docs/images/ue5-mmd-toolkit.png)

[![Unreal Engine](https://img.shields.io/badge/Unreal%20Engine-5.8%20%7C%205.9-0E1128?logo=unrealengine)](https://www.unrealengine.com/)
[![License](https://img.shields.io/github/license/AMAP-N/ue5-mmd-toolkit)](https://github.com/AMAP-N/ue5-mmd-toolkit/blob/main/LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)](#)

### 공식 웹사이트: [amap.hatoghx.com](https://amap.hatoghx.com)

[日本語](README_ja.md)  |  [English](README.md)  |  [中文](README_zh.md)  |  [한국어](README_ko.md)

## 개요
ue5-mmd-toolkit은 Unreal Engine 5에서 MMD 포맷의 PMX/VMD를 다루기 위한 플러그인입니다.

PMX 임포트 시 스켈레탈 메시, 스켈레톤, 애니메이션 블루프린트, 머티리얼 인스턴스 등을 생성합니다.
이 플러그인은 Unreal Engine에서 PMX를 더 고도화된 워크플로에 활용하기 위한 확장 도구이기도 합니다.
Unreal Engine은 MCP 지원, MetaHuman Mocap, DCC 툴에서의 에셋 이전 등을 통해 영상에서는 렌더러로, 게임에서는 그래픽에 강한 리얼타임 엔진으로 주목받고 있습니다. 이 두 방향으로 확장 가능한 기능을 갖추는 것을 목표로 합니다.

![ue5-mmd-toolkit](docs/images/thumbnail2.png)
model: Sour暄 / [rendered demo](https://youtu.be/5gckcH_7DNo)

> [!NOTE]
>- UE는 렌더러의 성격이 강하기 때문에 익스포트 기능의 구현 우선순위는 낮습니다.
>- 에셋의 고급 편집은 DCC 툴이 더 적합하므로, 이 플러그인만으로 모든 공정을 마치는 것은 상정하지 않습니다. (UE에서 필요한 공정에 대한 대응은 개요와 같습니다.)
>- 세미 리얼부터 포토 리얼까지의 머티리얼 대응이 중심입니다. (툰이나 셀 룩은 UE에서 렌더링하는 이점이 적기 때문입니다.)


## 동작 요건
### 시스템
- 런처 버전 Unreal Engine 5.8.x 또는 5.9.x
- Windows 11 64비트

다음 환경에서는 사용할 수 없습니다.

- UE ≤ 5.7
- GitHub에서 소스 빌드한 엔진, 스튜디오 자체 빌드 등 런처 버전 이외의 엔진

### 플러그인
- 필수 (엔진에 포함, 활성화 필요)
  - IK Rig
  - Control Rig
  - Compute Framework
  - Deformer Graph
- 선택
  - VRM4U (포함되어 있지 않으므로 별도로 설치하세요. VRM4U 머티리얼 타입을 사용할 경우 필요)


## 특징
※일반적인 PMX/VMD 임포트 방법: 주로 DCC 툴을 거친 FBX 변환을 가리킵니다.

| 항목 | ue5-mmd-toolkit | 일반적인 방법과의 차이・보충 |
|---|---|---|
| 정점 변형 | Deformer Graph를 통한 GPU SDEF/QDEF 블렌드로 유지・자동 복구 | UE 표준은 SDEF를 지원하지 않으므로, FBX 변환을 거치면 보통 SDEF 정보가 사라져 SDEF 정점이 있는 메시가 깨짐 |
| 본 제약 | 부여(부모-자식) 회전・이동, 축 제한, IK 체인을 전용 AnimGraph 노드 「PMX Bone Solver」로 베이크 없이 해결 | 대부분의 방법은 애니메이션을 베이크한 시점의 모습만 재현하며, 나중에 교체한 모션에는 제약이 따라오지 않음 |
| 모프 | 정점 V/본 B/재질 M/그룹 G 모프를 AnimGraph 노드 「PMX Morph」로 모프 커브로서 평가 (순환 참조 검출 포함) | 그룹 모프의 가중치 배분이나 본 모프의 가산은 개별 구현이 필요한 경우가 많음 |
| 리그 생성 | IK 릭과 손가락・표정 컨트롤이 포함된 컨트롤 릭을 원스텝으로 생성 | 보통은 스켈레톤만 얻을 수 있고, IK 릭/컨트롤 릭은 수동으로 구축해야 함 |
| 물리 연산 | 리지드 바디/조인트를 Bullet Physics로 해석하여 애니메이션 블루프린트의 RigidBody 노드에 직접 기록 (에디터에서 강체를 클릭해 선택하고 디버그 가능) | 머리카락/스커트 등 흔들리는 물리는 피직스 에셋 등을 수동으로 만들어야 하는 경우가 많음 |
| 카메라 | 시퀀서에 카메라 액터/트랙으로 가져오며, 카메라 컷 타입 지정 가능 | 카메라 모션을 다루는 임포터는 드묾. noname0310 님의 MmdCameraImporter를 이식・개량하여 초점 어긋남 등의 문제를 수정함 |

## 기능
### 구현 완료
- PMX 모델 임포트 (SkeletalMesh 생성, 머티리얼 타입, 흰색 텍스처 대체)
- PMX 본 제약 재현 (부여 회전・이동, 축 제한, IK 체인/링크) — AnimGraph 노드 「PMX Bone Solver」
- 물리(강체・조인트) 임포트 (Bullet Physics 변환, AnimBlueprint의 RigidBody 노드에 기록, 에디터에서 디버그 표시)
- PMX 모프 재현 (정점/본/재질/그룹 모프) — AnimGraph 노드 「PMX Morph」
- BDEF/SDEF/QDEF 임포트 및 정점 변형 계산
- IK 릭 생성 (풀바디 IK)
- 컨트롤 릭 생성 (FK 컨트롤, 표정 모프의 페이스 컨트롤 패널 등)
- VMD 모션 임포트 (프레임 레이트 선택 가능)
- VMD 카메라 임포트 (시퀀서에 카메라 액터/트랙 추가, 카메라 컷 타입 지정)
- 툴 창과 임포트 설정의 일본어・영어・중국어 간체 표시 (에디터 언어를 따름)

## 설치 및 사용 방법
1. Unreal Engine 5.8 또는 5.9 (Win64) 프로젝트를 준비합니다.
2. [Releases](https://github.com/AMAP-N/ue5-mmd-toolkit/releases)에서 사용하는 엔진에 맞는 패키지(UE 5.8: `UMT_5-8_<버전>.zip`, UE 5.9: `UMT_5-9_<버전>.zip`)를 다운로드하여 압축을 풉니다.
3. 「플러그인」 창에서 다음이 활성화되어 있는지 확인합니다: IK Rig / Control Rig / Compute Framework / Deformer Graph
4. (선택) VRM4U 머티리얼 타입을 사용하려면 VRM4U를 별도로 프로젝트의 `Plugins` 폴더에 설치합니다.
5. `Plugins/ue5-mmd-toolkit` 폴더를 프로젝트의 `Plugins` 폴더에 배치합니다.
> [!TIP]
> 최종 배치는 다음과 같은 구성을 상정합니다. (선택 항목 포함 시)
> ```text
> YourProject/                       (프로젝트 루트)
> ├─ YourProject.uproject
> └─ Plugins/
>   ├─ ue5-mmd-toolkit/            (이 플러그인)
>   │  └─ ue5-mmd-toolkit.uplugin  (Plugins 아래는 그대로 유지)
>   └─ VRM4U/                      (선택)
>      └─ VRM4U.uplugin            (Plugins 아래는 그대로 유지)
>```
6. 프로젝트를 실행합니다.
7. 콘텐츠 브라우저에 PMX/VMD를 드래그 앤 드롭하여 임포트합니다.
8. 필요에 따라 「ue5-mmd-toolkit」 메뉴에서 추가로 임포트합니다.
9. 카메라 VMD는 시퀀서의 VMD 아이콘을 클릭하여 임포트합니다.


> [!NOTE]
> MetaHuman Mocap과 PMX 2.1 테스트 기능은 이 플러그인에서 종료되었습니다. AMAP-Studio에서 제공하고 있습니다: https://amap.hatoghx.com/items/amap-studio

## 면책 사항
이 플러그인은 Epic Games, Unreal Engine, MikuMikuDance 및 기타 관련 기업・단체와 아무런 관계가 없습니다.
이 플러그인의 사용으로 인해 발생한 어떠한 손해(프로젝트・데이터 손상, 임포트한 모델이나 모션에 관한 권리상의 문제를 포함하되 이에 국한되지 않음)에 대해서도 작자는 일절 책임지지 않습니다.

임포트하는 PMX / VMD / 동영상 데이터의 저작권・이용 약관 확인과 준수는 이용자 본인의 책임으로 해 주십시오.
이 소프트웨어는 있는 그대로(AS IS) 제공되며, 명시적・묵시적을 불문하고 어떠한 보증도 하지 않습니다.


## 라이선스
MIT License

기타 라이선스에 대해서는 [THIRD_PARTY_NOTICES](LICENSES/THIRD_PARTY_NOTICES.md)를 확인해 주십시오.


## 지원・문의
질문이나 문제가 있는 경우 이 저장소에 Issue를 등록하거나 작자에게 직접 연락해 주십시오.

AMAP-N X [@Kapelz_](https://x.com/Kapelz_)
AMAP-N Discord [Kapelz](https://discord.gg/uUxUgzHRxs)
