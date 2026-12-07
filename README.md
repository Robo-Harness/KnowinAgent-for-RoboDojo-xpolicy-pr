# KnowinAgent

XPolicyLab pull-request tree for **KnowinAgent**, an eval-only coding-agent entry for the RoboDojo Agent Track.

The repository mirrors the XPolicyLab layout. Everything the pull request adds is under [`policy/KnowinAgent/`](policy/KnowinAgent/README.md):

```text
policy/KnowinAgent/
├── README.md                      # policy README (install / data / train / eval)
├── __init__.py
├── install.sh
├── eval.sh
├── setup_eval_policy_server.sh
├── setup_eval_env_client.sh
├── deploy.yml                     # policy_name: KnowinAgent, protocol: ws
├── deploy.py                      # eval_one_episode(TASK_ENV, model_client)
├── model.py                       # policy-server stub (debug-mode joint holds)
├── download_checkpoint.sh         # pinned MoGe-3 / SAM3 weights
├── process_data.sh / train.sh     # eval-only stubs
├── test_config.json               # episode configuration
├── services/                      # local MoGe-3 and SAM3 services, model gateway, Codex image
├── runtime/                       # knowin_agent package and offline tests
└── docs/                          # architecture, perception services, reproduction, development log
```

## Use with XPolicyLab

```bash
cp -r policy/KnowinAgent /path/to/RoboDojo/XPolicyLab/policy/
cd /path/to/RoboDojo/XPolicyLab/policy/KnowinAgent
EVAL_ENV_TYPE=debug bash eval.sh RoboDojo stack_bowls none arx_x5 joint 0 0 0 <policy_env> <eval_env>
```

Installation, model assets, the full evaluation procedure and the model/API disclosure are in the [policy README](policy/KnowinAgent/README.md).

## Offline tests

```bash
cd policy/KnowinAgent/runtime
python -m pip install -e ".[dev,vision]"
pytest -q
```

## License

Apache License 2.0 (see `LICENSE`).
