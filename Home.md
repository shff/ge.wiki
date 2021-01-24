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
| Click/Touch | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Drag        | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Drag Lock   | ✅  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Full Lock   | ✅  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Mouse Pos   | ⏱  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Keyboard    | ⏱  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Joystick    | ⏱  | ⛔️  | ⏱ | ⏱  | ⛔️  | ⛔️      |
| Storage     | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Audio Play  | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Audio CB    | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Rendering   | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |

## References:

 - https://github.com/emscripten-core/emscripten/blob/master/tests/html5_webgl.c
 - https://github.com/Tandaradei/webgpu-wasm/blob/master/external/emscripten/tests/minimal_webgl/webgl.c
 - https://github.com/simonracz/opengl-android/blob/master/jni/main.cpp
 - https://github.com/linroid/steps/blob/d308f22f78f9d60cf3386c6c63771c5ee48562b6/vulkan/android_sample/app/src/main/cpp/android_main.cpp
 - [Android Gestures](https://github.com/terryky/android_gles_app/blob/cb44e86e86c8a92fe1cbc3a50cc4a34d3b3553cb/gl2teapot_touch/app/src/main/cpp/main.cpp)
 - [Win32 Fullscreen](https://devblogs.microsoft.com/oldnewthing/20100412-00/?p=14353)
 - https://github.com/jkuhlmann/gainput
 - [X11 Hide Cursor](https://stackoverflow.com/a/664528)

## 🧠 Brainstorming:

An opinionated, thin, abstraction layer over Operating System APIs required for games and other interactive applications.

The major difference is it uses Inversion of Control. Rather than exposing an API that is consumed by your application, it expects your application to expose an API to be consumed by it. This hopefully leads to less coupling, less code and apps that are easier to test.

### 🏞 Scenes and Entities

A `Scene` is a collection of multiple `Entities`. The scene can be 2D or 3D. An `Entity` is an object that exists in a 2D/3D space. An `Entity` will have multiple `Components`. Some examples of components:

 - `Mesh`: The entity contains a 3D mesh, textures and shaders.
 - `Sprite`: The entity has a texture set.
 - `Collider`: The entity can collide with others. (Can this be automatic?)
 - `Rigid Body`: The entity can collide with others but is not affected by gravity. (Can this be automatic?)
 - `Player`: This entity is controlled by the player.
 - `Terrain`: A terrain.
 - `Clickable`: The player can trigger an event in this entity with a mouse click or touch.

### 🖱 Mouse modes

The engine handles camera and raycast-based click detection by itself, so the mouse coordinates are not exposed. The engine just dispatches an event telling which `Entity` was clicked. Clickable `Entities` must have a `Clickable` component. The two last options will also make the camera move.

 - `0. normal` - cursor is visible and free. Clicking or tapping will generate a `clicking` event on target objects. This is useful for mouse/touch centric games.
 - `1. none` - cursor is invisible and locked. Dragging will cause the camera to move. Clicking or tapping on the screen will produce a `clicking` event on the `Player`. If camera is in `follow` mode, then only `clicking` will have an effect. This is useful for first-person games.
 - `2. drag` - cursor acts as in `normal` mode, but when dragging the camera will move like in `none` mode. This is useful for Adventure games.

### ⌨️ Keyboard modes

Those modes affect both keyboard and Joystick:

 - `0. none` - Keyboard and Joystick control is disabled.
 - `1. wasd` - It is possible to use WASD or the joystick to control the `Entity` marked as `Player.

### 🎥 Camera modes

Camera movement is fully handled by the engine.

 - `0. player` - the player must control the camera with mouse or keys. Useful for first-person games.
 - `1. follow` - it can be set to follow an entity. Useful for third-person games and during cutscenes. For cutscenes you can either point it to actors or objects. It is possible to set the camera to follow multiple objects.

It is possible to override the function used to calculate camera position in both modes.

[Reference 1](https://www.youtube.com/watch?v=pdvCO97jOQk)

### 💿 Storage

Storage is decoupled from the game logic. Resource IDs are referenced in a `Scene`, and the engine is responsible for loading and unloading on demand. Resources include models, textures, shaders, music, dialog and sound effects. Loading a new scene triggers the loading mode.

When a full `Scene` requires more memory than available, it should be possible to have `Areas` that trigger loading and unloading dynamically, by proximity. Other than having its own set of models, textures and shaders, `Areas` can also have its own soundtrack, and its own set of effects and dialog.
