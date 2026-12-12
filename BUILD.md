# Build PhotoCraft R10 on Windows

The R10 app source snapshot includes the Cargo workspace, lockfile, assets and installer source. Extract both source ZIP files into the same directory before running the commands below. The R10 binary was produced from a local source tree without Git metadata. The snapshot preserves the available source and upstream notices.

## Desktop editor

Install Git, Rust via rustup, and Visual Studio 2022 Build Tools with Desktop development with C++ and a Windows SDK. Make CMake and Ninja available on PATH. Open an x64 Native Tools Command Prompt and switch to the extracted source directory. Rustup reads the pinned toolchain from rust-toolchain.toml. The first build needs network access to download Cargo dependencies.

```bat
set CARGO_PROFILE_DEV_DEBUG=0
set CARGO_NET_GIT_FETCH_WITH_CLI=true
set AWS_LC_SYS_NO_ASM=1
set AWS_LC_SYS_CMAKE_BUILDER=1
set CMAKE_GENERATOR=Ninja
cargo --config "profile.dev.package.aws-lc-sys.opt-level=0" build --locked -p photocraft -p photocraft-cli
```

The editor executable is `target\debug\photocraft.exe`. For AI features, use a compatible local ComfyUI instance listening on port 8188 with the nodes, models and assets listed in the distribution notices and model manifest.

## Windows installer

The installer source is in `packaging\windows`. It requires a separately prepared compatible Windows portable ComfyUI runtime, including the embedded Python runtime and all R10 dependencies. Stage that runtime with `StageAiRuntime.py` using its embedded Python. Then run the installer packager with Python on Windows and the .NET Framework C# compiler available. To generate the XZ runtime archive, the build machine also needs an XZ-capable Windows tar.

```bat
"path\to\portable\python_embeded\python.exe" packaging\windows\StageAiRuntime.py "C:\path\to\staged-runtime"
python packaging\windows\MakeAiSetup.py --runtime "C:\path\to\staged-runtime" --runtime-archive "C:\path\to\runtime.tar.xz" --app target\debug\photocraft.exe --output PhotoCraft-Setup-R10.exe
```

Use a fresh archive path if you changed the staged runtime. The ComfyUI source ZIP linked from the release contains the bundled Python application and node source and the runtime package inventory. It does not supply the portable runtime binaries. The model downloader is `packaging/windows/install-qwen2511-models.ps1`.

R10 was built and installer package verification passed in the original Windows development environment. A clean-machine rebuild from this source snapshot has not been verified.

