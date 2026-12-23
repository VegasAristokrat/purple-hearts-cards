# phcards – Purple Hearts Karten (Client-Mod)

Kleiner, rein clientseitiger NeoForge-Mod für Minecraft 1.21.1 / NeoForge 21.1.x.
Er zeigt die Sammelkarten aus dem Ressourcenpaket in voller Auflösung (1024×1024) aus
eigenen Texturen (`assets/purple_hearts/textures/cardart/card_<cmd>.png`) und hält sie
komplett aus dem Block-Atlas heraus.

## Warum

Ohne Mod liegen die Karten als `item/generated`-Modelle im Block-Atlas. 16 Karten à
1024² belegten 25 % des 8192er-Atlases (85 MiB mit Mips). Mit Mod:

| Verwendung | Textur | Atlas-Anteil |
|---|---|---|
| Hand, Inventar, Rahmen, gedroppt (Mod rendert) | `textures/cardart/card_<cmd>.png`, 1024×1024 | 0 % |
| Platzierte Karte (Supplementaries) + Fallback ohne Mod | `textures/item/cards/card_<cmd>.png`, 256×256 | 16 × 256² = 1,56 % |

Der Mod ist **optional**: Ohne ihn (oder mit altem Paket ohne `cardart/index.json`)
bleiben die Karten als 256er-Fallback sichtbar. Mit ihm übernimmt ein Custom-Renderer
(`BlockEntityWithoutLevelRenderer`) und lädt die 1024er-Textur per `TextureManager`
erst dann, wenn die Karte tatsächlich gezeichnet wird (4 MiB VRAM pro gesehene Karte).

## Aufbau

- `src/main/java/de/purplehearts/phcards/PhCardsMod.java` – Mod-Einstieg, registriert
  Reload-Listener und `IClientItemExtensions` für `minecraft:paper` und
  `minecraft:written_book`.
- `client/CardIndex.java` – liest `assets/purple_hearts/cardart/index.json`
  (`{"cards": {"1001": "purple_hearts:cardart/card_1001", ...}}`).
- `client/CardBakedModel.java` – Wrapper um das 256er-Fallback-Modell, meldet
  `isCustomRenderer() == true`, reicht `getTransforms()` unverändert durch.
- `client/CardItemRenderer.java` – zeichnet Vorder-/Rückseite als 1×1-Quadrat bei
  z = 8.5/16 bzw. 7.5/16 (wie `item/generated`), Rückseite mit gespiegeltem U.
- `mixin/ItemRendererMixin.java` – hängt sich an `ItemRenderer.getModel(...)` und
  verpackt Karten-Modelle in `CardBakedModel`. Ohne diesen Mixin bleibt alles beim
  Low-Res-Fallback; der Mixin ist der einzige Eingriff in Vanilla-Code.
- `src/main/resources/META-INF/neoforge.mods.toml`, `phcards.mixins.json`, `pack.mcmeta`.

## Bauen

```bash
./build.sh
```

Voraussetzungen: JDK 21 und die aufgelösten NeoForge-21.1.265-Client-Libraries
(`MC_LIBS`, Standard `/opt/data/mc-dev/neoforge-21.1.265-client-libs`; enthält
`client-1.21.1-20240808.144430-srg.jar`, `neoforge-21.1.265-client.jar`,
`sponge-mixin` und die Mojang-Bibliotheken). Kein Gradle nötig; kompiliert direkt
gegen die offiziellen Mappings (die Runtime-Jars nutzen Mojang-Namen).

Ergebnis: `../dist/phcards-1.0.0.jar`.

## Installieren (Client)

1. `phcards-1.0.0.jar` in den `mods`-Ordner der Purple-Hearts-Client-Instanz legen
   (`.../instances/Purple-Hearts-Client-.../minecraft/mods/`).
2. Neues Ressourcenpaket `PH-Sammelkarten-Serie-I.zip` (Fassung 8) in `resourcepacks/`
   legen und aktivieren; alte Fassung ersetzen.
3. Client neu starten. Im Log muss stehen:
   - `[phcards] Purple Hearts card client 1.0.0 loaded`
   - `[phcards] card index active: 16 cards with standalone hi-res textures`
4. Prüfen: `Created: 8192x8192x4 minecraft:textures/atlas/blocks.png-atlas` bleibt
   (kein 16384-Sprung), Karte in Hand/Inventar scharf, platzierte Karte sichtbar.

Der Server braucht den Mod nicht und wird nicht verändert.
