# demo-ideas-config

What runs on TEST, UAT and PROD for `ideas`, owned by `team-b`. Argo CD pulls it from `main`.

| File | Who changes it |
|---|---|
| `envs/<env>/image.yaml` | The pipeline, through a pull request |
| `base/values.yaml`, `envs/<env>/values.yaml` | The team: number of pods, memory, settings |
| `chart/` | Nobody here. It is a copy of the platform standard and the check compares it |
