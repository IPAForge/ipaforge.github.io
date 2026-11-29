[← Înapoi la README](../../../README.md) · [Primii pași →](../../getting-started.md)

# Instalarea IPAForge

> **IPAForge este în versiune alpha.** Primele versiuni de test se află pe **[pagina Releases](https://github.com/IPAForge/ipaforge/releases)**, ca pre-lansări. Funcționează, dar te poți aștepta la lucruri neșlefuite, iar dacă ceva nu merge, te rugăm să [raportezi](#problems).

## Descărcare

Descarcă IPAForge de pe **[pagina Releases](https://github.com/IPAForge/ipaforge/releases)** și numai de acolo. Fiecare versiune listează sumele de control SHA-256 ale fișierelor sale în `SHA256SUMS.txt`.

| Calculatorul tău | Fișierul |
|---|---|
| **Mac cu Apple silicon** (M1 și mai noi) | `IPAForge-<version>-mac-arm64.dmg` |
| **Mac cu Intel** | `IPAForge-<version>-mac-x64.dmg` |
| **Windows 10/11** (x64; rulează și pe Windows on Arm) | `IPAForge-<version>-win-x64.exe`, sau `.msi` pentru instalări gestionate |
| **Linux** (x64, arm64) | `IPAForge-<version>-linux-*.AppImage` rulează oriunde; `.deb` și `.rpm` se integrează cu managerul tău de pachete |

Fișierele `.zip`, `.blockmap` și `latest*.yml` sunt pentru actualizările automate; nu ai nevoie de ele.

### Verificarea unei descărcări

Lângă fiecare fișier se află o semnătură, `<file>.sigstore.json`, creată de fluxul de lucru al versiunii cu identitatea sa GitHub: ea dovedește că fișierul a fost construit de fluxul de lucru al acestui depozit pornind de la eticheta versiunii și că nu s-a modificat de atunci. Cu [cosign](https://docs.sigstore.dev/cosign/system_config/installation/):

```sh
cosign verify-blob IPAForge-<version>-mac-arm64.dmg \
  --bundle IPAForge-<version>-mac-arm64.dmg.sigstore.json \
  --certificate-identity "https://github.com/IPAForge/ipaforge/.github/workflows/release.yml@refs/tags/v<version>" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Versiunile până la 0.1.0-alpha.4 au fost create înainte ca depozitul să se mute în organizația IPAForge: pentru ele, identitatea începe cu `https://github.com/SirReaDy/ipaforge/`.

Aplicația pentru macOS este semnată cu certificatul propriu al IPAForge. Pentru a verifica aplicația instalată:

```sh
codesign -d -r- /Applications/IPAForge.app
```

Trebuie să afișeze exact:

```
designated => identifier "io.github.sirready.ipaforge" and certificate root = H"72fc71d719dcb0c2bf3caf939a41d6c3afb1da63"
```

(Amprenta SHA-256 a certificatului este `34:91:A0:2E:C9:E5:2B:B7:A1:70:73:12:BA:B2:91:D8:9B:75:D8:A9:5B:B3:01:F4:50:3A:CB:4D:9D:67:DE:BD`.)

Niciuna dintre verificări nu înlocuiește notarizarea Apple, așa că sistemul tău tot te întreabă înainte de prima deschidere (mai jos).

### Prima deschidere a IPAForge

IPAForge nu este încă notarizat de Apple și nici semnat cu un certificat Windows, așa că sistemul tău te întreabă o dată înainte de a deschide o descărcare nouă.

**macOS**

1. Deschide DMG-ul și trage **IPAForge** în **Applications**.
2. Deschide IPAForge. macOS afișează *"IPAForge" Not Opened*, pentru că Apple nu îl poate verifica. Fă clic pe **Done** (nu pe *Move to Bin*).
3. Deschide **System Settings › Privacy & Security** și derulează până la **Security**. Lângă *"IPAForge" was blocked to protect your Mac*, fă clic pe **Open Anyway**, apoi confirmă cu parola sau cu Touch ID.
4. IPAForge se deschide, iar de atunci se deschide normal. Fiecare versiune nouă descărcată întreabă din nou, o dată.

Din Terminal, `xattr -dr com.apple.quarantine /Applications/IPAForge.app` sare peste pașii 2 și 3.

**Keychain-ul.** Prima dată când te conectezi, macOS întreabă dacă IPAForge poate folosi *IPAForge Safe Storage*, elementul de keychain propriu care protejează Apple ID-urile salvate (Chrome, VS Code și Slack le păstrează pe ale lor la fel). Fă clic pe **Always Allow**. Fiecare versiune IPAForge este semnată cu același certificat IPAForge, așa că actualizările nu mai întreabă. Cu **Deny**, IPAForge funcționează în continuare, dar păstrează Apple ID-urile doar până se închide, iar **Conturi** spune asta.

**Windows.** SmartScreen spune că ți-a protejat PC-ul: fă clic pe **More info › Run anyway**.

**Linux** nu verifică semnăturile; fă AppImage-ul executabil (mai jos).

Începând cu 0.1.0-alpha.4, IPAForge se actualizează singur: vezi [Actualizare și dezinstalare](#updating-and-uninstalling).

## Înainte de a începe

1. **Un Apple ID.** Un cont gratuit funcționează. Folosește un cont a cărui autentificare în doi pași (2FA) poate afișa un cod pe un dispozitiv Apple (iPhone, iPad sau Mac). În prezent, Apple refuză verificarea doar prin SMS pentru aplicațiile terțe.
2. **iPhone-ul sau iPad-ul tău, cu iOS 15 sau mai nou și cu un cod de acces setat**, și un cablu USB care transmite date.
3. **Ce are nevoie calculatorul tău pentru a comunica cu dispozitivul:**

| Sistem | Ce ai nevoie |
|---|---|
| **Windows** | **Apple Devices** din Microsoft Store (sau iTunes de pe apple.com), care instalează Apple Mobile Device Service |
| **macOS** | Nimic în plus |
| **Linux** | `usbmuxd`, de exemplu `sudo apt install usbmuxd` / `sudo dnf install usbmuxd`; pornește când se conectează un dispozitiv |

**Wi-Fi:** după ce un dispozitiv a fost conectat o dată prin cablu, IPAForge poate instala pe el prin Wi-Fi, în aceeași rețea, chiar și fără usbmuxd pornit. Pe macOS, permite ca **IPAForge** să găsească dispozitive din rețeaua locală atunci când ți se cere (System Settings › Privacy & Security › Local Network). Pe Windows, permite IPAForge prin firewall dacă ți se cere.

## Instalare

### Windows
1. Rulează `IPAForge-<version>-win-x64.exe` și urmează programul de instalare (prima dată, **More info › Run anyway**).
2. Pornește IPAForge din meniul Start.

### macOS
1. Deschide `IPAForge-<version>-mac-<arch>.dmg` și trage **IPAForge** în **Applications**.
2. Pornește-l din Applications (prima dată, permite-l așa cum este descris mai sus).

### Linux
- **AppImage:** `chmod +x IPAForge-<version>-linux-*.AppImage`, apoi rulează-l.
- **Debian/Ubuntu:** `sudo apt install ./IPAForge-<version>-linux-amd64.deb`
- **Fedora/openSUSE:** `sudo dnf install ./IPAForge-<version>-linux-x86_64.rpm`

## Prima rulare

Începe cu **Instalare**: îți spune ce trebuie rezolvat mai întâi, un singur lucru pe rând (o configurare ghidată la prima rulare vine într-o versiune viitoare):

1. **Conectează dispozitivul** și atinge **Trust** pe el. Deblochează-l mai întâi.
2. **Developer Mode** (iOS 16 și mai nou): IPAForge face să apară comutatorul în **Settings › Privacy & Security**. Activează-l, iar dispozitivul repornește.
3. **Conectează-te cu Apple ID-ul** și introdu codul afișat pe dispozitivul de încredere.
4. **Alege echipa**, dacă Apple ID-ul tău are mai multe.
5. **Alege ce instalezi:** SideStore, LiveContainer + SideStore sau propriile fișiere `.ipa`.

După instalarea SideStore:
- **Acordă încredere profilului de dezvoltator:** **Settings › General › VPN & Device Management**.
- **Instalează LocalDevVPN** din App Store; SideStore îl folosește pentru a reîmprospăta aplicațiile.
- Deschide SideStore și conectează-te.

IPAForge plasează automat fișierul de asociere (pairing) și certificatul de care are nevoie SideStore.

## Actualizare și dezinstalare

- **Actualizări:** IPAForge caută o versiune nouă la fiecare deschidere.
  - **Aplicația pentru macOS, `.exe`-ul pentru Windows și AppImage-ul se actualizează singure.** Cât timp noua versiune se descarcă și se instalează, IPAForge arată cât de departe a ajuns, apoi se deschide din nou singur, iar **Noutăți** spune ce s-a schimbat. Dacă este offline, se deschide așa cum este și verifică din nou data viitoare. Dacă descărcarea eșuează, poți alege **Încearcă din nou**, poți deschide pagina versiunii sau poți folosi deocamdată versiunea pe care o ai.
  - **Pachetele `.msi`, `.deb` și `.rpm` nu se pot actualiza singure.** IPAForge spune că a apărut o versiune nouă și numește fișierul de descărcat. Instalează-l peste cel existent: Apple ID-urile, aplicațiile și setările rămân.
  - **Fiecare actualizare este verificată înainte de instalare.** Fișierul ei trebuie să poarte semnătura Sigstore pe care fluxul de lucru al versiunilor IPAForge a creat-o pentru acea versiune. Un fișier modificat după lansare sau nepublicat de acesta este refuzat.
  - **Noutăți**, din josul barei laterale, listează modificările fiecărei versiuni. Notele de lansare sunt în engleză.
- **Proxy-uri de companie și serverele tale:** IPAForge are încredere în certificatele în care are încredere sistemul tău, pe lângă ale sale. Dacă firma ta inspectează HTTPS sau rulezi un server anisette cu propria autoritate de certificare, adaugă certificatul acesteia în magazia sistemului (Keychain Access pe macOS, managerul de certificate pe Windows, `/usr/local/share/ca-certificates` pe Linux).
- **Dezinstalare:**
  - **Windows:** Settings › Apps;
  - **macOS:** trage IPAForge în coșul de gunoi;
  - **Linux:** șterge AppImage-ul sau pachetul.
- **Conturile tale salvate** sunt păstrate în keychain-ul sistemului. Deconectează-le în **Gestionare → Conturi** înainte de dezinstalare, dacă vrei să dispară.

## Probleme?

- [Device](../../device.md) explică erorile dispozitivului, iar [Apple Account](../../apple-account.md) explică erorile de conectare. Fiecare mesaj de eroare își indică codul.
- Tot nu merge? [Deschide un issue](https://github.com/IPAForge/ipaforge/issues/new/choose) cu codul erorii. **Nu posta niciodată** parola Apple ID, codurile de verificare, fișierele de asociere, certificatele sau UDID-ul dispozitivului.
