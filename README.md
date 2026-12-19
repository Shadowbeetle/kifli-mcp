# kifli-mcp – bevásárló asszisztens a kifli.hu-hoz

Megírod szabad szövegben, mit szeretnél venni, Claude a preferenciáid alapján
kosarat javasol, jóváhagyás után berakja a **kifli.hu**-n a kosaradba, te pedig
belépsz és megrendeled.

A Kifli **hivatalos MCP szerverét** használja: `https://mcp.kifli.hu/mcp`
(leírás: https://www.kifli.hu/oldal/kifli-mcp-server). Ez a repó nem a Kifli
hivatalos projektje.

## Első beállítás

1. **Készíts saját, privát másolatot a repóról.** A kitöltött preferenciák
   (pl. allergiák) és a `rendelesek/` mappa személyes adatok, ne pushold őket
   nyilvános repóba. A GitHubos fork nyilvános repóról mindig nyilvános, ezért
   inkább klónozd, és egy új privát repóba pushold.
2. **Töltsd ki a preferenciákat:** `preferenciak/preferenciak.md`,
   `preferenciak/tiltolista.md`, `preferenciak/torzsvasarlas.md`.
3. **Indítsd el a Claude Code-ot a repó mappájában.** A `.mcp.json` alapján felajánlja
   a `kifli` MCP szervert – engedélyezd.
4. **Jelentkezz be a Kifli-fiókoddal:** Claude Code-ban `/mcp` → `kifli` →
   Authenticate, majd lépj be a böngészőben. A jelszó nem kerül a repóba.

> Ha több Kifli-fiókot is használsz, figyelj, melyikbe vagy épp bejelentkezve –
> a connector egyszerre egy fiókhoz kapcsolódik.

## Használat

Írd le, vagy másold be, mit szeretnél, pl.:

```
kenyér, 2 tej, a szokásos sajt, valami gyümölcs, meg WC papír
```

Claude:
1. táblázatban megmutatja a javasolt kosarat árakkal és helyettesítésekkel,
2. „mehet” után berakja a kosárba és ellenőrzi,
3. elmenti a `rendelesek/` mappába.

Ezután belépsz a kifli.hu-ra, kiválasztod az időpontot és megrendeled.
**Claude-nak az az utasítása, hogy soha ne adjon le rendelést.**

## claude.ai / Claude Desktop alternatíva

Ha nem Claude Code-ot használnál:
1. Beállítások → Connectors → Add custom connector → `https://mcp.kifli.hu/mcp`,
   majd bejelentkezés a Kifli-fiókoddal.
2. Hozz létre egy projektet, tedd be a `preferenciak/` fájlokat tudásanyagnak,
   a `CLAUDE.md` tartalmát pedig projekt-utasításnak.

A `rendelesek/` naplózás ott nem automatikus.
