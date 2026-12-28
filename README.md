# Sakura Ronin 桜浪人

A 3D samurai duel that runs in your browser, built with Claude and simple prompts. No coding and no 3D experience needed.

![The finished game](images/samurai-final-fight.webp)

**[Play the game free](https://drivenup.itch.io/sakura-ronin)** · **[Watch the video](https://www.youtube.com/watch?v=Goal12Ouh8k)**

This page has the prompts I used, step by step. Copy them, change them, and build your own game.

## What you need

| Tool | What it does | Price |
| --- | --- | --- |
| [Claude desktop app](https://claude.ai/download) | Builds the game and controls Blender | See the Claude site |
| [Blender](https://www.blender.org/download/) | Makes the 3D world | Free |
| [Blender MCP server](https://www.blender.org/lab/mcp-server/) | Connects Claude to Blender | Free |
| [Mixamo](https://www.mixamo.com) | Gives the samurai real sword moves | Free |
| [Shadowflame Samurai](https://sketchfab.com/3d-models/shadowflame-samurai-03def921ed814b3a9de5c5962b86a45c) | The player | Free, with credit |
| [Samurai Warrior](https://sketchfab.com/3d-models/samurai-warrior-a4c741e4e11d4caa942ad8e50041c202) | The enemy | Free, with credit |

Make one folder for the project, with a folder called `samurai-game` inside it. Use two chats in the Claude app: one **game chat** (steps 1, 4, 5, 6 and 7) and one **Blender chat** (steps 2 and 3).

## The steps

1. [The grey sword fight](#step-1-the-grey-sword-fight)
2. [The world in Blender](#step-2-the-world-in-blender)
3. [The two samurai](#step-3-the-two-samurai)
4. [Put it all together](#step-4-put-it-all-together)
5. [Light, petals and sound](#step-5-light-petals-and-sound)
6. [Better graphics and morning light](#step-6-better-graphics-and-morning-light)
7. [Menu, health bars and end screen](#step-7-menu-health-bars-and-end-screen)

---

## Step 1: The grey sword fight

Start with grey shapes only. First make the fight feel good, then make it look good.

![The grey sword fight](images/samurai-grey-fight.webp)

**Game chat:**

```text
Build a simple 3D samurai sword duel with Three.js and open it in the preview. Use only grey shapes for now: a flat round arena and two warriors with swords.

The fight lasts 2 minutes. I move with WASD, left click strikes, and holding right click blocks. The enemy clearly raises its sword before it strikes. If I block at the last moment, time slows down for a second and I get a free hit. Show two health bars and the clock.

The camera is low behind my warrior and always shows both fighters. When I press H, a sword turns red only while it can hit.

No menus, combos or levels. Test it yourself, and tune it so most fights last between one and a half and two minutes.
```

Both fighters only had one way to swing the sword, so I asked for more:

```text
Both warriors only swing the sword in one way. Give them three different samurai strikes: a big cut from above, a fast cut from the side, and a stab forward. Each one uses the whole body, with a step forward and a turn of the hips and shoulders, and the sword goes back to the ready position after it. Never use the same strike twice in a row. The enemy raises its sword differently for each strike, so I can see which one is coming. Keep the length of the fight the same.
```

Then I moved the game into my project folder:

```text
Move this whole game into my samurai-game folder, make sure it still runs from there, and keep working in that folder from now on.
```

---

## Step 2: The world in Blender

**Connect Claude to Blender first:**

1. Install Blender and open it.
2. In the Claude app, open **Customize**, then **Connectors**, and add **Blender**.
3. In Blender, open **Edit > Preferences > System** and turn on **Allow Online Access**. On a Mac, Preferences is in the **Blender** menu.
4. Open the [Blender MCP page](https://www.blender.org/lab/mcp-server/) next to Blender and drag the install button into Blender. Then drag it in a second time, because the first time only adds the source.
5. In **Preferences > Add-ons**, open **MCP** and check that it says the server is running. For me it started by itself.
6. Quit the Claude app completely and open it again.

**Blender chat:**

```text
In my open Blender scene, delete everything and build the world for a samurai duel, step by step so I can watch. The fight happens on flat ground in the middle.

1. A big old cherry tree in full bloom at the back left, 12 metres tall, with a thick dark trunk. Make the blossom in clumps with gaps, so the sky and the branches show through.
2. A Japanese temple close behind the fight, about 25 metres away on the right. Two floors, curved tiled roofs, red wooden pillars, stone steps and warm light in the windows.
3. Far away, a white Japanese castle on a hill, pine trees, more cherry trees and blue mountains.

The sun is low, behind the tree. Show me a quick test render and wait for my OK.

Then save three files in my samurai game folder: cherry_tree.glb and temple.glb, each under 70,000 triangles, and background.jpg, a 360 degree picture of only the far away things and the sky. Tell me the exact direction of the sun.
```

My first result looked like a toy. The fix was to give Claude a picture with the mood I wanted, and to say exactly what to change. **Attach your own reference picture** with this one:

![My first result looked like a toy](images/samurai-first-world-toy.webp)

```text
This looks like a toy, and I want it to look real. Use this picture as the reference for the mood, the light, the camera and the amount of detail, but keep it our own place, with pink cherry blossom instead of the red leaves. Change these things:

1. Camera: low, at the height of a person's waist, standing under the tree. A thick dark branch and lots of blossom hang over the top of the picture, close to us.
2. Blossom: no round balls. Use thousands of small real flowers and petals, with light shining through them and gaps where you see the sky.
3. Temple: closer and bigger on the right, partly behind the blossom. Old dark wood, worn planks, moss and plants on a curved tile roof, wooden stairs and stone lanterns. No bright red or orange.
4. Ground: covered in thousands of pink petals, with patches of sun and shadow, and grass at the edges.
5. Behind: big grey rocks with moss, old trees and a forest that fades into pale blue mist. The white castle is small and far away in the mist.
6. Light: bright warm sun from the back left, light beams through the mist, and strong contrast. No flat purple evening sky.
7. Materials: no plain flat colours. Use real free textures from Poly Haven for the wood, bark, rock, moss and ground.

Work on one thing at a time so I can watch. After each one, render the picture from this same camera. When all are done, compare it with my reference, list the five biggest differences and fix them. Do that three times.

Don't export anything until I say OK. After that, save everything in my samurai-game folder. The tree and the temple are separate GLB files, and everything far away is one 360 degree picture.
```

When you like it, tell Claude to export everything, the ground too. You should have `cherry_tree.glb`, `temple.glb`, `ground.glb` and `background.jpg` in your `samurai-game` folder. Also ask for the exact direction of the sun, because you need it in step 4.

![The final world in Blender](images/samurai-blender-world.webp)

**Tip:** give Claude a reference picture from the very first prompt. It saves a lot of time.

---

## Step 3: The two samurai

Download both samurai from Sketchfab as GLB files and put them in your project folder. I changed my enemy halfway, so this is my prompt with the final enemy already in it.

**Blender chat, with an empty scene:**

```text
Get my two samurai ready for Mixamo. They are in my project folder: shadowflame_samurai.glb is my player and samurai_warrior.glb is the enemy. Never change the original files. Start with an empty scene, do the player first, then the enemy, and work step by step so I can watch.

Player: put the skeleton in its rest pose so the arms go straight out, keep that shape, then remove the skeleton. Take the sword out of the hand and save it as player_sword.glb. Also remove any extra ball or empty object.

Enemy: arms straight out and nothing in the hands. The model is very heavy, so reduce it carefully and bake the lost detail into a normal map, so it still looks sharp up close. Keep the most detail on the helmet, face and chest. If the sword at the hip is stuck to the body, leave it there and make a separate katana for the hand. Save it as enemy_sword.glb.

Both: 1.8 metres tall, feet on the ground, facing forward, under 60,000 triangles, and keep all the armour and materials. Both swords have their handle at the centre point (0,0,0) with the blade pointing up.

Save these in the samurai-game folder: player.fbx and enemy.fbx for Mixamo, with small 1K pictures inside and under 50 MB each, and player_look.glb and enemy_look.glb with 2K pictures and the full materials, so the game can use the good look later.

Show me the front and back of each one before you export, and wait for my OK.
```

Then one small fix, so the enemy looks stronger:

```text
Make him bigger first: without the horns, the top of his helmet should be about 5 cm higher than the player's helmet, so he looks a little taller and stronger. Keep his feet on the ground, and don't change the size of the katana unless it looks too small for him. Remove both wrist cords cleanly, with no holes. Show me the player and the enemy side by side, then export all six files.
```

**Now the sword moves, in Mixamo:**

1. Click **Upload Character** and choose `player.fbx`. Mixamo refused my FBX file. If that happens to you, ask Claude to save the samurai as an OBJ file with its textures in one zip, and upload the zip.
2. Put the markers on the chin, wrists, elbows, knees and groin. Put the chin marker on the real chin, not on the helmet.
3. Search for "great sword" and download these moves as **FBX Binary, With Skin, 30 FPS** into `samurai-game`:

| Move in Mixamo | Used for |
| --- | --- |
| Great Sword Idle | Standing |
| Great Sword Walk (1), the one that goes forward, with In Place on | Walking forward |
| Great Sword Walk, the one that goes backwards | Stepping back |
| Great Sword Blocking | Blocking |
| Great Sword Impact | Getting hit |
| Great Sword Slash | Cut from above |
| Great Sword Slash (1) | Cut from the side |
| Great Sword High Spin Attack | Third strike |
| Two Handed Sword Death | Falling |

4. Upload the enemy the same way, download only **Great Sword Idle** for it, and name the file `enemy_idle.fbx`. It shares all the other moves with the player.

Mixamo has several moves with the same name, so your file names can be different. Check what each file does, and change the names in the next prompt if you need to.

![Great sword moves in Mixamo](images/samurai-mixamo-sword-moves.webp)

---

## Step 4: Put it all together

This is the hardest prompt, so expect a few mistakes. The positions and the sun direction are from my scene, so use your own numbers.

**Game chat, with a picture of your Blender scene attached:**

```text
Now replace the grey shapes with my real samurai and my real world. All the files are in our samurai-game folder. Don't change the fight rules, the timing or the health.

SAMURAI
- Player body and skeleton: "Great Sword Idle.fbx". Enemy: "enemy_idle.fbx". Both have a Mixamo skeleton.
- Those files have simple materials. Take the full materials from player_look.glb and enemy_look.glb, matched by material name.
- Moves, for both samurai: "Great Sword Idle" to stand, "Great Sword Walk (1)" to go forward, "Great Sword Walk" to step back, "Great Sword Blocking" to block, "Great Sword Impact" when hit, "Two Handed Sword Death" to fall.
- Strikes: for the cut from above use only the first cut of "Great Sword Slash", which is a combo. For the side cut use "Great Sword Slash (1)". Replace the stab with "Great Sword High Spin Attack".
- Speed each strike up or down so the raised sword matches the windup and the blade passes the opponent exactly when the hit counts. Remove the forward movement from the strike files, because the game moves the fighters itself.
- The enemy has fewer finger bones and longer legs than the player. Skip the finger moves for him, close his hands around the handle, and adjust the hip height so his feet stay on the ground.
- Put player_sword.glb and enemy_sword.glb in the right hands. The handle is at 0,0,0 and the blade points up. Both hands hold the handle in every move. Blend smoothly between moves.

WORLD
- Load cherry_tree.glb, temple.glb and ground.glb exactly where they are. Don't move or resize them. Put background.jpg all around as the sky.
- Remove the grey arena. Centre the fight near x 0, z 7, and don't let the fighters walk into the tree, the temple or the rocks.
- Start with the camera near x 1, y 1.2, z 12.5, looking past the fighters at the temple, so the blossom hangs over the top of the picture.
- With Y up, the direction towards the sun is (-0.718, 0.559, -0.415). Put the sun there, with soft shadows.

Keep the red sword on H, and let me press G to switch between the grey version and the real one.

When it runs, take screenshots of every move from the front and the side. Look for floating feet, bent swords, hands that miss the handle and armour that breaks, and fix them. Then tell me the frames per second.

I attached a picture of this same scene from Blender. Use it as the guide for the camera, the sun and the colours, and get as close as you can with simple light for now. We'll do the mist, light beams and petals in the next step.
```

If a sword or a foot looks wrong, send Claude a screenshot and say what is wrong in one sentence.

![Real samurai in the real world](images/samurai-real-models.webp)

---

## Step 5: Light, petals and sound

Attach two pictures: your Blender picture, and the reference picture from step 2.

**Game chat:**

```text
Now make it look and sound like a console game. The first picture is this same scene rendered in Blender: match its light, colours and mood as closely as you can. The second picture is only for the feeling of the light and the depth. Don't change the fight, the moves or where things stand. Work in the order below, and check that the game still runs after each part.

1. LIGHT
- Low warm sun through the blossom, long soft shadows and patches of sun on the ground. Shadows stay sharp near the fighters.
- Light beams through the tree, and thin mist that gets thicker far away, so the temple and forest have depth.
- A warm edge of sunlight around both samurai, so they stand out.
- Soft dark contact shadows under the feet, the armour and the roof.
- Light shines through the pink petals. Metal reflects the sky, the blades flash when they turn to the sun, and the player's green arms glow softly.

2. PETALS AND SPARKS
- Thousands of petals drift in the wind all the time, at different sizes and speeds, turning as they fall. A few big blurred ones pass close to the camera.
- When swords meet or someone gets hit, petals burst away and orange sparks jump off the blades. Petals on the ground lift when a fighter steps or spins.
- The branches move gently.

3. FINAL LOOK
- Rich film colours, strong contrast, a soft glow on bright parts only, and a slight blur far behind the fighters. The fighters are always sharp. No grey haze.
- Keys 1 to 6 build the picture up: 1 grey, 2 real models, 3 sunlight and shadows, 4 mist and light beams, 5 petals and sparks, 6 final look. Each step fades in smoothly over one second.

4. SOUND, all made with code, no downloaded files
- Swords: a metal clash when blades meet, a deeper hit on armour, a whoosh for each strike, and a long ring on a perfect block. Change the pitch a little each time.
- World: soft wind, leaves, quiet birds, footsteps, and armour moving.
- Music: calm Japanese style, slow koto and bamboo flute. Deep taiko drums join when the fight gets close, and get stronger when someone is low on health. At the end, one big drum, then only wind.
- Music is quieter than the swords. M turns off only the music, N turns off all sound. Sound starts after the first click.

5. SLOW MOTION
- The last hit of the fight plays again by itself in slow motion, from three close and low camera angles. The sound gets deep and quiet, with one low heartbeat.
- Key C replays the last big hit the same way at any time.

6. SHOTS FOR MY VIDEO, with no text or health bars on screen
- Key P: a slow 12 second camera move, starting close to the blossom with petals flying past, then through the scene to the temple, and ending on the two samurai facing each other.
- Key V: the picture changes from grey to the final look in one smooth line moving across the screen, over 4 seconds, while the fight goes on.

Keep G and H working. If any of these keys is already used, pick a free one and tell me.

It must run at 30 frames per second on this Mac. If it doesn't, lower the hidden things first, not the light or the petals.

When it runs, take a screenshot from the start camera, put it next to the Blender picture, list the five biggest differences and fix them. Do that three times. Then show me the last comparison, the frames per second and a list of all the keys.
```

---

## Step 6: Better graphics and morning light

The game looked good, but the petals looked like cut polygons. Attach a screenshot of your game with this one.

**Game chat:**

```text
This looks great. Now push the graphics much further and make it a spectacle. The screenshot is from the game now. Don't change the fight, the moves, the sound or the keys.

FIX FIRST
- Petals look like cut polygons. Make each one a real cherry petal: soft rounded shape with a small notch at the tip, slightly curved, thin veins, pale pink getting darker at the base, and sunlight shining through it. No hard corners, even close to the camera. Make them smaller and more natural in size. Do the same for the petals on the ground, and mix in some whole blossoms.
- The petals nearest the camera are soft and out of focus, like in a film.
- The blossom on the tree looks noisy. Make it soft, full clusters with light and shadow inside.
- The armour is too black. Add soft light from the sky and the pink ground, so I can see the metal, leather and cloth. Remove the thin jagged white lines on the edges.
- The blade looks flat grey. Make it polished steel that reflects the sky, with a bright flash running along it as it moves.

ADD THE SPECTACLE
- Late golden sun, low behind the tree. Big clear sun rays come through the branches and move as the petals and branches cross them.
- Low mist rolls slowly over the ground and swirls around the feet when the fighters move. Further away it gets thicker, warm gold and not grey, so the forest fades in layers.
- Golden dust floats in the sun rays.
- Tall grass and small flowers sway in the wind around the fighting area, and gusts of wind carry waves of petals across the scene.
- Stone lanterns with a warm glow near the temple, and long cloth banners moving in the wind.
- A few shallow puddles on the ground that reflect the sky, the tree and the fighters.
- A few birds fly away from the trees on the first big sword hit.
- When the swords meet: a short flash of light on both fighters, bright sparks that bounce on the ground, and a ring of petals pushed outwards.

Keep the fighters easy to see at all times. The mist and petals must never hide them.

Keep it at 30 frames per second on this Mac, and lower hidden things first. Work in small parts and check the game after each one. When done, take screenshots from the start camera, a close-up like mine, and the scenery camera. List the five weakest things you see and fix them. Do that three times, then show me the screenshots.
```

I loved the new details, but not the golden light. I attached a screenshot from before and one from after, and asked Claude to change only the light:

![The golden light I did not like](images/samurai-golden-light.webp)

```text
The first screenshot is the older version, the second is the game now. I love the new petals, grass, banners, lanterns, mist and sun rays, so keep all of them. But I don't like the golden glow. Bring back the light and colours of the first screenshot: a fresh, bright, early morning.

- The sunlight is clean and almost white, with only a tiny touch of warmth. No yellow or orange tint over the picture.
- The mist and sun rays are soft white with a hint of cool blue, bright and airy.
- The sky is pale and bright. Shadows are slightly cool.
- The blossom goes back to fresh, light cherry pink, not orange or salmon. The petals on the ground match it.
- The trees behind are fresh green with some yellow, and the grass is a natural green, not glowing yellow.
- Whites look really white, on the banner and the castle. The armour keeps its true red, black and gold.
- The lanterns and temple windows keep a small warm glow. They are the only warm lights in the scene.
- Keep strong contrast, so the picture is bright and fresh but never washed out or grey.

Also fix the puddles: they look like dark holes in the ground. Make them thin and shallow, with soft wet edges, a few petals floating on them, and a bright reflection of the sky and the tree.

Don't change anything else. Keep 30 frames per second. When done, show me the start camera next to the first screenshot, and fix any colour that still looks yellow.
```

A small blood effect, which you can turn on and off:

```text
Add a small, stylish blood effect. When a sword hits a body and is not blocked, a short thin spray of dark red flies in the direction of the cut, mixed with the pink petals, and is gone in under a second. A few small drops land on the petals on the ground and fade away. The last hit has a slightly bigger spray in slow motion. No wounds, no pools of blood, no body parts. A blocked hit gives only sparks. Key B turns the blood on and off, and it starts off. If B is already used, pick a free key and tell me.
```

And a slow camera for the menu. I later turned it around, so in my game it moves from right to left, with less blur:

```text
Change the scenery camera on key P, and use the same camera behind the start menu. I want it like the loading screens in Forza Horizon: slow, low, smooth and calm.

- The camera is very low, about 25 cm above the ground, just over the petals.
- It starts at the trunk of the cherry tree and slides slowly sideways to the right, in one straight line, until the temple fills the right side of the picture. It never flies up, never goes through the tree, the branches, the grass or the temple, and never turns fast.
- It looks slightly up, so the tree and the temple look huge.
- Grass, fallen petals and a stone lantern pass very close to the camera, soft and out of focus. They move past faster than the background, so the scene feels deep.
- The focus moves slowly from the petals in front, to the tree, and then to the temple at the end.
- Use a long lens look, about 50 mm, with no wide angle stretching. Sun rays and white mist move slowly, and petals drift across the picture.
- It takes 14 seconds, starts and stops very softly, and holds still on the temple for the last 2 seconds. The two samurai are not in this shot.
- No shaking and no jumps. No text on key P.

In the menu, the camera makes the same move much slower, then fades softly and starts again. Keep the menu text where it is easy to read.

Before you finish, check a picture from every second of the move. Nothing may cut through the camera, and the ground must look good this close. If the petals or grass look cheap from here, improve them.
```

---

## Step 7: Menu, health bars and end screen

**Game chat:**

```text
Now add the start menu, the fight intro and the end screen, and restyle everything on the screen, so it all looks like one Japanese temple theme. Don't touch the opening camera: keep its direction, speed, height and blur exactly as they are now. Don't change the fight, the light or the scene either. If there is already a simple menu, replace it with this one.

STYLE FOR EVERYTHING
- Dark carved wood, black lacquer, thin gold lines, deep red and old cream paper, with small cherry blossom and cloud patterns, like on a temple.
- Elegant and thin, like an expensive console game. Never like a cartoon, and never covering the fighters.
- Fonts: a Japanese brush font for the big letters, and a clean, elegant serif font for the rest. Use only free fonts with an open licence, save them in the game folder, and tell me their names and licences.

START MENU
- The opening camera you already have plays behind the menu.
- Title: SAKURA RONIN in large gold letters that catch the light, with 桜浪人 in brush style above it, painted stroke by stroke when the menu opens.
- Two choices: START and CONTROLS. The chosen one gets a thin gold brush line under it and a petal beside it. Mouse and keyboard both work. Calm music plays, with a soft wooden sound on each choice.
- CONTROLS opens a paper scroll with only move, strike and block. My filming keys go on a small second page.
- START: the text turns into petals and blows away, and the picture fades softly to the two samurai.

START OF THE FIGHT
- Both samurai stand still and face each other. The wind gets quiet and a few petals fall between them.
- いざ、勝負 is painted in gold brush letters in the middle of the screen, with a small "NOW, WE FIGHT" under it, and one deep taiko drum hit.
- After 1.5 seconds it turns into petals. Then 始め! appears big and fast in deep red, with a small "BEGIN" under it, one strong drum hit and a gust of petals.
- The health bars slide in and the fight begins. Nobody can move or strike before 始め!
- If there is a file called hajime.mp3 in the game folder, play it when 始め! appears. If not, play only the drum.
- The whole thing takes under 4 seconds. Any key skips it.

TOP BAR
- Health bars: thin red lacquer in a dark wood and gold frame, with ends shaped like a temple roof. After a hit, a pale part stays for a moment and then drains away. At low health the bar glows softly.
- Names: RONIN 浪人 on the left and KURO 黒 on the right, each with a small round gold crest.
- Timer: in the middle, on a small hanging wooden plate.

BOTTOM BAR
- Remove the lines of text. Show the three basic controls on a small paper strip for the first 5 seconds, then fade it out.

END OF THE FIGHT
- After the slow motion replay, the picture gets a little darker and one huge gold brush letter is painted on the screen: 勝 with VICTORY under it if I win, 敗 with DEFEAT if I lose. Petals fall in front of it. Then two choices: FIGHT AGAIN and MENU.
- Key O shows a special version for my video: a big gold 終 with GAME OVER under it.

Key T hides all text and bars at any time. If T or O is already used, pick a free key and tell me.

Every Japanese letter must show correctly in the brush font. Text must be sharp and easy to read, also in a small window. Keep 30 frames per second. When done, show me screenshots of the menu, the controls, いざ、勝負, 始め!, the fight, low health, victory and defeat, and fix anything that looks cheap or hard to read.
```

---

## What I learned

- **Make it feel good in grey first.** Build the world next, then the characters, and spend your time on the light at the end.
- **Keep how it plays and how it looks separate.** Then you can change one without breaking the other. That's why many prompts say "Don't change the fight".
- **Show, don't only tell.** A reference picture or a screenshot helps more than a long text.
- **Ask Claude to check its own work.** "List the five biggest differences and fix them. Do that three times" made a big difference.
- **Say what to keep.** When you only want to change the light, tell Claude to keep everything else.
- **Save a copy of the game folder** before every big prompt.

Your result will not look exactly like mine, because Claude builds it new every time.

![The final morning light](images/samurai-morning-light.webp)

## Controls

| Key | What it does |
| --- | --- |
| W A S D | Move |
| Left click | Strike |
| Hold right click | Block |

## Credits

- Player: [Shadowflame Samurai](https://sketchfab.com/3d-models/shadowflame-samurai-03def921ed814b3a9de5c5962b86a45c) by dark_igorek, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), changed for this game
- Enemy: [Samurai Warrior](https://sketchfab.com/3d-models/samurai-warrior-a4c741e4e11d4caa942ad8e50041c202) by 3dUVpro, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), changed for this game
- Moves: [Mixamo](https://www.mixamo.com)
- Textures: [Poly Haven](https://polyhaven.com)
- 3D in the browser: [Three.js](https://threejs.org)

The 3D models and the Mixamo moves are not in this repo. Please download them from the links above.

Sakura Ronin is a fan project inspired by Ghost of Tsushima. It is not connected to Sony or Sucker Punch.

Made by [DrivenUp](https://www.youtube.com/@drivenUp-ai).
