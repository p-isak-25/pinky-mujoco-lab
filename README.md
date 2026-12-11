# Pinky MuJoCo 학습 노트

Pinky 로봇을 MuJoCo에서 움직여 보고, 센서와 카메라로 얻은 데이터를 객체 탐지와 시뮬레이션 제어에 연결하는 과정을 기록하는 개인 실습 저장소입니다.

## 실습 순서

1. `scripts/01.pinky_mujoco_tutorials.ipynb`에서 로봇과 장면을 불러오고 시뮬레이션을 살펴봅니다.
2. `scripts/pinky_with_lidar.py`로 LiDAR 데이터를 확인합니다. `scripts/record_mj.py`로 시뮬레이션 화면을 기록합니다.
3. `scripts/02.yolo_mujoco.ipynb`와 `scripts/03.split_dataset.ipynb`로 객체 탐지 데이터와 학습·검증용 분할을 살펴봅니다.
4. `scripts/04.trained_model_test.ipynb`와 `scripts/model_predict_mj.py`에서 학습된 모델의 탐지 결과를 확인합니다. 이 실습에는 모델 가중치가 필요합니다.
5. `scripts/llm_action_simulator.py`와 `llm/`에서 LLM의 응답이 시뮬레이션 동작으로 연결되는 흐름을 살펴봅니다.

## 기본 실습 실행

저장소 루트에서 다음 명령으로 기본 시뮬레이션을 시작합니다.

```powershell
python -m pip install mujoco numpy opencv-python PyOpenGL
python scripts/pinky_mujoco_tutorial.py
```

LiDAR 시각화 실습에는 `matplotlib`이 추가로 필요합니다. YOLO 학습과 추론 실습에는 별도로 준비한 데이터셋과 모델 가중치가 필요합니다. LLM 제어 실습에는 모델 가중치와 로컬 환경에 설정한 `OPENAI_API_KEY`가 필요합니다.

## 프로젝트 구성

| 경로 | 내용 |
| --- | --- |
| `assets/` | 로봇, 장면, 오브젝트와 텍스처 |
| `scripts/` | Python 실습과 Jupyter 노트북 |
| `utils/` | 렌더링, 센서, 카메라 기록과 객체 탐지 보조 코드 |
| `llm/` | LLM 실행 코드와 프롬프트 |

실습할 때는 사용한 장면과 설정, 관찰한 결과, 다음에 확인할 점을 노트북에 함께 기록합니다.
