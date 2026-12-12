# Installare Wine sul Mac (per newfarma)

newfarma è un programma Windows: sul Mac gira con **Wine**. Qui come installarlo, una volta sola, e come rendere
eseguibili gli script di newfarma (punto 5).

Serve un Mac con **macOS 11 (Big Sur) o successivo**, la connessione a internet e la password del Mac.

Tutti i comandi si scrivono nel **Terminale**: Finder > Applicazioni > Utility > Terminale, oppure Cmd+Spazio e
"Terminale". Copiare **un comando alla volta**, incollarlo e premere Invio.

## 1. Rosetta 2 (solo Mac con processore Apple)

Menu Apple > Informazioni su questo Mac: se c'è scritto **Chip Apple M…** (M1, M2, M3…) serve Rosetta 2; con un
processore **Intel** saltare questo passo.

```
softwareupdate --install-rosetta --agree-to-license
```

## 2. Homebrew

Se questo comando risponde con un numero di versione, Homebrew c'è già: passare al punto 3.

```
brew --version
```

Altrimenti installarlo:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

- Chiede la password del Mac: mentre si scrive non si vede niente, è normale. Premere Invio quando chiede di continuare.
- Alla fine Homebrew scrive **"Next steps"** con due o tre comandi: eseguirli tutti, uno alla volta.
- Poi **chiudere e riaprire il Terminale** e controllare con `brew --version`.

## 3. Wine

```
brew install --cask gcenx/wine/wine-stable
```

Poi togliere il blocco di macOS sull'applicazione appena scaricata (senza, macOS può dire che Wine "è danneggiato" o che
"non può essere aperto"):

```
xattr -dr com.apple.quarantine "/Applications/Wine Stable.app"
```

## 4. Controllo

```
wine --version
```

Deve scrivere la versione di Wine (per esempio `wine-11.0`). Wine è pronto.

Se scrive `command not found`: chiudere e riaprire il Terminale e riprovare. Se ancora non lo trova, controllare che ci
sia l'applicazione:

```
ls "/Applications/Wine Stable.app/Contents/Resources/wine/bin/wine"
```

Se il file c'è, Wine è installato: lo script di avvio di newfarma lo trova da solo anche lì.

## 5. Rendere eseguibili gli script di newfarma

Dopo aver estratto `newfarma-mac.zip` (cartella `newfarma-mac`, per esempio nella cartella Inizio: `~/newfarma-mac`),
`avvia_newfarma.command` e `aggiorna_newfarma.command` vanno resi eseguibili **una volta**: lo zip è preparato su
Windows e non porta il permesso di esecuzione, e macOS blocca i file scaricati da internet.

```
cd ~/newfarma-mac
```
```
xattr -dr com.apple.quarantine .
```
```
chmod +x avvia_newfarma.command aggiorna_newfarma.command diagnosi_mac.command
```

Se la cartella è altrove, nel primo comando mettere il suo percorso: scrivere `cd ` (con lo spazio) e trascinare la
cartella dal Finder nel Terminale, poi Invio.

Controllo:

```
ls -l *.command
```

All'inizio di ogni riga deve esserci `-rwxr-xr-x` (le `x` dicono che è eseguibile). Da qui:

- avvio: `./avvia_newfarma.command` nel Terminale, oppure doppio clic su `avvia_newfarma.command` nel Finder;
- aggiornamento: `./aggiorna_newfarma.command` (con newfarma chiuso). L'aggiornamento rende di nuovo eseguibili da solo
  gli script che scarica: non serve rifarlo.

Se al doppio clic macOS dice che il file **"non può essere aperto"** o che viene da uno **sviluppatore non
identificato**: rifare il comando `xattr` qui sopra, oppure clic destro (Ctrl+clic) sul file > **Apri** > **Apri**,
oppure Impostazioni di Sistema > Privacy e sicurezza > **Apri comunque**. Se dice **"permesso negato"**
(`permission denied`): rifare il comando `chmod`.

## Aggiornare o togliere Wine

Aggiornare:

```
brew upgrade --cask gcenx/wine/wine-stable
```

Togliere (solo se non serve ad altro):

```
brew uninstall --cask gcenx/wine/wine-stable
```

## Note

- Va usato **`gcenx/wine/wine-stable`** (Wine di Gcenx). Il vecchio `wine-crossover` non c'è più, e `wine@devel` di
  Homebrew viene bloccato da macOS.
- Le versioni recenti di Homebrew non hanno più l'opzione `--no-quarantine`: il blocco si toglie con il comando `xattr`
  del punto 3.
- In alternativa a Wine va bene **CrossOver** (a pagamento, con prova gratuita), che contiene già Wine.
- Installato Wine, per newfarma seguire `LEGGIMI.md` dentro il pacchetto `newfarma-mac.zip`
  ([Releases](../../releases/latest)).
