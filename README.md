# Hulusi-Synthesizer

[中文](#chinese) | [English](#english)

<a id="chinese"></a>

这个仓库分为三个部分：

1. **MATLAB（分析与原型）**：分析葫芦丝录音，提取谐波参数，并快速验证音色。
2. **C++ 核心（合成引擎）**：单个头文件 `HulusiEngine.h`，只依赖 C++17 标准库，不依赖 JUCE，可以直接用于游戏或其他程序。
3. **VST 界面（JUCE）**：在 C++ 核心外包一层插件外壳和界面，构建可在 REAPER 运行的 VST3。

```
录音 (.wav) → MATLAB 分析 → 谐波参数 → C++ 核心 → VST 界面 (JUCE) / 游戏等其他程序
```

---

## 目录结构

**1. MATLAB**
- `hulusiRec01.wav`–`hulusiRec10.wav`：10 个音高的葫芦丝录音
- `algorithm-core/matlab/`
  - `harmAnalysis.m`：分析单个录音的基频和谐波
  - `readAllAnalysisAll.m`：批量分析全部录音
  - `playYueguang.m`：用合成音色演奏示例旋律
  - `HulusiVSTPlugin.m`：MATLAB 原型插件，便于快速试听和算法验证

**2. C++ 核心**
- `cpp-core/HulusiEngine.h`：从 MATLAB 模型迁移到 C++ 的合成逻辑

**3. VST 界面（JUCE）**
- `vst-juce/CMakeLists.txt`：插件构建配置
- `vst-juce/src/PluginProcessor.*`：处理 MIDI 和音频，调用 C++ 核心
- `vst-juce/src/PluginEditor.*`：插件界面
- `tools/package_vst.sh`：打包脚本

---

## 工作流（推荐）

### 第 1 步：在 MATLAB 中分析和迭代
在 `algorithm-core/matlab/` 中分析录音、调整算法。

可以继续使用：
- `harmAnalysis.m` 做录音分析
- `readAllAnalysisAll.m` 批量分析录音。它从当前目录读取 `.wav`，请在仓库根目录下运行：
  ```matlab
  addpath('algorithm-core/matlab')
  readAllAnalysisAll
  ```
- `playYueguang.m` 做音色验证
- `HulusiVSTPlugin.m` 用 `audioTestBench` 快速试听

### 第 2 步：把稳定参数迁移到 C++ 核心
当前 `cpp-core/HulusiEngine.h` 已内置：
- 10 组音高谐波表
- log2 频率轴插值（扩展到完整 MIDI 音域）
- 包络 / 呼吸噪声 / 颤音

当更新 MATLAB 参数后，把对应数值同步到 `HulusiEngine.h` 即可。

如果只需要合成引擎（例如用于游戏），到这一步就够了，不需要 JUCE：

```cpp
#include "HulusiEngine.h"

HulusiEngine engine;
engine.prepare(44100);                        // 采样率
engine.setParams(0.6f, 0.12f, 0.003f, 5.0f);  // 音量、气声、颤音深度、颤音速度 (Hz)
engine.noteOn(69, 100);                       // MIDI 音高 A4，力度 100
float sample = engine.renderSample();         // 每个采样调用一次
engine.noteOff(69);
```

### 第 3 步：构建 VST 界面（VST3，可用于 REAPER）

```bash
cd vst-juce
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

如果的环境不能访问 GitHub，请先准备本地 JUCE 源码，然后这样构建：

```bash
cd vst-juce
cmake -B build -DCMAKE_BUILD_TYPE=Release -DJUCE_SOURCE_DIR=/path/to/JUCE
cmake --build build --config Release
```

构建产物通常在类似路径：
- `vst-juce/build/HulusiVST_artefacts/Release/VST3/HulusiVST.vst3`

### 第 4 步：在 REAPER 中加载
把 `.vst3` 复制到系统 VST3 目录：
- Windows: `C:\Program Files\Common Files\VST3`
- macOS: `/Library/Audio/Plug-Ins/VST3`
- Linux: `~/.vst3` 或 `/usr/lib/vst3`

然后在 REAPER:
1. Preferences -> Plug-ins -> VST
2. Re-scan
3. 新建 track，插入 `HulusiVST`

---

## 打包发布

本仓库提供基础打包脚本：

```bash
bash tools/package_vst.sh
```

同样支持离线 JUCE：

```bash
JUCE_SOURCE_DIR=/path/to/JUCE bash tools/package_vst.sh
```

该脚本会：
1. 配置并编译 Release
2. 查找 `HulusiVST.vst3`
3. 打包为 `dist/hulusi-vst3-<platform>.zip`

可以把 zip 直接用于内部测试分发，或附到 GitHub Release。

---

## 说明

- VST 界面部分使用 CMake + FetchContent 拉取 JUCE（首次构建需要网络）。
- 当前版本是**单声部**原型，后续可扩展：ADSR、Legato、Portamento、多音复音、滤波器与动态响应。

---

<a id="english"></a>

# Hulusi-Synthesizer (English)

This repository has three parts:

1. **MATLAB (analysis and prototyping)**: analyses hulusi recordings, extracts harmonic parameters, and lets you check the timbre quickly.
2. **C++ core (synthesis engine)**: a single header, `HulusiEngine.h`. It needs only the C++17 standard library, not JUCE, so you can use it directly in games or other programs.
3. **VST interface (JUCE)**: wraps the C++ core in a plugin with a user interface, and builds a VST3 that runs in REAPER.

```
Recordings (.wav) → MATLAB analysis → harmonic parameters → C++ core → VST interface (JUCE) / games and other programs
```

---

## Directory structure

**1. MATLAB**
- `hulusiRec01.wav`–`hulusiRec10.wav`: hulusi recordings at 10 pitches
- `algorithm-core/matlab/`
  - `harmAnalysis.m`: finds the fundamental and harmonics of one recording
  - `readAllAnalysisAll.m`: analyses all the recordings
  - `playYueguang.m`: plays an example melody with the synthesized timbre
  - `HulusiVSTPlugin.m`: MATLAB prototype plugin for quick listening and algorithm checks

**2. C++ core**
- `cpp-core/HulusiEngine.h`: the synthesis logic, ported from the MATLAB model to C++

**3. VST interface (JUCE)**
- `vst-juce/CMakeLists.txt`: plugin build configuration
- `vst-juce/src/PluginProcessor.*`: handles MIDI and audio, and calls the C++ core
- `vst-juce/src/PluginEditor.*`: plugin user interface
- `tools/package_vst.sh`: packaging script

---

## Recommended workflow

### Step 1: Analyse and iterate in MATLAB
Analyse recordings and adjust the algorithm in `algorithm-core/matlab/`.

You can use:
- `harmAnalysis.m` to analyse a recording
- `readAllAnalysisAll.m` to analyse all recordings. It reads the `.wav` files from the current folder, so run it from the repository root:
  ```matlab
  addpath('algorithm-core/matlab')
  readAllAnalysisAll
  ```
- `playYueguang.m` to check the timbre
- `HulusiVSTPlugin.m` with `audioTestBench` for quick listening

### Step 2: Move stable parameters to the C++ core
`cpp-core/HulusiEngine.h` currently includes:
- Harmonic tables for 10 pitches
- Interpolation on a log2 frequency axis (extends to the full MIDI range)
- Envelope / breath noise / vibrato

After updating the MATLAB parameters, copy the new values into `HulusiEngine.h`.

If you only need the synthesis engine (for a game, for example), you can stop here. JUCE is not required:

```cpp
#include "HulusiEngine.h"

HulusiEngine engine;
engine.prepare(44100);                        // sample rate
engine.setParams(0.6f, 0.12f, 0.003f, 5.0f);  // gain, breath, vibrato depth, vibrato rate (Hz)
engine.noteOn(69, 100);                       // MIDI note A4, velocity 100
float sample = engine.renderSample();         // call once per sample
engine.noteOff(69);
```

### Step 3: Build the VST interface (VST3, for REAPER)

```bash
cd vst-juce
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

If your environment cannot access GitHub, download the JUCE source first and build like this:

```bash
cd vst-juce
cmake -B build -DCMAKE_BUILD_TYPE=Release -DJUCE_SOURCE_DIR=/path/to/JUCE
cmake --build build --config Release
```

The build output is usually at a path like:
- `vst-juce/build/HulusiVST_artefacts/Release/VST3/HulusiVST.vst3`

### Step 4: Load it in REAPER
Copy the `.vst3` to the system VST3 folder:
- Windows: `C:\Program Files\Common Files\VST3`
- macOS: `/Library/Audio/Plug-Ins/VST3`
- Linux: `~/.vst3` or `/usr/lib/vst3`

Then in REAPER:
1. Preferences -> Plug-ins -> VST
2. Re-scan
3. Create a new track and insert `HulusiVST`

---

## Packaging and release

The repository includes a basic packaging script:

```bash
bash tools/package_vst.sh
```

It also supports an offline copy of JUCE:

```bash
JUCE_SOURCE_DIR=/path/to/JUCE bash tools/package_vst.sh
```

The script:
1. Configures and builds a Release version
2. Finds `HulusiVST.vst3`
3. Packages it as `dist/hulusi-vst3-<platform>.zip`

You can share the zip for internal testing or attach it to a GitHub Release.

---

## Notes

- The VST interface uses CMake + FetchContent to download JUCE (the first build needs an internet connection).
- The current version is a **monophonic** prototype. Possible extensions: ADSR, legato, portamento, polyphony, filters, and dynamic response.

---

## 许可 / License

| 内容 / Content | 许可 / License |
|---|---|
| 代码 / Code | [MIT](LICENSE) |
| 音频文件 `hulusiRec01.wav`–`hulusiRec10.wav` 与谐波参数 / Audio files and harmonic parameters | [CC BY 4.0](LICENSE-CC-BY-4.0.txt) |

- 直接写在源代码中的谐波参数表（如 `HulusiEngine.h`）也可随代码按 MIT 使用。
  The harmonic tables embedded in the source code (e.g. `HulusiEngine.h`) may also be used under MIT, together with the code.
- `playYueguang.m` 中《月光下的凤尾竹》的旋律片段版权属于原权利人，不在上述授权范围内。
  The melody excerpt from "Bamboo Under the Moonlight" in `playYueguang.m` belongs to its original rights holders and is not covered by these licenses.
- VST 插件依赖 [JUCE](https://github.com/juce-framework/JUCE)，JUCE 适用其自身的许可（AGPLv3 或商业许可）；`HulusiEngine.h` 不依赖 JUCE。
  The VST plugin depends on JUCE, which has its own license (AGPLv3 or commercial). `HulusiEngine.h` does not depend on JUCE.
