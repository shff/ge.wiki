## TODO

|             | Mac | iOS | Win | X11 | JS  | Android |
| ----------- | --- | --- | --- | --- | --- | ------- |
| Build + CI  | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Window      | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Timer       | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| 3D Renderer | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Multipass   | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Rendering   | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Audio       | ✅  | ✅  | ⏱ | ⏱  | ⏱  | ⏱      |
| Mouse Pos   | ✅  | ⛔️  | ✅ | ✅  | ✅  | ⛔️      |
| Mouse Click | ✅  | ⛔️  | ✅ | ✅  | ✅  | ⛔️      |
| Mouse Wheel | ⏱  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Mouse Lock  | ⏱  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Keyboard    | ⏱  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Joystick    | ⏱  | ⛔️  | ⏱ | ⏱  | ⛔️  | ⛔️      |
| Touch       | ⛔️  | ⏱  | ⛔️ | ⛔️  | ⏱  | ⏱      |
| Storage     | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Test App    | ✅  | ✅  | ⏱ | ✅  | ✅  | ⏱      |

### References:

 - https://github.com/emscripten-core/emscripten/blob/master/tests/html5_webgl.c
 - https://github.com/Tandaradei/webgpu-wasm/blob/master/external/emscripten/tests/minimal_webgl/webgl.c
 - https://github.com/simonracz/opengl-android/blob/master/jni/main.cpp
 - https://github.com/linroid/steps/blob/d308f22f78f9d60cf3386c6c63771c5ee48562b6/vulkan/android_sample/app/src/main/cpp/android_main.cpp

### Brainstorming:

An opinionated, thin, abstraction layer over Operating System APIs required for games and other interactive applications.

The major difference is it uses Inversion of Control. Rather than exposing an API that is consumed by your application, it expects your application to expose an API to be consumed by it. This hopefully leads to less coupling, less code and apps that are easier to test.

### Interfaces

 - Game state injected in update
   - `Time`: Current time in miliseconds
   - `Mouse State`: Mouse postion and button
   - `Pressed Keys`: Keys which are currently pressed
   - `Events`:
     - `Click`: A click or a touch tap containing position and button used.
     - `Drag`: A delta value showing how much the mouse/finger moved in the frame.
     - `KeyDown/KeyUp`: Changes in key state in the latest frame
 - Mouse options:
   - `Click only`: only allow clicks for the mouse, and "taps" for touch devices.
   - `Click and Drag`: allows normal clicking and tapping, but the user can also hold and drag. Cursor will be hidden and locked during the drag.
   - `Drag only`: Cursor will be always hidden and and locked. Moving will generate a drag event. Tap/click will generate a click event in the center of the screen for mouse.
