# three.js render starter

One scene, two renders. A single HTML file that shows what the render stack in the car wash demo actually changes.

**Live:** https://bothanout.github.io/threejs-render-starter/

## What it does

The scene is fixed: a metal torus knot, a glowing ring, two emissive orbs, a few boxes, one floor. The toggle switches between:

- **Plain**: `MeshStandardMaterial`, a few lights, no environment, no shadows, no post. `renderer.render(scene, camera)`.
- **Full stack**: ACES tone mapping, PMREM environment, soft shadows, `EffectComposer` with `UnrealBloomPass`, `OutputPass` and a grain pass.

Press **Space** or use the buttons. `?mode=plain` and `?mode=full` set the start state. `?ui=0` hides the side panel.

## The five lines

1. `renderer.toneMapping = THREE.ACESFilmicToneMapping; renderer.toneMappingExposure = 1.0;`
2. `scene.environment = pmrem.fromScene(new RoomEnvironment(), 0.04).texture;`
3. `renderer.shadowMap.enabled = true;` plus `castShadow` / `receiveShadow` on the light and meshes.
4. `EffectComposer` + `RenderPass` + `UnrealBloomPass` + `OutputPass`.
5. `composer.render()` in the loop instead of `renderer.render()`.

## Run it

Open `index.html` from a local server, for example:

```
python3 -m http.server 8000
```

Opening the file with `file://` will not work, because ES module imports need http.

## Notes

- three.js `0.187.0` from jsDelivr, ES modules, no build step.
- No models or textures are downloaded. Only primitives, so there is nothing to license.
- Bloom only shows on the emissive parts. Metal stays dark until line 2 gives it something to reflect, which is the whole point of the comparison.
