# super-mamsclub-fighter-assets

Super Mams Club Fighter: the 12 fighter models (full-quality GLBs) in the game-factory asset-library format. Browse
[INDEX.md](INDEX.md) (human, with previews) or [INDEX.json](INDEX.json) (machine). License: CC0-1.0 by default; Pete, Super Colby and Lady Melanie are CC-BY-4.0 (see below and [ATTRIBUTION.md](ATTRIBUTION.md)).

Each `assets/super-mamsclub-fighter.<id>/` holds `<id>.glb`, `preview.png`, `views/pose.png` (posed on a clip, when the model has
clips), `SOURCE.md` (source, credit, rig, clips, canonical bone map) and `asset.json`.

| id | source | rig / clips |
|---|---|---|
| ned | pharma3D `ned_animated.glb` | Mixamo; Running, Walking, All_Night_Dance |
| pete | colbdysseus Meshy Parkway Pete | rigify; Running, Walking, Boxing_Practice |
| super-colby | colbdysseus Meshy SuperColby, emblem patched (original paw badge) | rigify; Running, Walking, _360_Power_Spin_Jump, Angry_Stomp, air_squat |
| lady-melanie | colbdysseus `melanie_merged.glb` | rigify; Walking, Running, air_squat |
| dumb-bunny | dumb-bunny-assets | 9 parts, no skin |
| fatniss | cheesemageddon | custom quadruped rig; Idle, Run, Shoot |
| toilet-hat | procedural (`build-character-glb.mjs`) | canonical rig; idle, walk, win |
| fencing-ferret | dumb-bunny-assets (part nodes renamed) | 32 parts, no skin |
| cujo, kujo, tripper-dipper | procedural (`build-character-glb.mjs`, specs in the game's `tools/assets/specs/`) | canonical rig; idle, walk, win |
| jesse | cheesemageddon | custom quadruped rig (faces -Z); idle, outro, special, summon_intro |

Regenerate everything from the game repo: `node tools/assets/import-sources.mjs` (re-runnable; only changed GLBs bump versions).
Toilet Hat note: the Meshy "Toilet_Hat_Character_Sheet" Walking/Running/air_squat files merge (anim.merge) into a file byte-identical
to `melanie_merged.glb`; that export is Lady Melanie, so Toilet Hat is procedural here.

## License
Library default CC0-1.0 like the sibling libraries. Pete, Super Colby and Lady Melanie keep their upstream licence,
CC-BY-4.0 (colbdysseus/assets/meshy/LICENSE.md; credit in [ATTRIBUTION.md](ATTRIBUTION.md)). Ned and the procedural models (Cujo, Kujo,
Tripper Dipper, Toilet Hat) are self-owned CC0. The factory's public-release gate (`library.license-audit`) still wants the owner's
`verifiedBy` sign-off on the assets copied from other libraries: `factory library.license-set ... confirm:true`.

The validator code in `tools/library/` (from game-factory) is licensed Apache-2.0, see [tools/library/LICENSE](tools/library/LICENSE).
The asset licences above apply to `assets/` only.

## Layout and tools
```
library.json            manifest (formatVersion 2, model assets, raised per-file cap for the 45 MB Pete source)
assets/<id>/asset.json  descriptor: id, type, version, tags, license, files + sha256, preview, hash, model {rig, clips}
INDEX.json, INDEX.md    generated; never edit by hand
tools/library/          standalone validator and indexer (zero dependencies, Node 22+)
```
```sh
node tools/library/validate-cli.mjs validate .       # schema, hashes, paths, dependencies
node tools/library/validate-cli.mjs index . --check  # fail when the index is stale (CI)
node tools/library/validate-cli.mjs audit . --public # license gate (fails until sign-off)
```
Assets are data only: installing never runs code.
