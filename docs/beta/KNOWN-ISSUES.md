# Beta known issues

- Elite Dangerous can crash while closing with Cloudwright installed.

- **Gas giants and the surface scanner view** have no weather yet.
- **Clouds from about 65 km up** can show pale, see-through patches on the way down.
- **Picture quality Full** is heavy under thick cloud. Balanced can show a little grain on thin cloud.
- **A wide tornado close to you** costs a lot of frame rate at Full.
- **Reflections of ships and rocks are cut off** or vanish when the ship or rock itself leaves your view, for example as you turn.
- **The underside of a ship** shows only roughly in puddles when it is out of your view.
- **Sharp cloud edges** can flicker slightly at full size as you fly high above them.
- **Frost and drops on the glass** may be missing in some ships.
- **Tornadoes and passing sandstorms** have no sound of their own yet.
- **After an update of Elite** some effects can be missing until Cloudwright catches up.
- **The first visit to a new kind of place** can lack some effects. They come after the next start of the game.

## Details for testers

- **Twilight ridges.** The beta separates diffuse sky light from red direct sunlight in the fog, low clouds and their falling trails. The distant red ridge previously reported on Eol Prou WY-R d4-777 C 3 still needs a live dusk comparison. A screenshot with clouds on and one with them off at the same location would distinguish weather from terrain lighting.
- **Surface scanner and gas giants.** Cloudwright has yet to identify the draw calls needed for clouds in the Detailed Surface Scanner or animated gas-giant bands. The optional **Gas giant and scanner test** colours candidate shaders. Report the colour, view, and body. A frame capture in the relevant view can identify the pass when the probe misses.
- **Canopy variants.** Frost and drops depend on the ship's glass shader. Eight canopy variants now use scene lighting captured by Cloudwright. Live verification is still needed on individual ships. Liquid drops respond to estimated surface-relative velocity and the scanned surface gravity.
- **Dust from sandstorms on the glass.** Only sand racing over the ground and the test switch bring it so far. For a passing storm Cloudwright has to know that its own angle round the planet is Elite's longitude. The **Gas giant and scanner test** draws a bar with that angle on a planet with air: a screenshot of it with Elite's longitude in view settles it.
- **Tornadoes and passing sandstorms have no roar yet.** Cloudwright has to know its own longitude for that; the test bar above settles both.
- **Rare clouds** come and go by the planet and the hour. The switches under **Game > Test effects** show them at once; mother-of-pearl and night-shining clouds need twilight.
- **A battle in orbit** is best at night; by high day the ships are faint outlines.
- **Performance.** Volumetric lighting and god rays add GPU work. **Game > Measure the frame rate** tells what each kind of weather costs where you are. If it is too much, switch off the dearest, or try the thin cloud mode.
- **Game updates.** Elite shader hashes can change. The first visit to a new scene can export missing shaders. Restarting the game loads newly prepared replacement shaders.

- **Compatibility.** This standalone edition has no ED-UP or EDHM integration. Use the beta.61 compatibility edition for the tested VR setup. Standalone beta.62 requires independent in-game validation.
