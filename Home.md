## TODO

|             | Mac | iOS | Win | X11 | JS  | Android |
| ----------- | --- | --- | --- | --- | --- | ------- |
| Build + CI  | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| App Build   | ✅  | ✅  | ✅ | ✅  | ✅  | ⏱      |
| Window      | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
|Prevent Sleep| ✅  | ⛔️  | ✅ | ⏱  | ⛔️  | ⛔️      |
| Timer       | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| 3D Context  | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| G-Buffer    | ✅  | ✅  | 👨🏻‍💻 | 👨🏻‍💻  | ⏱  | 👨🏻‍💻      |
| Audio Basic | ✅  | ✅  | ✅ | ✅  | ⏱  | ✅      |
| Mouse Pos   | ✅  | ⛔️  | ✅ | ✅  | ✅  | ⛔️      |
| Click/Touch | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Drag        | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Drag Lock   | ✅  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Full Lock   | ✅  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Keyboard    | ⏱  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Joystick    | ⏱  | ⛔️  | ⏱ | ⏱  | ⛔️  | ⛔️      |
| Storage     | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Audio Play  | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Audio CB    | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Rendering   | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |

### References:

 - https://github.com/emscripten-core/emscripten/blob/master/tests/html5_webgl.c
 - https://github.com/Tandaradei/webgpu-wasm/blob/master/external/emscripten/tests/minimal_webgl/webgl.c
 - https://github.com/simonracz/opengl-android/blob/master/jni/main.cpp
 - https://github.com/linroid/steps/blob/d308f22f78f9d60cf3386c6c63771c5ee48562b6/vulkan/android_sample/app/src/main/cpp/android_main.cpp
 - [Android Gestures](https://github.com/terryky/android_gles_app/blob/cb44e86e86c8a92fe1cbc3a50cc4a34d3b3553cb/gl2teapot_touch/app/src/main/cpp/main.cpp)
 - [Win32 Fullscreen](https://devblogs.microsoft.com/oldnewthing/20100412-00/?p=14353)
 - https://github.com/jkuhlmann/gainput
 - [X11 Hide Cursor](https://stackoverflow.com/a/664528)

### Brainstorming:

An opinionated, thin, abstraction layer over Operating System APIs required for games and other interactive applications.

The major difference is it uses Inversion of Control. Rather than exposing an API that is consumed by your application, it expects your application to expose an API to be consumed by it. This hopefully leads to less coupling, less code and apps that are easier to test.

### Ideas

#### Mouse modes

The engine handles camera and raycast-based click detection by itself, so the mouse coordinates are not exposed. The engine just dispatches an event telling which object was clicked, or none if it didn't detect anything. The two last options will make the camera move. Clickable objects must contain the `clickable` component and a `collision` mesh.

 - `0. normal` - cursor is visible and free. Clicking or tapping will generate a `clicking` event on target objects.
 - `1. none` - cursor is invisible and locked. Dragging will cause the camera to move. Clicking or tapping on the screen will produce a global `clicking` event.
 - `2. drag` - cursor acts as in mode `0`, but when dragging the camera will move like in mode `1`.

#### Camera modes

 - `0. player` - the player must control the camera with mouse or keys. Useful for first-person games and 3D adventures games.
 - `1. follow` - it can be set to follow an entity. Useful for third-person games and during cutscenes. For cutscenes you can either point it to actors, objects or invisible objects.

