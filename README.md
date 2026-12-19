# mpv-winbuild（PhoenixReadCopilot 定制版）

使用 GitHub Actions 为 [PhoenixReadCopilot](https://github.com/LanZhan-Harmony/PhoenixReadCopilot) 定制编译精简版 Windows `libmpv-2.dll`。

基于 [zhongfly/mpv-winbuild](https://github.com/zhongfly/mpv-winbuild) 与 [shinchiro/mpv-winbuild-cmake](https://github.com/shinchiro/mpv-winbuild-cmake)。

## 定制说明

- **仅输出 `libmpv-2.dll` 开发包**：构建产物仅包含 `mpv-dev-{arch}-*.7z`（含 `libmpv-2.dll`、`libmpv.dll.a` 与头文件）。
- **目标架构**：默认并行编译 `x86`（`i686`）、`x64`（`x86_64`）和 `ARM64`（`aarch64`）。
- **编译参数**：默认使用 `clang`（`llvm-mingw`）、`-O3` + `ThinLTO`，保留满血解码与渲染性能。
- **保留的核心能力**：
  - 硬件解码：`D3D11VA`、`NVDEC`（`nvcodec-headers`）、`Vulkan`、`AMF`、`libvpl`（Intel QSV）；
  - 软件解码：FFmpeg 内置解码器 + `dav1d`（AV1）；
  - 渲染与着色器：`vo=gpu` / `vo=gpu-next`、`libplacebo`、`Vulkan`、`shaderc`、`spirv-cross`、`lcms2`（支持后续自定义着色器）；
  - 网络与流媒体：`openssl`、`libxml2`（HTTPS / HLS / DASH）；
  - 字幕与 OSD：`libass` 及其依赖库、`uchardet`；
  - 截图编码：仅保留 `png` 与 `mjpeg`（含 `libpng`、`libjpeg`）。
- **已裁剪的内容**：
  - 移除 `--enable-gpl` 及所有 GPL 依赖（`x264`、`x265`、`rubberband`、`avisynth`、`libdvdnav`/`libdvdread`、`libssh`、`libsrt`、`libzvbi`、`davs2` 等）；
  - 禁用 `mpv` 的 Lua / JavaScript 脚本引擎（`luajit`、`mujs`）；
  - 移除 `ANGLE`、`libsdl2`、`openal-soft`、`libjxl`、`libwebp`、`aom`、`svtav1`、`libvpx`、`libbluray`、`libarchive`、`vapoursynth`、`curl`、`subrandr`、`libaribcaption`、`libva` 等非必要组件；
  - FFmpeg 禁用除 `png`/`mjpeg` 外的所有编码器、全部复用器、设备与文档。

## 构建方式

1. 在 GitHub 仓库的 **Actions** 页面选择 **MPV** 工作流，手动点击 **Run workflow**。
2. 默认参数即为 `Build target: 32-64-aarch64`、`compiler: clang`。
3. 如需直接发布到 GitHub Releases，勾选 **Publish a release**；否则可在运行页面的 Artifacts 中下载。

> [!NOTE]
>
> - 补丁 [0005-packages-trim-unused-features-and-build-libmpv-only.patch](patch/0005-packages-trim-unused-features-and-build-libmpv-only.patch) 已默认移除 `--enable-gpl` 与全部 GPL 依赖，因此运行时**不要勾选** `Also build lgpl libmpv`（避免重复构建与补丁冲突）。
> - 运行 `PhoenixReadCopilot` 时只需解压出各架构对应的 `libmpv-2.dll` 放到 `Assets/Player/{x86|x64|arm64}/` 目录即可。

## 包含组件列表（36 个）

以下为精简后实际参与构建的组件清单（与 [0005-packages-trim-unused-features-and-build-libmpv-only.patch](patch/0005-packages-trim-unused-features-and-build-libmpv-only.patch) 保持一致）：

### 核心

- [mpv](https://github.com/mpv-player/mpv)（仅 `libmpv-2.dll`）
- [FFmpeg](https://github.com/FFmpeg/FFmpeg)（LGPLv3，禁用编码器/复用器/设备/独立程序）

### 解码与硬解

- [amf-headers](https://github.com/GPUOpen-LibrariesAndSDKs/AMF/tree/master/amf/public/include)
- [dav1d](https://code.videolan.org/videolan/dav1d/)
- [libvpl](https://github.com/intel/libvpl)
- [nvcodec-headers](https://github.com/FFmpeg/nv-codec-headers)

### 渲染、着色器与色彩

- [fast_float](https://github.com/fastfloat/fast_float)
- [glad](https://github.com/Dav1dde/glad)
- [glslang](https://github.com/KhronosGroup/glslang)
- [graphengine](https://github.com/sekrit-twc/graphengine)
- [lcms2](https://github.com/mm2/Little-CMS)
- [libplacebo](https://github.com/haasn/libplacebo)
- [libzimg](https://github.com/sekrit-twc/zimg)
- [shaderc](https://github.com/google/shaderc)
- [spirv-cross](https://github.com/KhronosGroup/SPIRV-Cross)
- [spirv-headers](https://github.com/KhronosGroup/SPIRV-Headers)
- [spirv-tools](https://github.com/KhronosGroup/SPIRV-Tools)
- [vulkan](https://github.com/KhronosGroup/Vulkan-Loader)（Vulkan-Loader）
- [vulkan-header](https://github.com/KhronosGroup/Vulkan-Headers)（Vulkan-Headers）
- [xxhash](https://github.com/Cyan4973/xxHash)

### 字幕、字体与文本

- [fontconfig](https://gitlab.freedesktop.org/fontconfig/fontconfig)
- [freetype2](https://github.com/freetype/freetype)
- [fribidi](https://github.com/fribidi/fribidi)
- [harfbuzz](https://github.com/harfbuzz/harfbuzz)
- [libass](https://github.com/libass/libass)
- [libunibreak](https://github.com/adah1972/libunibreak)
- [uchardet](https://gitlab.freedesktop.org/uchardet/uchardet)

### 图像、网络与基础库

- [brotli](https://github.com/google/brotli)
- [bzip2](https://gitlab.com/bzip2/bzip2)
- [libiconv](https://ftp.gnu.org/pub/gnu/libiconv/)
- [libjpeg](https://github.com/libjpeg-turbo/libjpeg-turbo)（libjpeg-turbo）
- [libpng](https://github.com/glennrp/libpng)
- [libxml2](https://gitlab.gnome.org/GNOME/libxml2)
- [openssl](https://github.com/openssl/openssl)
- [zlib](https://github.com/zlib-ng/zlib-ng)（zlib-ng）
- [zstd](https://github.com/facebook/zstd)

