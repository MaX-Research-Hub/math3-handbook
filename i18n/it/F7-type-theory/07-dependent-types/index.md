---
title: "Tipi dipendenti: Π, Σ e il λ-cubo"
source: content/F7-type-theory/07-dependent-types/index.md
source_hash: "a081f921"
translator: agent
reviewed_by: ""
---

Nel Sistema F un tipo può dipendere da un tipo. In questo capitolo un tipo dipende da un termine. Il tipo $\mathrm{Vec}\,n$ dei vettori di lunghezza $n$ varia al variare di $n$, e il tipo di append calcola la lunghezza del risultato (@fig:dept-opening). Due costruttori di tipi portano questa dipendenza: il tipo Π delle funzioni il cui tipo di risultato dipende dall'argomento, e il tipo Σ delle coppie il cui secondo tipo dipende dalla prima componente.

::: figure fig:dept-opening {fig=f7-dept-opening width=1.0}
Unire un vettore di lunghezza $2$ a uno di lunghezza $3$. Il tipo di $\mathrm{append}$ è un tipo Π sulle due lunghezze, e il suo tipo di risultato $\mathrm{Vec}\,(n + m)$ le contiene. Con $n = 2$ e $m = 3$ è $\mathrm{Vec}\,(2 + 3)$, che si calcola come $\mathrm{Vec}\,5$.
:::

Barendregt mise le tre direzioni di dipendenza sugli assi di un cubo, con il calcolo con tipi semplici in un vertice e il calcolo delle costruzioni nel vertice opposto. Un verificatore per tipi dipendenti deve calcolare, poiché $\mathrm{Vec}\,(2 + 3)$ e $\mathrm{Vec}\,5$ sono lo stesso tipo. Il pacchetto Go `examples/F7/dept` è un tale verificatore. Lean è l'esempio di riferimento, poiché il suo kernel è una teoria dei tipi dipendenti.

## Obiettivi

Dopo questo capitolo sei in grado di:

- scrivere le regole per i tipi Π e i tipi Σ, con la freccia e $\forall$ come casi di Π;
- spiegare perché `Exists` in Lean non ha prima proiezione;
- definire un sistema di tipi puro, collocare un sistema nel λ-cubo e dimostrare la conservazione del tipo;
- esporre il calcolo delle costruzioni e codificarvi la logica del secondo ordine e l'uguaglianza di Leibniz;
- controllare termini con regole bidirezionali e normalizzazione per valutazione;
- leggere un termine Lean con argomenti impliciti come termine del kernel.

## Prerequisiti

Da F4: il tipo di funzione dipendente (@def:typ-dependent-function-type), l'uguaglianza definizionale (@def:typ-definitional-equality) e le proposizioni come tipi (@def:typ-propositions-as-types). Da F2: le regole per i quantificatori (@def:fnd-forall-rules). Dal Capitolo 2: le regole di tipizzazione e la generazione (@def:stlc-typing, @prop:stlc-generation). Dal Capitolo 5: il Sistema F (@def:sysf-typing). Il Capitolo 6 dà il metodo alla base del teorema di normalizzazione della @sec:dept-coc (@thm:girsn-girard).
