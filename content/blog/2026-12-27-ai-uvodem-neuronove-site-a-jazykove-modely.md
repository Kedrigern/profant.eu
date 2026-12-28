---
date: 2026-12-27
extra:
  author: Ondřej Profant
  comments: true
  img: ai-uvodem/1-cover.png
  layout: post
taxonomies:
  categories:
  - AI
  tags:
  - AI úvodem
  - informatika
title: "AI úvodem: od neuronových sítí k jazykovým modelům"
---

Umělá inteligence (AI) je fenoménem dnešní doby se vším, co k tomu patří, od naprosto přelomové technologie až po prodavače deště. Proto bych rád ukázal střízlivý a praktický pohled na věc.

<!-- more -->

*Toto je první díl série [AI úvodem](/tags/ai-uvodem/).*

## Ve zkratce

Dnešní AI stojí na neuronových sítích, které se učí z příkladů, a velké jazykové modely jsou sítě, které se na obrovském množství textu naučily jazyk i znalosti o světě. Základem jejich učení je odhadovat, jak text pokračuje v daném kontextu.

- **Neuronová síť** se místo ručně psaných pravidel učí z dat. Principy jsou staré desítky let, praktický průlom přišel kolem roku 2012 s výkonnými grafickými kartami, velkými datasety a dobrými knihovnami.
- **Velký jazykový model (LLM)** je neuronová síť, která zpracuje celý předchozí text i souvislosti v něm a podle nich předpoví, jaký **token** bude následovat. Opakováním vzniká celá odpověď.
- **Token** je jednotka, se kterou model pracuje. Není to písmeno ani celé slovo, spíš část slova podobná slabice.
- **Vektor (embedding)** je seznam čísel, kterým model popisuje význam tokenu. Podobné významy leží blízko sebe.
- **Trénink** potřebuje výpočetní výkon, tokenizér, hodně dat a algoritmus učení. Zlepšování s rostoucím rozsahem může působit skokově.
- **Silné a slabé stránky** vycházejí z dat a z povahy úlohy. Modely vynikají v programování i matematice, klopýtají třeba při počítání písmen a hůř zvládají jazyky, kterých je v datech málo.

## Neuronové sítě

Neuronová síť je program, který se místo ručně napsaných pravidel učí z příkladů. Informatici ji znají už desítky let a pro rozpoznávání obrazu nebo zvuku je prakticky použitelná zhruba od roku 2012.

Potřebuje dobrý vzorek dat. Chceme-li, aby poznala psa na fotce, ukážeme jí tisíce obrázků, kde pes je, a tisíce, kde není, a ke každému řekneme správnou odpověď. Síť pak sama doladí své vnitřní nastavení tak, aby se na příkladech mýlila co nejméně. Čím víc kvalitních dat máme, tím je výsledek spolehlivější.

### Jak je síť postavena

Idea vychází z biologických neuronů, ale je to jen velmi zjednodušená inspirace. Umělý neuron (uzel) sečte své vstupy, každý s jinou váhou, a podle výsledku pošle signál dál. Každý uzel tedy dělá jen drobné rozhodnutí. Uzly jsou složeny do vrstev. Váhy, které se při učení nastavují, se souhrnně nazývají parametry a jejich počet je základní údaj o velikosti modelu. Malé sítě mají miliony parametrů, dnešní jazykové modely stovky miliard a největší otevřené modely i přes bilion.[^1]

{{ <img src="assets/img/posts/ai-uvodem/neuronova-sit.svg" alt="Schéma neuronové sítě: fotka vstupuje do první vrstvy, prochází skrytými vrstvami a na výstupu je odpověď pes, nebo není pes" title="Každá čára je jedna váha, tedy jeden parametr. Zvýrazněná je jedna z cest signálu." /> }}

Jako celek síť funguje, ale zpětně často nevíme, proč se rozhodla právě takhle. Jednotlivé uzly většinou nenesou lidsky srozumitelnou část úsudku. Oboru, který se snaží výsledky vysvětlit, se říká interpretovatelnost.

### Proč až teď

Myšlenky tu máme od 50. let 20. století[^2], průlom kolem roku 2012 způsobily tři věci, které se potkaly:

- **data**: internet a velké označené sbírky obrázků, digitalizace knih,
- **výkon**: moderní grafické karty se ukázaly jako ideální pro počítání sítí,
- **software**: dostupné softwarové knihovny umožnily postavit efektivní síť komukoliv, ne jen specializovaným týmům.[^3]

Dat přitom přibylo skoro mimoděk. Boom chytrých telefonů změnil miliardy lidí ve fotografy, takže obrázků a videí najednou existovalo víc než kdy dřív. Označení ke spoustě z nich navíc dodali sami lidé, třeba při klikání na obrázky se semaforem v CAPTCHA.[^4] S klasickými postupy, jako jsou profesionálně pořízené fotografie, bychom měli jen zlomek dat.

Díky tomu dnes běžně třídíme dokumenty, čteme text z obrázků (OCR) nebo rozpoznáváme objekty ve fotkách a videu.

## Velké jazykové modely

Když se dnes řekne AI, často se tím myslí generativní AI, zejména velké jazykové modely (large language models, LLM). Jsou to neuronové sítě, které v základu generují text.

### Předpověď dalšího tokenu

Model dostane začátek textu a spočítá, jaký kousek má v daném kontextu nejspíš následovat. Vybraný kousek připojí k textu a celý postup zopakuje. Tak postupně vznikne celá odpověď. Chatovací asistenti jsou navíc ještě dotrénovaní, aby se chovali jako užitečný pomocník a ne jen jako doplňovač vět, ale základem zůstává předpověď dalšího tokenu.

Snadno to svádí k představě statistické tabulky: po slově „dobrý“ následuje nejčastěji „den“. Tak zhruba fungovalo starší doplňování slov v telefonu, které se dívalo jen na několik posledních slov. Velký jazykový model ale pracuje s celým předchozím textem, tedy s **kontextem**. V následujícím příkladu končí obě věty stejně, a přesto mají jiné pokračování:

{{ <img src="assets/img/posts/ai-uvodem/dalsi-token.svg" alt="Dvě věty se stejným koncem: Ztratil jsem klíče, a tak jsem zavolal – nejpravděpodobnější je zámečníka. Do sklepa teče voda, a tak jsem zavolal – nejpravděpodobnější je instalatéra" title="Stejný konec věty, jiný kontext, jiná předpověď. Čísla jsou ilustrativní a místo tokenů jsou pro přehlednost celá slova." /> }}

Žádná tabulka by na to nestačila. Možných textů je nepředstavitelně mnoho a většinu z těch, které model dostane, nikdy předtím neviděl. Nemůže je tedy vyhledat, musí zobecňovat. Text proto prochází desítkami vrstev sítě, které postupně zpracovávají, co s čím souvisí: ke komu patří zájmeno, o čem je řeč, jaký má text tón nebo co z čeho plyne. Pravděpodobnosti dalšího tokenu jsou až poslední krok tohoto výpočtu.

Kritici často namítají, že model „jen doplňuje další slovo“.[^5] Je to přesný popis cíle tréninku, ne toho, co se model uvnitř naučil. Aby správně doplnil závěr detektivky po vyjmenování podezřelých, musí sledovat, kdo co udělal a proč. Jednoduché zadání neznamená jednoduché řešení. Lidský mozek navíc zatím nedokážeme popsat jedním úplným modelem, takže přesné srovnání není možné. Některé principy jsou si hodně podobné, stejné ale nejsou.[^6] U nejmenších modelů se předpověď opravdu může podobat prosté statistické četnosti. S rostoucí velikostí, množstvím dat a kontextem se ale objevují schopnosti, které tak prostě vysvětlit nejde.[^7]

Model nepracuje s písmeny ani se slovy, ale s **tokeny**. Zjednodušeně se často podobají slabikám: krátké běžné slovo je jeden token, delší nebo vzácné se rozpadne na několik. Text na tokeny rozděluje **tokenizér**.

### Význam jako vektor

Aby s tokeny mohla síť počítat, převede každý z nich na seznam čísel, tedy **vektor**. Můžeme si ho představit jako souřadnice bodu ve vícerozměrném prostoru. Body s podobným významem leží blízko sebe a směry v prostoru odpovídají vztahům mezi pojmy. Klasický příklad:

```text
král − muž + žena ≈ královna
```

Od krále odečteme „mužské“, přičteme „ženské“ a dostaneme se k bodu, kde leží královna. Ve dvou rozměrech to lze nakreslit. V moderních modelech má prostor tisíce rozměrů a jednotlivé osy už nemají lidsky čitelný význam. Jako myšlenková hra ale funguje i složitější příklad: *král + dluhy + nedostatek armády ≈ slabý král*. Ber to jako ilustraci, ne jako přesný výpočet.

{{ <img src="assets/img/posts/ai-uvodem/vektory.svg" alt="Muž, žena, král a královna jako čtyři body v rovině: posun od muže k ženě je stejný jako od krále ke královně" title="Ve dvou rozměrech to nakreslíme, skutečný model jich má tisíce." /> }}

Posun od muže k ženě je stejný jako od krále ke královně, takže ho stačí přičíst ke králi.

Samotné vektory jsou jen začátek. Jejich zpracování má na starosti architektura zvaná transformer (2017)[^8], která při čtení textu umí sledovat souvislosti mezi vzdálenými slovy ve větě i v celém dokumentu. Její klíčový mechanismus se jmenuje pozornost (attention): vektor každého tokenu se upravuje podle ostatních tokenů v kontextu. Slovo „koruna“ tak získá jiný význam vedle krále, jiný vedle stromu a jiný vedle ceny.

## Co je potřeba k trénování

Naučit model takto rozsáhlý prostor významů není vůbec snadné a několik základních podmínek se muselo sejít najednou:

- **Výpočetní výkon a rychlá paměť.** Trénink běží na tisících grafických karet po dobu týdnů až měsíců.
- **Tokenizér.** Rozdělí text na jednotky tak, aby jich byl rozumný počet a model nemusel číst znak po znaku. Je to kompromis mezi délkou textu a velikostí slovníku.
- **Data.** Velké množství textu z webu, knih a kódu. Co v datech chybí nebo je ho málo, to model umí hůř.
- **Algoritmus učení.** Model opakovaně hádá další token, porovná se správným výsledkem a mírně upravuje své váhy, aby se příště mýlil méně.

Klíčový byl tedy hlavně hardware a dostatek dat. Od té doby se modely stavějí větší a s větším rozsahem dat i výpočtu se obvykle zlepšují.

### Zlepšování po skocích

Zajímavé je, že se zlepšení často jeví jako skokové. První verze GPT (2018) dávaly úsměvné výsledky a postupně se překročila hranice, za kterou je model najednou použitelný, což se naplno ukázalo u ChatGPT na konci roku 2022.[^9] Hovoří se o tzv. emergentních schopnostech. Odborná debata zde zdaleka není uzavřená, protože část výzkumu tvrdí, že skoky záleží i na tom, jak se schopnosti měří. Praktický dopad je ale stejný: od určité chvíle se modelům začne dařit úlohy, které dřív zvládat nedokázaly.

## Co modely umějí a kde selhávají

Modely nerozumí všem tématům a úlohám stejně. Záleží na tom, na čem se učily a jak přesná (a ověřitelná) daná oblast je.

### Silné stránky

- **Programování.** Kódu je v datech hodně, má přísnou strukturu a správnost řešení se dá snadno ověřit spuštěním nebo testem. Programovací jazyk je pro model poměrně „pravidelný“.
- **Matematika.** Ze stejného důvodu jako programování: důkaz jde přesně zkontrolovat, zejména v jazyce Lean, kde počítač ověří každý logický krok. Za poslední měsíce se AI posunula od olympiádních úloh k otevřeným problémům: protipříklad k Erdősově domněnce o jednotkových vzdálenostech[^10], důkaz k Navierovým–Stokesovým rovnicím[^11], důkaz domněnky o lokálním vyhlazování[^12] a důkaz Riemannovy hypotézy z roku 1859, o který se matematická špička marně snažila přes sto let.[^13] U čerstvých tvrzení ale platí, že odborná obec je potvrzuje postupně.

### Slabé stránky

- **Počítání písmen často selhávalo.** Klasický příklad je otázka, kolik písmen „r“ je ve slově *strawberry*. Model nevidí písmena, ale tokeny, takže slovo je pro něj několik nedotčených kusů. Novější modely to díky uvažování krok za krokem nebo nástrojům často zvládnou, ale příklad dobře ukazuje, že model „čte“ jinak než člověk.
- **Menší jazyky jsou slabší.** V trénovacích datech zdaleka převládá angličtina. Češtinu dnešní modely zvládají docela dobře, ale obvykle horší než angličtinu. Stejný text se navíc rozpadne na víc tokenů (diakritika, skloňování), což ho zdražuje a zkracuje, kolik se ho do modelu vejde.
- **Znějí jistě, i když se mýlí.** Model předpovídá pravděpodobný text, nekontroluje fakta. Proto si může sebejistě vymýšlet. Říká se tomu halucinace.

## Co bude dál

Tento článek je základ. Navážou další díly:

- **[Praktický průvodce](@/blog/2026-12-28-ai-prakticky-co-umi-a-jak-zadavat-ukoly.md).** Co AI dnes umí, jak úlohy zadávat (s ukázkami promptů a skilly) a jak se orientovat v nabídce modelů.
- **[AI samostatně](@/blog/2026-12-28-ai-samostatne-prehled-moznosti.md).** Agenti, časové spouštění, napojení na další služby a AI schovaná v nástrojích, které už používáš.
- **Rizika a bezpečnost.** Soukromí, prompt injection, backdoory, zkreslení, cenzura a halucinace, a jak se jim v praxi bránit.
- **Alternativy k velké trojce.** Open-weight modely včetně potřebného hardwaru a evropské modely. Tahle oblast se mění nejrychleji, proto bude mít uvedené datum platnosti.

[^1]: Počet parametrů je jen hrubý ukazatel schopností. Záleží i na množství a kvalitě trénovacích dat, architektuře a dotrénování. U modelů typu mixture of experts se při zpracování jednoho tokenu použije jen část parametrů („aktivní“), takže celkový počet mnoho neříká o rychlosti a nákladech provozu.

[^2]: Perceptron vznikl v 50. letech a metoda zpětného šíření chyby, kterou se síť učí, se prosadila v 80. letech. Průlomem byla v roce 2012 síť AlexNet. V soutěži ImageNet dosáhla chyby 15,3 % ([Wikipedia](https://en.wikipedia.org/wiki/AlexNet)) proti 26,2 % u druhého místa ([přehled](https://resources.rework.com/libraries/history-of-ai/imagenet-alexnet-breakthrough)) a využila grafické karty, velkou sadu označených obrázků a starší myšlenky o neuronových sítích ([Computer History Museum](https://computerhistory.org/blog/chm-releases-alexnet-source-code/)).

[^3]: Mezi nejznámější knihovny patří TensorFlow a PyTorch.

[^4]: Systém reCAPTCHA nejdřív pomáhal digitalizovat knihy a archivy novin a od roku 2012 do něj Google přidal i fotografie z Street View ([TechCrunch](https://techcrunch.com/2012/03/29/google-now-using-reCAPTCHA-to-decode-street-view-addresses), [Wikipedia](https://en.wikipedia.org/wiki/ReCAPTCHA)). Do jaké míry se tato data využila přímo pro trénování modelů, není jasné. Spekulovalo se o využití pro autonomní vozidla, což zástupce Googlu v roce 2021 popřel a uvedl pouze zlepšování map.

[^5]: Příkladem je článek z roku 2021 (Bender, Gebru a kol.), odkud pochází označení „stochastický papoušek“ ([On the Dangers of Stochastic Parrots](https://doi.org/10.1145/3442188.3445922)). Věnuje se hlavně rizikům stále větších jazykových modelů.

[^6]: Jednou z teorií, podle kterých mozek neustále předvídá další vjemy a učí se z odchylek, je predictive processing. Je vlivná, ale v neurovědě sporná a nerozhodnutá.

[^7]: Zda jde o skutečné skoky, je předmětem odborné debaty (viz kapitola [Zlepšování po skocích](#zlepsovani-po-skocich)). Podle studie [Are Emergent Abilities of Large Language Models a Mirage?](https://arxiv.org/abs/2304.15004) (Schaeffer a kol., 2023) vznikají ostré skoky hlavně volbou metriky, při jiném měření schopnosti rostou plynule.

[^8]: Původní článek: Vaswani a kol., [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017).

[^9]: OpenAI uvedla první model GPT v červnu 2018 ([Wikipedia](https://en.wikipedia.org/wiki/GPT-1)). ChatGPT bylo zveřejněno 30. listopadu 2022 ([HISTORY](https://www.history.com/this-day-in-history/november-30/chatgpt-released-openai)).

[^10]: Květen 2026, Erdősova domněnka o jednotkových vzdálenostech. Interní model OpenAI našel protipříklad k domněnce z roku 1946. Lidští matematici jeho výsledek do několika týdnů podstatně vylepšili ([Quanta](https://www.quantamagazine.org/how-ai-tore-through-a-mathematical-community-20260803/)).

[^11]: Září 2026, Navierovy–Stokesovy rovnice. OpenAI oznámila důkaz vzniku singularity v konečném čase pro trojrozměrné proudění za podmínky hladké vnější síly. Clayův institut problém 11. září označil za podle všeho vyřešený a odkázal na svůj proces hodnocení, oficiálně ale výsledek zatím neuznal ([AI Science Tracker](https://aisciencetracker.org/mathematics-dossier.html)).

[^12]: Říjen 2026, lokální vyhlazování. OpenAI uvedla, že její modely dokázaly tuto domněnku z harmonické analýzy ve všech dimenzích ([OpenAI](https://openai.com/index/building-scientific-understanding-with-academic-communities/), [rozbor na arXiv](https://arxiv.org/abs/2611.30274)).

[^13]: Listopad 2026, Riemannova hypotéza. Matematik Levent Alpöge z Anthropicu 20. listopadu oznámil, že s modelem Claude našel její důkaz. Zveřejnil ho jako přibližně 17 milionů řádků kódu v Lean a bez textu pro lidi. Organizace Lean FRO a Mathlib Initiative do druhého dne potvrdily, že kód hypotézu správně formuluje i dokazuje ([The Next Web](https://thenextweb.com/news/lean-mathlib-certify-riemann-hypothesis-proof-alpoge-claude)). Lidé argumentu ale ještě plně nerozumějí a Clayův institut problém podle stavu z přelomu listopadu a prosince za vyřešený neprohlásil ([AI Science Tracker](https://aisciencetracker.org/mathematics-dossier.html)). Autor pracuje pro Anthropic, tvůrce modelu Claude.
