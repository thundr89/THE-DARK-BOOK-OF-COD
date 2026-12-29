# `xmodel`, `xmodelparts`, `xmodelsurfs` és `xanim` Bináris/Szöveges Formátumok

A Call of Duty 1 (2003, v1.5) a csontvázas és statikus 3D modelleket három összekapcsolt archívum-könyvtárra bontja (`xmodel/`, `xmodelparts/`, `xmodelsurfs/`), a csontváz-animációkat pedig az `xanim/` mappában tárolja. Minden bináris fájl little-endian bájtsorrendű.

---

## 1. Gyári Bináris Formátum-specifikáció

### 1.1. `xmodel/` (Modell fejléc és LOD tábla)
- **Retail CoD1 (`version == 14`):**
  - `u16 version` (`14`)
  - `f32 mins[3]`, `f32 maxs[3]` (határoló doboz, 24 bájt)
  - **3 LOD slot:** egyenként `{ f32 distance; char lodSurfName[]; /* NUL-zárt, üres = nem használt */ }`
  - Ezután ütközési metaadatok, majd LOD-onként NUL-zárt anyag/shader nevek következnek (az első megnevezett LOD adja az alap felület-anyag listát).
- **Alternatív verziók (`version == 5` vagy `20`):** `u16 version`, majd **4 LOD slot** `{ u32 pad; char lodName[]; }`.
- **ASCII export (`XMODEL_EXPORT` v5):** A `MODEL` vagy `//` előtaggal kezdődő szöveges fájlok szerkesztői bemenetek.

### 1.2. `xmodelparts/` (Csontváz és Tag-hierarchia, `version == 14`)
- `u16 version` (`14`), `u16 childCount`, `u16 rootCount`
- Az első `rootCount` csont/tag identitás gyökérelem (nincs szülő rekordja).
- Ezután `childCount` rekord következik:
  - `u8 parentIndex` (abszolút 0-bázisú index, mindig `< childIndex`)
  - `f32 trans[3]` (lokális bind-pose eltolás)
  - `i16 quat[3]` (tömörített egység-kvaternió komponensek; a `w` egységhosszból számolódik)
- Végül NUL-zárt csont/tag nevek (pl. `bip01_head`, `TAG_EYE`, `tag_weapon_right`, `tag_player`).

### 1.3. `xmodelsurfs/` (Geometria, Strip-ek és Skin súlyok, `version == 14`)
- `u16 version` (`14`), `u16 numMeshes`
- Mesh fejléc: `u8 skip`, `u16 numVerts`, `u16 numTris`, `u16 pad`, `u16 bone`
  - `bone < 65535`: **merev (rigid) mesh** egyetlen 0-bázisú csontindexhez kötve; vertex: `f32 normal[3], f32 uv[2], f32 pos[3]`.
  - `bone == 65535`: **bőrözött (skinned) mesh**, elején `i16 weightedPointCount`, `i16 compactCount`:
    - Vertex: `f32 normal[3], f32 uv[2], i16 additiveCount, i16 bone, f32 pos[3]`, plusz `f32 primaryWeight`, ha `additiveCount != 0`.
    - Utána `weightedPointCount` additív súlyrekord `{ i16 bone, f32 pos[3], f32 weight }`.
    - **Bind-pose kiértékelés:** `primaryWeight * bone(pos) + sum(additive_i)` — additív súlyozott összeg, **nem** újranormalizált átlag (`additiveCount == 0` esetén is transzformál a fő `bone`-nal).
- **Háromszög-sávok (triangle strips):** `u8 count`, majd `count` db `u16` vertex-index.

### 1.4. `xanim/` (Csontváz-animációk és Notetrackek)
- **Azonosítás:**
  - Szöveges exportok `ANIMATION` vagy `XANIM` fejléccel kezdődnek.
  - Bináris klipek little-endian `u16 version` mezővel indulnak.
- **Csatornák és póz-adatok:** Csontonként tömörített kvaternió forgatás (`scale = 1 / 32767`) és eltolás kulcskockák, opcionális root-motion delta minták (`animScripted` / `getStartOrigin` / `getStartAngles` használja), klip-időtartam és loop jelző.
- **Notetrack események:** Rendezett `{ float normalizedTime; char name[]; }` lista (pl. `"end"`, `"fire"`, `"footstep_left"`, dialógus-jelek).

---

## 2. Implementációs Ajánlások (Motorfüggetlen Irányelvek)

> *Megjegyzés: Az alábbi pontok motor-implementációs döntések, nem a gyári fájl bináris szerkezetének részei.*

1. **Háromszög-körüljárás (winding):** Fordítsd meg a strip háromszögek sorrendjét, ha a cél-renderer ellentétes körüljárást használ.
2. **Tag-feloldás és csatolások:** A tag-eket (`TAG_EYE`, `tag_weapon_right`, `tag_player`) mindig a **kiértékelt csontváz-pózból** oldd fel `<ENGINE_ENTITY_SET_MODEL>` és `<ENGINE_ENTITY_ATTACH>` után, beleértve a csatolt almodellek (pl. fejmodell `TAG_EYE`) csontjait is.
3. **Párhuzamos animációs rétegek:** Az `<ENGINE_ANIM_CONTROL>` külön kezelje a test (`layer 0`) és az arc (`layer 2`, `"animscript faceanim"`) csatornát, hogy az arc-klip ne indítsa újra a test-klipet és fordítva.
4. **Hiteles notetrack-kurzor:** A notetrackeket allokációmentes fázis-kurzorral `(prevPhase, nextPhase]` léptesd (az induló `0.0` pillanatban zártan), nagy frame-ugrásnál védőkorláttal, és mindig a klip valódi notetrack-neveit küldd ki.
