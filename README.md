# service-detectron2

![license](https://img.shields.io/github/license/open-horizon-services/service-detectron2) ![Contributors](https://img.shields.io/github/contributors/open-horizon-services/service-detectron2.svg)

Containerized [Detectron2](https://github.com/facebookresearch/detectron2)
instance segmentation demo, packaged as an Open Horizon service. The
`Dockerfile` installs CPU-only PyTorch (`torch`, `torchvision`,
`torchaudio` from the PyTorch CPU wheel index), OpenCV, and Detectron2
itself (cloned from `facebookresearch/detectron2` and installed editable),
copies a sample image to `/output.jpg`, and its entrypoint runs
`detectron2/demo/demo.py` with the Mask R-CNN R_50 FPN 3x COCO instance
segmentation config, on CPU, writing annotated results to `/outputs`.

This service listens on no network port and exposes no API. It is a
batch-style job: it processes its input image, writes output files, and
the demo process exits. The Makefile mounts the repository directory at
`/outputs` in the container, so results appear in the directory you ran
`make run` (or `make dev`) from.

No architecture shield is shown because this repository does not pin one:
the `Makefile` builds an unqualified image name (`ibmosquito/detectron2:1.0.0`),
the `Dockerfile` starts from `ubuntu:latest`, and `service.json` takes its
`arch` from the `$ARCH` variable supplied at publish time.

## Prerequisites

**Docker:** Needed to build and run the container locally.

**An input image named `input.jpg`:** The `Dockerfile` contains
`COPY input.jpg /output.jpg`, but no `input.jpg` is tracked in this
repository, so `make build` fails until you place an image file named
`input.jpg` in the repository root (or edit the `COPY` line). The demo
then reads it from `/output.jpg`.

**Model weights:** The entrypoint passes
`MODEL.WEIGHTS detectron2://COCO-InstanceSegmentation/mask_rcnn_R_50_FPN_3x/137849600/model_final_f10217.pkl`,
so the weights are downloaded from the Detectron2 model zoo when the
container runs (network access required) unless they are already cached
in the image.

**Management Hub and edge node (only for publishing/deploying with Open
Horizon):** [Install the Open Horizon Management Hub](https://open-horizon.github.io/quick-start)
or have access to an existing hub, and install the Open Horizon agent
(`hzn`) on the edge node. Note that this repository's `Makefile` has no
publish or agent targets (see Advanced details); `service.json` and
`pattern.json` are templates whose `$SERVICE_NAME`, `$SERVICE_VERSION`,
`$ARCH`, `$SERVICE_CONTAINER`, `$PATTERN_NAME`, and `$HZN_ORG_ID`
placeholders must be substituted before running `hzn exchange service
publish` / `hzn exchange pattern publish` yourself.

## Installation

Clone the repository, add your `input.jpg` as described above, and build:

```shell
git clone https://github.com/open-horizon-services/service-detectron2.git
cd service-detectron2
# place your input image at ./input.jpg
make build
```

The Makefile defaults are `DOCKERHUB_ID=ibmosquito`, `NAME=detectron2`,
and `VERSION=1.0.0`, producing the image `ibmosquito/detectron2:1.0.0`.
Change `DOCKERHUB_ID` if you push to your own registry account.

## Usage

Run the demo once (detached, `--restart unless-stopped`, repository
mounted at `/outputs`):

```shell
make run
```

Annotated output files are written into the repository directory. To
explore interactively instead, `make dev` stops any old container,
rebuilds, and opens a shell in the container with the repository mounted
at both `/outside` and `/outputs`. `make test` currently only prints
`Test goes here. :-)`; there is no automated test in this repository.

Stop and remove the container with `make stop`, and remove the image
with `make clean`. Push the image with `make push`.

### Using this service from another service

`service.json` declares no `requiredServices` and no `userInput`, is
`sharable: singleton`, and deploys a single `cpu-only` container
(`privileged: false`). Because the container opens no port and serves no
API, another service cannot call it over the network, and there is no
example consumer in this repository. The realistic ways to combine it
with another service are:

1. **Same pattern/node, file handoff:** publish both services and put
   them in one pattern (see `pattern.json`, which references this service
   by `$SERVICE_NAME`/`$SERVICE_VERSION`/`$ARCH`). Since both run on the
   same edge node, a companion service can read the annotated output
   files this service writes to its mounted `/outputs` directory — but a
   shared volume or path must be arranged by you; nothing in
   `service.json` declares one, and the demo exits after one image, so
   the companion cannot trigger new inferences by talking to it.
2. **Copy the container as a starting point:** reuse the `Dockerfile`
   pattern (CPU PyTorch + Detectron2 + demo entrypoint) in your own
   service and pass your own input image and config/weights via
   `MODEL.DEVICE`, `MODEL.WEIGHTS`, `--config-file`, `--input`, and
   `--output` (see `CMD` in the `Dockerfile`).

Treat it as a batch inference example, not a plug-and-play network
service, until an input mechanism (e.g. a watched directory or an HTTP
endpoint) is added.

## Advanced details

### Makefile targets

Cross-checked against the `Makefile` in this repository:

| Target | What it does |
| ------ | ------------ |
| `default` | `build`, then `run` |
| `build` | `docker build -t ibmosquito/detectron2:1.0.0 .` |
| `dev` | Stop any old container, rebuild, run interactively (`/outside` and `/outputs` mounted) |
| `run` | Run detached with `--restart unless-stopped`, `/outputs` mounted |
| `test` | Prints "Test goes here. :-)" (placeholder only) |
| `push` | `docker push` the image |
| `stop` | Remove the container (`docker rm -f detectron2`) |
| `clean` | Remove the image |

There are no `publish-service`, `publish-pattern`, `agent-run`, or
`agent-stop` targets in this Makefile, unlike some sibling services.

### How it runs

The `Dockerfile` entrypoint is:

```shell
cd detectron2/demo; python3 demo.py \
  --config-file ../configs/COCO-InstanceSegmentation/mask_rcnn_R_50_FPN_3x.yaml \
  --input /output.jpg --output /outputs \
  --opts MODEL.DEVICE cpu \
         MODEL.WEIGHTS 'detectron2://COCO-InstanceSegmentation/mask_rcnn_R_50_FPN_3x/137849600/model_final_f10217.pkl'
```

So inference is CPU-only Mask R-CNN instance segmentation of the single
baked-in `/output.jpg` (copied from `input.jpg` at build time). The
`Dockerfile` clones Detectron2 `main` from GitHub at build time and uses
the floating `ubuntu:latest` base, so rebuilds are not reproducible
unless you pin those yourself.

### Known limitations

- `input.jpg` is required at build time but not tracked in this repo.
- No network port, API, `requiredServices`, or `userInput` — see
  "Using this service from another service" above.
- `service.json` and `pattern.json` are publish templates; the Makefile
  does not substitute their placeholders or wrap `hzn` publish commands.
- `make test` is a placeholder echo, not a test.

## Authors

See [MAINTAINERS.md](MAINTAINERS.md):

| Name         | GitHub      | email                  |
| ------------ | ----------- | ---------------------- |
| Troy Fine    | t-fine      | troy.fine@ibm.com |
| John Walicki  | johnwalicki | walicki@us.ibm.com |