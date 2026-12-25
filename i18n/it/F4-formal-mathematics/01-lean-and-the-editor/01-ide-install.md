---
title: Installazione
source: content/F4-formal-mathematics/01-lean-and-the-editor/01-ide-install.md
source_hash: "0e829b57"
translator: agent
reviewed_by: ""
---

Una dimostrazione su carta viene verificata da chi la legge. In questo libro, un programma verifica la dimostrazione. Questa sezione dice che tipo di programma è, cosa installi e come passare da zero a un primo file che Lean accetta.

::: definition def:ide-proof-assistant (Assistente di dimostrazione) {lean="none: a proof assistant is the system itself, not an object inside it"}
Un **assistente di dimostrazione** è un programma che verifica dimostrazioni scritte in un linguaggio formale. Ogni definizione, enunciato e dimostrazione è scritto in un linguaggio con regole esatte. Il programma controlla ogni passaggio di ogni dimostrazione rispetto alle regole di una logica, fino agli assiomi. Mentre scrivi, mostra che cosa resta da dimostrare.
:::

Il programma non trova la maggior parte delle dimostrazioni per te. Le idee le metti tu, e il programma verifica che formino una dimostrazione.

Lean 4 è l'assistente di dimostrazione di questo libro [@demoura2021]. È anche un linguaggio di programmazione, e gran parte di Lean è scritto in Lean. Un file di Lean può contenere definizioni, enunciati, dimostrazioni e programmi, e Lean legge tutto allo stesso modo. Il Capitolo 2 mostra perché una dimostrazione e un programma possono essere la stessa cosa.

## Le parti che installi

Lean è composto da parti, ognuna con il proprio compito. La @fig:ide-toolchain le mostra come strati, ciascuno poggia su quello sottostante.

- `elan` installa versioni di Lean e sceglie quella giusta per ogni progetto. Installi elan una volta sola. Tiene più versioni una accanto all'altra.
- La toolchain è una versione di Lean. Contiene il programma `lean`, che verifica un file, e il programma `lake`, che compila un progetto con molti file. Una toolchain ha un nome come `leanprover/lean4:v4.36.0`.
- Mathlib è la libreria di matematica per Lean [@mathlib2020]. Non fa parte di Lean. Ogni progetto che la usa ne ha una propria copia, di una versione indicata dal progetto stesso.
- Il tuo progetto è una cartella con i tuoi file e due piccoli file che indicano le versioni di Lean e Mathlib.

::: figure fig:ide-toolchain {fig=f4-ide-toolchain width=1.0}
I quattro strati sotto un progetto Lean. Dal basso: elan, che installa e sceglie le toolchain; la toolchain, con Lean e Lake; Mathlib; e il tuo progetto. A destra c'è il file che fissa la versione di ogni strato. Le versioni sono quelle che usa questo libro.
:::

Sopra queste parti c'è l'editor. Lean funziona meglio con VS Code e la sua estensione «Lean 4». L'estensione avvia Lean in background, gli invia il file ogni volta che scrivi e mostra le risposte: gli errori sotto il codice e lo stato della dimostrazione in un riquadro separato.

## Installazione sul tuo computer

I passaggi seguenti seguono le istruzioni ufficiali del progetto Lean. Prima di iniziare, controlla eventuali modifiche su `lean-lang.org/install`.

1. Installa VS Code da `code.visualstudio.com`.
2. In VS Code, apri la vista «Extensions», cerca «Lean 4» e installa l'estensione del publisher `leanprover` (il suo id è `leanprover.lean4`).
3. L'estensione apre una guida di configurazione. Seguila. Installa elan, ed elan installa una toolchain.

Se preferisci installare elan manualmente, il comando su Linux e macOS è quello seguente. Su Windows, la pagina manuale delle istruzioni di installazione dà un comando per PowerShell.

```text
curl https://elan.lean-lang.org/elan-init.sh -sSf | sh
```

Dopo l'installazione, un nuovo terminale riconosce i comandi `elan`, `lean` e `lake`. Verifica con `lean --version`, che stampa la versione della toolchain predefinita.

## Un progetto con Mathlib

Lean senza una libreria conosce i numeri naturali, le liste e la logica, ma non i numeri reali, i gruppi o gli spazi vettoriali. Per quelli serve Mathlib, e Mathlib richiede un progetto. Il modo ufficiale di crearne uno è il comando seguente, nella cartella dove il progetto deve trovarsi.

```text
lake +leanprover-community/mathlib4:lean-toolchain new my_project math
cd my_project
lake exe cache get
```

La prima riga chiede a elan la toolchain che usa l'ultima versione di Mathlib ed esegue Lake da essa. La parola `new` crea un progetto, `my_project` è il suo nome e `math` è il modello per un progetto che dipende da Mathlib. Lake scarica quindi il sorgente di Mathlib nel progetto. L'ultima riga scarica la forma compilata di Mathlib, che occupa qualche gigabyte di spazio su disco. La @sec:ide-project dice che cosa è ogni file del progetto e perché la forma compilata vale il download.

Ora avvia VS Code e apri la cartella `my_project` con «Open Folder». Apri il file `MyProject/Basic.lean`, cancellane la riga e scrivi le due righe seguenti.

```lean
import Mathlib

#eval 2 + 2
```

Si apre un riquadro a destra: l'infoview. Metti il cursore sull'ultima riga. Dopo qualche secondo, l'infoview mostra `4`. La prima volta richiede più tempo, perché Lean carica tutto Mathlib dal disco. Se vedi `4`, tutto funziona.

::: pitfall pit:ide-open-folder (Apri la cartella, non il file)
Se apri un singolo file `.lean`, VS Code non sa a quale progetto appartiene. Lean usa allora la sua toolchain predefinita senza Mathlib, e la riga `import Mathlib` produce un errore. Apri sempre la cartella del progetto, quella che contiene `lakefile.toml`. Lo stesso errore si verifica se crei un nuovo file fuori dalla cartella del progetto.
:::

## L'editor web

Puoi provare Lean senza alcuna installazione. La pagina `live.lean-lang.org` esegue Lean e Mathlib su un server e mostra l'editor e l'infoview nel browser. Scrivi le due righe di sopra, metti il cursore sull'ultima riga e vedi `4`.

L'editor web è utile per una prima prova, per i listati brevi di questo capitolo e per una domanda ad altre persone (la @sec:ide-help). Ha dei limiti. Il server sceglie la versione di Lean e Mathlib, e la versione cambia. I tuoi file restano nel browser e non puoi creare un progetto con molti file. Un file lungo è lento. Usalo per iniziare e passa al tuo computer per il Capitolo 2.

::: check chk:ide-install
1. Quale dei quattro strati della @fig:ide-toolchain usa ciascuno di questi comandi: `elan`, `lake build`, `lean --version`?
2. Apri il file `Basic.lean` del tuo progetto da solo e `import Mathlib` è sottolineato in rosso. Che cosa fai?
3. Noma due cose che l'editor web non può fare e che un'installazione sul tuo computer può fare.
:::
