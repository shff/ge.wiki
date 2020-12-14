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

### Ideas

 - There are four mouse behaviors:
   - `none` hides the cursor.
   - `click` is for cursor-based games. The engine has built-in raycast-based click detection. Game entities must use the `clickable` component to receive clicks. This component also requires a `collision` component. It can be used for both clicking and as a target for shooting.
   - `move` hides and locks the cursor and uses the delta to move the active camera, if the camera is in `player` mode.
   - `both` allows clicking but also allows the user to drag the camera.
 - There are three camera modes:
   - `player`, `director` and `follow`.
   - In `player`, the player must control the camera with mouse or keys.
   - In `director` the game code must control it by itself.
   - In `follow` it can be set to follow an entity.
