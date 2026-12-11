<p align="center">
  <img src="assets/brand/logo.svg" width="120" alt="ai-robot-escort 로고">
</p>

<h1 align="center">ai-robot-escort</h1>

<p align="center"><b>인도 파손 탐지에서 위험도 평가까지</b></p>

<p align="center">
  <a href="https://github.com/yoonjae26/ai-robot-escort/actions/workflows/test.yml"><img src="https://github.com/yoonjae26/ai-robot-escort/actions/workflows/test.yml/badge.svg" alt="test"></a>
  <a href="https://github.com/yoonjae26/ai-robot-escort/releases"><img src="https://img.shields.io/github/v/release/yoonjae26/ai-robot-escort?sort=semver" alt="release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/yoonjae26/ai-robot-escort" alt="license"></a>
</p>

<p align="center">
  <img src="docs/images/dashboard.jpg" width="100%" alt="StepMap 대시보드: 지도 위 위험·주의 지점과 현장 사진, 측정값">
</p>

사족보행 로봇(Unitree Go2 EDU)이 사람보다 먼저 보도를 걸으며 파손 위치를 찾고, 얼마나 위험한지 평가해 지도와 신고서로 정리하는 프로젝트입니다.
두 단계로 발전했습니다.

| 버전 | 폴더 | 하는 일 |
|---|---|---|
| v1 지켜줄개 | [`jikyeojulgae/`](jikyeojulgae/) | 보도에 파손이 **있는지 없는지** 인식하고, 안심동행 앱(Flutter)으로 보여줍니다. |
| v2 StepMap | [`stepmap/`](stepmap/) | 파손을 찾은 뒤 **얼마나 위험한지** 단계로 평가하고, 위치·사진·시간과 함께 지도와 신고서로 정리합니다. |

## 주요 기능

- **AI 손상 분할**: 로봇 카메라 영상에서 파손·결손·이탈/분리 영역을 픽셀 단위로 찾습니다 (SegFormer-B1, Jetson TensorRT).
- **높이·경사 측정**: 깊이 카메라와 IMU로 단차(cm)와 경사(°)를 잽니다.
- **위험도 판정**: 단차 1 cm 이상 주의, 2 cm 이상 위험. 경사 1/12 이상 주의, 1/8 이상 위험.
- **위치와 근거**: 오도메트리와 GPS로 위치를 붙이고, 같은 지점을 반복 관측해 확정하며 현장 사진을 첨부합니다.
- **대시보드와 신고서**: 지도, 점검 이력, 지점별 근거를 웹에서 보고 신고서로 내보냅니다.

## 결과

<table>
  <tr>
    <td width="50%"><img src="docs/images/detection.jpg" alt="현장 영상 손상 탐지 결과"></td>
    <td width="50%"><img src="docs/images/robot_setup.png" alt="로봇 깊이 카메라 설치와 측정 구간"></td>
  </tr>
  <tr>
    <td align="center">현장 영상에서 찾은 손상 영역과 높이 차이</td>
    <td align="center">깊이 카메라 설치와 단차 측정 구간 (0.4–1.4 m)</td>
  </tr>
</table>

**현장 데이터로 추가 학습한 효과**: 공공 데이터만으로 학습한 모델보다 전체 손상 탐지율이 25.9%에서 34.0%로 올랐습니다 (파손 +18.4%p, 결손 +24.3%p).

<p align="center"><img src="docs/images/finetune.jpg" width="90%" alt="현장 데이터 적용 전후 손상 탐지 성능 비교"></p>

## 시스템 구조

<p align="center"><img src="docs/images/architecture.png" width="100%" alt="StepMap 시스템 구조: 센서, 로봇 탑재 처리, 위험도 판정, 대시보드"></p>

로봇(Jetson, ROS 2)에서 분할·측정·판정을 모두 처리하고, 결과만 LAN/Wi-Fi로 노트북 대시보드에 보냅니다.

## 빠르게 시작하기

### v2 StepMap (Python 3.10 이상)

```bash
cd stepmap
pip install -e ".[test]"
stepmap --help
pytest -q
```

Docker 이미지로도 실행할 수 있습니다.

```bash
docker run --rm ghcr.io/yoonjae26/stepmap:latest --help
```

자세한 실행 순서와 로봇 연동은 [stepmap/README.md](stepmap/README.md)를 보세요.

### v1 지켜줄개 (Flutter)

```bash
cd jikyeojulgae
flutter pub get
flutter run --dart-define=KAKAO_NATIVE_APP_KEY=네이티브앱키
```

지도 키는 저장소에 넣지 않고 실행할 때 전달합니다. 자세한 내용은 [jikyeojulgae/README.md](jikyeojulgae/README.md)를 보세요.

## 저장소 구성

```
ai-robot-escort/
├── jikyeojulgae/   v1: 파손 유무 인식, 안심동행 앱 (Flutter)
├── stepmap/        v2: 파손 위험도 평가, 지도·신고서 (Python CLI, 로봇 bridge)
├── assets/brand/   로고
├── docs/images/    README 그림
└── .github/        자동 테스트, Docker 이미지 배포
```

## Brand

<img src="assets/brand/logo.svg" width="64" alt="로고">

| 색 | 값 | 쓰임 |
|---|---|---|
| 딥 네이비 | `#0B2540` | 배경, 보도 블록 |
| 민트 | `#18CDB5` | 위치 핀, 주요 행동 |
| 레드 | `#FF3F58` | 파손, 경고 |

- 로고 원본: [assets/brand/logo.svg](assets/brand/logo.svg)
- 로고는 비율을 유지하고, 색을 바꾸거나 다른 요소를 겹치지 않습니다.

## 작성자

**홍윤재 (Hong Yoonjae)** · [@yoonjae26](https://github.com/yoonjae26)

## 라이선스

[MIT License](LICENSE) © 2026 홍윤재 (Hong Yoonjae)
