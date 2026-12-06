# Kapitola 1 — Předmět úpravy, pojmy, obecné požadavky na hodnocení bezpečnosti, deterministické hodnocení bezpečnosti, pravděpodobnostní hodnocení bezpečnosti, lhůty, využití a dokumentace pravděpodobnostního hodnocení (§ 1–12)

**Téma kapitoly:** Kapitola 1 tvoří metodické jádro vyhlášky č. 162/2017 Sb. Vedle vymezení předmětu (§ 1) a pojmů (§ 2) obsahuje obecné požadavky společné všem typům hodnocení bezpečnosti (§ 3), úpravu deterministického hodnocení bezpečnosti (§ 4) a ucelený režim pravděpodobnostního hodnocení bezpečnosti (v komentáři zkráceně „PSA“; vyhláška zkratku nepoužívá): jeho rozsah a úrovně (§ 5), tvorbu modelu (§ 6), povinné výpočty a výstupy (§ 7), analýzy nejistot a citlivosti, porovnání s kritérii přijatelnosti a nezávislé odborné hodnocení (§ 8), lhůty (§ 9), využití (§ 10 a 11) a obsah dokumentace (§ 12). Periodické hodnocení bezpečnosti (§ 13 až 21) je předmětem kapitoly 2, průběžné a zvláštní hodnocení bezpečnosti, přechodné ustanovení a účinnost (§ 22 až 27) kapitoly 3.

Vyhlášku vydal Státní úřad pro jadernou bezpečnost (dále „Úřad“) podle § 236 zákona č. 263/2016 Sb., atomový zákon (dále „AZ“), k provedení § 48 odst. 6 AZ; jde o prováděcí předpis ve smyslu čl. 79 odst. 3 Ústavy, který smí upravit jen to, k čemu jej zákon zmocňuje, a jen v mezích zákona (soud je podle čl. 95 odst. 1 Ústavy oprávněn posoudit jeho soulad se zákonem). AZ je citován podle místní konsolidace účinné od 1. 11. 2026, tedy ve znění zákona č. 83/2025 Sb., který mj. nově formuloval § 236 (ten dnes uvádí „§ 48 odst. 6 písm. a) až c)“) a nahradil přílohu č. 1 AZ. Samotné povinnosti provádět hodnocení bezpečnosti a jeho typy stanoví § 48 odst. 1 a 2 AZ a § 49 odst. 1 písm. d) až f) AZ; vyhláška je jen konkretizuje. Pravděpodobnostní hodnocení bezpečnosti se podle § 48 odst. 2 písm. b) AZ neprovádí u jaderného zařízení, které je experimentálním reaktorem, podkritickým reaktorem, skladem radioaktivního odpadu, skladem vyhořelého jaderného paliva nebo úložištěm radioaktivního odpadu, takže § 5 až 12 na tato zařízení nedopadají. Komentář vychází z konsolidace vyhlášky účinné od 1. 1. 2026, která zahrnuje novelu provedenou vyhláškou č. 575/2025 Sb. (účinnou dnem 1. ledna 2026); v této kapitole se novela dotkla § 2 písm. f) až h), § 5 odst. 2 písm. c), § 6 odst. 1 písm. f), g), i), k) a n), § 6 odst. 2 písm. a) a b), § 7 písm. c) a § 10 odst. 5 písm. b) a d). Původní znění vyhlášky nabylo účinnosti dnem 15. června 2017 (§ 27). Neprovádění hodnocení bezpečnosti podle § 48 AZ je přestupkem držitele povolení podle § 9 odst. 1 AZ (§ 177 odst. 1 písm. b) AZ, pokuta do 10 000 000 Kč podle § 177 odst. 4 písm. a) AZ); dodržování vyhlášky kontroluje Úřad (§ 200 AZ), který může uložit opatření k nápravě (§ 204 AZ).

### § 1 — Předmět úpravy

> **§ 1 — Předmět úpravy**
>
> Tato vyhláška zapracovává příslušné předpisy Euratomu1) a stanoví
>
> - a) pravidla provádění hodnocení bezpečnosti a jednotlivých typů hodnocení a lhůty, v nichž jsou prováděny,
>
> - b) způsob dokumentování hodnocení bezpečnosti a jednotlivých typů hodnocení a obsah dokumentace hodnocení bezpečnosti a jednotlivých typů hodnocení a
>
> - c) způsob využití hodnocení bezpečnosti.

**Výklad:**

#### Povaha ustanovení a vazba na zmocnění

§ 1 je úvodní ustanovení: samo povinnosti nezakládá, vymezuje však, co vyhláška upravuje, a slouží jako výkladové vodítko při posouzení, zda určitý požadavek do jejího předmětu (a tedy do mezí zmocnění) patří. Písmena a) až c) přebírají téměř doslova výčet § 48 odst. 6 AZ, podle něhož „Prováděcí právní předpis stanoví a) pravidla provádění hodnocení bezpečnosti a jednotlivých typů hodnocení a lhůty, v nichž jsou prováděny, b) způsob dokumentování hodnocení bezpečnosti a jednotlivých typů hodnocení a obsah dokumentace hodnocení bezpečnosti a jednotlivých typů hodnocení, c) způsob využití hodnocení bezpečnosti.“ Úvodní věta vyhlášky (i novely č. 575/2025 Sb.) cituje „§ 48 odst. 6“ bez písmen, kdežto § 236 AZ ve znění zákona č. 83/2025 Sb. uvádí „§ 48 odst. 6 písm. a) až c)“; obsahově jde o totéž zmocnění, které podle místní konsolidace AZ dosud platí. Vyhláška nemá rubriky „[K § … atomového zákona]“, přiřazení jednotlivých paragrafů k písmenům je proto výkladové (podle obsahu):

| § 1 / § 48 odst. 6 AZ | Ustanovení kapitoly 1 | Ustanovení dalších kapitol |
|---|---|---|
| písm. a) — pravidla provádění a lhůty | § 3, § 4 odst. 1 až 3, § 5 až 8, § 9 (lhůty) | § 13 až 20 (lhůty v § 15), § 22, § 23, § 24, § 26 |
| písm. b) — dokumentování a obsah dokumentace | § 4 odst. 4, § 11 odst. 4 věta druhá, § 12 | § 21, § 22 odst. 6, § 25 |
| písm. c) — způsob využití | § 10, § 11 (a též § 7 písm. h)) | § 22 odst. 7 |

#### Meze zmocnění

Jako prováděcí předpis podle čl. 79 odst. 3 Ústavy smí vyhláška jen konkretizovat pravidla, lhůty, dokumentaci a využití hodnocení, jež zákon zavádí. Nemůže vytvářet nové typy hodnocení nad rámec pěti typů v § 48 odst. 2 AZ, rozšiřovat povinnost PSA na zařízení vyloučená § 48 odst. 2 písm. b) AZ, zakládat nové skutkové podstaty přestupků ani měnit okruh povinných osob. Sankce za neprovádění hodnocení plyne ze zákona (§ 177 odst. 1 písm. b) AZ). Kdyby některé ustanovení vyhlášky překročilo zákonné meze, soud jím vázán není: podle čl. 95 odst. 1 Ústavy posoudí jeho soulad se zákonem a nesouladné ustanovení nepoužije.

#### Transpoziční údaj

Poznámka pod čarou č. 1 uvádí směrnici Rady 2009/71/Euratom ze dne 25. června 2009, kterou se stanoví rámec Společenství pro jadernou bezpečnost jaderných zařízení, směrnici Rady 2011/70/Euratom ze dne 19. července 2011, kterou se stanoví rámec Společenství pro odpovědné a bezpečné nakládání s vyhořelým palivem a radioaktivním odpadem, a směrnici Rady 2014/87/Euratom ze dne 8. července 2014, kterou se mění směrnice 2009/71/Euratom. Texty směrnic nejsou v místních podkladech k dispozici a vyhláška neuvádí, které jejich články jednotlivá ustanovení zapracovávají; eurokonformní výklad je proto nutné opřít o ověření v jejich textu.

#### Časová vrstva a předchozí úprava

Původní znění nabylo účinnosti dnem 15. června 2017 (§ 27); § 1 novela č. 575/2025 Sb. nezměnila. Vyhláška nemá vlastní zrušovací ustanovení. Předchozí prováděcí předpisy zrušil přímo § 238 AZ, mj. v bodě 11 „Vyhláška č. 106/1998 Sb., o zajištění jaderné bezpečnosti a radiační ochrany jaderných zařízení při jejich uvádění do provozu a při jejich provozu“ a v bodě 12 „Vyhláška č. 195/1999 Sb., o požadavcích na jaderná zařízení k zajištění jaderné bezpečnosti, radiační ochrany a havarijní připravenosti“. V místně dostupném znění těchto dvou vyhlášek se pojmy pravděpodobnostní ani deterministické hodnocení bezpečnosti nevyskytují; vyhláška č. 195/1999 Sb. v § 4 odst. 3 požadovala jen ověření kvality a vhodnosti výpočtových programů používaných k analýzám důležitým pro jadernou bezpečnost. Přímého předchůdce úpravy PSA proto z místních podkladů určit nelze.

#### F. Kazuistika

**1. Modelová situace.** Hypotetická vysoká škola provozuje dvě výzkumná jaderná zařízení s jaderným reaktorem: zařízení A, které k zachování bezpečnostních funkcí nevyžaduje nucené chlazení a má efektivní koeficient násobení větší než 0,98, a zařízení B, které nucené chlazení vyžaduje a jehož tepelný výkon je nižší než 2 MW. Při kontrole v roce 2026 inspektoři Úřadu konstatují, že pro žádné z obou zařízení neexistuje dokumentace PSA podle § 12. Provozovatel namítá, že vyhláška se na výzkumná zařízení „nevztahuje“ a že u zařízení B dříve PSA nebylo potřeba. Podklady: povolení k provozu, popis zařízení, protokol o kontrole.

**2. Právní otázka.** Dopadá povinnost provádět PSA podle § 5 až 12 vyhlášky na obě zařízení, nebo může vyhláška tuto povinnost rozšířit i tam, kde ji zákon nestanoví?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 1 — předmět vyhlášky, který je vázán na zmocnění § 48 odst. 6 AZ.
- *Související ustanovení téhož předpisu:* § 3 a 4 (dopadají na všechna jaderná zařízení), § 5 až 12 (PSA).
- *Související předpisy:* § 48 odst. 2 písm. b) AZ ve znění zákona č. 83/2025 Sb. (bod 92, účinný od 1. 7. 2025, nahradil slova „výzkumným jaderným zařízením s jaderným reaktorem o tepelném výkonu nižším než 2 MW“ slovy „experimentálním reaktorem, podkritickým reaktorem“); § 43 písm. c) body 1 a 2 AZ (výzkumný a experimentální reaktor); § 177 odst. 1 písm. b) AZ; čl. 79 odst. 3 Ústavy.

**4. Subsumpce.** Zařízení A je podle § 43 písm. c) bodu 2 AZ experimentálním reaktorem, pro který § 48 odst. 2 písm. b) AZ PSA nevyžaduje; vyhláška tuto výjimku překročit nemůže. Zařízení B je výzkumným reaktorem (§ 43 písm. c) bod 1 AZ); kritérium tepelného výkonu nižšího než 2 MW zákon od 1. 7. 2025 již nezná, takže výjimka se na B nevztahuje. Deterministické hodnocení (§ 4) a obecné požadavky (§ 3) dopadají na obě zařízení.

**5. Řešení.** U zařízení A zjištění neobstojí, pokud jde o PSA; kontrola se má zaměřit na § 3 a 4. U zařízení B je provozovatel povinen PSA zpracovat. Výkladovou otázkou zůstává, od kdy lze nesplnění vytýkat: přechodná ustanovení zákona č. 83/2025 Sb. (čl. II body 1 až 4) tuto situaci výslovně neřeší a vyhláška ani její novela přechodné ustanovení k PSA neobsahují; přiměřené je proto spíše uložit opatření k nápravě s lhůtou (§ 204 AZ) než okamžitě vést řízení o přestupku.

**6. Varianty.** (a) Zařízením je sklad vyhořelého jaderného paliva — PSA se neprovádí, deterministické hodnocení ano. (b) Hlavním účelem jaderného reaktoru je výroba elektrické energie — nejde o výzkumné jaderné zařízení (§ 43 písm. c) AZ) a PSA je nutné bez dalšího.

#### G. Protiargumenty a rizika

- *„Vyhláška se vztahuje na všechna jaderná zařízení stejně.“* Neutralizace: rozsah povinnosti PSA určuje zákon; § 1 i zmocnění v § 48 odst. 6 AZ vymezují jen pravidla provádění, nikoli okruh zařízení.
- *„Úvodní věta cituje § 48 odst. 6 bez písmen, zmocnění je neurčité.“* Neutralizace: § 236 AZ vymezuje zmocnění písmeny a) až c) a vyhláška jejich obsah v § 1 přebírá.
- *Slabé místo:* přiřazení jednotlivých paragrafů k písmenům § 48 odst. 6 AZ je výkladové; u ustanovení na pomezí pravidel provádění a využití (např. § 7 písm. h), § 8 odst. 4) je vhodné argumentovat oběma písmeny.

#### H. Praktický závěr

§ 1 vymezuje tři oblasti úpravy — pravidla a lhůty, dokumentaci a využití hodnocení bezpečnosti — a tím i meze, v nichž vyhláška provádí § 48 odst. 6 AZ.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je zařízení jaderným zařízením, pro něž § 48 odst. 2 AZ požaduje daný typ hodnocení (zejména PSA)?
- [ ] Do které ze tří oblastí (písm. a) až c)) sporný požadavek spadá?
- [ ] Nepřekračuje požadavek vyhlášky meze § 48 odst. 6 AZ (čl. 79 odst. 3 Ústavy)?
- [ ] Je aplikováno znění účinné k rozhodnému dni (původní znění od 15. 6. 2017, novela č. 575/2025 Sb. od 1. 1. 2026)?

**Typicky rozhodné podklady:** povolení podle § 9 odst. 1 AZ, technický popis zařízení (typ reaktoru, chlazení, koeficient násobení), dokumentace hodnocení bezpečnosti, protokol o kontrole.

### § 2 — Pojmy

> **§ 2 — Pojmy**
>
> Pro účely této vyhlášky se rozumí
>
> - a) analýzou nejistot hodnocení vlivu nejistot spojených s jednotlivými prvky logického modelu aktuálního stavu jaderného zařízení vytvořeného v rámci pravděpodobnostního hodnocení bezpečnosti (dále jen „model pravděpodobnostního hodnocení bezpečnosti“) na celkové výsledky pravděpodobnostního hodnocení bezpečnosti,
>
> - b) analýzou citlivosti analýza míry vlivu použitých předpokladů a zadaných vstupních údajů hodnocení určité skutečnosti na výsledky tohoto hodnocení,
>
> - c) generickým provozním údajem číselný údaj o spolehlivosti systémů, konstrukcí a komponent nezaložený na informacích o minulých stavech hodnoceného jaderného zařízení a použitelný pro určení spolehlivosti systémů, konstrukcí a komponent tohoto jaderného zařízení,
>
> - d) iniciační událostí událost vyžadující odezvu jaderného zařízení nebo jeho obsluhy pro převedení jaderného zařízení do bezpečného stavu, která by v případě selhání odezvy mohla vést k poškození jaderného paliva nebo úniku radioaktivní látky z jaderného zařízení,
>
> - e) scénářem posloupnost událostí zahrnující zejména náhodný výskyt iniciační události, odezvu jednotlivých systémů, konstrukcí a komponent zajišťujících bezpečnostní funkce a převedení jaderného zařízení do bezpečného nebo jiného stavu,
>
> - f) specifickým provozním údajem číselný údaj o spolehlivosti systémů, konstrukcí a komponent založený na informacích o minulých stavech hodnoceného jaderného zařízení,
>
> - g) velkým časným únikem únik 137Cs z jaderného zařízení o aktivitě větší než 2,0E+15 Bq do 10 hodin od vyhlášení radiační havárie,
>
> - h) velkým únikem únik 137Cs z jaderného zařízení o aktivitě větší než 2,0E+15 Bq.

**Výklad:**

#### Funkce a dosah definic

Definice platí jen „pro účely této vyhlášky“ a doplňují pojmy AZ (např. radiační havárie podle § 4 odst. 1 písm. d) AZ, jaderná bezpečnost podle § 4 odst. 2 písm. a) AZ, kritérium přijatelnosti podle § 43 písm. e) AZ). Většina z nich slouží úpravě PSA (§ 5 až 12); obecnější povahu má jen pojem analýzy citlivosti (písm. b)), který se vztahuje k „hodnocení určité skutečnosti“.

#### Analýza nejistot a model PSA (písm. a))

Definice zavádí legislativní zkratku „model pravděpodobnostního hodnocení bezpečnosti“, jímž je logický model **aktuálního stavu** jaderného zařízení. Z toho plyne, že model musí sledovat skutečný stav zařízení a jeho vnitřních předpisů (srov. § 9 odst. 1 a § 17 písm. f) bod 3). Analýza nejistot hodnotí vliv nejistot jednotlivých prvků modelu na celkové výsledky; § 8 odst. 1 písm. a) ji konkretizuje pro statistické nejistoty údajů.

#### Analýza citlivosti (písm. b))

Jde o analýzu míry vlivu předpokladů a vstupních údajů na výsledek. Užívá ji § 8 odst. 1 písm. b) a odst. 2 a § 12 písm. r).

#### Generický a specifický provozní údaj (písm. c) a f))

Rozlišovacím znakem je, zda číselný údaj o spolehlivosti systémů, konstrukcí a komponent vychází z informací o minulých stavech **hodnoceného** jaderného zařízení (specifický), nebo nikoli (generický). Výkladovou otázkou je souhra s § 9 odst. 1 písm. d) a odst. 3 písm. a), které hovoří o „specifických provozních údajích z jaderného zařízení nebo jaderného zařízení podobného typu“: údaj z jiného zařízení podobného typu by podle písm. f) specifickým být neměl. Rozumný výklad vede k závěru, že údaje ze zařízení podobného typu jsou použitelné, v dokumentaci (§ 12 písm. h)) je však třeba výslovně uvést jejich původ a zdůvodnit přenositelnost.

#### Iniciační událost a scénář (písm. d) a e))

Iniciační událostí je událost vyžadující odezvu jaderného zařízení nebo jeho obsluhy k převedení do bezpečného stavu, jejíž neúspěšná odezva by mohla vést k poškození jaderného paliva nebo k úniku radioaktivní látky. Pojem je širší než „postulovaná iniciační událost“ podle § 2 písm. i) vyhlášky č. 329/2017 Sb., o požadavcích na projekt jaderného zařízení, která je vázána na projektová východiska; PSA pracuje i s událostmi, které projekt nepostuluje, s výjimkou prakticky vyloučených (§ 6 odst. 1 písm. d)). Pojem bezpečného stavu vyhláška nedefinuje; systematicky lze vyjít z § 2 písm. c) vyhlášky č. 329/2017 Sb. (dlouhodobě zajištěné plnění základních bezpečnostních funkcí). Scénář je posloupnost událostí od náhodného výskytu iniciační události přes odezvu systémů, konstrukcí a komponent po převedení do bezpečného „nebo jiného“ stavu — tj. i do stavu poškození; výčet je demonstrativní („zejména“).

#### Velký časný únik a velký únik (písm. g) a h))

Oba pojmy jsou vymezeny absolutním prahem aktivity 137Cs uniklého z jaderného zařízení větší než 2,0E+15 Bq (tj. 2,0 × 10^15 Bq); velký časný únik navíc časovou podmínkou „do 10 hodin od vyhlášení radiační havárie“. Každý velký časný únik je tedy současně velkým únikem. Rozhodným okamžikem je vyhlášení radiační havárie, nikoli vznik iniciační události — model musí obsahovat předpoklad o okamžiku vyhlášení. Novela č. 575/2025 Sb. v písm. g) zrušila slova „více než 1 % počátečního množství“, nahradila slova „v jaderném“ slovy „z jaderného“ a vložila slova „o aktivitě větší než 2,0E+15 Bq“; relativní práh vázaný na počáteční množství 137Cs tak nahradil práh absolutní. Písm. h) novela doplnila (a v písm. f) nahradila „a“ čárkou). Systematickou souvislost mají pojmy s bezpečnostním cílem podle § 4 odst. 1 písm. c) vyhlášky č. 329/2017 Sb. (prakticky vyloučit „časnou radiační havárii“ a „velkou radiační havárii“); vyhláška je však výslovně nepropojuje a číselné cílové frekvence nestanoví.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický držitel povolení k provozu jaderné elektrárny s tlakovodním reaktorem aktualizuje v roce 2026 PSA 2. úrovně. Analýza vymezuje tři kategorie úniku (hypotetické hodnoty): K1 — únik 137Cs 1,5E+15 Bq s počátkem 8 hodin po vyhlášení radiační havárie; K2 — 3,0E+15 Bq s počátkem 14 hodin po vyhlášení; K3 — 2,5E+15 Bq s počátkem 6 hodin po vyhlášení. Zpracovatel zařadil K3 jen do frekvence velkého časného úniku a do frekvence velkého úniku ji nezapočetl; K1 považuje za „časný“ únik, protože nastává do 10 hodin. Podklady: zpráva PSA 2. úrovně, definice kategorií úniku.

**2. Právní otázka.** Jak se kategorie úniku zařadí podle § 2 písm. g) a h) pro výpočet frekvencí podle § 7 písm. c)?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 2 písm. g) a h) ve znění novely č. 575/2025 Sb.
- *Související ustanovení téhož předpisu:* § 7 písm. c) (frekvence velkého časného úniku a velkého úniku), § 12 písm. o) a p) (kategorie úniku a jejich charakteristika).
- *Související předpisy:* § 4 odst. 1 písm. d) AZ (radiační havárie).

**4. Subsumpce.** K1 nepřesahuje práh 2,0E+15 Bq, není tedy velkým únikem ani velkým časným únikem, bez ohledu na čas. K2 práh přesahuje, nastává však po 10 hodinách: je velkým únikem, nikoli velkým časným únikem. K3 splňuje obě podmínky písm. g), a protože písm. h) obsahuje jen prahovou podmínku, splňuje i definici velkého úniku.

**5. Řešení.** Frekvence velkého úniku musí zahrnovat K2 i K3; frekvence velkého časného úniku jen K3. Zařazení K1 mezi „časné“ úniky je chybné. Zpracovatel opraví výpočet a v dokumentaci (§ 12 písm. o) a p)) uvede, jak určil okamžik vyhlášení radiační havárie v modelu.

**6. Varianty.** (a) Zpráva používá dřívější relativní práh (1 % počátečního množství 137Cs) — po 1. 1. 2026 neodpovídá znění vyhlášky. (b) Kategorie obsahuje významný únik jiných radionuklidů, avšak 137Cs pod prahem — podle definic nejde o velký ani velký časný únik; dopad jiných radionuklidů se promítne do popisu kategorie podle § 12 písm. p).

#### G. Protiargumenty a rizika

- *„Velký časný únik a velký únik jsou vzájemně se vylučující kategorie.“* Neutralizace: písm. h) obsahuje jen prahovou podmínku; časná kategorie je její podmnožinou.
- *„Čas se počítá od iniciační události.“* Neutralizace: text váže lhůtu 10 hodin na vyhlášení radiační havárie.
- *Slabé místo:* okamžik vyhlášení radiační havárie je v modelu předpokladem, nikoli fyzikálním výstupem; jeho volba může výsledek zásadně ovlivnit a měla by být podrobena analýze citlivosti (§ 8 odst. 1 písm. b) bod 1).

#### H. Praktický závěr

§ 2 stanoví pojmový aparát PSA; zásadní praktický význam mají absolutní prahy pro velký časný únik a velký únik zavedené novelou č. 575/2025 Sb.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Odpovídá model „aktuálnímu stavu“ zařízení (písm. a))?
- [ ] Je u údajů o spolehlivosti doložen jejich původ (hodnocené zařízení / zařízení podobného typu / generický zdroj)?
- [ ] Jsou kategorie úniku zařazeny podle prahu 2,0E+15 Bq 137Cs a lhůty 10 hodin od vyhlášení radiační havárie?
- [ ] Je velký časný únik započten i do frekvence velkého úniku?

**Typicky rozhodné podklady:** zpráva PSA 2. úrovně, tabulka kategorií úniku s aktivitami 137Cs a časy, databáze údajů o spolehlivosti s uvedením zdrojů.

### § 3 — Obecné požadavky na hodnocení bezpečnosti

> **§ 3 — Obecné požadavky na hodnocení bezpečnosti**
>
> (1) Hodnocení bezpečnosti musí být prováděno podle aktuálních a praktickou aplikací prověřených metodik v souladu se stávající úrovní vědy a techniky a správnou praxí.
>
> (2) Hodnocení bezpečnosti musí zohlednit změny způsobilé ovlivnit jadernou bezpečnost, radiační ochranu, technickou bezpečnost, monitorování radiační situace, zvládání radiační mimořádné události a zabezpečení, ke kterým dojde v průběhu životního cyklu jaderného zařízení.
>
> (3) Hodnocení bezpečnosti musí zohlednit nové poznatky z provozních zkušeností a informace o rizicích a následcích využívání jaderné energie relevantní z hlediska jaderné bezpečnosti, které by mohly významně ovlivnit hodnocení bezpečnosti.
>
> (4) Při postupu podle odstavců 2 a 3 musí být uplatněn odstupňovaný přístup podle vlivu zohledňovaných skutečností na jadernou bezpečnost, radiační ochranu, technickou bezpečnost, monitorování radiační situace, zvládání radiační mimořádné události a zabezpečení.

**Výklad:**

#### Dosah ustanovení

§ 3 platí pro hodnocení bezpečnosti jako celek, tedy pro všech pět typů podle § 48 odst. 2 AZ (deterministické, pravděpodobnostní, periodické, průběžné i zvláštní hodnocení). Provádí § 48 odst. 6 písm. a) AZ (pravidla provádění) a navazuje na požadavek § 48 odst. 1 AZ, aby hodnocení bylo prováděno „pravidelně, systematicky, komplexně a ověřitelným způsobem“. Výčet chráněných zájmů v odst. 2 až 4 (jaderná bezpečnost, radiační ochrana, technická bezpečnost, monitorování radiační situace, zvládání radiační mimořádné události a zabezpečení) odpovídá § 48 odst. 1 AZ.

#### Metodiky (odst. 1)

Metodika musí být současně **aktuální** a **praktickou aplikací prověřená** a musí odpovídat stávající úrovni vědy a techniky a správné praxi. Obě vlastnosti jsou kumulativní: zastaralá, byť dlouho užívaná metodika nevyhoví, stejně jako metodika nová, která praktickou aplikací dosud prověřena nebyla. Formulace navazuje na základní povinnost podle § 5 odst. 2 písm. a) AZ respektovat „stávající úroveň vědy a techniky a správné praxe“. Pro PSA ji konkretizuje § 9 odst. 3 písm. b) (aktuálně dostupné analytické metody a nástroje odpovídající správné praxi); pro hodnocení bezpečnosti projektu obdobně § 25 odst. 2 vyhlášky č. 329/2017 Sb. (ověřené metody odpovídající aktuálně dosažené úrovni vědy a techniky). Na metodiky podle § 3 odst. 1 výslovně odkazuje § 21 odst. 3 písm. c) bod 1 ve znění novely č. 575/2025 Sb. (dokumentace periodického hodnocení).

#### Zohlednění změn (odst. 2)

Hodnocení musí zohlednit změny „způsobilé ovlivnit“ chráněné zájmy, k nimž dojde v průběhu životního cyklu jaderného zařízení (§ 4 odst. 3 písm. m) AZ). Text nevyžaduje, aby šlo o změnu ve smyslu § 43 písm. g) AZ; postačí jakákoli změna (technická, organizační, změna okolí) s potenciálním vlivem. Konkrétní lhůty pro promítnutí změn do PSA stanoví § 9 odst. 1.

#### Nové poznatky (odst. 3)

Odst. 3 konkretizuje povinnost podle § 5 odst. 5 písm. a) AZ zhodnotit úroveň bezpečnosti při získání nových významných informací o rizicích a následcích a systém zpětné vazby podle § 5 odst. 7 AZ. Filtrem je kritérium poznatků, „které by mohly významně ovlivnit hodnocení bezpečnosti“; poznatky zjevně bez takového potenciálu není nutné do hodnocení promítat, jejich vyřazení je však vhodné dokumentovat.

#### Odstupňovaný přístup (odst. 4)

Odstupňovaný přístup (§ 5 odst. 8 AZ) se podle textu uplatní při postupu podle odst. 2 a 3, nikoli při volbě metodiky podle odst. 1. Neumožňuje změnu nebo poznatek pominout, ale určuje hloubku a podrobnost jejich zpracování podle vlivu na chráněné zájmy.

#### Důsledky porušení

Nedostatky metodiky nebo opomenutí změn a poznatků mohou založit opatření k nápravě (§ 204 AZ). Výkladovou otázkou je, zda kvalitativně vadné hodnocení naplňuje skutkovou podstatu „neprovádí hodnocení bezpečnosti podle § 48“ (§ 177 odst. 1 písm. b) AZ); spíše jen tehdy, je-li vada natolik podstatná, že hodnocení nesplňuje znaky požadované § 48 odst. 1 AZ.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický provozovatel jaderné elektrárny používá pro deterministické analýzy termohydrauliky výpočetní program ve verzi, kterou 20 let neaktualizoval; argumentuje tím, že je „praxí prověřený“. Současně do hodnocení nepromítl zprávu výrobce o nově zjištěném způsobu selhání čerpadel téhož typu na zahraničním zařízení, protože podle něj „nejde o událost na vlastním zařízení“. Inspektoři Úřadu při kontrole (§ 200 AZ) obě skutečnosti zjistí. Podklady: validační dokumentace programu, přehled verzí, informace výrobce, záznamy systému zpětné vazby.

**2. Právní otázka.** Vyhovuje dlouhodobě používaná, ale neaktualizovaná metodika § 3 odst. 1 a musí být nový poznatek z cizího zařízení zohledněn podle § 3 odst. 3?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 3 odst. 1, 3 a 4.
- *Související ustanovení téhož předpisu:* § 4 (deterministické hodnocení), § 9 odst. 3 písm. b), § 22 (průběžné hodnocení), § 24 odst. 1 (zvláštní hodnocení při radiační mimořádné události na zařízení podobného typu).
- *Související předpisy:* § 5 odst. 2 písm. a), odst. 5 písm. a), odst. 7 a 8 AZ; § 48 odst. 1 AZ; § 204 AZ.

**4. Subsumpce.** Znak „praktickou aplikací prověřená“ je splněn, znak „aktuální … v souladu se stávající úrovní vědy a techniky“ nikoli, pokud provozovatel neprokáže, že starší verze stále odpovídá současnému stavu poznání (např. srovnávacími výpočty). Poznatek o novém způsobu selhání komponenty stejného typu je poznatkem z provozních zkušeností, který „by mohl významně ovlivnit“ hodnocení; odst. 3 nerozlišuje vlastní a cizí zkušenost.

**5. Řešení.** Provozovatel musí doložit aktuálnost metodiky, nebo ji nahradit; nový poznatek musí v rozsahu odpovídajícím odstupňovanému přístupu (odst. 4) posoudit a promítnout do deterministického hodnocení i do PSA (spolehlivostní údaje). Úřad může uložit opatření k nápravě (§ 204 AZ). Pokud nejde o radiační mimořádnou událost, nenastává povinnost zvláštního hodnocení podle § 24 odst. 1, obecná povinnost podle § 3 odst. 3 však trvá.

**6. Varianty.** (a) Provozovatel přejde na novou verzi programu bez validace na reálných datech — nevyhoví znaku „prověřená praktickou aplikací“. (b) Poznatek se týká čerpadla jiné konstrukce bez relevantní podobnosti — lze jej s dokumentovaným zdůvodněním vyřadit jako nevýznamný.

#### G. Protiargumenty a rizika

- *„Prověřená metodika nemusí být nejnovější.“* Neutralizace: odst. 1 vyžaduje obě vlastnosti současně; dlouhodobé užívání není důkazem aktuálnosti.
- *„Odstupňovaný přístup dovoluje poznatek pominout.“* Neutralizace: odst. 4 se vztahuje k hloubce zpracování, nikoli k samotné povinnosti poznatek posoudit.
- *Slabé místo:* pojmy „stávající úroveň vědy a techniky“ a „správná praxe“ nejsou ve vyhlášce definovány; jejich obsah se prokazuje odbornými podklady a technickou dokumentací, takže spor bývá převážně skutkový.

#### H. Praktický závěr

§ 3 stanoví obecný standard kvality každého hodnocení bezpečnosti: aktuální a prověřená metodika, zohlednění změn a nových poznatků, odstupňovaný přístup.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je použitá metodika aktuální i prověřená praktickou aplikací (kumulativně)?
- [ ] Byly identifikovány a zohledněny změny během životního cyklu zařízení?
- [ ] Byly posouzeny nové poznatky z provozních zkušeností (vlastních i cizích)?
- [ ] Je doloženo, jak byl uplatněn odstupňovaný přístup a proč byly některé poznatky vyřazeny?

**Typicky rozhodné podklady:** validační a verifikační dokumentace výpočetních nástrojů, přehled změn zařízení, záznamy systému zpětné vazby, interní metodiky hodnocení.

### § 4 — Deterministické hodnocení bezpečnosti

> **§ 4 — Deterministické hodnocení bezpečnosti**
>
> (1) Deterministickým hodnocením bezpečnosti musí být prokazována přijatelnost důsledků odezvy jaderného zařízení a jeho systémů, konstrukcí a komponent a pracovníků na iniciační události z hlediska jaderné bezpečnosti, radiační ochrany, technické bezpečnosti a zvládání radiační mimořádné události.
>
> (2) Deterministickým hodnocením bezpečnosti musí být posouzena
>
> - a) schopnost jaderného zařízení zajistit plnění principů bezpečného využívání jaderné energie,
>
> - b) odolnost, spolehlivost a účinnost bezpečnostních systémů a dalších systémů, konstrukcí a komponent s vlivem na jadernou bezpečnost v podmínkách, pro které jsou určeny, a
>
> - c) schopnost pracovníků zajistit plnění základních bezpečnostních funkcí jaderného zařízení.
>
> (3) Deterministické hodnocení bezpečnosti musí hodnotit plnění požadavků vyhlášky o požadavcích na projekt jaderného zařízení.
>
> (4) Výsledky deterministického hodnocení bezpečnosti musí být uvedeny v zadávací bezpečnostní zprávě, předběžné bezpečnostní zprávě, provozní bezpečnostní zprávě pro první fyzikální spouštění jaderného zařízení s jaderným reaktorem, provozní bezpečnostní zprávě a bezpečnostní zprávě k vyřazování z provozu jaderného zařízení.

**Výklad:**

#### Vazba na zákon a dosah

Deterministické hodnocení je typem hodnocení podle § 48 odst. 2 písm. a) AZ a na rozdíl od PSA se vyžaduje u **každého** jaderného zařízení. Odst. 1 až 3 provádějí § 48 odst. 6 písm. a) AZ (pravidla provádění), odst. 4 písm. b) (dokumentování). Lhůty pro deterministické hodnocení § 4 samostatně nestanoví; jeho aktuálnost se prověřuje v periodickém hodnocení (§ 13 odst. 2 písm. e), § 17 písm. e)) a platnost deterministických analýz posuzuje zvláštní hodnocení při podezření na snížení úrovně bezpečnosti (§ 24 odst. 2 písm. b)).

#### Předmět průkazu (odst. 1)

Deterministickým hodnocením se prokazuje **přijatelnost důsledků odezvy** jaderného zařízení, jeho systémů, konstrukcí a komponent a pracovníků na iniciační události (§ 2 písm. d)). Měřítkem jsou kritéria přijatelnosti (§ 43 písm. e) AZ). Hlediska jsou čtyři — jaderná bezpečnost, radiační ochrana, technická bezpečnost a zvládání radiační mimořádné události; monitorování radiační situace a zabezpečení odst. 1 na rozdíl od § 3 neuvádí. Odezva „pracovníků“ znamená, že deterministické analýzy musí počítat i se zásahy obsluhy, nikoli jen s automatickou odezvou.

#### Posuzované okruhy (odst. 2)

- *Písm. a)* — schopnost zařízení plnit principy bezpečného využívání jaderné energie podle § 45 AZ: ochranu do hloubky (§ 45 odst. 1 AZ) a u zařízení s reaktorem povinnosti podle § 45 odst. 2 písm. a) až e) AZ (odstavení reaktoru a udržení v podkritickém stavu, zabránění nekontrolovanému rozvoji štěpné řetězové reakce, vyloučení kritičnosti mimo reaktor, odvod tepla, stínění a zabránění úniku), u zařízení bez reaktoru podle § 45 odst. 3 AZ.
- *Písm. b)* — odolnost, spolehlivost a účinnost bezpečnostních systémů a dalších systémů, konstrukcí a komponent s vlivem na jadernou bezpečnost „v podmínkách, pro které jsou určeny“. Pojem bezpečnostního systému vymezuje § 2 písm. m) vyhlášky č. 329/2017 Sb.
- *Písm. c)* — schopnost pracovníků zajistit plnění základních bezpečnostních funkcí; ty vymezuje § 2 písm. b) vyhlášky č. 329/2017 Sb. jako bezpečnostní funkce zajišťující plnění principů podle § 45 odst. 2 a 3 AZ.

#### Vazba na požadavky na projekt (odst. 3)

Deterministické hodnocení musí hodnotit plnění požadavků „vyhlášky o požadavcích na projekt jaderného zařízení“, tj. vyhlášky č. 329/2017 Sb. (odkaz je formulován názvem, nikoli číslem). Ta v části čtvrté upravuje „hodnocení bezpečnosti projektu“: podle § 24 odst. 2 se provádí na základě zkoušek nebo, není-li to možné, deterministickými výpočtovými metodami; podle § 24 odst. 4 přednostně konzervativním přístupem, pro rozšířené projektové podmínky podle § 24 odst. 5 realistickým přístupem; § 28 odst. 2 písm. e) vyžaduje zohlednit výsledky PSA 1. a 2. úrovně. Vyhláška č. 329/2017 Sb. je v místních podkladech dostupná ve znění k 1. 11. 2017; zda byla později novelizována, je třeba ověřit.

#### Bezpečnostní zprávy (odst. 4)

Výsledky musí být uvedeny v pěti druzích bezpečnostních zpráv. S přílohou č. 1 AZ (ve znění zákona č. 83/2025 Sb.) se kryjí: zadávací bezpečnostní zpráva (bod 1 písm. a) bod 2 — umístění), předběžná bezpečnostní zpráva (písm. b) bod 4 — výstavba), provozní bezpečnostní zpráva (písm. d) bod 4 — provoz) a bezpečnostní zpráva k vyřazování z provozu jaderného zařízení (písm. e) bod 3). Označení „provozní bezpečnostní zpráva pro první fyzikální spouštění jaderného zařízení s jaderným reaktorem“ dnešní příloha č. 1 AZ nepoužívá — pro uvádění do provozu (písm. c) bod 4) uvádí jen „provozní bezpečnostní zpráva“; fyzikální spouštění je přitom podle § 4 odst. 4 písm. c) AZ etapou uvádění do provozu. Totéž označení užívá nadpis přílohy č. 4 vyhlášky č. 329/2017 Sb. v místním znění. Soulad označení s dnešní přílohou č. 1 AZ je **místem k ověření**.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický provozovatel skladu vyhořelého jaderného paliva v obalových souborech (jaderné zařízení bez jaderného reaktoru) aktualizuje deterministické hodnocení po změně manipulačního postupu. Analýza řeší jen radiologické důsledky pádu obalového souboru při manipulaci; odvod zbytkového tepla při zablokování větracích otvorů nehodnotí a zásahy obsluhy (obnovení průchodnosti) neuvažuje. Výsledky provozovatel uvádí jen v interní technické zprávě, nikoli v provozní bezpečnostní zprávě, s odůvodněním, že sklad „nepodléhá PSA“. Podklady: deterministická analýza, provozní bezpečnostní zpráva, popis změny.

**2. Právní otázka.** Je deterministické hodnocení skladu úplné z hlediska § 4 odst. 1 a 2 a musí být jeho výsledky uvedeny v provozní bezpečnostní zprávě?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 4 odst. 1, 2 a 4.
- *Související ustanovení téhož předpisu:* § 2 písm. d) (iniciační událost), § 3 odst. 2, § 23 odst. 1 (zvláštní hodnocení před změnou).
- *Související předpisy:* § 48 odst. 2 písm. a) a b) AZ; § 45 odst. 3 písm. a) až c) AZ; příloha č. 1 AZ bod 1 písm. d) bod 4.

**4. Subsumpce.** Výjimka z PSA podle § 48 odst. 2 písm. b) AZ se na deterministické hodnocení nevztahuje. Zablokování větracích otvorů je událostí vyžadující odezvu obsluhy, jejíž selhání by mohlo vést k poškození jaderného paliva — jde o iniciační událost. Posouzení schopnosti zajistit odvod vytvářeného tepla (§ 45 odst. 3 písm. b) AZ) spadá pod odst. 2 písm. a), odezva pracovníků pod odst. 1 a odst. 2 písm. c). Provozní bezpečnostní zpráva je výslovně uvedena v odst. 4.

**5. Řešení.** Hodnocení je neúplné; provozovatel je musí doplnit o tepelné scénáře a zásahy obsluhy a výsledky uvést v provozní bezpečnostní zprávě (aktualizace dokumentace). Úřad může uložit opatření k nápravě (§ 204 AZ).

**6. Varianty.** (a) Jaderná elektrárna ve výstavbě — výsledky se uvádějí v předběžné bezpečnostní zprávě a deterministické hodnocení musí podle odst. 3 hodnotit plnění vyhlášky č. 329/2017 Sb. (b) Zařízení ve vyřazování z provozu — výsledky patří do bezpečnostní zprávy k vyřazování z provozu jaderného zařízení.

#### G. Protiargumenty a rizika

- *„Bez PSA není ani deterministické hodnocení.“* Neutralizace: § 48 odst. 2 písm. a) AZ výjimku nezná; výjimka v písm. b) je omezena na PSA.
- *„Odezva obsluhy se v deterministických analýzách neuvažuje.“* Neutralizace: odst. 1 výslovně zahrnuje odezvu pracovníků a odst. 2 písm. c) jejich schopnost zajistit základní bezpečnostní funkce.
- *Slabé místo:* označení „provozní bezpečnostní zpráva pro první fyzikální spouštění“ nemá v dnešní příloze č. 1 AZ přesný protějšek; u zařízení s reaktorem v etapě uvádění do provozu je vhodné uvést výsledky v provozní bezpečnostní zprávě předkládané k této etapě a terminologický rozdíl výslovně vypořádat.

#### H. Praktický závěr

§ 4 vyžaduje u každého jaderného zařízení průkaz přijatelnosti důsledků odezvy na iniciační události, posouzení principů bezpečného využívání jaderné energie, bezpečnostních systémů a schopnosti pracovníků a promítnutí výsledků do bezpečnostních zpráv.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Pokrývá hodnocení všechny relevantní iniciační události včetně odezvy pracovníků?
- [ ] Jsou posouzeny principy podle § 45 AZ odpovídající typu zařízení (s reaktorem / bez reaktoru)?
- [ ] Hodnotí deterministické hodnocení plnění požadavků vyhlášky č. 329/2017 Sb.?
- [ ] Jsou výsledky uvedeny v bezpečnostní zprávě příslušné etapě životního cyklu?

**Typicky rozhodné podklady:** deterministické analýzy a jejich vstupní předpoklady, kritéria přijatelnosti, bezpečnostní zprávy, dokumentace změny.

**Pravděpodobnostní hodnocení bezpečnosti**

### § 5

> **§ 5**
>
> (1) Pravděpodobnostní hodnocení bezpečnosti musí zahrnovat
>
> - a) 1. úroveň pravděpodobnostního hodnocení bezpečnosti, v jejímž rámci musí být prováděna analýza projektu jaderného zařízení a jeho provozu, včetně předcházejících fází životního cyklu, tak, aby byl odhalen sled událostí, které mohou vést k poškození jaderného paliva nebo systému, konstrukce nebo komponenty obsahující jiné radioaktivní látky vyskytující se v tomto zařízení a stanovena frekvence výskytu za rok, s níž může dojít k takovému poškození v důsledku sledu těchto událostí, a
>
> - b) 2. úroveň pravděpodobnostního hodnocení bezpečnosti, v jejímž rámci musí být prováděna analýza chronologického rozvoje následků poškození jaderného paliva a jiných systémů, konstrukcí nebo komponent s obsahem radioaktivních látek vyskytujících se v jaderném zařízení, odhalených v rámci 1. úrovně pravděpodobnostního hodnocení bezpečnosti, včetně kvantitativního hodnocení fenoménů z toho vyplývajících; v rámci 2. úrovně pravděpodobnostního hodnocení bezpečnosti musí být odhaleny způsoby, jimiž se uniklé radioaktivní látky mohou šířit do životního prostředí.
>
> (2) Pravděpodobnostní hodnocení bezpečnosti musí zohlednit
>
> - a) radioaktivní látky vyskytující se v jaderném zařízení,
>
> - b) provozní režimy jaderného zařízení, včetně odstávek, a
>
> - c) vnitřní a vnější iniciační události, včetně iniciačních událostí způsobených vlastnostmi území k umístění.
>
> (3) V rámci pravděpodobnostního hodnocení bezpečnosti musí být vytvořen model pravděpodobnostního hodnocení bezpečnosti, který musí být založen na realistickém modelování průběhu rozvoje vnitřních a vnějších iniciačních událostí.

**Výklad:**

#### Systematika a dosah

Skupinový nadpis „Pravděpodobnostní hodnocení bezpečnosti“ uvozuje § 5 až 8 (pravidla provádění); § 9 má vlastní nadpis o lhůtách, § 10 a 11 spadají pod skupinový nadpis „Využití pravděpodobnostního hodnocení bezpečnosti“ a § 12 upravuje dokumentaci. § 5 provádí § 48 odst. 6 písm. a) AZ. PSA je povinné jen u jaderných zařízení, která nejsou experimentálním reaktorem, podkritickým reaktorem, skladem radioaktivního odpadu, skladem vyhořelého jaderného paliva nebo úložištěm radioaktivního odpadu (§ 48 odst. 2 písm. b) AZ). Příloha č. 1 AZ je řadí do dokumentace pro povolovanou činnost s týmiž výjimkami: „předběžné pravděpodobnostní hodnocení bezpečnosti“ pro výstavbu (bod 1 písm. b) bod 10) a „pravděpodobnostní hodnocení bezpečnosti“ pro uvádění do provozu (písm. c) bod 11) a provoz (písm. d) bod 13). Podle téže přílohy nepatří mezi dokumentaci, kterou schvaluje Úřad. Pro projekt jaderného zařízení s jaderným reaktorem vyžaduje § 25 odst. 3 vyhlášky č. 329/2017 Sb. „jedinečné pravděpodobnostní hodnocení bezpečnosti 1. a 2. úrovně“ podle této vyhlášky.

#### Dvě úrovně PSA (odst. 1)

- *1. úroveň (písm. a))* — analýza projektu a provozu, „včetně předcházejících fází životního cyklu“, s cílem odhalit sledy událostí vedoucí k poškození jaderného paliva **nebo** systému, konstrukce nebo komponenty obsahující jiné radioaktivní látky a stanovit roční frekvenci takového poškození. Předmětem tedy není jen aktivní zóna, ale i palivo mimo ni a jiné zdroje radioaktivních látek (srov. § 7 písm. b)).
- *2. úroveň (písm. b))* — analýza chronologického rozvoje následků poškození odhalených v 1. úrovni, kvantitativní hodnocení z toho vyplývajících fenoménů a odhalení způsobů, jimiž se uniklé radioaktivní látky mohou šířit do životního prostředí. Výstupem jsou kategorie úniku a frekvence velkého časného úniku a velkého úniku (§ 7 písm. c), § 12 písm. o) a p)).

Vyhláška požaduje jen tyto dvě úrovně; hodnocení dávek a následků mimo zařízení jako samostatnou úroveň PSA nepředepisuje.

#### Povinný rozsah (odst. 2)

PSA musí zohlednit (a) všechny radioaktivní látky v zařízení, (b) všechny provozní režimy „včetně odstávek“ a (c) vnitřní i vnější iniciační události, „včetně iniciačních událostí způsobených vlastnostmi území k umístění“. Písm. c) změnila novela č. 575/2025 Sb.: zrušila slova „plošně působících vnitřních a vnějších“ a doplnila slova „způsobených vlastnostmi území k umístění“. Akcent se tak přesunul od plošně působících událostí k událostem vyvolaným vlastnostmi území, které se posuzují podle § 47 odst. 1 AZ a vyhlášky č. 378/2016 Sb., o umístění jaderného zařízení. Do rozsahu PSA proto patří i události vyvolané vlastnostmi území, které projekt neuvažuje jako projektové, nejsou-li prakticky vyloučeny (§ 6 odst. 1 písm. d)).

#### Realistický model (odst. 3)

Model PSA (legislativní zkratka podle § 2 písm. a)) musí být založen na **realistickém** modelování průběhu vnitřních a vnějších iniciačních událostí. Tím se PSA metodicky liší od hodnocení bezpečnosti projektu, v němž se přednostně uplatňuje konzervativní přístup (§ 24 odst. 4 vyhlášky č. 329/2017 Sb.) a realistický přístup se výslovně předepisuje jen pro rozšířené projektové podmínky (§ 24 odst. 5 téže vyhlášky). Systematicky konzervativní předpoklady v PSA mohou zkreslit pořadí přispěvatelů k riziku, a tím i využití podle § 10 a 11; jsou-li výjimečně použity, je třeba je zdůvodnit a podrobit analýze citlivosti (§ 8 odst. 1 písm. b) bod 1).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický držitel povolení k provozu dvoublokové jaderné elektrárny předloží Úřadu v rámci souhrnného PSA (§ 9 odst. 2) model, který pokrývá jen výkonový provoz reaktoru a vnitřní iniciační události. Bazén skladování vyhořelého paliva, odstávky s otevřeným reaktorem a vnější události (hypoteticky extrémní vítr a zaplavení areálu z místního toku, které hodnocení území uvádí jako vlastnosti území) nejsou zahrnuty s odůvodněním, že jejich příspěvek „je malý“. Podklady: zpráva PSA, hodnocení území, popis provozních režimů.

**2. Právní otázka.** Splňuje PSA omezené na výkonový provoz a vnitřní události požadavky § 5 odst. 1 a 2?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 5 odst. 1 písm. a), odst. 2 písm. a) až c) ve znění novely č. 575/2025 Sb.
- *Související ustanovení téhož předpisu:* § 6 odst. 1 písm. c) a d), § 7 písm. b), § 12 písm. u).
- *Související předpisy:* § 48 odst. 2 písm. b) AZ; § 47 odst. 1 AZ; § 204 AZ.

**4. Subsumpce.** Bazén skladování obsahuje jaderné palivo a radioaktivní látky — spadá pod odst. 1 písm. a) a odst. 2 písm. a). Odstávky jsou výslovně uvedeny v odst. 2 písm. b). Extrémní vítr a zaplavení jsou vnějšími iniciačními událostmi způsobenými vlastnostmi území (odst. 2 písm. c)). Argument „malého příspěvku“ může mít význam až při vyloučení konkrétních událostí jako prakticky vyloučených podle § 6 odst. 1 písm. d), a to s dokumentovaným zdůvodněním; plošné vynechání celých oblastí rozsahu odst. 2 nepřipouští.

**5. Řešení.** PSA není úplné. Držitel povolení musí rozšířit model o bazén skladování, odstávkové stavy a vnější události včetně událostí vyvolaných vlastnostmi území, a to v 1. i 2. úrovni (§ 12 písm. u)). Úřad může uložit opatření k nápravě (§ 204 AZ); při nesplnění přichází v úvahu přestupek podle § 177 odst. 1 písm. b) AZ.

**6. Varianty.** (a) Vnější událost je pro dané území s dokumentovaným zdůvodněním prakticky vyloučena — její vynechání je přípustné. (b) Zařízením je úložiště radioaktivního odpadu — PSA se podle § 48 odst. 2 písm. b) AZ neprovádí vůbec.

#### G. Protiargumenty a rizika

- *„Příspěvek odstávek a vnějších událostí je zanedbatelný.“* Neutralizace: tvrzení lze prokázat jen jejich analýzou; vyhláška požaduje zohlednění, nikoli předběžný odhad.
- *„Vnější události byly hodnoceny v projektu deterministicky.“* Neutralizace: deterministické a pravděpodobnostní hodnocení jsou podle § 48 odst. 2 AZ samostatné typy; jedno nenahrazuje druhé.
- *Slabé místo:* vyhláška nestanoví, jak podrobně musí být jednotlivé oblasti modelovány; rozsah se odvíjí od odstupňovaného přístupu (§ 3 odst. 4) a od správné praxe, což dává prostor pro skutkový spor.

#### H. Praktický závěr

§ 5 vymezuje PSA jako dvouúrovňové realistické hodnocení, které musí pokrýt všechny radioaktivní látky, všechny provozní režimy včetně odstávek a vnitřní i vnější iniciační události včetně událostí vyvolaných vlastnostmi území.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jde o jaderné zařízení, u něhož § 48 odst. 2 písm. b) AZ PSA vyžaduje?
- [ ] Obsahuje PSA 1. i 2. úroveň?
- [ ] Jsou zahrnuty všechny radioaktivní látky, provozní režimy (včetně odstávek) a vnitřní i vnější iniciační události?
- [ ] Je model realistický a jsou případné konzervativní předpoklady zdůvodněny?

**Typicky rozhodné podklady:** zpráva PSA 1. a 2. úrovně, seznam provozních režimů a dílčích provozních stavů, hodnocení území k umístění, inventář radioaktivních látek v zařízení.

### § 6

> **§ 6**
>
> (1) Při vytváření modelu pravděpodobnostního hodnocení bezpečnosti musí být
>
> - a) využívány údaje projektu jaderného zařízení o skutečnostech majících vliv na jadernou bezpečnost, radiační ochranu a zvládání radiační mimořádné události,
>
> - b) zdůvodněno stanovení doby, pro kterou se modeluje odezva jaderného zařízení na vnitřní a vnější iniciační události,
>
> - c) provozní režimy jaderného zařízení rozděleny do dílčích provozních stavů podle skutečností souvisejících se stavem jaderného zařízení, které mohou vést ke stejné odezvě jaderného zařízení na iniciační události,
>
> - d) pro dílčí provozní stavy určeny iniciační události, které nejsou prakticky vyloučeny,
>
> - e) vytvořeny skupiny iniciačních událostí podle písmene d) a stanoveny frekvence jejich výskytu za rok,
>
> - f) stanovena
>
> - 1. kritéria přijatelnosti pro nedosažení poškození jaderného paliva nebo nedosažení kategorie úniku radioaktivních látek analyzované v pravděpodobnostním hodnocení bezpečnosti 2. úrovně a
>
> - 2. minimální kritéria pro úspěch nápravných akcí k zabránění poškození jaderného paliva nebo k zabránění úniku radioaktivních látek každé kategorie úniku, a to na základě kritérií přijatelnosti uvedených v bodě 1,
>
> - g) použita kauzální analytická metoda pro vyhodnocení průběhu procesu a jeho událostí vedoucích k možnému poškození jaderného paliva nebo k možnému úniku radioaktivních látek analyzované kategorie využívající kritéria přijatelnosti a minimální kritéria pro úspěch nápravných akcí podle písmene f),
>
> - h) sestrojeny stromy událostí pro jednotlivé skupiny iniciačních událostí formou grafického logického modelu na základě výsledků použití kauzální analytické metody,
>
> - i) vyřešena zacyklení v modelu pravděpodobnostního hodnocení bezpečnosti tak, aby byly zohledněny funkční závislosti mezi systémy, konstrukcemi nebo komponentami,
>
> - j) použita deduktivní metoda založená na pravděpodobnostním přístupu, která zpětně analyzuje rozvoj nežádoucí události nebo poruchy systému, pro nalezení všech řetězců příčin, které mohou vést k této události, využívající kritéria přijatelnosti podle písmene f),
>
> - k) sestrojeny stromy poruch pro každý systém, konstrukci nebo komponentu využívanou při odezvě na iniciační událost formou grafického logického modelu na základě výsledků použití deduktivní metody,
>
> - l) provedena komplexní analýza lidského faktoru tak, aby byly zahrnuty možné chyby pracovníků vykonávajících činnosti související s využíváním jaderné energie, činnosti v rámci expozičních situací a činnosti při zvládání radiační mimořádné události; v této analýze musí být zohledněny faktory způsobilé ovlivnit činnost pracovníků ve všech dílčích provozních stavech jaderného zařízení, a to včetně závislostí mezi lidskými chybami,
>
> - m) provedena komplexní analýza poruch ze společné příčiny a
>
> - n) provedena analýza radiačních mimořádných událostí vedoucích k analyzovaným kategoriím úniku radioaktivních látek z jaderného zařízení.
>
> (2) V modelu pravděpodobnostního hodnocení bezpečnosti musí být dále zohledněny
>
> - a) všechny funkční závislosti mezi systémy, konstrukcemi nebo komponentami,
>
> - b) všechny fyzikální závislosti vyplývající z umístění systémů, konstrukcí nebo komponent a
>
> - c) vzájemné závislosti mezi různými jadernými zařízeními umístěnými ve stejném území k umístění jaderného zařízení.

**Výklad:**

#### Povaha ustanovení

§ 6 provádí § 48 odst. 6 písm. a) AZ a předepisuje postup tvorby modelu PSA v logické posloupnosti, kterou písmena odst. 1 kopírují; jednotlivé kroky musí být dokumentovány podle § 12. Výčet je kumulativní — vynechání kteréhokoli kroku činí model neúplným.

#### Vstupy a struktura modelu (odst. 1 písm. a) až e))

- *Písm. a)* — vstupem jsou údaje projektu jaderného zařízení (§ 4 odst. 3 písm. n) AZ: dokumentovaný návrh včetně postupů a návodů) o skutečnostech s vlivem na jadernou bezpečnost, radiační ochranu a zvládání radiační mimořádné události.
- *Písm. b)* — doba, po kterou se modeluje odezva na iniciační událost, musí být **zdůvodněna**; vyhláška ji číselně nestanoví.
- *Písm. c)* — provozní režimy se člení do dílčích provozních stavů podle skutečností, které mohou vést ke stejné odezvě zařízení na iniciační události (seznam a proces stanovení: § 12 písm. d)).
- *Písm. d)* — pro dílčí provozní stavy se určí iniciační události, „které nejsou prakticky vyloučeny“. Pojem prakticky vyloučené skutečnosti vyhláška nedefinuje; vymezuje jej § 2 písm. a) vyhlášky č. 329/2017 Sb. (podmínka, stav nebo událost fyzikálně nemožná nebo s vysokým stupněm věrohodnosti velmi nepravděpodobná) pro účely té vyhlášky. Jeho převzetí je výkladovou otázkou; systematicky se nabízí, vyloučení však musí být doloženo.
- *Písm. e)* — iniciační události se seskupí a pro skupiny se stanoví roční frekvence výskytu (§ 12 písm. e)).

#### Kritéria a logický model (písm. f) až k))

- *Písm. f)* ve znění novely č. 575/2025 Sb. (písmeno nahrazeno celé) vyžaduje stanovit (1) kritéria přijatelnosti pro nedosažení poškození jaderného paliva nebo nedosažení kategorie úniku analyzované ve 2. úrovni a (2) minimální kritéria pro úspěch nápravných akcí k zabránění poškození paliva nebo úniku každé kategorie, odvozená z kritérií podle bodu 1.
- *Písm. g)* — kauzální analytická metoda pro vyhodnocení průběhu procesu; novela nahradila slova „možné radiační mimořádné události“ slovy „možnému poškození jaderného paliva nebo k možnému úniku radioaktivních látek analyzované kategorie“ a doplnila využití minimálních kritérií pro úspěch nápravných akcí.
- *Písm. h)* — na jejím základě se sestrojí stromy událostí pro skupiny iniciačních událostí jako grafický logický model (popis: § 12 písm. f)).
- *Písm. i)* — zacyklení v modelu musí být „vyřešena“ tak, aby byly zohledněny funkční závislosti; novela nahradila dřívější „odhalena a odstraněna“, čímž zdůraznila, že cílem není prosté odstranění smyčky, ale zachování závislostí (popis: § 12 písm. j)).
- *Písm. j) a k)* — deduktivní metoda zpětně analyzující rozvoj nežádoucí události k nalezení všech řetězců příčin a stromy poruch pro každý systém, konstrukci nebo komponentu využívanou při odezvě; novela v písm. k) nahradila slova „každé zařízení využívané“ (popis: § 12 písm. l)).

#### Lidský faktor, poruchy ze společné příčiny, radiační mimořádné události (písm. l) až n))

Analýza lidského faktoru musí být komplexní: zahrnuje chyby pracovníků při činnostech souvisejících s využíváním jaderné energie, při činnostech v rámci expozičních situací i při zvládání radiační mimořádné události, a to ve všech dílčích provozních stavech včetně závislostí mezi lidskými chybami. Komplexní analýza poruch ze společné příčiny (písm. m)) a analýza radiačních mimořádných událostí vedoucích k „analyzovaným kategoriím“ úniku (písm. n), slova vložena novelou) uzavírají výčet.

#### Závislosti (odst. 2)

Model musí zohlednit (a) všechny funkční závislosti mezi systémy, konstrukcemi nebo komponentami, (b) všechny fyzikální závislosti vyplývající z jejich umístění (prostorové vlivy, např. společné místnosti) a (c) vzájemné závislosti mezi různými jadernými zařízeními ve stejném území k umístění. Novela č. 575/2025 Sb. v písm. a) zrušila slova „a závislosti vyplývající z jejich umístění“ a v písm. b) nahradila dřívější text o „vzájemných“ závislostech „skutečností ovlivňujících jadernou bezpečnost“, „které mohou nastat následkem selhání jaderného zařízení“; prostorové závislosti tak mají samostatné písmeno. Písm. c) koresponduje s § 26 odst. 2 písm. b) a d) vyhlášky č. 21/2017 Sb. (zvládání havarijních podmínek na všech jaderných zařízeních na stejném území a vzájemná podpora).

#### F. Kazuistika

**1. Modelová situace.** Na hypotetickém území k umístění jsou dva bloky jaderné elektrárny a sklad vyhořelého paliva. PSA bloku 1 modeluje blok izolovaně: společnou rezervní dieselgenerátorovou stanici pro oba bloky předpokládá jako vždy dostupnou pro blok 1 a společnou kabelovou chodbu, jejíž zaplavení by vyřadilo napájení obou bloků, nemodeluje. Zacyklení mezi systémem chladicí vody a jeho vlastním napájením zpracovatel „odstranil“ vypuštěním závislosti. Analýza lidského faktoru pokrývá jen výkonový provoz. Podklady: model PSA, výkresy dispozičního řešení, schémata napájení.

**2. Právní otázka.** Splňuje model požadavky § 6 odst. 1 písm. i) a l) a odst. 2 písm. a) až c)?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 6 odst. 1 písm. i) a l), odst. 2 ve znění novely č. 575/2025 Sb.
- *Související ustanovení téhož předpisu:* § 2 písm. a), § 5 odst. 3, § 12 písm. g), j) a k).
- *Související předpisy:* § 26 odst. 2 písm. b) a d) vyhlášky č. 21/2017 Sb.; § 204 AZ.

**4. Subsumpce.** Dostupnost společné dieselgenerátorové stanice závisí na stavu druhého bloku — jde o závislost mezi jadernými zařízeními na stejném území (odst. 2 písm. c)) a zároveň o funkční závislost (písm. a)). Kabelová chodba je fyzikální závislostí z umístění (písm. b)). Vypuštění závislosti při řešení zacyklení odporuje písm. i), které vyžaduje zacyklení vyřešit „tak, aby byly zohledněny funkční závislosti“. Analýza lidského faktoru omezená na výkonový provoz nesplňuje požadavek „ve všech dílčích provozních stavech“ (písm. l)).

**5. Řešení.** Model musí být doplněn o sdílené systémy a jejich stav na druhém bloku, o prostorové závislosti (zaplavení kabelové chodby) a o analýzu lidského faktoru pro všechny dílčí provozní stavy; zacyklení je třeba vyřešit metodou zachovávající závislost a popsat podle § 12 písm. j). Předpoklad trvalé dostupnosti sdíleného zdroje je nutné uvést mezi hlavními předpoklady a omezeními modelu (§ 12 písm. k)) a podrobit analýze citlivosti.

**6. Varianty.** (a) Sklad vyhořelého paliva na stejném území sám PSA nemá (§ 48 odst. 2 písm. b) AZ), avšak jeho vliv na bloky (např. sdílené systémy) se v PSA bloků zohlednit musí podle odst. 2 písm. c). (b) Bloky žádné systémy nesdílejí a jsou prostorově odděleny — zohlednění podle písm. c) se omezí na doložení nezávislosti.

#### G. Protiargumenty a rizika

- *„PSA se zpracovává pro každý blok samostatně, druhý blok není předmětem.“* Neutralizace: odst. 2 písm. c) výslovně vyžaduje zohlednit závislosti mezi jadernými zařízeními na stejném území.
- *„Odstranění zacyklení je standardní technický krok.“* Neutralizace: po novele č. 575/2025 Sb. text požaduje zacyklení „vyřešit“ se zohledněním funkčních závislostí; pouhé vypuštění závislosti nestačí.
- *Slabé místo:* vyhláška neurčuje konkrétní metody (kauzální, deduktivní, analýza lidského faktoru); jejich volba se posuzuje podle § 3 odst. 1 a správné praxe, což zvyšuje význam dokumentace metodiky (§ 12 písm. b)).

#### H. Praktický závěr

§ 6 předepisuje kroky tvorby modelu PSA od vstupních údajů přes stromy událostí a poruch po analýzy lidského faktoru, poruch ze společné příčiny a závislostí včetně závislostí mezi zařízeními na stejném území.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Je zdůvodněna doba modelování odezvy a stanoveny dílčí provozní stavy?
- [ ] Jsou stanovena kritéria přijatelnosti a minimální kritéria úspěchu nápravných akcí (písm. f) ve znění novely)?
- [ ] Jsou zacyklení vyřešena se zachováním funkčních závislostí?
- [ ] Pokrývá analýza lidského faktoru všechny dílčí provozní stavy a závislosti mezi chybami?
- [ ] Jsou zohledněny funkční, fyzikální a mezizařízení závislosti (odst. 2)?

**Typicky rozhodné podklady:** model PSA (stromy událostí a poruch), seznam dílčích provozních stavů a skupin iniciačních událostí, analýza lidského faktoru, analýza poruch ze společné příčiny, dispoziční a elektrická schémata.

### § 7

> **§ 7**
>
> Na základě modelu pravděpodobnostního hodnocení bezpečnosti musí být
>
> - a) proveden výpočet frekvence poškození jaderného paliva v aktivní zóně jaderného reaktoru (dále jen „aktivní zóna“) za rok zahrnující
>
> - 1. celkovou frekvenci výskytu,
>
> - 2. frekvenci výskytu pro jednotlivé dílčí provozní stavy a
>
> - 3. frekvenci výskytu pro jednotlivé skupiny iniciačních událostí,
>
> - b) proveden výpočet frekvence výskytu poškození jaderného paliva v aktivní zóně a mimo aktivní zónu za rok zahrnující
>
> - 1. celkovou frekvenci výskytu,
>
> - 2. frekvenci výskytu pro jednotlivé dílčí provozní stavy a
>
> - 3. frekvenci výskytu pro jednotlivé skupiny iniciačních událostí,
>
> - c) proveden výpočet frekvence výskytu velkého časného úniku a velkého úniku radioaktivních látek za rok zahrnující
>
> - 1. celkovou frekvenci výskytu,
>
> - 2. frekvenci výskytu pro jednotlivé dílčí provozní stavy a
>
> - 3. frekvenci výskytu pro jednotlivé skupiny iniciačních událostí,
>
> - d) stanovena přesnost výpočtu modelu pravděpodobnostního hodnocení bezpečnosti tak, aby bylo dosaženo realistických výsledků,
>
> - e) identifikovány hlavní scénáře vedoucí k poškození jaderného paliva nebo úniku radioaktivní látky z jaderného zařízení pro 1. a 2. úroveň pravděpodobnostního hodnocení bezpečnosti,
>
> - f) pro 1. a 2. úroveň pravděpodobnostního hodnocení bezpečnosti identifikovány nejmenší množiny událostí,
>
> - 1. jejichž společný výskyt ve scénáři vede k poškození jaderného paliva nebo k úniku radioaktivní látky z jaderného zařízení a
>
> - 2. které nejvýznamněji přispívají k celkovému riziku představovanému jaderným zařízením,
>
> - g) provedeno hodnocení důležitosti pro celkové výsledky pravděpodobnostního hodnocení bezpečnosti, a to u jednotlivých
>
> - 1. systémů, konstrukcí a komponent,
>
> - 2. chyb způsobených lidským faktorem a
>
> - 3. poruch ze společné příčiny a
>
> - h) při provozu jaderného zařízení prováděno monitorování úrovně rizika představovaného jaderným zařízením.

**Výklad:**

#### Povaha ustanovení

§ 7 stanoví povinné výstupy, které musí být z modelu PSA získány; provádí § 48 odst. 6 písm. a) AZ, písm. h) (monitorování rizika při provozu) má současně povahu způsobu využití podle písm. c). Výsledky se popisují v dokumentaci podle § 12 písm. q).

#### Frekvence (písm. a) až c))

Vyhláška požaduje tři skupiny ročních frekvencí, každou ve třech řezech — celkovou frekvenci, frekvenci pro jednotlivé dílčí provozní stavy a pro jednotlivé skupiny iniciačních událostí:

- *písm. a)* — frekvence poškození jaderného paliva v aktivní zóně jaderného reaktoru (zavedena legislativní zkratka „aktivní zóna“);
- *písm. b)* — frekvence poškození jaderného paliva v aktivní zóně **a mimo ni** (zejména palivo v bazénu skladování nebo při manipulaci);
- *písm. c)* — frekvence velkého časného úniku a velkého úniku radioaktivních látek (§ 2 písm. g) a h)); slova „úniku a velkého“ vložila novela č. 575/2025 Sb., takže do 31. 12. 2025 se vyžadovala jen frekvence velkého časného úniku.

Vyhláška číselné cílové hodnoty těchto frekvencí nestanoví; jejich porovnání s „pravděpodobnostními kritérii přijatelnosti“ upravuje § 8 odst. 2. Odkud tato kritéria pocházejí a jaké mají hodnoty, z místních podkladů určit nelze — musí být uvedena a zdůvodněna v dokumentaci (§ 12 písm. b) a k)).

#### Přesnost, scénáře, minimální množiny, důležitost (písm. d) až g))

- *Písm. d)* — přesnost výpočtu (např. prahy pro zanedbání málo významných kombinací) musí být stanovena tak, aby výsledky byly realistické (srov. § 5 odst. 3).
- *Písm. e)* — identifikace hlavních scénářů (§ 2 písm. e)) pro 1. i 2. úroveň.
- *Písm. f)* — identifikace nejmenších množin událostí, jejichž společný výskyt ve scénáři vede k poškození paliva nebo úniku (bod 1) **a** které nejvýznamněji přispívají k celkovému riziku (bod 2); body jsou spojeny kumulativně, jde tedy o dominantní minimální kombinace.
- *Písm. g)* — hodnocení důležitosti pro celkové výsledky u jednotlivých systémů, konstrukcí a komponent, chyb způsobených lidským faktorem a poruch ze společné příčiny. Výsledky jsou vstupem pro využití podle § 11 odst. 2 až 4.

#### Monitorování rizika (písm. h))

„Při provozu“ musí být monitorována úroveň rizika představovaného zařízením. Jde o trvající povinnost, nikoli jednorázový výstup: model musí být udržován tak, aby umožnil sledovat aktuální konfiguraci (vyřazení systémů z provozu, údržba, zkoušky). Navazuje na využití PSA při posuzování přípustných dob vyřazení a četností zkoušek (§ 8 odst. 4) a při změnách limitů a podmínek (§ 10 odst. 6 písm. b)). Způsob monitorování vyhláška nepředepisuje.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický držitel povolení k provozu jaderné elektrárny dokončil souhrnné PSA (§ 9 odst. 2) v říjnu 2025. Výsledky obsahují frekvenci poškození paliva v aktivní zóně a mimo ni a frekvenci velkého časného úniku podle tehdejšího relativního prahu, nikoli však frekvenci velkého úniku. V březnu 2026 Úřad v rámci kontroly požaduje doplnění frekvence velkého úniku. Držitel namítá, že PSA bylo provedeno podle tehdy platného znění a další souhrnné hodnocení ho čeká až za pět let. Podklady: zpráva PSA, datum dokončení, plán aktualizací.

**2. Právní otázka.** Od kdy a v jaké lhůtě musí PSA obsahovat frekvenci velkého úniku a frekvenci velkého časného úniku podle nového absolutního prahu?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 7 písm. c) ve znění novely č. 575/2025 Sb.
- *Související ustanovení téhož předpisu:* § 2 písm. g) a h), § 9 odst. 1 a 2, § 3 odst. 1.
- *Související předpisy:* vyhláška č. 575/2025 Sb., čl. II (účinnost 1. ledna 2026; přechodné ustanovení novela neobsahuje); § 204 AZ.

**4. Subsumpce.** Povinnost provést výpočet podle § 7 písm. c) v novém znění platí od 1. 1. 2026. Novela nestanoví přechodnou lhůtu ani povinnost okamžitého přepracování dříve provedeného PSA. Změna právního předpisu není „změnou při využívání jaderné energie“ podle § 9 odst. 1, která by spouštěla dvanáctiměsíční lhůtu; souhrnné PSA podle § 9 odst. 2 musí být provedeno nejméně jednou za 5 let provozu.

**5. Řešení.** Jde o **výkladovou otázku**. Text vede spíše k závěru, že dříve dokončené PSA není nezákonné; nové požadavky musí splnit každé PSA (nebo jeho část) provedené po 1. 1. 2026, nejpozději příští souhrnné PSA. Současně však § 7 písm. h) a § 10 odst. 1 a 4 vyžadují průběžně využívat PSA k hodnocení celkového rizika; je-li výstup podle nového § 7 písm. c) potřebný pro takové využití (např. při posuzování změny), musí jej držitel doplnit dříve. Úřad může doplnění požadovat opatřením k nápravě (§ 204 AZ), je-li zjištěn konkrétní nedostatek nebo riziko.

**6. Varianty.** (a) Po 1. 1. 2026 provede držitel změnu zařízení s vlivem podle § 9 odst. 1 — dotčené části PSA musí již odpovídat novému znění včetně frekvence velkého úniku. (b) Držitel podává žádost o povolení, k níž je PSA součástí dokumentace (příloha č. 1 AZ) — předkládané PSA by mělo odpovídat znění účinnému v době předložení.

#### G. Protiargumenty a rizika

- *„PSA provedené před novelou je bez dalšího vyhovující až do příštího souhrnného hodnocení.“* Neutralizace: povinnosti využití (§ 10, § 11) a monitorování rizika (§ 7 písm. h)) jsou průběžné a mohou si doplnění vynutit dříve.
- *„Úřad může požadovat okamžité přepracování.“* Neutralizace: bez přechodného ustanovení a bez změny podle § 9 odst. 1 nelze z vyhlášky dovodit okamžitou lhůtu; postup podle § 204 AZ vyžaduje zjištěný nedostatek nebo riziko a přiměřenou lhůtu.
- *Slabé místo:* absence číselných pravděpodobnostních kritérií přijatelnosti ve vyhlášce ztěžuje hodnocení, zda výsledky jsou „přijatelné“.

#### H. Praktický závěr

§ 7 určuje, které frekvence a analýzy musí PSA poskytnout (poškození paliva v aktivní zóně a mimo ni, velký časný únik a od 1. 1. 2026 i velký únik, dominantní scénáře a minimální množiny, míry důležitosti) a zavádí monitorování rizika při provozu.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Jsou vypočteny všechny tři skupiny frekvencí ve všech třech řezech?
- [ ] Odpovídají frekvence úniků definicím § 2 písm. g) a h) ve znění novely?
- [ ] Jsou identifikovány hlavní scénáře, dominantní minimální množiny a míry důležitosti?
- [ ] Je zavedeno monitorování úrovně rizika při provozu?

**Typicky rozhodné podklady:** výsledková část PSA, tabulky frekvencí po dílčích provozních stavech a skupinách iniciačních událostí, výstupy analýzy důležitosti, dokumentace nástroje pro monitorování rizika.

### § 8

> **§ 8**
>
> (1) V modelu pravděpodobnostního hodnocení bezpečnosti musí být provedena
>
> - a) analýza statistických nejistot souvisejících s údaji použitými v modelu pravděpodobnostního hodnocení bezpečnosti a potřebnými ke stanovení spolehlivosti systémů, konstrukcí a komponent a pravděpodobností nebo ročních frekvencí výskytu chyb pracovníků a
>
> - b) analýza citlivosti veličin, které vykazují vysokou míru nejistoty, mohou mít významný vliv na výsledky pravděpodobnostního hodnocení bezpečnosti a jsou spojeny s
>
> - 1. výchozími předpoklady použitými při vytváření modelu pravděpodobnostního hodnocení bezpečnosti,
>
> - 2. údaji použitými v modelu pravděpodobnostního hodnocení bezpečnosti potřebnými ke stanovení spolehlivosti systémů, konstrukcí a komponent pro plnění jejich předepsané funkce a
>
> - 3. údaji použitými v modelu pravděpodobnostního hodnocení bezpečnosti potřebnými ke stanovení pravděpodobností nebo ročních frekvencí výskytu chyb pracovníků.
>
> (2) Výsledky pravděpodobnostního hodnocení bezpečnosti musí být porovnány s pravděpodobnostními kritérii přijatelnosti k ověření, zda je s nimi jaderná bezpečnost v souladu. Při porovnávání výsledků pravděpodobnostního hodnocení bezpečnosti s pravděpodobnostními kritérii přijatelnosti musí být zohledněny výsledky provedených analýz citlivosti a analýz nejistot.
>
> (3) Pravděpodobnostní hodnocení bezpečnosti musí být následně po jeho provedení podrobeno nezávislému odbornému hodnocení tak, aby byly odhaleny jeho případné nedostatky.
>
> (4) Všechny prvky, které mají vliv na prováděné pravděpodobnostní hodnocení bezpečnosti, musí být zohledněny v rámci tohoto pravděpodobnostního hodnocení bezpečnosti, je-li použito pro posouzení
>
> - a) četnosti provádění zkoušek systémů, konstrukcí a komponent,
>
> - b) přípustných dob vyřazení systémů, konstrukcí a komponent z provozu, nebo
>
> - c) změn veličin podle písmene a) nebo b).

**Výklad:**

#### Povaha ustanovení

§ 8 upravuje zajištění věrohodnosti výsledků PSA: analýzy nejistot a citlivosti (odst. 1), porovnání s kritérii přijatelnosti (odst. 2), nezávislé odborné hodnocení (odst. 3) a požadavek úplnosti při specifických aplikacích (odst. 4). Provádí § 48 odst. 6 písm. a) AZ; odst. 4 se dotýká i způsobu využití (písm. c)). Ustanovení nebylo novelou č. 575/2025 Sb. dotčeno.

#### Analýza nejistot a citlivosti (odst. 1)

- *Písm. a)* — analýza **statistických** nejistot údajů potřebných ke stanovení spolehlivosti systémů, konstrukcí a komponent a pravděpodobností nebo ročních frekvencí chyb pracovníků. Definice v § 2 písm. a) je širší (vliv nejistot všech prvků modelu na celkové výsledky); § 12 písm. s) vyžaduje dokumentovat „výsledky analýz nejistot“ bez omezení. Nejistoty, které nejsou statistické (předpoklady, modelová zjednodušení), se podle textu řeší především analýzou citlivosti.
- *Písm. b)* — analýza citlivosti veličin, které současně vykazují vysokou míru nejistoty, mohou mít významný vliv na výsledky a jsou spojeny s výchozími předpoklady (bod 1), spolehlivostními údaji (bod 2) nebo údaji o chybách pracovníků (bod 3). Výběr citlivostních případů je třeba zdůvodnit.

#### Porovnání s kritérii přijatelnosti (odst. 2)

Výsledky se porovnávají s „pravděpodobnostními kritérii přijatelnosti“ k ověření, zda je s nimi jaderná bezpečnost v souladu, a to se zohledněním výsledků analýz citlivosti a nejistot. Porovnání bodového odhadu bez ohledu na rozptyl výsledků tedy nestačí. Vyhláška kritéria číselně nestanoví ani neurčuje, která statistická charakteristika výsledku se porovnává; obecný pojem kritéria přijatelnosti obsahuje § 43 písm. e) AZ. Kritéria, jejich původ a způsob porovnání proto musí být uvedeny v dokumentaci (§ 12 písm. b), k), q) až s)) — jde o **výkladovou otázku** s významnými praktickými důsledky.

#### Nezávislé odborné hodnocení (odst. 3)

PSA musí být „následně po jeho provedení“ podrobeno nezávislému odbornému hodnocení s cílem odhalit nedostatky. Ustanovení konkretizuje povinnost držitele povolení podle § 49 odst. 1 písm. f) AZ zajistit ověření hodnocení bezpečnosti osobami, které se na něm přímo nepodílely. Vyhláška neurčuje, zda hodnotitel musí být externí; minimem je personální oddělenost od zpracovatelů. Výsledek nezávislého hodnocení a vypořádání jeho zjištění je vhodné doložit v dokumentaci zajištění kvality (§ 12 písm. b)).

#### Úplnost při specifických aplikacích (odst. 4)

Je-li PSA použito k posouzení četnosti zkoušek, přípustných dob vyřazení systémů, konstrukcí a komponent z provozu nebo jejich změn, musí zahrnout „všechny prvky“, které mají na takové posouzení vliv (např. nepohotovost při zkouškách a údržbě, poruchy vyvolané zkouškou, poruchy ze společné příčiny). Četnost kontrol a lhůty pro opatření při nesplnění požadavků na provozuschopnost jsou obsahem limitů a podmínek (§ 7 odst. 5 písm. b) a odst. 6 písm. a) bod 2 a písm. b) vyhlášky č. 21/2017 Sb.; podle § 7 odst. 7 téže vyhlášky musí být obsah limitů a podmínek v souladu s výsledky bezpečnostních analýz). Limity a podmínky patří podle přílohy č. 1 AZ (bod 1 písm. c) a d), vždy bod 2) mezi dokumentaci, kterou schvaluje Úřad. Odst. 4 je třeba číst společně s § 10 odst. 6 písm. b) a § 11 odst. 6 (identifikace omezení využití).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický držitel povolení k provozu navrhuje prodloužit v limitech a podmínkách lhůtu pro obnovení provozuschopnosti jednoho dieselgenerátoru bezpečnostního napájení (hodnoty jsou hypotetické; vyhláška je nestanoví). Návrh opírá o výpočet PSA, podle něhož se celková frekvence poškození paliva v aktivní zóně zvýší „zanedbatelně“. Model však neuvažuje poruchy ze společné příčiny mezi dieselgenerátory, nepohotovost druhého dieselgenerátoru při jeho zkouškách a citlivost na předpoklad doby obnovy vnějšího napájení; nezávislé odborné hodnocení této verze modelu provedeno nebylo. Podklady: návrh změny limitů a podmínek, výpočet PSA, zpráva o nezávislém hodnocení předchozí verze.

**2. Právní otázka.** Může takto provedené PSA sloužit jako podklad pro změnu přípustné doby vyřazení z provozu?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 8 odst. 1 až 4.
- *Související ustanovení téhož předpisu:* § 6 odst. 1 písm. m), § 10 odst. 6 písm. b), § 11 odst. 6, § 12 písm. k), r) a s).
- *Související předpisy:* § 49 odst. 1 písm. f) AZ; příloha č. 1 AZ bod 1 písm. d) bod 2; § 7 odst. 6 vyhlášky č. 21/2017 Sb.

**4. Subsumpce.** Jde o posouzení změny přípustné doby vyřazení (odst. 4 písm. b) a c)); PSA musí zahrnovat všechny prvky s vlivem na toto posouzení — poruchy ze společné příčiny a nepohotovost při zkouškách k nim zjevně patří. Doba obnovy vnějšího napájení je předpokladem s vysokou nejistotou a významným vlivem, který vyžaduje analýzu citlivosti (odst. 1 písm. b) bod 1). Porovnání s kritérii musí zohlednit výsledky analýz nejistot a citlivosti (odst. 2). Nová verze modelu použitá pro rozhodnutí nebyla nezávisle hodnocena (odst. 3).

**5. Řešení.** PSA v předložené podobě jako podklad nevyhovuje. Držitel musí model doplnit, provést analýzy citlivosti a nejistot, zajistit nezávislé odborné hodnocení a identifikovat omezení tohoto využití (§ 11 odst. 6). Teprve poté lze PSA použít jako jeden z podkladů pro schválení změny limitů a podmínek Úřadem; rozhodnutí o schválení se opírá i o deterministické hledisko a další požadavky.

**6. Varianty.** (a) Jde o změnu četnosti zkoušek čerpadla — platí totéž podle odst. 4 písm. a) a c). (b) PSA se použije jen k orientačnímu porovnání variant bez dopadu na limity a podmínky — odst. 4 se neuplatní, omezení využití je však třeba uvést (§ 11 odst. 6).

#### G. Protiargumenty a rizika

- *„Bodový výsledek je pod kritériem, další analýzy jsou formalita.“* Neutralizace: odst. 2 výslovně vyžaduje zohlednit výsledky analýz citlivosti a nejistot.
- *„Nezávislé hodnocení proběhlo u předchozí verze.“* Neutralizace: odst. 3 váže hodnocení na provedené PSA; podstatná změna modelu použitá pro rozhodnutí si vyžaduje nové posouzení.
- *Slabé místo:* vyhláška nestanoví číselná pravděpodobnostní kritéria ani přípustné přírůstky rizika; spor se proto vede o přiměřenost a zdůvodnění zvolených kritérií.

#### H. Praktický závěr

§ 8 požaduje, aby výsledky PSA byly podloženy analýzami nejistot a citlivosti, porovnány s kritérii přijatelnosti se zohledněním těchto analýz, nezávisle odborně hodnoceny a při aplikacích na zkoušky a přípustné doby vyřazení úplné.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Byla provedena analýza statistických nejistot spolehlivostních údajů a údajů o chybách pracovníků?
- [ ] Byly provedeny analýzy citlivosti pro nejisté a významné předpoklady a údaje?
- [ ] Jsou kritéria přijatelnosti uvedena, zdůvodněna a porovnání zohledňuje nejistoty?
- [ ] Proběhlo nezávislé odborné hodnocení a jsou jeho zjištění vypořádána?
- [ ] Zahrnuje PSA při posuzování zkoušek a přípustných dob vyřazení všechny relevantní prvky?

**Typicky rozhodné podklady:** výsledky analýz nejistot a citlivosti, zpráva o nezávislém odborném hodnocení, návrh změny limitů a podmínek, dokumentace kritérií přijatelnosti.

### § 9 — Lhůty provádění pravděpodobnostního hodnocení bezpečnosti

> **§ 9 — Lhůty provádění pravděpodobnostního hodnocení bezpečnosti**
>
> (1) Pravděpodobnostní hodnocení bezpečnosti musí být provedeno do 12 měsíců od provedení změny při využívání jaderné energie, a to v částech, které by mohly být touto změnou ovlivněny, jde-li o změnu s vlivem na
>
> - a) vlastnosti území k umístění jaderného zařízení,
>
> - b) skutečný stav a provoz jaderného zařízení po provedené změně projektu jaderného zařízení nebo změně způsobu testování a údržby jaderného zařízení,
>
> - c) aktuální stav vnitřních předpisů,
>
> - d) údaje potřebné ke stanovení spolehlivosti systémů, konstrukcí a komponent a pravděpodobností výskytu jednotlivých lidských chyb, založené zejména na získání specifických provozních údajů z jaderného zařízení nebo jaderného zařízení podobného typu,
>
> - e) aktuální technické informace o stavu jaderného zařízení, nebo
>
> - f) aktuální informace o vlastnostech a chování jaderného zařízení při provozní události, včetně radiační mimořádné události.
>
> (2) Pravděpodobnostní hodnocení bezpečnosti musí být provedeno souhrnně nejméně jednou za 5 let provozu jaderného zařízení.
>
> (3) Při pravděpodobnostním hodnocení bezpečnosti podle odstavce 2 musí být
>
> - a) zohledněny aktualizované údaje potřebné ke stanovení spolehlivosti systémů, konstrukcí a komponent a pravděpodobností výskytu jednotlivých chyb pracovníků založené na
>
> - 1. specifických provozních údajích z jaderného zařízení nebo jaderného zařízení podobného typu, jsou-li dostupné, nebo
>
> - 2. generických provozních údajích z jaderného zařízení nebo jaderného zařízení podobného typu a
>
> - b) užity aktuálně dostupné analytické metody a nástroje odpovídající správné praxi.

**Výklad:**

#### Povaha ustanovení

§ 9 provádí tu část § 48 odst. 6 písm. a) AZ, která se týká „lhůt, v nichž jsou prováděny“. Stanoví dvě nezávislé lhůty: dílčí aktualizaci po změně (odst. 1) a souhrnné provedení PSA nejméně jednou za 5 let provozu (odst. 2), s obsahovými požadavky na souhrnné PSA (odst. 3). Novela č. 575/2025 Sb. § 9 nezměnila.

#### Aktualizace po změně (odst. 1)

PSA musí být provedeno do 12 měsíců „od provedení změny při využívání jaderné energie“, a to v částech, které by mohly být změnou ovlivněny, jde-li o změnu s vlivem na skutečnosti uvedené v písm. a) až f): vlastnosti území k umístění, skutečný stav a provoz zařízení po změně projektu nebo změně způsobu testování a údržby, aktuální stav vnitřních předpisů, spolehlivostní údaje a pravděpodobnosti lidských chyb, aktuální technické informace o stavu zařízení a aktuální informace o vlastnostech a chování zařízení při provozní události včetně radiační mimořádné události.

- *Spouštěcí událost.* Pojem změny při využívání jaderné energie vymezuje § 43 písm. g) AZ (změna ovlivňující jadernou bezpečnost, technickou bezpečnost a zabezpečení, jiná změna při využívání jaderné energie a změna s možným vlivem). Výkladovou otázkou je, jak lhůtu aplikovat u písm. d) až f), kde podnětem bývá nový údaj či poznatek, nikoli „provedení změny“. Text váže běh lhůty na provedení změny; nové údaje a poznatky bez takové změny se promítají podle § 3 odst. 3 a nejpozději v souhrnném PSA podle odst. 2.
- *Lhůta běží od provedení změny*, nikoli od jejího schválení nebo zahájení. Před provedením změny je však PSA třeba využít k posouzení její potřeby a přijatelnosti (§ 10 odst. 6 písm. a)); u změny podléhající povolení je součástí dokumentace „hodnocení vlivu změny na jadernou bezpečnost, technickou bezpečnost a zabezpečení“ (příloha č. 1 AZ bod 1 písm. f) bod 5) a provádí se zvláštní hodnocení podle § 23.
- *Rozsah* je omezen na části PSA, které mohou být změnou ovlivněny; jejich vymezení je vhodné dokumentovat.

#### Souhrnné PSA (odst. 2)

PSA musí být provedeno souhrnně nejméně jednou za 5 let provozu. Jde o maximální interval mezi dvěma souhrnnými hodnoceními; výkladovou otázkou je, zda se do „let provozu“ započítává dlouhodobé odstavení — slovo „provozu“ spíše odkazuje na etapu provozu (povolení podle § 9 odst. 1 písm. d) AZ) jako celek. Pro etapu uvádění do provozu je PSA součástí dokumentace podle přílohy č. 1 AZ (bod 1 písm. c) bod 11). Souhrnné PSA je zároveň vstupem periodického hodnocení bezpečnosti, které se provádí do 6 let od zahájení provozu a poté do 10 let od předchozího (§ 15 odst. 1 a 2), a v němž se PSA hodnotí jako samostatná oblast (§ 13 odst. 2 písm. f), § 17 písm. f)).

#### Obsah souhrnného PSA (odst. 3)

Souhrnné PSA musí (a) zohlednit aktualizované údaje o spolehlivosti a pravděpodobnostech chyb pracovníků založené přednostně na specifických provozních údajích z jaderného zařízení nebo zařízení podobného typu, „jsou-li dostupné“, jinak na generických údajích, a (b) užít aktuálně dostupné analytické metody a nástroje odpovídající správné praxi (srov. § 3 odst. 1). K napětí mezi definicí specifického údaje (§ 2 písm. f): údaje o **hodnoceném** zařízení) a formulací „z jaderného zařízení nebo jaderného zařízení podobného typu“ viz výklad k § 2.

#### F. Kazuistika

**1. Modelová situace.** Hypotetický držitel povolení k provozu jaderné elektrárny dokončil poslední souhrnné PSA v červnu 2022. Dne 15. března 2026 dokončil změnu, jíž nahradil dvě čerpadla systému technické vody jedním čerpadlem s jinou konfigurací napájení, a současně změnil interval zkoušek tohoto systému. Plánuje „sloučit“ aktualizaci PSA po změně se souhrnným PSA a obojí dokončit v červnu 2027. Podklady: dokumentace změny, záznam o jejím provedení, harmonogram PSA.

**2. Právní otázka.** Do kdy musí být PSA aktualizováno po změně a lze aktualizaci sloučit se souhrnným PSA?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 9 odst. 1 písm. b), odst. 2 a 3.
- *Související ustanovení téhož předpisu:* § 3 odst. 2, § 10 odst. 6 písm. a), § 23 odst. 1.
- *Související předpisy:* § 43 písm. g) AZ; příloha č. 1 AZ bod 1 písm. f) bod 5.

**4. Subsumpce.** Změna projektu i změna způsobu testování ovlivňují skutečný stav a provoz zařízení (odst. 1 písm. b)); lhůta 12 měsíců běží od provedení změny (15. 3. 2026) a uplyne v březnu 2027. Souhrnné PSA musí být provedeno nejpozději v červnu 2027 (5 let od června 2022 při nepřerušeném provozu). Obě lhůty jsou samostatné; sloučení je přípustné jen tehdy, je-li souhrnné PSA dokončeno v kratší z obou lhůt.

**5. Řešení.** Aktualizaci dotčených částí PSA (model systému technické vody, napájení, zkoušky) je nutné dokončit nejpozději v březnu 2027; chce-li držitel postupovat souhrnně, musí souhrnné PSA dokončit do téhož termínu. Před provedením změny měl být PSA využit k posouzení její přijatelnosti (§ 10 odst. 6 písm. a)) a změna podrobena zvláštnímu hodnocení (§ 23 odst. 1).

**6. Varianty.** (a) Držitel získá nové specifické spolehlivostní údaje bez jakékoli změny zařízení — dvanáctiměsíční lhůta se podle textu nespouští, údaje však musí zohlednit nejpozději v souhrnném PSA (odst. 3 písm. a)) a dříve, pokud by mohly významně ovlivnit hodnocení (§ 3 odst. 3). (b) Zařízení bylo 18 měsíců odstaveno — započtení této doby do „5 let provozu“ je výkladovou otázkou; bezpečnější je lhůtu počítat kalendářně.

#### G. Protiargumenty a rizika

- *„Lhůta běží až od schválení změny Úřadem.“* Neutralizace: text váže lhůtu na „provedení změny“.
- *„Souhrnné PSA pohltí dílčí aktualizaci.“* Neutralizace: odst. 1 a 2 stanoví samostatné lhůty; rozhoduje kratší z nich.
- *Slabé místo:* spouštěcí událost pro písm. d) až f) (nové údaje a informace) není v textu jednoznačně vymezena; doporučuje se interní pravidlo (§ 10 odst. 7) určující, kdy nový údaj vyvolá aktualizaci.

#### H. Praktický závěr

§ 9 stanoví dvě lhůty: aktualizaci dotčených částí PSA do 12 měsíců od provedení změny s vlivem na skutečnosti v písm. a) až f) a souhrnné PSA nejméně jednou za 5 let provozu s aktualizovanými údaji a aktuálními metodami.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Kdy byla změna provedena a které skutečnosti podle odst. 1 písm. a) až f) ovlivňuje?
- [ ] Byly aktualizovány všechny dotčené části PSA do 12 měsíců od provedení změny?
- [ ] Nepřekročil interval mezi souhrnnými PSA 5 let provozu?
- [ ] Obsahuje souhrnné PSA aktualizované údaje (specifické, jsou-li dostupné) a aktuální metody?

**Typicky rozhodné podklady:** záznamy o provedení změn, harmonogram a historie revizí PSA, databáze spolehlivostních údajů, popis použitých výpočetních nástrojů.

**Využití pravděpodobnostního hodnocení bezpečnosti**

### § 10

> **§ 10**
>
> (1) Pravděpodobnostní hodnocení bezpečnosti musí být využíváno během životního cyklu jaderného zařízení při hodnocení významných informací o riziku a následcích využívání jaderné energie, při přehodnocování stávající úrovně jaderné bezpečnosti, radiační ochrany a zvládání radiační mimořádné události a při přijímání opatření k předcházení snížení jejich úrovně a k jejich zlepšování.
>
> (2) Pravděpodobnostní hodnocení bezpečnosti musí být průběžně využíváno k omezení rizika představovaného jaderným zařízením pro zjišťování potřeby změn projektu jaderného zařízení plynoucích z nedostatků
>
> - a) projektu jaderného zařízení, nebo
>
> - b) vnitřních předpisů.
>
> (3) Pravděpodobnostní hodnocení bezpečnosti musí být využíváno k určování priorit při plánování opatření ke zvyšování úrovně jaderné bezpečnosti, radiační ochrany a zvládání radiační mimořádné události. Při tomto plánování musí být kladen důraz na opatření s významným dopadem na jadernou bezpečnost, radiační ochranu, zvládání radiační mimořádné události a zabezpečení.
>
> (4) Pravděpodobnostní hodnocení bezpečnosti musí být využíváno k hodnocení celkového rizika představovaného jaderným zařízením.
>
> (5) Pravděpodobnostní hodnocení bezpečnosti musí být využíváno k ověření
>
> - a) vyváženosti projektu jaderného zařízení,
>
> - b) absence hranového efektu,
>
> - c) absence prvků projektu jaderného zařízení nebo skupiny iniciačních událostí představujících nepřiměřeně velký příspěvek k celkovému riziku představovanému jaderným zařízením a
>
> - d) skutečnosti, že dosažení celkově nízké úrovně rizika nezávisí na přispěvatelích, které mají významné neurčitosti.
>
> (6) Pravděpodobnostní hodnocení bezpečnosti musí být využíváno k hodnocení
>
> - a) potřeby a přijatelnosti změn jaderného zařízení,
>
> - b) potřeby a přijatelnosti změn v limitech a podmínkách,
>
> - c) potřeby a přijatelnosti změn vnitřních předpisů a
>
> - d) závažnosti událostí na jaderném zařízení.
>
> (7) Způsob využití pravděpodobnostního hodnocení bezpečnosti podle odstavce 1 v podmínkách držitele povolení musí být stanoven vnitřním předpisem držitele povolení.

**Výklad:**

#### Povaha ustanovení

§ 10 a 11 spadají pod skupinový nadpis „Využití pravděpodobnostního hodnocení bezpečnosti“ a provádějí § 48 odst. 6 písm. c) AZ. Rozvádějí obecnou povinnost podle § 48 odst. 4 AZ využívat hodnocení bezpečnosti k hodnocení významných informací o riziku a k přijetí opatření proti snížení úrovně bezpečnosti a povinnost podle § 49 odst. 1 písm. e) AZ na základě hodnocení bezpečnosti v rozumně proveditelné míře trvale zvyšovat úroveň jaderné bezpečnosti. § 10 stanoví strategické a programové využití, § 11 využití v jednotlivých procesech.

#### Využití během životního cyklu (odst. 1 a 2)

Odst. 1 vyžaduje využívat PSA při hodnocení významných informací o riziku a následcích, při přehodnocování úrovně jaderné bezpečnosti, radiační ochrany a zvládání radiační mimořádné události a při přijímání opatření proti jejímu snížení a k jejímu zlepšování (srov. § 5 odst. 5 písm. a) AZ). Odst. 2 požaduje „průběžné“ využití ke zjišťování potřeby změn projektu plynoucích z nedostatků projektu nebo vnitřních předpisů. Zmínka o vnitřních předpisech se vysvětluje tím, že projekt jaderného zařízení zahrnuje i „postupy a návody pro činnosti“ (§ 4 odst. 3 písm. n) AZ).

#### Priority a celkové riziko (odst. 3 a 4)

PSA slouží k určování priorit při plánování opatření ke zvýšení úrovně jaderné bezpečnosti, radiační ochrany a zvládání radiační mimořádné události; důraz má být kladen na opatření s významným dopadem, přičemž druhá věta zahrnuje i zabezpečení. Odst. 4 požaduje hodnotit celkové riziko představované zařízením (výstupy podle § 7).

#### Ověřovací funkce (odst. 5)

PSA musí ověřit:
- *písm. a)* vyváženost projektu — obsahově ji vymezuje § 25 odst. 3 písm. a) vyhlášky č. 329/2017 Sb. (žádný systém, konstrukce, komponenta, vlastnost území ani iniciační událost nezvyšuje nepřiměřeně celkové riziko radiační havárie; riziko porušení fyzických bezpečnostních bariér je nízké a není zásadně ovlivněno neurčitostmi);
- *písm. b)* absenci hranového efektu — novela č. 575/2025 Sb. nahradila dřívější opis „malých odchylek vlastností jaderného zařízení od jejich obvyklých hodnot stanovených právními předpisy, které jsou způsobilé vyvolat významné snížení úrovně jaderné bezpečnosti jaderného zařízení“ slovy „hranového efektu“; pojem vyhláška nedefinuje a dřívější opis spolu s § 25 odst. 3 písm. b) vyhlášky č. 329/2017 Sb. (prevence vlivů malých odchylek parametrů) lze použít jako výkladové vodítko;
- *písm. c)* absenci prvků projektu nebo skupin iniciačních událostí s nepřiměřeně velkým příspěvkem k celkovému riziku;
- *písm. d)* skutečnost, že dosažení celkově nízké úrovně rizika nezávisí na přispěvatelích s významnými neurčitostmi (formulace z novely; dříve se ověřoval „podíl činitelů, které jsou stanoveny s významnou neurčitostí“, na dosažení nízké úrovně rizika).

Číselné meze „nepřiměřeně velkého“ příspěvku vyhláška nestanoví; jde o výkladovou otázku řešenou kritérii, která si držitel stanoví a zdůvodní.

#### Hodnocení změn a událostí (odst. 6)

PSA musí být využíváno k hodnocení potřeby a přijatelnosti změn zařízení, limitů a podmínek a vnitřních předpisů a k hodnocení závažnosti událostí na zařízení (navazuje na kategorizaci provozních událostí podle § 6 vyhlášky č. 21/2017 Sb.).

#### Vnitřní předpis (odst. 7)

Způsob využití podle odst. 1 musí držitel povolení stanovit vnitřním předpisem. Jde o samostatnou povinnost; absence předpisu je nedostatkem i tehdy, je-li PSA fakticky využíváno.

#### F. Kazuistika

**1. Modelová situace.** Souhrnné PSA hypotetické jaderné elektrárny ukáže, že skupina iniciačních událostí „ztráta vnějšího napájení v odstávce s otevřeným reaktorem“ tvoří přibližně 60 % celkové frekvence poškození paliva (hypotetická hodnota). Investiční plán zlepšení bezpečnosti držitele povolení však na prvních místech obsahuje opatření, jejichž vliv na riziko PSA hodnotí jako zanedbatelný; opatření ke ztrátě napájení v odstávce je odloženo „po roce 2030“. Vnitřní předpis o využití PSA držitel nemá. Podklady: zpráva PSA, investiční plán, organizační řád.

**2. Právní otázka.** Porušuje držitel povolení § 10 odst. 3, 5 a 7?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 10 odst. 3, odst. 5 písm. c), odst. 7.
- *Související ustanovení téhož předpisu:* § 7 písm. a) a g), § 8 odst. 2.
- *Související předpisy:* § 48 odst. 4 AZ; § 49 odst. 1 písm. e) AZ; § 25 odst. 3 písm. a) vyhlášky č. 329/2017 Sb.; § 204 AZ.

**4. Subsumpce.** Dominantní příspěvek jedné skupiny iniciačních událostí je typickým indikátorem podle odst. 5 písm. c); PSA jej identifikovalo, ale nebylo „využíváno k určování priorit“ (odst. 3). Vyhláška nestanoví, od jaké hodnoty je příspěvek nepřiměřený, ani nevyžaduje automaticky realizovat opatření s nejvyšším přínosem; vyžaduje však, aby PSA bylo do plánování promítnuto a důraz kladen na opatření s významným dopadem. Absence vnitřního předpisu porušuje odst. 7.

**5. Řešení.** Držitel musí vydat vnitřní předpis o využití PSA a přehodnotit plán opatření tak, aby z něj bylo patrné, jak byly výsledky PSA zohledněny; odklad opatření s významným dopadem musí věcně zdůvodnit (např. technická neproveditelnost, rozumně proveditelná míra podle § 49 odst. 1 písm. e) AZ). Úřad může uložit opatření k nápravě (§ 204 AZ).

**6. Varianty.** (a) Dominance příspěvku je způsobena konzervativním předpokladem v modelu — nejprve je třeba ověřit realističnost modelu a provést analýzu citlivosti (§ 8 odst. 1 písm. b)). (b) Držitel navrhuje změnu vnitřního předpisu pro odstávky — PSA je třeba využít k posouzení její potřeby a přijatelnosti (odst. 6 písm. c)).

#### G. Protiargumenty a rizika

- *„O prioritách investic rozhoduje provozovatel.“* Neutralizace: volba opatření zůstává na držiteli, odst. 3 však vyžaduje, aby PSA bylo podkladem priorit a důraz kladen na významná opatření.
- *„Bez číselného kritéria nelze tvrdit nepřiměřenost.“* Neutralizace: povinností je ověření a zdůvodnění; chybí-li vlastní kritéria, je vadné samo ověření.
- *Slabé místo:* pojmy „vyváženost“, „hranový efekt“ a „nepřiměřeně velký příspěvek“ nejsou ve vyhlášce kvantifikovány; prokazování se opírá o vnitřní kritéria a odbornou argumentaci.

#### H. Praktický závěr

§ 10 činí z PSA nástroj řízení rizika po celý životní cyklus: k určování priorit, hodnocení celkového rizika, ověření vyváženosti projektu a absence hranového efektu a dominantních či nejistých přispěvatelů a k hodnocení změn a událostí, vše podle vnitřního předpisu.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Má držitel vnitřní předpis o způsobu využití PSA (odst. 7)?
- [ ] Je z plánu opatření patrné, jak byly zohledněny výsledky PSA?
- [ ] Bylo ověřeno vše podle odst. 5 písm. a) až d) a podle jakých kritérií?
- [ ] Bylo PSA využito při hodnocení změn zařízení, limitů a podmínek a vnitřních předpisů a závažnosti událostí?

**Typicky rozhodné podklady:** vnitřní předpis o využití PSA, výsledky analýzy důležitosti, plán opatření ke zvýšení bezpečnosti, hodnocení změn a událostí s využitím PSA.

### § 11

> **§ 11**
>
> (1) Pravděpodobnostní hodnocení bezpečnosti musí být využíváno při zpracování havarijních předpisů a při ověřování jejich správnosti.
>
> (2) Výsledky pravděpodobnostního hodnocení bezpečnosti musí být využívány k prověření toho, zda program provozních kontrol zahrnuje všechny systémy, konstrukce a komponenty s vlivem na jadernou bezpečnost.
>
> (3) Výsledky pravděpodobnostního hodnocení bezpečnosti musí být využívány k prověření toho, zda procesu řízeného stárnutí podléhají všechny systémy, konstrukce a komponenty s vlivem na jadernou bezpečnost.
>
> (4) Pravděpodobnostní hodnocení bezpečnosti musí být využíváno k identifikaci systémů, konstrukcí a komponent s vlivem na jadernou bezpečnost, jejichž provozuschopnost musí být vždy zajištěna. Výsledky pravděpodobnostního hodnocení bezpečnosti identifikující takové systémy, konstrukce a komponenty musí být uvedeny v předběžné bezpečnostní zprávě, v provozní bezpečnostní zprávě pro první fyzikální spouštění jaderného zařízení s jaderným reaktorem, v provozní bezpečnostní zprávě a v bezpečnostní zprávě k vyřazování z provozu jaderného zařízení.
>
> (5) Výsledky pravděpodobnostního hodnocení bezpečnosti musí být využívány jako vstupní informace při přípravě a ověřování bezpečnostně významných výcvikových programů pracovníků, včetně výcviku operátorů blokové dozorny na simulátoru.
>
> (6) Při každém využití pravděpodobnostního hodnocení bezpečnosti musí být identifikována a zohledněna omezení pro tento způsob využití. Vhodnost využití pravděpodobnostního hodnocení bezpečnosti musí být prověřena s ohledem na tato omezení.

**Výklad:**

#### Povaha ustanovení

§ 11 provádí § 48 odst. 6 písm. c) AZ (způsob využití); druhá věta odst. 4 má povahu pravidla o dokumentování (písm. b)). Ustanovení stanoví konkrétní procesy, do nichž musí PSA nebo jeho výsledky vstupovat. Novela č. 575/2025 Sb. jej nezměnila.

#### Havarijní předpisy (odst. 1)

PSA musí být využíváno při zpracování havarijních předpisů a při ověřování jejich správnosti. Havarijní předpisy jsou součástí souboru dokumentace pro zvládání havarijních podmínek podle § 27 odst. 1 písm. a) vyhlášky č. 21/2017 Sb.; příloha č. 1 AZ uvádí pro uvádění do provozu a provoz „havarijní provozní předpisy“ (bod 1 písm. c) bod 17, písm. d) bod 19). Souvislost se systémem zvládání havárií dále posiluje § 18 písm. e) bod 5 (periodické hodnocení souladu systému zvládání havárií s výsledky PSA) a § 26 odst. 1 písm. a) vyhlášky č. 21/2017 Sb. (strategie zvládání havarijních podmínek vycházející z hodnocení bezpečnosti).

#### Program provozních kontrol a řízené stárnutí (odst. 2 a 3)

Výsledky PSA slouží jako kontrola úplnosti: prověřuje se, zda program provozních kontrol (příloha č. 1 AZ bod 1 písm. c) a d), vždy bod 3, dokumentace schvalovaná Úřadem) a proces řízeného stárnutí (§ 11 vyhlášky č. 21/2017 Sb.) zahrnují všechny systémy, konstrukce a komponenty s vlivem na jadernou bezpečnost. Pojem zařízení s vlivem na jadernou bezpečnost vymezuje § 4 odst. 3 písm. b) až d) AZ. PSA tak může odhalit položky, které nejsou vybranými zařízeními, ale svým selháním výrazně přispívají k riziku.

#### Systémy, jejichž provozuschopnost musí být vždy zajištěna (odst. 4)

PSA musí identifikovat systémy, konstrukce a komponenty, jejichž provozuschopnost musí být vždy zajištěna; výsledky se uvádějí v předběžné bezpečnostní zprávě, provozní bezpečnostní zprávě pro první fyzikální spouštění jaderného zařízení s jaderným reaktorem, provozní bezpečnostní zprávě a bezpečnostní zprávě k vyřazování z provozu. Výčet je užší než v § 4 odst. 4 (chybí zadávací bezpečnostní zpráva). K označení zprávy „pro první fyzikální spouštění“ a jeho vztahu k dnešní příloze č. 1 AZ viz výklad k § 4 odst. 4 (**místo k ověření**).

#### Výcvik (odst. 5)

Výsledky PSA jsou vstupem pro přípravu a ověřování bezpečnostně významných výcvikových programů pracovníků včetně výcviku operátorů blokové dozorny na simulátoru. Navazuje to na systém vzdělávání, odborné přípravy a výcviku pracovníků (§ 49 odst. 1 písm. n) AZ).

#### Omezení využití (odst. 6)

Při každém využití musí být identifikována a zohledněna omezení PSA pro daný způsob využití a vhodnost využití prověřena s ohledem na ně. Jde o průřezové pravidlo platné i pro § 10 a § 8 odst. 4; omezení modelu se dokumentují podle § 12 písm. k).

#### F. Kazuistika

**1. Modelová situace.** Analýza důležitosti v PSA hypotetické jaderné elektrárny (§ 7 písm. g)) ukáže, že ventilátor odvětrání akumulátorovny bezpečnostního napájení výrazně přispívá k riziku: jeho selhání vede ke ztrátě stejnosměrného napájení v řadě scénářů. Ventilátor není vybraným zařízením, není zahrnut v programu provozních kontrol ani v procesu řízeného stárnutí a v provozní bezpečnostní zprávě není uveden mezi zařízeními, jejichž provozuschopnost musí být vždy zajištěna. Podklady: výsledky analýzy důležitosti, program provozních kontrol, seznam položek řízeného stárnutí, provozní bezpečnostní zpráva.

**2. Právní otázka.** Jaké povinnosti z § 11 odst. 2 až 4 plynou z takového zjištění?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 11 odst. 2, 3, 4 a 6.
- *Související ustanovení téhož předpisu:* § 7 písm. g), § 10 odst. 2 a 6.
- *Související předpisy:* § 4 odst. 3 písm. b) a d) AZ; příloha č. 1 AZ bod 1 písm. d) body 3 a 4; § 11 písm. a) a b) vyhlášky č. 21/2017 Sb.

**4. Subsumpce.** Ventilátor svým selháním může způsobit ztrátu plnění bezpečnostní funkce vybraného zařízení — jde o zařízení s vlivem na jadernou bezpečnost, které není vybraným zařízením (§ 4 odst. 3 písm. d) AZ). Odst. 2 a 3 vyžadují výsledky PSA využít k prověření úplnosti programu provozních kontrol a procesu řízeného stárnutí; § 11 písm. b) bod 2 vyhlášky č. 21/2017 Sb. zahrnuje do výběru pro řízené stárnutí i taková zařízení. Odst. 4 vyžaduje identifikovat zařízení, jejichž provozuschopnost musí být vždy zajištěna, a uvést je v bezpečnostní zprávě.

**5. Řešení.** Prověření ukázalo mezeru; držitel musí navrhnout doplnění programu provozních kontrol (dokumentace schvalovaná Úřadem), zahrnout ventilátor do procesu řízeného stárnutí a aktualizovat provozní bezpečnostní zprávu. Současně posoudí, zda zjištění nevyžaduje změnu projektu (§ 10 odst. 2), a podle odst. 6 ověří, zda výsledek není artefaktem omezení modelu (např. konzervativní modelování obnovy odvětrání).

**6. Varianty.** (a) Analýza citlivosti prokáže, že vysoký příspěvek plyne z nerealistického předpokladu — po opravě modelu může povinnost doplnění odpadnout, důvod je třeba dokumentovat. (b) Ventilátor je již v programu provozních kontrol, chybí jen v provozní bezpečnostní zprávě — postačí aktualizace zprávy podle odst. 4.

#### G. Protiargumenty a rizika

- *„Ventilátor není vybraným zařízením, a proto nepodléhá kontrolám.“* Neutralizace: odst. 2 a 3 se vztahují na všechny systémy, konstrukce a komponenty s vlivem na jadernou bezpečnost, nikoli jen na vybraná zařízení.
- *„PSA je jen podpůrný nástroj, programy se sestavují deterministicky.“* Neutralizace: vyhláška ukládá výsledky PSA k prověření úplnosti „využívat“; ignorování zjištění je porušením.
- *Slabé místo:* vyhláška nestanoví práh důležitosti, od něhož musí být položka zařazena; volbu kritérií je třeba zdůvodnit v rámci vnitřního předpisu podle § 10 odst. 7.

#### H. Praktický závěr

§ 11 začleňuje PSA do havarijních předpisů, programu provozních kontrol, řízeného stárnutí, identifikace trvale provozuschopných systémů, výcviku pracovníků a vyžaduje u každého využití zohlednit omezení modelu.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Bylo PSA využito při zpracování a ověřování havarijních předpisů?
- [ ] Byla s pomocí výsledků PSA prověřena úplnost programu provozních kontrol a řízeného stárnutí?
- [ ] Jsou zařízení, jejichž provozuschopnost musí být vždy zajištěna, identifikována a uvedena v bezpečnostních zprávách?
- [ ] Vstupují výsledky PSA do výcvikových programů včetně simulátorového výcviku?
- [ ] Jsou u každého využití identifikována a zohledněna omezení PSA?

**Typicky rozhodné podklady:** výsledky analýzy důležitosti, havarijní předpisy a záznamy o jejich ověřování, program provozních kontrol, seznam položek řízeného stárnutí, bezpečnostní zprávy, výcvikové programy.

### § 12 — Dokumentace pravděpodobnostního hodnocení bezpečnosti

> **§ 12 — Dokumentace pravděpodobnostního hodnocení bezpečnosti**
>
> Dokumentace pravděpodobnostního hodnocení bezpečnosti musí obsahovat
>
> - a) popis rozsahu pravděpodobnostního hodnocení bezpečnosti,
>
> - b) popis použité metodiky a dokumentaci zajištění kvality pravděpodobnostního hodnocení bezpečnosti,
>
> - c) informace o hodnoceném jaderném zařízení potřebné pro provedení pravděpodobnostního hodnocení bezpečnosti,
>
> - d) seznam dílčích provozních stavů jaderného zařízení, do nichž byly pro účely pravděpodobnostního hodnocení bezpečnosti rozděleny všechny provozní režimy jaderného zařízení, a popis procesu jejich stanovení,
>
> - e) popis procesu výběru a seskupování iniciačních událostí, jejich seznam a popis jednotlivých skupin iniciačních událostí s ročními frekvencemi jejich vzniku, včetně analýzy těchto frekvencí, a dále přiřazení jednotlivých skupin iniciačních událostí k jednotlivým dílčím provozním stavům jaderného zařízení, do nichž byl pro účely provedení pravděpodobnostního hodnocení bezpečnosti rozdělen provoz tohoto zařízení,
>
> - f) popis sestrojených stromů událostí, včetně použitých předpokladů a kritérií, podle § 6 odst. 1 písm. h),
>
> - g) seznam chyb způsobených lidským faktorem zahrnutých v pravděpodobnostním hodnocení bezpečnosti a popis jejich analýzy,
>
> - h) seznam údajů potřebných ke stanovení spolehlivosti systémů, konstrukcí a komponent, které byly použity pro modelování selhání zařízení a jeho oprav, údržby a testování, a popis jejich analýzy,
>
> - i) seznam poruch ze společné příčiny a popis jejich analýzy,
>
> - j) popis řešení zacyklení v modelu pravděpodobnostního hodnocení bezpečnosti,
>
> - k) seznam hlavních předpokladů použitých při provádění pravděpodobnostního hodnocení bezpečnosti a omezení modelu pravděpodobnostního hodnocení bezpečnosti,
>
> - l) popis analýzy systémů a sestrojených stromů poruch, včetně použitých předpokladů,
>
> - m) popis vztahů mezi 1. a 2. úrovní pravděpodobnostního hodnocení bezpečnosti,
>
> - n) popis analýzy radiační mimořádné události vedoucí k úniku radioaktivní látky z jaderného zařízení, která přináší nejvýznamnější příspěvek k riziku představovanému jaderným zařízením,
>
> - o) vymezení kategorií úniků radioaktivního materiálu uvolněného do okolí jaderného zařízení podle velikosti a jejich časové úrovně,
>
> - p) popis a charakteristiku množství radioaktivního materiálu uvolněného do okolí jaderného zařízení v závislosti na kategorii úniku podle písmene o),
>
> - q) popis hlavních výsledků 1. a 2. úrovně pravděpodobnostního hodnocení bezpečnosti podle § 7,
>
> - r) výsledky analýz citlivosti,
>
> - s) výsledky analýz nejistot,
>
> - t) závěry a doporučení pro možné zvýšení úrovně jaderné bezpečnosti, včetně zhodnocení účinnosti strategie zvládání těžkých havárií, a
>
> - u) popis 1. a 2. úrovně pravděpodobnostního hodnocení bezpečnosti zahrnující pro každou úroveň
>
> - 1. pravděpodobnostní hodnocení bezpečnosti pro výkonové stavy,
>
> - 2. pravděpodobnostní hodnocení bezpečnosti pro nízkovýkonové a odstavné stavy a
>
> - 3. pravděpodobnostní hodnocení bezpečnosti pro jednotlivé vnitřní a vnější iniciační události.

**Výklad:**

#### Povaha ustanovení

§ 12 provádí § 48 odst. 6 písm. b) AZ (obsah dokumentace) pro PSA. Výčet písm. a) až u) je kumulativní a minimální; novela č. 575/2025 Sb. jej nezměnila. Dokumentace musí umožnit ověřitelnost hodnocení požadovanou § 48 odst. 1 AZ a nezávislé odborné hodnocení podle § 8 odst. 3.

#### Struktura náležitostí

- *Rámec a kvalita (písm. a) až c))* — rozsah PSA, použitá metodika a dokumentace zajištění kvality, informace o hodnoceném zařízení. Do popisu metodiky patří i použitá pravděpodobnostní kritéria přijatelnosti (§ 8 odst. 2), která vyhláška sama nestanoví.
- *Provozní stavy a iniciační události (písm. d) a e))* — seznam dílčích provozních stavů a proces jejich stanovení (§ 6 odst. 1 písm. c)); výběr a seskupování iniciačních událostí, jejich roční frekvence a jejich analýza a přiřazení skupin k dílčím provozním stavům (§ 6 odst. 1 písm. d) a e)).
- *Logický model (písm. f) až l))* — popis stromů událostí včetně předpokladů a kritérií (výslovný odkaz na § 6 odst. 1 písm. h)), seznam a analýza chyb způsobených lidským faktorem, spolehlivostní údaje pro modelování selhání, oprav, údržby a testování, poruchy ze společné příčiny, řešení zacyklení, hlavní předpoklady a omezení modelu, analýza systémů a stromy poruch.
- *Rozhraní a 2. úroveň (písm. m) až p))* — vztahy mezi 1. a 2. úrovní, analýza radiační mimořádné události s nejvýznamnějším příspěvkem k riziku, kategorie úniků „radioaktivního materiálu“ podle velikosti a časové úrovně a charakteristika uvolněného množství pro každou kategorii. Terminologie („radioaktivní materiál“ oproti „radioaktivním látkám“ v § 6 a 7) není jednotná; věcně jde o tytéž kategorie úniku.
- *Výsledky a závěry (písm. q) až t))* — hlavní výsledky 1. a 2. úrovně podle § 7, výsledky analýz citlivosti a nejistot (§ 8 odst. 1), závěry a doporučení pro zvýšení úrovně jaderné bezpečnosti včetně zhodnocení účinnosti strategie zvládání těžkých havárií.
- *Členění (písm. u))* — popis každé úrovně v členění na výkonové stavy, nízkovýkonové a odstavné stavy a jednotlivé vnitřní a vnější iniciační události. Písm. u) tak nepřímo potvrzuje, že 1. i 2. úroveň musí pokrývat i odstavné stavy a vnější události (§ 5 odst. 2).

#### Vztah k jiné dokumentaci

Dokumentace PSA je součástí dokumentace pro povolovanou činnost (příloha č. 1 AZ bod 1 písm. b) bod 10, písm. c) bod 11, písm. d) bod 13), kterou Úřad neschvaluje, posuzuje ji však v povolovacím řízení a při kontrole. Odlišná je kapitola „Pravděpodobnostní hodnocení bezpečnosti“ v provozní bezpečnostní zprávě pro jaderné zařízení s jaderným reaktorem, jejíž obsah stanoví příloha č. 4 vyhlášky č. 329/2017 Sb. (bod 19: účel a rozsah, způsob využití výsledků, hodnocení kvality a neurčitostí, výsledky, identifikace významných projektových a provozních opatření); jde o shrnutí, nikoli o úplnou dokumentaci podle § 12. Výsledky PSA se dále uvádějí v dokumentaci zvláštního hodnocení, vedou-li opatření ke změně způsobu využívání jaderné energie (§ 25 odst. 4 písm. c)), a do PSA se promítá výsledek průběžného hodnocení (§ 22 odst. 7).

#### F. Kazuistika

**1. Modelová situace.** Hypotetický žadatel podá v roce 2027 žádost o povolení k provozu nového bloku jaderné elektrárny. Přiložená dokumentace PSA obsahuje 1. úroveň pro všechny provozní stavy, 2. úroveň však jen pro výkonové stavy; výsledky analýz nejistot chybějí (uvedeny jsou jen citlivostní případy) a zhodnocení účinnosti strategie zvládání těžkých havárií je nahrazeno odkazem na návody pro zvládání těžkých havárií. Podklady: žádost, dokumentace PSA, provozní bezpečnostní zpráva.

**2. Právní otázka.** Je dokumentace PSA úplná podle § 12 a jak má Úřad procesně postupovat?

**3. Použitelné právo.**
- *Komentované ustanovení:* § 12 písm. s), t) a u).
- *Související ustanovení téhož předpisu:* § 5 odst. 1 a 2, § 8 odst. 1 a 2.
- *Související předpisy:* § 48 odst. 2 písm. b) AZ; příloha č. 1 AZ bod 1 písm. d) bod 13; § 45 odst. 2 zákona č. 500/2004 Sb., správní řád.

**4. Subsumpce.** Písm. u) vyžaduje pro **každou** úroveň popis výkonových, nízkovýkonových a odstavných stavů a jednotlivých vnitřních a vnějších iniciačních událostí — 2. úroveň omezená na výkonové stavy nevyhovuje. Písm. s) vyžaduje výsledky analýz nejistot; citlivostní případy je nenahrazují (samostatné písm. r)). Písm. t) žádá zhodnocení účinnosti strategie zvládání těžkých havárií; pouhý odkaz na návody není zhodnocením.

**5. Řešení.** Dokumentace je neúplná. Podle § 45 odst. 2 správního řádu správní orgán vyzve žadatele k odstranění nedostatků žádosti, poskytne mu přiměřenou lhůtu a poučí jej o následcích neodstranění; řízení může současně přerušit. Doplnění musí obsahovat 2. úroveň pro nízkovýkonové a odstavné stavy, výsledky analýz nejistot a hodnocení strategie zvládání těžkých havárií.

**6. Varianty.** (a) Jde o předběžné PSA k žádosti o povolení k výstavbě (příloha č. 1 AZ bod 1 písm. b) bod 10) — náležitosti § 12 se uplatní přiměřeně stavu projektu, omezení je však třeba uvést (písm. k)). (b) Žádost se týká skladu vyhořelého paliva — PSA se nepředkládá (§ 48 odst. 2 písm. b) AZ).

#### G. Protiargumenty a rizika

- *„Odstavné stavy se do 2. úrovně zahrnou později.“* Neutralizace: písm. u) vyžaduje popis odstavných stavů pro každou úroveň; následné doplnění nenahrazuje úplnost dokumentace v době rozhodování.
- *„Citlivostní případy dostatečně ukazují nejistotu.“* Neutralizace: § 12 rozlišuje výsledky analýz citlivosti (písm. r)) a nejistot (písm. s)) a § 8 odst. 1 je upravuje odděleně.
- *Slabé místo:* vyhláška nestanoví podrobnost popisu jednotlivých náležitostí; spor o „dostatečnost“ popisu je převážně skutkový a odborný.

#### H. Praktický závěr

§ 12 stanoví 21 minimálních náležitostí dokumentace PSA, od rozsahu a metodiky přes logický model, rozhraní 1. a 2. úrovně a kategorie úniku až po výsledky, analýzy citlivosti a nejistot, závěry a členění podle provozních stavů a iniciačních událostí.

**Checklist (advokát / soud / správní orgán / adresát normy):**
- [ ] Obsahuje dokumentace všechny náležitosti písm. a) až u)?
- [ ] Je každá úroveň popsána pro výkonové, nízkovýkonové a odstavné stavy a pro vnitřní i vnější iniciační události?
- [ ] Jsou odděleně doloženy výsledky analýz citlivosti a nejistot?
- [ ] Obsahují závěry zhodnocení účinnosti strategie zvládání těžkých havárií?
- [ ] Jsou uvedeny hlavní předpoklady, omezení modelu a použitá kritéria přijatelnosti?

**Typicky rozhodné podklady:** dokumentace PSA, dokumentace zajištění kvality a nezávislého odborného hodnocení, provozní bezpečnostní zpráva, výzva k odstranění nedostatků žádosti.
