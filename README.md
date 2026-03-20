# CUDA Hello World

A simple CUDA program that prints GPU device info and runs a kernel across multiple threads. Used in the [GPU Runners getting started guide](https://gpusr.us/docs).

## Run locally (requires CUDA toolkit)

```sh
bash run.sh
```

## Run on a GPU via Claude Code

If you have the [GPU Runners MCP server](https://gpusr.us/docs) installed, open Claude Code inside this repo and ask:

```
Provision a GPU, compile and run the CUDA hello world program, then terminate the session.
```

Claude will handle provisioning, compilation, and teardown automatically.

## Expected output

```
=== GPU Info ===
  Device:            NVIDIA T4
  Compute capability: 7.5
  Multiprocessors:    40
  Total global mem:   15109 MB

=== Kernel Output ===
  [thread  0 / 16] Hello from the GPU!
  [thread  1 / 16] Hello from the GPU!
  ...

✓ CUDA hello world succeeded on NVIDIA T4
```
