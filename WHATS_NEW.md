# What's new in SkSL Lab

## 1.0.0: see AGSL and SkSL shaders next to your code

*First release*

### Live preview

Click ▶ next to `main` in a file or in a Kotlin, JS or TS string. The picture appears next to your code and changes as you type.

Uniforms become sliders and color pickers. You can pause time, restart it and reset the values.

![A liquid glass shader over a dark UI card, next to its Kotlin code](screenshots/1-kotlin-live-preview.png)

It works inside TypeScript strings too:

![An animated silk shader from a TSX file in the preview](screenshots/2-react-native-skia.png)

### A sample card or your own image

A `uniform shader` input shows a sample UI card. Click **Choose image…** to use a PNG, JPEG or WebP of up to 20 MB. **Before / After** compares the result with the source picture.

![The original card on the left and the glass shader on the right of the divider](screenshots/3-before-after.png)

### Copy Uniforms

Copy the values you picked as Kotlin or React Native Skia code.

![Copied setFloatUniform and setColorUniform calls in the Kotlin code](screenshots/4-copy-uniforms.png)

### Free error and uniform checks

Skia marks errors in the editor, and SkSL Lab warns when the code next to the shader misses a uniform or passes the wrong number of values. This works without a license.

![A Skia error in a Kotlin string and a misspelled uniform name, each with its message](screenshots/5-errors-and-uniforms.png)

---

[Watch the 28-second video](https://youtu.be/Kgwxv5IH6Q0) · [Report a problem or suggest an idea](https://github.com/vkomolaev/sksl-lab/issues/new/choose)
