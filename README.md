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

사족보행 로봇이 사람보다 먼저 보도를 걸으며 노면 상태를 살피는 프로젝트입니다.
두 단계로 발전했습니다.

| 버전 | 폴더 | 하는 일 |
|---|---|---|
| v1 지켜줄개 | [`jikyeojulgae/`](jikyeojulgae/) | 보도에 파손이 **있는지 없는지** 인식하고, 안심동행 앱(Flutter)으로 보여줍니다. |
| v2 StepMap | [`stepmap/`](stepmap/) | 파손을 찾은 뒤 **얼마나 위험한지** 단계로 평가하고, 위치·사진·시간과 함께 지도와 신고서로 정리합니다. |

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
