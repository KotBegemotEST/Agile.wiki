### **Tunni eesmärk:**

Eesmärk on tutvuda erinevate tarkvaraarendusmeetoditega: **iteratiivse** ja **inkrementaalse** lähenemise ning **Waterfall** meetodiga.

# **Teoreetiline Osa:**

![image.png](attachment:8c2e117c-2def-482e-ad75-0d8571489134:1cb1020b-9f7c-45b4-925e-d93602d3a566.png)

### **Iteratiivne lähenemine**

Iteratiivne lähenemine tähendab tarkvaraarenduse tsüklilist kordamist. Selle meetodi puhul jagatakse projekt väikesteks osadeks ja iga osa arendatakse mitu korda, iga kord täiendades ja parandades varasemat versiooni.

**Näide:**

- Kujutage ette, et ehitate maja ja alustate väikese mudeliga. Pärast iga kordust täiustate mudelit, lisades uusi detaile ja parandades eelmist.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/84a04aa0-102e-4c20-8883-4028e8b2e888/image.png)

### **Millal kasutada iteratiivset mudelit? (When to Use the Iterative Model)**

- Kui nõuded on selgelt määratletud ja hõlpsasti mõistetavad.
- Kui tarkvararakendus on suuremahuline.
- Kui tulevikus on oodata muudatusi.

### **Iteratiivse mudeli eelised (Advantages of Iterative Model)**

- Testimine ja silumine on väiksemate iteratsioonide puhul lihtne.
- Võimaldab planeerida paralleelseid arendustegevusi.
- Sobib hästi projektidele, kus vajadused muutuvad.
- Iteratsioonide käigus tuvastatakse ja lahendatakse riske.
- Dokumentatsioonile kulub vähem aega, disainile rohkem.

### Iteratiivse lähenemise eelised:

- Võimaldab pidevalt hinnata ja täiustada.
- Annab varakult tagasisidet.
- Vähendab suuremaid riske, sest probleeme avastatakse varajases faasis.

### 

## 🧪 **Ülesanne: Ehita samm-sammult "Mini Kalkulaator" iteratiivse meetodi järgi**

### **Iteratsioon 1 – Lihtne liitmine**

- Kirjuta programm, mis küsib kasutajalt kaks arvu ja tagastab nende summa.
- Näita tulemust kasutajale.

⏱️ **Aeg:** 10–15 min

📋 **Testimine:**

- Kontrolli käsitsi erinevaid kombinatsioone:
    - 2 + 3 → 5
    - 1 + 4 → 3
    - 0 + 0 → 0
- Kas tulemused on ootuspärased?

### 🔹 **Iteratsioon 2 – Rohkem tehteid**

- Lisa lahutamine, korrutamine ja jagamine.
- Loo valikumenüü (1. liida, 2. lahuta, 3. korruta, 4. jaga).
- Testi, et kõik töötab.

⏱️ **Aeg:** 10–15 min

📋 **Testimine:**

- Kontrolli vähemalt 1 näide iga tehtetüübi kohta.
- Testi jagamist täisarvudega ja murdarvudega.
- Kirjelda, kas mõni tulemus oli ootamatu.

### 🔹 **Iteratsioon 3 – Sisendi valideerimine**

- Kontrolli, et kasutaja sisestab numbreid.
- Väldi jagamist nulliga (ära lase jagada 0-ga).

⏱️ **Aeg:** 10–15 min

📋 **Testimine:**

- Sisesta täht või tühi väärtus → programm ei tohi kokku joosta.
- Proovi jagada nulliga → programm peab veateate andma.
- Testi, kas kõik varasemad tehtefunktsioonid töötavad endiselt (regressioonitest).

### 🔹 **Iteratsioon 4 – Loogiline täiendus**

- Lisa funktsioon “Kuva eelmine tulemus” või loo loend kõigist arvutustest.
- Võimalus kuvada eelmine arvutus või kogu ajalugu.

⏱️ **Aeg:** 10–15 min

📋 **Testimine:**

- Tee mitu arvutust järjest ja vaata, kas ajalugu salvestub õigesti.
- Kontrolli, kas funktsioon "Kuva eelmine tulemus" tagastab õige väärtuse.
- Testi kõik tehted uuesti (kas süsteem jäi stabiilseks).

### **Mis on inkrementaalne protsessimudel? (What is the Incremental Process Model?)**

![image.png](attachment:056289d1-240f-452f-8ec7-da8a3756b4f2:image.png)

Inkrementaalne protsessimudel tähendab esmalt lihtsa süsteemi loomist mõne põhifunktsiooni alusel, mis seejärel kliendile tarnitakse. Pärast seda arendatakse ja tarnitakse järjestikku täiendavaid versioone kuni lõpliku süsteemi valmimiseni.

### **Inkrementaalse mudeli etapid (Phases of Incremental Model)**

1. **Nõuete analüüs (Requirement analysis):** Igas etapis koostatakse plaan ainult järgmise versiooni jaoks, mitte pikaajalise projekti jaoks. See võimaldab vajadusel paindlikke muudatusi kliendi soovide alusel.
2. **Disain ja arendus (Design & Development):** Arendustiim alustab esmalt põhifunktsioonidest, mida saab iseseisvalt kasutada. Kui need on valmis, lisatakse järgnevates versioonides uued funktsioonid. Tavaliselt kasutatakse arenduses iteratiivset "Waterfall" mudelit.
3. **Rakendamine ja testimine (Deployment and Testing):** Pärast nõuete kogumist jagatakse nõuded versioonideks, alustades versioonist 1. Iga järgmine versioon ehitatakse ja testitakse ning paigaldatakse kliendi keskkonda.
4. **Lõplik rakendamine (Implementation):** Viimane versioon tarnitakse ja rakendatakse lõplikult kliendi juures.

**Näide:**

- Maja ehitamisel alustate vundamendist, seejärel lisate seinad, katused jne, kuni maja on täielikult valmis.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/d0af5d3d-22e5-457a-ab19-5d6d2c611f32/image.png)

### **Inkrementaalse mudeli tüübid (Types of Incremental Model)**

1. **Järkjärguline tarnemudel (Staged Delivery Model):** Projekt arendatakse osade kaupa, kusjuures iga osa tarnitakse eraldi.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/8e059f36-f99f-4a57-893a-a2eb55d71916/image.png)

1. **Paralleelarendusmudel (Parallel Development Model):** Erinevad alamkomponendid arendatakse samaaegselt. Kui ressursse on piisavalt, võib see vähendada arendusele kuluvat aega ja kiirendada turule jõudmise aega (TTM – Time to Market).

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/80b7180c-b742-4a41-83ac-62e42ca992fe/image.png)

### **Millal kasutada inkrementaalset protsessimudelit? (When to Use the Incremental Process Model)**

- Sobib, kui projekt vajab kiiret rahastamist, sisaldab riske, keerulist programmi või kui on vajalik varajane kasu realiseerimine.
- Kui nõuded on eelnevalt teada.
- Kui projektidel on pikk arendusperiood või kasutatakse uusi tehnoloogiaid.
- Tõhus vigade vähendamisel, kuna põhifunktsioone testitakse algusest peale.
- Algne tarnimiskulu on madalam ja ressursse saab jaotada järk-järgult.
- Vajab head planeerimist ja disaini, kuid kogu kulu ei ole väiksem.

### **Inkrementaalse protsessimudeli omadused (Characteristics of Incremental Process Model)**

- Süsteemi arendamine jaotatakse väiksemateks projektideks.
- Lõpliku süsteemi loomiseks ehitatakse osasüsteemid järk-järgult.
- Eelistatakse prioriteetsete nõuete täitmist.
- Iga inkrementaalse osa nõuded külmutatakse, kui need on määratletud.

### **Inkrementaalse protsessimudeli eelised (Advantages of Incremental Process Model)**

- Kiire tarkvara valmimine.
- Kliendil on selge ülevaade projekti edenemisest.
- Muudatuste tegemine on lihtsam.
- Pakub riskihalduse tuge, kuna versioone testitakse iteratsioonide kaudu.
- Kriteeriumide ja ulatuse kohandamine on paindlik ja odavam.
- Vigade tuvastamine on lihtsam ja üldiselt on mudel kuluefektiivsem.

### **Inkrementaalse protsessimudeli puudused (Disadvantages of Incremental Process Model)**

- Vajab head meeskonda ja korralikku planeerimist.
- Korduvad iteratsioonid võivad suurendada kulusid.
- Probleeme võib tekkida süsteemi disainis, kui kõik nõuded pole algusest peale selged.
- Iga iteratsioon on iseseisev ja ei pruugi järgmiseks etapiks sujuvalt üle minna.
- Vea parandamine ühes komponendis võib nõuda korduvaid parandusi ka teistes osades, mis nõuab aega ja vaeva.

## 🏥 **Praktiline Ülesanne – Haigla Patsientide Haldussüsteem (Incremental Model)**

### 🎯 **Eesmärk:**

Rakendada **inkrementaalset protsessimudelit**, luues samm-sammult käsurearakenduse, mis haldab haigla andmeid (patsiendid, arstid, kohtumised). Igas versioonis lisandub uus funktsionaalsus.

### 🔄 **Inkrement 1 – Patsientide lisamine ja vaatamine**

**Funktsionaalsus:**

- Kasutaja saab:
    - Lisada patsiendi nimekirja (nimi, vanus).
    - Vaadata kõiki patsiente.

📌 *Märkus: Andmed salvestatakse lihtsasse loendisse.*

🎓 *Eesmärk: töötab iseseisvalt, nagu lihtne registreerimissüsteem.*

### 🔄 **Inkrement 2 – Arstide lisamine ja vaatamine**

**Funktsionaalsus:**

- Kasutaja saab:
    - Lisada arsti (nimi, eriala).
    - Vaadata arstide nimekirja.

📌 *Patsiendi ja arsti info on eraldi hallatav.*

🎓 *Eesmärk: Süsteem on laienenud, kuid varasem osa töötab endiselt.*

### 🔄 **Inkrement 3 – Kohtumiste haldamine**

**Funktsionaalsus:**

- Kasutaja saab:
    - Luua kohtumise, valides patsiendi ja arsti.
    - Vaadata kõiki kohtumisi.

📌 *Kohtumised seovad kahte eelnevalt loodud osa.*

🎓 *Eesmärk: Funktsioonid on seotud, loogika keerukam.*

### 🔄 **Inkrement 4 – Ekspordi võimalus (valikuline)**

**Funktsionaalsus:**

- Salvesta kõik andmed .txt faili.
- Võimalus laadida failist andmed uuesti.

📌 *See osa sobib lisatööna või neile, kes lõpetavad kiiremini.*

### **Waterfall meetod:**

Waterfall ehk „kose“ meetod on traditsiooniline tarkvaraarendusmeetod, kus kogu projekt liigub lineaarselt ühest etapist teise, alustades nõuete kogumisest, edasi projekteerimiseni, seejärel arenduse, testimise ja lõpuks juurutamiseni. Kui üks etapp on lõpetatud, ei saa tagasi minna eelmisesse etappi.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/f220dc88-409d-45a3-b7f2-83e4644b7bd0/image.png)

**Näide:**

- Kujutage ette, et teil on maja plaan ja alustate ehitust täpselt nende juhiste järgi, liikudes ühest sammust teise ilma tagasivõimaluseta.

### **Waterfall metoodika etapid (Stages of the Waterfall Methodology)**

1. **Nõuded (Requirements):** Määratakse, mida süsteem peab tegema ja mis on projekti ulatus. Selles etapis määratakse kindlaks vajalikud ressursid, iga meeskonnaliikme roll ja projekti ajakava.
2. **Disain (Design):** Pärast nõuete kogumist hakatakse arendama lahendusi, mis vastavad seatud nõuetele. Siin määratakse projektis vajalikud täpsed ülesanded ja tarnitavad tooted, olgu need tarkvaralised või füüsilised.
3. **Teostus (Implementation):** Kui disain on kinnitatud, antakse arendajatele edasi spetsifikatsioonid, et alustada arendamist. Siin koostatakse plaan, kogutakse vajalikud andmed ja jaotatakse ülesanded meeskonnaliikmete vahel.
4. **Kinnitamine (Verification):** Pärast arenduse lõppu algab kvaliteedikontroll, kus testitakse kõiki kasutusstsenaariume, et tagada tarkvara kasutuskõlblikkus.
5. **Hooldus (Maintenance):** Pärast toote turuletoomist võivad kliendid teada anda võimalikest probleemidest. Meeskond lahendab need probleemid ja pakub uusi tarkvaraversioone.
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/43105aeb-d35c-4fcb-a7e7-0c8fcb868e03/04170c44-b52d-4977-aa14-63f42b241148.png)
    

### **Waterfall metoodika eelised (Benefits of the Waterfall Methodology)**

- **Selge projektistruktuur:** Täpne projektiplaan tagab, et lõppeesmärk on selgelt nähtav ja kõigile arusaadav.
- **Fikseeritud kulud:** Projektiga seotud aeg ja kulud on alguses kindlaks määratud.
- **Lihtne jälgimine:** Projekti edenemist on lihtne jälgida ja hallata näiteks Gantt diagrammis.
- **Korduv protsess:** Kui projekt on edukas, saab seda mudelit kasutada uuesti sarnaste nõuetega projektide jaoks.
- **Ülevaatlik projektidokumentatsioon:** Waterfall metoodika annab täieliku projektikäsitluse, mis pakub ajaloolise ülevaate.
- **Parendatud riskijuhtimine:** Algne planeerimine aitab vähendada riske, kuna võimalikud disainiprobleemid avastatakse enne koodi kirjutamist.
- **Täpsustatud vastutus ja vastutus:** Igal etapil on selged eesmärgid ja tähtajad, mis soodustavad vastutustundlikkust.
- **Täpselt juhitud täitmine vähemkogenud meeskondadele:** Waterfall võimaldab vähemkogenud liikmetel järgida konkreetseid juhiseid.
- **Vähem viivitusi täiendavate nõuete tõttu:** Kuna nõuded on alguses kindlaks määratud, ei ole võimalust täiendavateks nõueteks projekti käigus.

### **Waterfall metoodika piirangud (Limitations of the Waterfall Methodology)**

- **Pikemad tarnetähtajad:** Toote lõpptarne võib venida, kuna etappe tuleb järgida kindlas järjestuses.
- **Piiratud paindlikkus innovatsiooniks:** Ootamatud muudatused võivad projekti tagasi lükata.
- **Piiratud kliendi tagasiside võimalused:** Kui nõuete faas on lõppenud, on kliendi võimalus sekkuda piiratud.
- **Rohkem nõudmisi:** Kuna kliendi tagasiside ei ole protsessi ajal aktiivne, võivad pärast lansseerimist esineda palju muutmissoove.
- **Tähtaegade nihkumine:** Kui ühes etapis esineb tõrkeid, võib projekt seiskuda, kuni probleem on lahendatud.

---

## **Waterfall meetod:**

Järjestikune Ehitus:

- Nõuete kogumine: Suuruse, tubade, materjalide määratlemine.
- Projekteerimine: Plaanide ja jooniste väljatöötamine.
- Ehitus: Maja ehitamine vastavalt plaanile.
- Kontroll: Maja inspekteerimine nõuetele vastavuse osas.
- Üleandmine: Maja üleandmine tellijale.

## **Iteratiivne Mudel:**

**Tsükliline Ehitus:**

- Plaan ja prototüüp: Üldise plaani ja maja maketi loomine idee hindamiseks.
- Iteratsioon 1: Vundamendi ja karkassi püstitamine, esmane inspektsioon ja tagasiside.
- Iteratsioon 2: Sisemiste viimistlustööde tegemine, akende ja uste paigaldamine, teisene inspektsioon, tagasiside ja kohandused.
- Iteratsioon 3: Lõppviimistlus, maastikukujundus, lõplik inspektsioon ja puuduste kõrvaldamine.

## Inkrementaalne Mudel Majade Ehitamisel:

- **Esimene inkrement (Vundament ja karkass):**
    - Esimeses etapis ehitatakse vundament ja karkass, mis moodustavad maja põhistruktuuri. See annab tellijale ülevaate hoone suurusest ja esialgsest vormist. Kliendi tagasiside kogumine on samuti oluline, et kinnitada põhiline struktuur enne edasist ehitust.
- **Teine inkrement (Katus ja seinad):**
    - Järgmisena lisatakse katus ja välisseinad, mis annavad hoonele täiuslikuma kuju ja kaitsevad seda ilmastikutingimuste eest. Selle inkrementaalse sammuga saab tellija paremini visualiseerida hoone välisilmet ja teha vajadusel väiksemaid kohandusi.
- **Kolmas inkrement (Siseviimistlus ja kommunikatsioonid):**
    - Kolmandas etapis paigaldatakse elektri-, vee- ja ventilatsioonisüsteemid ning tehakse esmane siseviimistlus (põrandad, seinad, laed). Siin saab klient juba mõnda ruumi kasutada ja testida kodu funktsionaalsust, andes vajadusel tagasisidet.
- **Neljas inkrement (Lõppviimistlus ja välialad):**
    - Lõppviimistluse etapis viiakse läbi kõik ülejäänud viimistlustööd ning tehakse välialade haljastus ja teed. Viimased puudused parandatakse ja maja valmistatakse lõplikuks üleandmiseks tellijale.

# Ülesanne:

Valige suvaline reaalne projekt (mis ei ole seotud ehitusega) ja illustreerige, kuidas see areneks vastavalt kosemudel, inkrementaalsele ja iteratiivsele lähenemisele. Kirjeldage iga lähenemisviisi puhul projekti peamisi etappe ja rakendamise eripärasid, kasutades iga meetodi kohta ühte või kaht lauset.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/6605c1bd-6614-4c73-a428-947ec2fe6a61/a778ca9a-2c7b-4e19-bbf0-0e240c88aee1/image.png)

# **Praktiline Osa – Arenduskeskkonna seadistamine ja esimene projekt**

### **Projekt: Konsolil töötav Ülesannete Haldur**

**Eesmärk:** Näidata Waterfall meetodi etappe, luues lihtsa ülesannete halduri rakenduse, mis töötab käsureal.

---

### **Etapp 1: Nõuded (Requirements)**

- **Nõuded:** Luua rakendus, kus kasutaja saab:
    - Lisada ülesande.
    - Vaadata ülesannete nimekirja.
    - Kustutada ülesande.
    - Välja minna programmist.
- **Täiendavad nõuded:** Ülesanded salvestatakse lihtsasse stringide nimekirja.

---

### **Etapp 2: Disain (Design)**

- **Programmi struktuur:**
    - Luuakse funktsioonid add_task, view_tasks, delete_task ja exit_program.
    - Funktsioonid töötavad ülemaailmse `tasks` nimekirjaga.

---

### **Etapp 3: Teostus (Implementation)**

Siin on rakenduse kood:

```python
# Ülesannete hoidmiseks globaalne nimekiri
tasks = []

def add_task():
    task = input("Sisesta ülesanne: ")
    tasks.append(task)
    print("Ülesanne lisatud.")

def view_tasks():
    if not tasks:
        print("Ülesannete nimekiri on tühi.")
    else:
        print("Ülesannete nimekiri:")
        for i, task in enumerate(tasks, start=1):
            print(f"{i}. {task}")

def delete_task():
    view_tasks()
    if tasks:
        try:
            task_num = int(input("Sisesta kustutatava ülesande number: "))
            if 1 <= task_num <= len(tasks):
                removed_task = tasks.pop(task_num - 1)
                print(f"Ülesanne '{removed_task}' kustutatud.")
            else:
                print("Vale ülesande number.")
        except ValueError:
            print("Sisesta palun numbriline väärtus.")

def exit_program():
    print("Programmist väljumine.")
    exit()

def main():
    while True:
        print("\nMenüü:")
        print("1. Lisa ülesanne")
        print("2. Vaata ülesandeid")
        print("3. Kustuta ülesanne")
        print("4. Välju")

        choice = input("Vali tegevus (1-4): ")

        if choice == '1':
            add_task()
        elif choice == '2':
            view_tasks()
        elif choice == '3':
            delete_task()
        elif choice == '4':
            exit_program()
        else:
            print("Vale valik, proovi uuesti.")

if __name__ == "__main__":
    main()

```

---

### **Etapp 4: Kinnitus (Verification)**

Pärast koodi kirjutamist saab testida järgmisi stsenaariume:

1. **Ülesande lisamine** — kontrollida, kas ülesanne lisandub õigesti.
2. **Ülesannete vaatamine** — veenduda, et ülesanded kuvatakse lisamise järjekorras.
3. **Ülesande kustutamine** — kontrollida, et kustutatakse õige ülesanne.
4. **Programmist väljumine** — veenduda, et programm suletakse korralikult.

---

### **Etapp 5: Hooldus (Maintenance)**

Pärast rakenduse valmimist võib arutada võimalikke täiustusi:

- Lisada ülesannete salvestamine faili.
- Rakendada ülesannete muutmise võimalus.
- Lisada ülesannete prioriteedid või tähtajad.

🔄 **Uued nõuded on saabunud!**

Klient soovib nüüd, et iga ülesanne oleksel "staatus" (*tegemata* või *tehtud*) ja et oleks võimalik märkida ülesanne tehtuks.

❓ Kas praeguse koodi struktuuri saab lihtsalt muuta? Mis tuleb ümber teha?

🎯 Tee muudatused ja selgita, miks see on keeruline, kui kasutada Waterfall metoodikat.

### Allikad:

https://www.geeksforgeeks.org/software-engineering-incremental-process-model/

https://www.javatpoint.com/software-engineering-iterative-model

https://www.atlassian.com/agile/project-management/waterfall-methodology