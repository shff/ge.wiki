## TODO

|             | Cocoa | iOS | Win32 | X11 | Android | Emscripten | Wayland |
| ----------- | ----- | --- | ----- | --- | ------- | ---------- | ------- |
| Build + CI  | ✅    | ✅  | ✅   | ✅  | ✅      | ✅        | ⏱      |
| Window      | ✅    | ✅  | ✅   | ✅  | ⏱      | ✅        | ⏱      |
| Timer       | ✅    | ✅  | ✅   | ✅  | ⏱      | ✅        | ⏱      |
| 3D Renderer | ✅    | ✅  | ✅   | ✅  | ⏱      | ✅        | ⏱      |
| Multipass   | ⏱    | ⏱  | ⏱   | ⏱  | ⏱      | ⏱        | ⏱      |
| Rendering   | ⏱    | ⏱  | ⏱   | ⏱  | ⏱      | ⏱        | ⏱      |
| Audio       | ⏱    | ⏱  | ⏱   | ⏱  | ⏱      | ⏱        | ⏱      |
| Mouse Pos   | ✅    | ⛔️  | ✅   | ✅  | ⛔️      | ✅        | ⏱      |
| Mouse Click | ✅    | ⛔️  | ✅   | ✅  | ⛔️      | ✅        | ⏱      |
| Mouse Wheel | ⏱    | ⛔️  | ⏱   | ⏱  | ⛔️      | ⏱        | ⏱      |
| Touch       | ⛔️    | ⏱  | ⛔️   | ⛔️  | ⏱      | ⏱        | ⛔️      |
| Keyboard    | ⏱    | ⛔️  | ⏱   | ⏱  | ⛔️      | ⏱        | ⏱      |
| Joystick    | ⏱    | ⏱  | ⏱   | ⏱  | ⏱      | ⏱        | ⏱      |
| Test App    | ✅    | ✅  | ⏱   | ✅  | ⏱      | ⏱        | ⏱      |

References:
 - https://github.com/emscripten-core/emscripten/blob/master/tests/html5_webgl.c
 - https://github.com/Tandaradei/webgpu-wasm/blob/db11728acb846e871e4bbe424f4c3de5c84e6fe0/external/emscripten/tests/minimal_webgl/main.cpp
