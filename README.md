# sirius-vecjoin-disk-run

an agent skill (Claude Code, Codex, anything that reads a `SKILL.md`) for running the Sirius GPU vector join on a
corpus that is larger than GPU and host memory, through the engine's disk tier.

it walks a new machine from preflight to a full-size run: check the GPU and the drives, build for that GPU, check
the table, make centroids, size the engine config, run a ladder from a 5M-row sample up to full size, compare the
answers row by row against the FP32 reference, and fill in one results table.

## use it

you need a Sirius checkout that has the vector join (`sirius_knn_join`) and its `docs/vector_join_disk_tier.md`, so
build that first. then

```bash
git clone https://github.com/ducndh/sirius-vecjoin-disk-run
cp -r sirius-vecjoin-disk-run/vecjoin-disk-run ~/.claude/skills/     # or wherever your agent looks for skills
export SIRIUS_DIR=/path/to/sirius
```

and ask the agent to run the disk-tier vector join. the scripts also work by hand, `SKILL.md` says which one to run
at each step and why.

## what is in here

- `vecjoin-disk-run/SKILL.md`: the procedure
- `vecjoin-disk-run/scripts/preflight.sh`: what the machine has (GPU, RAM, drives, O_DIRECT)
- `make_config.sh`, `prepare_data.sh`, `gen_synthetic.py`: engine YAML, centroids, a synthetic table when you have no data
- `run_join.sh`, `watch_engine.py`: one run under a named preset, with a watchdog
- `check_neighbours.sh`, `summarize.py`: answer check against the reference, and the results table

measured so far on a GH200 with an NVMe tier and on an A100 40 GB with a SATA SSD, never on Blackwell, so on other
hardware treat the numbers in the doc as a starting point.

Apache-2.0, same as Sirius.
