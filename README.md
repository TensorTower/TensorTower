![TensorTower: AI on our own hardware, with measured numbers](header.png)

*[Deutsche Fassung](https://github.com/TensorTower/TensorTower/blob/main/README.de.md)*

TensorTower is an AI consultancy in Austria for companies, law firms and municipalities. We build, measure and run AI on our own hardware. What works for us and can help others is published here.

## Published

| Project | What it does | Measured |
|---|---|---|
| [**vllm-shared-ram-cache**](https://github.com/TensorTower/vllm-shared-ram-cache) | Several vLLM instances share prompts they have already read, even after a restart | A 128,000-token prompt comes back at 93,500 tokens/s instead of 3,140 tokens/s |

The project page explains how we measured and where the gain is small.

## What we work on

- **[AI servers](https://tensortower.at/en/karl/):** Our server Karl runs on four second-hand mining cards that we modified under the microscope, now with 80 GB each.
- **[AI for 3D CAD](https://tensortower.at/en/cad/):** A language model writes FreeCAD code, a sandbox builds the part, and a checker measures it against the request.
- **[More projects](https://tensortower.at/en/projects/):** Short case studies with problem, approach, result and status.

## How we work

We develop with coding agents. Architecture, tests, measurements and sign-off are ours. Our numbers come with the method behind them, including the ones that turned out small.

## Contact

Questions about a project: open an issue in its repository. Everything else: [tensortower.at](https://tensortower.at/en/)
