[← Zurück zur README](../../../README.md) · [Erste Schritte →](../../getting-started.md)

# IPAForge installieren

> **IPAForge befindet sich in der Alpha-Phase.** Die ersten Testversionen gibt es auf der **[Releases-Seite](https://github.com/IPAForge/ipaforge/releases)** als Vorabversionen. Sie funktionieren, aber rechne mit Ecken und Kanten, und [melde](#problems), was kaputtgeht.

## Download

Lade IPAForge von der **[Releases-Seite](https://github.com/IPAForge/ipaforge/releases)** herunter, und nur von dort. Jedes Release listet die SHA-256-Prüfsummen seiner Dateien in `SHA256SUMS.txt` auf.

| Dein Computer | Datei |
|---|---|
| **Mac mit Apple Silicon** (M1 und neuer) | `IPAForge-<version>-mac-arm64.dmg` |
| **Mac mit Intel** | `IPAForge-<version>-mac-x64.dmg` |
| **Windows 10/11** (x64; läuft auch auf Windows on Arm) | `IPAForge-<version>-win-x64.exe`, oder `.msi` für verwaltete Installationen |
| **Linux** (x64, arm64) | `IPAForge-<version>-linux-*.AppImage` läuft überall; `.deb` und `.rpm` fügen sich in deine Paketverwaltung ein |

Die Dateien `.zip`, `.blockmap` und `latest*.yml` dienen den automatischen Updates; du brauchst sie nicht.

### Einen Download prüfen

Neben jeder Datei liegt eine Signatur, `<file>.sigstore.json`, die der Release-Workflow mit seiner GitHub-Identität erstellt hat: Sie belegt, dass die Datei vom Workflow dieses Repositorys aus dem Release-Tag gebaut wurde und sich seitdem nicht verändert hat. Mit [cosign](https://docs.sigstore.dev/cosign/system_config/installation/):

```sh
cosign verify-blob IPAForge-<version>-mac-arm64.dmg \
  --bundle IPAForge-<version>-mac-arm64.dmg.sigstore.json \
  --certificate-identity "https://github.com/IPAForge/ipaforge/.github/workflows/release.yml@refs/tags/v<version>" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Releases bis 0.1.0-alpha.4 entstanden, bevor das Repository in die IPAForge-Organisation umgezogen ist: Bei ihnen beginnt die Identität mit `https://github.com/SirReaDy/ipaforge/`.

Die macOS-App selbst ist mit dem eigenen Zertifikat von IPAForge signiert. So prüfst du die installierte App:

```sh
codesign -d -r- /Applications/IPAForge.app
```

Die Ausgabe muss genau so lauten:

```
designated => identifier "io.github.sirready.ipaforge" and certificate root = H"72fc71d719dcb0c2bf3caf939a41d6c3afb1da63"
```

(Der SHA-256-Fingerabdruck des Zertifikats lautet `34:91:A0:2E:C9:E5:2B:B7:A1:70:73:12:BA:B2:91:D8:9B:75:D8:A9:5B:B3:01:F4:50:3A:CB:4D:9D:67:DE:BD`.)

Keine der beiden Prüfungen ersetzt die Notarisierung durch Apple, daher fragt dein System vor dem ersten Öffnen trotzdem nach (siehe unten).

### IPAForge zum ersten Mal öffnen

IPAForge ist noch nicht von Apple notarisiert und nicht mit einem Windows-Zertifikat signiert, deshalb fragt dein System einmal nach, bevor es einen neuen Download öffnet.

**macOS**

1. Öffne das DMG und ziehe **IPAForge** in **Applications**.
2. Öffne IPAForge. macOS meldet *"IPAForge" Not Opened*, weil Apple es nicht prüfen kann. Klicke auf **Done** (nicht auf *Move to Bin*).
3. Öffne **System Settings › Privacy & Security** und scrolle nach unten zu **Security**. Klicke neben *"IPAForge" was blocked to protect your Mac* auf **Open Anyway** und bestätige mit deinem Passwort oder Touch ID.
4. IPAForge öffnet sich und startet von da an ganz normal. Jede neue Version, die du herunterlädst, fragt einmal erneut.

Im Terminal überspringt `xattr -dr com.apple.quarantine /Applications/IPAForge.app` die Schritte 2 und 3.

**Der Schlüsselbund.** Bei der ersten Anmeldung fragt macOS, ob IPAForge *IPAForge Safe Storage* verwenden darf, den eigenen Schlüsselbund-Eintrag, der deine gespeicherten Apple IDs schützt (Chrome, VS Code und Slack bewahren ihre auf dieselbe Weise auf). Klicke auf **Always Allow**. Jedes IPAForge-Release ist mit demselben IPAForge-Zertifikat signiert, daher fragen Updates nicht erneut. Bei **Deny** funktioniert IPAForge weiterhin, behält Apple IDs aber nur, bis es beendet wird, und **Accounts** weist darauf hin.

**Windows.** SmartScreen meldet, dass es deinen PC geschützt hat: Klicke auf **More info › Run anyway**.

**Linux** prüft keine Signaturen; mache das AppImage ausführbar (siehe unten).

Ab 0.1.0-alpha.4 aktualisiert sich IPAForge selbst: siehe [Aktualisieren und Deinstallieren](#updating-and-uninstalling).

## Bevor du anfängst

1. **Eine Apple ID.** Ein kostenloses Konto genügt. Verwende ein Konto, dessen Zwei-Faktor-Authentifizierung einen Code auf einem Apple-Gerät anzeigen kann (iPhone, iPad oder Mac). Apple lehnt derzeit eine reine SMS-Bestätigung für Apps von Drittanbietern ab.
2. **Dein iPhone oder iPad mit iOS 15 oder neuer und eingerichtetem Code** sowie ein USB-Kabel, das Daten überträgt.
3. **Was dein Computer braucht, um mit dem Gerät zu sprechen:**

| System | Was du brauchst |
|---|---|
| **Windows** | **Apple Devices** aus dem Microsoft Store (oder iTunes von apple.com), das den Apple Mobile Device Service installiert |
| **macOS** | Nichts Zusätzliches |
| **Linux** | `usbmuxd`, z. B. `sudo apt install usbmuxd` / `sudo dnf install usbmuxd`; es startet, sobald ein Gerät angeschlossen wird |

**WLAN:** Sobald ein Gerät einmal per Kabel verbunden war, kann IPAForge im selben Netzwerk auch per WLAN darauf installieren, auch ohne laufendes usbmuxd. Erlaube unter macOS auf Nachfrage, dass **IPAForge** Geräte in deinem lokalen Netzwerk findet (System Settings › Privacy & Security › Local Network). Erlaube unter Windows IPAForge bei Nachfrage den Zugriff durch die Firewall.

## Installation

### Windows
1. Starte `IPAForge-<version>-win-x64.exe` und folge dem Installer (beim ersten Mal **More info › Run anyway**).
2. Starte IPAForge über das Startmenü.

### macOS
1. Öffne `IPAForge-<version>-mac-<arch>.dmg` und ziehe **IPAForge** in **Applications**.
2. Starte es aus Applications (beim ersten Mal erlaube es wie oben beschrieben).

### Linux
- **AppImage:** `chmod +x IPAForge-<version>-linux-*.AppImage`, dann ausführen.
- **Debian/Ubuntu:** `sudo apt install ./IPAForge-<version>-linux-amd64.deb`
- **Fedora/openSUSE:** `sudo dnf install ./IPAForge-<version>-linux-x86_64.rpm`

## Erster Start

Beginne bei **Installieren**: Dort steht, was zuerst zu beheben ist, immer eines nach dem anderen (eine geführte Ersteinrichtung folgt in einem späteren Release):

1. **Schließe dein Gerät an** und tippe darauf auf **Trust**. Entsperre es vorher.
2. **Developer Mode** (iOS 16 und neuer): IPAForge sorgt dafür, dass der Schalter in **Settings › Privacy & Security** erscheint. Schalte ihn ein, und das Gerät startet neu.
3. **Melde dich mit deiner Apple ID an** und gib den Code ein, der auf deinem vertrauten Gerät angezeigt wird.
4. **Wähle dein Team**, falls deine Apple ID mehrere hat.
5. **Wähle, was installiert werden soll:** SideStore, LiveContainer + SideStore oder deine eigenen `.ipa`-Dateien.

Nach der Installation von SideStore:
- **Vertraue dem Entwicklerprofil:** **Settings › General › VPN & Device Management**.
- **Installiere LocalDevVPN** aus dem App Store; SideStore nutzt es, um Apps zu erneuern.
- Öffne SideStore und melde dich an.

IPAForge legt die Pairing-Datei und das Zertifikat, die SideStore braucht, automatisch ab.

## Aktualisieren und Deinstallieren

- **Updates:** IPAForge sucht bei jedem Öffnen nach einer neuen Version.
  - **Die macOS-App, die Windows-`.exe` und das AppImage aktualisieren sich selbst.** Während die neue Version heruntergeladen und installiert wird, zeigt IPAForge den Fortschritt an und öffnet sich dann von selbst erneut; **Neuigkeiten** zeigt, was sich geändert hat. Ist es offline, öffnet es sich unverändert und prüft beim nächsten Mal erneut. Schlägt der Download fehl, kannst du **Erneut versuchen**, die Release-Seite öffnen oder vorerst die vorhandene Version weiterverwenden.
  - **Die Pakete `.msi`, `.deb` und `.rpm` können sich nicht selbst aktualisieren.** IPAForge teilt mit, dass eine neue Version erschienen ist, und nennt die Datei, die du herunterladen musst. Installiere sie über die vorhandene: Deine Apple IDs, Apps und Einstellungen bleiben erhalten.
  - **Jedes Update wird vor der Installation geprüft.** Seine Datei muss die Sigstore-Signatur tragen, die der Release-Workflow von IPAForge für diese Version erstellt hat. Eine Datei, die nach dem Release verändert oder nicht von ihm veröffentlicht wurde, wird abgelehnt.
  - **Neuigkeiten** am Fuß der Seitenleiste listet die Änderungen jeder Version auf. Die Release Notes sind auf Englisch.
- **Firmen-Proxys und eigene Server:** IPAForge vertraut den Zertifikaten, denen dein System vertraut, sowie seinen eigenen. Wenn deine Firma HTTPS inspiziert oder du einen Anisette-Server mit eigener Zertifizierungsstelle betreibst, füge deren Zertifikat dem Zertifikatspeicher des Systems hinzu (Keychain Access unter macOS, die Zertifikatsverwaltung unter Windows, `/usr/local/share/ca-certificates` unter Linux).
- **Deinstallieren:**
  - **Windows:** Settings › Apps;
  - **macOS:** ziehe IPAForge in den Papierkorb;
  - **Linux:** entferne das AppImage oder das Paket.
- **Deine gespeicherten Konten** liegen im Schlüsselbund des Systems. Melde sie vor dem Deinstallieren unter **Verwalten → Accounts** ab, wenn du sie loswerden willst.

## Probleme?

- [Device](../../device.md) erklärt Gerätefehler, und [Apple Account](../../apple-account.md) erklärt Anmeldefehler. Jede Fehlermeldung nennt ihren Code.
- Immer noch festgefahren? [Eröffne ein Issue](https://github.com/IPAForge/ipaforge/issues/new/choose) mit dem Fehlercode. **Poste niemals** dein Apple-ID-Passwort, Bestätigungscodes, Pairing-Dateien, Zertifikate oder die UDID deines Geräts.
