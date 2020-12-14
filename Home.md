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

#### Mouse modes

The engine has a built-in camera and raycast-based click detection, so the mouse events are not directly exposed. Clicks are dispatched directly to the entity that was clicked and has the `clickable` component, or to the entity with the `player` component, depending on the mode.

| mode   | cursor  | behavior       | click?    | drag?  |
| ------ | ------- | -------------- | --------- | ------ |
| none   | hidden  | locked         | player    | none   |
| click  | visible | free           | clickable | none   |
| move   | visible | locked         | player    | camera |
| both   | hidden  | lock when drag | clickable | camera |

#### Camera modes

 - `player` - the player must control the camera with mouse or keys.
 - `director` - the game code must control it by itself.
 - `follow` - it can be set to follow an entity.
