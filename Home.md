## Feature Matrix

|               | Mac | iOS | Win | X11 | JS  | Android |
| ------------- | --- | --- | --- | --- | --- | ------- |
| Project-Level |     |     |     |     |     |         |
| Build + CI    | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| App Build     | ✅  | ✅  | ✅ | ✅  | ✅  | ⏱      |
| Windowing     |     |     |     |     |     |         |
| Window        | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Fullscreen    | ✅  | ✅  | ✅ | ✅  | ⛔️  | ✅      |
| Prevent Sleep | ✅  | ✅  | ✅ | ✅  | ✅  | ⏱      |
| Timer         | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Events        |     |     |     |     |     |         |
| Click/Touch   | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Mouse Drag    | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Cursor Hide   | ✅  | ⛔️  | ✅ | ✅  | ✅  | ⛔️      |
| Drag Lock     | ✅  | ⛔️  | ✅ | ✅  | ✅  | ⛔️      |
| Full Lock     | ✅  | ⛔️  | ✅ | ✅  | ✅  | ⛔️      |
| Lock on Center| ✅  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Keyboard      | ✅  | ⛔️  | ⏱ | ⏱  | ⏱  | ⛔️      |
| Joystick      | ⏱  | ⛔️  | ✅ | ⏱  | ⛔️  | ⛔️      |
| 3D            |     |     |     |     |     |         |
| 3D Context    | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| G-Buffer      | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| G-Buff Shader | ✅  | ✅  | ⏱ | ⏱  | ⏱  | ⏱      |
| Basic Render  | ✅  | ✅  | ⏱ | ⏱  | ⏱  | ⏱      |
| Basic Shader  | ✅  | ✅  | ⏱ | ⏱  | ⏱  | ⏱      |
| Mesh Load     | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Texture Load  | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| 3D Advanced   |     |     |     |     |     |         |
| OcclusionQuery| ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Shadows       | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Reflection    | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Advanced      |     |     |     |     |     |         |
| Object Click  | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Object Click  | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Sound         |     |     |     |     |     |         |
| Audio Basic   | ✅  | ✅  | ✅ | ✅  | ✅  | ✅      |
| Audio Callback| ✅  | ✅  | ⏱ | ⏱  | ✅  | ⏱      |
| Audio Mixing  | ✅  | ✅  | ⏱ | ⏱  | ⏱  | ⏱      |
| Audio Load    | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| APIs          |     |     |     |     |     |         |
| Events API    | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Draw Call API | ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |
| Audio Play API| ⏱  | ⏱  | ⏱ | ⏱  | ⏱  | ⏱      |

## 🧠 Brainstorming:

Vigier (from VGE, "Video Game Engine") is an opinionated, minimalist library that provides windowing, 3D graphics, controls (mouse, touch, keyboard and joystick), audio and asset loading to games and similar interactive applications. The aim is to provide functionality required by >80% of the games while keeping a simplified codebase and extremely minimal API.

### 🕹🖱⌨️ Control Modes

> TODO: Handle raycast click detection.
>
> TODO: Define Joystick and Keyboard API. So far one of the examples has a "keys pressed" structure, but we need something higher level to match the mouse part.

The engine handles camera and raycast-based click detection by itself, so the mouse coordinates are not exposed. The engine just dispatches an event telling which `Entity` was clicked. Clickable `Entities` must have a `Clickable` component. The two last options will also make the camera move.

|   | Mode  | 🖱 Mouse                              | 🕹 ⌨️ Joy/Key                         | 👾 Uses             |
| - | ----- | ------------------------------------- | -------------------------------------- | ------------------- |
| 0 | Click | Normal. Can click entities            | -                                      | Mouse/touch centric |
| 1 | Move  | Moves the camera. Can click screen    | -                                      | FPS                 |
| 2 | Drag  | Just like mode 0 + drag to move       | -                                      | Adventure Games     |

### 🎥 Camera View and Projection

> TODO: Define how the API will be programmed.
>
> TODO: Define how we'll handle isometric and orthographic modes. At first we'll only support 3D, so those will be done later.

Camera view and projection matrixes are fully handled by the engine. There are three main modes:

|   | Mode   | 🖱🕹⌨️ Control                                       | 👾 Uses                          |
| - | ------ | ----------------------------------------------------- | -------------------------------- |
| 0 | Player | The player must control the camera with mouse or keys | Useful for first-person games    |
| 1 | Follow | Follows one or more entities                          | Third-person games and cutscenes |
| 2 | Custom | Uses a function to determine the camera position      | Side scrollers                   |

[Reference 1](https://www.youtube.com/watch?v=pdvCO97jOQk)

### 🏞 Scenes and Entities

> TODO: Scene format definition, and of course the code to load scenes.
>
> TODO: Define the ECS API, especially the dynamic part. Also define how custom systems/components are programmed and system intercommunication/messaging.

A `Scene` is a collection of multiple `Entities`. The scene can be 2D or 3D. An `Entity` is an object that exists in a 2D/3D space. An `Entity` will have multiple `Components`. Some examples of components:

 - `Mesh`: The entity contains a 3D mesh, textures and shaders.
 - `Sprite`: The entity has a texture set.
 - `Collider`: The entity can collide with others. (Can this be automatic?)
 - `Rigid Body`: The entity can collide with others but is not affected by gravity. (Can this be automatic?)
 - `Player`: This entity is controlled by the player.
 - `Terrain`: A terrain.
 - `Clickable`: The player can trigger an event in this entity with a mouse click or touch.

### Rendering Passes

 - Shadow Pass
 - Reflection Pass
 - Rendering Pass
 - Occlusion Query Pass
 - Final Pass

### 💿 Storage

> TODO: It should be possible to define custom loaders.

Storage is decoupled from the game logic. Resource IDs are referenced in a `Scene`, and the engine is responsible for loading and unloading on demand. Resources include models, textures, shaders, music, dialog and sound effects. Loading a new scene triggers the loading mode.

When a full `Scene` requires more memory than available, it should be possible to have `Areas` that trigger loading and unloading dynamically, by proximity. Other than having its own set of models, textures and shaders, `Areas` can also have its own soundtrack, and its own set of effects and dialog.

Since storage is handled on per-platform basis, the per-platform Rendering and Audio subsystemm communicates directly with the per-platform Storage subsystem. The reason for that is that we don't want to make the client code deal with this. If any manipulation, conversion or decompression is required, the subsystem will call non-platform specific code.

[Usage of Handles](https://floooh.github.io/2018/06/17/handles-vs-pointers.html)

---

## Avoiding common pitfalls in a Game Engine

 - Avoid "premature abstraction" of the OS and 3D API calls. Video games only need a subset of APIs from each operating system and 3D renderer, and the semantics of this subset differ from one operating system or 3D API to another. So, rather than creating an abstract window, an abstract audio system, an abstract input system and and abstract 3D renderer, create instead a single "abstracted low level" layer that handles the everything. This low level can use SDL/GLFW or other API if need be, but this API has to be kept out of the rest of the system at all costs. Keep the interface to this layer as small and nimble as possible.

    Don't expose details unnecessarily. If filesystem, PNG decoding and 3D are system specific, just load the file, convert and pass it to the 3D API in a single method call. A simple API will ensure that porting to new operating systems is easier, it will give you easier debugging points, and will allow you to put more specific assumptions on each layer, such as using different file formats depending on the operating system.

    ```
    // Bad
    var bytes = LowLevelLayer.load("texture.png");
    var bitmap = LowLevelLayer.decodePNG(bytes);
    var textureID = LowLevelLayer.createTextureFromBytes(bitmap);

    // Good
    var textureID = LowLevelLayer.loadTexture("texture.png");
    ```

---

## The Eight Levels of Game Libraries/Engines

### 1. Bare Metal

You code directly against Win32, Cocoa, X11 or any other API platform. This is how a lot of games were made in the 90s, especially console games, although most of them had internal abstractions. There were no ready-made abstractions because there was often no need for multiple platform support. Having the game in another platform required porting.

### 2. Window Library

The next step is having a library that abstracts window handling for computers, creation of 3D contexts, system event handling and sometimes also audio. Those libraries have full abstractions over Operating System APIs, but apps are still programmed in the same way as before: users are still expected to create and destroy windows, handle the event loop and instantiate their 3D rendering library using a procedural interface. The library merely replaces the operating system.

Examples: glfw, SDL, SFML, Allegro.

### 3. Event-driven Libraries

The OS is still abstracted by the library, but using an event-driven interface with inversion of control. Instead of having programmers roll their own event loop, the library handles the loop by itself. The game code only expects events. This is already narrowing the scope of those libraries, since it's only for applications that have an event loop. The API already becomes much smaller. It's doesn't look like a big step code-wise, but conceptually this is where we become less and less like a library and more like a framework/engine.

For implementing game loops, the popular suggestion is the famous [DeWitter's Game Loop](https://dewitters.com/dewitters-gameloop/) article.

Examples: Sokol, Love2D (partially).

### 4. Abstract (and decoupled) 3D Renderer

In the previous example, the responsibility for calling the specific 3D API still falls into the user's hand. This means there's no multi-platform support, and somewhat repeated code. An abstract 3D renderer provides an alternative API that is not only simpler than calling APIs directly, but also often encompasses multiple 3D APIs. The side effect of needing a common interface to abstract over multiple standards means less flexibility, but a simpler, more uniform API. In the end it works fine: most of the customisation today is done using shaders or by using multiple passes.

It is also a good idea to have the renderer be completely decoupled, by having a [Rendering Queue](http://realtimecollisiondetection.net/blog/?p=86) instead of having the game code call the renderer directly. Not only this is a better architecture, because of the separation, but having a render queue allows various optimisations and techniques: material reuse, translucency, automating the shadow pass, independent profiling of the render calls, among other things.

Examples: Type 2 Libraries + BGFX/Sokol GFX/Irrlicht.

### 5. Code-centric Engines

Here we add higher-level abstractions and more conventions. We standardise things like Window Sizes, Timers, Mouse/Touch/Keyboard/Joystick control, the Render loop, Audio Playback, Storage, Collision, Math, Physics and sometimes even AI and Network. This is where we no longer call something a library. We start encoding more assumptions into the code and API. Some things become easier, others become harder. New APIs are added, but the game programmer still has to handle the wire-up of the scene. The user might still have global `Update` and `Render` events in which they're expect to iterate over Scene Objects, but the Scene Objects themselves are already higher level and easy to iterate.

Examples: Cocos2D, Irrlicht, Panda, Ogre.

### 6. Entities and Components

In the previous examples, we perhaps owned event loop ourselves. Or maybe had a single "Load" event on load, and a single "Update" or "Draw" event per frame. Here, however, we have the concept of Entities, and each one is responsible for loading, updating and even drawing itself. Entities can be self-contained, often being a class that knows how to self-update and self-render based on parameters. However their code can also be split via composition, by using *Components*, which are dynamically attached to entities to provide functionality. Components can have both data and code together, so they are self contained. For cases where you need to apply code to multiple components, ECS introduces *Systems*, which decouple the code from the data. One system can affect more than one kind of component.

Depending on the engine you'll probably have Systems for rendering, positioning, physics, parenting, etc, rather than having to implementing them from scratch.

Examples: Bevy, Type 4 Libraries + ECS Framework.

### 7. Data-Centric Engine

As soon as higher level abstractions start to appear in the rendering phase, we'll notice that we'll do a lot of repeated work just to have a run-off-the-mill scene. Models can be loaded, but they still have to be placed and made interactive by code. Also, a lot of art-centric stuff has to go trough programmers. If ECS is being used, there's still the need to setup complex entities with multiple components. The obvious solution for that is having Serialisation of Scenes or Entities/Components. This works quite well, and decouples the work of developers and artists. Defining a custom format is often required (especially if serialising ECS entities), but there are formats available for defining scenes.

Examples: any of the above (with Scene serialisation)

### 8. High-level Engine

We no longer have to create objects by hand or loop over objects to issue render calls ourselves.

The Declarative Scene Format from before also opens the door for having a Scene Editor.

Examples: Unity3D, Unreal, Godot.

## References:

 - [WebGL Deferred Rendering](https://github.com/tsherif/webgl2examples/blob/master/deferred.html)
 - [Win32 Fullscreen](https://devblogs.microsoft.com/oldnewthing/20100412-00/?p=14353)
 - [X11 Hide Cursor](https://stackoverflow.com/a/664528)
 - [Joystick library](https://github.com/jkuhlmann/gainput)
 - [Joysticks in macOS](https://www.gamedev.net/forums/topic/608680-mac-os-x-help-detecting-joysticks-with-iokit/)
 - [Android Native](https://github.com/simonracz/opengl-android/blob/master/jni/main.cpp)
 - [Android Native 2](https://github.com/linroid/steps/blob/d308f22f78f9d60cf3386c6c63771c5ee48562b6/vulkan/android_sample/app/src/main/cpp/android_main.cpp)
 - [Android Gestures](https://github.com/terryky/android_gles_app/blob/cb44e86e86c8a92fe1cbc3a50cc4a34d3b3553cb/gl2teapot_touch/app/src/main/cpp/main.cpp)
 - [Disabling Windows Key](https://docs.microsoft.com/en-us/windows/win32/dxtecharts/disabling-shortcut-keys-in-games)
 - [Skeletal Animation in Shaders with Quaternions](https://www.khronos.org/opengl/wiki/Skeletal_Animation)

### Android post-build

```bash
  echo '''<?xml version="1.0" encoding="utf-8"?>
  <manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.example.vigier">
    <uses-sdk android:minSdkVersion="21" />
    <application android:hasCode="false" android:debuggable="true">
      <activity android:name="android.app.NativeActivity" android:configChanges="keyboardHidden">
        <meta-data android:name="android.app.lib_name" android:value="libvigier" />
      </activity>
    </application>
  </manifest>''' > ./AndroidManifest.xml
  /usr/local/lib/android/sdk/build-tools/30.0.3/aapt package -M ./AndroidManifest.xml -I /usr/local/lib/android/sdk/platforms/android-30/android.jar -F ./target/${{ matrix.platform.target }}/release/vigier.apk
  /usr/local/lib/android/sdk/build-tools/30.0.3/aapt add ./target/${{ matrix.platform.target }}/release/vigier.apk ./lib/${{ matrix.platform.abi }}/libvigier.so
```

```rust

    //
    // Rust Compilation
    //

    let cargo = env::var("CARGO").unwrap_or_else(|_| "cargo".into());

    // Set Cargo Options
    let mut args = vec![];
    args.push("rustc".to_string());
    args.push("--lib".to_string());
    if mode == "release" {
        args.push("--release".to_string());
    }
    args.push(format!("--target={}", target));
    args.push("--".to_string());
    args.push("--crate-type=cdylib".to_string());

    // Add Cargo environment variables
    let mut envs = std::collections::HashMap::new();
    if target.contains("-linux-android") {
        let target2 = &target.replace("-", "_").to_uppercase();
        envs.insert(format!("CARGO_TARGET_{}_LINKER", target2), &ndk_linker);
    }

    // Run Cargo
    Command::new(cargo.clone()).envs(envs).args(args).status()?;

```
