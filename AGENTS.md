# AGENTS.md — lmimg

lmimg is the public documentation and example repository for the `lmimg` lmcode image host: `.lms` programs in `examples/`, their rendered images in `docs/images/`, and `scripts/install-hosts.sh`, which installs the released hosts the examples reference. There is no host source code here.

## Relationships

```repo-map
repo: lmctl-ai/lmimg
depends_on: lmctl-ai/lmctl, lmctl-ai/lmdraw, lmctl-ai/lmplot
docs_for: lmctlhq/lmimg
```


## Layout

- `README.md`: gallery and quickstart; every image and `lmctl autorun` URL in it must resolve.
- `examples/*.lms`: runnable examples; `examples/render-all.sh` regenerates the images.
- `.github/workflows/public-ci.yml`: manual workflow that checks README links, images and autorun targets.

## Build and test

```sh
npm install -g @lmctl-ai/lmctl
bash scripts/install-hosts.sh
lmctl autorun examples/animation_wave.lms
```

## Rules

- Keep README captions, example file names and `docs/images/` in sync.
- Examples assert their own claims; do not weaken assertions to make them pass.
- No secrets in the repository; do not change CI unless the task is about it.
- Start with [durable-memory/index.md](durable-memory/index.md), then read the chapters relevant to the task.
