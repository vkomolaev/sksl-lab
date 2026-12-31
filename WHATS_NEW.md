# What's new in SkSL Lab

## 1.0.0: see AGSL and SkSL shaders next to your code

*First release*

### Live preview

Click ▶ next to `main` in a file or in a Kotlin, JS or TS string. The picture appears next to your code and changes as you type.

Uniforms become sliders and color pickers. You can pause time, restart it and reset the values.

![An animated shader from a TSX file in the preview](screenshots/2-preview-in-tsx.png)

### A sample card or your own image

A `uniform shader` input shows a sample UI card. Click **Choose image…** to use a PNG, JPEG or WebP of up to 20 MB. **Before / After** compares the result with the source picture.

![A glass lens shader over the sample UI card, with sliders for its uniforms](screenshots/1-preview-sample-card.png)

### Copy Uniforms

Copy the values you picked as Kotlin or React Native Skia code.

### Free error and uniform checks

Skia marks errors in the editor, and SkSL Lab warns when the code next to the shader misses a uniform or passes the wrong number of values. This works without a license.

![An unknown name in a shader and a missing uniform in a TSX file](screenshots/3-errors-and-uniforms.png)

---

[Report a problem or suggest an idea](https://github.com/vkomolaev/sksl-lab/issues/new/choose)
