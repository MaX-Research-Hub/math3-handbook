---
title: Un primo progetto
source: content/F4-formal-mathematics/01-lean-and-the-editor/05-ide-project.md
source_hash: "ea184b63"
translator: agent
reviewed_by: ""
---

Nella @sec:ide-install il comando `lake new my_project math` ha creato una cartella con alcuni file al suo interno. Questa sezione spiega che cosa fa ciascun file, come Lake costruisce un progetto e perché un progetto indica la versione esatta di Lean e di Mathlib.

## I file di un progetto

La @fig:ide-project-tree mostra il progetto così come l'ha creato Lake, dopo lo scaricamento di Mathlib. Tre file sono tuoi da modificare. Gli altri sono scritti da Lake, oppure li modifichi solo quando cambi versione.

::: figure fig:ide-project-tree {fig=f4-ide-project-tree width=1.0}
Le cartelle e i file di un nuovo progetto Lake con Mathlib. I tre file che modifichi sono racchiusi in un riquadro. Il file `lake-manifest.json` e la cartella `.lake` provengono da Lake quando scarica Mathlib; non modificarli.
:::

Il file `lean-toolchain` ha una sola riga, il nome della toolchain. Quando apri la cartella, elan legge questa riga e avvia quella versione di Lean. Se la versione non è ancora installata, elan la installa.

```text
leanprover/lean4:v4.36.0
```

Il file `lakefile.toml` dice a Lake cos'è il progetto. Ecco le ultime due parti del file che il comando ha scritto con Lean `v4.36.0`. Le parti che le precedono indicano il nome del progetto e le opzioni per Lean.

```text
[[require]]
name = "mathlib"
scope = "leanprover-community"
rev = "v4.36.0"

[[lean_lib]]
name = "MyProject"
```

La parte `[[require]]` dice che il progetto ha bisogno di Mathlib, dall'account `leanprover-community`, alla versione `v4.36.0`. Mathlib ha un tag con il nome di ogni versione di Lean, e il modello ha scelto il tag con il nome della toolchain. La parte `[[lean_lib]]` indica il nome di una libreria, `MyProject`, i cui file sono `MyProject.lean` e i file nella cartella `MyProject`.

Il file `lake-manifest.json` è scritto da Lake. Registra, per ogni pacchetto di cui il progetto ha bisogno, il commit esatto che Lake ha scaricato: Mathlib e i pacchetti di cui Mathlib ha bisogno. Un tag indica una versione, e il manifest dice esattamente quale sorgente corrisponde a quella versione. Se tieni il progetto in git, tieni in git anche il manifest. Così un'altra persona che scarica il tuo progetto ottiene esattamente le tue versioni.

## File che importano file

La libreria `MyProject` inizia dal file `MyProject.lean`. All'inizio contiene una sola riga, `import MyProject.Basic`. Un nuovo file, per esempio `MyProject/Odd.lean`, ha bisogno di una sua riga lì dentro, `import MyProject.Odd`. I punti di un import seguono le cartelle: `MyProject.Odd` è il file `MyProject/Odd.lean`.

Un file può importare un altro file del progetto nello stesso modo. Se `MyProject/Odd.lean` inizia con `import MyProject.Basic`, allora può usare ogni nome che `Basic.lean` definisce. Gli import non possono formare un ciclo: se `Odd` importa `Basic`, allora `Basic` non può importare `Odd`.

Il comando `lake build`, nella cartella del progetto, costruisce la libreria. Controlla ogni file della libreria, in un ordine in cui ogni file viene dopo i file che importa. Salva il risultato di ogni file nella cartella `.lake/build`, e stampa ogni errore e avviso che trova. Un `lake build` senza errori è la verifica che l'intero progetto è corretto. L'editor controlla solo i file che apri.

## La cache di Mathlib

Lean non legge il sorgente di Mathlib ogni volta che scrivi `import Mathlib`. Legge file compilati, un file `.olean` per ogni file Lean, che contengono le definizioni e le dimostrazioni in una forma che Lean carica rapidamente. Ogni file `.olean` viene creato una sola volta, quando Lean controlla il suo file sorgente. La @fig:ide-cache mostra che cosa significa questo per Mathlib.

::: figure fig:ide-cache {fig=f4-ide-cache width=1.0}
Mathlib come sorgente e come file compilati, alla versione di questo libro, disegnati in scala. Gli 8712 file sorgente contengono 2 368 060 righe in 118 MB. Gli 8712 file compilati occupano 5,9 GB. Il comando `lake exe cache get` scarica i file compilati, così che il tuo computer non debba crearli.
:::

Per creare i file compilati, Lean deve controllare ogni dimostrazione di Mathlib, il che richiede molto tempo su un singolo computer. Il progetto Mathlib controlla ogni versione una volta sui propri server e pubblica i file compilati sul web. Il comando `lake exe cache get` scarica i file per il commit esatto indicato nel tuo manifest. Quindi eseguilo dopo ogni cambio di versione di Mathlib. Se `lake build` inizia a compilare file di Mathlib, fermalo con Ctrl+C ed esegui prima `lake exe cache get`.

## Perché la versione conta

Mathlib cambia ogni giorno. Nuovi teoremi entrano, e i nomi vecchi cambiano quando la libreria riceve un ordine migliore. Una dimostrazione che funziona con una versione di Mathlib può non funzionare con la versione successiva.

::: example ex:ide-renamed (Un nome che si è spostato)
Una base di uno spazio vettoriale (A1, Capitolo 4) si chiama `Module.Basis` nel Mathlib di questo libro. Le versioni più vecchie la chiamavano `Basis`. Alla versione di questo libro, il nome vecchio è sconosciuto.

```lean
#check @Module.Basis
```

```text
#check @Basis
```

```text
Unknown identifier `Basis`
```

Un file scritto per un Mathlib più vecchio fallisce qui con un identificatore sconosciuto, anche se la sua matematica è ancora corretta. Mathlib spesso mantiene un nome vecchio per un po' dopo un cambio, come alias deprecato con un avviso che indica il nuovo. Più tardi il nome vecchio viene rimosso.
:::

Per questo motivo ogni progetto indica la sua versione, e così anche questo libro. Ogni listato del libro è stato verificato con Lean `v4.36.0` e Mathlib `v4.36.0`, il commit `fc4f59e5` del 16 novembre 2026. Se usi questa versione, ogni listato funziona così come è stampato. Con una versione più recente, la maggior parte dei listati funziona ancora, e gli altri richiedono un nuovo nome o un nuovo passaggio.

Per portare un progetto a una versione più recente, fallo apposta e in un solo passaggio. Cambia il tag in `lakefile.toml` e la toolchain in `lean-toolchain` alla nuova versione. Poi esegui `lake update`, che scarica il nuovo Mathlib e scrive un nuovo manifest, e `lake exe cache get`. Infine, esegui `lake build` e correggi gli errori uno alla volta, a partire dal primo.

::: check chk:ide-project
1. Quale file modifichi per usare un Mathlib più recente, e quale file modifica allora Lake?
2. Aggiungi il file `MyProject/Sets/Basic.lean`. Qual è la riga di import per esso?
3. Un amico scarica il tuo progetto ed esegue `lake build`, e Lake inizia a compilare migliaia di file. Che cosa ha dimenticato il tuo amico?
:::
