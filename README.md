# 🎙️ ZoltanLabs – Voice PLU Assistant
### Hangvezérelt termékkeresés és azonosítók visszajelzése

## 1. A fejlesztés célja

A ZoltanLabs PLU/EAN kereső következő fejlesztési lépése egy hangvezérelt keresési funkció megvalósítása.

A cél egy olyan egyszerű, gyors és kényelmes asszisztens létrehozása, amely lehetővé teszi, hogy a felhasználó gépelés nélkül, hangutasítással keressen termékeket, az alkalmazás pedig hangosan visszajelezze a hozzájuk tartozó PLU-kódot vagy EAN-számot.

A funkció elsősorban a kiskereskedelmi munkavégzést támogatja, ahol a gyors termékazonosítás jelentős időmegtakarítást jelenthet.

## 2. Működési alapelv

A hangvezérlés két elkülönülő folyamatból áll:

**A) Hangalapú keresés**

- A felhasználó egy gomb megnyomásával aktiválja a mikrofont.
- Az alkalmazás meghallgatja a felhasználó által kimondott terméknevet.
- A felismert beszédet szöveggé alakítja.
- A keresés kizárólag a termékek megnevezése alapján történik.
- PLU- vagy EAN-számot hangutasításként nem fogad el.

**B) Hangos visszajelzés**

A sikeres keresést követően az alkalmazás hangosan felolvassa a termékhez tartozó azonosítót.

A visszajelzés kizárólag:
- PLU-kód, vagy
- EAN / cikkszám.

A termék megnevezését az alkalmazás nem olvassa fel.

## 3. Működési példa

| Felhasználói művelet | Alkalmazás válasza |
|---|---|
| Gomb megnyomása | Mikrofon aktiválása |
| „Banán” bemondása | Termék keresése |
| Találat: Banán | „PLU egy” |
| „Citrom” bemondása | Termék keresése |
| Találat: Citrom | „PLU négy nulla három három” |

## 4. Fontos fejlesztési követelmények

- **Manuális aktiválás:** a mikrofon kizárólag gombnyomásra induljon el.
- **Nincs folyamatos figyelés:** az alkalmazás ne hallgassa folyamatosan a környezetet.
- **Terméknév-alapú keresés:** a hangfelismerés eredménye kizárólag terméknévként használható.
- **Azonosító-alapú visszajelzés:** csak PLU- vagy EAN-szám hangozhat el.
- **Gyors válasz:** a keresés és a hangos visszajelzés közötti idő legyen minimális.
- **Magyar nyelv:** a beszédfelismerés és a hangos visszajelzés magyar nyelven működjön.
- **Hibakezelés:** sikertelen beszédfelismerés vagy nem létező termék esetén az alkalmazás adjon egyértelmű visszajelzést.

## 5. Különleges esetek kezelése

**Több találat esetén:**

Ha a bemondott terméknév több terméket is eredményez, az alkalmazás ne válasszon találomra. Kérje a keresés pontosítását.

**PLU nélküli termék esetén:**

Az alkalmazás az EAN/cikkszámot olvassa fel.

**Nem felismerhető hangutasítás esetén:**

Az alkalmazás jelezze, hogy nem sikerült felismerni a termék nevét, és tegye lehetővé az újrapróbálkozást.

## 6. Fejlesztési irány

A hangvezérelt asszisztens a meglévő PLU/EAN adatbázisra épül.

Nem igényel külön termékadatbázist, hanem a már meglévő termék–azonosító kapcsolatokat használja fel.

A fejlesztés célja nem egy általános hangasszisztens létrehozása, hanem egy célzott, egyszerű és hatékony munkaeszköz megvalósítása.

---

**ZoltanLabs | Voice PLU Assistant**

*Kevesebb keresgélés. Gyorsabb azonosítás. Egyszerűbb munkavégzés.*
