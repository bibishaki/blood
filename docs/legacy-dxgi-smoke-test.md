# Legacy DXGI window smoke test

This is a deliberately small runtime test for the Windows compatibility path in
`pkg/ui/win/d3d12_win.c`.

## What it checks

The program opens a native desktop window through `ui.Window.open` and the
standard `ui.run` event loop. It displays a greeting and closes on Escape.
It does not exercise application data, networking, storage, or any unrelated
UI features.

A successful launch demonstrates that the Windows host can create the DXGI
factory, select a D3D12 adapter, create the device and present a native window.
An exit code of 2 means the native window could not be opened; it is not by
itself proof that the DXGI factory fallback failed, because device creation
and swap-chain setup are also part of opening the window.

## Source entry

`pkg/ui/examples/legacy_window.blood`

From a correctly bootstrapped checkout of this branch, build from the repository
root with:

```powershell
blood build ui.legacy_window.main -o legacy-window.exe
.\\legacy-window.exe
```

The example is in the nested `ui.examples` package. The checkout must first be
loaded/built using the bootstrap process documented in
`docs/windows-bootstrap.md`; the old 0.0.30 release compiler should not be
assumed to build the current `dev` source tree directly.

## Test result recording

Record the Windows version, GPU and driver version, whether the window appeared,
and the process exit code. If it does not open, capture the console output and
any Blood diagnostic. Do not infer the precise failing DXGI/D3D12 stage from
the exit code alone.
