# Doll studio

Reserved. Asset authoring on the runtime: a mesh, a `script.ds`, a voice clip, a wearable pack. It is a tool for making what `doll-assets` holds. It is not a second video generator. The generator is `../doll`.

This folder has no program yet. Build it after `doll` has the three views (Script, Chapters, Scene). The order is [../docs/iteration.md](../docs/iteration.md).

When it exists it will:

- Call `DollRuntime`. One doll table, the one in `doll-engine`.
- Write into a folder shaped like `doll-assets/dolls/<id>/` or `props/<id>/`, then rerun `doll-assets/tools/refresh-notes.py`.
- Load packs through `doll_engine_pack_load`.
- Leave speech in `doll-engine/speech`. A preview from this tool uses the same `speak.py` protocol the generator uses.
- Stay on Qt 6.12 and `Doll.Dml` for the pie menu and Glyph.

Until those views exist, do not add a `CMakeLists.txt` here that forks the client.
