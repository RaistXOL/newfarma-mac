# Installare Wine sul Mac (per newfarma)

newfarma è un programma Windows: sul Mac gira con **Wine**. Qui come installarlo, una volta sola.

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
