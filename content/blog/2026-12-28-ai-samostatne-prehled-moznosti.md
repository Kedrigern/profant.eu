---
date: 2026-12-28T16:00:00+01:00
extra:
  author: Ondřej Profant
  comments: true
  img: ai-uvodem/3-cover.png
  layout: post
taxonomies:
  categories:
  - AI
  tags:
  - AI srozumitelně
  - informatika
title: "AI samostatně: dej jí data a nástroje"
---

V [minulém díle](@/blog/2026-12-28-ai-prakticky-co-umi-a-jak-zadavat-ukoly.md) jsme AI zadávali úkoly v chatu a u každého kroku seděli. Dnes však máme mnoho možností, jak AI nechat pracovat víc samostatně, včetně získávání potřebných informací.

<!-- more -->

Tento díl je stručný přehled, ne návod. Podrobnosti k tomu, co tě zaujme, najdeš v odkazech.

## Mapa možností

{{ <img src="assets/img/posts/ai-uvodem/mapa-moznosti.svg" alt="Schody od hotových nástrojů po vlastní řešení: AI ve službách, napojený chat, spouštění podle času, agent, vlastní automatizace" title="Čím víc doprava, tím víc nastavování a tím důležitější je kontrola." /> }}

| Možnost | Co to je | Příklad | Pro koho |
| --- | --- | --- | --- |
| AI ve službách, které už máš | pomocník přímo v Office, Gmailu nebo mobilu | shrnutí dlouhého vlákna, vzorec do tabulky | každý |
| Chat napojený na služby | chat vidí do pošty, kalendáře a dokumentů | „kam se příští týden vejde schůzka?“ | každý, s rozmyslem |
| Spouštění podle času | stejné zadání v určený čas | ranní přehled, hlídání změn na webu | kdo má vyzkoušené zadání |
| Agent | dostane cíl a kroky volí sám | rešerše, zpracování složky souborů, programování | pokročilejší |
| Vlastní automatizace | program, který volá model | tisíce faktur měsíčně | vývojáři a firmy |

Až nahoru vylézt nemusíš. Většině lidí bohatě stačí první dva až tři stupně.

## Na čem to stojí: data a nástroje

Pro všechny možnosti platí jedno: **vedle dobrého zadání často rozhoduje víc to, k čemu má model přístup, než to, jak je chytrý.** Jde o data a o nástroje.

**Strukturovaná data na jednom místě.** Agenty dnes typicky používají programátoři a mají s nimi velké úspěchy. Z nemalé části je to tím, že mají data od začátku perfektně strukturovaná a uložená v repozitářích. To jsou složky projektu, které obsahují vše potřebné: kód, dokumentaci, historii změn i testy, kterými si AI výsledek hned ověří. Když máš naopak podklady rozházené po e-mailech, fotkách a třech verzích téže tabulky, neporadí si s nimi pořádně ani nejlepší model.

**Pořádek chrání i soukromí.** Když mám podklady k jednomu úkolu v jedné složce, zpřístupním AI jen tu. Když mám všechno na jedné hromadě, musím jí dát buď všechno, nebo nic, a většinou vyhraje všechno. Přehled ve vlastních datech tak pomáhá dvakrát: úkol dopadne lépe a AI se nedostane k tomu, co k němu nepotřebuje.

**Správné nástroje.** Když po AI v chatu chci 3D model, většinou dostanu nanejvýš přibližný tvar. Když ji [propojím s Blenderem](https://claude.com/connectors/blender), může scénu přímo stavět a postupně opravovat (potřebuješ k tomu desktopovou aplikaci a doplněk). Model je pořád stejný, jen dostal do ruky nástroj. Právě snadnější propojování považuji za hlavní přínos uplynulého roku a nejzajímavější výsledky podle mě přinese ono, ne o něco chytřejší model.

Platí to i pro obyčejnější práci:

- **výpočty:** ať počítá v tabulce nebo skriptem, ne z hlavy,
- **dokumenty:** ať napíše text a převod do Wordu nebo PDF nechá na programu, který to umí spolehlivě,
- **grafika:** schéma ať nakreslí vektorově, tedy z čar a textů, které jdou dál upravovat, ne jako obrázek, ve kterém neopravíš ani překlep.

### Chvála open source

Nezanedbatelná část vrcholových schopností AI je o správných nástrojích. Není náhoda, že velká část těchto nástrojů je open source: [Blender](https://www.blender.org/) na 3D, [LibreOffice](https://www.libreoffice.org/) na dokumenty a tabulky, [Inkscape](https://inkscape.org/) na vektorovou grafiku, [LaTeX](https://www.latex-project.org/) na sazbu a [Pandoc](https://pandoc.org/) na převody mezi formáty. Je to přirozený výběr: tyto nástroje nemají restriktivní licence, typicky jdou snadno ovládat z příkazové řádky, používají otevřené formáty a mají veřejnou dokumentaci, ze které se modely mohly učit. A můžeš je hned nainstalovat a vyzkoušet, aniž bys cokoli kupoval nebo se registroval.

Vlastnosti, které roky oceňovali hlavně nadšenci, se tak najednou hodí každému. Důkaz máš před sebou: schémata a titulní obrázky této série vytvořila AI jako vektorovou grafiku ve formátu SVG, titulní obrázky do PNG převedl open source program a celý blog z textových souborů sestavuje open source generátor [Zola](https://www.getzola.org/).

### Než začneš hledat lepší model

Nejdřív se zeptej: má AI všechno, co by k té práci potřeboval člověk? Myslím tím podklady i nástroje. Uklidit si ve složkách je často ta nejlepší příprava na AI.

## Možnosti stručně

**AI ve službách, které už máš.** Nejsnazší začátek, pokud je tvůj tarif obsahuje: [Copilot v Office](https://support.microsoft.com/en-us/microsoft-365-copilot/copilot-in-microsoft-365-personal-family-and-premium) nebo Gemini v Gmailu a Dokumentech vidí otevřený soubor a pracují přímo s ním. Hodí se na drobnosti nad jedním dokumentem.

**AI v mobilu.** Spousta lidí se s AI potká nejdřív tady, často aniž by si ji vybrala. Na rychlé dotazy je skvělá, jen pozor na soukromí: telefon je nejosobnější zařízení, které máš, se zprávami, fotkami, kontakty i polohou. Projdi si v nastavení, k čemu z toho má AI přístup.

**Chat napojený na služby.** Opačný postup: místo AI v poště připojíš poštu k AI. Najdeš to v nabídce aplikace jako [konektory](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) (Claude), [pluginy](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt-and-codex) (ChatGPT) nebo [propojené aplikace](https://support.google.com/gemini/answer/13695044?hl=en) (Gemini). Hodí se, když odpověď leží ve tvých datech. Pošta a kalendář jsou ale citlivé: než je připojíš, zkontroluj v nastavení, zda se konverzace používají k trénování modelů, a připoj jen to, co opravdu potřebuješ.

**Spouštění podle času.** Zadání, které se osvědčilo, může AI spouštět sama, třeba jako ranní přehled kalendáře a pošty. Umí to [Claude](https://support.claude.com/en/articles/13854387-schedule-recurring-tasks-in-claude-cowork), [ChatGPT](https://help.openai.com/en/articles/10291617-scheduled-tasks-in-chatgpt) i [Gemini](https://support.google.com/gemini/answer/16316416?hl=en), dostupnost se liší podle tarifu. Pokud výstup přestaneš číst, úlohu vypni.

**Agent.** Chat odpovídá, agent pracuje. Dostane cíl, sám si ho rozdělí na kroky, používá nástroje a podle mezivýsledků pokračuje. Jednoho už možná znáš: hluboký výzkum z minulého dílu. Jiný příklad: „projdi složku smluv a vypiš, které letos končí“. Hodí se na úlohy s jasně poznatelným výsledkem a počítej s tím, že spotřebuje mnohem víc tokenů než chat.

**Vlastní automatizace.** Tohle už běžný člověk nejspíš nevyužije, díváme se spíš na průmyslové použití. I zde platí, že čím strukturovanější data máme, tím lépe. Navíc nás opravdu začne zajímat cena:

- Nemá smysl používat obecnou AI na to, co zvládne běžný program, třeba na hromadné čtení textu ze skenů (OCR). Nech jí tu část, kterou jinak neobsloužíš, nebo kontrolu procesu.
- Zvol nejlevnější model, který úlohu zvládne, a měj sadu příkladů, na které ho při každé změně ověříš.
- To, že AI něco zvládne jednou, neznamená, že je rozumné, aby při každém průchodu prohledávala web. Připrav jí data předem.

## Než AI pustíš samotnou

Automatizace z principu znamená, že nad ní máš menší kontrolu. Co s tím, záleží na tom, kdo jsi:

- **Větší firma,** které AI třeba třídí požadavky a ty vážné předává lidem, za tím má dodavatele nebo vlastní tým. Ten celý proces technicky hlídá.
- **Jednotlivec** takový tým nemá, ale většinou naštěstí ani tak velké úlohy. Nejčastěji skončí u ranního souhrnu zpráv nebo u pravidelného nákupu, a to je v pořádku.
- **Živnostníci a malé firmy** jsou mezi tím a mají nejvíc co získat i ztratit. AI jim může ušetřit hodiny papírování týdně. Když ale něco nastaví špatně, dopadne to na skutečné zákazníky, faktury a termíny, a přitom nemají profesionální tým, pořádné zálohy, testovací prostředí ani rozpočet na zkušební provoz.

Pokud patříš do té třetí skupiny, vezmi si jeden proces, zkoušej ho na kopii dat a nech ho nějakou dobu běžet souběžně s tím, jak to děláš dnes. Předem si odpověz, co nejhoršího se může stát a jak to vrátíš zpátky. Zálohu měj dřív než automatizaci.

Pro všechny pak platí pár pravidel:

1. **Nejdřív to odlaď v chatu.** Automatizuj až zadání, které ti několikrát po sobě dalo dobrý výsledek.
2. **Nepovoluj všechno.** Největší pokušení přijde ve chvíli, kdy něco nefunguje: člověk pak odklepne cokoli, jen aby to jelo. Zeptej se místo toho AI, které jedno oprávnění jí chybí a proč, a povol jen to.
3. **Poslední krok si nech.** Nevratné věci jako odeslání, mazání a platby má AI připravit a ty potvrdit: napíše koncept odpovědi, naplní nákupní košík. Co běží, když u toho nejsi, ať jen čte a připravuje.
4. **Občas výsledek zkontroluj.** A s ním i spotřebu.

Pokud AI čte cizí e-maily a weby, může v nich narazit na text, který se tváří jako pokyn pro ni. Čím víc práv má, tím větší škodu takový pokyn nadělá. Říká se tomu prompt injection a podrobně ji rozebírá [příští díl](@/blog/2026-12-29-ai-bezpecne.md#prompt-injection-pokyn-schovany-v-textu).

**Vyber si jeden úkol,** dej k němu podklady do jedné složky a zkus to.

**Co dál.** [Čtvrtý díl](@/blog/2026-12-29-ai-bezpecne.md) se věnuje rizikům a bezpečnosti, pátý se bude věnovat alternativám k velké trojce: otevřeným modelům, které si můžeš spustit sám (open-weight), a evropským modelům včetně hardwaru.
