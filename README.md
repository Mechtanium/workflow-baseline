# Workflow baseline

The baseline run of a repo-to-PERD pipeline. The pipeline takes a GitHub repository, copies it into the owner's account, reworks it into a [PERD](https://perd.app) workflow with a browser page, and publishes it to PERD with the `perd` Python library. This run starts from the [PERD workflow starter](https://github.com/P-E-R-D/workflow), the simplest input, to test the copy, rework and publish steps before the pipeline meets real repositories.

## Operations

| Operation | Call mode | Result |
| --- | --- | --- |
| `add` | One request, one answer | The sum of two numbers |
| `total` | A stream in, one answer | The scaled sum of a stream of numbers |
| `count_up` | One request, a stream out | (index, value) pairs of an arithmetic sequence |
| `running_mean` | Streams both ways | (count, mean) pairs after the arrival of the individual values |

The page runs `add` and `count_up` and charts the sequence.

## Test locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install "perd-worker[page]" pytest
pytest
```

## Publish

```bash
export PERD_API_KEY=pak_...
python -m perd workflow publish --git https://github.com/Mechtanium/workflow-baseline --name "Workflow baseline"
```

## Licence

MIT, as the starter.
