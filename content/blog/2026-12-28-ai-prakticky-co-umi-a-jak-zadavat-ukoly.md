---
date: 2026-12-28
extra:
  author: Ondřej Profant
  comments: true
  img: ai-uvodem/2-cover.png
  layout: post
taxonomies:
  categories:
  - AI
  tags:
  - AI srozumitelně
  - informatika
title: "AI prakticky: co dnes umí a jak jí zadávat úkoly"
---

První díl, [AI úvodem](@/blog/2026-12-27-ai-uvodem-neuronove-site-a-jazykove-modely.md), vysvětlil, jak jazykové modely fungují. Tento díl je praktický: co s nimi dnes dělat, jak úlohy zadávat a jak se zorientovat v nabídce modelů. Díl je určen hlavně začátečníkům: vysvětluje základy a předpokládá jen základní zkušenost s chatem. Pokud už AI běžně používáš, můžeš přeskočit na [zadání a skilly](#zadani-a-skilly).

<!-- more -->

> **Platnost: 28. prosince 2026.** Tento díl popisuje stav k tomuto datu. Názvy modelů, ceny a nabídka se mění v řádu týdnů až měsíců, takže za půl roku bude část konkrétních údajů zastaralá.

## Ve zkratce

AI dnes dobře zvládá text, kód a strukturované informace, pokud je zadání jasné, model má kontext (všechny potřebné informace) a výsledek se dá ověřit. Nabídka modelů je široká a mění se rychle.

- **Nejdůležitější první krok:** hraj si. Zkoušej AI na úlohách, které znáš, a po prvním neúspěchu nekonči.
- **Úlohy:** shrnutí a překlad, vytěžování dat, třídění, koncepty textů, programování, dotazy nad dokumenty, hluboký výzkum, práce s obrazem a zvukem i každodenní život (například vaření).
- **Předpoklady:** zadání musí být jasné a obsahovat všechny potřebné informace (kontext). Ideální je, pokud jde výsledek ověřit (testem, porovnáním se zdrojem nebo vlastní znalostí).
- **Když o oboru nic nevím:** na orientaci stačí rozhovor s AI, u riskantních úloh (například aplikace komunikující s bankou) je třeba oboru rozumět nebo nechat výsledek zkontrolovat.
- **Zadání a skilly:** konkrétní zadání přinese víc než dražší model a opakované úlohy i kontext lze uložit jako skilly.
- **Velká trojka:** Anthropic (Claude), Google (Gemini) a OpenAI (GPT). Každý má stupně od silného a dražšího po malý a levný.
- **Jak vybrat:** zkoušet na vlastních úlohách, nezamykat se do jedné služby a nevkládat do běžných plánů citlivá data.

## Nejdůležitější první krok: hraj si

Neboj se zkoušet. Začni úlohami, které už znáš, a zkus je zpracovat nově, s pomocí AI. Nehledej hned dokonalou pracovní úlohu: vyzkoušej nápady na vaření, nech si katalogizovat sbírku sběratelských karet, upravit prezentaci nebo přeložit text. Na malých, nezávazných úlohách se nejrychleji naučíš, co model zvládá a jak mu zadávat. Hraj si na věcech, jejichž únik by nevadil, a osobní ani firemní data zatím nevkládej (viz [Soukromí](#soukromi) níže).

Důležité je neskončit u prvního neúspěchu či nedokonalosti. Řekni, co ti nesedí, zkus úlohu zadat nebo popsat jinak, nebo se modelu rovnou zeptej, jak by ji řešil. Jak zadávat dobře, popisují zásady níže. Výsledek si přitom vždy ověř.

## Úlohy, které AI dnes dobře řeší

AI je nejlepší tam, kde je výsledek text, kód nebo strukturovaná informace a kde se správnost dá zkontrolovat. Typicky jde o těchto devět skupin:

- **Práce s textem.** Shrnutí, překlad, korektura, přepis do jiného stylu nebo délky. Klíčové je popsat účel textu: marketingový materiál se píše jinak než vědecká publikace.
- **Vytěžování informací.** Údaje z faktur, smluv, e-mailů nebo článků do tabulky či strukturovaného formátu. Nejlepší je mít vždy jasně čitelná primární data (např. text dokumentu místo jeho fotky).
- **Třídění a klasifikace.** Dokumenty, dotazy zákazníků, zprávy, kategorie podle vlastních pravidel.
- **Psaní konceptů.** E-maily, osnovy, popisy, dokumentace.
- **Programování.** Psaní, vysvětlování a ladění kódu, testy, refaktoring (úprava struktury kódu beze změny chování), část práce lze zadat jako delší úkol, který model sám provádí.
- **Dotazy nad vlastními dokumenty.** Odpovědi z firemní dokumentace, smluv nebo tabulek, ideálně s odkazem na místo, odkud odpověď pochází.
- **Hluboký výzkum.** Výborný způsob, jak začít: položíš otázku, která tě opravdu zajímá, a hned uvidíš, co AI dokáže. Většina služeb (Claude, ChatGPT, Gemini) nabízí režim, ve kterém model několik minut sám prochází web a další zdroje a nakonec napíše zprávu s odkazy. Hodí se na přehled tématu, srovnání produktů nebo přípravu rešerše. Zadání má obsahovat otázku, kritéria a požadavek na zdroje. Je to ale právě úloha, kde je třeba ověřit, zda zdroje existují, říkají to, co zpráva tvrdí, a nejsou nekvalitní. Takový režim také spotřebuje víc limitů než běžný chat.
- **Práce s obrazem a zvukem.** Čtení textů z fotek (OCR), popis obrázků, přepis nahrávek. Jen pozor, obrazové materiály jsou velké a brzy mohou zahltit kontext. Nejsnazší řešení je rozdělit takovou úlohu do více kroků anebo použít specializované nástroje (typicky OCR). Nicméně lze instruovat i AI samotnou, aby takové nástroje použila.
- **Každodenní život, například vaření.** Nápady podle toho, co je doma, úprava receptů na jiný počet osob nebo bez určité suroviny, týdenní jídelníček s nákupním seznamem. Zde se hodí konkrétní zadání (kolik lidí, čas, vybavení, alergie), a u věcí, kde jde o zdraví (alergie, tepelná úprava masa), je lepší si klíčové údaje ověřit.

Společné mají to, co jsme zjistili v prvním díle: model je silný tam, kde má hodně příkladů a kde se dá výsledek ověřit. Obtížněji je to u úloh, kde je jediná chyba drahá a nikdo ji nezkontroluje, nebo u aktuálních faktů, které model nezná.

Model může zvládnout téměř jakoukoli úlohu, ale čím dál je od těchto typických úloh, tím víc zkušeností je potřeba mít a tím víc to obvykle stojí (víc pokusů, víc tokenů, víc kontroly).

## Co musí úloha splňovat

I nejlepší model selže, když úloha nemá čtyři základní předpoklady. Jsou to zároveň body, kterými se dá hodnotit, zda se AI v daném případě vyplatí.

1. **Jasné zadání.** Model nečte myšlenky, pracuje s tím, co mu řekneme. Jak zadání popsat, ukazují zásady níže.
2. **Dostatek kontextu.** Model nezná tvou firmu, projekt ani dokumenty, pokud mu je nedodáme. Dnešní modely unesou stovky stran textu najednou (kontextové okno), u hlavních modelů často kolem milionu tokenů (kousků textu, viz níže). K aktuálním faktům je potřeba vyhledávání na webu, jinak model čerpá jen z toho, co se naučil při tréninku.
3. **Přístup k datům.** Na jednorázové úkoly stačí podklady do chatu vložit. AI jde také napojit na e-mail, kalendář nebo firemní systémy, tomu se ale věnuje až [příští díl](@/blog/2026-12-28-ai-samostatne-prehled-moznosti.md).
4. **Možnost ověření.** Výsledek musí jít zkontrolovat, člověkem, testem nebo porovnáním se zdrojem. Model se může mýlit a znít přitom jistě (říká se tomu halucinace). Čím dražší je chyba, tím důležitější je kontrola.

**A co agenti?** V tomto díle mluvíme o chatu, kde úkoly zadáváš ty. AI ale umí i samostatně plnit delší úkoly, spouštět se v určený čas nebo pracovat přímo uvnitř služeb, které už používáš, například jako Copilot v Office. Tomu se věnuje [příští díl](@/blog/2026-12-28-ai-samostatne-prehled-moznosti.md).

## Token jako jednotka spotřeby a ceny

Token (kousek textu, jak jsme si vysvětlili v prvním díle) není jen technický pojem, je to i jednotka spotřeby a ceny. Přes API (rozhraní pro programy) se platí za tokeny na vstupu i výstupu a v předplatném se tokeny skrývají za limity používání. Spotřeba proto nemusí být přímočará: dlouhé podklady, opakovaně posílaná historie konverzace nebo web, který model při hledání stáhne celý, spotřebují víc tokenů, než kdybychom potřebnou informaci rovnou napsali. Čím víc modelu pošleme zbytečně, tím dráž a tím pomaleji to běží.

## Když o oboru nic nevím

Model umí většinu věcí napsat nebo navrhnout, ale to nedává jistotu, že je zadání dobré a že je daný záměr rozumný. Mnoho lidí proto naivně skočí do úkolu, který jim přerůstá přes hlavu. Jde o to odhadnout, na co stačí prostý rozhovor s AI a kdy už je potřeba rozumět oboru, protože z úkolu se stává větší projekt.

Je to podobné jako s opravou auta: návod mohu mít po ruce, a přesto větší zásah obvykle neudělám sám. Pokud chyba nic nestojí, nevadí. Čím je dražší, tím důležitější je vědět, kde moje znalosti končí.

- **Rozhovor stačí.** Když se chci něco dozvědět nebo vybrat a chyba není drahá (třeba nákupní poradce), stačí se doptat, nechat si věc shrnout a vysvětlit pojmy. Často to není jedna odpověď, ale postupné studium problému.
- **Bez znalostí to není dobrý nápad.** Typicky člověk, který neprogramuje a nechá si napsat aplikaci, jejíž součástí je automatická komunikace s bankou. Je to užitečný záměr, ale AI kód napíše a uživatel neví, jak ho bezpečně nasadit, jak chránit přístupové údaje ani jak vypadá rozumná architektura. Výsledek bývá zbytečně složitý a neefektivní (často přímo proto, že to tak bylo zadáno) a hlavně nebezpečný. Model dodá, co po něm chceš, ale často neupozorní na to, na co ses nezeptal. Navíc model nezajistí věci, které musí udělat uživatel – například bezpečné heslo.

{{ <img src="assets/img/posts/ai-uvodem/kdy-staci-ai.svg" alt="Tabulka dva krát dva podle znalosti oboru a ceny chyby. Rozumím a chyba je levná: prostě zadej. Rozumím a chyba je drahá: zadej a důsledně ověř. Nerozumím a chyba je levná: rozhovor stačí. Nerozumím a chyba je drahá: přizvi odborníka" title="Čím dražší chyba a čím méně o oboru vím, tím víc kontroly je potřeba." /> }}

Prakticky: u riskantních úloh se nejdřív zeptat, co všechno je třeba zvážit (nasazení, bezpečnost, údržba), práci rozdělit na menší kroky a výsledek nechat zkontrolovat někoho, kdo oboru rozumí. Čím méně o věci vím a čím dražší je chyba, tím důsledněji musím ověřovat.

## Zadání a skilly

Při běžném použití dnes často nerozhoduje kvalita modelu, ale kvalita zadání (promptu). Dobře popsat, co chci, přinese víc než přechod na dražší model. Pět zásad:

1. **Popiš, co chceš.** Cíl, pro koho výsledek je, v jakém formátu a jak vypadá dobrý výsledek. Pomůže jeden dva příklady.
2. **Složitou úlohu rozděl.** Rozlož ji na kroky nebo skupiny menších úkolů a zpracuj je postupně. Model pak nemusí udržet všechno najednou. Díky tomu můžeš zkontrolovat i mezivýsledky. Až hotový celek se kontroluje těžko, protože už nevidíš, jak vznikl.
3. **Hlídej kontext.** Kontextové okno se dá snadno přeplnit, například dlouhými provozními záznamy (logy), nesmyslnými nebo binárními daty, opakovaným textem či celými soubory, které k věci nepatří. Zbytečný obsah zabírá místo, zhoršuje výsledek a zdražuje provoz. Posílej jen to, co k úloze patří, a dlouhé podklady nejdřív zkrať nebo vyfiltruj.
4. **Řekni, jak se výsledek ověří.** Podle jakých kritérií, jakým testem nebo s jakým zdrojem se porovná. Model pak může kontrolovat i sám sebe, ale spolehlivější je nezávislý test nebo zdroj, a ty víš, na co se při kontrole zaměřit.
5. **Úlohu nejdřív naplánuj.** U složitějších věcí se vyplatí probrat zadání s modelem: nech ho, ať se zeptá na nejasnosti a navrhne postup. Teprve potom zadej samotnou práci.

### Ukázky zadání

Pět příkladů, jak se liší slabé a dobré zadání. Slabé zadání není špatné, jen nechává model hádat. První příklad je rozepsaný i s výsledky, u dalších jsou jen zadání.

**Strohé zadání a co z něj vznikne.** Uživatel potřebuje napsat kolegovi, že nestihne termín, a pošle jen:

```text
Napiš mail, že to nestihnu.
```

Model nemá z čeho vycházet, tak doplní obecnou omluvu. Ilustrativní výsledek:

```text
Dobrý den, bohužel vám musím sdělit, že požadovaný termín nestihnu. Omlouvám se za komplikace a děkuji za pochopení.
```

Není jasné, o jaký termín jde, kdy bude hotovo ani komu mail míří, a tón neladí s tím, že jde o kolegu. Stejnou potřebu jde zadat lépe i bez vyleštěného textu. Když jsem nemocný a nechci nic formulovat, napíšu to zkratkovitě, s překlepy a bez diakritiky, ale s informacemi:

```text
mail petr, tykam. v patek nestihnu zpravu pro klienta, jsem nemocnej, poslu v pondeli do poledne. dnes vecer mu preposlu rozdelanou verzi at muze zacit s prilohama. kratce, pratelsky
```

Ilustrativní výsledek:

```text
Ahoj Petře, zprávu pro klienta v pátek nestihnu, jsem nemocný. Pošlu ji v pondělí do poledne. Rozpracovanou verzi ti dnes večer přepošlu, ať můžeš začít s přílohami.
```

{{ <img src="assets/img/posts/ai-uvodem/dobre-zadani.svg" alt="Rozbor krátkého zadání: komu, co, do kdy, další krok a tón" title="Zadání nemusí být hezké, musí obsahovat informace." /> }}

Model si s překlepy a chybějící diakritikou obvykle poradí. Rozhoduje obsah (komu, co, do kdy, jaký tón), ne vzhled zadání. První zadání („Napiš mail, že to nestihnu“) je sice kratší, ale chybí v něm informace. Opakující se zadání jde navíc uložit jako skill (viz dále).

**Shrnutí smlouvy.** Slabé zadání:

```text
Shrň mi tuto smlouvu.
```

Lepší zadání:

```text
Jsem OSVČ a dostal jsem k podpisu přiloženou smlouvu o dílo. Shrň ji pro laika na nejvýše patnáct řádků. Uveď předmět, cenu a splatnost, termíny, sankce, podmínky výpovědi a případné automatické prodloužení. U každého bodu napiš číslo článku, ze kterého vychází. Co ve smlouvě chybí nebo je nejasné, uveď zvlášť pod nadpisem „Nejasnosti“. Nic nedomýšlej.
```

Jde o orientační shrnutí, ne o právní radu. U důležitých smluv je vhodné ověření odborníkem.

**Vytěžování faktur.** Slabé zadání:

```text
Přepiš údaje z faktur.
```

Lepší zadání:

```text
Z přiložených faktur vytáhni tyto údaje: dodavatel, IČO, číslo faktury, datum vystavení, datum splatnosti, částka bez DPH, DPH, celkem a měna. Výstup je tabulka, jeden řádek na fakturu, poslední sloupec je Poznámka. Pokud údaj chybí nebo si nejsi jistý, napiš do buňky „NEJISTÉ“ a do poznámky důvod, nic neodhaduj. Na konci u každé faktury zkontroluj, že částka bez DPH plus DPH dává celkem, a nesrovnalosti vypiš.
```

Faktury obsahují osobní a obchodní údaje, takže je potřeba dát pozor na soukromí (viz [Soukromí](#soukromi) níže).

**Složitější úloha: nejdřív plán.** Místo zadání rovnou nech model připravit postup:

```text
Chci [cíl, např. přepsat firemní směrnici do srozumitelné podoby pro nové zaměstnance]. Než začneš, polož mi nejvýše pět otázek, které potřebuješ vědět. Potom navrhni postup po krocích a u každého kroku napiš, podle čeho poznám, že je hotový a správný. S prvním krokem začni, až postup schválím.
```

**Hluboký výzkum.** Zadání má obsahovat otázku, kritéria a pravidla pro zdroje:

```text
Udělej hluboký výzkum: porovnej tři možnosti, jak ve firmě s 20 lidmi řešit sdílení dokumentů. Kritéria: cena na uživatele, ochrana dat v EU, jednoduchost. Čerpej z oficiálních stránek a ke každému tvrzení uveď odkaz. Pokud se zdroje liší, napiš to. Na konci shrň doporučení v pěti větách.
```

Výsledek je zpráva s odkazy, kterou je dobré projít: otevřít klíčové zdroje a ověřit, že říkají to, co se o nich tvrdí.

Každé lepší zadání má společné: kdo jsem a co potřebuji, práce rozdělená na položky nebo kroky, jasné pravidlo pro nejistotu a způsob ověření.

### Skilly pro rychlé zadávání

Skill je jednou popsaná a uložená opakovaná úloha: postup, pravidla, formát výstupu a příklady. Příště ji spustíš jednou větou místo dlouhého zadání. Skilly mají [Claude](https://support.claude.com/en/articles/12512176-what-are-skills), [ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) i [Gemini](https://support.google.com/gemini/answer/18560919?hl=en), dostupnost se může lišit podle tarifu.

Popis skillu je stejně důležitý jako samotné zadání. Má říct, **kdy se skill použije**, co je vstup, jak vypadá postup a výstup a jak se výsledek ověří. Dobrý kandidát je úloha, kterou děláš opakovaně a pokaždé stejně, například zpracování faktur, shrnutí porady nebo kontrola textu podle pravidel firmy.

Skill nemusí popisovat jen činnost. Stejně dobře slouží jako uložený **kontext**: kdo jsem, jaká je moje firma, jaké mám produkty, termínologii nebo styl psaní, nebo třeba parametry mojí fotovoltaické elektrárny (výkon, umístění, tarif). Pak nemusíš při každém zadání znovu uvádět, o co jde, a odpovědi jsou přesnější.

Skillů může být prakticky libovolný počet, jeden na každou opakovanou činnost i na každý kontext. Nejsou nic nedosažitelného: založí se během pár minut (často tak, že model sám zapíše, co jsi právě vyzkoušel) a lze je kdykoli rychle upravit, když výsledek nesedí. Začít můžeš jedním krátkým skillem a počkat, jak se osvědčí. Ukázka skillu (tentýž příklad s fakturami jako výše, zjednodušeně, formát se u služeb liší):

```text
Název: Zpracování faktur
Kdy použít: když dostanu fakturu (PDF nebo fotku) a mám z ní vytáhnout údaje do tabulky.
Vstup: jedna nebo více faktur.
Postup:
1. Vytáhni dodavatele, IČO, číslo faktury, datum vystavení a splatnosti, částku bez DPH, DPH, celkem a měnu.
2. Pokud údaj chybí nebo si nejsi jistý, napiš „NEJISTÉ“ a důvod. Nic neodhaduj.
3. Zkontroluj, že bez DPH plus DPH dává celkem, a nesrovnalosti vypiš.
Výstup: tabulka, jeden řádek na fakturu.
```

Příště pak stačí napsat: „Zpracuj tyto faktury“. Postup, pravidla i kontext už model zná.

## Přední modely: Anthropic, Google, OpenAI

Všichni tři velcí poskytovatelé dělí své modely do čtyř úrovní podle schopností, rychlosti a nákladnosti. Zařazení v tabulce je přibližné a vychází z toho, jak své stupně označují a řadí sami poskytovatelé. Nejde tedy o přesné ekvivalenty.

| Úroveň | Anthropic (Claude) | Google (Gemini) | OpenAI (GPT) |
| --- | --- | --- | --- |
| 1. Špička: těžké uvažování a dlouhé samostatné úkoly | Claude Fable 5.2 | Gemini 4 Carbon | GPT-6.3 Astra |
| 2. Výkonný: náročná práce a programování | Claude Opus 5.6 | Gemini 4 Neon | GPT-6.2 Sol |
| 3. Pracovní: běžná práce, dobrý poměr rychlosti a výkonu | Claude Sonnet 5.6 | Gemini 4 Helium | GPT-6.1 Terra |
| 4. Malý: velké objemy jednoduchých úloh | Claude Haiku 5.5 | Gemini 3.5 Flash-Lite | GPT-6 Luna |

Silnější modely lépe zvládají složité úvahy a dlouhé úkoly, ale jsou pomalejší a dražší. Malé modely jsou rychlé a levné, ale na těžké úlohy nestačí. Základní schopnosti mají všichni podobné: chat, práci s dokumenty a obrázky, programování a API. Liší se spíše ekosystémem a detaily, které se rychle mění. U Googlu je malý stupeň starší generace (Gemini 3.5 Flash-Lite), protože řada Gemini 4 zatím srovnatelně levný model nemá. Který model se pro tebe hodí, zjistíš jen na vlastních úlohách.

Zdroje tabulky (stav k 28. 12. 2026): [přehled modelů Claude](https://platform.claude.com/docs/en/models/overview), [přehled modelů OpenAI](https://developers.openai.com/api/docs/models), [přehled modelů Gemini](https://aistudio.google.com/docs/models), [ceník Gemini](https://aistudio.google.com/docs/pricing) a [vysvětlení názvů Gemini 4](https://learnprompting.org/blog/understanding-google-s-gemini-model-names).

**Jak číst názvy modelů.** Název obvykle obsahuje rodinu, jméno stupně a často číslo verze (například Claude Sonnet 5.6, Gemini 4 Helium nebo GPT-6.1 Terra). Stupeň určuje schopnosti a cenu, ale sama jména o pořadí nic neříkají: u Gemini 4 jsou to názvy chemických prvků. Čísla verzí se navíc mezi stupni liší, takže nejsou srovnatelná; říkají jen, jak nový je model v rámci svého stupně. Pokud už máš předplatné a ztrácíš se v nabídce, najdi svůj model v tabulce výše: řádek ti řekne, jestli je to špička, pracovní kůň, nebo malý rychlý model. Pro běžnou práci obvykle stačí třetí úroveň, nejsilnější stupeň si nech na těžké úkoly. Který model právě používáš, zjistíš zpravidla v nabídce výběru modelu v aplikaci. Dostupné modely se liší podle předplatného.

**Základní předplatné.** Vychází zhruba na 500 Kč měsíčně: [ChatGPT Plus](https://chatgpt.com/pricing) stojí 499 Kč, [Google AI Pro](https://gemini.google/subscriptions/) 549,99 Kč a [Claude Pro](https://claude.com/pricing) 20 USD. Levnější vstupní varianty jsou ChatGPT Go za 200 Kč a Google AI Plus za 149,99 Kč. Všichni nabízejí i bezplatnou verzi s omezením.

<span id="soukromi"></span>**Soukromí.** Placené základní předplatné samo o sobě nezaručí, že se konverzace nebudou používat k trénování modelů. Do běžných plánů proto nevkládej citlivá data a zkontroluj si nastavení soukromí. Podrobně i s dalšími riziky (zkreslení, backdoory nebo škodlivé pokyny ukryté v textu, který model čte) to rozebírá [čtvrtý díl](@/blog/2026-12-29-ai-bezpecne.md).

## Jak vybrat

Volbu modelu je nejlepší brát jako zkoušku na vlastních úlohách, ne jako hledání nejlepšího modelu. Praktický postup:

1. **Začni v chatu.** Vyzkoušej své skutečné úkoly u dvou nebo tří poskytovatelů. Na jednorázovou práci to stačí a hned uvidíš, co funguje. Postup, který se osvědčí, si hned ulož jako skill, ať ho při příští úloze nemusíš skládat znovu. Dokonce můžeš AI poprosit, ať ti z úlohy, kterou jste právě řešili, udělá skill.
2. **U citlivých dat** zvaž open-weight model (otevřený model, který si můžeš spustit sám) na vlastním hardwaru nebo alespoň evropského poskytovatele. U velkých amerických poskytovatelů zkontroluj smluvní podmínky a region zpracování.
3. **Nezamykej se do jednoho modelu.** Za půl roku bude nabídka jiná, proto občas zkus stejnou úlohu i u konkurence.

**Na závěr: hraj si.** Nejlepší způsob, jak AI poznáš, je používat ji. Zkoušej malé úlohy z běžného dne, po prvním nepovedeném výsledku to nevzdádej, uprav zadání a zeptej se modelu, jak na to. Čím víc si s ní pohraješ, tím líp uvidíš, co zvládá a kde je potřeba dát pozor.

**Co dál.** [Třetí díl](@/blog/2026-12-28-ai-samostatne-prehled-moznosti.md) je o AI, která pracuje samostatně: agenti, časové spouštění, napojení na další služby a AI schovaná v nástrojích, které už používáš. [Čtvrtý](@/blog/2026-12-29-ai-bezpecne.md) se věnuje rizikům a bezpečnosti, pátý se bude věnovat alternativám k velké trojce: open-weight a evropským modelům včetně hardwaru.
