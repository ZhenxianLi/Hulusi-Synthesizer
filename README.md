# Hulusi-Synthesizer

[中文](#chinese) | [English](#english)

<a id="chinese"></a>

葫芦丝音色合成器。先从录音中分析葫芦丝的谐波成分，再用正弦波叠加还原音色。

合成引擎用 C++ 编写，可以编译成 VST3 插件，也可以直接用在游戏或其他程序里。目前是单声部原型。

## 项目组成

| 部分 | 位置 | 作用 |
|---|---|---|
| MATLAB | `algorithm-core/matlab/` | 分析录音，提取谐波参数，试听音色 |
| C++ 核心 | `cpp-core/HulusiEngine.h` | 合成引擎，单个头文件，只依赖 C++17 标准库 |
| VST 界面（JUCE） | `vst-juce/` | 把 C++ 核心包装成带界面的 VST3 插件 |

MATLAB 分析得到的谐波参数写在 C++ 核心里，VST 插件调用 C++ 核心发声。

## 在自己的程序中使用

把 `cpp-core/HulusiEngine.h` 复制到你的项目中即可，不需要 JUCE。

```cpp
#include "HulusiEngine.h"

HulusiEngine engine;
engine.prepare(44100);                        // 采样率
engine.setParams(0.6f, 0.12f, 0.003f, 5.0f);  // 参数见下表
engine.noteOn(69, 100);                       // MIDI 音高，力度
float sample = engine.renderSample();         // 每个采样调用一次
engine.noteOff(69);
```

`setParams` 的四个参数依次为：

| 参数 | 默认值 | 插件中的范围 |
|---|---|---|
| 音量 | 0.6 | 0–1 |
| 气声 | 0.12 | 0–0.5 |
| 颤音深度 | 0.003 | 0–0.02 |
| 颤音速度（Hz） | 5 | 0.1–12 |

## 编译 VST3 插件

需要 CMake 3.22 以上版本和支持 C++17 的编译器。Linux 还需要安装 [JUCE 的依赖库](https://github.com/juce-framework/JUCE/blob/8.0.3/docs/Linux%20Dependencies.md)。

```bash
cd vst-juce
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

首次编译会自动下载 JUCE 8.0.3。如果无法访问 GitHub，可以在第一条 `cmake` 命令后加上 `-DJUCE_SOURCE_DIR=/path/to/JUCE`，使用本地的 JUCE 源码。

编译好的插件在 `vst-juce/build/HulusiVST_artefacts/Release/VST3/` 中。把 `HulusiVST.vst3` 复制到系统的 VST3 目录，然后在 REAPER 等宿主软件中重新扫描插件：

| 系统 | VST3 目录 |
|---|---|
| Windows | `C:\Program Files\Common Files\VST3` |
| macOS | `/Library/Audio/Plug-Ins/VST3` |
| Linux | `~/.vst3` |

如果要分发插件，运行 `bash tools/package_vst.sh`，会编译插件并在 `dist/` 中生成 zip 包。

## 用 MATLAB 分析录音

需要 Signal Processing Toolbox 和 Audio Toolbox。

仓库根目录下的 `hulusiRec01.wav` 到 `hulusiRec10.wav` 是 10 个音高的葫芦丝录音。在根目录下运行：

```matlab
addpath('algorithm-core/matlab')
readAllAnalysisAll
```

运行后，变量 `baseFreq` 是各录音的基频，`HarmScale` 是谐波强度，每行对应一阶谐波，每列对应一个音高。

| 文件 | 作用 |
|---|---|
| `harmAnalysis.m` | 分析单个录音，由 `readAllAnalysisAll.m` 调用 |
| `readAllAnalysisAll.m` | 分析全部录音并绘图 |
| `HulusiVSTPlugin.m` | MATLAB 版插件，可用 `audioTestBench` 试听 |
| `playYueguang.m` | 旋律示例 |

想换成自己的录音，按同样的文件名替换 wav 文件，重新分析，再把结果填入 `HulusiEngine.h` 的 `harmTable`。如果录音的音高不同，还要修改 `noteFreqTable`。

## 已知限制

- 同一时间只能发一个音。
- 还没有滑音和连音。

## 许可

- 代码采用 [MIT](LICENSE) 许可。
- 录音和谐波参数采用 [CC BY 4.0](LICENSE-CC-BY-4.0.txt) 许可。写在源代码里的谐波参数也可以随代码按 MIT 使用。
- `playYueguang.m` 中《月光下的凤尾竹》的旋律版权属于原权利人，不在以上许可范围内。
- VST 插件使用了 [JUCE](https://github.com/juce-framework/JUCE)，分发插件时需遵守 JUCE 的许可（AGPLv3 或商业许可）。`HulusiEngine.h` 不受此影响。

---

<a id="english"></a>

# Hulusi-Synthesizer (English)

A synthesizer for the hulusi, a Chinese gourd flute. It analyses the harmonics in real recordings and recreates the timbre by summing sine waves.

The synthesis engine is written in C++. You can build it as a VST3 plugin or use it directly in a game or another program. It is currently a monophonic prototype.

## Project parts

| Part | Location | Purpose |
|---|---|---|
| MATLAB | `algorithm-core/matlab/` | Analyses recordings, extracts harmonic parameters, previews the timbre |
| C++ core | `cpp-core/HulusiEngine.h` | The synthesis engine: a single header that needs only the C++17 standard library |
| VST interface (JUCE) | `vst-juce/` | Wraps the C++ core in a VST3 plugin with a user interface |

The harmonic parameters from the MATLAB analysis are stored in the C++ core, and the VST plugin calls the C++ core to produce sound.

## Use it in your own program

Copy `cpp-core/HulusiEngine.h` into your project. JUCE is not required.

```cpp
#include "HulusiEngine.h"

HulusiEngine engine;
engine.prepare(44100);                        // sample rate
engine.setParams(0.6f, 0.12f, 0.003f, 5.0f);  // see the table below
engine.noteOn(69, 100);                       // MIDI note, velocity
float sample = engine.renderSample();         // call once per sample
engine.noteOff(69);
```

The four arguments of `setParams`, in order:

| Parameter | Default | Range in the plugin |
|---|---|---|
| Gain | 0.6 | 0–1 |
| Breath | 0.12 | 0–0.5 |
| Vibrato depth | 0.003 | 0–0.02 |
| Vibrato rate (Hz) | 5 | 0.1–12 |

## Build the VST3 plugin

You need CMake 3.22 or later and a C++17 compiler. On Linux, also install [JUCE's dependencies](https://github.com/juce-framework/JUCE/blob/8.0.3/docs/Linux%20Dependencies.md).

```bash
cd vst-juce
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

The first build downloads JUCE 8.0.3 automatically. If you can't access GitHub, add `-DJUCE_SOURCE_DIR=/path/to/JUCE` to the first `cmake` command to use a local copy of the JUCE source.

The plugin is built in `vst-juce/build/HulusiVST_artefacts/Release/VST3/`. Copy `HulusiVST.vst3` to your system's VST3 folder, then rescan plugins in REAPER or another host:

| System | VST3 folder |
|---|---|
| Windows | `C:\Program Files\Common Files\VST3` |
| macOS | `/Library/Audio/Plug-Ins/VST3` |
| Linux | `~/.vst3` |

To distribute the plugin, run `bash tools/package_vst.sh`. It builds the plugin and creates a zip file in `dist/`.

## Analyse recordings in MATLAB

You need Signal Processing Toolbox and Audio Toolbox.

`hulusiRec01.wav` to `hulusiRec10.wav` in the repository root are hulusi recordings at 10 pitches. From the root, run:

```matlab
addpath('algorithm-core/matlab')
readAllAnalysisAll
```

Afterwards, `baseFreq` holds the fundamental frequency of each recording, and `HarmScale` holds the harmonic strengths, with one row per harmonic and one column per pitch.

| File | Purpose |
|---|---|
| `harmAnalysis.m` | Analyses one recording; called by `readAllAnalysisAll.m` |
| `readAllAnalysisAll.m` | Analyses all recordings and plots the result |
| `HulusiVSTPlugin.m` | MATLAB version of the plugin; preview it with `audioTestBench` |
| `playYueguang.m` | Melody example |

To use your own recordings, replace the wav files using the same names, run the analysis again, and copy the results into `harmTable` in `HulusiEngine.h`. If your recordings use different pitches, update `noteFreqTable` as well.

## Known limitations

- It plays only one note at a time.
- Pitch glides and legato are not implemented yet.

## License

- The code is licensed under [MIT](LICENSE).
- The recordings and harmonic parameters are licensed under [CC BY 4.0](LICENSE-CC-BY-4.0.txt). The harmonic parameters embedded in the source code may also be used under MIT, together with the code.
- The melody of "Bamboo Under the Moonlight" (月光下的凤尾竹) in `playYueguang.m` belongs to its original rights holders and is not covered by these licenses.
- The VST plugin uses [JUCE](https://github.com/juce-framework/JUCE). If you distribute the plugin, you must follow JUCE's license (AGPLv3 or commercial). This does not affect `HulusiEngine.h`.
