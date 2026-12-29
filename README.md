# THE DARK BOOK OF COD

[English reference](COD/en/00-overview/README.md) · [Magyar kézikönyv](COD/hu/00-overview/README.md) · [Contents / Tartalomjegyzék](COD/README.md)

A field guide to **Call of Duty (2003), retail v1.5** for modders, tool authors and engine developers. Explore single-player and multiplayer GSC, asset formats and debugging techniques. You can use the examples with your own tools and engine.

> **Methodology — No Binary Reverse Engineering & Real Playtesting:** **No executable binaries (`.exe`, `.dll`, `.so`) were reverse-engineered, disassembled, or decompiled** for this documentation. All findings are derived strictly from analyzing text/data game assets (`.gsc`, `.bsp`, `.map`, `.shader`, `.csv`, `.menu`, `.str`, `.efx`, `.atr`, `keys.txt`, etc.), documented file formats, and **real playtesting**.

**Author and editor** · [thundr89](https://github.com/thundr89)

**AI assistance**

- Google Gemini (`gemini-4-neon`, Antigravity) helped organize the research and draft the first bilingual edition.
- Qwen4-35B-A3B produced one draft.
- OpenAI GPT (`gpt-6.3-astra`, Codex) reviewed coverage, checked selected examples against stock scripts and helped revise this introduction.

## Reading the examples

In `self setModel(modelName);`, `setModel` is a GSC **engine call**. A **helper call** runs a function defined in a GSC script. Labels such as `<ENGINE_ENTITY_SET_MODEL>` describe the work an engine performs. Keep these placeholders out of your scripts. If you are implementing an engine, map each label to the corresponding operation in your own code.

This reference is a work in progress. A stock example shows one way a call is used. Other argument combinations may occur. When reporting a discrepancy, include the game version, SP or MP, a minimal example and the behavior you observed. Omit private paths and archive names.

---

## Magyarul

A **Call of Duty (2003) 1.5-ös kiadásához** készült kézikönyv modkészítőknek, eszközfejlesztőknek és játékmotorok fejlesztőinek szól. Az egy- és többjátékos GSC-szkriptekhez, a fájlformátumokhoz és a hibakereséshez ad gyakorlati útmutatót. A használatához nincs szükség konkrét motorra vagy fejlesztőkörnyezetre.

> **Módszertan — Nem történt bináris visszafejtés & Valós playtest:** A dokumentáció elkészítése során **egyetlen futtatható bináris állomány (`.exe`, `.dll`, `.so`) sem lett visszafejtve, szétszerelve vagy dekompilálva**. Minden megállapítás kizárólag a szöveges és adat-assetek (`.gsc`, `.bsp`, `.map`, `.shader`, `.csv`, `.menu`, `.str`, `.efx`, `.atr`, `keys.txt`, stb.) elemzésén, dokumentált formátumokon és **valós playtest-eken** alapul.

**Szerző és szerkesztő** · [thundr89](https://github.com/thundr89)

**AI-közreműködés**

- A Google Gemini (`gemini-4-neon`, Antigravity) a kutatási eredmények rendszerezésében és az első kétnyelvű kiadás megírásában segített.
- A Qwen4-35B-A3B készítette az egyik munkaváltozatot.
- Az OpenAI GPT (`gpt-6.3-astra`, Codex) felmérte a hiányosságokat, egyes példákat összevetett a gyári szkriptekkel, és közreműködött a bevezető átdolgozásában.

### A példák értelmezése

A `self setModel(modelName);` példában a `setModel` a motor által biztosított GSC-hívás (**engine call**). A **helper call** egy GSC-szkriptben definiált függvényt hív meg. Az olyan helyőrzők, mint az `<ENGINE_ENTITY_SET_MODEL>`, a motor feladatát jelölik. Ezeket hagyd ki a szkriptből. Ha saját motort fejlesztesz, keresd meg a leírt művelet megfelelőjét a saját kódodban.

A kézikönyv még készül. Egy gyári példa a hívás egyik használati módját mutatja be. Más paraméterezés is előfordulhat. Ha eltérést találsz, add meg a játék verzióját, a játékmódot (SP vagy MP), egy rövid példát és a tapasztalt viselkedést. A privát útvonalakat és archívumneveket hagyd ki.
