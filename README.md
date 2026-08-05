# Atari DQN (TensorFlow 2)

![Atari gameplay examples](assets/atlantis.gif)
![Atari gameplay examples](assets/boxing.gif)
![Atari gameplay examples](assets/breakout.gif)
![Atari gameplay examples](assets/pong.gif)

An Atari 2600 implementation of Deep Q-Network (DQN) with TensorFlow 2.
This repository is based on the original project and updates its runtime setup for a modern local environment. It also adds GIF export and optional live rendering during evaluation.

> Original project: [jihoonerd/Human-level-control-through-deep-reinforcement-learning](https://github.com/jihoonerd/Human-level-control-through-deep-reinforcement-learning)
> Reference paper: [Human-level control through deep reinforcement learning](https://www.nature.com/articles/nature14236)

## Changes in This Fork

- Adds `requirements_play.txt`, containing only runtime dependencies.
- Documents a tested Python 3.8 and TensorFlow 2.4.4 setup.
- Adds `--show` to render gameplay in an OpenCV window.
- Adds `--gif` to select the output path for the gameplay GIF.

## Environment

- Python 3.8
- Conda or Miniconda
- CPU execution is supported; TensorFlow will use a compatible GPU when available.

This project relies on the legacy Gym Atari stack (`gym==0.15.3` and `atari-py==0.2.6`). Newer Python or Gym versions may not be compatible, so the versions below are recommended.

## Installation with Conda

```bash
git clone https://github.com/<YOUR_GITHUB_ID>/<REPOSITORY_NAME>.git
cd <REPOSITORY_NAME>

conda create -n atari-dqn python=3.8 -y
conda activate atari-dqn

pip install --upgrade pip
pip install -r requirements_play.txt
```

To install the broader set of packages, including Jupyter-related dependencies, use `requirements.txt` instead:

```bash
pip install -r requirements.txt
```

Verify the installation by checking the command-line options:

```bash
python main.py --help
```

## Usage

### Train Breakout

```bash
python main.py --env BreakoutNoFrameskip-v4 --train
```

Training logs and checkpoints are written under `log/`. Launch TensorBoard with:

```bash
tensorboard --logdir=./log
```

### Play with saved Breakout weights

Pass the checkpoint `weights/` directory to `--play`. The checkpoint and `--env` must refer to the same game. For example, loading Breakout weights in Pong fails because their action-space sizes differ.

```bash
python main.py --env BreakoutNoFrameskip-v4 --play ./log/<LOGDIR>/weights/
```

### Render gameplay and save a GIF

```bash
python main.py --env BreakoutNoFrameskip-v4 --play ./log/<LOGDIR>/weights/ --show --gif breakout-play.gif
```

- `--show`: displays an OpenCV gameplay window. Press `q` in the window to stop playback.
- `--gif`: specifies the output GIF path; its default is `test.gif`.
- On a headless server, omit `--show` and save only the GIF.
- The GIF is written after playback finishes. Interrupting the process with `Ctrl+C` may prevent it from being saved.

### Configure logging and checkpoint intervals

```bash
python main.py --env BreakoutNoFrameskip-v4 --train --log_interval 100 --save_weight_interval 1000
```

## Project Structure

```text
main.py                 # CLI entry point
dqn/agent/              # DQN training and evaluation logic
dqn/networks/           # Neural-network definition
dqn/environment/        # Atari environment setup
dqn/utils/              # Frame processing and replay memory
requirements_play.txt   # Minimal runtime dependencies
```

## Example Results

![Atlantis result](assets/atlantis_result.png)
![Boxing result](assets/boxing_result.png)
![Breakout result](assets/breakout_result.png)
![Pong result](assets/pong_result.png)

## Citation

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

## License and Attribution

This is a modified fork of the original project. The original copyright notice and MIT License are retained in [LICENSE](LICENSE) and must be included in redistributions.
