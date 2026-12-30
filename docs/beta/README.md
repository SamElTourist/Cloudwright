# Cloudwright 0.2.3-beta.62

Cloudwright reads your Elite Dangerous journals and draws weather around the planet you are visiting. This Windows x64 beta targets Elite Dangerous Odyssey.

**Standalone edition.** Install this edition if you use Cloudwright by itself. For ED-UP, EDHM and the tested VR configuration use the separate beta.61 compatibility release. Native DX12 is not supported.

## Install or update

For the VR, ED-UP and EDHM edition see [EDHM setup](EDHM-COMPATIBILITY.md) and [ED-UP setup](ED-UP-COMPATIBILITY.md). Download the [compatibility beta](https://github.com/SamElTourist/Cloudwright/releases/tag/v0.2.3-beta.61-edup-edhm.1).

1. Extract the whole ZIP into its own folder and keep the `3DMigoto` folder beside `Cloudwright.exe`. Close Elite Dangerous and any running copy of Cloudwright.
2. Run `Cloudwright.exe`, open **Game**, and check the game folder. It should contain `EliteDangerous64.exe`. Select **Install** or **Update**.
3. Start Elite and leave Cloudwright running. The **Now** page shows the body and its forecast. A Detailed scan from an earlier visit counts. **Find weather nearby** lists every landable world you have scanned that has weather, nearest first, ten to a page. **Copy** puts a world's system name on the clipboard for the galaxy map's search.
4. To remove the mod, close Elite, open **Game**, and select **Uninstall**. The installer keeps backups of the previous DLL and configuration and disables the EDCAS shader include while Cloudwright is installed.

## New in this beta

Each has a switch under **Game > Test effects** unless it says otherwise. Switch one on at a time.

- **Fixed in beta.47:** precipitation no longer draws over the upper-left part of the scene when Performance or Auto lowers the weather resolution.
- **New in beta.46: Go through every effect takes its time.** Each effect stays for 10 to 35 seconds. Sandstorms, dust devils, tornadoes and fire whirls could be over before they had come; now they come in time.
- **New in beta.45: a darker window** in the orange of a ship's cockpit. The weather is the same as in beta.44.
- **New in beta.44: a licence of its own.** Free to use, all rights reserved. The weather is the same as in beta.43. 3DMigoto now lies in a folder beside `Cloudwright.exe`; keep the two together. The program has an icon.
- **New in beta.43: reflections.** Rocks, walls, ships, clouds, stars, the aurora and lightning stand in puddles while you have them in view, with ripples that follow the wind.
- **New in beta.43: five kinds of tornado.** A winding rope, a cone, a pipe, a wide wedge, and one with small whirls in its foot. Each comes down, grows, thins out and tears. Some bring rain, a slim second one or lightning inside.
- **New in beta.43: drops on the canopy and helmet** in uneven patches and shapes. They meet, turn, rest and split.
- **New in beta.42: Go through every effect,** on the **Game** page under **Frame rate**. It shows every test effect by itself for 10 to 35 seconds and lists what each costs. Look round during storms, tornadoes and eruptions. It takes about twenty minutes, on a planet with air.
- **New in beta.41: Picture quality,** on the **Game** page. **Full** and **Balanced** draw all weather at the full size of the picture, **Performance** at half of it, as up to now. **Auto**, the start value, begins as Performance and gets finer while your frame rate stays above the goal you set (45). Full can take about three times as long to draw as Performance.
- **Faster in beta.41:** aurora, rain, snow, lava, ash, mist and far lightning at the same quality.
- **Mended in beta.41:** far clouds were cut into level slices, the end of a sandstorm looked cut off flat, clouds near you could be missing above their own shadows, and a tornado that had drawn up left a dark slab in the clouds. Far clouds have slightly other outlines now, at every quality.
- **New in beta.40:** weather fronts that travel over the land, fuller clouds seen from space, and snow that fades out under high clouds.
- **Mended in beta.40:** stars no longer shine through rain, no shelf cloud stands alone without its storm, and gas giants get no weather meant for landable worlds.
- **Inside, in beta.40:** the aurora and falling rain or snow are drawn in passes of their own, which costs less.
- **New in beta.39:** the far fight on the ground sounds of a real field gun, nine recorded shots from three batteries.
- **Mended in beta.39:** dots in the cloud of a sandstorm close by, and a bright level band across the land inside one.
- **Mended in beta.38:** a dark shape that stayed on the screen on foot, racing sand on the walls of buildings, and a bright level line across a settlement before a sandstorm.
- **New inside.** Parts of the app and of the shaders were written anew. The weather should look as it did in beta.36.
- **Clouds at night under an aurora** take its light on their shape instead of standing black or evenly grey before it.
- **Faster.** Clouds are laid over the picture once a frame instead of up to four times, and the aurora costs less.
- **Effects stay in their place as you move.** Lava, ash, plumes, sandstorms and tornadoes no longer race or slide when the weather changes or you fly.
- **Closer strikes.** One in ten lands 0.8 to 3.5 km away. Far strikes stay in one piece as they fade.
- **New thunder,** built from the strokes you see, with a crack when it is near.
- **How a battle in orbit ends:** the last wreck burns up or falls, by the planet's air. Its blasts light clouds and land, and a far fight flickers on the horizon with a low rumble.
- **Blood on your own visor** when you are hurt on foot. Sharp spatter that runs down the glass, thins and dries. Off until you want it, in the settings.
- **Snow and rain in the distance** have soft sides and take the evening light.
- **Stars twinkle as much as the air allows,** and stand still where it is thin.
- **Light rain on the helmet** is single drops, and rain steps back while thunder rolls.
- **Volcanoes are felt first:** a thud through the ground, then the sound through the air.
- **Clouds seen from space.** From high up they are one lit surface with weather systems, clear lands and spirals, different on every planet, instead of a carpet of dots. They cost much less from orbit.
- **Ground fog with depth.** It keeps its level as you look up and down, thins and thickens in patches, and hills stand out of it. It is no longer a flat wall, and it warms at sunrise.
- **Clouds and dust no longer race past** for a few seconds when the weather changes.
- **Lightning that differs.** Strikes and crawlers come in many builds: forked, branched over half the sky, single, with several uneven strokes. Storms change their character with time.
- **Pools mirror the real sky** above them: clouds, aurora, lightning, the battle. Stars no longer smear over wet ground.
- **The battle in orbit up close:** hulls keep their shading at night, wrecks have torn frames and drifting pieces, and it fades out softly as you climb towards it.
- **Rainbows** are faint and clear, without a bright disc inside.
- **A battle in orbit.** Federation and Empire warships jump in high over the planet, fight and leave, seen from the ground and best at night. Off until you want it: **A battle in orbit** in the settings, under **Night sky**. It keeps on while you are in a fight on the ground.
- **A forecast of its own.** Clouds, fog, wind and sandstorms are worked out anew from the scan. Some cold, calm worlds lose their sandstorms or clouds, a few gain some.
- **Lightning keeps its place** over the land while you move, and crawlers begin some 10 km off or more instead of right above you.
- **Larger puddles,** clear splashes, and no snow or frost lying on wet ground.
- **Embers and ash keep their places** as you turn and fly, and thin ash no longer tears a hole in a red sky.
- **Frame rate.** What is switched off now stops costing time after a few seconds, and sunbeams cost much less.
- **Embers and ash in flight** thin out and fade as you speed up, instead of streaming past as bright lines.
- **Tornadoes turn.** Streaks wind round the funnel, fast enough to see.
- **Each kind of storm shows as itself**, every time you switch one on.
- **Sandstorms from the outside of your buggy.** It no longer vanishes in the dust but for its wheels.
- **Far rain and snow** hang as soft curtains, without straight upright edges.
- **Ash plumes** have depth, take the lava's light, and show your lamps inside them.
- **Hot air over lava** bends the view behind it.
- **Nothing on the metal.** Flakes, drops and dust keep to the glass of the canopy.
- **Tornadoes** under heavy storm clouds, slim spouts under heaped ones, fire whirls over lava and snow devils on snowy, windy worlds. Look round: some stand up to 15 km off.
- **Lava fountains and great eruptions.** At the vents of lava worlds, some minutes at a time, with lightning in the ash.
- **Rare clouds.** Lens clouds, pouches under a storm and the shelf before one; mother-of-pearl and night-shining clouds in twilight.
- **Sharper lava.** Lava on the ground is drawn at the picture's full size now, not half: thin bright cracks and clean shores. Cracks end here and there instead of closing into drawn rings, and the crust of pools is black at night.
- **Mist.** Morning mist in the valleys and low over the ground, steam over wet ground when the sun is on it, cold gas creeping over ice. Its own switch is in the settings.
- **Volcano smoke from close by** has soft edges and shading, without grain or torn patches.
- **Dust devils** have more body and a skirt of sand round the foot.
- **Spawn in view.** A card on the **Game** page that sends a lightning strike, a crawler, red sprites, a blue jet or a glowing ring straight ahead of you, five times, five seconds apart. Best at night.
- **Clouds at night** pass on the light of the sky behind them instead of standing black before the stars.
- **Your lamps in cloud and fog.** Ship lights show as beams with drifting wisps while you are inside a cloud.
- **Dust, ash, meltwater, clear ice and dried drops on the glass**, on the canopy and on the helmet visor. They build up and go over minutes, and rain washes dust off in tracks. Six switches in the group **On the glass**; its own switch is in the settings.
- **Light pillars, mirages, St. Elmo's fire, ball lightning and the zodiacal light.** Pillars stand over lamps on still, freezing nights; pools shimmer on hot ground by day.
- **More sounds.** Hail, molten rain, ash, lava, lava fountains, eruptions, volcanoes, embers, sand, dust devils, fireballs and frost. Lava, fountains, embers and hail are shaped after real recordings, and far-off rumbles no longer sound like a different noise in each ear.
- **A softer rainbow** that comes and goes along its arc and fades close to you.
- **Lava** no longer breaks into dots from a distance, and flying through a cloud over it no longer turns the view flat orange.
- **Lightning** lights only the rain near it, not the whole sky at once.
- **Frost and drops** keep off the metal frame of the canopy.
- **Measure the frame rate**, on the **Game** page, tells what each kind of weather costs where you are.
- **Slower lightning.** Some flashes flicker or crawl for one to three seconds, and their thunder rolls on for up to forty.
- **Lightning seen from orbit.** Storms flicker on the night side.
- **Volcanoes.** Softer, more natural smoke, winding rivers of lava round the vent, and none of it fades out as you come near.
- **Sandstorms and lamps.** Your lights show in the dust.
- **Lava fields.** Glowing cracks, crusted pools and a red haze on molten worlds.
- **Ash fall, Embers, Molten rain, Hail, Sulphur frost** and **Falling haze**, by the planet's scan.
- **Turn everything off.** A button at the top of the window: the game as it is without Cloudwright, until you press it again.
- **Find weather nearby** sorts by distance, number of effects, planet type or name, and can show only worlds with one kind of weather.
- **Distant snow and rain** have soft edges instead of small squares, and take the colour of the haze on lava worlds.
- **Light snow and rain** no longer hide the land and the sky as much as heavy falls do.
- **Lava seen from the air** reads as thin glowing lines instead of strings of dots, and holds still better as you fly.
- **Thin clouds high up** are soft streaks now instead of small hard-edged puffs.
- **Sandstorms** from inside: no line at the horizon any more.
- **No sounds after Elite is closed.** They could go on while Windows still listed the ended game.
- **Clouds hang higher.** At least 2 to 5 km up, by the gravity, so they no longer lie in the valleys.
- **New default values:** cinematic clouds, full strength, thicker and softer, a little more fog. **Reset all** gives them to you; your own settings stay otherwise.
- **Test effects** in groups, seventeen more of them: aurora, airglow, cloud types, fog, canopy frost, blowing snow and dust, kinds of lightning.
- **Sandstorm** and **Dust devils.** A wall of dust comes from the west. Sight drops to a few hundred metres inside it.
- **Wet ground** and **Snow on the ground.** Puddles with smooth reflections, lying snow, frost in the morning, snow drifting in the wind, splashes in heavy rain.
- **Rain, Snow, Blizzard.** Redrawn outside the glass, only under cloud, with rain shafts in the distance.
- **Helmet visor.** Now drawn: earlier betas never showed it. Drops, flakes, frost and breath on foot, outside, on planets with air.
- **Rainbow and halos.** Look away from the sun for the bow, towards it for halos in thin cloud.
- **Lightning.** Its colour follows the planet's air. Crawlers run under the clouds; far storms throw red sprites, jets and elves.
- **Lava plumes** and **Ice geysers.** Ash columns bend with the wind; thin air gives umbrellas and jets.
- **Meteor shower** and **Fireballs.** Longer paths, bursts and drifting trains.
- **Weather sounds.** Thunder, rain, snow and wind in the ship, the rover and on foot. They have their own switch in the settings.
- **Clouds and sky.** Orange and mauve clouds at sunset, relief from orbit, sunbeams under a low sun, stars that fade by day. These need no switch.

## What to look for

- **Clouds.** Try **Broken puffy clouds** in daylight for separated cells, then **Thick cloud banks** for heavier bases. Enable **Volumetric clouds** and **Cloud shadows on the ground**. A side-lit deck makes the shape easier to see. Dense fog deliberately gives a different view.
- **Sunbeams.** On the day side of a scanned atmospheric planet, open **Game > Test effects > God rays**. Move below the deck and look towards the sun through a gap. The switch temporarily selects broken volumetric clouds and clears ground fog. Switching it off restores the forecast from your settings.
- **Meteor showers.** On the night side, look at open sky and enable **Game > Test effects > Meteor shower** to preview a busier shower. The regular shower schedule and artwork are the same as 0.2.2. Preview switches reset when the app closes.
- **Aurora.** On the night side of an active world, enable **Lights the ground and clouds** and look at terrain several hundred metres to a few kilometres away. The glow falls off with range and altitude.

See [known issues](KNOWN-ISSUES.md) for current visual checks. Cloudwright is free to use, all rights reserved: please don't upload it elsewhere or use parts of it in other mods ([LICENSE](../../LICENSE)). The licences of the parts made by others are in [NOTICE.md](../../NOTICE.md) and [THIRD-PARTY.txt](../../THIRD-PARTY.txt). 3DMigoto is under the GNU GPL v3; the complete [patched source](https://github.com/SamElTourist/Cloudwright/releases) used for the DLL is included with this download.

## Canopy update

Glass-anchored beads leave short trails. Snow builds frost near the frame. Try Game > Test effects > Rain or Snow below the deck on an atmospheric planet. Aurora illumination uses terrain albedo and surface angle.

## Capture a weather issue

If clouds or shadows flicker, leave Elite running and click **Capture weather issue** under **Weather diagnostics** as soon as you see it. The app saves up to ten seconds of recent frame timings and render-pass counters, along with the current system, body, and weather settings. The confirmation shows the path to the local JSON file. You can share that file with your bug report.

## Wet canopy

In rain, beads bend a small patch of the scene behind the glass. Look through a bead at the horizon or the edge of a cockpit light to see the displacement. Airborne rain varies in length and brightness, with softer ends. Use **Game > Test effects > Rain** below the cloud deck to preview it.
