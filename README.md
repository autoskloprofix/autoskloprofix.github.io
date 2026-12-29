# Autosklo Profix – webová prezentace

Jednostránkový statický web (čisté HTML + CSS, bez buildu, bez závislostí) pro autoservis **Autosklo Profix**, který se zabývá výměnou rozbitých autoskel.

- **Adresa:** Náchodská 694/110, 193 00 Praha 20 – Horní Počernice
- **Jazyk webu:** čeština (`lang="cs"`)
- **Telefon:** +420 773 973 537
- **Hosting:** GitHub Pages (zdarma) – repozitář [autoskloprofix/autoskloprofix.github.io](https://github.com/autoskloprofix/autoskloprofix.github.io)
- **Adresa webu:** <https://autoskloprofix.github.io/>

## Struktura

| Soubor | Účel |
| --- | --- |
| `index.html` | Celá stránka: hero, služby, kontakt + mapa, FAQ, patička, strukturovaná data (JSON-LD) |
| `style.css` | Styly, mobile-first, bez frameworku |
| `favicon.svg` | Logo/favicon (placeholder – nahradit skutečným logem) |
| `robots.txt` | Povolení indexace včetně AI crawlerů, odkaz na sitemapu |
| `sitemap.xml` | Mapa webu (jedna URL) |
| `llms.txt` | Stručný popis firmy pro AI/LLM nástroje |
| `.nojekyll` | Vypne Jekyll na GitHub Pages, soubory se servírují tak, jak jsou |

## Kde je co nastaveno

Telefon (`+420 773 973 537`, v odkazech `tel:+420773973537`) je v `index.html` (hlavička, hero, kontakt, FAQ, patička, mobilní tlačítko, JSON-LD) a v `llms.txt`.

URL webu (`https://autoskloprofix.github.io/`) je v `index.html` (canonical, Open Graph, JSON-LD), `robots.txt`, `sitemap.xml` a `llms.txt`. Při přechodu na vlastní doménu je nutné ji změnit na všech těchto místech:

```sh
grep -rl 'autoskloprofix.github.io' . --exclude-dir=.git --exclude=README.md \
  | xargs sed -i '' 's#autoskloprofix.github.io#moje-domena.cz#g'
```

(Na Linuxu `sed -i` bez `''`.) Při změně telefonu analogicky nahraďte oba tvary: `+420 773 973 537` a `+420773973537`.

### Texty ověřit s majiteli

Obsah služeb a FAQ je napsán obecně (čelní / boční / zadní sklo, oprava kamenných zásahů). Věty záměrně neobsahují sliby (ceny, rychlost, záruka, pojišťovny). **Ověřte, že seznam služeb odpovídá realitě**, případně upravte `index.html` **a zároveň** JSON-LD (`hasOfferCatalog`, `FAQPage`) – FAQ ve strukturovaných datech musí odpovídat viditelnému FAQ na stránce.

## Nasazení na GitHub Pages

Repozitář se jmenuje `autoskloprofix.github.io`, takže jde o „user site“ a web běží přímo na kořenové adrese bez podcesty.

1. Nahrát soubory do větve `main` repozitáře (kořen repozitáře, `index.html` nahoře).
2. *Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)`*.
3. Po minutě je web na <https://autoskloprofix.github.io/>.
4. Volitelně: *Settings → Pages → Custom domain* (a zaškrtnout *Enforce HTTPS*).

Lokální náhled: `python3 -m http.server 8000` a otevřít <http://localhost:8000>.

## SEO a AI optimalizace (co už je hotové)

- Titulek a meta description s klíčovými slovy a lokalitou (autosklo, výměna autoskel, Praha 20, Horní Počernice).
- `canonical`, Open Graph, `robots` meta, `lang="cs"`.
- **JSON-LD** (schema.org): `LocalBusiness` + `AutoRepair` s adresou, telefonem, oblastí působení a nabídkou služeb, `WebSite`, `FAQPage`.
- Sémantické HTML (`header`, `main`, `section`, `address`, jediné `h1`, hierarchie `h2`/`h3`).
- Adresa a telefon jako text (ne obrázek) + klikací `tel:` odkazy.
- `robots.txt` výslovně povoluje AI crawlery (GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, Google-Extended…) a odkazuje na sitemapu.
- `llms.txt` – stručné shrnutí firmy pro jazykové modely.
- Mobile-first, bez JS frameworku, minimum requestů → rychlé načtení (Core Web Vitals).
- Přístupnost: skip link, kontrasty, focus styly, `prefers-reduced-motion`.

### Po nasazení

1. Přidat web do **Google Search Console** (ověření vlastnictví) a odeslat `sitemap.xml`.
2. Přidat web do **Bing Webmaster Tools** (ten využívají i některé AI vyhledávače).
3. **Založit / ověřit Google Business Profile** (Firmy na Googlu) – pro lokální vyhledávání „autosklo Praha“ je to důležitější než samotný web. Stejné NAP (název, adresa, telefon) jako na webu.
4. Přidat firmu na **Mapy.cz (Firmy.cz)** a případně Apple Maps / Bing Places.
5. Zkontrolovat strukturovaná data: <https://validator.schema.org/> a <https://search.google.com/test/rich-results>.

## Nápady do budoucna

- **Reálné fotky** dílny, týmu a práce → větší důvěra; do `alt` textů dát popis.
- **Vlastní logo** a `og-image.png` (1200×630) pro hezký náhled při sdílení na sociálních sítích (`og:image` + `twitter:card=summary_large_image`) a PNG ikony (`apple-touch-icon`, 192/512 px).
- **Otevírací doba** (zobrazit na webu + `openingHoursSpecification` v JSON-LD).
- **Ceník / orientační ceny** nebo formulář „poptávka“ (bez e-mailu lze např. přes WhatsApp odkaz `https://wa.me/420…` nebo SMS odkaz `sms:`).
- **Vyřízení přes pojišťovnu** (pokud to nabízejí) – samostatná sekce + FAQ.
- **Recenze** zákazníků (a `AggregateRating` v JSON-LD, až budou skutečné a ověřitelné).
- **Seznam podporovaných značek** vozidel.
- **Další podstránky** pro SEO (např. `/vymena-celniho-skla/`, `/oprava-kamenneho-narazu/`, `/autosklo-praha-vychod/`) – vyžaduje aktualizaci `sitemap.xml`.
- **Mapa bez Googlu** (OpenStreetMap / Mapy.cz embed) nebo statický obrázek s odkazem – Google iframe nastavuje cookies; pokud by se přidala analytika nebo cookies, je potřeba řešit cookie lištu (GDPR).
- **Souřadnice** (`geo` v JSON-LD) a odkaz na Google Business Profile v `sameAs`.
- **Měření návštěvnosti** bez cookies (např. GoatCounter, Plausible) a sledování kliků na telefonní číslo.
- **Anglická / ukrajinská / ruská mutace** pro zahraniční řidiče (`hreflang`).
- **GitHub Actions** pro kontrolu HTML a odkazů při každém pushi.
- **Vlastní doména** (např. `autosklo-profix.cz`) – lepší důvěra a SEO než `github.io`.
