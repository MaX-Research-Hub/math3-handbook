---
title: Comprensione ingenua e paradosso di Russell
source: content/F3-set-theory/01-paradoxes-axioms/01-zfc-russell.md
source_hash: "889a9891"
translator: agent
reviewed_by: ""
---

Prendi la proprietà «$x$ è un numero naturale maggiore di 5». Definisce l'insieme $\{6, 7, 8, \dots\}$. Prendi la proprietà «$x$ è un insieme con due elementi». Definisce un insieme? In F1 la risposta sembrava sì, poiché ogni proprietà sembrava definire l'insieme degli oggetti che la soddisfano. Questa sezione mostra che la risposta è no e che il motivo non è un dettaglio. Alcune proprietà non definiscono alcun insieme.

## La regola di comprensione

I primi autori che trattarono gli insiemi, Cantor e Frege, usarono gli insiemi come estensioni delle proprietà. La regola da loro usata si chiama comprensione.

> *Comprensione ingenua.* Per ogni proprietà $P(x)$ esiste un insieme $\{x : P(x)\}$ i cui elementi sono esattamente gli oggetti $x$ che soddisfano la proprietà $P$.

La regola è naturale e la maggior parte degli insiemi di F1 deriva da essa. L'insieme $\{x \in \mathbb{R} : x^2 < 2\}$ deriva dalla proprietà «$x$ è un numero reale e $x^2 < 2$». L'insieme vuoto deriva dalla proprietà «$x \ne x$». Se la regola fosse vera, basterebbe da sola per tutta la teoria degli insiemi.

La regola non è vera. Nel giugno 1902 Bertrand Russell scrisse a Gottlob Frege che essa porta a una contraddizione, e Frege rispose che il fondamento del suo lavoro sull'aritmetica era venuto meno [@vanheijenoort1967]. F1 ha dimostrato la contraddizione nel @thm:russell. La dimostriamo qui di nuovo, nella forma usata in questo capitolo.

## Il paradosso di Russell

::: example ex:zfc-russell-set (La raccolta di Russell)
Sia $R$ la raccolta di tutti gli insiemi $x$ tali che $x \notin x$. La maggior parte degli insiemi che conosci appartiene a $R$. L'insieme $\{1, 2\}$ non è un elemento di sé stesso, quindi $\{1, 2\} \in R$. L'insieme $\mathbb{N}$ non è un numero naturale, quindi $\mathbb{N} \in R$. Un insieme $x$ con $x \in x$ sarebbe strano e nessun insieme di F1 lo è. Ma la comprensione non vieta tali insiemi e afferma che $R$ è un insieme.
:::

Ora chiediti se $R \in R$. La @fig:zfc-russell mostra i due casi.

- Se $R \in R$, allora $R$ soddisfa la proprietà che definisce $R$, quindi $R \notin R$.
- Se $R \notin R$, allora $R$ soddisfa la proprietà «$x \notin x$», quindi $R \in R$.

Ogni caso porta all'altro, quindi $R \in R$ se e solo se $R \notin R$. Questa è una contraddizione. Quindi la comprensione è falsa: la proprietà «$x \notin x$» non definisce alcun insieme. Questo ragionamento è il **paradosso di Russell**.

::: figure fig:zfc-russell {fig=f3-zfc-russell width=0.85}
I due casi del paradosso di Russell. A sinistra: se $R$ è dentro la raccolta $R$, allora non soddisfa la condizione $x \notin x$, quindi deve essere fuori. A destra: se $R$ è fuori, soddisfa la condizione, quindi deve essere dentro. Le frecce girano senza fine, e nessuno dei due casi è stabile.
:::

La dimostrazione non usa alcun fatto sugli insiemi. Usa solo la logica di una relazione $\in$. Supponiamo che un certo $r$ abbia questa proprietà: per ogni $x$, $x \in r$ se e solo se $x \notin x$. Prendi $x = r$: allora $r \in r$ se e solo se $r \notin r$, il che è falso. Quindi nessun $r$ soddisfa questa proprietà. Lo stesso ragionamento mostra che nessun barbiere rade esattamente le persone che non si radono da sole. Usiamo questa forma del ragionamento nel @thm:zfc-no-universal-set e la Sezione 1.8 la scrive in Lean.

## Il paradosso di Cantor

Il teorema di Cantor dà un secondo paradosso. Per il @thm:cantor-power-set, nessun insieme $A$ ha una suriezione sul proprio insieme delle parti $\mathcal{P}(A)$. Supponiamo che la comprensione dia l'insieme $U = \{x : x = x\}$ di tutti gli insiemi. Ogni sottoinsieme di $U$ è un insieme, quindi è un elemento di $U$, e $\mathcal{P}(U) \subseteq U$. Allora l'applicazione che manda $x$ in $x$ quando $x \subseteq U$ e in $\emptyset$ altrimenti è una suriezione da $U$ su $\mathcal{P}(U)$. Questo contraddice il teorema di Cantor. Cantor descrisse un paradosso di questo tipo in una lettera a Dedekind del 1899, tradotta nella raccolta di van Heijenoort [@vanheijenoort1967]. Ogni insieme è un sottoinsieme di $U$, quindi l'applicazione manda ogni $x$ in $x$. La dimostrazione del teorema di Cantor costruisce quindi l'insieme diagonale $\{x \in U : x \notin x\}$, che è l'insieme di Russell $R$. Quindi i due paradossi sono un unico ragionamento.

## Il paradosso di Burali-Forti

Esiste un terzo paradosso, sugli ordinali, che il Capitolo 3 definisce. Gli ordinali sono ben ordinati per grandezza. Se formassero un insieme, tale insieme sarebbe un ordinale più grande di ogni ordinale, quindi più grande di sé stesso. Questo è il paradosso di Burali-Forti. Qui lo enunciamo solo per nominarlo, e il Capitolo 3 lo dimostra per intero. Mostra che la raccolta di tutti gli ordinali non è un insieme.

## La via d'uscita

I tre paradossi hanno una sola fonte. Ciascuno prende una raccolta troppo grande, la raccolta di tutti gli insiemi con una data proprietà, e la tratta come un insieme. Gli assiomi di Zermelo del 1908 [@zermelo1908] eliminano la fonte. Ti permettono di formare $\{x : P(x)\}$ solo quando lo ritagli da un insieme $A$ che hai già:
$$ \{x \in A : P(x)\} . $$
Questo è l'assioma di separazione della Sezione 1.3. Gli altri assiomi affermano che alcuni insiemi esistono: l'insieme vuoto, le coppie, le unioni, gli insiemi delle parti, un insieme infinito e le immagini. Con questa regola, il ragionamento di Russell non porta più a una contraddizione. Fornisce un teorema: per ogni insieme $A$, l'insieme $\{x \in A : x \notin x\}$ non è un elemento di $A$. Quindi nessun insieme contiene tutti gli insiemi (@thm:zfc-no-universal-set).

Esiste una seconda via d'uscita, proposta da Russell nel 1908 [@russell1908]. Ogni oggetto riceve un tipo e un insieme può contenere solo oggetti di un tipo inferiore, quindi la domanda «$x \in x$?» non si può porre. La teoria dei tipi di Lean deriva da questa idea e la Sezione 1.8 mostra come essa tratta gli insiemi. Questo libro segue Zermelo e i suoi insiemi vivono tutti in un unico universo con un'unica relazione $\in$.

::: check chk:zfc-russell
1. Sia $A = \{1, \{1\}, \{\{1\}\}\}$. Quali elementi $x$ di $A$ soddisfano $x \in A$ e $x \notin x$? L'insieme $\{x \in A : x \notin x\}$ è un elemento di $A$?
2. Nella forma del ragionamento con il barbiere, che cosa fa la parte di $r$ e che cosa quella di $x \in y$?
3. Perché l'insieme diagonale nella dimostrazione del teorema di Cantor, per l'applicazione nel testo, è uguale all'insieme di Russell?
:::
