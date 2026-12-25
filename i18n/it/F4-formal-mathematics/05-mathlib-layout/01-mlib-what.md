---
title: Che cos'è Mathlib
source: content/F4-formal-mathematics/05-mathlib-layout/01-mlib-what.md
source_hash: "372a5788"
translator: agent
reviewed_by: ""
---

Un assistente di dimostrazione senza libreria può verificare le dimostrazioni, ma ogni utente deve prima definire i numeri reali e costruire l'algebra lineare da zero. Una libreria fa questo lavoro una volta sola, per tutti gli utenti.

**Mathlib** è la libreria di matematica di Lean 4. È un unico repository su GitHub, scritto e rivisto da una comunità di volontari, e contiene definizioni, teoremi con le loro dimostrazioni e tattiche. Il progetto math3-lean di questo libro dipende da Mathlib in una versione fissa, il pin: tag `v4.36.0`, commit `fc4f59e5` del 2026-11-16. Ogni numero in questo capitolo è stato contato al pin.

## Quanto è grande

Un programma Lean può leggere l'ambiente, la tabella di tutte le dichiarazioni che gli import portano. Il programma qui sotto conta le dichiarazioni dei moduli il cui nome inizia con `Mathlib`, e salta i nomi che Lean genera per il proprio uso, come le definizioni ausiliarie di un `match`:

```lean
open Lean in
#eval show CoreM Unit from do
  let env ← getEnv
  let mut thms := 0
  let mut defs := 0
  let mut other := 0
  for (n, c) in env.constants.map₁.toList do
    if n.isInternalDetail then continue
    let some i := env.getModuleIdxFor? n | continue
    unless (`Mathlib).isPrefixOf env.header.moduleNames[i.toNat]! do continue
    match c with
    | .thmInfo _ => thms := thms + 1
    | .defnInfo _ => defs := defs + 1
    | _ => other := other + 1
  IO.println s!"theorems {thms}, definitions {defs}, other {other}"
```

```text
theorems 272821, definitions 76734, other 13664
```

Le altre dichiarazioni sono tipi induttivi, costruttori, ricursori e assiomi, e un'istanza conta come una definizione. Dei 11125 moduli dell'ambiente, 8713 appartengono a Mathlib: gli 8712 file della cartella `Mathlib` e il file `Mathlib.lean`, che importa tutti gli altri. I file hanno 2 368 060 righe, commenti e righe vuote inclusi. La storia git di Mathlib fino al pin ha commit firmati con 877 nomi di autore.

## Come è cresciuta

Mathlib è nata nell'estate del 2017, quando gran parte della libreria principale di Lean 3 uscì dal repository del sistema in un nuovo repository. Mario Carneiro e Johannes Hölzl, alla Carnegie Mellon University, la guidarono inizialmente [@mathlib2020]. Due anni dopo contava 140 000 righe di codice senza commenti né righe vuote, con 73 contributori e 11 manutentori.

Lean 4 non è compatibile con Lean 3, quindi la libreria dovette essere trasferita. La comunità scrisse uno strumento, mathport, che tradusse i file di Lean 3, e le persone correggevano il suo output file per file. Questo divenne uno sforzo coordinato nell'autunno del 2022 [@baanen2025], e il trasferimento fu dichiarato completo il 2023-07-16 [@mathlibport2023]. Dopo il trasferimento, il lavoro continuò in Mathlib 4, e la libreria di Lean 3, ora chiamata mathlib3, fu archiviata. La @fig:mlib-growth mostra le due librerie.

::: figure fig:mlib-growth {fig=f4-mlib-growth width=0.8}
Righe di Lean in mathlib3 e in Mathlib 4, commenti inclusi, dal 2017 al pin, contate ogni sei mesi dalla storia git dei due repository. La banda indica il trasferimento. Le due curve si sovrappongono lì, poiché i file esistevano in entrambe le librerie.
:::

## Una sola libreria

Una libreria può essere un piccolo nucleo con molti progetti separati sopra di esso. Mathlib ha scelto la strada opposta. Gli autori del primo articolo su Mathlib scrivono che, invece di costruire i loro progetti su una libreria generica, i matematici «integrarono i loro progetti tra loro e con mathlib stessa» [@mathlib2020]. Un nuovo risultato sui gruppi va nella cartella dei gruppi, non in un pacchetto separato.

Una sola libreria ha un costo e un beneficio. Il costo: ogni modifica deve mantenere corretti tutti gli 8712 file, e una modifica a un file fondamentale fa verificare a Lean migliaia di file di nuovo (Sezione 5.3). Il beneficio: ogni lemma è in un solo posto con un solo nome, e una dimostrazione in algebra lineare può usare un lemma di topologia senza un ponte tra due librerie. La Sezione 5.6 torna su questa regola.

## Come entra una modifica

Una modifica a Mathlib segue il percorso della @fig:mlib-review. L'autore lavora su un ramo e apre una pull request su GitHub. Un programma di integrazione continua, detto CI, compila l'intera libreria con la modifica, esegue i linter della Sezione 5.6 ed esegue i test. I revisori commentano, e l'autore modifica il ramo finché non sono d'accordo. Un manutentore approva quindi la modifica. Nel 2025 Mathlib aveva circa 30 manutentori, ciascuno per alcune aree [@baanen2025]. L'ultimo passo è un bot, bors, che ricompila la modifica sopra il ramo `master` corrente e la integra solo se la compilazione riesce.

::: figure fig:mlib-review {fig=f4-mlib-review width=1.0}
Il percorso di una modifica a Mathlib. La CI compila la libreria ed esegue i linter e i test su ogni versione della pull request. Una richiesta di modifiche rimanda l'autore al ramo. Dopo che un manutentore approva, il bot bors ricompila la modifica sopra `master` ancora una volta, e la integra.
:::

L'articolo del 2025 conta circa 1500 pull request aperte alla volta [@baanen2025]. Ognuna aspetta un revisore, quindi una pull request piccola che segue le convenzioni di questo capitolo entra prima.

## Il pin

Mathlib cambia ogni giorno, quindi un progetto fissa una versione, come fa math3-lean con il suo pin, e passa a una nuova quando lo sceglie. I listati di questo libro compilano al pin. Con una versione successiva, la maggior parte compila ancora, e gli altri falliscono con un messaggio che indica la modifica (Sezione 5.6).

::: check chk:mlib-what
1. Perché il programma di questa sezione salta i nomi per cui `isInternalDetail` è vero?
2. Il numero di teoremi è circa 3,5 volte quello delle definizioni. Da' una ragione legata al modo in cui si costruisce una libreria di matematica.
3. Perché bors ricostruisce una modifica dopo che la CI l'ha già costruita?
:::
