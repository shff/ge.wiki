## TODO

|             | Mac | iOS | Win | X11 | JS  | Android |
| ----------- | --- | --- | --- | --- | --- | ------- |
| Build + CI  | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Window      | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Timer       | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| 3D Renderer | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| G-Buffer    | 👨🏻‍💻  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Rendering   | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Mouse Pos   | ✅  | ⛔️  | ✅ | ✅  | ✅  | ⛔️      |
| Mouse Click | ⏱  | ⛔️  | ✅ | ✅  | ✅  | ⛔️      |
| Mouse Drag  | ⏱  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Mouse Wheel | ⏱  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Mouse Lock  | ⏱  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Keyboard    | ⏱  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Joystick    | ⏱  | ⛔️  | ⏱ | ⏱  | ⛔️  | ⛔️      |
| Touch       | ⛔️  | ⏱  | ⛔️ | ⛔️  | ⏱  | ⏱      |
| Touch Drag  | ⛔️  | ⏱  | ⛔️ | ⛔️  | ⏱  | ⏱      |
| Audio Basic | ✅  | ✅  | ⏱ | ⏱  | ⏱  | ⏱      |
| Audio Play  | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Audio CB    | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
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

#### Mouse modes

The engine handles camera and raycast-based click detection by itself, so the mouse coordinates are not exposed. The engine just dispatches an event telling which object was clicked, or none if it didn't detect anything. The two last options will make the camera move. Clickable objects must contain the `clickable` component and a `collision` mesh.

 - `click` - cursor is visible and free. Click events contain the clicked object.
 - `move` - cursor is visible and locked. Click events will be empty. Dragging will cause the camera to move, unless the camera is in `follow` mode.
 - `both` - cursor is visible and free, except when dragging. Click events contain the clicked object. Dragging will cause the camera to move, unless the camera is set to `follow`.

#### Camera modes

 - `player` - the player must control the camera with mouse or keys. Useful for first-person games and 3D adventures games.
 - `follow` - it can be set to follow an entity. Useful for third-person games and during cutscenes. For cutscenes you can either point it to actors, objects or invisible objects.

## README

### FAQ

#### What's the difference between GE and SDL, GFLW, SFML, Raylib and Sokol?

They are libraries, while GE is a framework.