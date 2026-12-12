# newfarma per Mac

Qui ci sono solo i **pacchetti** di newfarma per il Mac: nessun codice. L'ultimo è in
[Releases](../../releases/latest) (`newfarma-mac.zip`).

Sul Mac newfarma gira con **Wine** e parte sempre in **sola lettura** e in modalità prova: non scrive negli archivi, non
manda email, non trasmette ordini, non stampa su stampanti vere. Serve per le **dimostrazioni**.

> **Non è collaudato su Mac.** newfarma è un programma Windows: sotto Wine possono esserci difetti di disegno, lentezze
> o finestre che non si aprono. Prima di una dimostrazione provarlo con calma.

## Cosa serve

- Un Mac con **macOS 11 (Big Sur) o successivo**, con o senza processore Apple (M1, M2, M3…).
- La connessione a internet (per Homebrew e Wine) e la password del Mac (le installazioni la chiedono).
- Una **copia** della cartella dati di wfarma, con dentro anche `LBIN` (vedi il passo 6).

Tutti i comandi si scrivono nel **Terminale**: Finder > Applicazioni > Utility > Terminale, oppure Cmd+Spazio e
"Terminale". Copiare **un comando alla volta**, incollarlo e premere Invio.

## Installazione (una volta sola)

### 1. Rosetta 2 (solo Mac con processore Apple)

Menu Apple > Informazioni su questo Mac: se c'è scritto **Chip Apple M…** serve Rosetta 2; con un processore Intel
saltare questo passo.

```
softwareupdate --install-rosetta --agree-to-license
```

### 2. Homebrew

Se `brew --version` risponde con un numero di versione, Homebrew c'è già: passare al punto 3. Altrimenti:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Chiede la password del Mac (mentre si scrive non si vede niente, è normale). Alla fine Homebrew scrive **"Next steps"**
con due o tre comandi da eseguire: eseguirli tutti, poi **chiudere e riaprire il Terminale** e controllare con
`brew --version`.

### 3. Wine

```
brew install --cask gcenx/wine/wine-stable
```
```
xattr -dr com.apple.quarantine "/Applications/Wine Stable.app"
```
```
wine --version
```

L'ultimo comando deve scrivere la versione di Wine. Se dice `command not found`, chiudere e riaprire il Terminale e
riprovare.

### 4. Scaricare il pacchetto

Scaricare **`newfarma-mac.zip`** dall'ultima release ([Releases](../../releases/latest), serve l'accesso a questa repo),
oppure usare lo zip ricevuto da Farmaconsult.

### 5. Estrarre il pacchetto

Con lo zip nella cartella Download:

```
cd ~
```
```
unzip -o ~/Downloads/newfarma-mac.zip
```
```
cd ~/newfarma-mac
```
```
xattr -dr com.apple.quarantine .
```
```
chmod +x *.command
```

Lo zip contiene la cartella `newfarma-mac`: dopo questi comandi newfarma è in `~/newfarma-mac` (la cartella Inizio,
quella col nome dell'utente). Se Safari ha già estratto lo zip da solo (c'è `newfarma-mac` dentro Download), al posto di
`unzip` spostare la cartella: `mv ~/Downloads/newfarma-mac ~/`.

### 6. I dati

```
mkdir -p ~/newfarma-mac/dati
```

Copiare dentro `~/newfarma-mac/dati` (col Finder va benissimo) una **copia** della cartella dati di wfarma, quella con
`INDICE.DBF`, `MAGA.DBF`, `ORD`, `UT`, `STP` e **`LBIN`** (il runtime di Xbase++, serve agli interpreti). Va bene
anche la cartella `MM` intera: `dati/MM/INDICE.DBF` viene trovato da solo.

- **Mai** la cartella originale di una farmacia, e mai un disco di rete condiviso con wfarma.
- I dati contengono informazioni della farmacia e dei suoi clienti: per una dimostrazione meglio dati di prova o
  anonimizzati. Finita la dimostrazione, cancellare la copia dal Mac.

## Avvio

```
cd ~/newfarma-mac
```
```
./avvia_newfarma.command
```

Oppure doppio clic su `avvia_newfarma.command` nel Finder.

1. **La prima volta** prepara l'ambiente di Wine in `~/.newfarma-wine`: qualche minuto. Le volte dopo è subito.
2. Compare la finestra **"About Licenses"** (licenza di prova della griglia ComponentOne): chiuderla. Se non si vede:
   Cmd+Tab, oppure l'icona di Wine nel Dock.
3. Compare la **pagina d'ingresso** di newfarma. Se nei dati è attiva la gestione degli operatori di wfarma, c'è
   **"Scelta operatore"**: scegliere l'operatore (clic, o la lettera della sigla), scrivere la **password di wfarma**
   di quell'operatore e premere Invio. Esc chiede se uscire dal programma.
4. Si apre la situazione ordini. In fondo a destra deve esserci scritto **"sola lettura"**.

Il Terminale resta aperto e mostra i passi dell'avvio: non chiuderlo finché si usa newfarma.

Altri modi di avviarlo:

- un'altra cartella dati: `./avvia_newfarma.command /percorso/dei/dati`
- tema scuro: `./avvia_newfarma.command --scuro`

## Aggiornare

Con newfarma **chiuso**:

```
cd ~/newfarma-mac
```
```
./aggiorna_newfarma.command
```

- Scarica l'ultimo pacchetto e sostituisce il programma (cartella `app`) e gli script. **Dati, caratteri e ambiente di
  Wine restano come sono.**
- Se è già aggiornato non scarica niente; `--forza` per riscaricare. `./aggiorna_newfarma.command NOME-RELEASE`
  installa una release precisa (es. `newfarma-mac-2026-12-12`).
- La versione installata è scritta in `app/VERSIONE.txt`. Per tornare alla versione di prima:
  `rm -rf app && mv app.precedente app`.
- Non serve un account GitHub: il pacchetto contiene `token_aggiornamento.txt`, un permesso in sola lettura che apre solo
  questi pacchetti. **Non va dato ad altri.** Se è scaduto lo script lo dice: chiederne uno nuovo a Farmaconsult e
  metterlo accanto allo script, sempre col nome `token_aggiornamento.txt`.

## Caratteri (facoltativo)

Sul Mac non ci sono i caratteri di Windows usati da newfarma: Segoe UI viene sostituito con Tahoma, Consolas con Menlo,
e le piccole icone del carattere "Segoe MDL2 Assets" (lente, occhio, lucchetto…) appaiono come quadratini. Se la
licenza di Windows lo permette, copiare da un PC Windows (`C:\Windows\Fonts`) i file `segoeui*.ttf`, `seguisb*.ttf`,
`segmdl2.ttf` e `consola*.ttf` in una cartella `caratteri` dentro `~/newfarma-mac`. All'avvio successivo lo script li
installa in Wine da solo.

## Se non parte: diagnosi

```
cd ~/newfarma-mac
```
```
./diagnosi_mac.command
```

In qualche minuto prova da solo Wine, una finestra di prova e newfarma sulla cartella `dati`, poi scrive
**`diagnosi_newfarma.txt`** in `~/newfarma-mac`: mandare quel file a Farmaconsult. Durante la prova possono aprirsi
finestre: lasciarle. Il file contiene versioni, passi dell'avvio e messaggi di Wine, non i dati della farmacia.

## Problemi frequenti

| Cosa succede | Cosa fare |
|---|---|
| `Wine non trovato` | Rifare il passo 3; controllare che `wine --version` risponda. |
| `Nella cartella dati ... non c'è INDICE.DBF` | Rifare il passo 6: in `~/newfarma-mac/dati` (o in `dati/MM`) deve esserci `INDICE.DBF`. |
| Il programma è acceso ma non si vede nessuna finestra | Cercare "About Licenses" con Cmd+Tab o nell'icona di Wine nel Dock e chiuderla. I passi dell'avvio sono in `~/newfarma-mac/avvio_newfarma.log`. |
| Per sapere se Wine riesce a disegnare | `./avvia_newfarma.command --provafinestra` (apre solo una finestra con una scritta). |
| newfarma rimasto acceso o bloccato | `WINEPREFIX=~/.newfarma-wine wineserver -k` |
| Ricominciare con un ambiente di Wine nuovo | `rm -rf ~/.newfarma-wine`, poi riavviare (rifà il passo della prima volta). |
| Le stampe | Con la modalità prova diventano PDF dentro Wine, in `~/.newfarma-wine/drive_c/users/<nome>/AppData/Local/Temp/newfarma/stampe_prova`. |

## Disinstallare

```
WINEPREFIX=~/.newfarma-wine wineserver -k
```
```
rm -rf ~/newfarma-mac ~/.newfarma-wine
```

E solo se Wine non serve ad altro: `brew uninstall --cask wine-stable`.

## In alternativa: CrossOver

Al posto di Wine va bene anche CrossOver (a pagamento, con prova gratuita): creare una "bottiglia" Windows 10, installare
un'applicazione non elencata scegliendo `app/FlexGridPoC.exe` del pacchetto e, nella riga di comando del lanciatore,
aggiungere `--moderna --prova --dati=Z:\Users\NOME\newfarma-mac\dati` (la cartella del Mac `/Users/NOME/...` vista da
Wine diventa `Z:\Users\NOME\...`).
