# rl-core

A learning portfolio that implements influential RL papers (DQN, Rainbow, PPO, RND, NGU) for clarity over exact replication, with a write-up per paper. Public repo.

## Run
- Set up: `uv sync --group dev` (add `--group atari` for Atari; needs compatible ALE ROMs)
- Test: `uv run pytest`
- Lint and types: `uv run ruff check . && uv run ruff format --check . && uv run ty check`
- Reproduction: `uv run python -m rl_core.reproductions preflight dqn-2015`, then `... run dqn-2015 --agent-steps <n> --environment <env> --seed <n>`

## Layout
- `rl_core/`: tested implementations and utilities; `tests/`
- `papers/<paper>/`: one folder per paper with its README and blog write-up
- `docs/`: `methodology.md` (how reproductions are judged), `APPROACH.md`, `research-roadmap.md`, `paper-writeup-template.md`
- `runs/`: git-ignored experiment artifacts

## Rules
- A reproduction tests one specific, measurable claim from a paper. A `mechanism_replication` at smaller scale is never reported as reproducing the full system.
- Report two tracks where relevant: original-testbed and standard-benchmark (protocol under `benchmarks/`, see `docs/methodology.md`).
- Say what worked, what did not, and what was learned; do not claim to match published numbers at scale.
- Run `preflight` before a long run. Size runs for the laptop; ask before anything over an hour.
- `runs/` is ignored: never commit run artifacts; cite the run directory in write-ups.

## Done means
- Tests, `ruff` and `ty` pass.
- Any result in a paper write-up names the run it came from and its seed.
