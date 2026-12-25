---
title: "Tipi semplici e la normalizzazione secondo Tait"
source: content/F7-type-theory/02-simple-types/index.md
source_hash: "8bb1cadc"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 si è concluso con un problema. Nel calcolo non tipato ogni termine può essere applicato a ogni termine, anche a sé stesso, e così alcuni termini, come $\Omega = (\lambda x.x x)(\lambda x.x x)$, si riducono all'infinito. Questo capitolo aggiunge i tipi. Un tipo dice a che cosa un termine può essere applicato: un termine di tipo $o \to o$ prende un argomento di tipo $o$ e dà un valore di tipo $o$. Un termine che applica $x$ a sé stesso non ha allora nessun tipo, poiché $x$ avrebbe bisogno di un tipo $A$ che sia allo stesso tempo il tipo $A \to B$ di una funzione su $A$. La @fig:stlc-opening mostra un termine tipato e la derivazione che gli assegna il tipo.

::: figure fig:stlc-opening {fig=f7-stlc-opening width=1.0}
Il termine $\lambda f{:}o \to o.\lambda x{:}o.f(f x)$ e il suo tipo. A sinistra, la derivazione di tipizzazione: ogni riga è un giudizio di tipizzazione, e ogni barra è una regola, con il nome a destra. A destra, l'albero del termine, con il tipo di ogni nodo. Le due figure hanno la stessa forma: ogni nodo dell'albero è la conclusione di una regola.
:::

Il capitolo definisce il λ-calcolo con tipi semplici, in cui i tipi sono costruiti a partire da tipi base con la freccia. Definisce anche il giudizio di tipizzazione $\Gamma \vdash M : A$, che dice che il termine $M$ ha tipo $A$ quando le sue variabili libere hanno i tipi che $\Gamma$ elenca. I tipi sono conservati dalla β-riduzione, e un termine puro chiuso che ha un tipo ha un tipo principale, di cui tutti i suoi tipi sono istanze; l'unificazione di Robinson lo calcola. I teoremi principali riguardano la normalizzazione. Ogni termine tipato ha una forma normale, per una dimostrazione che Turing mise per iscritto, che sceglie i redex per la dimensione dei loro tipi. Ogni riduzione di un termine tipato termina, per il metodo di Tait, con un predicato sui termini per ogni tipo. L'ultima sezione si chiede che cosa calcolino i termini tipati: sui numerali di Church, solo i polinomi estesi, una piccola classe di funzioni. Il pacchetto Go `examples/F7/stlc` verifica i termini e stampa le loro derivazioni, inferisce i tipi principali con un registro dell'unificazione, e normalizza i termini con il grado di ogni redex. Con esso, ogni tipo e ogni riduzione nel testo possono essere verificati al calcolatore.

## Obiettivi

Dopo questo capitolo sei in grado di:

- scrivere la derivazione di tipizzazione di un termine con tipi semplici, nello stile di Church e nello stile di Curry;
- dimostrare le proprietà fondamentali della tipizzazione, come il lemma di generazione e la conservazione del tipo, per induzione sui termini e sulle derivazioni;
- trovare il tipo principale di un termine non tipato per mezzo di equazioni di tipo e unificazione, oppure mostrare che non ne ha nessuno;
- dimostrare la normalizzazione debole per gradi dei redex, e la normalizzazione forte con il metodo di Tait dei termini riducibili;
- calcolare con i numerali di Church su un tipo semplice, e dire perché il calcolo tipato non può calcolare il predecessore su quel tipo né interpretare sé stesso.

## Prerequisiti

Ti serve il Capitolo 1: λ-termini puri, sostituzione (@def:ulc-substitution), β-riduzione (@def:ulc-beta-eta), e i termini debolmente e fortemente normalizzanti (@def:ulc-normalizing). Da F2 ti serve l'[[induction-on-formulas|induzione sulle formule]], poiché i tipi sono costruiti come le formule e le dimostrazioni procedono per induzione sui tipi. Da F4 ti servono i tipi funzione di Lean (@def:typ-function-type) e il verificatore dei tipi dell'@alg:typ-type-check, che questo capitolo legge come un insieme di regole.
