# PressWork

**Scrivi in Markdown, consegna il file finito.** PressWork è un'app desktop
per scrivere e pubblicare: dallo stesso testo produce un PDF per la stampa
(anche PDF/X per la tipografia), un Word, un ePub per gli store, un file per
InDesign. Funziona senza rete, e i documenti restano sul tuo computer.

[Sito](https://presswork.it) · [Scarica l'ultima versione](https://github.com/alemazzi/presswork-releases/releases/latest) · [English below](#english)

---

## Scarica

Dalla release più recente ([Latest](https://github.com/alemazzi/presswork-releases/releases/latest)) scegli il file per il tuo sistema:

| Sistema | File |
|---|---|
| **Windows** (Intel/AMD) | `PressWork_…_x64-setup.exe` |
| **Windows** (ARM, es. Snapdragon) | `PressWork_…_arm64-setup.exe` |
| **macOS** Apple Silicon (M1 e successivi) | `PressWork_…_aarch64.dmg` |
| **macOS** Intel | `PressWork_…_x64.dmg` |
| **Linux** Debian, Ubuntu, Mint 21 e successive | `PressWork_…_amd64.deb` |
| **Linux** altre distribuzioni | `PressWork_…_amd64.AppImage` oppure `.rpm` |

Gli `.msi` sono per chi installa in azienda. Gli altri file (`.sig`,
`.app.tar.gz`, `latest.json`) servono all'aggiornamento automatico: non vanno
scaricati a mano.

**Windows** — al primo avvio può comparire «PC protetto da Windows». È normale
per le app appena pubblicate, anche se firmate: controlla che l'autore sia
**Metis S.r.l.**, poi *Ulteriori informazioni → Esegui comunque*. L'installer è
firmato con certificato Extended Validation.

**Linux** — serve glibc 2.35 o successiva (Ubuntu 22.04, Mint 21 e
successive).

## Aggiornamenti

Una volta installata, PressWork si aggiorna da sola: all'avvio propone la
versione nuova quando c'è. Le note di ogni versione sono qui, nelle release.

## Cosa c'è dentro

- **Documenti PressWork (`.pwk`)**: testo, immagini, appunti, rami (versioni
  alternative del testo), cronologia e file generati, tutto in un posto solo.
  Si salvano da soli. Anche i normali file `.md` si aprono e si salvano.
- **Esportazione**: PDF, PDF/X-1a e PDF/X-4 per la stampa, Word, ODT, ePub
  (con controllo per KDP), HTML, ICML per InDesign/InCopy, Final Draft.
- **Firma digitale** dei PDF, con marca temporale.
- **Assistente AI** locale, sul tuo computer, oppure con il tuo fornitore.
- **Nove lingue**: italiano, inglese, spagnolo, francese, tedesco, cinese,
  russo, arabo, ebraico.

**Viste di lavoro** — Base, Publishing, Tables & Business, Complete: sono
modi di mostrare l'interfaccia, dal più essenziale al completo, e si
cambiano quando si vuole. Non sono versioni diverse del programma.

**Motori di esportazione** — Pandoc e Typst sono inclusi. Per i PDF
professionali e i PDF/X serve LaTeX: l'app si accorge se manca e guida
l'installazione. Ghostscript, facoltativo, serve alla verifica dei PDF/X.

## Licenza e assistenza

La licenza si acquista su [presswork.it](https://presswork.it).

Per un problema: in PressWork apri **Info** e premi **«Copia le informazioni
per l'assistenza»** — versione, sistema e motori installati, senza testi né
nomi di file — e incollale nel messaggio.

Questo repository contiene solo le versioni pubblicate; il codice sorgente
non è pubblico. PressWork è un prodotto di Metis S.r.l., Torino.

---

<a id="english"></a>

# PressWork (English)

**Write in Markdown, deliver the finished file.** PressWork is a desktop app
for writing and publishing: from the same text it produces a print-ready PDF
(including PDF/X for printers), a Word file, an ePub for the stores, a file
for InDesign. It works offline, and your documents stay on your computer.

## Download

From the most recent release ([Latest](https://github.com/alemazzi/presswork-releases/releases/latest)) pick the file for your system:

| System | File |
|---|---|
| **Windows** (Intel/AMD) | `PressWork_…_x64-setup.exe` |
| **Windows** (ARM, e.g. Snapdragon) | `PressWork_…_arm64-setup.exe` |
| **macOS** Apple Silicon (M1 and later) | `PressWork_…_aarch64.dmg` |
| **macOS** Intel | `PressWork_…_x64.dmg` |
| **Linux** Debian, Ubuntu, Mint 21 and later | `PressWork_…_amd64.deb` |
| **Linux** other distributions | `PressWork_…_amd64.AppImage` or `.rpm` |

The `.msi` files are for managed installs. The other files (`.sig`,
`.app.tar.gz`, `latest.json`) are used by the automatic updater: no need to
download them by hand.

**Windows** — on first launch you may see "Windows protected your PC". That's
normal for newly released apps, even signed ones: check that the publisher is
**Metis S.r.l.**, then *More info → Run anyway*. The installer is signed with
an Extended Validation certificate.

**Linux** — requires glibc 2.35 or later (Ubuntu 22.04, Mint 21 and later).

## Updates

Once installed, PressWork updates itself: at startup it offers the new
version when there is one. Release notes for each version are here.

## What's inside

- **PressWork documents (`.pwk`)**: text, images, notes, branches (alternative
  versions of the text), history and generated files, all in one place. They
  save themselves. Plain `.md` files open and save too.
- **Export**: PDF, PDF/X-1a and PDF/X-4 for print, Word, ODT, ePub (with a KDP
  check), HTML, ICML for InDesign/InCopy, Final Draft.
- **Digital signature** for PDFs, with timestamp.
- **AI assistant**, local on your computer or with your own provider.
- **Nine languages**: Italian, English, Spanish, French, German, Chinese,
  Russian, Arabic, Hebrew.

**Work views** — Base, Publishing, Tables & Business, Complete: ways of
showing the interface, from the essentials to everything, and you can switch
any time. They are not different versions of the program.

**Export engines** — Pandoc and Typst are included. Professional PDFs and
PDF/X need LaTeX: the app notices if it's missing and guides the install.
Ghostscript, optional, is used to check PDF/X files.

## Licence and support

Licences are sold at [presswork.it](https://presswork.it).

If something goes wrong: in PressWork open **Info** and press **"Copy
information for support"** — version, system and installed engines, no text
or file names — and paste it into your message.

This repository only contains the published versions; the source code is not
public. PressWork is a product of Metis S.r.l., Turin, Italy.
