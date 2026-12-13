# Build and test

The public checkout verifies documentation and examples against released hosts. The [README](../README.md) documents the local quickstart.

```sh
npm install -g @lmctl-ai/lmctl
lmctl autorun examples/animation_wave.lms
```

The example writes output under `images/` in the current directory. Its runtime verification status is recorded in [Status and next steps](status-and-next.md).

The [public workflow](../.github/workflows/public-ci.yml) runs on manual dispatch. It installs the compiler and hosts, checks README paths and autorun targets against the checkout, and runs `lmscript --check` on each example covered by the installed hosts. It pins lmctl 0.2.420, which lacks `run_lmcode`, so the example check is expected to fail on the current examples until the pin is raised. The installer passes the host directory to Actions via `GITHUB_PATH`. For a local compiler check, add the directory reported by the installer to your shell's `PATH`. `lmscript --check` also needs the host schema cached, so run the example once first.

The released-host installer and both shell syntax checks passed locally.

```sh
bash scripts/install-hosts.sh
bash -n scripts/install-hosts.sh
bash -n examples/render-all.sh
```
