# II. Tool Chain Overview

<p class="updated">Last updated: 22 Dec 2026</p>

One HRDPS download feeds three model configurations. Every configuration runs SNOWPACK through AWSOME's
`atoolchain`, gets the same post-processing, and ends up on the dashboard. Observations and forecaster assessments
come in on a separate path and are used to check the model, not to drive it.

## 1. Flow chart

```mermaid
flowchart TD
  subgraph IN["1 · Weather input"]
    DM["MSC Datamart<br/>HRDPS 2.5 km · RDPS 10 km"] -->|nwp_fetch.py<br/>daily| RAW[("raw/hrdps · raw/hrdps_precip · raw/rdps<br/>clipped GRIB2 + manifest")]
    RAW -->|hrdps_correct.py| COR[("corrected/hrdps<br/>1664 cells, lapse-rate corrected<br/>+ gust · + MSC snow level")]
    ST["Station feeds<br/>Avalanche Canada · Whistler Blackcomb · Wiegele"] -->|stations_fetch.py<br/>every 6 h| RST[("raw/stations<br/>responses unchanged")]
  end

  subgraph SM["2 · SMET assembly"]
    COR --> HEX["smet_hex_v2.py<br/>hexagon × band median"]
    COR --> GRD["smet_grid.py<br/>one SMET per cell"]
    COR --> STN["smet_stations.py<br/>station obs → HRDPS fill"]
    RST --> STN
  end

  subgraph AT["3 · atoolchain (AWSOME container)"]
    HEX --> LOC
    GRD --> LOC
    STN --> LOC
    LOC["locations · data"] --> SNP["SNOWPACK<br/>flat + 38° slopes, resume"]
    SNP --> XS["xsnowpack<br/>xsnowpack.zarr"]
    XS --> IDX["indices · pwl · datetags"]
    IDX --> SIM["simplified · dashboard<br/>geojson + dcfg"]
  end

  subgraph PP["4 · snowpackbc post-processing"]
    SIM --> EXT["geojson_extras.py<br/>weather filters"]
    XS --> AVA["avapro_step.py · AvAPro v3<br/>avalanche problems"]
    EXT --> AVA
    AVA --> DC["dcfg_semi.py<br/>dashboard config"]
  end

  subgraph PUB["5 · Publish"]
    DC -->|site_publish.py| S3[("Site bucket<br/>main · area sites · dev")]
    S3 --> CF["CloudFront<br/>snowpackbc.com"]
    SIM -->|serve/pack.py| API["Lambda: AWSOME API + nivix<br/>/api · /nivix/xs"]
    XS --> API
    API --> CF
  end

  subgraph VAL["6 · Observations & assessments (offline)"]
    IX["InfoEx<br/>hazard assessments · problems · avalanches"] --> V["Validation"]
    AC["Avalanche Canada forecasts"] --> V
  end
  AVA -.-> V
  XS -.-> V
```

<p class="fig-caption"><strong>Figure 1.</strong> The snowpackbc tool chain. Solid lines run every day; dashed lines are offline
(validation runs on the analysis machine).</p>

## 2. Steps in one table

| # | Step | Script / tool | Input → output | Page |
|---|---|---|---|---|
| 1 | Fetch NWP | `ingest/nwp_fetch.py` | Datamart → `raw/<model>/YYYY/MM/DD/*.grib2` | [Weather Input](weather-input.md#2-download) |
| 2 | Correct | `pipeline/hrdps_correct.py`, `pipeline/lapse.py` | raw GRIB2 → `corrected/hrdps/.../HRDPS_<run>_cells.nc` | [Weather Input](weather-input.md#3-correction-to-cell-elevation) |
| 2b | Side products | `hrdps_correct.py --gust-pending`, `pipeline/snlvl_fetch.py` | → `_gust.nc`, `_snlvl.nc` | [Weather Input](weather-input.md#5-side-products) |
| 3 | Station poll | `ingest/stations_fetch.py` | provider pages → `raw/stations/...` | [Weather Input](weather-input.md#7-weather-stations) |
| 4 | SMETs | `smet_hex_v2.py`, `smet_grid.py`, `smet_stations.py` | corrected cells (+ stations) → `<domain>/{nowcast,forecast}/*.smet` | [Weather Input](weather-input.md#6-smet-assembly) |
| 5 | Model | `atoolchain <recipe> --toolchain <node>` | SMETs → `snowpack.zarr`, `xsnowpack.zarr`, indices, geojson | [SNOWPACK](snowpack.md), [xsnow](xsnow.md) |
| 6 | Extras | `pipeline/geojson_extras.py` | `snowpack.zarr` + gust + snow level → `weather.*` in each geojson feature | [Weather Input](weather-input.md#8-weather-values-for-the-dashboard) |
| 7 | Avalanche problems | `pipeline/avapro_step.py`, `avapro/` (AvAPro v3), `pipeline/problem_series.py` | `xsnowpack.zarr` → `<node>/avapro/`, `snowpack.avalanche_problem*` in the geojson, `problem_series.json` | [AvAPro](avapro.md) |
| 8 | Dashboard config | `pipeline/dcfg_semi.py` | `dcfg/operational.json` (sources, filters, colours, help texts) | — |
| 9 | Publish | `pipeline/site_build.py`, `pipeline/site_publish.py` | build + geojson + dcfg → site bucket, CloudFront invalidation | — |
| 10 | Warm + state | `daily_hex.py` steps `warm`, `state` | test requests to the worker's API and nivix; `.sno` state and run reports → `state/<node>/<day>/` | — |
| 11 | Serve | `serve/pack.py --publish` | stores of all nodes → zips in the ops bucket, then the Lambdas switch to them | — |

The daily orchestrator is `pipeline/daily_hex.py`: it runs steps 1–10 for the **semi-distributed** part, then the
**fully gridded** part, then the **stations** part. Each part has its own success stamp, so a retry repeats only the
part that failed, and a problem in the grid never holds back the hexagons. Step 11 runs once, after all three parts.

## 3. Three configurations

| | Semi-distributed (hex v2) | Fully gridded (grid v1) | Stations (stations v1) |
|---|---|---|---|
| Recipe | `configs/hex_v2_recipe.yaml` | `configs/grid_v1_recipe.yaml` | `configs/stations_v1_recipe.yaml` |
| Settings | `configs/hex_v2.yaml` | `configs/grid_v1.yaml` | `configs/stations_v1.yaml` |
| Point | 15 km hexagon × elevation band | one HRDPS 2.5 km cell | one weather station |
| Forcing | hourly **median** of the member cells | the cell's own corrected series | station observation, gaps filled by HRDPS |
| Location id | `<hex>_<BTL\|TL\|ALP>`, e.g. `R1_ALP` | `<R\|M\|W\|B>_<i>_<j>` | station name |
| Region id | hexagon label | operation (`RP-01`, `MW-01`, `WH-01`, `BA-01`) | 1 km square per station |
| Slopes | flat + N/E/S/W at 38° | flat + N/E/S/W at 38° | flat + 8 aspects at 38° |
| Nodes | `*_hex` | `*_grid` | `*_stn` |

One atoolchain **node** = one configuration of one operation = one output folder `/opt/awsome/<node>/`.

## 4. Infrastructure

```mermaid
flowchart LR
  subgraph AWS["AWS us-east-2"]
    W["Worker EC2 (t3.large)<br/>SSM only, no SSH<br/>systemd timers"]
    C["Docker container 'awsome'<br/>AWSOME install, SNOWPACK, xsnow,<br/>atoolchain, AvAPro"]
    W --- C
    L["Lambda<br/>nivix profiles · dashboard API ·<br/>station poll"]
    EB["EventBridge Scheduler"]
    EB -->|02:00 Pacific: start| W
    EB -->|every 6 h| L
    OB[("Ops bucket<br/>code · raw · corrected · logs · state · backup")]
    SB[("Site bucket<br/>www/main · www/dev · area sites")]
    SNS["SNS<br/>alert e-mails"]
    W <--> OB
    L <--> OB
    W --> SB
    W --> SNS
  end
  SB --> CF["CloudFront<br/>(one distribution per site)"]
  L -->|/api · /nivix/xs| CF
  CF --> U["Browser"]
  MAC["Mac: infra/deploy.sh<br/>code · status · exec"] --> OB
  MAC --> W
```

<p class="fig-caption"><strong>Figure 2.</strong> Where things run. The worker runs only for the daily run: it is started at 02:00 Pacific,
pulls its code from the ops bucket and stops itself when the day is done. The Mac only uploads code and starts commands.</p>

| Piece | Role |
|---|---|
| `infra/stack.yaml` | CloudFormation: ops bucket, worker EC2 + IAM role, security group, SNS alerts, budget |
| `infra/bootstrap.sh` | Worker setup: micromamba env (eccodes, wgrib2, xarray, …), systemd units and timers, failure alerts |
| `infra/awsome_install.sh` | AWSOME install in the `awsome` container with pinned commits (`versions.json`) |
| `infra/deploy.sh` | Run on the Mac: `check`, `up`, `code`, `update`, `status`, `start [HOURS]`, `stop`, `exec "<cmd>"`, `backfill` |
| `infra/serve_stack.yaml`, `infra/serve.sh`, `serve/` | Lambdas for profiles, dashboard API and station poll, their schedules and alarms; container image and data packing |
| `infra/cloudfront_dev.sh`, `infra/area_site.sh` | CloudFront distributions of dev and the area sites (`banff`, `mwhs`, `whistler`) |
| `frontend/build.sh` + `frontend/*.patch` | Dashboard frontend (AWSOME's `albina-admin-gui`) with the snowpackbc patches: semi-distributed display, aspect & elevation rose, weather filters, panel help, avalanche problem wedges and timeline |

**Static vs dynamic.** The map files (`<node>/geojson/*.json`, `dcfg/*.json`, region outlines) are static on S3. The
time-series chart (`/api/timeseries`, AWSOME's dashboard API) and the profile viewer (`/nivix/xs*`, nivix xserver)
need Python services reading the zarr stores. Since 27 Nov 2026 they run on Lambda, on a packed copy of the stores that
the daily run writes last. The worker serves nothing to the web. After a quiet spell the first request takes about 14 s.

## 5. Schedule

| Timer | When | What |
|---|---|---|
| Worker start | 02:00 America/Vancouver | EventBridge starts the worker |
| NWP fetch | daily 09:20 UTC (03:20 MT) | archive every complete HRDPS / RDPS run not yet in `raw/` (96 h look-back) |
| Station fetch (Lambda) | 00:40, 06:40, 12:40, 18:40 UTC | store every station response unchanged |
| **Daily run** | **03:00 America/Vancouver**, retry 05:00 | `daily_hex.py`: hex → grid → stations, publish main + area sites + dev, then serve |
| Day end | after the daily run | status page of the raw archive and stations; e-mail if a run of the last 2 days is missing or incomplete; stop the worker |
| Safety stop | 7 h after boot | stops the worker in any case, e-mail if the day is not done |

At 03:00 Pacific the newest complete HRDPS run is **06Z**. The day's run uses it as the forecast (06Z + 48 h) and
the nowcast up to 06Z (`atoolchain --date-opera <day>T06:00`). The service has an 8 h
timeout. Any failed step exits 1 and sends an alert e-mail; the site
keeps yesterday's data until a run succeeds.

## 6. Software versions

AWSOME is installed from its GitLab group at pinned commits (recorded in `versions.json` on the worker and in the
ops bucket). Checked in the container on 25 Nov 2026:

| Component | Branch / commit | Note |
|---|---|---|
| SNOWPACK | `feat/zarr-plugin-aw` (3.7.1+aw) | deviates from default: the default deb has no ZarrIO plugin, but `output_format: zarr` needs it (`PROF_FORMAT = ZARR` in the run ini) |
| xsnow | `feat/adashboard`, `19756eb` (17 Oct 2026) | deviates from default: atoolchain imports `ZarrTailSlopeMismatch`, which only that branch has |
| atoolchain | `dev`, `8bccfeb` (2 Nov 2026) | |
| profsnow (ini templates) | `dev`, `91ed154` (30 Oct 2026) | |

A reinstall must set `AWSOME_VERSION_SNOWPACK=feat/zarr-plugin-aw`.

## 7. Repository layout

| Folder | Content |
|---|---|
| `ingest/` | `config.yaml` (models, variables, clip box), `nwp_fetch.py`, `nwp_check.py`, `nwp_status.py`, `stations.yaml`, `stations_fetch.py` |
| `pipeline/` | correction, SMET generators, `daily_hex.py`, `geojson_extras.py`, `avapro_step.py`, `problem_series.py`, `dcfg_semi.py`, `site_build.py`, `site_publish.py` |
| `avapro/` | snapshot of the AvAPro v3 code and its node configs |
| `serve/` | Lambda image (nivix, dashboard API) and data packing |
| `configs/` | SMET settings and atoolchain recipes per configuration |
| `static/` | hexagon polygons (`hex_grid_fit_v2/`), HRDPS cells (`cells/`), operation outlines (`ops-regions/`) |
| `infra/` | CloudFormation, bootstrap, deploy, CloudFront scripts |
| `frontend/` | dashboard patches and build script |
