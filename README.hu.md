[🇬🇧 English](README.md) · 🇭🇺 Magyar

# EVAPP – Egyéni vállalkozás App

> Telepíthető, offline is működő rendeléskövető és könyvelő segéd egyéni vállalkozóknak:
> rendelésnapló (több tétellel), kiadások, haszon, árukészlet és NAV bevételi kimutatás.

Az EVAPP bárkinek ingyen használható: megosztod a linket vagy a QR-kódot, a másik ember
megnyitja, és telepíti a saját telefonjára. **Nem kell regisztráció**: az app azonnal indul,
az adatok a telefonon maradnak. Aki több eszközön is használná, a Beállításokban bekapcsolhatja
a **felhős mentést** (e-mail + jelszó); ilyenkor mindenki csak a saját adatait látja
(Supabase sorszintű védelem), és a dokumentumtár is elérhető.

Élő cím: **https://strattila90-hue.github.io/ev-app/** · Letöltési segédlet: `telepitesi-segedlet.png`

## Mit tud

- **Rendelések több tétellel:** egy rendelésbe tetszőleges számú tétel, mindegyiknek saját
  neve, típusa, darabszáma és **saját ára**; az app tételenként és a rendelés végén is összead.
  Tétel hozzáadása: „Újabb tétel hozzáadása” gomb, gyors típusgombok, vagy az árukészletből.
- **Kiadások, fix költségek, havi és éves haszon, órabér.**
- **Naptár** határidőkkel, állapotokkal (megrendelve / elkészült / teljesítve, fizetve).
- **Árukészlet** fotókkal (színfelismerés), **alapanyag-készlet**.
- **NAV bevételi kimutatás** (nyomtatás / PDF / CSV), **cég adatai** dokumentumtárral.
- **Offline is működik**, felhős szinkron több eszköz között.
- Dizájn: szálcsiszolt rozéarany háttér, vaskos, élesen elkülönülő csempék, világos és sötét mód.

## Megosztás

**Menü → Megosztás** (vagy Beállítások → Telepítés és megosztás): itt a link, a **QR-kód**
és a **Megosztás** gomb (Messenger, e-mail, SMS…). A QR-kódot a telefon kamerájával beolvasva
megnyílik az app, majd:

- **Android (Chrome):** menü ⋮ → *Alkalmazás telepítése*
- **iPhone (Safari):** Megosztás gomb → *Főképernyőhöz adás*

## Élesítés (egyszer kell)

1. **Vercel:** vercel.com → Add New → Project → válaszd az `ev-app` repót.
   Framework Preset: **Other**, Build Command és Output Directory üres → **Deploy**.
   Kapsz egy címet, pl. `https://ev-app.vercel.app`.
2. **Supabase** (a `config.js`-ben megadott projekt):
   Authentication → URL Configuration → **Redirect URLs** → add hozzá:
   `https://ev-app.vercel.app/**` (a saját Vercel-címeddel).
   Enélkül a regisztráció megerősítő e-mailje nem az EVAPP-ra vinne vissza.
3. Új Supabase projekt esetén futtasd le a `schema.sql`-t (SQL Editor → Run), és írd a
   projekt címét és **anon / publishable** kulcsát a `config.js`-be.
   Ha a `config.js` üres, az app **helyi módban** fut (felhő nélkül, minden adat csak a telefonon;
   ilyenkor a dokumentumtár nem érhető el).

## Fájlok

| Fájl | Mi ez |
|---|---|
| `index.html` | Felület és kinézet |
| `app.js` | Működés (számítások, szinkron, kimutatás) |
| `config.js` | Supabase címe és kulcsa |
| `sw.js` | Offline működés |
| `manifest.webmanifest`, `*.png` | Telepítés, ikonok |
| `schema.sql` | Adatbázis létrehozása |
| `vercel.json` | Vercel beállítások |

Nincs build lépés, sima statikus oldal.

## Tudnivalók

- A kimutatás nyilvántartás, nem bevallás: a bevallást a könyvelő vagy az ONYA intézi.
- Havonta érdemes JSON mentést letölteni (Beállítások).
- Frissítéskor növeld a `sw.js` elején a `CACHE` verziószámát és az `index.html`
  `evapp-shell` értékét (a kettőnek egyeznie kell az `app.js` `SHELL_OK` ellenőrzésével).

MIT licenc.
