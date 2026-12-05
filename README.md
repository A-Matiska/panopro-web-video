# PANOPRO web video

Tři krátké video kompozice vytvořené v HTML, CSS a JavaScriptu. Animace používají GSAP a jsou připravené pro zpracování v HyperFrames. Součástí repozitáře jsou vizuální podklady, scénáře, kontrolní snímky a MP4 exporty.

## Kompozice

| Složka | Téma | Délka |
|---|---|---|
| `video-a/` | Proces od skenu k výkresům | 15 s |
| `video-b/` | Reference a důvěra | 13 s |
| `video-c/` | Význam dokumentace stavby | 15 s |

Kompozice mají rozlišení 1920 × 1080. Scénář je navržen bez narace a hudby.

## Struktura

- [Video A](video-a/index.html), [Video B](video-b/index.html), [Video C](video-c/index.html) — HTML, styly a časové osy jednotlivých kompozic.
- `video-*/capture/assets/` — obrázky, loga a fonty.
- `video-*/snapshots/` — kontrolní snímky a kontaktní listy.
- `video-*/renders/` — uložené MP4 exporty.
- `capture/` — společné podklady a výstupy původního sběru.

## Prohlížení a závislosti

Pro rychlou vizuální orientaci lze otevřít uložené snímky nebo MP4 exporty. Úpravy animací probíhají v HTML souboru příslušného videa.

HTML kompozice načítají GSAP z jsDelivr. Video B navíc načítá písmo Barlow přes Google Fonts. Náhled HTML proto není zcela nezávislý na síti.

Repozitář nemá kořenový `package.json` se skripty pro build nebo testy. Verze HyperFrames není připnutá projektovým manifestem; před renderováním ověř instalovanou verzi a její podporované příkazy. Tento README neslibuje reprodukovatelný render bez ověření prostředí.

## Dokumentace

- [Scénář](SCRIPT.md) — texty zobrazované ve videích.
- [Storyboard](STORYBOARD.md) — pořadí scén, časování a způsob animace.
- [Vizuální pravidla](DESIGN.md) — barvy, typografie a komponenty.

Při změně textů udržuj scénář a HTML kompozici v souladu. Změny časování promítni také do storyboardu.
