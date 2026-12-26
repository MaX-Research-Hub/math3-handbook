---
title: Le verifiche
source: content/F4-formal-mathematics/11-math3-lean/03-m3l-checks.md
source_hash: "b6fbc298"
translator: agent
reviewed_by: ""
---

Una dichiarazione legata promette più di un nome. Per i volumi di scuola e del primo livello universitario, una dichiarazione legata deve avere una dimostrazione completa che usi solo i tre assiomi standard della @def:tac-standard-axioms. I programmi verificano questo a ogni modifica.

## Assiomi e sorry

Il programma `lake exe checkaxioms` importa le librerie e raccoglie gli assiomi di ogni dichiarazione del pacchetto. Fallisce quando una dichiarazione usa un assioma diverso da `propext`, `Classical.choice` e `Quot.sound`. L'assioma `sorryAx`, la traccia di `sorry`, è ammesso in un solo punto: in una dichiarazione di `Exercises` che non porta etichetta, cioè in uno scheletro.

::: proposition prop:m3l-axioms-check (Che cosa accetta checkaxioms) {lean="none: a fact about a tool, not a statement in Lean"}
Sia $d$ una dichiarazione di una libreria principale o di `Solutions`. Allora `checkaxioms` accetta $d$ esattamente quando ogni assioma che `#print axioms d` elenca è uno tra `propext`, `Classical.choice` e `Quot.sound`.
:::

::: proof
Il comando `#print axioms` chiama la funzione `collectAxioms` di Lean su $d$ e stampa il risultato. Il programma `checkaxioms` chiama la stessa funzione su $d$, in un ambiente che contiene $d$ e tutto ciò che $d$ usa, quindi ottiene la stessa lista. Poi rifiuta $d$ quando la lista contiene un assioma $a$ non ammesso. Fuori da `Exercises`, $a$ è ammesso esattamente quando è uno dei tre assiomi standard. Quindi $d$ viene rifiutato esattamente quando la lista stampata contiene un altro assioma.
:::

La libreria di test contiene un teorema con `sorry` e uno con un assioma aggiuntivo, e il programma li segnala.

```text
Math3Test.double_ne_one (Math3Test) uses [Math3Test.fixtureAxiom]
Math3Test.fixtureAxiom (Math3Test) uses [Math3Test.fixtureAxiom]
Math3Test.open_case (Math3Test) uses [sorryAx]
checkaxioms: 26 declaration(s) checked, 3 use an axiom that is not allowed
```

Un assioma dipende da sé stesso, quindi anche l'assioma del test viene segnalato. Esistono assiomi meno evidenti. La tattica `native_decide` esegue codice compilato e si fida del suo risultato, e Lean registra questa fiducia come un assioma.

```lean
theorem two_pow_ten : (2 : ℕ) ^ 10 = 1024 := by
  native_decide

#print axioms two_pow_ten
```

```text
'two_pow_ten' depends on axioms: [propext, two_pow_ten._native.native_decide.ax_1_1]
```

Quindi `checkaxioms` rifiuta `native_decide`. La tattica `decide` dimostra lo stesso fatto nel kernel, con `propext` come unico assioma.

## Import

Il programma `lake exe checkimports` legge le righe `import` di ogni file e le confronta con `volumes.json`. Legge solo il testo sorgente, quindi si esegue in un secondo e prima di qualsiasi compilazione. Un file di un volume può importare Lean, Mathlib, Core, il proprio volume e i volumi richiesti dal suo volume, direttamente o attraverso altri. Nessun file importa tutto `Mathlib`, e nessuna libreria principale importa `Exercises` o `Solutions`. I test contengono tre file che violano queste regole di proposito. Il programma vi segnala 8 problemi, tra cui questi.

```text
Math3/A1/Bad.lean: import Mathlib: import the narrow Mathlib modules, not `Mathlib`
Math3/A1/Bad.lean: import Math3.A2.Basic: A1 does not require A2 in volumes.json
Math3/Core/Bad.lean: import Math3.F1.Basic: Math3.Core imports only Lean, Std, Batteries and Mathlib
```

## Il test golden

Anche il programma `bookexport` ha bisogno di un test. Un *test golden* esegue un programma su dati fissi e confronta il risultato con un file conservato nel repository, il file golden. I dati sono il modulo di test `Math3Test.Fixture`, con una dichiarazione per ogni stato, e il file golden è `tests/golden/fixture.json`. Il programma non scrive alcuna marca temporale e ordina le voci, quindi gli stessi dati producono lo stesso file, byte per byte. Una modifica di `bookexport` che cambia il risultato fa fallire il test finché qualcuno non aggiorna il file golden nella stessa pull request, di proposito.

## Lo script delle verifiche

L'*integrazione continua* è la pratica di eseguire tutte le verifiche di un progetto a ogni modifica proposta, su una macchina pulita, prima che la modifica venga integrata. In math3-lean uno script shell, `scripts/ci.sh`, esegue tutte le verifiche in ordine e si ferma al primo errore. GitHub esegue lo script a ogni pull request, e lo stesso script viene eseguito manualmente su un server del progetto. La @fig:m3l-ci mostra i passaggi.

::: figure fig:m3l-ci {fig=f4-m3l-ci width=1.0}
I passaggi di `scripts/ci.sh` in ordine, con i secondi che ogni passaggio ha richiesto in un'esecuzione al pin, con i file compilati di esecuzioni precedenti già presenti. Il primo passaggio cerca nel testo le lineette e le scappatoie come `sorry`, `axiom` e `native_decide` nelle librerie principali e in Solutions. Le verifiche degli assiomi e degli import vengono eseguite una volta anche su file che devono fallire, così che una verifica difettosa non possa passare in silenzio.
:::

Le librerie principali vengono compilate con `--wfail`, che trasforma ogni avviso in un errore. Un file con `sorry` fa quindi fallire la compilazione, così come un file che usa un nome deprecato (Sezione 11.4).

L'ultimo passaggio scrive `book.json`. Nell'esecuzione della @fig:m3l-ci, `checkaxioms` ha controllato 4948 dichiarazioni, e il `book.json` scritto dallo script era uguale, byte per byte, alla copia nel manuale. Così chiunque disponga del commit fissato può ricompilare il file che il libro usa e confrontarlo.

::: check chk:m3l-checks
1. Un teorema di A1 è dimostrato con `native_decide`. Quali passaggi dello script lo rifiutano?
2. Perché lo script esegue `checkaxioms` sul modulo di test, dove deve fallire?
3. Perché `bookexport` non deve scrivere alcuna marca temporale?
:::
