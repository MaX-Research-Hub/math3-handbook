---
title: "Il Sistema F e la parametricità"
source: content/F7-type-theory/05-system-f/index.md
source_hash: "fa301b4b"
translator: agent
reviewed_by: ""
---

Nel λ-calcolo con tipi semplici del Capitolo 2 l'identità sui booleani e l'identità sui numeri sono due termini distinti, e un programma che inverte liste deve essere riscritto per ogni tipo di elementi. Nel Sistema F un programma così si scrive una volta sola. Il sistema aggiunge variabili per i tipi, una λ che le lega e l'applicazione di un termine a un tipo. L'identità diventa un unico termine di tipo $\forall X.X \to X$, che possiamo usare con ogni tipo, compreso il suo (@fig:sysf-opening).

::: figure fig:sysf-opening {fig=f7-sysf-opening width=1.0}
Un'identità polimorfa usata con tre tipi. Il termine $\mathrm{id} = \Lambda X.\lambda x{:}X.x$ di tipo $\forall X.X \to X$ viene applicato ai tipi $\mathrm{Nat}$, $\mathrm{Bool}$ e $\forall X.X \to X$. Ogni applicazione dà l'identità del tipo, e la terza prende $\mathrm{id}$ stesso come argomento.
:::

Booleani, numeri, coppie, somme e liste diventano tipi costruiti con $\to$ e $\forall$, e il predecessore, che il Capitolo 2 ha dimostrato irraggiungibile, ha una definizione breve. Letto come logica, il Sistema F è la logica proposizionale del secondo ordine, in cui $\wedge$, $\vee$, $\bot$ ed $\exists$ sono definiti a partire da $\to$ e $\forall$. Un tipo $\forall X.A$ quantifica su tutti i tipi, sé stesso incluso, quindi il calcolo è forte e non ha modelli negli insiemi. L'ultima idea è la parametricità di Reynolds. Un termine di un tipo polimorfo non può osservare il tipo con cui è usato, quindi il suo tipo dà teoremi su di esso; per esempio, ogni termine chiuso di $\forall X.X \to X$ è l'identità. Il pacchetto Go `examples/F7/sysf` verifica termini del Sistema F, stampa le loro derivazioni, li normalizza contando i passi, e verifica il teorema gratuito delle liste.

## Obiettivi

Dopo questo capitolo sei in grado di:

- scrivere termini del Sistema F e verificarne i tipi, e dire perché la regola per $\forall$ ha una condizione;
- dimostrare la conservazione del tipo per il Sistema F e metterla in relazione con i termini cancellati nello stile di Curry;
- codificare booleani, numeri, prodotti, somme e liste nel Sistema F, e calcolare con essi, predecessore incluso;
- leggere il Sistema F come logica proposizionale del secondo ordine e definire i connettivi a partire da $\to$ e $\forall$;
- spiegare l'impredicatività, nel Sistema F e in `Prop` di Lean;
- enunciare e dimostrare il teorema di astrazione di Reynolds, e derivare teoremi gratuiti dai tipi.

## Prerequisiti

Ti serve il Capitolo 2: le regole di tipizzazione (@def:stlc-typing), il lemma di sostituzione (@prop:stlc-substitution), la conservazione del tipo (@thm:stlc-subject-reduction) e i limiti dei numerali su un solo tipo (@prop:stlc-no-predecessor). Dal Capitolo 3 ti servono i termini di prova (@def:cuho-proof-term) e la corrispondenza di Curry-Howard (@thm:cuho-curry-howard). Dal Capitolo 1 ti servono la sostituzione (@def:ulc-substitution) e il teorema di Church e Rosser (@thm:ulc-church-rosser). Da F4 ti servono le proposizioni come tipi (@def:typ-propositions-as-types) e gli universi (@def:typ-universe), e da F1 ti servono le [[relation|relazioni]]. La sezione di collegamento usa le trasformazioni naturali di F6.
