# Guide: porting a Minecraft Java mod to Starling (with an AI's help)

This guide comes from two ports done with Claude:
- **More Crustacean**, a small mod.
- **Thaumcraft**, a very large mod, now past 20 versions.

How to use it: when you open the chat with the AI, paste this whole file. Then paste the prompt from section 9.

---

## 1. What you need

- **The original mod's `.jar`, in the exact version you want to port.**
  - Check the version before you start. In the Thaumcraft port, version 5.2.4 was ported for several phases. Then the port had to switch to version 6, which was the one actually wanted, and work was lost.
- **The mod's source code, if it exists** (GitHub, CurseForge).
  - If not, the AI can read the decompiled `.jar`.
  - With the source, the AI can copy exact formulas and numbers: costs, chances, timings.
- **An AI that can run commands on Linux**, for example Claude Code (web or desktop).
  - It must be able to clone from GitHub, compile Rust and run Python.
  - A chat-only AI without a terminal won't work.
- **Starling on your phone**, to test. The AI cannot open the game: you are the tester.
- **The mod's licence.** Many mods are "All Rights Reserved". Then the port is for personal use only, and the `.smod` must not be published. Tell the AI this from the start.

---

## 2. Setting up (the AI does it; these are the commands)

Current version: **Starling v0.9.3**, game 26.3, mod API `0.2`, commit `e8f7d1528fd3384287110e52b62f770e0bae0df6`.

**Steps 1 to 3: Starling's code, the SDK and the content checker.**

```bash
# 1. Starling's code (needed for the SDK, the checker and the packer)
mkdir -p ~/starling-client && cd ~/starling-client
git clone --depth 1 --branch v0.9.3 https://github.com/starling-client/starling starling-0.9.3

# 2. The SDK (the mod API with its generated code), with the official tool
mkdir -p ~/mod-port
python3 starling-0.9.3/tools/sdk_api_source.py build ~/mod-port/sunrise-sdk

# 3. The content checker (takes about 5 minutes)
cd starling-0.9.3 && cargo build --release -p cargo-sunrise-mod
# it ends up in target/release/cargo-sunrise-mod
```

**Step 4: the packer `smod-pack`.**

This is a tiny program that calls Starling's official packer. It goes in `~/mod-port/tools/smod-pack/`.

`Cargo.toml` (change the path to yours):
```toml
[package]
name = "smod-pack"
version = "0.1.0"
edition = "2024"

[dependencies]
sunrise-mod-package = { path = "/PATH/starling-client/starling-0.9.3/crates/sunrise-mod-package", features = ["folder"] }

[workspace]
```

`src/main.rs`:
```rust
use sunrise_mod_package::Package;

fn main() {
    let args: Vec<String> = std::env::args().collect();
    let [_, dir, out] = args.as_slice() else {
        eprintln!("usage: smod-pack <mod folder> <out.smod>");
        std::process::exit(2);
    };
    match Package::pack_directory(std::path::Path::new(dir)) {
        Ok(bytes) => {
            std::fs::write(out, &bytes).expect("writing the .smod");
            println!("{out}: {} bytes", bytes.len());
        }
        Err(e) => {
            eprintln!("error: {e}");
            std::process::exit(1);
        }
    }
}
```

Build it with `cd ~/mod-port/tools/smod-pack && cargo build --release`.

**Step 5: the mod's folder.**

Create it next to `sunrise-sdk` and link the API:

```bash
cd ~/mod-port && mkdir mymod && cd mymod
mkdir -p .sunrise/sdk && ln -sfn "$(cd ../sunrise-sdk && pwd)" .sunrise/sdk/api
```

`Cargo.toml`:
```toml
[package]
name = "mod-mymod"
version = "0.1.0"
edition = "2024"

[dependencies]
sunrise-mod-api = { path = ".sunrise/sdk/api/crates/sunrise-mod-api" }
```

Nothing else is needed: no `[lib]` and no `crate-type`. The code starts in `src/lib.rs`. To see how the entry point is written, the AI can look at the examples in Starling's repo (`docs/modding/examples`, `mods/`).

`sunrise-mod.toml`:
```toml
id = "mymod"
name = "My Mod"
version = "0.1.0"
description = "..."
authors = ["Original author (original mod)"]
license = "All-Rights-Reserved"
side = "both"
api = "0.2"
capabilities = ["registries"]

[native]
game = "26.3"
# Starling v0.9.3 (starling-client/starling, tag v0.9.3).
sunrise = "e8f7d1528fd3384287110e52b62f770e0bae0df6"
```

**Rules of Starling's build server:**
- The only dependency is `sunrise-mod-api`.
- No `build.rs`.
- No `[features]`.
- No extra `[native.*]` tables.

---

## 3. How the work goes: each version's cycle

1. `cargo fmt`
2. `cargo clippy --all-targets`: it must give **0 warnings**.
3. `cargo test`: tests for the pure logic (formulas, recipes, saved data).
4. `cargo build --release`
5. **Check the content on a copy.** Never run `cargo sunrise-mod check` inside the mod folder. It looks for a signed SDK, fails, and **deletes the link** `.sunrise/sdk/api`. Run it on a copy instead:
   ```bash
   C=/tmp/check; rm -rf $C; mkdir -p $C; cp -r mymod/data mymod/assets mymod/icon.png $C/
   python3 -c "import re,sys;s=open('mymod/sunrise-mod.toml').read();s=re.sub(r'\n\[native\][^\[]*','\n',s);open(sys.argv[1]+'/sunrise-mod.toml','w').write(s)" $C
   (cd $C && ~/starling-client/starling-0.9.3/target/release/cargo-sunrise-mod check)
   ```
   It must say "the package rules hold".
6. Bump the version in **both** `Cargo.toml` and `sunrise-mod.toml`.
7. Pack it: `smod-pack mymod out/mymod-X.Y.Z.smod`.
8. **On the phone:**
   1. Copy the `.smod` to `Starling/mods`.
   2. Go to Options > Mods > **Build**.
   3. Join a world and test.
9. Write down what changed in an inventory file (see section 5).

---

## 4. The golden rule: don't invent functions

AIs tend to invent methods that "should exist". **Before using any function, the AI must look it up in the SDK with `grep`:**

```bash
grep -rn "fn name" ~/mod-port/sunrise-sdk/crates/sunrise-mod-vocab/src
```

Where things are:
- `sunrise-mod-vocab/generated/mod_api_generated.rs`: the hooks (events) and their fields.
- `sunrise-mod-vocab/generated/mod_api_generated_host.rs`: the methods of the player, the level, entities and blocks.
- `sunrise-mod-vocab/src/`: everything else (screens, drawing, text, NBT).

To see how something is done:
- The quickest way is to search the mods in Starling's own repo (`mods/`, `extras/`). They use the real API.
- Ask the AI to copy the pattern of something that already works in your mod. For example, Thaumcraft's research table was built by copying the structure of the arcane workbench, which already worked.

---

## 5. An organisation that worked

**Start with an inventory.** Have the AI read the `.jar` and write an `INVENTORY.md`. It lists everything the mod has (blocks, items, mobs, recipes, screens, mechanics), split into **phases**. In Thaumcraft the phases were:
1. World
2. Aspects
3. Research
4. Alchemy
5. Essentia
6. Infusion
7. …

**One phase per version.** Each phase gives a `.smod` you can test. Don't do "everything at once".

**A Python generator for the content.** A script (`tools/gen_mymod.py <unpacked jar> mymod`) reads the `.jar` and writes the JSON files and textures:
- items and blocks
- recipes
- models
- translations
- loot tables
- biomes

**The JSON files are never edited by hand.** You change the generator and run it again, so a mistake is fixed once for everything.

**Translations** into other languages go in a separate JSON file, which the generator merges with the original.

**The inventory is updated every version.** It records what was done, what is missing, and how the port differs from the original. It serves as memory between chats.

**Backups** go into `backup-X.Y.Z/` before big changes.

---

## 6. Traps we already hit (so you don't repeat them)

### Content (JSON)

**Item and block declarations**
- Items and blocks are declared in `data/<id>/sunrise/item|block/*.json` with `"template": "minecraft:..."`.
- They copy the template's components, **but not its behaviour**. A copy of the water bucket does not pour water.
- Behaviour is written in Rust:
  - for items, an `ItemPart` (`use_on`, `use_item`);
  - for blocks, a `BlockPart` (`use_item_on`, `use_without_item`).
- Pick the template carefully. For example, glazed terracotta gives you the `facing` property (a block that faces the player). It is placed facing the other way, so the model has to be turned.

**Old formats**

Mods from old versions (1.7, 1.8, 1.12) use **old formats**, and they must be converted to the 26.3 format:
- Texture folders become `block/` and `item/`.
- Translations go from `.lang` to `.json`.
- Items need their definition in `assets/<id>/items/*.json`.
- Ids are lowercase with underscores.
- Recipes and loot tables use the new format.
- Numeric ids with "metadata" (`metal;1;2`) become separate items.
- In 26.3, world features have no `config` wrapper.
- Block states are written `{"id","properties"}`.

**Biomes**
- Modifiers go in `data/<id>/neoforge/biome_modifier/` (`neoforge:add_spawns`, `add_features`).
- If you add features to biomes, **watch out for feature-order cycles**: the game crashes when creating the world. Ask the AI for a script that checks for cycles against the vanilla data.

### Code (Rust)

**Client and server**
- Client and server are separate. Many hooks get `HostSide::Server` or `HostSide::Client`.
- Logic such as giving items or saving data goes on the server.

**Screens (GUIs)**
- They are built with `MenuScreen` + `MenuScreenLayout` and drawn with `draw_gui` / `GuiCanvas` (textures, text, items, scaling and rotation).
- You can copy the original GUI almost exactly, including animations such as cards that fly.
- A screen **can only send button numbers to the server**: `with_click` returns an id. All of that button's logic runs on the server, in `menu_button`.
- The server sends data to the screen through the menu's **data slots**. These are signed 16-bit integers, so clamp values to −32768…32767 and pack bits when needed.
- Slots are restricted in `menu_slot_rules`.
- For a block to drop its contents when broken, use `pre_remove_side_effects`.

**Player data** (progress, knowledge): use attachments with `register_attachment_type` and `.sync` so the client can see them.

**Mobs**
- They copy a vanilla mob that Starling supports.
- Goals are changed in `entity_join_level` (`remove_goal`, `add_goal`).
- Size is changed in `entity_size`.
- They are drawn with an `EntityRenderer` and a model converted to Rust.
- Creature-type mobs spawn rarely. A custom `CustomSpawner` helps.

**Special 3D models** (such as Thaumcraft's thaumometer, which is an `.obj`): the AI can convert them to a table of triangles in Rust and draw them. It works well.

**Commands** are registered in `register_commands`.

**Randomness**: a small generator of your own (for example splitmix) is enough.

**Dependencies**: the API is the only one allowed. No external crates.

### Working with the AI

**The AI cannot see the game.** What helps most:
- **screenshots** and **videos** of what happens;
- Starling's **log or crash zip** when something fails;
- a video of the original Java mod working (YouTube or your own), as a reference for how things should look.

**Chats fill up.** A big phase uses a whole context window or more. The AI summarises and continues, but it is better to:
- ask for small phases (4a, 4b, 4c…);
- keep the inventory up to date so you can resume in a new chat.

**At the end of each phase, always ask** for the list of what is **missing** and what is **different** from the original. Then there are no surprises.

**When a new Starling version comes out:**
1. Clone the new tag.
2. Regenerate the SDK with `sdk_api_source.py`.
3. Rebuild the checker and `smod-pack`.
4. Change the commit in `[native] sunrise` in `sunrise-mod.toml`.
5. Rebuild the mod.

From 0.9.2 to 0.9.3 the code needed no changes.

**Downloaded files** (the `.jar`, zips) are treated as data, never run. In Python, use `python3 -I`.

---

## 7. Recommended order for a new mod

1. Inventory and phase plan.
2. Skeleton: the mod loads and says hello in chat. Check that the `.smod` builds on the phone.
3. Simple content with the generator: blocks, items, recipes, translations.
4. World: ores, trees, structures, biomes.
5. Mechanics, one at a time: blocks with screens, mobs, items with powers…
6. Polish: animations, sounds, particles, long texts.

---

## 8. Installing on the phone

1. Copy the `.smod` to `Starling/mods`, or open it with Starling.
2. Go to Options > Mods > **Build**. Starling's server builds it for your exact version.
3. Join a world and test. If it crashes, send the crash zip to the AI.

---

## 9. Prompt to paste to the AI

> I want to port the Minecraft Java mod **[NAME] version [X]** to **Starling 0.9.3** (game 26.3, mod API 0.2), as a native Rust mod. I'm attaching the `.jar` [and the source code]. The licence is [licence]: this is for personal use only and will not be published.
>
> Follow the guide I'm pasting ("Guide: porting a Minecraft Java mod to Starling"). In particular:
> 1. Set up the environment from section 2: clone Starling v0.9.3, generate the SDK with `tools/sdk_api_source.py`, build `cargo-sunrise-mod` and `smod-pack`.
> 2. Read the `.jar` and write an `INVENTORY.md` with everything the mod has, split into phases. Show it to me before starting.
> 3. Work phase by phase. Each phase ends in a `.smod` that I test on my phone.
> 4. **Before using any function, look it up in the SDK with grep. Don't invent functions.**
> 5. The content (JSON, textures, translations) is generated by a Python script from the `.jar`. Don't edit the JSON by hand.
> 6. Don't run `cargo sunrise-mod check` inside the mod, only on a copy without `[native]`.
> 7. Every version: fmt, clippy with 0 warnings, tests, build, content check, bump the version in `Cargo.toml` and `sunrise-mod.toml`, pack it and update the inventory.
> 8. At the end of each phase, tell me what is missing and how it differs from the original.
