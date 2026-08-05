# Atari DQN (TensorFlow 2)

![Atari gameplay examples](assets/atlantis.gif)
![Atari gameplay examples](assets/boxing.gif)
![Atari gameplay examples](assets/breakout.gif)
![Atari gameplay examples](assets/pong.gif)

TensorFlow 2로 작성된 Atari 2600용 Deep Q-Network(DQN) 구현입니다.
원본 프로젝트를 바탕으로, 현재 사용 환경에서 다시 실행할 수 있도록 의존성을 정리하고 재생 과정에서 GIF 저장과 실시간 화면 표시 옵션을 추가했습니다.

> 원본: [jihoonerd/Human-level-control-through-deep-reinforcement-learning](https://github.com/jihoonerd/Human-level-control-through-deep-reinforcement-learning)
> 기반 논문: [Human-level control through deep reinforcement learning](https://www.nature.com/articles/nature14236)

## 변경 사항

- 실행에 필요한 패키지만 모은 `requirements_play.txt` 추가
- TensorFlow 2.4.4 및 Python 3.8 조합으로 실행 환경 명시
- `--show` 옵션으로 플레이 화면을 실시간 표시
- `--gif` 옵션으로 플레이 결과 GIF 경로 지정

## 환경

- Python 3.8
- Conda 또는 Miniconda
- CPU 실행 기준

이 프로젝트는 오래된 Gym Atari 환경(`gym==0.15.3`, `atari-py==0.2.6`)을 사용합니다. 최신 Python/Gym 조합에서는 호환되지 않을 수 있으므로 아래 버전을 권장합니다.

## 설치 (Conda)

```bash
git clone https://github.com/<YOUR_GITHUB_ID>/<REPOSITORY_NAME>.git
cd <REPOSITORY_NAME>

conda create -n atari-dqn python=3.8 -y
conda activate atari-dqn

pip install --upgrade pip
pip install -r requirements_play.txt
```

학습/재생에 필요 없는 Jupyter 관련 패키지까지 설치하려면 `requirements.txt`를 사용할 수 있습니다.

```bash
pip install -r requirements.txt
```

설치가 끝난 뒤 다음 명령으로 인자 목록이 출력되면 기본 실행 준비가 된 것입니다.

```bash
python main.py --help
```

## 실행

### Breakout 학습

```bash
python main.py --env BreakoutNoFrameskip-v4 --train
```

학습 로그와 가중치는 `log/` 아래에 저장됩니다. TensorBoard는 다음처럼 실행합니다.

```bash
tensorboard --logdir=./log
```

### 저장된 가중치로 플레이

`--play`에는 체크포인트 파일이 들어 있는 디렉터리를 지정합니다.

```bash
python main.py --env PongNoFrameskip-v4 --play ./log/<LOGDIR>/weights
```

### 화면 표시 및 GIF 저장

```bash
python main.py --env PongNoFrameskip-v4 --play ./log/<LOGDIR>/weights --show --gif pong-play.gif
```

- `--show`: OpenCV 창으로 플레이 화면을 보여줍니다. 창이 열린 상태에서 `q`를 누르면 중지합니다.
- `--gif`: 재생 결과 GIF의 저장 경로입니다. 기본값은 `test.gif`입니다.
- GUI가 없는 서버에서는 `--show` 없이 GIF 저장만 사용하세요.

### 로그/가중치 저장 주기 설정

```bash
python main.py --env BreakoutNoFrameskip-v4 --train --log_interval 100 --save_weight_interval 1000
```

## 프로젝트 구조

```text
main.py                 # CLI 진입점
dqn/agent/              # DQN 학습 및 재생 로직
dqn/networks/           # 신경망 정의
dqn/environment/        # Atari 환경 설정
dqn/utils/              # 프레임 처리, replay memory 등
requirements_play.txt   # 최소 실행 의존성
```

## 결과 예시

![Atlantis result](assets/atlantis_result.png)
![Boxing result](assets/boxing_result.png)
![Breakout result](assets/breakout_result.png)
![Pong result](assets/pong_result.png)

## 참고 문헌

```bibtex
@article{mnih2015humanlevel,
  title={Human-level control through deep reinforcement learning},
  author={Mnih, Volodymyr and others},
  journal={Nature},
  volume={518},
  number={7540},
  pages={529--533},
  year={2015},
  doi={10.1038/nature14236}
}
```

## License and attribution

이 저장소는 원본 프로젝트를 수정한 포크입니다. 원본 저작권 고지와 MIT License는 [LICENSE](LICENSE)에 유지되어 있으며, 재배포 시에도 해당 고지를 포함해야 합니다.
