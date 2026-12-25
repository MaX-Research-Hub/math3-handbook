---
title: Il ragionamento diagonale
source: content/F1-proofs/10-cardinality/05-diagonal-argument.md
source_hash: "4654a117"
translator: agent
reviewed_by: ""
---

Finora ogni insieme infinito del capitolo è stato numerabile. Ogni insieme infinito è numerabile? Nel 1891 Georg Cantor diede una breve dimostrazione che la risposta è no [@cantor1891]. Prendi una successione di 0 e 1, come $0, 1, 1, 0, 1, 0, 0, \dots$, una fila infinita di interruttori, ognuno acceso o spento. Cantor mostrò che nessuna lista contiene tutte queste successioni. Qualunque lista tu gli dia, lui costruisce una successione che non vi compare.

## Insiemi più che numerabili

::: definition def:uncountable (Insieme più che numerabile)
Un insieme è **più che numerabile** se non è numerabile.
:::

Un insieme più che numerabile è infinito, poiché gli insiemi finiti sono numerabili. Per la @prop:countable-iff-injection, un insieme $A$ è più che numerabile esattamente quando non è vuoto e nessuna funzione da $\mathbb{N}$ ad $A$ è suriettiva: ogni lista di elementi di $A$ ne lascia fuori qualcuno. Per il @cor:card-subset-countable, un insieme che contiene un sottoinsieme più che numerabile è più che numerabile.

Scriviamo $\{0, 1\}^{\mathbb{N}}$ per l'insieme di tutte le successioni $x = (x_0, x_1, x_2, \dots)$ con ogni $x_k \in \{0, 1\}$, cioè l'insieme delle funzioni da $\mathbb{N}$ a $\{0, 1\}$, come nella @sec:sequences-families.

## Il teorema

::: theorem thm:cantor-diagonal (Ragionamento diagonale di Cantor)
L'insieme $\{0, 1\}^{\mathbb{N}}$ di tutte le successioni di 0 e 1 è più che numerabile.
:::

::: proof
L'insieme non è vuoto. Per la @prop:countable-iff-injection basta mostrare che nessuna funzione $f \colon \mathbb{N} \to \{0, 1\}^{\mathbb{N}}$ è suriettiva. Sia $f$ una tale funzione qualsiasi, e scriviamo la successione $f(k)$ come $(f(k)_0, f(k)_1, f(k)_2, \dots)$. Definiamo una successione $d$ ponendo
$$ d_k = 1 - f(k)_k \qquad \text{per ogni } k \in \mathbb{N} . $$
Così $d_k$ vale 1 quando $f(k)_k = 0$, e 0 quando $f(k)_k = 1$. Per ogni $k$, le successioni $d$ e $f(k)$ differiscono nella posizione $k$, poiché $d_k \neq f(k)_k$. Quindi $d \neq f(k)$ per ogni $k$, e $d$ non è un valore di $f$. Quindi $f$ non è suriettiva.
:::

::: lean thm:cantor-diagonal
:::

Scrivi la lista $f$ come una tabella, come nella @fig:diagonal-table. La riga $k$ è la successione $f(k)$. La dimostrazione legge la diagonale della tabella, gli elementi $f(k)_k$, e li scambia (0 con 1). La diagonale scambiata differisce dalla riga 0 nella colonna 0, dalla riga 1 nella colonna 1, e così via, quindi non è nessuna riga della tabella. Questo è il **ragionamento diagonale**. La dimostrazione non dice che la lista $f$ sia cattiva; mostra che ogni lista lascia fuori qualcosa.

::: figure fig:diagonal-table {fig=f1-diagonal-table width=0.7}
Il ragionamento diagonale. La riga $k$ è la successione $f(k)$, e gli elementi colorati formano la diagonale. La riga $d$ sotto la tabella scambia ogni elemento diagonale, quindi $d$ differisce dalla riga $k$ nella colonna $k$, per ogni $k$.
:::

::: example ex:card-diagonal-compute (Una diagonale a mano)
Supponiamo che la lista cominci con $f(0) = (0, 0, 0, 0, \dots)$, $f(1) = (1, 1, 1, 1, \dots)$, $f(2) = (0, 1, 0, 1, \dots)$ e $f(3) = (1, 0, 0, 1, \dots)$. Gli elementi diagonali sono $f(0)_0 = 0$, $f(1)_1 = 1$, $f(2)_2 = 0$ e $f(3)_3 = 1$. La diagonale scambiata comincia con $d = (1, 0, 1, 0, \dots)$. Essa differisce da $f(2)$ nella posizione 2, benché le due successioni coincidano nelle posizioni 1 e 3.
:::

## Sottoinsiemi dei numeri naturali

Un sottoinsieme $S$ di $\mathbb{N}$ è descritto da una successione di 0 e 1: poni 1 nelle posizioni degli elementi di $S$ e 0 altrove. Questa successione è la **funzione indicatrice** di $S$,
$$ \chi_S(n) = \begin{cases} 1 & \text{se } n \in S, \\ 0 & \text{se } n \notin S. \end{cases} $$
Per esempio, l'insieme dei numeri pari ha indicatrice $(1, 0, 1, 0, 1, \dots)$, e l'insieme vuoto ha $(0, 0, 0, \dots)$.

::: corollary cor:card-power-nat-uncountable (I sottoinsiemi dei numeri naturali)
La funzione $S \mapsto \chi_S$ è una biiezione da $\mathcal{P}(\mathbb{N})$ a $\{0, 1\}^{\mathbb{N}}$. Quindi $\mathcal{P}(\mathbb{N})$ è più che numerabile.
:::

::: proof
La funzione inversa manda una successione $x$ nell'insieme $\{n \in \mathbb{N} \mid x_n = 1\}$. L'insieme delle posizioni degli 1 di $\chi_S$ è $S$, e l'indicatrice di $\{n \mid x_n = 1\}$ è $x$. Quindi le due funzioni sono inverse l'una dell'altra, e $\mathcal{P}(\mathbb{N}) \approx \{0, 1\}^{\mathbb{N}}$. Se $\mathcal{P}(\mathbb{N})$ fosse numerabile, allora lo sarebbe anche $\{0, 1\}^{\mathbb{N}}$, il che contraddice il @thm:cantor-diagonal.
:::

Nel linguaggio degli insiemi, il ragionamento diagonale dice: data una lista $S_0, S_1, S_2, \dots$ di sottoinsiemi di $\mathbb{N}$, l'insieme $D = \{k \in \mathbb{N} \mid k \notin S_k\}$ differisce da ogni $S_k$ nell'elemento $k$. La sezione seguente usa questa forma per un insieme qualsiasi al posto di $\mathbb{N}$.

## I numeri reali

Ogni successione $x \in \{0, 1\}^{\mathbb{N}}$ dà il numero reale $0.x_0 x_1 x_2 \dots$ in notazione decimale, un numero in $[0, 1)$ le cui cifre sono tutte 0 oppure 1. Due successioni diverse danno numeri diversi. Gli unici numeri con due espansioni decimali ne hanno una che termina con una fila di 9, come $0.0999\dots = 0.1$, e queste successioni non contengono 9. N1, Capitolo 1 dimostra questi fatti sui decimali. Quindi la funzione da $\{0, 1\}^{\mathbb{N}}$ a $[0, 1)$ è iniettiva.

::: example ex:card-reals-uncountable (I numeri reali sono più che numerabili)
Se $[0, 1)$ fosse numerabile, ci sarebbe un'iniezione $g \colon [0, 1) \to \mathbb{N}$. Composta con l'iniezione qui sopra, darebbe un'iniezione da $\{0, 1\}^{\mathbb{N}}$ a $\mathbb{N}$, quindi $\{0, 1\}^{\mathbb{N}}$ sarebbe numerabile, il che è falso. Quindi $[0, 1)$ è più che numerabile, e lo è anche $\mathbb{R}$, che lo contiene. N1, Capitolo 1 dà una seconda dimostrazione, per intervalli incapsulati.
:::

Poiché $\mathbb{Q}$ è numerabile e $\mathbb{R}$ no, la maggior parte dei numeri reali è irrazionale (@exr:card-irrationals-uncountable). E poiché l'insieme dei testi finiti è numerabile (@sec:unions-products), la maggior parte dei numeri reali non ha nessuna descrizione finita. Ogni numero che puoi nominare o calcolare fa parte di un'infinità soltanto numerabile.

::: pitfall pit:card-diagonal-rationals
Applica il ragionamento a una lista $r_0, r_1, r_2, \dots$ dei numeri razionali in $[0, 1)$, scritta in forma decimale: cambia la cifra $k$ di $r_k$. Ottieni un numero reale che non compare nella lista. Questa non è una contraddizione. Il nuovo numero non è razionale, quindi non deve comparire in una lista dei razionali. Il ragionamento diagonale mostra che una lista lascia fuori qualche elemento dell'insieme che ti interessa; devi verificare che il nuovo oggetto appartenga a quell'insieme.
:::

::: pitfall pit:card-diagonal-nines
Con tutte e dieci le cifre decimali, la regola «cambia ogni cifra diagonale» può fallire. Se le nuove cifre terminano con 9, il nuovo numero può avere una seconda espansione che compare nella lista. Per esempio, $0.1999\dots$ e $0.2000\dots$ sono lo stesso numero. Scegli la nuova cifra tra due cifre che non siano 0 né 9, poniamo $d_k = 5$ a meno che la cifra diagonale non sia 5, e $d_k = 4$ in tal caso. La nostra dimostrazione evita il problema, poiché usa solo le cifre 0 e 1.
:::

::: check chk:card-diagonal
1. La lista comincia con $f(0) = (1, 1, 0, 0, \dots)$, $f(1) = (0, 0, 0, 0, \dots)$, $f(2) = (1, 0, 1, 1, \dots)$. Indica i primi tre termini di $d$.
2. Scrivi l'indicatrice dell'insieme dei multipli di 3 fino al settimo termine.
3. L'insieme di tutte le successioni di 0 e 1 che sono 0 da una certa posizione in poi è numerabile? Usa la @sec:unions-products.
:::
