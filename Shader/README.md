<details>
  
<summary>

> # SHADER ESSAY

</summary>

<details>

<summary>

## Language
---

</summary>

This is coded in 1 specific shader language: WGSL (**W**eb**G**pu **S**hader **L**anguage)
Docs for that can be found with URL below, that is its own seperate subject and even idk how it works entirely just yet
`webgpufundamentals.org/webgpu/lessons/webgpu-wgsl.html`
Those are best docs i could find, but be aware there are multiple docs so if you find better alternatives let me know
for now ill leave rough understanding here and summary from above here

Now this isnt the only thing used, bloxd also has callbacks in the sense that bloxd calls apon these for usage
Those will be listed below
but first, file structure
- Structure
```js
MyShader/
  pack.json
  someName.wgsl
  someOtherName.wgsl
  whateverYouWant.wgsl
  ...
```
- Pack.json
```js
{
    "apiVersion": 5,
    "name": "My Pack"
    "author": "optional name"
}
```
apiVersion must be 5
name can be whatever you want
author is optional

NOTES ON FINDINGS which differ from SPECS:
- Bloxd's shader compiler supports pointers to mutable function-local variables, struct members, array elements, nested members, and whole composite values.
- Pointers can be stored in let variables, forwarded between functions, dereferenced for reading and writing, and used to mutate the original storage.
- Pointer-to-pointer storage and first-class function references have not been demonstrated; the tested forms are rejected by the compiler.

note from dev before we begin
```wgsl
// The Bloxd shader pack API, apiVersion 5. Read-only, prepended to all packs.

// These functions return the same value for the entire frame.
```

</details>

<details>

<summary>

### `> Consts`
  
</summary>

```wgsl
const bloxdPi: f32 = 3.1415926535898;
const bloxdTau: f32 = 6.2831853071796;

// Blocks along each side of a chunk.
const bloxdChunkSize: i32 = 32;

// Texels along each side of the cloud texture.
const bloxdCloudTextureSize: i32 = 512;
```
  
</details>

<details>

<summary>

### `> Macros`

</summary>

these are toggles in your code, based on how and where its used, will alter your code and or api as well
```wgsl
BLOXD_STRICT // "use strict" of shaders, prevent stuff like `discard;` from being used
BLOXD_ALPHA // is shader accepting alpha values
//they are either defined or not
//parse directive exists and are used like so

#ifdef MACRO
  // runs code inside here if `MACRO` is defined
#else
  // runs code inside here if `MACRO` isnt defined
#endif
// similar structure to if(...){...}else{...} in JS

//#ifndef //if NOT defined, the negation of ifdef
```

</details>

<details>

<summary>

### `> Struct`

</summary>

These can be thought as types
```wgsl
// === INTERNAL ===

struct BloxdPackInputs {
    seconds: f32,
    lit: u32,
    renderOffset: vec3i,
    sunDirection: vec3f,
    eyePosition: vec3f,
    shadowDirection: vec3f,
}
@group(3) @binding(0) var<uniform> bloxdPackInputs: BloxdPackInputs;
@group(3) @binding(14) var bloxdNoiseTexture: texture_2d<f32>;
@group(3) @binding(15) var bloxdNoiseSampler: sampler;

// === EXTERNAL ===

// What kind of block, item or lifeform a face is. Any number of flags may be
// set, possibly even none. For example, sandstone is sand and rock.
struct BloxdFlags {
    opaque: bool,     // Opaque blocks, i.e. full cubes with no gaps or holes.
    emissive: bool,   // Blocks that emit light, e.g. lava and glowing ores.
    vegetation: bool, // Leaves, grass blocks and leafy plants, e.g. tall grass.
    dirt: bool,       // Soil, grass blocks included. Rocky Dirt is rock too.
    sand: bool,       // Sand, Red Sand and every sandstone, which is rock too.
    rock: bool,       // Stone variants, and more, e.g. gravel, ores and magma.

    // Drawn as block models, so never part of terrain or flagged as opaque.
    slab: bool,       // Half blocks.
    stairs: bool,     // Stairs and corner stairs.
    flat: bool,       // Planes, e.g. tall grass, flowers, crops and cobwebs.

    placed: bool,     // Blocks placed as part of chunks. Not items or vehicles.
    held: bool,       // Items in a hand, in first or third person.
    dropped: bool,    // Dropped items, on the ground, on a belt or in a pipe.
    thrown: bool,     // Items in flight, e.g. snowballs, arrows and rockets.

    lifeform: bool,   // Players, mobs and NPCs. Includes armour and cosmetics.

    // Added last. Packs can't construct BloxdFlags, so no pack depends on the order.
    flowing: bool,    // Flowing or falling water and lava, not sources or still water.
}

struct BloxdVertexIn {
    position: vec3f,      // Render position.
    normal: vec3f,        // Unit vector pointing away from the face.
    localPosition: vec3f, // A model's local coordinates. 0 for terrain/liquid.
    flags: BloxdFlags,    // What kind of block, item or lifeform.
}

struct BloxdVertex {
    position: vec3f,      // The render position output. Normals don't change.
}

struct BloxdSurfaceIn {
    colour: vec3f,        // RGB colour = texture * tint * ambient occlusion.
    alpha: f32,           // Opacity.

    // Enchanted items and armour only, all 0 for anything else.
    enchantTier: u32,     // 1-5 for Tier 1-5.
    enchantColour: vec4f, // RGB enchant colour, and its animated alpha.
    enchantSpeed: f32,    // How fast the pattern moves, faster at higher tiers.

    // Players and mobs only, 0 for anything else: RGB overlay colour, e.g. the
    // red flash when hurt, and its alpha. bloxdLitColour mixes it into colour.
    overlayColour: vec4f,

    // These mean the same as in BloxdVertexIn, after the vertex hook.
    position: vec3f,      // Render position.
    normal: vec3f,        // Unit vector pointing away from the face.
    localPosition: vec3f, // A model's local coordinates. 0 for terrain/liquid.
    flags: BloxdFlags,    // What kind of block, item or lifeform.

    // These are all 0 if the face has no texture. Most models use textureId 0.
    textureId: u32,       // This face's texture. Compare with bloxdTextureId*.
    textureRotation: u32, // Quarter turns clockwise, which bloxdTexel applies.
    uv: vec2f,            // The texture spans 0-1. fract(uv) is drawn.
    mipLevel: f32,        // Texture mipmap level. 0 = full size, 1 = half, etc.
}

struct BloxdSurface {
    colour: vec3f,        // RGB colour output.
#ifdef BLOXD_ALPHA
    alpha: f32,           // Opacity output.
#endif
    emission: vec3f,      // Emissive RGB, added after lighting, before fog.
    enchantColour: vec4f, // Enchant output, mixed in by bloxdLitColour.
    overlayColour: vec4f, // Overlay output, mixed in by bloxdLitColour.
}

// blockLight, skyLight and heldLight are 0-1, from the 0-15 light levels on an
// ease-out curve, e.g. 6->0.45, 12->0.92. They all exclude ambientLightColour.
// bloxdLitColour lights a surface from these as the engine does.
struct BloxdLightIn {
    litColour: vec3f,  // Lit and enchanted RGB colour, before emission and fog.
    directional: f32,  // Summed Lambert from directional lights; 0 if none.
    diffuse: vec3f,    // The material's RGB response to directional light.
    emissive: vec3f,   // The material's RGB glow, added to directional light.
    ambient: vec3f,    // RGB ambient colour, added to directional light.
    blockLight: vec3f, // RGB block light; 0 when !bloxdLit().
    skyLight: f32,     // Sky light; 1 when !bloxdLit().
    ambientLightColour: vec3f, // Minimum RGB light; 1 when !bloxdLit().
    skyLightColour: vec3f, // RGB colour of skyLight; 1 when !bloxdLit().
    heldLight: vec3f,  // RGB held light; 0 when !bloxdLit() or no light held.
    fogColour: vec3f,  // The game's RGB fog colour; 0 when the game has no fog.
    fogAlpha: f32,     // 0 = no fog, 1 = only fogColour.

    // These are the same as in BloxdSurfaceIn.
    position: vec3f,      // Render position.
    normal: vec3f,        // Unit vector pointing away from the face.
    localPosition: vec3f, // A model's local coordinates. 0 for terrain/liquid.
    flags: BloxdFlags,    // What kind of block, item or lifeform.
    textureId: u32,       // This face's texture. Compare with bloxdTextureId*.
    textureRotation: u32, // Quarter turns clockwise, which bloxdTexel applies.
    uv: vec2f,            // The texture spans 0-1. fract(uv) is drawn.
    mipLevel: f32,        // Texture mipmap level. 0 = full size, 1 = half, etc.
}

struct BloxdLight {
    colour: vec3f, // Final RGB colour, emission and fog included.
}

struct BloxdOpaqueBehind {
    hit: bool,       // False where nothing opaque is behind (sky).
    position: vec3f, // The render position; 0 when !hit.
    distance: f32,   // From the camera; 0 when !hit.
}

struct BloxdSkyIn {
    position: vec3f,       // A render position on the Earth sky, far away.
    direction: vec3f,      // Unit vector from the camera towards position.
    screenPosition: vec2f, // This pixel, in pixels from the top left.

    // The game's settings for the Earth sky, which bloxdDefaultSkyLight reads.
    luminance: f32,        // Exposure, above 0: lower is brighter.
    turbidity: f32,        // Haze: higher is hazier.
    rayleigh: f32,         // Air scattering: higher is more saturated.
    yCameraOffset: f32,    // Blocks below the camera the sky is seen from.
    tint: vec3f,           // RGB colour the sky is multiplied by.

    // Drawn over the sky after this hook, in order: fog, then the day/night
    // cycle's stars, then its sun and moon. Opacities are 0 when hidden.
    fogColour: vec3f,      // The game's RGB fog colour; 0 when it has no fog.
    fogAlpha: f32,         // 0 = no fog, 1 = only fogColour.
    sunOpacity: f32,
    moonOpacity: f32,
    starOpacity: f32,

    // The game's light colours, as BloxdLightIn has them on lit blocks.
    skyLightColour: vec3f,     // RGB colour of skyLight; 1 when !bloxdLit().
    ambientLightColour: vec3f, // Minimum RGB light; 1 when !bloxdLit().
}

struct BloxdSky {
    colour: vec3f, // RGB colour output, before fog and dithering.
}
```

</details>

<details>

<summary>

### `> Api`

</summary>
  
you call these functions to see what bloxd would do, from there you can edit that result
```wgsl
// === HELPER API ===

// These functions return the same value for the entire frame.

// The camera's render position.
fn bloxdEyePosition() -> vec3f {
    return bloxdPackInputs.eyePosition;
}

// Integer distance, in blocks: render position + this offset = world position.
// Changes as the player travels, so render positions stay close to 0,0,0.
// See bloxdWorldPosition for one way to use it.
fn bloxdRenderOffset() -> vec3i {
    return bloxdPackInputs.renderOffset;
}

// The unit vector towards the sun, in world orientation; 0 when there's no sun.
// It's below the horizon (y < 0) at night. The moon is always opposite it.
fn bloxdSunDirection() -> vec3f {
    return bloxdPackInputs.sunDirection;
}

// The unit vector for bloxdShadow's light direction, in world orientation.
// From the sun by day (or skybox), and the moon by night. Never points upwards.
fn bloxdShadowDirection() -> vec3f {
    return bloxdPackInputs.shadowDirection;
}

// Seconds since the page loaded. As an f32, it has sub-millisecond precision
// for the first 4.5 hours. Get a recurring timer using bloxdSeconds() % period.
fn bloxdSeconds() -> f32 {
    return bloxdPackInputs.seconds;
}

// Whether block and sky lighting is on. When it's off, BloxdLightIn's
// blockLight and heldLight are 0, and its skyLight and light colours are 1.
fn bloxdLit() -> bool {
    return bloxdPackInputs.lit != 0u;
}

// Convert a render position to a world position, with possible f32 inaccuracy.
fn bloxdWorldPosition(position: vec3f) -> vec3f {
    return position + vec3f(bloxdRenderOffset());
}

// The value the pack's bloxdCloudTexture hook gave this texel of the cloud
// texture, which wraps. It's baked once: to move a pattern, offset the texels
// you read. For no seam, the hook must repeat every bloxdCloudTextureSize too.
fn bloxdCloudTexel(texel: vec2i) -> f32 {
    return textureLoad(bloxdSkyCellTexture, texel & vec2i(511), 0).x;
}

// The signed distance, in texels, from a texel to the nearest of the other
// kind (bloxdCloudTexture's values above 0 are one kind, the rest the other;
// NaN may count as either), as the larger of |dx| and |dy|: negative from a
// texel above 0, -1 or 1 beside an edge, capped at 16 either way. 0 where the
// engine couldn't work it out.
fn bloxdCloudSignedDistance(texel: vec2i) -> f32 {
    let r = textureLoad(bloxdSkyCellReachTexture, texel & vec2i(511), 0);
    let near = min(min(abs(r.x), abs(r.y)), min(abs(r.z), abs(r.w)));
    return select(near, -near, r.x < 0.0);
}

// bloxdCloudSignedDistance counting only the texels ahead: those in the
// quarter direction's signs point into, its edges along x and y included (a 0
// in direction counts as negative). From a texel where it's r, a march that
// way, one texel along x or y at a time, can skip its next |r| - 1 steps.
fn bloxdCloudSignedDistanceAhead(texel: vec2i, direction: vec2f) -> f32 {
    let r = textureLoad(bloxdSkyCellReachTexture, texel & vec2i(511), 0);
    let ahead = select(r.yw, r.xz, direction.x > 0.0);
    return select(ahead.y, ahead.x, direction.y > 0.0);
}

// Apply this fragment's fog to colour, as the engine does.
fn bloxdApplyFog(colour: vec3f, light: BloxdLightIn) -> vec3f {
    return mix(colour, light.fogColour, light.fogAlpha);
}

// How the face's material and angle light it: directional light on its
// diffuse colour, plus its emissive and ambient terms, clamped to 0-1.
fn bloxdShading(light: BloxdLightIn) -> vec3f {
    let diffuse = light.directional * light.diffuse;
    return saturate(diffuse + light.emissive + light.ambient);
}

// The world's light at this fragment: the brightest of block, sky and held
// light, none below ambientLightColour.
fn bloxdWorldLight(light: BloxdLightIn) -> vec3f {
    let ambientLight = light.ambientLightColour;
    let blockLight = ambientLight + light.blockLight * (1.0 - ambientLight);
    let skyLight = mix(ambientLight, light.skyLightColour, light.skyLight);
    let heldLight = ambientLight + light.heldLight * (1.0 - ambientLight);
    return max(max(blockLight, skyLight), heldLight);
}

// The surface's colour lit as the engine does, before emission and fog:
// mixed with overlayColour, then bloxdShading, then mixed with
// enchantColour, then bloxdWorldLight.
fn bloxdLitColour(surface: BloxdSurface, light: BloxdLightIn) -> vec3f {
    let overlay = surface.overlayColour;
    let overlaid = mix(surface.colour, overlay.rgb, overlay.a);
    let shaded = bloxdShading(light) * overlaid;
    let enchant = surface.enchantColour;
    let enchanted = mix(shaded, enchant.rgb, enchant.a);
    return max(enchanted * bloxdWorldLight(light), vec3f(0.0));
}

// Smooth value noise: 4 independent channels, each 0-1, equal to
// bloxdValueNoise2dLattice at integer coordinates. Repeats every 256 in x and
// y. It blends in 1/256 steps, so stretching a small range of it shows bands.
fn bloxdValueNoise2d(p: vec2f) -> vec4f {
    let cell = floor(p);
    let t = p - cell;
    let uv = fract((cell + 0.5) / 256.0) + t * t * (3.0 - 2.0 * t) / 256.0;
    return textureSampleLevel(bloxdNoiseTexture, bloxdNoiseSampler, uv, 0.0);
}

// Random values at integer coordinates, the same in every frame and program:
// 4 independent channels, each 0-1 in 256 levels. Repeats every 256 in x and
// y. A cheap hash, e.g. a random value per block.
fn bloxdValueNoise2dLattice(point: vec2i) -> vec4f {
    return textureLoad(bloxdNoiseTexture, point & vec2i(255), 0);
}

// Smooth value noise in 3D: 4 independent channels, each 0-1. Repeats every
// 256 along x, y and z, though slanted cuts and volumes wider than about 43
// can show shifted copies, as can a 2D picture with time as z.
fn bloxdValueNoise3d(p: vec3f) -> vec4f {
    let z = floor(p.z);
    let t = p.z - z;
    let shift = vec2f(37.0, 81.0);
    // Integer shifts wrapped to 0-255, exact for |z| < 65536.
    let low = fract(z * shift / 256.0) * 256.0;
    let high = fract((z + 1.0) * shift / 256.0) * 256.0;
    let blend = t * t * (3.0 - 2.0 * t);
    let lower = bloxdValueNoise2d(p.xy + low);
    let upper = bloxdValueNoise2d(p.xy + high);
    return mix(lower, upper, blend);
}

// bloxdValueNoise2d(p).x and its slope, as (value, d/dx, d/dy), in one read,
// e.g. for a surface's tilt. Its value is within 2/255 of bloxdValueNoise2d's,
// without its 1/256 steps. d/dx is 0 at integer x, and d/dy at integer y.
fn bloxdValueNoise2dSlope(p: vec2f) -> vec3f {
    let cell = floor(p);
    let t = p - cell;
    // x at (0, 1), y at (1, 1), z at (1, 0) and w at (0, 0) from cell.
    let uv = fract((cell + 1.0) / 256.0);
    let g = textureGather(0, bloxdNoiseTexture, bloxdNoiseSampler, uv);
    let e = t * t * (3.0 - 2.0 * t);
    let a = vec2f(g.z, g.x) - g.w;
    let b = g.w - g.z - g.x + g.y;
    let value = g.w + dot(a, e) + b * e.x * e.y;
    return vec3f(value, 6.0 * t * (1.0 - t) * (a + b * e.yx));
}

// Smooth gradient noise (simplex): one channel, 0-1, centred on 0.5 and
// mostly within 0.2-0.8. Repeats every 209 along three slanted directions.
fn bloxdGradientNoise2d(p: vec2f) -> f32 {
    let s = floor(p + dot(p, vec2f(0.366025403784439)));
    let x0 = p - s + dot(s, vec2f(0.211324865405187));
    let i1 = select(vec2f(0.0, 1.0), vec2f(1.0, 0.0), x0.x > x0.y);
    let x1 = x0 - i1 + 0.211324865405187;
    let x2 = x0 - 0.577350269189626;
    let c = vec2i(s);
    let g0 = bloxdValueNoise2dLattice(c).xy * 2.0 - 1.0;
    let g1 = bloxdValueNoise2dLattice(c + vec2i(i1)).xy * 2.0 - 1.0;
    let g2 = bloxdValueNoise2dLattice(c + 1).xy * 2.0 - 1.0;
    let d = vec3f(dot(x0, x0), dot(x1, x1), dot(x2, x2));
    let n = vec3f(dot(g0, x0), dot(g1, x1), dot(g2, x2));
    var w = max(0.5 - d, vec3f(0.0));
    w = w * w;
    return saturate(0.5 + 36.0 * dot(w * w, n));
}

// Smooth gradient noise (simplex) in 2D that tiles every period (both > 0): 2
// independent channels, each 0-1, centred on 0.5, with features about 0.7
// across, stretched to fit whole grid cells into each period. Periods up to
// 100 each way don't repeat within. For periods 1-64, seeds at least twice
// the larger period apart (mod 256) give unrelated noise; closer ones can
// give shifted copies.
fn bloxdGradientNoise2dPeriodic(p: vec2f, period: vec2f, seed: vec2i) -> vec2f {
    let steps = max(round(period * vec2f(1.2247449, 0.70710678)), vec2f(1.0));
    // Wrapped to one period first, so far out only this division rounds.
    let r = p / period;
    let ab = (r - floor(r)) * steps * vec2f(0.577350269189626, 1.0);
    let q = vec2f(ab.x + ab.y, ab.x - ab.y);
    let s = floor(q + dot(q, vec2f(0.366025403784439)));
    let x0 = q - s + dot(s, vec2f(0.211324865405187));
    let i1 = select(vec2f(0.0, 1.0), vec2f(1.0, 0.0), x0.x > x0.y);
    let x1 = x0 - i1 + 0.211324865405187;
    let x2 = x0 - 0.577350269189626;
    let c = vec2i(s);
    // Corners wrap to the period as i + j and i - j do: the first by its
    // remainder, the others 0-2 steps on along i + j and -1-1 along i - j.
    let wrap = vec2i(steps);
    let span = 2 * wrap;
    let m = (vec2i(c.x + c.y, c.x - c.y) + wrap) % span;
    let first = select(m, m + span, m < vec2i(0)) - wrap;
    var u = first.x + vec3i(0, 1, 2);
    var v = first.y + vec3i(0, i32(i1.x) - i32(i1.y), 0);
    u = select(u, u - span.x, u >= vec3i(wrap.x));
    v = select(v, v - span.y, v >= vec3i(wrap.y));
    v = select(v, v + span.y, v < vec3i(-wrap.y));
    // u + v is even, so the shifts halve exactly.
    let tx = ((u + v) >> vec3u(1u)) + seed.x;
    let ty = ((u - v) >> vec3u(1u)) + seed.y;
    let g0 = bloxdValueNoise2dLattice(vec2i(tx.x, ty.x)) * 2.0 - 1.0;
    let g1 = bloxdValueNoise2dLattice(vec2i(tx.y, ty.y)) * 2.0 - 1.0;
    let g2 = bloxdValueNoise2dLattice(vec2i(tx.z, ty.z)) * 2.0 - 1.0;
    let d = vec3f(dot(x0, x0), dot(x1, x1), dot(x2, x2));
    let nx = vec3f(dot(g0.xy, x0), dot(g1.xy, x1), dot(g2.xy, x2));
    let ny = vec3f(dot(g0.zw, x0), dot(g1.zw, x1), dot(g2.zw, x2));
    var w = max(0.5 - d, vec3f(0.0));
    w = w * w;
    return saturate(0.5 + 36.0 * vec2f(dot(w * w, nx), dot(w * w, ny)));
}

// Smooth gradient noise (simplex) in 3D: one channel, 0-1, centred on 0.5
// and mostly within 0.25-0.75; 0.5 at its grid's corners, e.g. at integer
// coordinates that sum to a multiple of 3. Repeats along slanted directions,
// the shortest about 34; a plane of constant z only every 362.
fn bloxdGradientNoise3d(p: vec3f) -> f32 {
    let s = floor(p + dot(p, vec3f(1.0 / 3.0)));
    let x0 = p - s + dot(s, vec3f(1.0 / 6.0));
    // One strict test, so ties (as at every integer p) step along x, then y.
    let e = vec3f(step(x0.yz, x0.xy), select(0.0, 1.0, x0.z > x0.x));
    let i1 = e * (1.0 - e.zxy);
    let i2 = 1.0 - e.zxy * (1.0 - e);
    let x1 = x0 - i1 + 1.0 / 6.0;
    let x2 = x0 - i2 + 1.0 / 3.0;
    let x3 = x0 - 0.5;
    let k = vec2i(15, 109);
    let c = vec3i(s);
    let a = c.xy + c.z * k;
    let o1 = vec3i(i1);
    let o2 = vec3i(i2);
    let g0 = bloxdValueNoise2dLattice(a).xyz * 2.0 - 1.0;
    let g1 = bloxdValueNoise2dLattice(a + o1.xy + o1.z * k).xyz * 2.0 - 1.0;
    let g2 = bloxdValueNoise2dLattice(a + o2.xy + o2.z * k).xyz * 2.0 - 1.0;
    let g3 = bloxdValueNoise2dLattice(a + 1 + k).xyz * 2.0 - 1.0;
    let d = vec4f(dot(x0, x0), dot(x1, x1), dot(x2, x2), dot(x3, x3));
    let n = vec4f(dot(g0, x0), dot(g1, x1), dot(g2, x2), dot(g3, x3));
    var w = max(0.5 - d, vec4f(0.0));
    w = w * w;
    return saturate(0.5 + 33.0 * dot(w * w, n));
}

// Smooth gradient noise (simplex) in 4D: one channel, 0-1, centred on 0.5
// and mostly within 0.3-0.7. Repeats along slanted directions, the shortest
// about 14; a 3D cut of constant w only every 362. E.g. for seamless 2D loops,
// with time on a circle in z and w.
fn bloxdGradientNoise4d(p: vec4f) -> f32 {
    let s = floor(p + dot(p, vec4f(0.309016994374947)));
    let x0 = p - s + dot(s, vec4f(0.138196601125011));
    // Each axis's rank by offset: corners step along the largest first.
    let isX = step(x0.yzw, x0.xxx);
    let isYZ = step(x0.zww, x0.yyz);
    let rank = vec4f(isX.x + isX.y + isX.z, 1.0 - isX.x + isYZ.x + isYZ.y,
        2.0 - isX.y - isYZ.x + isYZ.z, 3.0 - isX.z - isYZ.y - isYZ.z);
    let i1 = saturate(rank - 2.0);
    let i2 = saturate(rank - 1.0);
    let i3 = saturate(rank);
    let x1 = x0 - i1 + 0.138196601125011;
    let x2 = x0 - i2 + 0.276393202250021;
    let x3 = x0 - i3 + 0.414589803375032;
    let x4 = x0 - 0.447213595499958;
    let kz = vec2i(15, 109);
    let kw = vec2i(195, 223);
    let c = vec4i(s);
    let a = c.xy + c.z * kz + c.w * kw;
    let j1 = vec4i(i1);
    let j2 = vec4i(i2);
    let j3 = vec4i(i3);
    let o1 = j1.xy + j1.z * kz + j1.w * kw;
    let o2 = j2.xy + j2.z * kz + j2.w * kw;
    let o3 = j3.xy + j3.z * kz + j3.w * kw;
    let g0 = bloxdValueNoise2dLattice(a) * 2.0 - 1.0;
    let g1 = bloxdValueNoise2dLattice(a + o1) * 2.0 - 1.0;
    let g2 = bloxdValueNoise2dLattice(a + o2) * 2.0 - 1.0;
    let g3 = bloxdValueNoise2dLattice(a + o3) * 2.0 - 1.0;
    let g4 = bloxdValueNoise2dLattice(a + 1 + kz + kw) * 2.0 - 1.0;
    let d0 = vec3f(dot(x0, x0), dot(x1, x1), dot(x2, x2));
    let d1 = vec2f(dot(x3, x3), dot(x4, x4));
    let n0 = vec3f(dot(g0, x0), dot(g1, x1), dot(g2, x2));
    let n1 = vec2f(dot(g3, x3), dot(g4, x4));
    var w0 = max(0.5 - d0, vec3f(0.0));
    var w1 = max(0.5 - d1, vec2f(0.0));
    w0 = w0 * w0;
    w1 = w1 * w1;
    return saturate(0.5 + 32.0 * (dot(w0 * w0, n0) + dot(w1 * w1, n1)));
}

// === BLOXD SHADER ===

fn bloxdDefaultVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return BloxdVertex(vertex.position);
}

fn bloxdDefaultSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return BloxdSurface(
        surface.colour,
#ifdef BLOXD_ALPHA
        surface.alpha,
#endif
        vec3f(0.0),
        surface.enchantColour,
        surface.overlayColour,
    );
}

fn bloxdDefaultLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    let lit = bloxdLitColour(surface, light);
    return BloxdLight(bloxdApplyFog(lit + surface.emission, light));
}

fn bloxdDefaultSkyLight(sky: BloxdSkyIn) -> BloxdSky {
    return BloxdSky(sky.skyLightColour)
}
```

</details>

<details>

<summary>

### `> Callbacks`

</summary>

You return the results back into these callbacks

```wgsl
// Every hook here returns its engine default. Modify the return values to start
// building a shader pack. If you delete a hook, the default is used instead.

// All blocks but water and block models use terrain hooks.
#ifndef BLOXD_STRICT
// Strict games keep terrain where it is. Without the #ifndef, this hook would
// turn the whole shader pack off there.
fn bloxdTerrainVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return bloxdDefaultVertex(vertex);
}
#endif

fn bloxdTerrainSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return bloxdDefaultSurface(surface);
}

fn bloxdTerrainLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    return bloxdDefaultLight(surface, light);
}

// Water uses liquid hooks. To share code with another hook, define a function
// and call it from both places.
#ifndef BLOXD_STRICT
fn bloxdLiquidVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return bloxdDefaultVertex(vertex);
}
#endif

fn bloxdLiquidSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return bloxdDefaultSurface(surface);
}

fn bloxdLiquidLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    return bloxdDefaultLight(surface, light);
}

// Models: block models such as slabs and plants, items, players and mobs.
#ifndef BLOXD_STRICT
fn bloxdModelVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return bloxdDefaultVertex(vertex);
}
#endif

fn bloxdModelSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return bloxdDefaultSurface(surface);
}

fn bloxdModelLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    return bloxdDefaultLight(surface, light);
}

// The Earth sky, which most games show, uses the sky hook. Skyboxes and the
// sun, moon and stars don't use hooks.
fn bloxdSkyLight(sky: BloxdSkyIn) -> BloxdSky {
    return bloxdDefaultSkyLight(sky);
}
```

</details>

<details>

<summary>
  

## Example
---

</summary>

```wgsl
fn bloxdTerrainSurface(s: bloxdSurfaceIn) -> bloxdSurface {
    return bloxdDefaultSurface(s);
}
//shader just returns what was given in
```
```wgsl
fn bloxdTerrainSurface(s: bloxdSurfaceIn) -> bloxdSurface {
    var result = bloxdDefaultSurface(s);
    result.colour = vec3f(0.0) + 0.5 * result.colour;
    return result;
}
//shader which makes all darker
//Change the 0.0 or 0.5 see what happens
```
```wgsl
fn bloxdTerrainSurface(s: bloxdSurfaceIn) -> bloxdSurface {
    var result = bloxdDefaultSurface(s);
    let pulse = 0.5 + 0.5 * sin(s.time * 3.0); //what if its greater than 3.0 ?
    result.colour = vec3f(pulse, 0.0, 0.0);
    return result;
}
//Pulsing animation
```
- full example
```wgsl
fn bloxdTerrainSurface(s: bloxdSurfaceIn) -> bloxdSurface {
    var result = bloxdDefaultSurface(s);

    // Get the block's world position
    let worldPos = s.position + vec3f(s.originOffset);

    // Create a repeating pattern
    let pattern = sin(worldPos.x * 2.0 + s.time * 3.0)
                * cos(worldPos.z * 2.0 + s.time * 2.0);

    // Turn the pattern into a colour
    let wave = pattern * 0.5 + 0.5;
    result.colour = vec3f(wave, 0.2, 1.0 - wave);

    // Make the pattern glow
    result.emission = vec3f(wave * 0.5, 0.0, wave);

    return result;
}
```

</details>

<details>

<summary>


## Credits
---

</summary>

- `GlitchHunter` me: for documentating and data mining for shaders
- `_Xenon_`: for making these shaders and thus helping to pave the way for new shaders
- `Cannoli`: for reverse engineering shader activation, and needed data
- `ObiloxYT`: helped figure out how they worked and helped with shader storage investigations
- `BloxdZetta`: extensive ongoing research into shader workings
# Ping List
- all members in credits
- `Ocelote` `Tridentify`  //previous interest
- `Crownix` //wanted to be pinged for findings like these
- `nervousking` `SUSSYPRIME` //seen it be developed
- `KingCobra` //wanted to see shaders working
# Other Works
- `BloxdZetta`: https://github.com/BloxdZetta/Full-Shader-Guide/blob/main/README.md
- `imu31465`: https://github.com/imu31465/Bloxd.io-How-To-Make-Shader-Packs

</details>

</details>

<details>
  
<summary>
  
> # REFERENCES

</summary>

<details>

<summary>

## Version 1

</summary>

```wgsl
// Engine-provided and read-only to packs. apiVersion 1.
struct bloxd_VertexIn {
    position: vec3f,     // noa-local world space (world minus originOffset)
    normal: vec3f,
    originOffset: vec3i, // whole blocks
    time: f32,           // seconds, wrapped every 3600 s (part of the API)
}

#ifndef BLOXD_STRICT
struct bloxd_Vertex {
    position: vec3f,     // noa-local
}
#endif

struct bloxd_SurfaceIn {
    colour: vec3f,       // texture x vertex colour (tint x AO, baked together by the mesher in v1)
    alpha: f32,
    normal: vec3f,
    position: vec3f,     // noa-local
    originOffset: vec3i, // a face's world block is vec3i(floor(position - normal * 0.5)) + originOffset
    eyePosition: vec3f,  // noa-local
    time: f32,
    sunDirection: vec3f, // unit, towards the sun, in world orientation; zero when the sky has no sun
}

struct bloxd_Surface {
    colour: vec3f,
#ifdef BLOXD_ALPHA
    alpha: f32,
#endif
    emission: vec3f,     // added after lighting, then fogged
}

struct bloxd_LightIn {
    engineColour: vec3f, // the engine's result for this fragment, from the surface hook's colour
    directional: f32,    // summed Lambert from the scene's directional lights (0 when off)
    ambient: vec3f,      // the material's ambient times the scene's
#ifdef BLOXD_LIGHTING
    blockLight: vec3f,   // voxel block light, tone-mapped
    skyLight: f32,       // voxel sky light, tone-mapped
    ambientLightColour: vec3f,
    skyLightColour: vec3f,
    heldLight: vec3f,    // held light here, tone-mapped like blockLight, before the ambient boost; 0 out of reach
#endif
    fogColour: vec3f,
    fogFactor: f32,      // 1 = no fog, 0 = fully fogged
    position: vec3f,     // as in bloxd_SurfaceIn
    normal: vec3f,
    originOffset: vec3i,
    eyePosition: vec3f,
    time: f32,
    sunDirection: vec3f,
}

struct bloxd_Light {
    colour: vec3f,
}

#ifndef BLOXD_STRICT
fn bloxd_defaultVertex(v: bloxd_VertexIn) -> bloxd_Vertex {
    return bloxd_Vertex(v.position);
}
#endif

fn bloxd_defaultSurface(s: bloxd_SurfaceIn) -> bloxd_Surface {
#ifdef BLOXD_ALPHA
    return bloxd_Surface(s.colour, s.alpha, vec3f(0.0));
#else
    return bloxd_Surface(s.colour, vec3f(0.0));
#endif
}

fn bloxd_defaultLight(s: bloxd_Surface, l: bloxd_LightIn) -> bloxd_Light {
    return bloxd_Light(l.engineColour + s.emission * l.fogFactor);
}

fn bloxd_terrain_vertex(v: bloxd_VertexIn) -> bloxd_Vertex {}
fn bloxd_terrain_surface(v: bloxd_SurfaceIn) -> bloxd_Surface {}
fn bloxd_terrain_light(s: bloxd_Surface, l: bloxd_LightIn) -> bloxd_Light {}

fn bloxd_liquid_vertex(v: bloxd_VertexIn) -> bloxd_Vertex {}
fn bloxd_liquid_surface(v: bloxd_SurfaceIn) -> bloxd_Surface {}
fn bloxd_liquid_light(s: bloxd_Surface, l: bloxd_LightIn) -> bloxd_Light {}
```

</details>

<details>

<summary>

## Version 2

</summary>

```wgsl
// Engine-provided and read-only to packs. apiVersion 2.

struct BloxdPackInputs {
    time: f32,
    originOffset: vec3i,
    sunDirection: vec3f,
    eyePosition: vec3f,
}
@group(3) @binding(0) var<uniform> bloxdPackInputs: BloxdPackInputs;

// Per frame: the same for every vertex and fragment of a frame. The functions read the engine's uniforms, so any
// function can call them, not only a hook.

// bloxdTime() returns to 0 every this many seconds.
const bloxdTimeWrap: f32 = 3600;

// Seconds, returning to 0 every bloxdTimeWrap.
fn bloxdTime() -> f32 {
    return bloxdPackInputs.time;
}

// Whole blocks: a noa-local position plus this is a world position.
fn bloxdOriginOffset() -> vec3i {
    return bloxdPackInputs.originOffset;
}

// The camera's position, noa-local.
fn bloxdEyePosition() -> vec3f {
    return bloxdPackInputs.eyePosition;
}

// Unit, towards the sun, in world orientation; zero when the sky has no sun.
fn bloxdSunDirection() -> vec3f {
    return bloxdPackInputs.sunDirection;
}

// A noa-local position in world coordinates. In f32, so it loses fine detail far from the world's origin.
fn bloxdWorldPosition(position: vec3f) -> vec3f {
    return position + vec3f(bloxdOriginOffset());
}

// The world block the face at a fragment's position and normal belongs to, exact anywhere: half a block back inside it.
fn bloxdFaceBlock(position: vec3f, normal: vec3f) -> vec3i {
    return vec3i(floor(position - normal * 0.5)) + bloxdOriginOffset();
}

struct BloxdVertexIn {
    position: vec3f,     // noa-local: world minus bloxdOriginOffset()
    normal: vec3f,
    blockId: u32,        // the block whose face this is, by its block ID, the same across the face
}

struct BloxdVertex {
    position: vec3f,     // noa-local
}

struct BloxdSurfaceIn {
    colour: vec3f,       // texture x vertex colour (tint x AO, baked together by the mesher)
    alpha: f32,
    normal: vec3f,
    position: vec3f,     // noa-local; see bloxdWorldPosition and bloxdFaceBlock
    blockId: u32,        // as in BloxdVertexIn
}

struct BloxdSurface {
    colour: vec3f,
#ifdef BLOXD_ALPHA
    alpha: f32,
#endif
    emission: vec3f,     // added after lighting, then fogged
}

struct BloxdLightIn {
    litColour: vec3f,    // the engine's lit result for this fragment, from the surface hook's colour: before emission and fog
    engineColour: vec3f, // the same after fog, bloxdApplyFog(litColour, l); bloxdDefaultLight adds the emission
    directional: f32,    // summed Lambert from the scene's directional lights (0 when off)
    ambient: vec3f,      // the material's ambient times the scene's
    blockLight: vec3f,   // voxel block light, tone-mapped; 0 without BLOXD_LIGHTING
    skyLight: f32,       // voxel sky light, tone-mapped; 1 without BLOXD_LIGHTING
    ambientLightColour: vec3f, // white without BLOXD_LIGHTING
    skyLightColour: vec3f,     // white without BLOXD_LIGHTING
    heldLight: vec3f,    // held light here, tone-mapped like blockLight, before the ambient boost; 0 out of reach
                         // or without BLOXD_LIGHTING
    fogColour: vec3f,    // the game's fog colour. Bloxd's games always have fog, pushed far out when the player
                         // turns it off; black only in a scene with no fog at all
    fogVisibility: f32,  // 1 = no fog, 0 = fully fogged
    position: vec3f,     // as in BloxdSurfaceIn
    normal: vec3f,
    blockId: u32,        // as in BloxdVertexIn
}

struct BloxdLight {
    colour: vec3f,
}

// Returned by bloxdOpaqueBehind(), which surface and light hooks may call where BLOXD_SCENE_DEPTH is defined.
struct BloxdOpaqueBehind {
    found: bool,         // false where nothing opaque is behind (sky)
    position: vec3f,     // noa-local; meaningless when !found
    distance: f32,       // from the eye; meaningless when !found
}

fn bloxdDefaultVertex(v: BloxdVertexIn) -> BloxdVertex {
    return BloxdVertex(v.position);
}

fn bloxdDefaultSurface(s: BloxdSurfaceIn) -> BloxdSurface {
#ifdef BLOXD_ALPHA
    return BloxdSurface(s.colour, s.alpha, vec3f(0.0));
#else
    return BloxdSurface(s.colour, vec3f(0.0));
#endif
}

// Fogs colour as the engine fogs this fragment.
fn bloxdApplyFog(colour: vec3f, l: BloxdLightIn) -> vec3f {
    return mix(l.fogColour, colour, l.fogVisibility);
}

fn bloxdDefaultLight(s: BloxdSurface, l: BloxdLightIn) -> BloxdLight {
    return BloxdLight(l.engineColour + s.emission * l.fogVisibility);
}

fn bloxdTerrainVertex(vertex: bloxdVertexIn) -> bloxdVertex {}
fn bloxdTerrainSurface(vertex: bloxdSurfaceIn) -> bloxdSurface {}
fn bloxdTerrainLight(surface: bloxdSurface, light: bloxdLightIn) -> bloxdLight {}

fn bloxdLiquidVertex(vertex: bloxdVertexIn) -> bloxdVertex {}
fn bloxdLiquidSurface(vertex: bloxdSurfaceIn) -> bloxdSurface {}
fn bloxdLiquidLight(surface: bloxdSurface, light: bloxdLightIn) -> bloxdLight {}
```

</details>

<details>

<summary>

## Version 3
  
</summary>

```wgsl
// Engine-provided and read-only, prepended to all packs. apiVersion 3.

// Half a turn and a full turn, in radians.
const bloxdPi: f32 = 3.1415926535898;
const bloxdTau: f32 = 6.2831853071796;

// Per frame: the same for every vertex and fragment of a frame. The functions read bloxdPackInputs, the engine's
// uniforms, which packs can't name. Any function can call them, not only a hook.

// Seconds since the page loaded. In f32, so it counts in steps of under 1 ms for the first 4.5 hours, and of about
// 4 ms from 9 to 18 hours. bloxdSeconds() % period counts from 0 up to period, then starts again.
fn bloxdSeconds() -> f32 {
    return bloxdPackInputs.seconds;
}

// Whole blocks: a render position plus this is a world position. It changes as the player travels, so render positions
// stay close to the player, and so precise.
fn bloxdRenderOffset() -> vec3i {
    return bloxdPackInputs.renderOffset;
}

// The camera's render position.
fn bloxdEyePosition() -> vec3f {
    return bloxdPackInputs.eyePosition;
}

// Unit, towards the sun, in world orientation; zero when the sky has no sun.
fn bloxdSunDirection() -> vec3f {
    return bloxdPackInputs.sunDirection;
}

// A render position's world position. In f32, so it loses fine detail far from the world's origin.
fn bloxdWorldPosition(position: vec3f) -> vec3f {
    return position + vec3f(bloxdRenderOffset());
}

// The world block the face at a fragment's position and normal belongs to, exact anywhere: half a block back inside it.
fn bloxdFaceBlock(position: vec3f, normal: vec3f) -> vec3i {
    return vec3i(floor(position - normal * 0.5)) + bloxdRenderOffset();
}

// Bits of the hook inputs' blockFlags: what a face's block is and what it's made of. A block made of several materials
// has each, as sandstone is sand and rock, so leaves are vegetation and not dirt. Test one with
// (blockFlags & bloxdBlockFlagRock) != 0.
const bloxdBlockFlagOpaque: u32 = 1;     // Fully opaque, leaves and ice included. Not glass, water, lava, spawners, or ghost and invisible blocks.
const bloxdBlockFlagEmissive: u32 = 2;   // Gives off block light, as neon, portals, lamps, Lava and Beacon do. Glowing ores count, however faint.
const bloxdBlockFlagVegetation: u32 = 4; // Leaves, and the grass on grass blocks, which are dirt too. Not cacti, mushroom blocks or hay.
const bloxdBlockFlagDirt: u32 = 8;       // Dirt and soil, grass blocks included. Rocky Dirt is rock too.
const bloxdBlockFlagSand: u32 = 16;      // Sand, Red Sand, and every sandstone, which is rock too.
const bloxdBlockFlagRock: u32 = 32;      // Stone and its kinds, andesite, diorite, granite, gravel, ores, sandstone, Rocky Dirt, bedrock, obsidian and magma.

struct BloxdVertexIn {
    position: vec3f,     // A render position: world minus bloxdRenderOffset().
    normal: vec3f,
    blockFlags: u32,     // What kind of block this face is: bloxdBlockFlag* bits, the same across the face.
}

struct BloxdVertex {
    position: vec3f,     // A render position.
}

struct BloxdSurfaceIn {
    colour: vec3f,       // Texture * vertex colour (tint * AO).
    alpha: f32,
    normal: vec3f,
    position: vec3f,     // A render position; see bloxdWorldPosition and bloxdFaceBlock.
    blockFlags: u32,     // As in BloxdVertexIn.
}

struct BloxdSurface {
    colour: vec3f,
#ifdef BLOXD_ALPHA
    alpha: f32,
#endif
    emission: vec3f,     // Added after lighting, then fogged.
}

struct BloxdLightIn {
    litColour: vec3f,    // The engine's lit result for this fragment, from the surface hook's colour: before emission and fog.
    directional: f32,    // Summed Lambert from the scene's directional lights (0 when off).
    ambient: vec3f,      // Ambient light, added to directional.
    blockLight: vec3f,   // Voxel block light, tone-mapped; 0 without BLOXD_LIGHTING.
    skyLight: f32,       // Voxel sky light, tone-mapped; 1 without BLOXD_LIGHTING.
    ambientLightColour: vec3f, // White without BLOXD_LIGHTING.
    skyLightColour: vec3f,     // White without BLOXD_LIGHTING.
    heldLight: vec3f,    // Held light here, tone-mapped like blockLight, before the ambient boost; 0 out of reach
                         // or without BLOXD_LIGHTING.
    fogColour: vec3f,    // The game's fog colour. Bloxd's games always have fog, pushed far out when the player
                         // turns it off; black only in a scene with no fog at all.
    fogVisibility: f32,  // 1 = no fog, 0 = fully fogged.
    position: vec3f,     // As in BloxdSurfaceIn.
    normal: vec3f,
    blockFlags: u32,     // As in BloxdVertexIn.
}

struct BloxdLight {
    colour: vec3f,
}

// Returned by bloxdOpaqueBehind(), which surface and light hooks may call where BLOXD_SCENE_DEPTH is defined.
struct BloxdOpaqueBehind {
    found: bool,         // False where nothing opaque is behind (sky).
    position: vec3f,     // A render position; meaningless when !found.
    distance: f32,       // From the eye; meaningless when !found.
}

fn bloxdDefaultVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return BloxdVertex(vertex.position);
}

fn bloxdDefaultSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
#ifdef BLOXD_ALPHA
    return BloxdSurface(surface.colour, surface.alpha, vec3f(0.0));
#else
    return BloxdSurface(surface.colour, vec3f(0.0));
#endif
}

// Fogs colour as the engine fogs this fragment.
fn bloxdApplyFog(colour: vec3f, light: BloxdLightIn) -> vec3f {
    return mix(light.fogColour, colour, light.fogVisibility);
}

fn bloxdDefaultLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    return BloxdLight(bloxdApplyFog(light.litColour + surface.emission, light));
}

fn bloxdTerrainVertex(vertex: bloxdVertexIn) -> bloxdVertex {}
fn bloxdTerrainSurface(vertex: bloxdSurfaceIn) -> bloxdSurface {}
fn bloxdTerrainLight(surface: bloxdSurface, light: bloxdLightIn) -> bloxdLight {}

fn bloxdLiquidVertex(vertex: bloxdVertexIn) -> bloxdVertex {}
fn bloxdLiquidSurface(vertex: bloxdSurfaceIn) -> bloxdSurface {}
fn bloxdLiquidLight(surface: bloxdSurface, light: bloxdLightIn) -> bloxdLight {}
```
  
</details>

<details>

<summary>

## Version 4

</summary>

```wgsl

// The Bloxd shader pack API, apiVersion 4. Read-only, prepended to all packs.

const bloxdPi: f32 = 3.1415926535898;
const bloxdTau: f32 = 6.2831853071796;

// These functions return 1 value per frame, the same for every call site.

// The camera's render position.
fn bloxdEyePosition() -> vec3f {
    return bloxdPackInputs.eyePosition;
}

// Changes as the player travels, so render positions stay close to 0,0,0.
// Integer distance, in blocks. Render position + this offset = world position.
// See bloxdWorldPosition for how this can be used.
fn bloxdRenderOffset() -> vec3i {
    return bloxdPackInputs.renderOffset;
}

// This unit vector points towards the sun, in world orientation; 0 when no sun.
fn bloxdSunDirection() -> vec3f {
    return bloxdPackInputs.sunDirection;
}

// Seconds since the page loaded. As an f32, it has sub-millisecond precision
// for the first 4.5 hours. Get a recurring timer using bloxdSeconds() % period.
fn bloxdSeconds() -> f32 {
    return bloxdPackInputs.seconds;
}

// Each bit of the binary representation of blockFlags is a flag corresponding
// to a collection of blocks. The collections overlap, so blocks can be in 0-2+.
// (blockFlags & bloxdBlockFlagRock) != 0 // The block has this flag.
// (blockFlags & bloxdBlockFlagRock) == 0 // The block doesn't have this flag.

// Opaque blocks, leaves and ice included. Not glass, water, spawners, etc.
const bloxdBlockFlagOpaque: u32 = 1;

// These blocks emit light, e.g. neon, portals, lamps, lava, and glowing ores.
const bloxdBlockFlagEmissive: u32 = 2;

// 'Leafy', e.g. leaves, and grass blocks. Not cacti, mushroom blocks or hay.
const bloxdBlockFlagVegetation: u32 = 4;

// Dirt and soil, grass blocks included. Rocky Dirt is both dirt and rock.
const bloxdBlockFlagDirt: u32 = 8;

// Sand, Red Sand, and every sandstone, which is rock too.
const bloxdBlockFlagSand: u32 = 16;

// Stone variants, and more, e.g. gravel, ores, sandstone, magma and obsidian.
const bloxdBlockFlagRock: u32 = 32;

// Convert a render position to a world position, with possible f32 inaccuracy.
fn bloxdWorldPosition(position: vec3f) -> vec3f {
    return position + vec3f(bloxdRenderOffset());
}

// Using a fragment's position and normal, identify the block's world position.
fn bloxdFragmentBlockPosition(position: vec3f, normal: vec3f) -> vec3i {
    return vec3i(floor(position - normal * 0.5)) + bloxdRenderOffset();
}

struct BloxdVertexIn {
    position: vec3f, // Render position.
    normal: vec3f,   // Unit vector direction pointing away from the face.
    blockFlags: u32, // What kind of block. See bloxdBlockFlag*.
}

struct BloxdVertex {
    position: vec3f, // The render position output.
}

struct BloxdSurfaceIn {
    colour: vec3f,   // RGB colour = texture * tint * ambient occlusion.
    alpha: f32,      // Opacity.
    normal: vec3f,   // Unit vector direction pointing away from the face.
    position: vec3f, // Render position.
    blockFlags: u32, // What kind of block. See bloxdBlockFlag*.

    // These are 0 if the face has no texture.
    textureId: u32,       // This face's texture. Compare with bloxdTextureId*.
    textureRotation: u32, // Quarter turns clockwise, which bloxdTexel applies.
    uv: vec2f,            // Texture coordinates in blocks; fract(uv) is drawn.
    mipLevel: f32,        // Texture mipmap level. 0 = full size, 1 = half, etc.
}

struct BloxdSurface {
    colour: vec3f,   // RGB colour output.
#ifdef BLOXD_ALPHA
    alpha: f32,      // Opacity output.
#endif
    emission: vec3f, // Emissive RGB output, added after lighting, before fog.
}

// blockLight, skyLight and heldLight are 0-1, from the 0-15 light levels on an
// ease-out curve, e.g. 6->0.45, 12->0.92. They all exclude ambientLightColour.
struct BloxdLightIn {
    litColour: vec3f,  // RGB surface colour, lit, before emission and fog.
    directional: f32,  // Summed Lambert from directional lights; 0 when off.
    ambient: vec3f,    // RGB ambient colour, added to directional light.
    blockLight: vec3f, // RGB block light; 0 without BLOXD_LIGHTING.
    skyLight: f32,     // Sky light; 1 without BLOXD_LIGHTING.
    ambientLightColour: vec3f, // Minimum RGB light; 1 without BLOXD_LIGHTING.
    skyLightColour: vec3f, // RGB colour of skyLight; 1 without BLOXD_LIGHTING.
    heldLight: vec3f,  // 0 without BLOXD_LIGHTING. 0 with no light source held.
    fogColour: vec3f,  // The game's RGB fog colour. 0 when the game has no fog.
    fogAlpha: f32,     // 0 = no fog, 1 = only fogColour.
    position: vec3f,   // Render position.
    normal: vec3f,     // Unit vector direction pointing away from the face.
    blockFlags: u32,   // What kind of block. See bloxdBlockFlag*.

    // These are 0 if the face has no texture.
    textureId: u32,       // This face's texture. Compare with bloxdTextureId*.
    textureRotation: u32, // Quarter turns clockwise, which bloxdTexel applies.
    uv: vec2f,            // Texture coordinates in blocks; fract(uv) is drawn.
    mipLevel: f32,        // Texture mipmap level. 0 = full size, 1 = half, etc.
}

struct BloxdLight {
    colour: vec3f, // RGB colour output.
}

struct BloxdOpaqueBehind {
    hit: bool,       // False where nothing opaque is behind (sky).
    position: vec3f, // The render position; 0 when !hit.
    distance: f32,   // From the camera; 0 when !hit.
}

fn bloxdDefaultVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return BloxdVertex(vertex.position);
}

fn bloxdDefaultSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
#ifdef BLOXD_ALPHA
    return BloxdSurface(surface.colour, surface.alpha, vec3f(0.0));
#else
    return BloxdSurface(surface.colour, vec3f(0.0));
#endif
}

// Applies this fragment's fog to colour, as the engine does.
fn bloxdApplyFog(colour: vec3f, light: BloxdLightIn) -> vec3f {
    return mix(colour, light.fogColour, light.fogAlpha);
}

fn bloxdDefaultLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    return BloxdLight(bloxdApplyFog(light.litColour + surface.emission, light));
}

fn bloxdTerrainVertex(vertex: bloxdVertexIn) -> bloxdVertex {}
fn bloxdTerrainSurface(vertex: bloxdSurfaceIn) -> bloxdSurface {}
fn bloxdTerrainLight(surface: bloxdSurface, light: bloxdLightIn) -> bloxdLight {}

fn bloxdLiquidVertex(vertex: bloxdVertexIn) -> bloxdVertex {}
fn bloxdLiquidSurface(vertex: bloxdSurfaceIn) -> bloxdSurface {}
fn bloxdLiquidLight(surface: bloxdSurface, light: bloxdLightIn) -> bloxdLight {}
```

</details>

<details>

<summary>

## Version 5

</summary>

<details>

<summary>

### Update 2

</summary>

```wgsl

// The Bloxd shader pack API, apiVersion 5. Read-only, prepended to all packs.

struct BloxdPackInputs {
    seconds: f32,
    lit: u32,
    renderOffset: vec3i,
    sunDirection: vec3f,
    eyePosition: vec3f,
    shadowDirection: vec3f,
}
@group(3) @binding(0) var<uniform> bloxdPackInputs: BloxdPackInputs;
@group(3) @binding(14) var bloxdNoiseTexture: texture_2d<f32>;
@group(3) @binding(15) var bloxdNoiseSampler: sampler;


const bloxdPi: f32 = 3.1415926535898;
const bloxdTau: f32 = 6.2831853071796;

// Blocks along each side of a chunk.
const bloxdChunkSize: i32 = 32;

// Texels along each side of the cloud texture.
const bloxdCloudTextureSize: i32 = 512;

// These functions return the same value for the entire frame.

// The camera's render position.
fn bloxdEyePosition() -> vec3f {
    return bloxdPackInputs.eyePosition;
}

// Integer distance, in blocks: render position + this offset = world position.
// Changes as the player travels, so render positions stay close to 0,0,0.
// See bloxdWorldPosition for one way to use it.
fn bloxdRenderOffset() -> vec3i {
    return bloxdPackInputs.renderOffset;
}

// The unit vector towards the sun, in world orientation; 0 when there's no sun.
// It's below the horizon (y < 0) at night. The moon is always opposite it.
fn bloxdSunDirection() -> vec3f {
    return bloxdPackInputs.sunDirection;
}

// The unit vector for bloxdShadow's light direction, in world orientation.
// From the sun by day (or skybox), and the moon by night. Never points upwards.
fn bloxdShadowDirection() -> vec3f {
    return bloxdPackInputs.shadowDirection;
}

// Seconds since the page loaded. As an f32, it has sub-millisecond precision
// for the first 4.5 hours. Get a recurring timer using bloxdSeconds() % period.
fn bloxdSeconds() -> f32 {
    return bloxdPackInputs.seconds;
}

// Whether block and sky lighting is on. When it's off, BloxdLightIn's
// blockLight and heldLight are 0, and its skyLight and light colours are 1.
fn bloxdLit() -> bool {
    return bloxdPackInputs.lit != 0u;
}

// Convert a render position to a world position, with possible f32 inaccuracy.
fn bloxdWorldPosition(position: vec3f) -> vec3f {
    return position + vec3f(bloxdRenderOffset());
}

// The value the pack's bloxdCloudTexture hook gave this texel of the cloud
// texture, which wraps. It's baked once: to move a pattern, offset the texels
// you read. For no seam, the hook must repeat every bloxdCloudTextureSize too.
fn bloxdCloudTexel(texel: vec2i) -> f32 {
    return textureLoad(bloxdSkyCellTexture, texel & vec2i(511), 0).x;
}

// The signed distance, in texels, from a texel to the nearest of the other
// kind (bloxdCloudTexture's values above 0 are one kind, the rest the other;
// NaN may count as either), as the larger of |dx| and |dy|: negative from a
// texel above 0, -1 or 1 beside an edge, capped at 16 either way. 0 where the
// engine couldn't work it out.
fn bloxdCloudSignedDistance(texel: vec2i) -> f32 {
    let r = textureLoad(bloxdSkyCellReachTexture, texel & vec2i(511), 0);
    let near = min(min(abs(r.x), abs(r.y)), min(abs(r.z), abs(r.w)));
    return select(near, -near, r.x < 0.0);
}

// bloxdCloudSignedDistance counting only the texels ahead: those in the
// quarter direction's signs point into, its edges along x and y included (a 0
// in direction counts as negative). From a texel where it's r, a march that
// way, one texel along x or y at a time, can skip its next |r| - 1 steps.
fn bloxdCloudSignedDistanceAhead(texel: vec2i, direction: vec2f) -> f32 {
    let r = textureLoad(bloxdSkyCellReachTexture, texel & vec2i(511), 0);
    let ahead = select(r.yw, r.xz, direction.x > 0.0);
    return select(ahead.y, ahead.x, direction.y > 0.0);
}

// What kind of block, item or lifeform a face is. Any number of flags may be
// set, possibly even none. For example, sandstone is sand and rock.
struct BloxdFlags {
    opaque: bool,     // Opaque blocks, i.e. full cubes with no gaps or holes.
    emissive: bool,   // Blocks that emit light, e.g. lava and glowing ores.
    vegetation: bool, // Leaves, grass blocks and leafy plants, e.g. tall grass.
    dirt: bool,       // Soil, grass blocks included. Rocky Dirt is rock too.
    sand: bool,       // Sand, Red Sand and every sandstone, which is rock too.
    rock: bool,       // Stone variants, and more, e.g. gravel, ores and magma.

    // Drawn as block models, so never part of terrain or flagged as opaque.
    slab: bool,       // Half blocks.
    stairs: bool,     // Stairs and corner stairs.
    flat: bool,       // Planes, e.g. tall grass, flowers, crops and cobwebs.

    placed: bool,     // Blocks placed as part of chunks. Not items or vehicles.
    held: bool,       // Items in a hand, in first or third person.
    dropped: bool,    // Dropped items, on the ground, on a belt or in a pipe.
    thrown: bool,     // Items in flight, e.g. snowballs, arrows and rockets.

    lifeform: bool,   // Players, mobs and NPCs. Includes armour and cosmetics.

    // Added last. Packs can't construct BloxdFlags, so no pack depends on the order.
    flowing: bool,    // Flowing or falling water and lava, not sources or still water.
}

struct BloxdVertexIn {
    position: vec3f,      // Render position.
    normal: vec3f,        // Unit vector pointing away from the face.
    localPosition: vec3f, // A model's local coordinates. 0 for terrain/liquid.
    flags: BloxdFlags,    // What kind of block, item or lifeform.
}

struct BloxdVertex {
    position: vec3f,      // The render position output. Normals don't change.
}

struct BloxdSurfaceIn {
    colour: vec3f,        // RGB colour = texture * tint * ambient occlusion.
    alpha: f32,           // Opacity.

    // Enchanted items and armour only, all 0 for anything else.
    enchantTier: u32,     // 1-5 for Tier 1-5.
    enchantColour: vec4f, // RGB enchant colour, and its animated alpha.
    enchantSpeed: f32,    // How fast the pattern moves, faster at higher tiers.

    // Players and mobs only, 0 for anything else: RGB overlay colour, e.g. the
    // red flash when hurt, and its alpha. bloxdLitColour mixes it into colour.
    overlayColour: vec4f,

    // These mean the same as in BloxdVertexIn, after the vertex hook.
    position: vec3f,      // Render position.
    normal: vec3f,        // Unit vector pointing away from the face.
    localPosition: vec3f, // A model's local coordinates. 0 for terrain/liquid.
    flags: BloxdFlags,    // What kind of block, item or lifeform.

    // These are all 0 if the face has no texture. Most models use textureId 0.
    textureId: u32,       // This face's texture. Compare with bloxdTextureId*.
    textureRotation: u32, // Quarter turns clockwise, which bloxdTexel applies.
    uv: vec2f,            // The texture spans 0-1. fract(uv) is drawn.
    mipLevel: f32,        // Texture mipmap level. 0 = full size, 1 = half, etc.
}

struct BloxdSurface {
    colour: vec3f,        // RGB colour output.
#ifdef BLOXD_ALPHA
    alpha: f32,           // Opacity output.
#endif
    emission: vec3f,      // Emissive RGB, added after lighting, before fog.
    enchantColour: vec4f, // Enchant output, mixed in by bloxdLitColour.
    overlayColour: vec4f, // Overlay output, mixed in by bloxdLitColour.
}

// blockLight, skyLight and heldLight are 0-1, from the 0-15 light levels on an
// ease-out curve, e.g. 6->0.45, 12->0.92. They all exclude ambientLightColour.
// bloxdLitColour lights a surface from these as the engine does.
struct BloxdLightIn {
    litColour: vec3f,  // Lit and enchanted RGB colour, before emission and fog.
    directional: f32,  // Summed Lambert from directional lights; 0 if none.
    diffuse: vec3f,    // The material's RGB response to directional light.
    emissive: vec3f,   // The material's RGB glow, added to directional light.
    ambient: vec3f,    // RGB ambient colour, added to directional light.
    blockLight: vec3f, // RGB block light; 0 when !bloxdLit().
    skyLight: f32,     // Sky light; 1 when !bloxdLit().
    ambientLightColour: vec3f, // Minimum RGB light; 1 when !bloxdLit().
    skyLightColour: vec3f, // RGB colour of skyLight; 1 when !bloxdLit().
    heldLight: vec3f,  // RGB held light; 0 when !bloxdLit() or no light held.
    fogColour: vec3f,  // The game's RGB fog colour; 0 when the game has no fog.
    fogAlpha: f32,     // 0 = no fog, 1 = only fogColour.

    // These are the same as in BloxdSurfaceIn.
    position: vec3f,      // Render position.
    normal: vec3f,        // Unit vector pointing away from the face.
    localPosition: vec3f, // A model's local coordinates. 0 for terrain/liquid.
    flags: BloxdFlags,    // What kind of block, item or lifeform.
    textureId: u32,       // This face's texture. Compare with bloxdTextureId*.
    textureRotation: u32, // Quarter turns clockwise, which bloxdTexel applies.
    uv: vec2f,            // The texture spans 0-1. fract(uv) is drawn.
    mipLevel: f32,        // Texture mipmap level. 0 = full size, 1 = half, etc.
}

struct BloxdLight {
    colour: vec3f, // Final RGB colour, emission and fog included.
}

struct BloxdOpaqueBehind {
    hit: bool,       // False where nothing opaque is behind (sky).
    position: vec3f, // The render position; 0 when !hit.
    distance: f32,   // From the camera; 0 when !hit.
}

struct BloxdSkyIn {
    position: vec3f,       // A render position on the Earth sky, far away.
    direction: vec3f,      // Unit vector from the camera towards position.
    screenPosition: vec2f, // This pixel, in pixels from the top left.

    // The game's settings for the Earth sky, which bloxdDefaultSkyLight reads.
    luminance: f32,        // Exposure, above 0: lower is brighter.
    turbidity: f32,        // Haze: higher is hazier.
    rayleigh: f32,         // Air scattering: higher is more saturated.
    yCameraOffset: f32,    // Blocks below the camera the sky is seen from.
    tint: vec3f,           // RGB colour the sky is multiplied by.

    // Drawn over the sky after this hook, in order: fog, then the day/night
    // cycle's stars, then its sun and moon. Opacities are 0 when hidden.
    fogColour: vec3f,      // The game's RGB fog colour; 0 when it has no fog.
    fogAlpha: f32,         // 0 = no fog, 1 = only fogColour.
    sunOpacity: f32,
    moonOpacity: f32,
    starOpacity: f32,

    // The game's light colours, as BloxdLightIn has them on lit blocks.
    skyLightColour: vec3f,     // RGB colour of skyLight; 1 when !bloxdLit().
    ambientLightColour: vec3f, // Minimum RGB light; 1 when !bloxdLit().
}

struct BloxdSky {
    colour: vec3f, // RGB colour output, before fog and dithering.
}

fn bloxdDefaultVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return BloxdVertex(vertex.position);
}

fn bloxdDefaultSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return BloxdSurface(
        surface.colour,
#ifdef BLOXD_ALPHA
        surface.alpha,
#endif
        vec3f(0.0),
        surface.enchantColour,
        surface.overlayColour,
    );
}

// Apply this fragment's fog to colour, as the engine does.
fn bloxdApplyFog(colour: vec3f, light: BloxdLightIn) -> vec3f {
    return mix(colour, light.fogColour, light.fogAlpha);
}

// How the face's material and angle light it: directional light on its
// diffuse colour, plus its emissive and ambient terms, clamped to 0-1.
fn bloxdShading(light: BloxdLightIn) -> vec3f {
    let diffuse = light.directional * light.diffuse;
    return saturate(diffuse + light.emissive + light.ambient);
}

// The world's light at this fragment: the brightest of block, sky and held
// light, none below ambientLightColour.
fn bloxdWorldLight(light: BloxdLightIn) -> vec3f {
    let ambientLight = light.ambientLightColour;
    let blockLight = ambientLight + light.blockLight * (1.0 - ambientLight);
    let skyLight = mix(ambientLight, light.skyLightColour, light.skyLight);
    let heldLight = ambientLight + light.heldLight * (1.0 - ambientLight);
    return max(max(blockLight, skyLight), heldLight);
}

// The surface's colour lit as the engine does, before emission and fog:
// mixed with overlayColour, then bloxdShading, then mixed with
// enchantColour, then bloxdWorldLight.
fn bloxdLitColour(surface: BloxdSurface, light: BloxdLightIn) -> vec3f {
    let overlay = surface.overlayColour;
    let overlaid = mix(surface.colour, overlay.rgb, overlay.a);
    let shaded = bloxdShading(light) * overlaid;
    let enchant = surface.enchantColour;
    let enchanted = mix(shaded, enchant.rgb, enchant.a);
    return max(enchanted * bloxdWorldLight(light), vec3f(0.0));
}

fn bloxdDefaultLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    let lit = bloxdLitColour(surface, light);
    return BloxdLight(bloxdApplyFog(lit + surface.emission, light));
}
// Smooth value noise: 4 independent channels, each 0-1, equal to
// bloxdValueNoise2dLattice at integer coordinates. Repeats every 256 in x and
// y. It blends in 1/256 steps, so stretching a small range of it shows bands.
fn bloxdValueNoise2d(p: vec2f) -> vec4f {
    let cell = floor(p);
    let t = p - cell;
    let uv = fract((cell + 0.5) / 256.0) + t * t * (3.0 - 2.0 * t) / 256.0;
    return textureSampleLevel(bloxdNoiseTexture, bloxdNoiseSampler, uv, 0.0);
}

// Random values at integer coordinates, the same in every frame and program:
// 4 independent channels, each 0-1 in 256 levels. Repeats every 256 in x and
// y. A cheap hash, e.g. a random value per block.
fn bloxdValueNoise2dLattice(point: vec2i) -> vec4f {
    return textureLoad(bloxdNoiseTexture, point & vec2i(255), 0);
}

// Smooth value noise in 3D: 4 independent channels, each 0-1. Repeats every
// 256 along x, y and z, though slanted cuts and volumes wider than about 43
// can show shifted copies, as can a 2D picture with time as z.
fn bloxdValueNoise3d(p: vec3f) -> vec4f {
    let z = floor(p.z);
    let t = p.z - z;
    let shift = vec2f(37.0, 81.0);
    // Integer shifts wrapped to 0-255, exact for |z| < 65536.
    let low = fract(z * shift / 256.0) * 256.0;
    let high = fract((z + 1.0) * shift / 256.0) * 256.0;
    let blend = t * t * (3.0 - 2.0 * t);
    let lower = bloxdValueNoise2d(p.xy + low);
    let upper = bloxdValueNoise2d(p.xy + high);
    return mix(lower, upper, blend);
}

// bloxdValueNoise2d(p).x and its slope, as (value, d/dx, d/dy), in one read,
// e.g. for a surface's tilt. Its value is within 2/255 of bloxdValueNoise2d's,
// without its 1/256 steps. d/dx is 0 at integer x, and d/dy at integer y.
fn bloxdValueNoise2dSlope(p: vec2f) -> vec3f {
    let cell = floor(p);
    let t = p - cell;
    // x at (0, 1), y at (1, 1), z at (1, 0) and w at (0, 0) from cell.
    let uv = fract((cell + 1.0) / 256.0);
    let g = textureGather(0, bloxdNoiseTexture, bloxdNoiseSampler, uv);
    let e = t * t * (3.0 - 2.0 * t);
    let a = vec2f(g.z, g.x) - g.w;
    let b = g.w - g.z - g.x + g.y;
    let value = g.w + dot(a, e) + b * e.x * e.y;
    return vec3f(value, 6.0 * t * (1.0 - t) * (a + b * e.yx));
}

// Smooth gradient noise (simplex): one channel, 0-1, centred on 0.5 and
// mostly within 0.2-0.8. Repeats every 209 along three slanted directions.
fn bloxdGradientNoise2d(p: vec2f) -> f32 {
    let s = floor(p + dot(p, vec2f(0.366025403784439)));
    let x0 = p - s + dot(s, vec2f(0.211324865405187));
    let i1 = select(vec2f(0.0, 1.0), vec2f(1.0, 0.0), x0.x > x0.y);
    let x1 = x0 - i1 + 0.211324865405187;
    let x2 = x0 - 0.577350269189626;
    let c = vec2i(s);
    let g0 = bloxdValueNoise2dLattice(c).xy * 2.0 - 1.0;
    let g1 = bloxdValueNoise2dLattice(c + vec2i(i1)).xy * 2.0 - 1.0;
    let g2 = bloxdValueNoise2dLattice(c + 1).xy * 2.0 - 1.0;
    let d = vec3f(dot(x0, x0), dot(x1, x1), dot(x2, x2));
    let n = vec3f(dot(g0, x0), dot(g1, x1), dot(g2, x2));
    var w = max(0.5 - d, vec3f(0.0));
    w = w * w;
    return saturate(0.5 + 36.0 * dot(w * w, n));
}

// Smooth gradient noise (simplex) in 2D that tiles every period (both > 0): 2
// independent channels, each 0-1, centred on 0.5, with features about 0.7
// across, stretched to fit whole grid cells into each period. Periods up to
// 100 each way don't repeat within. For periods 1-64, seeds at least twice
// the larger period apart (mod 256) give unrelated noise; closer ones can
// give shifted copies.
fn bloxdGradientNoise2dPeriodic(p: vec2f, period: vec2f, seed: vec2i) -> vec2f {
    let steps = max(round(period * vec2f(1.2247449, 0.70710678)), vec2f(1.0));
    // Wrapped to one period first, so far out only this division rounds.
    let r = p / period;
    let ab = (r - floor(r)) * steps * vec2f(0.577350269189626, 1.0);
    let q = vec2f(ab.x + ab.y, ab.x - ab.y);
    let s = floor(q + dot(q, vec2f(0.366025403784439)));
    let x0 = q - s + dot(s, vec2f(0.211324865405187));
    let i1 = select(vec2f(0.0, 1.0), vec2f(1.0, 0.0), x0.x > x0.y);
    let x1 = x0 - i1 + 0.211324865405187;
    let x2 = x0 - 0.577350269189626;
    let c = vec2i(s);
    // Corners wrap to the period as i + j and i - j do: the first by its
    // remainder, the others 0-2 steps on along i + j and -1-1 along i - j.
    let wrap = vec2i(steps);
    let span = 2 * wrap;
    let m = (vec2i(c.x + c.y, c.x - c.y) + wrap) % span;
    let first = select(m, m + span, m < vec2i(0)) - wrap;
    var u = first.x + vec3i(0, 1, 2);
    var v = first.y + vec3i(0, i32(i1.x) - i32(i1.y), 0);
    u = select(u, u - span.x, u >= vec3i(wrap.x));
    v = select(v, v - span.y, v >= vec3i(wrap.y));
    v = select(v, v + span.y, v < vec3i(-wrap.y));
    // u + v is even, so the shifts halve exactly.
    let tx = ((u + v) >> vec3u(1u)) + seed.x;
    let ty = ((u - v) >> vec3u(1u)) + seed.y;
    let g0 = bloxdValueNoise2dLattice(vec2i(tx.x, ty.x)) * 2.0 - 1.0;
    let g1 = bloxdValueNoise2dLattice(vec2i(tx.y, ty.y)) * 2.0 - 1.0;
    let g2 = bloxdValueNoise2dLattice(vec2i(tx.z, ty.z)) * 2.0 - 1.0;
    let d = vec3f(dot(x0, x0), dot(x1, x1), dot(x2, x2));
    let nx = vec3f(dot(g0.xy, x0), dot(g1.xy, x1), dot(g2.xy, x2));
    let ny = vec3f(dot(g0.zw, x0), dot(g1.zw, x1), dot(g2.zw, x2));
    var w = max(0.5 - d, vec3f(0.0));
    w = w * w;
    return saturate(0.5 + 36.0 * vec2f(dot(w * w, nx), dot(w * w, ny)));
}

// Smooth gradient noise (simplex) in 3D: one channel, 0-1, centred on 0.5
// and mostly within 0.25-0.75; 0.5 at its grid's corners, e.g. at integer
// coordinates that sum to a multiple of 3. Repeats along slanted directions,
// the shortest about 34; a plane of constant z only every 362.
fn bloxdGradientNoise3d(p: vec3f) -> f32 {
    let s = floor(p + dot(p, vec3f(1.0 / 3.0)));
    let x0 = p - s + dot(s, vec3f(1.0 / 6.0));
    // One strict test, so ties (as at every integer p) step along x, then y.
    let e = vec3f(step(x0.yz, x0.xy), select(0.0, 1.0, x0.z > x0.x));
    let i1 = e * (1.0 - e.zxy);
    let i2 = 1.0 - e.zxy * (1.0 - e);
    let x1 = x0 - i1 + 1.0 / 6.0;
    let x2 = x0 - i2 + 1.0 / 3.0;
    let x3 = x0 - 0.5;
    let k = vec2i(15, 109);
    let c = vec3i(s);
    let a = c.xy + c.z * k;
    let o1 = vec3i(i1);
    let o2 = vec3i(i2);
    let g0 = bloxdValueNoise2dLattice(a).xyz * 2.0 - 1.0;
    let g1 = bloxdValueNoise2dLattice(a + o1.xy + o1.z * k).xyz * 2.0 - 1.0;
    let g2 = bloxdValueNoise2dLattice(a + o2.xy + o2.z * k).xyz * 2.0 - 1.0;
    let g3 = bloxdValueNoise2dLattice(a + 1 + k).xyz * 2.0 - 1.0;
    let d = vec4f(dot(x0, x0), dot(x1, x1), dot(x2, x2), dot(x3, x3));
    let n = vec4f(dot(g0, x0), dot(g1, x1), dot(g2, x2), dot(g3, x3));
    var w = max(0.5 - d, vec4f(0.0));
    w = w * w;
    return saturate(0.5 + 33.0 * dot(w * w, n));
}

// Smooth gradient noise (simplex) in 4D: one channel, 0-1, centred on 0.5
// and mostly within 0.3-0.7. Repeats along slanted directions, the shortest
// about 14; a 3D cut of constant w only every 362. E.g. for seamless 2D loops,
// with time on a circle in z and w.
fn bloxdGradientNoise4d(p: vec4f) -> f32 {
    let s = floor(p + dot(p, vec4f(0.309016994374947)));
    let x0 = p - s + dot(s, vec4f(0.138196601125011));
    // Each axis's rank by offset: corners step along the largest first.
    let isX = step(x0.yzw, x0.xxx);
    let isYZ = step(x0.zww, x0.yyz);
    let rank = vec4f(isX.x + isX.y + isX.z, 1.0 - isX.x + isYZ.x + isYZ.y,
        2.0 - isX.y - isYZ.x + isYZ.z, 3.0 - isX.z - isYZ.y - isYZ.z);
    let i1 = saturate(rank - 2.0);
    let i2 = saturate(rank - 1.0);
    let i3 = saturate(rank);
    let x1 = x0 - i1 + 0.138196601125011;
    let x2 = x0 - i2 + 0.276393202250021;
    let x3 = x0 - i3 + 0.414589803375032;
    let x4 = x0 - 0.447213595499958;
    let kz = vec2i(15, 109);
    let kw = vec2i(195, 223);
    let c = vec4i(s);
    let a = c.xy + c.z * kz + c.w * kw;
    let j1 = vec4i(i1);
    let j2 = vec4i(i2);
    let j3 = vec4i(i3);
    let o1 = j1.xy + j1.z * kz + j1.w * kw;
    let o2 = j2.xy + j2.z * kz + j2.w * kw;
    let o3 = j3.xy + j3.z * kz + j3.w * kw;
    let g0 = bloxdValueNoise2dLattice(a) * 2.0 - 1.0;
    let g1 = bloxdValueNoise2dLattice(a + o1) * 2.0 - 1.0;
    let g2 = bloxdValueNoise2dLattice(a + o2) * 2.0 - 1.0;
    let g3 = bloxdValueNoise2dLattice(a + o3) * 2.0 - 1.0;
    let g4 = bloxdValueNoise2dLattice(a + 1 + kz + kw) * 2.0 - 1.0;
    let d0 = vec3f(dot(x0, x0), dot(x1, x1), dot(x2, x2));
    let d1 = vec2f(dot(x3, x3), dot(x4, x4));
    let n0 = vec3f(dot(g0, x0), dot(g1, x1), dot(g2, x2));
    let n1 = vec2f(dot(g3, x3), dot(g4, x4));
    var w0 = max(0.5 - d0, vec3f(0.0));
    var w1 = max(0.5 - d1, vec2f(0.0));
    w0 = w0 * w0;
    w1 = w1 * w1;
    return saturate(0.5 + 32.0 * (dot(w0 * w0, n0) + dot(w1 * w1, n1)));
}

// Every hook here returns its engine default. Modify the return values to start
// building a shader pack. If you delete a hook, the default is used instead.

// All blocks but water and block models use terrain hooks.
#ifndef BLOXD_STRICT
// Strict games keep terrain where it is. Without the #ifndef, this hook would
// turn the whole shader pack off there.
fn bloxdTerrainVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return bloxdDefaultVertex(vertex);
}
#endif

fn bloxdTerrainSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return bloxdDefaultSurface(surface);
}

fn bloxdTerrainLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    return bloxdDefaultLight(surface, light);
}

// Water uses liquid hooks. To share code with another hook, define a function
// and call it from both places.
#ifndef BLOXD_STRICT
fn bloxdLiquidVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return bloxdDefaultVertex(vertex);
}
#endif

fn bloxdLiquidSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return bloxdDefaultSurface(surface);
}

fn bloxdLiquidLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    return bloxdDefaultLight(surface, light);
}

// Models: block models such as slabs and plants, items, players and mobs.
#ifndef BLOXD_STRICT
fn bloxdModelVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return bloxdDefaultVertex(vertex);
}
#endif

fn bloxdModelSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return bloxdDefaultSurface(surface);
}

fn bloxdModelLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    return bloxdDefaultLight(surface, light);
}

// The Earth sky, which most games show, uses the sky hook. Skyboxes and the
// sun, moon and stars don't use hooks.
fn bloxdSkyLight(sky: BloxdSkyIn) -> BloxdSky {
    return bloxdDefaultSkyLight(sky);
}
```

</details>

<details>

<summary>

### Update 1

</summary>

```wgsl
// The Bloxd shader pack API, apiVersion 5. Read-only, prepended to all packs.

struct BloxdPackInputs {
    seconds: f32,
    lit: u32,
    renderOffset: vec3i,
    sunDirection: vec3f,
    eyePosition: vec3f,
}
@group(3) @binding(0) var<uniform> bloxdPackInputs: BloxdPackInputs;

const bloxdPi: f32 = 3.1415926535898;
const bloxdTau: f32 = 6.2831853071796;

// Blocks along each side of a chunk.
const bloxdChunkSize: i32 = 32;

// These functions return the same value for the entire frame.

// The camera's render position.
fn bloxdEyePosition() -> vec3f {
    return bloxdPackInputs.eyePosition;
}

// Integer distance, in blocks: render position + this offset = world position.
// Changes as the player travels, so render positions stay close to 0,0,0.
// See bloxdWorldPosition for one way to use it.
fn bloxdRenderOffset() -> vec3i {
    return bloxdPackInputs.renderOffset;
}

// The unit vector towards the sun, in world orientation; 0 when there's no sun.
fn bloxdSunDirection() -> vec3f {
    return bloxdPackInputs.sunDirection;
}

// Seconds since the page loaded. As an f32, it has sub-millisecond precision
// for the first 4.5 hours. Get a recurring timer using bloxdSeconds() % period.
fn bloxdSeconds() -> f32 {
    return bloxdPackInputs.seconds;
}

// Whether block and sky lighting is on. When it's off, BloxdLightIn's
// blockLight and heldLight are 0, and its skyLight and light colours are 1.
fn bloxdLit() -> bool {
    return bloxdPackInputs.lit != 0u;
}

// What kind of block, item or lifeform a face is. Any number of flags may be
// set, possibly even none. For example, sandstone is sand and rock.
struct BloxdFlags {
    opaque: bool,     // Opaque blocks, i.e. full cubes with no gaps or holes.
    emissive: bool,   // Blocks that emit light, e.g. lava and glowing ores.
    vegetation: bool, // Leaves, grass blocks and leafy plants, e.g. tall grass.
    dirt: bool,       // Soil, grass blocks included. Rocky Dirt is rock too.
    sand: bool,       // Sand, Red Sand and every sandstone, which is rock too.
    rock: bool,       // Stone variants, and more, e.g. gravel, ores and magma.

    // Drawn as block models, so never part of terrain or flagged as opaque.
    slab: bool,       // Half blocks.
    stairs: bool,     // Stairs and corner stairs.
    flat: bool,       // Planes, e.g. tall grass, flowers, crops and cobwebs.

    placed: bool,     // Blocks placed as part of chunks. Not items or vehicles.
    held: bool,       // Items in a hand, in first or third person.
    dropped: bool,    // Dropped items, on the ground, on a belt or in a pipe.
    thrown: bool,     // Items in flight, e.g. snowballs, arrows and rockets.

    lifeform: bool,   // Players, mobs and NPCs. Includes armour and cosmetics.
}

// Convert a render position to a world position, with possible f32 inaccuracy.
fn bloxdWorldPosition(position: vec3f) -> vec3f {
    return position + vec3f(bloxdRenderOffset());
}

struct BloxdVertexIn {
    position: vec3f,      // Render position.
    normal: vec3f,        // Unit vector pointing away from the face.
    localPosition: vec3f, // A model's local coordinates. 0 for terrain/liquid.
    flags: BloxdFlags,    // What kind of block, item or lifeform.
}

struct BloxdVertex {
    position: vec3f,      // The render position output.
}

struct BloxdSurfaceIn {
    colour: vec3f,        // RGB colour = texture * tint * ambient occlusion.
    alpha: f32,           // Opacity.

    // Enchanted items and armour only, all 0 for anything else.
    enchantTier: u32,     // 1-5 for Tier 1-5.
    enchantColour: vec4f, // RGB enchant colour, and its animated alpha.
    enchantSpeed: f32,    // How fast the pattern moves, faster at higher tiers.

    // Players and mobs only, 0 for anything else: RGB overlay colour, e.g. the
    // red flash when hurt, and its alpha. bloxdLitColour mixes it into colour.
    overlayColour: vec4f,

    // These mean the same as in BloxdVertexIn, after the vertex hook.
    position: vec3f,      // Render position.
    normal: vec3f,        // Unit vector pointing away from the face.
    localPosition: vec3f, // A model's local coordinates. 0 for terrain/liquid.
    flags: BloxdFlags,    // What kind of block, item or lifeform.

    // These are all 0 if the face has no texture. Most models use textureId 0.
    textureId: u32,       // This face's texture. Compare with bloxdTextureId*.
    textureRotation: u32, // Quarter turns clockwise, which bloxdTexel applies.
    uv: vec2f,            // The texture spans 0-1. fract(uv) is drawn.
    mipLevel: f32,        // Texture mipmap level. 0 = full size, 1 = half, etc.
}

struct BloxdSurface {
    colour: vec3f,        // RGB colour output.
#ifdef BLOXD_ALPHA
    alpha: f32,           // Opacity output.
#endif
    emission: vec3f,      // Emissive RGB, added after lighting, before fog.
    enchantColour: vec4f, // Enchant output, mixed in by bloxdLitColour.
    overlayColour: vec4f, // Overlay output, mixed in by bloxdLitColour.
}

// blockLight, skyLight and heldLight are 0-1, from the 0-15 light levels on an
// ease-out curve, e.g. 6->0.45, 12->0.92. They all exclude ambientLightColour.
// bloxdLitColour lights a surface from these as the engine does.
struct BloxdLightIn {
    litColour: vec3f,  // Lit and enchanted RGB colour, before emission and fog.
    directional: f32,  // Summed Lambert from directional lights; 0 if none.
    diffuse: vec3f,    // The material's RGB response to directional light.
    emissive: vec3f,   // The material's RGB glow, added to directional light.
    ambient: vec3f,    // RGB ambient colour, added to directional light.
    blockLight: vec3f, // RGB block light; 0 when !bloxdLit().
    skyLight: f32,     // Sky light; 1 when !bloxdLit().
    ambientLightColour: vec3f, // Minimum RGB light; 1 when !bloxdLit().
    skyLightColour: vec3f, // RGB colour of skyLight; 1 when !bloxdLit().
    heldLight: vec3f,  // RGB held light; 0 when !bloxdLit() or no light held.
    fogColour: vec3f,  // The game's RGB fog colour; 0 when the game has no fog.
    fogAlpha: f32,     // 0 = no fog, 1 = only fogColour.

    // These are the same as in BloxdSurfaceIn.
    position: vec3f,      // Render position.
    normal: vec3f,        // Unit vector pointing away from the face.
    localPosition: vec3f, // A model's local coordinates. 0 for terrain/liquid.
    flags: BloxdFlags,    // What kind of block, item or lifeform.
    textureId: u32,       // This face's texture. Compare with bloxdTextureId*.
    textureRotation: u32, // Quarter turns clockwise, which bloxdTexel applies.
    uv: vec2f,            // The texture spans 0-1. fract(uv) is drawn.
    mipLevel: f32,        // Texture mipmap level. 0 = full size, 1 = half, etc.
}

struct BloxdLight {
    colour: vec3f, // RGB colour output.
}

struct BloxdOpaqueBehind {
    hit: bool,       // False where nothing opaque is behind (sky).
    position: vec3f, // The render position; 0 when !hit.
    distance: f32,   // From the camera; 0 when !hit.
}

fn bloxdDefaultVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return BloxdVertex(vertex.position);
}

fn bloxdDefaultSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return BloxdSurface(
        surface.colour,
#ifdef BLOXD_ALPHA
        surface.alpha,
#endif
        vec3f(0.0),
        surface.enchantColour,
        surface.overlayColour,
    );
}

// Apply this fragment's fog to colour, as the engine does.
fn bloxdApplyFog(colour: vec3f, light: BloxdLightIn) -> vec3f {
    return mix(colour, light.fogColour, light.fogAlpha);
}

// How the face's material and angle light it: directional light on its
// diffuse colour, plus its emissive and ambient terms, clamped to 0-1.
fn bloxdShading(light: BloxdLightIn) -> vec3f {
    let diffuse = light.directional * light.diffuse;
    return saturate(diffuse + light.emissive + light.ambient);
}

// The world's light at this fragment: the brightest of block, sky and held
// light, none below ambientLightColour.
fn bloxdWorldLight(light: BloxdLightIn) -> vec3f {
    let ambientLight = light.ambientLightColour;
    let blockLight = ambientLight + light.blockLight * (1.0 - ambientLight);
    let skyLight = mix(ambientLight, light.skyLightColour, light.skyLight);
    let heldLight = ambientLight + light.heldLight * (1.0 - ambientLight);
    return max(max(blockLight, skyLight), heldLight);
}

// The surface's colour lit as the engine does, before emission and fog:
// mixed with overlayColour, then bloxdShading, then mixed with
// enchantColour, then bloxdWorldLight.
fn bloxdLitColour(surface: BloxdSurface, light: BloxdLightIn) -> vec3f {
    let overlay = surface.overlayColour;
    let overlaid = mix(surface.colour, overlay.rgb, overlay.a);
    let shaded = bloxdShading(light) * overlaid;
    let enchant = surface.enchantColour;
    let enchanted = mix(shaded, enchant.rgb, enchant.a);
    return max(enchanted * bloxdWorldLight(light), vec3f(0.0));
}

fn bloxdDefaultLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    let lit = bloxdLitColour(surface, light);
    return BloxdLight(bloxdApplyFog(lit + surface.emission, light));
}

// All blocks but water and block models use terrain hooks.
#ifndef BLOXD_STRICT
// Strict games keep terrain where it is. Without the #ifndef, this hook would
// turn the whole shader pack off there.
fn bloxdTerrainVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return bloxdDefaultVertex(vertex);
}
#endif

fn bloxdTerrainSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return bloxdDefaultSurface(surface);
}

fn bloxdTerrainLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    return bloxdDefaultLight(surface, light);
}

// Water uses liquid hooks. To share code with another hook, define a function
// and call it from both places.
#ifndef BLOXD_STRICT
fn bloxdLiquidVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return bloxdDefaultVertex(vertex);
}
#endif

fn bloxdLiquidSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return bloxdDefaultSurface(surface);
}

fn bloxdLiquidLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    return bloxdDefaultLight(surface, light);
}

// Models: block models such as slabs and plants, items, players and mobs.
#ifndef BLOXD_STRICT
fn bloxdModelVertex(vertex: BloxdVertexIn) -> BloxdVertex {
    return bloxdDefaultVertex(vertex);
}
#endif

fn bloxdModelSurface(surface: BloxdSurfaceIn) -> BloxdSurface {
    return bloxdDefaultSurface(surface);
}

fn bloxdModelLight(surface: BloxdSurface, light: BloxdLightIn) -> BloxdLight {
    return bloxdDefaultLight(surface, light);
}
```

</details>

</details>

</details>

<details>
  
<summary>

> # ROUGH TUTORIAL OF `WGSL`

</summary>

---

Expected Knowledge:
- Standard JS knowledge
- A Understanding of Types

### JS vs WGSL

```js
var a = 1;
let c = 3;
function d(e) { return e * 2; }
```

```wgsl
var a: f32 = 1;
let c: f32 = 3;
fn d(e: f32) -> f32 { return e * 2; }
//note how you need variable, argument, and return types stated
```

### Syntax

```wgsl
// For
for (var i = 0; i < 10; i++) { ... }

// If
if (i < 5) {
  ...
} else if (i > 7) {
  ..
} else {
  ...
}

// While
var j = 0;
while (j < 5) {...}

// Loop
var k = 0;
loop {
  k++;
  if (...) {
    break; // Break
  }
  break if (...); // Break if
  
}

continue
for (var i = 0; i < 10; ++i) {
  if (i % 2 == 1) {
    continue; // Continue
  }
  ...
  continuing { // Continuing
    // continue goes here
    ...
  }
}

if (v < 0.5) {
  discard; // Discard
}
// discard exits the shader. It can only be used in a fragment shader.

// Switch
var a : i32;
let x : i32 = generateValue();
switch x {
  case 0: {      // The colon is optional
    a = 1;
  }
  default {      // The default need not appear last
    a = 2;
  }
  case 1, 2, {   // Multiple selector values can be used
    a = 3;
  }
  case 3, {      // The trailing comma is optional
    a = 4;
  }
  case 4 {
    a = 5;
  }
}
// switch only works with u32 or i32 and cases must be constants.
```
so unlike JS, WGSL is a strongly typed language, so it needs to know the type of all things, however there are good shortcuts for this

### Inference
so instead of having to declare all your types, it can infer your type
- Simple
```wgsl
fn f() -> bool { return false; }

// 32 Bit
1i   // i32
1u   // u32
1f   // f32
1.0f // f32

// 16 Bit
1h   // f16
1.0h // f16

// Compile Type
1    // AbstractInt
1.0  // AbstractFloat

// Inference
f() // inferred as bool
```
- Vector
```wgsl
let a = vec4<f32>(1, 2, 3, 4);
let b = vec4f(1, 2, 3, 4);
// both are same type
```

### Types
- Simple Types
```wgsl
i32  // 32 bit signed int
u32  // 32 bit unsigned int
f32  // 32 bit float
bool // boolean

// COMPILE ONLY
AbstractInt // undecided int type
AbstractFloat // undecided float type
```
- Read/Write
```wgsl
var a = 1 // is equivalent of `let` in JS
let b = 1 // is equivalent of `const` in JS

const c = 1 // is a compile time constant
```
- Vectors
```wgsl
// Declare
let a = vec4<f32>(1, 2, 3, 4); // 4 f32 s
let b = vec4<f32>(4, 3, 2, 1); // 4 f32 s

let uint = vec3<u32>(3.4, 5.6, 7.8); // 3 u32 s
let sint = vec2<i32>(1, -2); // 2 i32 s

// Accessing
a.z;   // via x,y,z,w
a.b;   // via r,g,b,a
a[2];  // via array element accessors

// Swizzles
a.zx;   // via x,y,z,w
a.br;   // via r,g,b,a
vec2<f32>(a[2], a[0]);
a.xzz // even repeat elements

// Insertion
vec4f(1, 2, 3, 4);
vec2f(2, 3);
vec4f(1, a.xx, 4);
vec4f(1, a.yz, 4);
vec4f(a.xyz, 4);
vec4f(1, a.yzw);
// all the same type
// it just inserts the vector into the longer vector

// Operations
a + b; // vec4f(5, 5, 5, 5)
a * b; // vec4f(4, 6, 6, 4)
a - b; // vec4f(-3, -1, 1, 3)
mix(a, b) // vec4f(1, 2, 2, 1)
```
- Matrix
```wgsl
// `mat[numVectors]x[vectorSize]<[type]>`
let a: mat4x4<f32> = ...
let b: mat4x4f = ...
let c = mat4x4f(...);
let v = vec4f(1, 2, 3, 4);

a[2];   // vec4f of the 3rd vector of a
a * v;  // vec4f and the result of a * b ( * being used as dot product )
```
- Array
```wgsl
// `array<[type],[numElements]>`
let a = array<f32, 5>;   // an array of five f32s
let b = array(vec3f(1,2,3), vec3f(4,5,6), vec3f(7,8,9));
```
- Function
```wgsl
// `fn [name]([params]) -> [returnType] {[body]}`
fn add(a: f32, b: f32) -> f32 {
  return a + b;
}
```
## Conversion
Since it is a strongly typed language you cant auto convert one to another
```wgsl
let a = 1;     // a is an i32
let b = 2.0;   // b is a f32
let c = a + b; // ERROR can't add an i32 to an f32
```
and instead must do
```wgsl
let a = 1; // a is an i32
let b = 2.0; // b is a f32
let c = f32(a) + b; // ok
let d = 1 + 2.0; // d is a f32 // AbstInt + AbstFloat = AbstFloat = f32 //then becomes decided
```

Now imma leave the rest to
- https://webgpufundamentals.org/webgpu/lessons/webgpu-wgsl.html
- https://webgpufundamentals.org/webgpu/lessons/webgpu-wgsl-function-reference.html

But that has been a rough tutorial into WGSL
---

</details>

