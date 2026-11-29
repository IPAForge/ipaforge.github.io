[← README に戻る](../../../README.md) · [はじめに →](../../getting-started.md)

# IPAForge のインストール

> **IPAForge はアルファ版です。** 最初のテストビルドは **[Releases ページ](https://github.com/IPAForge/ipaforge/releases)** にプレリリースとして公開されています。動作はしますが、粗い部分もあります。不具合を見つけたら[報告](#problems)してください。

## ダウンロード

IPAForge は **[Releases ページ](https://github.com/IPAForge/ipaforge/releases)** から、必ずそこからのみ入手してください。各リリースには、ファイルの SHA-256 チェックサムが `SHA256SUMS.txt` に記載されています。

| お使いのコンピューター | ファイル |
|---|---|
| **Apple シリコンの Mac** (M1 以降) | `IPAForge-<version>-mac-arm64.dmg` |
| **Intel の Mac** | `IPAForge-<version>-mac-x64.dmg` |
| **Windows 10/11** (x64。Windows on Arm でも動作) | `IPAForge-<version>-win-x64.exe`、管理されたインストールには `.msi` |
| **Linux** (x64、arm64) | `IPAForge-<version>-linux-*.AppImage` はどこでも動作します。`.deb` と `.rpm` はパッケージマネージャーと統合されます |

`.zip`、`.blockmap`、`latest*.yml` は自動更新用のファイルです。手動で使う必要はありません。

### ダウンロードの検証

各ファイルの隣には署名 `<file>.sigstore.json` があります。これはリリースワークフローが自身の GitHub ID で作成したもので、ファイルがこのリポジトリのワークフローによってリリースタグからビルドされ、その後変更されていないことを証明します。[cosign](https://docs.sigstore.dev/cosign/system_config/installation/) を使う場合は次のとおりです。

```sh
cosign verify-blob IPAForge-<version>-mac-arm64.dmg \
  --bundle IPAForge-<version>-mac-arm64.dmg.sigstore.json \
  --certificate-identity "https://github.com/IPAForge/ipaforge/.github/workflows/release.yml@refs/tags/v<version>" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

0.1.0-alpha.4 までのリリースは、リポジトリが IPAForge 組織に移る前に作成されました。それらでは、ID は `https://github.com/SirReaDy/ipaforge/` で始まります。

macOS アプリ自体は IPAForge 独自の証明書で署名されています。インストールしたアプリを確認するには次を実行します。

```sh
codesign -d -r- /Applications/IPAForge.app
```

出力は次と完全に一致する必要があります。

```
designated => identifier "io.github.sirready.ipaforge" and certificate root = H"72fc71d719dcb0c2bf3caf939a41d6c3afb1da63"
```

(証明書の SHA-256 フィンガープリントは `34:91:A0:2E:C9:E5:2B:B7:A1:70:73:12:BA:B2:91:D8:9B:75:D8:A9:5B:B3:01:F4:50:3A:CB:4D:9D:67:DE:BD` です。)

どちらの検証も Apple のノータリゼーションの代わりにはならないため、初回の起動前にはシステムから確認が表示されます (下記)。

### 初めて IPAForge を開くとき

IPAForge はまだ Apple のノータリゼーションを受けておらず、Windows の証明書でも署名されていないため、新しくダウンロードしたものを開く前に、システムが一度確認を求めます。

**macOS**

1. DMG を開き、**IPAForge** を **Applications** にドラッグします。
2. IPAForge を開きます。Apple が確認できないため、macOS は *"IPAForge" Not Opened* と表示します。**Done** をクリックします (*Move to Bin* ではありません)。
3. **System Settings › Privacy & Security** を開き、**Security** までスクロールします。*"IPAForge" was blocked to protect your Mac* の横にある **Open Anyway** をクリックし、パスワードまたは Touch ID で確認します。
4. IPAForge が開き、以後は通常どおり開きます。新しいバージョンをダウンロードするたびに、もう一度確認が表示されます。

ターミナルから `xattr -dr com.apple.quarantine /Applications/IPAForge.app` を実行すると、手順 2 と 3 を省略できます。

**キーチェーン。** 初めてサインインするとき、macOS は IPAForge が *IPAForge Safe Storage* を使ってよいか尋ねます。これは、保存された Apple ID を保護するための IPAForge 専用のキーチェーン項目です (Chrome、VS Code、Slack も同じ方法で資格情報を保管しています)。**Always Allow** をクリックしてください。すべての IPAForge リリースは同じ IPAForge 証明書で署名されているため、更新時に再度尋ねられることはありません。**Deny** を選んでも IPAForge は動作しますが、Apple ID は終了するまでしか保持されず、**アカウント**にもその旨が表示されます。

**Windows。** SmartScreen が PC を保護したと表示します。**More info › Run anyway** をクリックします。

**Linux** は署名を確認しません。AppImage を実行可能にしてください (下記)。

0.1.0-alpha.4 以降、IPAForge は自動で更新されます。[更新とアンインストール](#updating-and-uninstalling)を参照してください。

## はじめる前に

1. **Apple ID。** 無料のアカウントで使えます。2 ファクタ認証で Apple デバイス (iPhone、iPad、Mac) にコードを表示できるアカウントを使ってください。Apple は現在、サードパーティ製アプリに対する SMS のみの認証を拒否しています。
2. **iOS 15 以降でパスコードを設定した iPhone または iPad** と、データ転送に対応した USB ケーブル。
3. **コンピューターがデバイスと通信するために必要なもの:**

| システム | 必要なもの |
|---|---|
| **Windows** | Microsoft Store の **Apple Devices** (または apple.com の iTunes)。Apple Mobile Device Service がインストールされます |
| **macOS** | 追加のものは不要です |
| **Linux** | `usbmuxd`。例: `sudo apt install usbmuxd` / `sudo dnf install usbmuxd`。デバイスを接続すると起動します |

**Wi-Fi:** 一度ケーブルで接続したデバイスには、同じネットワーク上であれば Wi-Fi 経由でもインストールできます。usbmuxd が動作していなくても可能です。macOS では、求められたら **IPAForge** にローカルネットワーク上のデバイスの検出を許可してください (System Settings › Privacy & Security › Local Network)。Windows では、求められたら IPAForge をファイアウォールで許可してください。

## インストール

### Windows
1. `IPAForge-<version>-win-x64.exe` を実行し、インストーラーの指示に従います (初回は **More info › Run anyway**)。
2. スタートメニューから IPAForge を起動します。

### macOS
1. `IPAForge-<version>-mac-<arch>.dmg` を開き、**IPAForge** を **Applications** にドラッグします。
2. Applications から起動します (初回は、上で説明したとおり許可します)。

### Linux
- **AppImage:** `chmod +x IPAForge-<version>-linux-*.AppImage` を実行してから起動します。
- **Debian/Ubuntu:** `sudo apt install ./IPAForge-<version>-linux-amd64.deb`
- **Fedora/openSUSE:** `sudo dnf install ./IPAForge-<version>-linux-x86_64.rpm`

## 初回起動

**インストール**から始めます。最初に直すべきことを、一度に一つずつ表示します (ガイド付きの初回セットアップは今後のリリースで追加されます)。

1. **デバイスを接続し**、デバイス上で **Trust** をタップします。先にロックを解除してください。
2. **Developer Mode** (iOS 16 以降): IPAForge が **Settings › Privacy & Security** にスイッチを表示させます。オンにすると、デバイスが再起動します。
3. **Apple ID でサインイン**し、信頼済みデバイスに表示されるコードを入力します。
4. Apple ID に複数のチームがある場合は、**チームを選択**します。
5. **インストールするものを選択**します。SideStore、LiveContainer + SideStore、または自分の `.ipa` ファイルです。

SideStore をインストールしたあと:
- **デベロッパプロファイルを信頼します:** **Settings › General › VPN & Device Management**。
- App Store から **LocalDevVPN をインストール**します。SideStore がアプリの更新にこれを使います。
- SideStore を開いてサインインします。

SideStore に必要なペアリングファイルと証明書は、IPAForge が自動的に配置します。

## 更新とアンインストール

- **更新:** IPAForge は起動のたびに新しいバージョンを確認します。
  - **macOS アプリ、Windows の `.exe`、AppImage は自動で更新されます。** 新しいバージョンのダウンロードとインストール中は進行状況が表示され、その後自動的に再び開きます。変更内容は**新機能**で確認できます。オフラインの場合はそのまま開き、次回に再度確認します。ダウンロードに失敗した場合は、**もう一度試す**、リリースページを開く、または当面は現在のバージョンを使う、のいずれかを選べます。
  - **`.msi`、`.deb`、`.rpm` パッケージは自動更新できません。** IPAForge は新しいバージョンが公開されたことと、ダウンロードするファイルの名前を表示します。今のバージョンの上からインストールしてください。Apple ID、アプリ、設定は保持されます。
  - **すべての更新は、インストール前に検証されます。** ファイルには、IPAForge のリリースワークフローがそのバージョンのために作成した Sigstore 署名が必要です。リリース後に変更されたファイルや、そのワークフローが公開していないファイルは拒否されます。
  - サイドバーの下部にある**新機能**には、各バージョンの変更点が一覧表示されます。リリースノートは英語です。
- **社内プロキシと独自サーバー:** IPAForge は、自身の証明書に加えて、システムが信頼する証明書も信頼します。社内で HTTPS を検査している場合や、独自の認証局を使った anisette サーバーを運用している場合は、その証明書をシステムのストアに追加してください (macOS では Keychain Access、Windows では証明書マネージャー、Linux では `/usr/local/share/ca-certificates`)。
- **アンインストール:**
  - **Windows:** Settings › Apps。
  - **macOS:** IPAForge をゴミ箱にドラッグします。
  - **Linux:** AppImage またはパッケージを削除します。
- **保存したアカウント**はシステムのキーチェーンに保管されています。削除したい場合は、アンインストールの前に **管理 → アカウント** でサインアウトしてください。

## 問題が起きたら

- [Device](../../device.md) ではデバイスのエラーを、[Apple Account](../../apple-account.md) ではサインインのエラーを説明しています。各エラーメッセージにはコードが記載されています。
- それでも解決しない場合は、エラーコードを添えて[Issue を作成](https://github.com/IPAForge/ipaforge/issues/new/choose)してください。Apple ID のパスワード、認証コード、ペアリングファイル、証明書、デバイスの UDID は**絶対に投稿しないでください**。
