# Auftrag: fehlende Artwork-Prompts

*Für einen Writer's-Room-Chat im Aetherion-Vault (Cowork oder Claude Code, mit Schreibzugriff auf den Vault). Von Chezzy weiterzugeben, Stand 30.11.2026.*

## Worum es geht

Für jeden Gegner im Foundry-Modul *Motherboard: Adversaries* soll es ein Action-Splash-Bild geben. Die Prompts dafür liegen als `<Name> (Prompt).md` in `_Anhänge/Artwork/`, gebaut nach `_Anhänge/Artwork/Artwork-Stil (Gegner).md`. Für die meisten Gegner gibt es sie schon — es fehlen nur noch diese:

**Syfter** (Gruppenblock *Syfter* steht schon im Artwork-Stil):
- Syfter Bulwark
- Syfter Deckhand
- Syfter Lookout
- Syfter Netrat
- Syfter Peiler
- Syfter Skipper

**Tier-2-Fassungen** (Syfter Bulwark, Deckhand, Lookout, Skipper — je „— Tier 2“): **erst Chezzy fragen.** Ohne eigenes Bild nimmt das Modul das Bild der Tier-1-Fassung; das genügt, wenn sich die Figur nur in der Ausrüstung unterscheidet. Ein eigener Prompt lohnt nur, wenn die Tier-2-Figur sichtbar anders aussieht.

## So geht es

1. `Artwork-Stil (Gegner).md` ganz lesen, vor allem *Wie ein Prompt gebaut ist*, *Das Format nach der Szene*, *Die Gruppenblöcke* und *Für neue Gegner*.
2. Als Vorlage zwei fertige Prompt-Dateien ansehen, z. B. `Sable (Prompt).md` (Syfter) und `Salvant Trooper (Prompt).md`.
3. Je Gegner die Szene aus dem **Vorlesetext** seiner Notiz unter `0_Daggerheart Mechaniken/Adversary/Syfter/` nehmen, das Format nach der Tabelle wählen, Gruppen-, Stil- und Negativ-Block **unverändert** übernehmen.
4. Den Bild-Dateinamen in die Prompt-Datei schreiben wie bei den anderen: `**Bilddatei:** \`MB_Syfter_<Name>_ActionSplash_<Format>.jpg\`` — ohne Umlaute, Leerzeichen als Bindestrich (`MB_Syfter_Syfter-Bulwark_ActionSplash_3x4.jpg`). Das Modul ordnet das Bild über genau diese Zeile dem Gegner zu.
5. Chezzy die neuen Dateien zeigen, bevor du speicherst; neue Prompts sind `entwurf`.

## Grenzen

- Keine Stat Blocks und keine Werte ändern.
- Nichts in `E:\01_Dev\motherboard-adversaries` ändern.

## Optional, nur wenn Chezzy es will

Die **Umgebungen** (Hotspot, Junkarena, Netzpfeiler, Squall, The Deadbands, Wespennest, Whiteout) haben noch keine Bilder. Dafür bräuchte der Artwork-Stil erst einen Abschnitt für **Szenenbilder** (Landschaft statt Figur, meist quer 16:9). Das Modul nimmt Umgebungsbilder nach demselben Schema (`MB_Umgebung_<Name>_ActionSplash_16x9.jpg` mit passender Prompt-Datei) automatisch mit.
