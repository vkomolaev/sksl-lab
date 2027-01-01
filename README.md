# SkSL Lab for JetBrains IDEs

See your AGSL or SkSL shader run while you write it, right next to your Kotlin or TypeScript code and without rebuilding the app. For Jetpack Compose, Kotlin Multiplatform and React Native Skia.

Highlighting, completion, Skia errors, uniform checks and `Tools | Check Skia Support` are free. The live preview requires a paid license, with a free 7-day trial.

**[Coming soon to JetBrains Marketplace](https://plugins.jetbrains.com/plugin/38078-sksl-lab)**

[![A liquid glass shader over a dark UI card, next to its Kotlin code](screenshots/1-kotlin-live-preview.png)](https://youtu.be/Kgwxv5IH6Q0)

*Click ▶ next to `main`, then change the code or move the sliders: the picture follows. [Watch the 28-second video](https://youtu.be/Kgwxv5IH6Q0).*

**[See what's in 1.0 with screenshots](WHATS_NEW.md)**

> [!NOTE]
> This repository is for documentation and bug reports. It does not contain the plugin's source code. Found a bug or have an idea? [Open an issue](https://github.com/vkomolaev/sksl-lab/issues/new/choose).

## Features

- **Live preview:** click ▶ next to `main`. The picture updates as you type, and uniforms become sliders and color pickers. For `uniform shader`, use a sample UI card or your own image.
- **Before / After and Copy Uniforms:** compare the result with the source picture, then copy the values as Kotlin or React Native Skia code.
- **Skia errors:** the Skia bundled with your IDE marks errors in the exact place, in files and inside strings.
- **Uniform checks:** a warning when `setFloatUniform` and similar calls, or `<Shader uniforms={{ … }}>`, do not match the shader in the same file.
- **Editing:** highlighting, completion and line indents.

<details>
<summary>See more screenshots</summary>

![The original card on the left and the glass shader on the right of the divider](screenshots/3-before-after.png)

![Copied setFloatUniform and setColorUniform calls in the Kotlin code](screenshots/4-copy-uniforms.png)

![An animated silk shader from a TSX file in the preview](screenshots/2-react-native-skia.png)

![A Skia error in a Kotlin string and a misspelled uniform name, each with its message](screenshots/5-errors-and-uniforms.png)

</details>

## Requirements

- Android Studio, WebStorm or IntelliJ IDEA 2026.2 or newer. Rider is not supported. Tested on macOS (Apple Silicon) and Windows 10 (x64); not yet tested on Linux.
- In WebStorm and IntelliJ IDEA 2026.3: the bundled **Compose UI** plugin enabled, because it contains Skia.
- In Android Studio: the **JetBrains Marketplace Licensing** plugin for the preview.

## Getting started

1. Install SkSL Lab in **Settings | Plugins** and restart the IDE if it asks.
2. Run **Tools | Check Skia Support** to see whether the preview works in your IDE. No license needed.
3. Android Studio only: install **JetBrains Marketplace Licensing** in **Settings | Plugins** and restart. Android Studio doesn't include it, and the trial needs it.
4. Open a file with a shader, for example this one. In Kotlin, for Jetpack Compose:

   ```kotlin
   val shader = RuntimeShader("""
       uniform float iTime;
       uniform float2 iResolution;

       half4 main(float2 p) {
           half3 wave = half3(cos(iTime + p.xyx / iResolution.xyx * 6.0 + float3(0.0, 2.0, 4.0)));
           return half4(0.5 + 0.5 * wave, 1.0);
       }
   """)
   ```

   In TSX, for React Native Skia:

   ```tsx
   import { Canvas, Fill, Shader, Skia } from '@shopify/react-native-skia';

   const effect = Skia.RuntimeEffect.Make(`
     uniform float iTime;
     uniform float2 iResolution;

     half4 main(float2 p) {
       half3 wave = half3(cos(iTime + p.xyx / iResolution.xyx * 6.0 + float3(0.0, 2.0, 4.0)));
       return half4(0.5 + 0.5 * wave, 1.0);
     }
   `)!;

   export const Waves = () => (
     <Canvas style={{ width: 256, height: 256 }}>
       <Fill>
         <Shader source={effect} uniforms={{ iTime: 0, iResolution: [256, 256] }} />
       </Fill>
     </Canvas>
   );
   ```

5. Click ▶ next to `main`. The first time, the IDE offers the free 7-day trial; you can also activate a license there.

## FAQ

### My shader is not highlighted

These are found without a mark: `RuntimeShader(…)`, `RuntimeEffect.makeForShader(…)` and `@Language("AGSL")` in Kotlin, `Skia.RuntimeEffect.Make(…)` and the `` sksl`…` `` and `` agsl`…` `` tags in JS and TS. Put `/* agsl */` or `/* sksl */` before any other string. Constants from other files are not followed: mark the string itself.

### Which inputs are filled in automatically?

Both the name and the type must match:

| Value | Names | Types |
| --- | --- | --- |
| Time in seconds | `iTime`, `uTime`, `u_time`, `time` | `float` |
| Picture size | `iResolution`, `uResolution`, `resolution`, `size`, `uSize` | `float2`; `iResolution` also `float3` |
| Mouse position | `iMouse`, `uMouse`, `pointer`, `uPointer`, `touch` | `float2` |

The panel lists what it filled in under **Auto inputs**.

### There are no errors in a broken shader

Hover over the shader. If it says **Not checked**, the reason is there: for example, a part of the text is known only at runtime.

With AGSL Tools enabled, errors in `.agsl` files are off by default. Turn them on in **Settings | Tools | SkSL Lab**.

### There is no preview at all

Run **Tools | Check Skia Support** and attach the report to your issue. If it says `UNAVAILABLE`, enable **Compose UI** in **Settings | Plugins** and restart the IDE.

### My shader looks different on a phone

Shaders are compiled and drawn by the Skia of your IDE. The version on a phone can differ.

## Limitations

- The preview draws on the CPU. It refuses shaders that are too heavy and lowers the resolution of slow ones.
- The preview does not draw color filters and blenders, and does not support matrix uniforms, integer arrays or arrays longer than 16. Their Skia errors are still shown.

## Privacy

Shaders are compiled and drawn on your computer. The plugin itself makes no network requests and sends no telemetry. If the plugin crashes or freezes the IDE, the IDE can send an error report to JetBrains Marketplace, where the plugin's author can read it. The report contains a stack trace or thread dumps and the OS, IDE and plugin versions. It is sent automatically only if you enabled automatic error reports in the IDE; otherwise the IDE asks you first.

## License

SkSL Lab is free to install. The preview needs a paid license:

| Feature | Free | Paid |
| --- | :-: | :-: |
| Highlighting and completion | ✓ | ✓ |
| Skia errors | ✓ | ✓ |
| Uniform checks | ✓ | ✓ |
| **Check Skia Support** | ✓ | ✓ |
| Live preview with Before / After and Copy Uniforms | – | ✓ |

The plugin is covered by its [End User License Agreement](EULA.md).

## Report a problem or suggest an idea

[Open an issue](https://github.com/vkomolaev/sksl-lab/issues/new/choose). For a bug, include:

- your IDE and plugin versions
- the report from **Tools | Check Skia Support**
- a small shader that shows the problem

Issues are public, so please remove private code.

## More shader plugins

Working with other shaders too? See the other plugins by the same author:

- **[Shader Web](https://github.com/vkomolaev/shader-web)**: GLSL for WebGL, three.js and React Three Fiber
- **[WGSL Lab](https://github.com/vkomolaev/wgsl-lab)**: WGSL fragment and compute shaders for WebGPU

For MDX files, there is also [MDX Editor for WebStorm](https://github.com/vkomolaev/mdx-editor).
