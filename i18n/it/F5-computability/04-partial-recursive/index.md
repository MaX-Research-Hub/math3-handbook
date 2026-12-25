---
title: "Funzioni ricorsive parziali e la tesi di Church-Turing"
source: content/F5-computability/04-partial-recursive/index.md
source_hash: "5ebdb9f5"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 si è concluso con una lezione: una classe di funzioni totali che può essere enumerata da un algoritmo lascia fuori qualche funzione totale calcolabile. Questo capitolo trova la via d'uscita. Aggiunge una regola in più alle regole del Capitolo 3, una ricerca illimitata: il più piccolo $y$ tale che $f(x, y) = 0$. La ricerca potrebbe non terminare mai, quindi le funzioni che essa fornisce sono parziali, come le funzioni calcolate dai programmi a registri. Sono le funzioni ricorsive parziali, dette anche funzioni μ-ricorsive.

Il teorema principale afferma che le funzioni ricorsive parziali sono esattamente le funzioni calcolabili del Capitolo 1. Una direzione compila ogni termine ricorsivo in un programma a registri. L'altra codifica ogni esecuzione di un programma con un numero, e trova l'esecuzione mediante una ricerca. Insieme al Capitolo 2 questo chiude un cerchio di simulazioni, disegnato nella @fig:murec-opening: macchine a registri, macchine di Turing e funzioni ricorsive parziali calcolano le stesse funzioni parziali. Il Capitolo 5 aggiunge il λ-calcolo al cerchio.

::: figure fig:murec-opening {fig=f5-murec-opening width=1.0}
Il cerchio delle simulazioni. Una freccia da un modello a un altro significa che ogni funzione parziale calcolata nel primo modello è calcolata nel secondo. Il nome della freccia indica il risultato che lo dimostra: il @thm:turm-simulates-regm e il @thm:turm-regm-simulates del Capitolo 2, il @thm:murec-recursive-computable e il @thm:murec-normal-form di questo capitolo. Le frecce tratteggiate verso e dal λ-calcolo sono dimostrate nel Capitolo 5.
:::

La coincidenza di tanti modelli, definiti in modi così diversi, è la principale evidenza a favore della tesi di Church-Turing: le funzioni calcolabili del Capitolo 1 sono esattamente le funzioni che qualche algoritmo calcola. La tesi non è un teorema, e il capitolo dice cosa afferma, cosa la sostiene e come il resto del volume la utilizza.

La prima sezione definisce la ricerca, e la seconda le funzioni ricorsive parziali, con le regole per comporre funzioni parziali. La terza compila termini ricorsivi in programmi a registri. La quarta codifica le configurazioni di una macchina a registri con numeri e dimostra che un passo è ricorsivo primitivo. Poi dimostra il teorema della forma normale di Kleene: ogni funzione calcolabile è $U(\mu s \, T(e, x, s))$ per certi $T$ e $U$ fissati, ricorsivi primitivi. La quinta deduce da ciò l'equivalenza dei modelli, e la sesta enuncia la tesi di Church-Turing. La settima legge gli stessi risultati in Mathlib. Il pacchetto Go `examples/F5/mu` valuta termini ricorsivi parziali con un budget, li compila in programmi a registri e calcola $T$ e $U$ su codici di esecuzioni. Con esso puoi verificare i numeri del capitolo di persona.

## Obiettivi

Dopo questo capitolo sei in grado di:

- valutare una minimizzazione e riconoscere quando è indefinita, sia perché non si trova alcun $y$ sia perché la ricerca incontra un valore indefinito;
- dimostrare che una funzione è ricorsiva parziale e comporre funzioni parziali con i domini corretti;
- compilare un termine ricorsivo parziale in un programma a registri e spiegare ogni blocco;
- codificare con numeri una configurazione di una macchina a registri e un'intera esecuzione, e verificare un'esecuzione con il predicato $T$ di Kleene;
- dimostrare il teorema della forma normale di Kleene e concludere che una sola ricerca illimitata basta;
- enunciare l'equivalenza tra macchine a registri, macchine di Turing e funzioni ricorsive parziali e usarla per passare da un modello all'altro;
- enunciare la tesi di Church-Turing, dire che cosa non afferma e usarla come la usa questo volume.

## Prerequisiti

Dal Capitolo 1 servono le funzioni parziali e la notazione $\simeq$ (@def:rgm-partial-function), le funzioni calcolabili (@def:rgm-computable), le configurazioni e le esecuzioni (@def:rgm-configuration), le macro (@prop:rgm-macro) e la numerazione dei programmi (@prop:rgm-numbering). Dal Capitolo 2 serve il @thm:turm-equivalence. Dal Capitolo 3 servono le funzioni ricorsive primitive (@def:prec-primitive-recursive), le regole di chiusura con minimizzazione limitata (@thm:prec-closure, @def:prec-bounded-minimization) e la codifica delle sequenze (@prop:prec-coding).
