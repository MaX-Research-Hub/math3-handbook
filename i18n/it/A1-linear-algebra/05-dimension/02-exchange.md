---
title: Il lemma di scambio
source: content/A1-linear-algebra/05-dimension/02-exchange.md
source_hash: "c68c4ca4"
translator: agent
reviewed_by: ""
---

Una lista indipendente e una lista generatrice tirano in direzioni opposte. Una lista indipendente non può essere troppo lunga, poiché più di $m$ vettori di $\mathbb{R}^m$ sono linearmente dipendenti. Una lista generatrice non può essere troppo corta, poiché un singolo vettore genera solo una retta. Il lemma di scambio afferma che in uno spazio vettoriale qualsiasi le liste indipendenti non sono mai più lunghe delle liste generatrici.

::: theorem thm:exchange (Lemma di scambio)
Siano $\mathbf{u}_1, \dots, \mathbf{u}_m$ vettori linearmente indipendenti che appartengono a $\operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_n)$. Allora $m \le n$.
:::

::: proof
Ogni $\mathbf{u}_j$ è una combinazione dei $\mathbf{w}_i$. Scriviamo
$$ \mathbf{u}_j = a_{1j}\mathbf{w}_1 + a_{2j}\mathbf{w}_2 + \dots + a_{nj}\mathbf{w}_n \qquad (j = 1, \dots, m), $$
e sia $A$ la matrice $n \times m$ con elementi $a_{ij}$. Supponiamo che $m > n$. Allora $A$ ha più colonne che righe e, per il @cor:more-unknowns, esiste un $\mathbf{c}$ non nullo in $\mathbb{R}^m$ tale che $A\mathbf{c} = \mathbf{0}$. Per questo $\mathbf{c}$,
$$ c_1\mathbf{u}_1 + \dots + c_m\mathbf{u}_m = \sum_{j=1}^{m} c_j \sum_{i=1}^{n} a_{ij}\mathbf{w}_i = \sum_{i=1}^{n} \Bigl( \sum_{j=1}^{m} a_{ij}c_j \Bigr) \mathbf{w}_i = \sum_{i=1}^{n} (A\mathbf{c})_i \, \mathbf{w}_i = \mathbf{0} . $$
Questa è una relazione di dipendenza tra gli $\mathbf{u}_j$, con coefficienti $c_j$ non tutti nulli. Ciò contraddice la loro indipendenza lineare, quindi $m \le n$.
:::

La dimostrazione non richiede che i $\mathbf{w}_i$ siano linearmente indipendenti, né che lo spazio sia $\mathbb{R}^n$. Trasforma il problema in un sistema omogeneo con $n$ equazioni, una per ogni $\mathbf{w}_i$, e $m$ incognite, una per ogni $\mathbf{u}_j$. La matrice $A$ può non essere unica quando i $\mathbf{w}_i$ sono linearmente dipendenti, ma qualsiasi scelta di $A$ funziona.

::: example ex:exchange-uses (Tre usi del lemma)
1. Qualsiasi $n + 1$ vettori di $\mathbb{R}^n$ sono linearmente dipendenti, poiché $\mathbf{e}_1, \dots, \mathbf{e}_n$ generano $\mathbb{R}^n$. Questa è di nuovo il @cor:more-unknowns.
2. I polinomi $1, x, \dots, x^n$ generano $\mathcal{P}_n$. Quindi qualsiasi $n + 2$ polinomi di grado al massimo $n$ sono linearmente dipendenti. Per esempio, $1 + x$, $x - x^2$, $x^2$ e $5$ sono linearmente dipendenti in $\mathcal{P}_2$, e lo sappiamo senza alcun calcolo.
3. Nessuna lista di $n$ vettori genera $\mathcal{P}$. Gli $n + 1$ monomi $1, x, \dots, x^n$ sono linearmente indipendenti (@ex:independent-polynomials), quindi non possono appartenere al sottospazio generato da $n$ vettori.
:::

## Scambio di Steinitz

Il lemma prende il nome da una dimostrazione più antica, pubblicata da Ernst Steinitz nel 1913 [@steinitz1913]. Quella dimostrazione inserisce i vettori $\mathbf{u}_j$ nella lista generatrice uno alla volta, ed elimina un vettore $\mathbf{w}_i$ a ogni passo, in modo che la lista mantenga la sua lunghezza e continui a generare lo spazio. Il passo si basa su un unico fatto.

Sia $\mathbf{w}_1, \dots, \mathbf{w}_n$ una lista generatrice di uno spazio $W$, e sia $\mathbf{u} = b_1\mathbf{w}_1 + \dots + b_n\mathbf{w}_n$ con $b_k \neq 0$. Sostituiamo $\mathbf{w}_k$ con $\mathbf{u}$. La nuova lista genera ancora $W$, poiché
$$ \mathbf{w}_k = \frac{1}{b_k}\Bigl( \mathbf{u} - \sum_{i \neq k} b_i\mathbf{w}_i \Bigr) $$
appartiene al sottospazio generato dalla nuova lista, e quindi, per l'@eq:span-extra, il sottospazio generato non cambia. La @fig:exchange-step illustra un passo in $\mathbb{R}^3$.

::: figure fig:exchange-step {fig=a1-exchange-step width=0.9}
Un passo di scambio. (a) I vettori $\mathbf{w}_1$ e $\mathbf{w}_2$ generano un piano $W$, e $\mathbf{u} = \mathbf{w}_1 + \mathbf{w}_2$ vi appartiene. (b) Il peso di $\mathbf{w}_1$ non è 0, quindi $\mathbf{u}$ prende il posto di $\mathbf{w}_1$, e $\mathbf{u}$, $\mathbf{w}_2$ generano lo stesso piano.
:::

Ora prendiamo $\mathbf{u}_1, \dots, \mathbf{u}_m$ linearmente indipendenti in $W$. Scriviamo $\mathbf{u}_1$ come combinazione dei $\mathbf{w}_i$. Non tutti i coefficienti sono nulli, poiché $\mathbf{u}_1 \neq \mathbf{0}$, quindi un $\mathbf{w}_i$ può uscire e $\mathbf{u}_1$ può entrare. Dopo $j$ passi la lista è $\mathbf{u}_1, \dots, \mathbf{u}_j$ insieme a $n - j$ dei $\mathbf{w}_i$, e genera $W$. Scriviamo $\mathbf{u}_{j+1}$ come combinazione di questa lista. Se tutti i coefficienti dei $\mathbf{w}_i$ rimasti fossero nulli, allora $\mathbf{u}_{j+1}$ sarebbe una combinazione di $\mathbf{u}_1, \dots, \mathbf{u}_j$, cosa che la @prop:independence-criterion vieta. Quindi un $\mathbf{w}_i$ con coefficiente non nullo esce e fa posto a $\mathbf{u}_{j+1}$. Ogni passo richiede un $\mathbf{w}_i$ che esca, quindi i passi non possono superare il numero dei $\mathbf{w}_i$, e $m \le n$.

La dimostrazione di Steinitz dà qualcosa in più del conteggio: dopo l'ultimo passo, gli $\mathbf{u}_j$ insieme a $n - m$ dei $\mathbf{w}_i$ generano $W$. Questa è la forma del lemma che la @sec:bases usa per estendere una lista a una base. La prima dimostrazione è più breve, perché il @cor:more-unknowns ha già fatto il lavoro nel Capitolo 2.

::: example ex:exchange-run (Scambio in $\mathbb{R}^3$)
Siano $\mathbf{w}_1, \mathbf{w}_2, \mathbf{w}_3 = \mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3$, e siano $\mathbf{u}_1 = (1, 1, 0)$ e $\mathbf{u}_2 = (0, 1, 1)$. Per prima cosa $\mathbf{u}_1 = \mathbf{e}_1 + \mathbf{e}_2$, quindi $\mathbf{u}_1$ sostituisce $\mathbf{e}_1$, e $\mathbf{u}_1, \mathbf{e}_2, \mathbf{e}_3$ generano $\mathbb{R}^3$. Poi $\mathbf{u}_2 = 0\mathbf{u}_1 + \mathbf{e}_2 + \mathbf{e}_3$. Il coefficiente di $\mathbf{e}_2$ non è nullo, quindi $\mathbf{u}_2$ sostituisce $\mathbf{e}_2$. La lista $\mathbf{u}_1, \mathbf{u}_2, \mathbf{e}_3$ genera $\mathbb{R}^3$, e contiene i due vettori dati e un vettore della base canonica.
:::

La libreria Lean di questo libro dimostra il @thm:exchange tramite Mathlib, che confronta la lunghezza di una lista indipendente con il numero di elementi di un insieme generatore. L'enunciato è quello del testo, per liste con indici in `Fin m` e `Fin n`.

::: lean thm:exchange
:::

::: check chk:exchange
1. Quattro vettori di $\mathbb{R}^3$ possono essere linearmente indipendenti? Due vettori possono generare $\mathbb{R}^3$?
2. I vettori $\mathbf{u}_1, \mathbf{u}_2, \mathbf{u}_3$ appartengono al sottospazio generato da $\mathbf{w}_1, \mathbf{w}_2$. Che cosa dice di loro il lemma di scambio?
3. Nell'@ex:exchange-run, $\mathbf{u}_2$ potrebbe sostituire $\mathbf{e}_3$ al posto di $\mathbf{e}_2$? Potrebbe sostituire $\mathbf{u}_1$?
:::
