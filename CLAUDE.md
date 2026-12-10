# Knölen – projektkontext

Parodisk pitchsajt för "Knölen™", en helt vanlig potatis lanserad som premium-device av det påhittade bolaget Skal Holding AB (vd: Jensen Hasselback). Slogan: "Fuck the feed". All copy är på svenska och spelas på fullt allvar.

## Filer

- `index.html` – hela sajten i en fil: HTML, CSS, GLSL-shader och JavaScript. Inga byggsteg.
- `knolen.jpg` – hjältebilden (sektion 1).
- `v-*.mp4` + `v-*.jpg` – sju tysta filmklipp från Magnific med stillbild som poster: entre, rotation, ritning, scen, jord, unboxing, gravyr.

## Så fungerar sajten

- Tretton sektioner (`<section class="slide" id="…">`) i en horisontell scroll-snap-deck (`#deck`).
- Bläddring: piltangenter, mellanslag, Enter, PageUp/PageDown, Home/End, siffror, F för helskärm, svep, scrollhjul. Hash i adressen pekar ut sektionen (`#scala`).
- Bakgrund per sektion: `data-v="v-namn"` ger ett videoklipp (`data-vx/vy/vs` flyttar och skalar, `data-vm` mjuk kantmask, `data-vonce` spelar en gång). Sektion 1 använder `#photo`.
- 3D-knölen är en raymarchad shader på `<canvas id="gl">`. Parametrar per sektion ligger i `SCN` i skriptet (plats, zoom, kamerahöjd, klonläge, gravyr). Den syns i sortiment, knola, gravyr och mos.
- Gravyren i sektionen `gravyr` ritas från inputfältet till en textur som shadern skär in i skalet.
- Rubriker med `data-split` delas ordvis för animation. Element med `.rv` tonas in när sektionen är aktiv. Utan JavaScript är allt synligt.

## Sektioner i ordning

knolen, mandagar, specifikationer, skalet, sortiment, knola, scala, gravyr, some, inlagg, influencers, mos, fuck-the-feed

## Att tänka på

- Scalateatern och Mall of Scandinavia är inte tillfrågade; sajten säger det i finstilt. Behåll de raderna.
- Influencerporträtten är tecknade knölar, inga foton av riktiga personer.
- Typsnitt laddas från Google Fonts: Bricolage Grotesque, Instrument Serif, IBM Plex Mono.

## Nästa steg

1. Skapa ett publikt GitHub-repo (`knolen`) och pusha mappen.
2. Slå på GitHub Pages från `main`, rot.
3. Kontrollera att klippen spelar på den publicerade adressen.
