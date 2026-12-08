# YAML: stairs light comments and descriptions after the IOBOARD_U names fix

Repo UHA_COMMON (+ UHARPI only for the YAML deploy). Lightweight mode, tiny task. Branch `feature/yaml-stairs-text`.
**Do not touch Martin's uncommitted work** in UHA_COMMON (`KnownIssues/…`, `VarDefs/ENERGY_TOPOLOGY.md`): commit only
`VarDefs/uha_vars.yaml` (and regenerated files if any change).

IOBOARD_U FW now maps (`ASW_IOBOARD_U/tasks/ioboard_u_stairs_names.md`): stair-step lights = **OUT8**
(`ST_LIGHT_STAIR_STEPS`, `CMD_LIGHT_STAIR_STEPS`), disconnected output = **OUT7** (`ST_LIGHT_STAIRS`,
`CMD_LIGHT_STAIRS`). Ids, names, types and `power_w` are already right — only texts are wrong.

## Change (texts only)

In `UHA_COMMON/VarDefs/uha_vars.yaml`:
- `id: 406   # OUT7 podstupne` (ST_LIGHT_STAIR_STEPS) → `# OUT8 podstupne`
- `id: 407   # OUT8 schody` (ST_LIGHT_STAIRS) → `# OUT7 schody (odpojeno)`
- `CMD_LIGHT_STAIR_STEPS` desc → `Stair steps (OUT8, podstupne) light, 0 = off, 100 = on`
- `CMD_LIGHT_STAIRS` desc → `Stairs (OUT7, schody, disconnected) light, 0 = off, 100 = on`
- Leave `power_w: 25.6` (STAIR_STEPS) and `power_w: 0   # output disconnected` (STAIRS) as they are — correct now.

Run the validator and the generator. Expected: only comments/descriptions change in generated files (if any); no
id/period/type change → **no node rebuild or flash**. If a generated FW header changes, say which; do not rebuild.

Deploy the YAML to the Pi the UhaGatePy `deploy.sh` way (the control page may show the command `desc`).

Grafana needs nothing: `LIGHT_EXCLUDE` in `make_dashboards.py` already excludes only `ST_LIGHT_STAIRS` (and the two
exterior lights) — `ST_LIGHT_STAIR_STEPS` is already shown. Just confirm in the report.

## Check

- Validator OK, diff = the four text lines (+ generated comment changes if any), YAML deployed, UhaGatePy restarted
  cleanly.
