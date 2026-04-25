# PRH API + OSM esialgne kavand Soome ettevõtete leidmiseks

## Hinnang kohe alguses

**Lühihinnang:** PRH open data API ja OSM andmete sidumine on **praktiliselt teostatav** ning sobib hästi **ettevõtete leidmise, rikastamise ja prioriseerimise** jaoks, kuid **ei sobi üksinda täielikuks müügiprospektide mootoriks**, kui filtrid peavad töötama usaldusväärselt tingimustel **käive 100 000 EUR+** või **töötajate arv**.

### Kokkuvõttev hinnang
- **PRH + OSM koos** annavad tugeva baasi ettevõtte identiteedi, tegevusala, aadressi, veebilehe ja füüsilise asukoha jaoks.
- **Käibe põhine filter (100K EUR+)** on **osaliselt teostatav** PRH kaudu, sest PRH XBRL API-st saab kätte digitaalsed finantsaruanded, millest saab lugeda kasumiaruande ja bilansi ridu, sealhulgas käibe, **aga ainult nende ettevõtete puhul, kellel on iXBRL kujul digitaalne aruanne**. PRH enda kirjelduse järgi on see umbes **5% kõigist finantsaruannetest**.
- **Töötajate arvu filter** on **nõrk või katkendlik**, kui kasutada ainult PRH open data API-t. Töötajate arv ei ole PRH basic details API põhiatribuut ning see ei ole garanteeritud standardväljana kõigist digitaalsetest aruannetest kergesti kättesaadav. Mõnel juhul võib seda leida aruande lisadest või aastaaruande osadest, kuid katvus on ebapiisav.
- **OSM ei sisalda reeglina käivet ega töötajate arvu**, vaid aitab leida ettevõtte tegeliku kohaloleku, kontaktivihjeid ja geograafilist konteksti.
- **Parim praktiline kasutusviis** on ehitada **skoritud lead pipeline**:
  1. PRH-st ettevõtte tuvastus ja tegevusala,
  2. OSM-ist geokinnitus ja kohaliku äri olemasolu vihjed,
  3. PRH XBRL-ist käive seal, kus see on olemas,
  4. puuduva käibe ja töötajate arvu jaoks lisarikastus muudest allikatest.

### Operatiivne soovitus
Kui eesmärk on leida Soomest uusi kliente filtriga **käive 100K+ või töötajate arv**, siis:
- **ainult PRH + OSM** lahendus on hea **eelsõelaks**,
- **PRH + OSM + kommertsallikas** on hea **müügitööks kasutatav lahendus**,
- **ainult OSM** ei sobi,
- **ainult PRH open data** sobib paremini registri- ja finantsrikastuseks kui täielikuks prospecting-mootoriks.

### Minu hinnang skaalal 1 kuni 5
- **Ettevõtte tuvastamine ja sidumine:** 4/5
- **Käibe 100K+ filter ainult PRH open data põhjal:** 2.5/5
- **Töötajate arvu filter ainult PRH open data põhjal:** 1.5/5
- **PRH + OSM kui lead discovery alus:** 4/5
- **PRH + OSM + lisarikastus kui päris müügimasin:** 5/5

---

## 1. Mis oli selle uuringu eesmärk

Selle uuringu eesmärk oli hinnata:
1. milliseid andmeid saab kätte **PRH open data API** kaudu,
2. kuidas need suhestuvad **Geofabriku/OSM Soome väljavõttega**,
3. kas neist piisab **uute klientide leidmiseks**, eriti filtritega:
   - ettevõtted, kelle **käive on vähemalt 100 000 EUR**,
   - ettevõtted, kellel on arvestatav **töötajate arv**.

---

## 2. Mida PRH open data API tegelikult pakub

PRH open data koosneb sisuliselt kolmest API-st.

### 2.1. YTJ basic details API
Peamine kasutus: ettevõtete registriandmed ja otsing.

#### Endpointid
- `/companies`
- `/all_companies`
- `/description`
- `/post_codes`

#### Otsinguparameetrid
- `name`
- `location`
- `businessId`
- `companyForm`
- `mainBusinessLine`
- `registrationDateStart`
- `registrationDateEnd`
- `postCode`
- `businessIdRegistrationStart`
- `businessIdRegistrationEnd`
- `page`

#### Olulisemad väljad ettevõtte tasemel
- Y-tunnus (`businessId`)
- EUID (`euId`)
- nimed ja nimeajaloo kirjed (`names`)
- põhitegevusala (`mainBusinessLine`)
- veebileht (`website`)
- ettevõtte vorm (`companyForms`)
- ettevõtte olukorrad, näiteks saneerimine või likvideerimine (`companySituations`)
- registrikanded (`registeredEntries`)
- aadressid (`addresses`)
- kaubandusregistri staatus (`tradeRegisterStatus`)
- üldstaatus (`status`)
- registreerimiskuupäev (`registrationDate`)
- lõppkuupäev (`endDate`)
- viimase muudatuse aeg (`lastModified`)

#### Tugevused
- väga hea baas ettevõtete nimekirja loomiseks,
- hea tegevusala, registristaatuse, aadressi ja veebilehe jaoks,
- sobib hästi Y-tunnuse, nime ja aadressi põhise sidumise alusandmestikuks.

#### Piirangud
- ei anna ettevõtte telefoni ega e-posti,
- ei anna otse käivet ega töötajate arvu,
- ei kata täismahus private trader tüüpi üksikettevõtjaid,
- andmed uuenevad kord päevas.

### 2.2. Registered notifications API
Peamine kasutus: registrisündmused ja registreeritud teated.

#### Endpointid
- `/{businessId}`
- `/`
- `/publicnotices/{recordYear}/{recordNumber}`
- `/description`

#### Olulisem lisaväärtus
- näeb ettevõttega seotud registreeritud teateid,
- saab filtrida diaarinumbri, registreerimise kuupäeva, teate tüübi ja kande koodi järgi,
- kasulik muutuste jälgimiseks, näiteks uued ettevõtted, struktuurimuudatused või olulised registrisündmused.

#### Prospecting vaates
See API ei anna otseselt tulu- ega töötajaandmeid, kuid aitab leida:
- värskelt registreeritud ettevõtted,
- ümberkorraldusi teinud ettevõtted,
- ettevõtted, kelle registriaktiivsus viitab tegutsemisele või kasvule.

### 2.3. Digital financial statements / XBRL API
Peamine kasutus: digitaalsed iXBRL finantsaruanded.

#### Endpointid
- `/financials`
- `/all_financials`
- `/all_financial_statements`
- `/financial`

#### Mida saab kätte
- milliste perioodide kohta on ettevõttel digitaalne aruanne,
- millised ettevõtted on mingil kuupäeval digitaalset aruannet esitanud,
- konkreetne digitaalne finantsaruanne XML/iXBRL kujul.

#### Indeksväljad
- `businessId`
- `financialDate`
- `registrationDate`

#### Miks see on prospectingu jaoks tähtis
Just see API on ainus PRH open data osa, mille kaudu saab jõuda struktureeritud finantsnäitajateni, näiteks:
- käive,
- ärikasum,
- kasum/kahjum,
- varad,
- omakapital,
- kohustised.

#### Suur piirang
PRH kirjelduse järgi on digitaalseid iXBRL aruandeid ainult umbes **5% kõigist finantsaruannetest**. See tähendab, et sellest saab tugeva signaali ainult osale turust.

---

## 3. Mida digitaalsed finantsaruanded sisaldavad

PRH SBR/taksonoomia juhendi järgi sisaldavad ettevõtete struktureeritud digitaalsed finantsaruanded järgmisi peamisi plokke:
- aruande metaandmed (`report details`),
- aastaaruande osa (`annual report`),
- kasumiaruanne (`income statement` / `profit and loss`),
- bilanss (`balance sheet`),
- rahavoogude aruanne (`cash flow statement`), kui see on ettevõtte tüübile kohane,
- osa lisadest (`notes to the financial statements`).

### 3.1. Kõige olulisemad kasumiaruande read
Need on prospectingu seisukohalt kõige väärtuslikumad, sest neist saab hinnata ettevõtte suurusjärku.

Tüüpiliselt olulised väljad:
- käive / revenue,
- muud äritulud,
- materjalide ja teenuste kulu,
- tööjõukulud,
- amortisatsioon,
- muud ärikulud,
- ärikasum,
- finantstulud ja -kulud,
- kasum enne makse,
- maksud,
- perioodi kasum või kahjum.

### 3.2. Kõige olulisemad bilansi read
Need aitavad hinnata ettevõtte kapitaliseeritust ja üldist suurust.

Tüüpiliselt olulised väljad:
- varad kokku,
- põhivara,
- käibevara,
- raha ja pangakontod,
- nõuded,
- varud,
- omakapital kokku,
- osakapital või aktsiakapital,
- eelmiste perioodide tulemus,
- aruandeperioodi tulemus,
- kohustised kokku,
- lühiajalised kohustised,
- pikaajalised kohustised.

### 3.3. Rahavoogude aruanne
Seda ei esitata kõigi ettevõtete puhul, kuid kui see on olemas, saab sellest hinnata:
- äritegevuse rahavoogu,
- investeerimistegevuse rahavoogu,
- finantseerimistegevuse rahavoogu,
- raha ja raha ekvivalentide muutust.

### 3.4. Lisad
Lisad võivad sisaldada struktureeritud või poolstruktureeritud infot, kuid nende katvus ei ole sama hea kui kasumiaruande ja bilansi puhul.

Potentsiaalselt kasulikud teemad lisades:
- töötajatega seotud info,
- seotud osapooled,
- laenud ja kohustised,
- tegevusaruande kommentaarid,
- täiendavad selgitused kasumiaruande ja bilansi kirjetele.

### 3.5. Prospectingu jaoks kõige tähtsam järeldus
Kui eesmärk on filter **käive 100K EUR+**, siis digitaalsete finantsaruannete puhul on see **tehniliselt võimalik**.

Kui eesmärk on filter **töötajate arv**, siis ainult PRH open data põhjal jääb tulemus enamasti **ebakindlaks**, sest töötajate arv ei ole kogu andmestikus ühtlaselt ja lihtsalt kättesaadav standardväli.

---

## 4. Mida OSM/Geofabrik andmestik lisab

Soome Geofabriku `.osm.pbf` fail sisaldab OSM objekti sildid ja geomeetria.

### OSM-ist kasulikud väljad ettevõtete vaates
- nimi (`name`)
- kategooria või funktsioon, näiteks `shop=*`, `amenity=*`, `office=*`, `healthcare=*`
- aadressiväljad (`addr:*`)
- veebileht (`website`, `contact:website`)
- telefon (`phone`, `contact:phone`)
- e-post (`email`, `contact:email`)
- avamisajad (`opening_hours`)
- geograafiline asukoht (punkt, joon või polügoon)

### OSM-i roll prospectingus
OSM ei ole äriregister ega finantsandmebaas, kuid see aitab:
- kinnitada, et ettevõttel on füüsiline asukoht,
- leida kohalikke kontaktivihjeid,
- hinnata nähtavat ärilist kohalolu,
- rikastada PRH andmeid kaardi- ja territooriumivaatega,
- teha geograafilist segmentatsiooni, näiteks linnade, piirkondade või teenindusraadiuse kaupa.

### OSM-i piirangud
- puudub Y-tunnus,
- nimed ja aadressid võivad olla ebatäpsed või vananenud,
- kõik ettevõtted ei ole kaardil,
- käive ja töötajate arv praktiliselt puuduvad,
- kontaktiväljade täituvus on ebaühtlane.

---

## 5. Kuidas PRH ja OSM andmeid siduda

Kõige mõistlikum on kasutada mitmekihilist sidumist, mitte loota ühele võtmele.

### 5.1. Esmased sidumisvõtmed
1. **veebileht / domeen**
   - kõige tugevam praktiline võti,
   - kui PRH-s on `website` ja OSM-is on sama domeen, on vaste tugev.

2. **nimi + aadress + postiindeks**
   - hea klassikaline match,
   - vajab normaliseerimist: suurtähed, lühendid, erimärgid, `Oy`, `Ab`, `Oyj`, `Tmi` jms.

3. **nimi + postitoimipaik + tegevusala**
   - kasulik, kui täielik tänavaaadress ei kattu.

4. **geokodeeritud PRH aadress vs OSM objekt**
   - PRH aadress geokodeeritakse koordinaadiks,
   - siis otsitakse OSM-ist samas raadiuses ettevõtteobjekt.

### 5.2. Soovituslik matchingu loogika
- **Kõrge kindlus**: sama domeen või väga täpne nimi + aadress.
- **Keskmine kindlus**: nimi + postiindeks + lähedane geograafiline asukoht.
- **Madal kindlus**: ainult sarnane nimi samas linnas.

### 5.3. Soovituslik andmemudel
Sidumise tulemus võiks olla eraldi tabel, näiteks `company_osm_match`, kus on:
- `business_id`
- `prh_name`
- `osm_object_id`
- `osm_name`
- `match_score`
- `match_method`
- `distance_meters`
- `same_domain` (jah/ei)
- `review_status`

See võimaldab hiljem käsitsi üle vaadata ainult piiripealsed vasted.

---

## 6. Kas nende andmetega saab otsida uusi kliente käibe 100K+ järgi

## Vastus
**Jah, osaliselt saab, aga mitte kogu turu ulatuses, kui kasutada ainult PRH open data API-t.**

### Töökindel kasutusjuht
1. Võta PRH-st ettevõtete baasnimekiri vastava tegevusala või piirkonna järgi.
2. Seo need OSM-iga, et saada paremad kontaktid, nähtavus ja geokinnitus.
3. Küsi PRH XBRL API-st digitaalsed finantsaruanded nende ettevõtete jaoks, kellel need olemas on.
4. Arvuta käibefilter, näiteks:
   - `revenue >= 100000`
5. Tõsta need ettevõtted lead-score'i põhjal ettepoole.

### Mis töötab hästi
- ettevõtte nimekirja moodustamine,
- tegevusala ja asukoha põhine sõelumine,
- käibeläve rakendamine seal, kus XBRL aruanne on olemas,
- nähtava kohaloleku ja kontaktivihjete lisamine OSM-ist.

### Mis ei tööta hästi
- kogu Soome ettevõtlusmaastiku katmine ainult PRH open data abil,
- kõigi ettevõtete käibe tuletamine,
- väga täpne B2B prospecting ilma lisarikastuseta.

### Praktiline järeldus
**Käive 100K+ filter on hea kui „hard positive signal”, aga halb kui universaalne välistusfilter.**

Teisisõnu:
- kui PRH XBRL ütleb, et käive on üle 100K, võib seda usaldada,
- kui PRH XBRL andmed puuduvad, ei tohi järeldada, et ettevõte jääb alla 100K.

---

## 7. Kas nende andmetega saab otsida uusi kliente töötajate arvu järgi

## Vastus
**Ainult PRH + OSM põhjal pigem mitte usaldusväärselt.**

### Miks
- PRH basic details API ei anna töötajate arvu standardväljana,
- PRH XBRL-is võib töötajatega seotud infot mõnikord leiduda lisades või aruande muudes osades, kuid see ei ole sama katvuse ja kasutuslihtsusega kui käive,
- OSM-ist ei saa töötajate arvu sisuliselt üldse.

### Mida saab siiski teha
- kasutada töötajate arvu asemel asendusmõõdikuid:
  - käive,
  - mitme asukohaga olemasolu,
  - suurem geograafiline jalajälg OSM-is,
  - eraldi veebileht ja kontaktkanalid,
  - registriaktiivsus,
  - tegevusala.

### Praktiline järeldus
Kui töötajate arv on kriitiline filtreerimiskriteerium, on vaja vähemalt ühte lisallikat, näiteks:
- kommertsandmeallikas,
- ettevõtte enda veebist parsitud info,
- muu registri- või krediidiinfo teenus.

---

## 8. Soovituslik prospecting pipeline

```mermaid
flowchart TD
    A[PRH YTJ ettevõtted] --> B[Normaliseeri nimed ja aadressid]
    B --> C[Seo OSM objektidega]
    C --> D[Lisa kontakti- ja geovihjed]
    A --> E[PRH XBRL finantsaruanded]
    E --> F[Arvuta käibe signaal]
    D --> G[Lead scoring]
    F --> G[Lead scoring]
    G --> H[Manual review piiripealsetele vastetele]
    H --> I[Müügitöö nimekiri]
```

### Lead scoring näide
Ettevõtte lõplikule skoorile võiks anda punkte nii:
- +40 punkti: PRH tegevusala sobib sihtturuga
- +25 punkti: PRH XBRL järgi käive >= 100K
- +10 punkti: OSM-is olemas veebileht
- +10 punkti: OSM-is olemas telefon või e-post
- +10 punkti: geograafiline vaste kinnitatud
- +5 punkti: ettevõttel on rohkem kui üks leitav asukoht või nähtav suurem kohalolu

See on praktiliselt tugevam kui binaarne „jah/ei” filter.

---

## 9. Soovituslik arhitektuur

### Minimaalne tasuta lahendus
- PRH YTJ basic details API
- PRH registered notifications API
- PRH XBRL API
- Geofabrik Soome OSM `.osm.pbf`
- aadresside geokodeerimine
- oma matchingu ja scoringu loogika

**Sobib:** uurimistööks, piloodiks, eelsõelaks.

### Töökindel tootmislahendus
- PRH API-d registri- ja finantsbaasiks
- OSM kontakti- ja geokihiks
- lisaks kommertsandmeallikas käibe/töötajate arvu katvuse parandamiseks
- CRM või outbound stack lõppkasutuseks

**Sobib:** päris müügitoru ehitamiseks.

---

## 10. Riskid ja tähelepanekud

### Andmekvaliteedi riskid
- OSM kirjed võivad olla vananenud või puudulikud,
- PRH website väli ei pruugi olla kõigil täidetud,
- nimekujud võivad erineda,
- XBRL katvus on piiratud.

### Matching riskid
- sama nimega ettevõtted eri linnades,
- sama ettevõtte mitu asukohta,
- frantsiisid ja kaubamärgid, mis ei kattu juriidilise nimega.

### Ärikasutuse riskid
- prospectingu jaoks ei tohiks teha otsuseid ainult ühe nõrga vaste alusel,
- turundus- ja kontaktikasutuses tuleb kontrollida kohalikke õigusnõudeid ning GDPR/ePrivacy reegleid,
- automaatse skoori peale tasub jätta vähemalt piiripealsete juhtude käsitsi kontroll.

---

## 11. Lõplik soovitus

### Kui eesmärk on „leia Soomest uued ettevõttekliendid”
Siis **PRH + OSM on väga hea algkiht**.

### Kui eesmärk on „leia Soomest uued ettevõttekliendid käibega 100K+”
Siis **PRH + OSM on kasutatav, kuid osalise katvusega**.

### Kui eesmärk on „leia Soomest uued ettevõttekliendid töötajate arvu järgi”
Siis **PRH + OSM üksi ei ole piisav**.

### Kõige mõistlikum teostus
1. kasuta PRH-d juriidilise ja finantsilise alusena,
2. kasuta OSM-i geograafilise ja kontaktirikkuse kihina,
3. kasuta käivet positiivse signaalina seal, kus XBRL olemas,
4. ära kasuta XBRL puudumist negatiivse filtrina,
5. töötajate arvu jaoks lisa kolmas andmeallikas.

---

## 12. Soovitus järgmisteks sammudeks

### Variant A, kiire pilot
- vali 1 või 2 tegevusala,
- tõmba PRH-st ettevõtted,
- seo OSM-iga,
- lisa käibefilter seal, kus võimalik,
- vaata 200 kuni 500 ettevõtte valimit.

### Variant B, tootmiskõlblik MVP
- tee automaatne ETL PRH ja OSM jaoks,
- salvesta sidumistulemus oma andmebaasi,
- lisa lead scoring,
- ekspordi müüginimekirjad CRM-i või CSV-na.

### Variant C, kõrge katvusega süsteem
- lisa kommertsandmeallikas töötajate arvu ja laiema finantskatvuse jaoks,
- tee duplikaatide eemaldus ja kontrollitud entity resolution,
- lisa jooksev monitooring registrimuudatustele.

---

## Allikad
- PRH open data info: https://avoindata.prh.fi/en/info/swagger-ui
- PRH YTJ API: https://avoindata.prh.fi/en/ytj/swagger-ui
- PRH registered notices API: https://avoindata.prh.fi/en/krek/swagger-ui
- PRH XBRL API: https://avoindata.prh.fi/en/xbrl/swagger-ui
- PRH SBR taksonoomia ja juhend: https://www.avoindata.fi/data/en_GB/dataset/sbr-taksonomia-osakeyhtioiden-ja-saatioiden-paivitykset
- Geofabrik Finland extract: https://download.geofabrik.de/europe/finland.html
