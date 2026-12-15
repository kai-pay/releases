# KAI-Pay – offizielle Installationsdateien

**Deutsch** · [English below](#english)

Dieses Repository enthält **nur** die signierten Installationsdateien von KAI-Pay und ihre Prüfsummen. Quelltext liegt hier nicht.

## Plattformen

| Gerät | Bezug | Aktualisierung |
|---|---|---|
| Android | Installationsdatei (APK) hier unter [Releases](https://github.com/kai-pay/releases/releases); Google Play folgt | neue Version hier oder auf der Website laden |
| Linux (64 Bit) | `.deb` oder AppImage hier unter [Releases](https://github.com/kai-pay/releases/releases) | die App bietet signierte Updates selbst an |
| Windows | über den Microsoft Store, sobald veröffentlicht | über den Store |
| Browser (alle Geräte) | Web-App https://app.kai-pay.net | automatisch |

## Offizielle Bezugswege

- Website: https://kai-pay.net/installieren/
- Web-App: https://app.kai-pay.net
- Diese Seite: https://github.com/kai-pay/releases/releases
- Google Play und Microsoft Store: sobald dort veröffentlicht, verlinkt auf https://kai-pay.net/installieren/

Installiere KAI-Pay nie aus anderen Quellen. KAI-Pay fragt dich **niemals** nach deinen 12 Wörtern: nicht per E-Mail, nicht per Chat, nicht in einer Aktualisierung.

## Echtheit prüfen

Jede Veröffentlichung enthält eine Datei `SHA256SUMS` und deren Signatur `SHA256SUMS.asc`.

**1. Signatur der Prüfsummen** (OpenPGP-Schlüssel in diesem Repository: [`KAI-Pay-Release-Signing.asc`](KAI-Pay-Release-Signing.asc))

```
gpg --import KAI-Pay-Release-Signing.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
```

Erwarteter Fingerabdruck:

```
CDC7 4B59 AB1B 948C DB66  BCB8 4722 9EB9 79BC 2CB7
KAI-Pay Release Signing (Formsys GmbH) <kontakt@kai-pay.net>
```

**2. Prüfsumme der Datei**

```
sha256sum -c SHA256SUMS --ignore-missing
```

**3. Android: Signaturzertifikat der App** (Android-SDK, `apksigner`)

```
apksigner verify --print-certs kai-pay-*.apk
```

Erwartetes Zertifikat (SHA-256):

```
c6f0834afc62495ade6c32d5ac6e2806363acb02318ec9444ac62a778cd42659
```

Weicht einer dieser Werte ab: Datei nicht installieren und an kontakt@kai-pay.net melden.

## Sicherheitslücke melden

Bitte an kontakt@kai-pay.net, zunächst ohne vertrauliche Details. Wie wir mit Meldungen umgehen: https://kai-pay.net/faq/#sicherheitsmeldung · maschinenlesbar: https://kai-pay.net/.well-known/security.txt

## Rechtliches

Herausgeber: Formsys GmbH, Düsseldorf · [Impressum](https://kai-pay.net/impressum/) · [Datenschutz](https://kai-pay.net/datenschutz/) · [Nutzungsbedingungen](https://kai-pay.net/nutzungsbedingungen/)

---

## English

This repository contains **only** the signed KAI-Pay installation files and their checksums. No source code is published here.

**Official sources:** https://kai-pay.net/en/install/ (English) · https://app.kai-pay.net · https://github.com/kai-pay/releases/releases. Google Play and Microsoft Store will be linked from the website once published. Never install KAI-Pay from anywhere else. KAI-Pay will **never** ask for your 12 words.

**Verify:** `gpg --verify SHA256SUMS.asc SHA256SUMS` (key fingerprint `CDC7 4B59 AB1B 948C DB66 BCB8 4722 9EB9 79BC 2CB7`), then `sha256sum -c SHA256SUMS --ignore-missing`. Android: `apksigner verify --print-certs` must show certificate SHA-256 `c6f0834afc62495ade6c32d5ac6e2806363acb02318ec9444ac62a778cd42659`. If anything differs, do not install it and report it to kontakt@kai-pay.net.

**Platforms:** Android (APK here, Google Play to follow) · Linux 64-bit (.deb or AppImage here; the app offers signed updates itself) · Windows (via Microsoft Store once published) · any browser (https://app.kai-pay.net).

**Report a vulnerability:** kontakt@kai-pay.net, without confidential details at first. Policy: https://kai-pay.net/en/faq/#vulnerability-reporting · https://kai-pay.net/.well-known/security.txt

Publisher: Formsys GmbH, Düsseldorf, Germany · [Legal notice](https://kai-pay.net/en/legal-notice/) · [Privacy](https://kai-pay.net/en/privacy/) · [Terms](https://kai-pay.net/en/terms/)
