---
date: 2026-12-13
extra:
  author: Ondřej Profant
  comments: true
  img: zamek-compliant.jpg
  layout: post
taxonomies:
  categories:
    - Bezpečnost
  tags:
    - bezpečnost
    - NÚKIB
    - veřejná správa
title: "Babiš, NÚKIB a kybernetická bezpečnost"
---

Ve čtvrtek 10. prosince zasáhl ministerstvo vnitra vážný kybernetický útok. V neděli Andrej Babiš prohlásil, že ředitel NÚKIB Lukáš Kintr je „úplně mimo mísu“. Najít viníka jinde je u premiéra oblíbený postup. Kyberbezpečnost ale tak jednoduchá není. Pojďme si o ní promluvit.

<!-- more -->

## Kybernetická bezpečnost

Kybernetická bezpečnost v posledním půlroce není snadná disciplína.

Útoky byly běžné již od vzniku internetu. Každý, kdo měl někdy nějaký server, ví, kolik botů se mu tam snaží dostat. V posledních desetiletích ale narostla odměna za úspěšný útok. Online služby využíváme ve velkém, probíhají přes ně enormní finanční transakce, jsou za nimi mnohé cenné informace… Prostě je to reálně šťavnaté sousto. Dřív to často byla frajeřina, dnes jsou ve všem peníze a moc.

V roce 2026 se opravdu masivně rozjelo využívání pokročilé AI v informatice. Vznikají nové nástroje a hlavně se odhaluje naprosto bezprecedentní množství chyb.[^1] Chyby byly vždy, ale bylo jich méně a v praxi bylo více času na opravu – například jedna významná chyba za půl roku. Tak jste si dali noční směnu a vyřešili, co bylo třeba. Dnes vám klidně mohou přistát dvě denně několik dní v týdnu.

## NÚKIB a veřejná správa

*Disclaimer: Čtyři roky jsem byl členem sněmovní komise pro kontrolu NÚKIB, později jsem jako náměstek vicepremiéra pro digitalizaci s NÚKIBem další roky úzce spolupracoval.*

NÚKIB byl zřízen za vlády Bohuslava Sobotky, v níž byl Andrej Babiš prvním místopředsedou.[^2] Pokud měl nějaké výhrady, měl nám je sdělit tehdy, resp. navrhnout úřad tak, aby byl rovnou zřízen lépe. Jak prosté, milý Watsone.

Tento úřad je samozřejmě součástí byrokratického aparátu státu. Velkou část jeho agendy tvoří nastavování a vymáhání pravidel. Na tom není nic špatného. Neslouží to jen státu: i soukromý sektor po celém světě běžně přebírá od amerického úřadu NIST, které kryptografické algoritmy jsou bezpečné a které již nikoliv.

Nicméně NÚKIB dělá i práci v terénu – například kyberbezpečnostní audity státních institucí. Problém však nastává jinde – nálezy z těchto auditů se neřeší. A těmi nálezy nemyslím sofistikované kombinace útoků a interních informací, ale dveře otevřené dokořán. A stejně snadná je i náprava – prostě ty dveře zavřete a zamkněte. Nevěříte? Viděl jsem nález, že jedna instituce měla defaultní heslo k informačnímu systému vystavenému do internetu. Řešení? Změňte si heslo. Stejný nález se o rok později opakoval v navazujícím auditu.

A Babišovy výtky? Oficiální varování možná mohlo přijít o několik hodin dřív, selhání celého úřadu to ale nedokazuje. A nové sídlo schválila už v roce 2016 vláda, v níž sám seděl. Pro úřad se zvláštními bezpečnostními nároky, který tu bude desítky let, je vlastní budova rozumné řešení.[^3]

## Management ve veřejné správě

Čili ano, selhává stát a celá veřejná správa. Velmi. A to dlouhodobě, napříč vládami, včetně těch Babišových. Hlavní slabinou státu je ale management – doména, kterou se Andrej Babiš tak rád chlubí. Kvalitní manažer je odpovědný za kvalitu lidí pod sebou a za odstraňování překážek, které jim brání v práci. A to se neděje. Všichni vědí, že odměňování odborníků ve veřejné správě je tristní. Stovky manažerů, které Andrej Babiš sám dosadil, mu to musely říkat.

Obecně je problém, že ve veřejné správě tolerujeme velmi neschopné lidi na manažerských pozicích. Opravdoví manažeři by řešili nastavení bezproblémové komunikace mezi složkami státu, ohodnocení svých podřízených a prioritizaci důležitých projektů.

Místo toho dostáváme pravý opak. Problémy se neřeší, zato se řeší čerpání evropských peněz. Čerpá se na projekty, které mnohdy připravuje soukromý sektor sám pro sebe, tedy přesně naopak, než je třeba. Extrémním příkladem, který jsem viděl, byl nákup nových firewallů. Nakoupil se velmi drahý HW, ale ten následně zůstal ve sklepě a nikam se nezapojil, protože by to vyžadovalo větší změny. Na celé situaci je nejsmutnější, že instituce jistě nepotřebovala nejdražší HW, ale hlavně provést změny – mnohé by šly i na stávajícím HW, anebo čistě na SW úrovni. Jenže to se tak snadno nepíše do projektu a vyžaduje to opravdovou práci, nikoliv jen podepsání objednávky.

## Závěr

- Andrej Babiš byl u zrodu NÚKIB a z více než devíti let existence úřadu byl zhruba pět let premiérem. Žádný jiný předseda vlády za něj nenesl odpovědnost déle.
- Problémy jsou skutečné a nebude to teď jednoduché.
- Přitom naprosto přesně známe mnoho kroků, kterými můžeme kybernetickou bezpečnost zvýšit, ale neděláme je.

  Zdaleka ne všechno, ale bez tohoto základu se neobejdeme:
  - Přestat spoléhat na to, že slabiny nikdo nenajde (tzv. security through obscurity).
  - Stavět bezpečnost do systémů už od návrhu (security by design): sítě na principu zero trust, kvalitně řízená přístupová práva (ACL) a centrální správa logů.
  - Vypořádat se s naprosto šílenou roztříštěností slabých dodavatelů.
    - Chybí jim technická excelence, v oboru patří k průměru až podprůměru.
    - Obchodně stavějí na tom, že od nich zákazník nemůže odejít (vendor lock-in), a na snaze urvat, co se dá. Přitom spousta IT firem opravdu sází na dlouhodobá partnerství a kvalitu.
    - Někdy je v tom i korupce. Vznikají projekty šité na míru dodavateli, které pak veřejná správa většinou nepotřebuje. Resp. potřebuje něco jiného mnohem více.
    - Veřejná správa je řídí velmi špatně. Přebírá třeba i nehotová řešení, zčásti z neprofesionality, zčásti kvůli korupci.
  - Určit, kdo za změny odpovídá, kdo je přebírá, když selže, a jaké to má důsledky.

  Ani tohle ale nepůjde samo. Ve veřejné správě často selhávají i běžné rozumné postupy, protože to nejsložitější je management a motivace lidí.
- Kybernetická bezpečnost je komplexní problém institucí. Nelze se tvářit, že stačí někoho zaúkolovat, něco koupit a dál nic neřešit. Je třeba zavádět procesní změny a neustále zlepšovat zabezpečení.

[^1]: Jde o zranitelnosti (CVE), ne o útoky. Do poloviny listopadu 2026 jich bylo zveřejněno přes 100 000, za celý rok 2025 asi 48 000. Zneužití je z letošních zatím známo jen asi u 1,4 % ([data VulnCheck podle The Register](https://www.theregister.com/security/2026/11/13/this-years-bug-count-just-passed-100k/5309882)). Incidenty jsou jiná řada: NÚKIB jich za 3. čtvrtletí 2026 evidoval 65, téměř o polovinu víc než ve 2. čtvrtletí ([čtvrtletní přehled NÚKIB](https://nukib.gov.cz/cs/infoservis/aktuality/2484-vydali-jsme-ctvrtletni-prehled-hrozeb-nukib-q3-2026/)). Za celý rok 2025 to bylo 203 po 268 v roce 2024.

[^2]: Vládní návrh zákona, který NÚKIB zřídil, schválila vláda 23. 11. 2016 a Sněmovna 12. 4. 2017. Babiš byl ve vládě jako první místopředseda a ministr financí do 24. 5. 2017. Úřad vznikl 1. 8. 2017, premiérem se Babiš stal 6. 12. 2017. Zdroje: [jednání vlády 23. 11. 2016](https://vlada.gov.cz/cz/media-centrum/tiskove-zpravy/vysledky-jednani-vlady-23--listopadu-2016-151050/) a [NBÚ: poslanci schválili novelu zákona](https://nbu.gov.cz/cs/aktualne/1185-poslanci-schvalili-novelu-zakona-o-kyberneticke-bezpecnosti/).

[^3]: Rozpočet NÚKIB byl 678 mil. Kč v roce 2025 a 880 mil. Kč v roce 2026, na rok 2027 vláda navrhuje 988 mil. Kč. Podle ředitele Kintra ale po odečtení investice do sídla zbude na běžný provoz asi o 9 % méně než letos. Zdroj: [Seznam Zprávy](https://www.seznamzpravy.cz/clanek/domaci-kauzy-kyberuradu-jsme-pridali-tvrdi-metnar-i-babis-realne-mu-rozpocet-klesne-322774).
