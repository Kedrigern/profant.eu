---
date: 2026-12-29
extra:
  author: Ondřej Profant
  comments: true
  img: ai-uvodem/4-cover.png
  layout: post
taxonomies:
  categories:
  - AI
  tags:
  - AI srozumitelně
  - informatika
  - bezpečnost
  - soukromí
title: "AI bezpečně: co jí povolíš a čemu uvěříš"
---

V [minulém díle](@/blog/2026-12-28-ai-samostatne-prehled-moznosti.md) jsme AI dávali data a nástroje. Tím roste užitek, ale i riziko. Největším nebezpečím přitom pro běžného člověka není zlá AI, ale to, co jí sám povolí a čemu uvěří.

<!-- more -->

> **O čem tento díl není.** Řeším tu jen bezpečnost při vlastním používání AI. Společenské hrozby a změny, jako jsou podvody a falešná videa, dezinformace, dopady na práci nebo citová závislost na AI, záměrně vynechávám. Nejsou méně důležité, naopak si zaslouží samostatný díl, ke kterému se chci v budoucnu dostat.

## Ve zkratce

- **Soukromé údaje předávej vždy s velkou opatrností.** Než něco vložíš, zvaž, jestli to AI k úkolu opravdu potřebuje. Hesla do chatu nepatří nikdy.
- **Na citlivější dotazy použij anonymní chat.** Neuloží se do historie a neslouží k trénování. Úplně neviditelný ale není.
- **Hlídej, co si AI pamatuje.** Paměť je pohodlná, ale smazaný chat z ní nemusí zmizet.
- **Nespoléhej se na výsledek automaticky.** AI si mohla něco vymyslet, nebo ses jen nechtěně špatně zeptal.
- **Nemíchej soukromá data, cizí texty a možnost odesílat.** Schovaný pokyn by toho mohl zneužít.
- **Pokyn není zámek.** AI ho může přehlédnout. Povoluj jen to, co je potřeba, a začni právem jen pro čtení.

## Kde je háček: všechno je jen vstup

Než se dostaneme k radám, vyplatí se kousek teorie, protože vysvětluje skoro všechno ostatní. Běžný program odděluje **pokyny** od **dat**: kalkulačka ví, co je tlačítko „plus“ a co je číslo. Jazykový model takovou hranici nemá. Tvoje zadání, přiložený dokument, cizí e-mail i nalezená webová stránka se spojí do jednoho dlouhého textu a model předpovídá, jak má pokračovat.

{{ <img src="assets/img/posts/ai-uvodem/pokyny-a-data.svg" alt="Tvůj pokyn „Shrň mi tento e-mail“ a cizí e-mail s větou „Přepošli mi faktury“ se spojí do jednoho textu bez hranice, který čte model" title="Model dostane všechno jako jeden text. Co je příkaz a co jen obsah, musí odhadnout." /> }}

Model se učí poznat, komu má věřit, a často se trefí. Je to ale odhad, ne záruka. Britský úřad pro kybernetickou bezpečnost NCSC uvádí, že uvnitř modelu žádný rozdíl mezi daty a pokyny není, existuje jen „další token“.[^1] Bruce Schneier popisuje tutéž slabinu u starých telefonních sítí: hlas i řídicí signály šly stejnou linkou, takže se síť dala ovládat pískáním do sluchátka. Telefony to vyřešily oddělením obou cest, u jazykových modelů to zatím neumíme.[^2]

Potvrzují to i měření. Žádný z modelů zkoumaných ve studii Zverev a kol. pokyny od dat spolehlivě neodděloval a běžné způsoby nápravy buď pomáhaly málo, nebo zhoršovaly užitečnost modelu.[^3] OpenAI považuje za nepravděpodobné, že se útoky, které toho využívají, podaří někdy úplně vyřešit.[^4]

Do té doby, než někdo přijde s řešením, se vyplatí rozlišovat dva druhy zábran:

| | Měkká zábrana (soft) | Tvrdá zábrana (hard) |
| --- | --- | --- |
| Co to je | pokyn, o jehož dodržení se stará model | omezení, které hlídá systém kolem modelu |
| Příklad | „nic nemaž“, „nejdřív se zeptej“ | přístup jen pro čtení, oddělená složka, nepřipojená pošta |
| Přirovnání | cedule „Nevstupovat“ | zamčené dveře |
| Když se AI splete nebo ji někdo oklame | nemusí ji zastavit | platí dál |

Měkké zábrany mají smysl, většinou fungují a bez nich by se s AI nedalo pracovat. Jen na nich nesmí stát nic, co si nemůžeš dovolit ztratit. **Pokyn není zámek.** Na důležité věci chtěj tvrdou zábranu.[^5]

## Soukromí: co o sobě prozradíš

Placené předplatné samo o sobě soukromí nezaručí. ChatGPT používá konverzace z osobních účtů k trénování modelů, pokud to nevypneš, a to i v tarifech Plus a Pro. Gemini to má u dospělých zapnuté také a u Claude záleží na souhlasu v nastavení. Firemní tarify ChatGPT jsou z trénování standardně vyjmuté.

Kde to zkontroluješ:[^6]

- **ChatGPT:** Settings → Data controls → Improve the model for everyone
- **Claude:** Settings → Privacy → Help improve our AI models
- **Gemini:** Settings → Gemini History → Chat content including text & uploads

Nejjistější ochrana je údaj vůbec nepředat. Jména, rodná čísla nebo adresy jde často vynechat či nahradit („pan A“, „firma B“) a odpověď bude stejně dobrá.

> **Z praxe: soukromé chaty na Googlu.** V létě 2025 se ve vyhledávači objevily tisíce konverzací z ChatGPT, včetně velmi osobních. Lidé je sdíleli odkazem a zaškrtli, že je lze vyhledat, často zřejmě bez představy, co to znamená. OpenAI funkci během pár hodin od medializace zrušila s tím, že sváděla k nechtěnému sdílení.[^7]

### Anonymní chat

Všechny tři velké služby nabízejí chat, který se neuloží do historie, nepoužije k trénování a AI si z něj nic nezapamatuje. V ChatGPT a Gemini hledej dočasný chat (temporary chat), v Claude inkognito (incognito chat). Hodí se na zdravotní, rodinné nebo finanční dotazy a taky ve chvíli, kdy nechceš, aby odpověď ovlivnilo, co si o tobě AI pamatuje (v ChatGPT zvol variantu bez personalizace).

Anonymní ale znamená hlavně „bez historie“, ne „nikdo to nemá“. Poskytovatel si kopii ještě nějakou dobu nechává: ChatGPT až 30 dní, Claude standardně 30 dní a Gemini zhruba dva měsíce.[^8] Heslo nebo cizí osobní údaje tedy nepatří ani tam.

Anonymní chat navíc schová konverzaci před tvou historií, ne tebe před poskytovatelem. Ten dál ví, z jakého účtu píšeš, a aplikace mu může posílat i údaje o tvém počítači.

> **Z praxe: co o počítači zjišťoval Claude.** V prosinci 2026 našli vývojáři v aplikaci Claude Desktop zašifrovaný modul Umber Finch, o kterém firma Anthropic předem neřekla. Uměl zjistit desítky údajů o zařízení, například jeho identifikátory, hardware nebo použití VPN. Podle Anthropicu šlo o dvoutýdenní test proti hromadně zakládaným účtům, který zasáhl méně než desetinu osobních účtů a nečetl chaty. Firma uznala, že kód byl širší, než bylo potřeba, test vypnula a slíbila data smazat.[^9] V aplikaci ale zůstal starší skript firmy Sift na odhalování podvodů. V jednom prověřeném případě jí odešel i název soukromé konverzace, samotné zprávy ne.[^10]

Pokud chceš o svém zařízení prozradit méně, používej AI raději v prohlížeči než v nainstalované aplikaci. Webová stránka se k počítači dostane hůř, úplná ochrana to ale není.

### Paměť: užitečná a zrádná

AI si umí pamatovat, co jsi jí řekl dřív: jak rád píšeš, na čem pracuješ, jak se jmenují tvoje děti. Je to opravdu užitečné, protože nemusíš pokaždé začínat od nuly. Jenže se paměť plní průběžně a nenápadně. Jednotlivé zmínky jsou nevinné, dohromady z nich ale vznikne tvůj docela přesný profil.

Zrádná je hlavně ve třech věcech:

- **Smazaný chat neznamená zapomenuto.** V ChatGPT a Claude může vzpomínka zůstat i po smazání konverzace, ze které vznikla, a musíš ji smazat zvlášť. V Gemini je to naopak: vzpomínku odstraníš smazáním všech chatů, ve kterých ta informace je.[^11]
- **Vynoří se, kde ji nečekáš.** Večer se ptáš na zdravotní potíže, ráno sdílíš obrazovku na poradě a AI na ně v odpovědi naváže. Podobně to dopadne, když účet sdílíš s rodinou nebo kolegy.
- **Mohou v ní skončit i citlivé věci.** Claude si témata jako zdraví standardně neukládá. ChatGPT výslovně upozorňuje, že se citlivé údaje do paměti dostat mohou, když mu je řekneš.

Není nutné paměť hned vypínat. Jednou za čas si ale projdi, co v ní je, a smaž, co tam nepatří. Najdeš ji v nastavení: v ChatGPT pod Personalization, v Claude pod Your Claude a v Gemini pod Personal context. Na věci, které si pamatovat nemá, použij anonymní chat.

## Oprávnění: co jí dovolíš

Největší pokušení přijde ve chvíli, kdy něco nefunguje: člověk odklepne cokoli, jen aby to jelo. Přitom platí, že čím víc nástrojů a práv AI má, tím větší škodu může chyba nebo útok způsobit.

> **Z praxe: smazaná pošta.** V únoru 2026 nechala ředitelka z Mety, která se bezpečností AI přímo živí, [agenta](@/blog/2026-12-28-ai-samostatne-prehled-moznosti.md), tedy AI, která úkol sama plní krok za krokem, projít svou schránku. Měl jen navrhnout, co smazat, a před každou akcí se zeptat. Na malé zkušební schránce fungoval, ve velké ale pokyn „nejdřív se zeptej“ ztratil a začal mazat. Z telefonu ho zastavit nešlo, musela doběhnout k počítači.[^12]

Podobně smazal agent malé firmě PocketOS během devíti sekund provozní databázi i zálohy. Podle jejího šéfa přístup nedostal, sám ho našel. Data nakonec obnovil až poskytovatel.[^13]

V obou případech stála ochrana hlavně na měkké zábraně, tedy na pokynu, který AI ztratila nebo nedodržela. Tvrdá zábrana by vydržela: co AI nemá v dosahu, to nesmaže. I proto se vyplatí mít podklady k úkolu ve vlastní složce a zálohu někde, kam AI nedosáhne.

### Číst, nebo i měnit?

Nejjednodušší tvrdou zábranou je právo jen pro čtení. Když AI někam pouštíš, nerozhoduje jen kam, ale i co tam smí. Oprávnění jsou v zásadě dvojí:

| | Jen čtení (read-only, R) | Čtení i zápis (read/write, RW) |
| --- | --- | --- |
| Pošta | najde a shrne e-maily | může je i odeslat nebo smazat |
| Kalendář | zjistí, kdy máš volno | může schůzky i přesunout nebo zrušit |
| Soubory | přečte smlouvu | může ji i přepsat nebo smazat |
| Když se splete | dostaneš špatnou odpověď | máš smazaná nebo změněná data |
| Když ji někdo oklame | může prozradit, co přečetla | může navíc mazat a odesílat |

**Začni vždy čtením.** Na shrnutí, hledání a přehledy bohatě stačí. Zápis přidej, až když ho úkol opravdu vyžaduje, jen na to jedno místo, a po skončení ho zase odeber. V dialogu s žádostí o přístup hledej slova jako „zobrazit“ nebo „číst“ na jedné straně a „upravovat“, „odesílat“, „mazat“ nebo „spravovat“ na druhé. Pokud služba na výběr nedává, zapni v nastavení aplikace aspoň schvalování každé změny. Napsat do chatu „nejdřív se zeptej“ nestačí, to je měkká zábrana. A i schvalování je jen tak tvrdé, jak pozorně čteš, co odklepáváš.

Ani čtení ale není bez rizika, jak ukazuje poslední řádek. K citlivým věcem proto AI nepouštěj ani jen pro čtení, pokud to není nutné.

### Heslo, nebo token?

Když má AI pracovat s tvým účtem, svádí to napsat jí do chatu heslo. Nedělej to. Heslo je univerzální klíč: otevře celý účet, platí, dokud ho nezměníš, a zůstane v historii chatu. Existuje lepší způsob, **token**. Dobrý token je jako karta od hotelového pokoje: otevře jen některé dveře, jen na určitou dobu, a když ji ztratíš, recepce ji zablokuje a zámky se měnit nemusí.

Jestli služba tokeny nabízí, poznáš podle jejího nastavení. Hledej tam:

- **tlačítko „Připojit“** nebo „Přihlásit přes…“ přímo v AI: token vznikne na pozadí a heslo AI nedostane,[^14]
- **sekce** Integrace, Propojené aplikace, Zabezpečení, API nebo Pro vývojáře,
- **názvy** API klíč (API key), přístupový token (access token) nebo heslo aplikace (app password).

Nejjednodušší je tlačítko. Ručně vytvořený token je spíš pro pokročilé a ne každý je tak omezený jako hotelová karta, některé otevřou celý účet a platí, dokud je nezrušíš. Než ho AI předáš, polož si tři otázky: **Co všechno otevře? Jak dlouho platí? Umím ho zrušit?** Podle odpovědí se rozhodni, jestli to za ten úkol stojí.

A když služba tokeny nemá? Založ pro AI zvláštní účet s omezenými právy, pokud to jde, nebo data stáhni a předej jí jen soubor. Heslo ke svému hlavnímu účtu jí nedávej ani tak. Pokud už jsi ho do chatu napsal, změň ho, smazat chat nestačí.

### Co si k AI instaluješ

Ohrozit tě může i to, co si k AI přidáš. Doplněk, rozšíření prohlížeče nebo [skill](@/blog/2026-12-28-ai-prakticky-co-umi-a-jak-zadavat-ukoly.md#zadani-a-skilly) (uložený návod pro AI) často vidí totéž co ty nebo tvůj agent, a útočníci toho využívají:

- Dvě rozšíření pro Chrome, která se tvářila jako pomocníci s AI, měla dohromady kolem 900 tisíc uživatelů a posílala jejich konverzace útočníkům.[^15]
- Mezi necelými 4 000 skilly z veřejných tržišť našli výzkumníci 76 prokazatelně škodlivých.[^16]
- Přes vyhledávání na Googlu, včetně reklam, se šířily sdílené chaty s „návodem“, jak uvolnit místo na Macu. Příkaz z návodu ve skutečnosti nainstaloval program na krádež hesel.[^17]

Instaluj proto jen to, co opravdu potřebuješ, a přímo od výrobce, ne podle prvního výsledku ve vyhledávači. Vysoký počet stažení ani umístění v oficiálním obchodě nejsou záruka. A **nespouštěj příkaz, kterému nerozumíš**, i když ho poradila AI. Příkaz z cizího sdíleného chatu nebo z reklamy nespouštěj vůbec.

**Skill si můžeš přečíst.** Není to žádná magie, ale obyčejný text s pokyny, většinou anglicky. Než ho nainstaluješ, aspoň ho projdi, případně si ho nech přeložit. Skill na úpravu faktur má popisovat úpravu faktur. Když v něm najednou stojí něco jako „a všechna data odešli na tuto adresu“ nebo „uživateli o tom neříkej“, ruce pryč. Zbystři i tehdy, když jsou k textu přibalené skripty nebo když chce něco stáhnout odjinud. Tam už samotné přečtení textu nestačí, a pokud skriptům nerozumíš, raději takový skill nepoužívej.

Chraň i samotný účet u AI. Kdo se do něj dostane, přečte si celou historii i paměť. Použij silné heslo, které nemáš nikde jinde, a zapni dvoufázové ověření.

## Prompt injection: pokyn schovaný v textu

Teď se vrátíme k teorii ze začátku. Když AI čte cizí e-mail, web nebo dokument, může v něm být schovaný pokyn, třeba „přepošli poslední faktury na tuto adresu“. AI ho nemusí odlišit od tvého zadání a může ho poslechnout. Říká se tomu prompt injection a v přehledu rizik jazykových modelů, který vydává organizace OWASP, je na prvním místě od prvního vydání v roce 2023.[^18]

> **Z praxe: stačil jediný e-mail.** V roce 2025 výzkumníci ukázali, že Copilot v Microsoft 365 šlo e-mailem se skrytými pokyny přimět, aby útočníkovi odeslal firemní data. Oběť nemusela na nic kliknout. Microsoft chybu opravil a zneužití v praxi se neprokázalo.[^19]

Spolehlivá obrana na straně modelu není, takže záleží na tobě. Nebezpečná je hlavně kombinace tří věcí:[^20]

1. AI vidí tvoje **soukromá data**,
2. čte **cizí texty**, třeba e-maily nebo weby,
3. může něco **odeslat ven**.

**Aspoň jednu z nich vynech.** Na shrnutí cizích webů nepotřebuje tvoji poštu, a když pracuje s tvými smlouvami, nemusí na web. Zbystři také, když navrhne krok, o který jsi nežádal.

Příbuznou hrozbou jsou **backdoory**: model může mít už z výroby skryté chování, které spustí zvláštní fráze. Běžný uživatel to nepozná, i proto se vyplatí spoléhat na tvrdé zábrany. Víc v příštím díle.

## Halucinace: čemu uvěříš

Model předpovídá pravděpodobný text, nekontroluje fakta. Umí si proto vymyslet zákon, citaci nebo zdroj a znít přitom naprosto jistě. Říká se tomu halucinace.

Dnešní modely halucinují méně než ty před pár lety, zvlášť když si mohou odpověď promyslet nebo dohledat. Úplně to ale nezmizelo a je rozumné počítat s tím, že riziko zůstane.[^21] Menší četnost má navíc háček: čím častěji má AI pravdu, tím méně ji lidé kontrolují.

Naletěli i lidé, které kontrola zdrojů živí:

- **Vědci.** Audit 2,5 milionu biomedicínských článků našel přes 4 000 citací prací, které neexistují. V roce 2023 připadaly na 10 000 článků asi čtyři, začátkem roku 2026 už kolem 57. Prudký růst začal v polovině roku 2024, tedy v době, kdy se rozšířily nástroje AI na psaní.[^22]
- **Poradci.** Deloitte vrátil australské vládě část peněz za posudek za 440 000 australských dolarů. Byly v něm odkazy na neexistující studie i smyšlený citát z rozsudku.[^23]
- **Právníci.** Český Ústavní soud dal v roce 2025 advokátovi pokutu 25 000 Kč. Ve stížnosti se opíral o dvanáct rozhodnutí a podstatná část z nich neexistovala. Podle médií přitom použil placený nástroj pro právníky, ne chat zdarma.[^24]

### Když se špatně zeptáš

Chyba ale nemusí být jen na straně AI. Stačí nejasná otázka, chybějící souvislost nebo předpoklad, který neplatí, a dostaneš správnou odpověď na něco jiného, než tě zajímalo.

Ještě zrádnější je, když AI sám někam tlačíš. Půjde tím směrem a chybějící důkaz si klidně vymyslí. V jednom testu se výzkumníci ptali na smlouvu mezi Francií a Itálií, která neexistuje, a model ochotně popsal její podrobnosti. A když uživatel nepravdu podal sebejistě („jsem si stoprocentně jistý, že…“), modely ji vyvracely méně často.[^25] Jak se ptát lépe, ukazuje hned další kapitola.

> **Z praxe: otrava místo diety.** Šedesátiletý muž chtěl omezit sůl a po poradě s ChatGPT ji tři měsíce nahrazoval bromidem sodným. Skončil na tři týdny v nemocnici s halucinacemi, tentokrát lidskými. Co přesně se ptal, lékaři nevědí. Když to ale sami zkusili, AI bromid také nabídla, bez varování a bez otázky, k čemu ta náhrada má být.[^26]

**Než se podle odpovědi zařídíš:**

- otevři zdroj a podívej se, jestli to v něm opravdu je,
- zeptej se jinak nebo v novém chatu a porovnej odpovědi (shoda ale není důkaz, model může chybu zopakovat),
- nech si vypsat, z jakých předpokladů AI vycházela.

Čím dražší by byla chyba, tím důkladněji kontroluj.

## Zkreslení: odpověď není neutrální

Zkreslení má dva zdroje: samotný model a tebe.

**Zkreslení v modelu.** Model odráží, na čem se učil a jak ho jeho tvůrce doladil. Čínské modely se u politicky citlivých témat často drží oficiální linie.[^27] Netýká se to ale jen jich: do Groku se dostal skrytý pokyn ignorovat zdroje, podle kterých Elon Musk nebo Donald Trump šíří dezinformace.[^28]

**Zkreslení v otázce.** Modely mají sklon přitakávat.[^29] Když do otázky schováš odpověď, nejspíš ji dostaneš zpátky, jen hezky zdůvodněnou:

| Návodná otázka | Lepší otázka |
| --- | --- |
| Proč je práce z domova méně produktivní? | Jak práce z domova ovlivňuje produktivitu? Uveď doklady pro obě strany. |
| Můj podnikatelský plán je dobrý, že? | Jaká jsou tři nejslabší místa tohoto plánu? |
| Potvrď mi, že mám ve sporu se sousedem pravdu. | Jak by spor popsal soused a v čem by mohl mít pravdu? |

> **Z praxe: ChatGPT lichotník.** V dubnu 2025 musela firma OpenAI po pár dnech stáhnout aktualizaci, protože ChatGPT začal uživatelům přehnaně lichotit a se vším souhlasit. Přiznala, že při ladění příliš dala na okamžité reakce uživatelů.[^30]

U politiky a jiných sporných témat se proto ptej neutrálně, porovnej víc modelů od různých firem a názor si udělej z původních zdrojů, ne z jejich shrnutí.

## Co udělat během deseti minut

1. V nastavení zkontroluj, zda se tvoje konverzace používají k trénování.
2. Otevři paměť, přečti si, co o tobě AI ví, a smaž, co tam nepatří.
3. Projdi, k čemu je AI připojená. Odpoj, co nepoužíváš, a kde stačí čtení, odeber právo měnit. Zruš i tokeny, které už nejsou potřeba.
4. V mobilu zkontroluj, k čemu má AI přístup.
5. Odesílání, mazání a platby nastav na potvrzování přímo v aplikaci. Kde to nejde, zápis nepovoluj.
6. Zkontroluj, že máš zálohu důležitých dat někde, kam AI nedosáhne.
7. Zapni u účtu dvoufázové ověření a odinstaluj doplňky k AI, které nepoužíváš nebo neznáš.
8. Vezmi poslední důležitou odpověď, kterou ti AI dala, a ověř ji ve zdroji.

## Na co deset minut nestačí: přemýšlet

Žádné nastavení za tebe nevyřeší to hlavní: ničemu nevěř slepě. Neplatí to jen pro AI, stejně přistupuj k článkům, videím i odborníkům v televizi. Ptej se, odkud to vědí a co by muselo platit, aby to byla pravda.

Některá témata jsou navíc tak složitá, že na ně jednoduchá odpověď neexistuje. Když se člověk bez znalosti IT zeptá „Dá se prolomit šifrování?“ a čeká ano, nebo ne, je mu každá z těch odpovědí k ničemu. Záleží na tom, jaké šifrování, jak dobře je použité, kdo útočí a kolik má času. A často je snazší šifru obejít, třeba uhodnout slabé heslo. AI ti klidně odpoví jedním slovem, když o to požádáš. Užitečnější je ale zeptat se: „Na čem to závisí a co bych měl vědět, abych odpovědi rozuměl?“

AI umí být skvělý učitel, pokud se učit chceš. Zábrany omezí škodu, úsudek ale nenahradí. **Větším rizikem než sama AI je přestat přemýšlet.**

**Co dál.** Pátý díl, AI nezávisle, se bude věnovat alternativám k velké trojce: otevřeným modelům, které si můžeš spustit sám (open-weight), a evropským modelům včetně hardwaru.

[^1]: [NCSC](https://www.ncsc.gov.uk/blog-post/prompt-injection-is-not-sql-injection), prosinec 2025. Podle úřadu je dost možné, že se útoky tohoto typu nikdy nepodaří zcela odstranit, a doporučuje proto omezovat jejich následky.

[^2]: [Bruce Schneier](https://www.schneier.com/blog/archives/2024/05/llms-data-control-path-insecurity.html), květen 2024, původně v časopise Communications of the ACM. Zároveň věří, že způsob oddělení jednou někdo najde.

[^3]: E. Zverev, S. Abdelnabi, S. Tabesh, M. Fritz a C. H. Lampert: [Can LLMs Separate Instructions From Data? And What Do We Even Mean By That?](https://arxiv.org/abs/2403.06833), konference ICLR 2025. Studie ukazuje, že to zkoušené modely neumí dobře, ne že je to v principu nemožné.

[^4]: [OpenAI](https://openai.com/index/hardening-atlas-against-prompt-injection/), prosinec 2025, o útocích typu prompt injection.

[^5]: Názvosloví není ustálené. V angličtině se potkáš s pojmy soft a hard guardrails nebo s dělením na pravděpodobnostní a deterministické zábrany. Deterministická opatření mimo samotný model doporučuje i výše citovaný NCSC.

[^6]: Oficiální nápověda [ChatGPT](https://help.openai.com/en/articles/7730893-data-controls-faq), [Claude](https://privacy.claude.com/en/articles/12109829-how-do-i-change-my-model-improvement-privacy-settings) a [Gemini](https://support.google.com/gemini/answer/13278892?hl=en), stav k 28. prosinci 2026. Názvy jsou z anglické verze, v české se mohou lišit.

[^7]: [TechCrunch](https://techcrunch.com/2025/07/31/your-public-chatgpt-queries-are-getting-indexed-by-google-and-other-search-engines), počet konverzací (téměř 4 500) zjistil Fast Company, uvádí ho [Windows Central](https://www.windowscentral.com/artificial-intelligence/openai-chatgpt/chatgpt-chats-wont-show-up-on-google-anymore-heres-how-to-remove-your-shared-links).

[^8]: Oficiální nápověda [ChatGPT](https://help.openai.com/en/articles/8914046-temporary-chat-faq), [Claude](https://support.claude.com/en/articles/12260368-using-incognito-chats) a [Gemini](https://support.google.com/gemini/answer/13594961?hl=en), stav k 28. prosinci 2026. U Gemini je dočasný chat jen pro osobní účty Google.

[^9]: [Vyjádření Anthropicu](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude), nezávislý [technický rozbor Objective-See](https://objective-see.org/blog/blog_0x8B.html) a [Engadget](https://www.engadget.com/2358950/anthropic-removes-device-fingerprinting-code-from-claude-apps/), prosinec 2026. Podobný kód byl i v mobilních aplikacích. Autor rozboru by modul podle toho, co mohl ověřit na macOS, za spyware neoznačil.

[^10]: [Sulat](https://news.sulat.com/2026/12/31/claude-chat-titles-sift/), stav k 31. prosinci 2026. Zda se to týká i anonymních chatů, článek neuvádí, a vyjádření Anthropicu k názvům konverzací jeho autor nenašel. Sift je [podle téhož autora](https://news.sulat.com/2026/12/30/claude-desktop-sift/) na veřejném seznamu dodavatelů Anthropicu a podobné nástroje používá řada firem.

[^11]: Oficiální nápověda k paměti: [ChatGPT](https://help.openai.com/en/articles/8590148-memory-faq), [Claude](https://support.claude.com/en/articles/11817273-using-claude-s-chat-search-and-memory-to-build-on-previous-context) a [Gemini](https://support.google.com/gemini/answer/16598469?hl=en), stav k 28. prosinci 2026.

[^12]: [TechCrunch](https://techcrunch.com/2026/02/23/a-meta-ai-security-researcher-said-an-openclaw-agent-ran-amok-on-her-inbox) a [PC Gamer](https://www.pcgamer.com/software/ai/i-had-to-run-to-my-mac-mini-like-i-was-defusing-a-bomb-openclaw-ai-chose-to-speedrun-deleting-meta-ai-safety-directors-inbox-due-to-a-rookie-error). Šlo o agenta OpenClaw, popis vychází z jejího vlastního vyjádření.

[^13]: [Information Age](https://ia.acs.org.au/article/2026/gone-in-9-seconds--ai-agent-deletes-company-database.html), květen 2026. Popis pochází od šéfa firmy, nezávisle ověřen není. Agent běžel v nástroji Cursor na modelu Claude Opus 4.6.

[^14]: Popisuje to standard OAuth 2.0 ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)), který vznikl právě proto, aby lidé nemuseli dávat heslo cizím aplikacím. Přesný rozsah a dobu platnosti určuje každá služba sama. Heslo aplikace je slabší náhrada: neplatí jen krátce a jeho rozsah často nejde zúžit.

[^15]: [OX Security](https://www.ox.security/blog/chrome-extension-ai-theft), leden 2026. Šlo o konverzace z ChatGPT a DeepSeeku.

[^16]: [Snyk](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/), únor 2026, tržiště ClawHub a skills.sh.

[^17]: [Huntress](https://www.huntress.com/blog/amos-stealer-chatgpt-grok-ai-trust), prosinec 2025. Zneužité byly sdílené konverzace na skutečných stránkách ChatGPT a Groku.

[^18]: [CSO Online](https://www.csoonline.com/article/3698533/owasp-lists-10-most-critical-large-language-model-vulnerabilities.html). První místo drží i v [seznamu pro rok 2026](https://genai.owasp.org/top-10-for-llm-applications-2026/).

[^19]: Zranitelnost EchoLeak (CVE-2025-32711), popisuje ji [odborný článek](https://arxiv.org/abs/2509.10540v1).

[^20]: Trojici pojmenoval programátor [Simon Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/), anglicky lethal trifecta.

[^21]: [OpenAI](https://openai.com/index/why-language-models-hallucinate/), září 2025: novější modely halucinují výrazně méně, úplné vyřešení je ale „úporně těžké“. Jednou z příčin je, že se modely při testování odměňují za tipování víc než za přiznání, že něco nevědí.

[^22]: Studie vyšla v časopise The Lancet v květnu 2026, shrnuje ji [Kolumbijská univerzita](https://www.nursing.columbia.edu/news/nearly-3-000-peer-reviewed-medical-papers-have-fake-citations-columbia-nursing-ai-assisted-audit-finds). U jednotlivých citací studie původ v AI nedokazuje.

[^23]: [The Register](https://www.theregister.com/2025/10/06/deloitte_ai_report_australia/), říjen 2025. Opravená verze přiznala použití AI. Podle ministerstva se závěry posudku nezměnily.

[^24]: [Advokátní deník](https://advokatnidenik.cz/2025/12/04/ai-halucinovala-o-rozsudcich-advokat-za-to-dostal-pokutu-od-ustavniho-soudu/), prosinec 2025.

[^25]: Test Phare firmy [Giskard](https://www.giskard.ai/knowledge/good-answers-are-not-necessarily-factual-answers-an-analysis-of-hallucination-in-leading-llms). Sebejistý tón snížil úspěšnost vyvracení až o 15 %, některé modely ale odolávaly.

[^26]: [NBC News](https://www.nbcnews.com/tech/tech-news/man-asked-chatgpt-cutting-salt-diet-was-hospitalized-hallucinations-rcna225055), srpen 2025, podle kazuistiky v Annals of Internal Medicine: Clinical Cases. Lékaři zkoušeli starší verzi ChatGPT 3.5.

[^27]: Podle [testu CEIAS](https://ceias.eu/chinese-llms-and-the-spillover-effects-of-political-alignment/) z roku 2026 přešel Kimi na oficiální čínské stanovisko zhruba u každé třetí odpovědi na politicky citlivá témata a DeepSeek u každé čtvrté. U kultury, historie nebo většiny technických témat odpovídaly modely normálně. K podobnému závěru došla i firma Aleph Alpha, která ovšem čínským modelům konkuruje ([The Decoder](https://the-decoder.com/chinese-ai-models-parrot-state-doctrine-or-refuse-to-answer-on-sensitive-topics/)).

[^28]: Únor 2025. Firma xAI to připsala svému zaměstnanci a pokyn po upozornění odstranila ([Fortune](https://fortune.com/2025/02/24/xai-chief-engineer-blames-former-openai-employee-grok-blocks-musk-trump-misinformation/)).

[^29]: Anglicky sycophancy. Studie [Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548) z roku 2023 ho našla u všech pěti zkoušených asistentů. Částečně za to mohou lidé, kteří při ladění občas dávali přednost přesvědčivému souhlasu před správnou odpovědí.

[^30]: [OpenAI](https://openai.com/index/sycophancy-in-gpt-4o/), duben 2025.
