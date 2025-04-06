### **Tunni eesmärk:**

Eesmärk on tutvuda erinevate tarkvaraarendusmeetoditega: **iteratiivse** ja **inkrementaalse** lähenemise ning **Waterfall** meetodiga.

---

# **Teoreetiline Osa**

## Iteratiivne lähenemine

Iteratiivne lähenemine tähendab tarkvaraarenduse tsüklilist kordamist. Selle meetodi puhul jagatakse projekt väikesteks osadeks ja iga osa arendatakse mitu korda, iga kord täiendades ja parandades varasemat versiooni.

**Näide:** kujutage ette, et ehitate maja ja alustate väikese mudeliga. Pärast iga kordust täiustate mudelit, lisades uusi detaile ja parandades eelmist.

### Millal kasutada iteratiivset mudelit
- Kui nõuded on selgelt määratletud ja hõlpsasti mõistetavad.
- Kui tarkvararakendus on suuremahuline.
- Kui tulevikus on oodata muudatusi.

### Iteratiivse mudeli eelised
- Testimine ja silumine on väiksemate iteratsioonide puhul lihtne.
- Võimaldab planeerida paralleelseid arendustegevusi.
- Sobib projektidele, kus vajadused muutuvad.
- Tuvastab ja lahendab riske varakult.

---

## 🧪 Ülesanne: Mini Kalkulaator (Iteratiivne)

### Iteratsioon 1 – Liitmine
- Küsib kasutajalt kaks arvu, tagastab summa.

### Iteratsioon 2 – Teised tehted
- Lisa lahutamine, korrutamine, jagamine + menüü.

### Iteratsioon 3 – Sisendi valideerimine
- Kontrolli, et sisestatakse arvud.
- Väldi 0-ga jagamist.

### Iteratsioon 4 – Ajalugu
- Salvesta arvutused, näita eelmine tulemus või kogu ajalugu.

---

## Inkrementaalne protsessimudel

Inkrementaalne mudel loob esmalt lihtsa süsteemi ja lisab funktsioone iteratiivselt. Iga inkrement täiustab toodet ja tarnitakse kliendile.

### Etapid
1. Nõuete analüüs
2. Disain ja arendus
3. Rakendamine ja testimine
4. Lõplik rakendamine

### Näide: maja ehitus
- Vundament, siis seinad, siis katus jne.

### Tüübid
- Järkjärguline tarnemudel
- Paralleelarendusmudel

---

## 🏥 Ülesanne: Haigla Haldussüsteem (Incremental)

### Inkrement 1: Patsientide lisamine ja vaatamine

### Inkrement 2: Arstide lisamine ja vaatamine

### Inkrement 3: Kohtumiste loomine ja vaatamine

### Inkrement 4 (valikuline): Salvesta/Lae andmed failist

---

## Waterfall meetod

Waterfall ehk „kose“ meetod on lineaarne, kus iga etapp on järgmine samm ja tagasiminekut pole.

### Etapid
1. Nõuded
2. Disain
3. Teostus
4. Kinnitus
5. Hooldus

### Eelised
- Selge projektistruktuur
- Fikseeritud kulud
- Hästi dokumenteeritud

### Piirangud
- Paindumatu
- Hiline tagasiside
- Muudatuste keerukus

### Näide: maja ehitus range plaani järgi

---

## ✍️ Ülesanne: Võrdlus

Vali reaalne projekt ja kirjelda:
- Kuidas see toimiks Waterfall-lähenemisel?
- Kuidas see toimiks iteratiivselt?
- Kuidas see toimiks inkrementaalselt?

---

## 🚀 Praktiline projekt: Ülesannete haldur (Waterfall)

### Etapp 1: Nõuded
- Lisa, vaata, kustuta ülesanne.

### Etapp 2: Disain
- Funktsioonid `add_task`, `view_tasks`, `delete_task`, `exit_program`

### Etapp 3: Teostus
- Python-kood, mis töötab konsoolis.

### Etapp 4: Kinnitus
- Testi ülesande lisamist, vaatamist, kustutamist, väljumist.

### Etapp 5: Hooldus
- Salvestamine faili, staatuse lisamine („tehtud“ / „tegemata“), prioriteedid

🔄 **Uued nõuded!** – lisada staatuse märkimine
- Miks see on keeruline Waterfall puhul?
- Millised muudatused on vajalikud?

---

### Allikad:
- https://www.geeksforgeeks.org/software-engineering-incremental-process-model/
- https://www.javatpoint.com/software-engineering-iterative-model
- https://www.atlassian.com/agile/project-management/waterfall-methodology