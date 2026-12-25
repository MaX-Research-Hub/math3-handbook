---
title: "L'equivalenza dei modelli"
source: content/F5-computability/04-partial-recursive/05-murec-equivalence.md
source_hash: "8a7befa5"
translator: agent
reviewed_by: ""
---

Ora abbiamo tre definizioni di funzione calcolabile: tramite programmi a registri (@def:rgm-computable), tramite macchine di Turing (@def:turm-computable) e tramite termini ricorsivi (@def:murec-partial-recursive). Sono state costruite in modi diversi, con primitive diverse, e sono equivalenti.

::: theorem thm:murec-equivalence (Equivalenza dei modelli) {lean="none: the proof needs the normal form and the programs for the partial recursive functions, which this library has not stated yet"}
Per una funzione parziale $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ con $k \ge 1$, le seguenti condizioni sono equivalenti:

1. $f$ è calcolabile da un programma a registri;
2. $f$ è calcolabile da una macchina di Turing;
3. $f$ è ricorsiva parziale.

Inoltre $f$ è ricorsiva totale esattamente quando è totale e calcolabile.
:::

::: proof
1 e 2 sono equivalenti per il @thm:turm-equivalence. 3 implica 1 per il @thm:murec-recursive-computable, e 1 implica 3 per il @thm:murec-normal-form. L'ultimo enunciato segue, poiché una funzione ricorsiva totale è una funzione ricorsiva parziale che è totale.
:::

Ogni freccia della @fig:murec-opening è un compilatore: trasforma una descrizione in un modello in una descrizione in un altro, con la stessa funzione. I compilatori del Capitolo 2 e della @sec:murec-to-machines sono programmi che si possono eseguire, come fanno i pacchetti `tm` e `mu`. Anche la freccia dai programmi a registri ai termini ricorsivi è un compilatore: il termine $U(\mu s \, [\, T_k(e, x, s) \,])$ si scrive a partire da $e$, con $T_k$ e $U$ fissati una volta per tutti i programmi.

Poiché le tre classi coincidono, il volume usa le parole *calcolabile*, *ricorsiva parziale* e *calcolabile da una macchina di Turing* per le stesse funzioni parziali, e sceglie il modello che rende un ragionamento più breve. Una funzione totale calcolabile coincide con una funzione ricorsiva totale. Un insieme è *decidibile* quando la sua funzione indicatrice è calcolabile (@def:rgm-decidable), il che coincide con *ricorsivo* nel senso della @def:murec-total-recursive.

## Stringhe, interi e liste

I modelli calcolano su numeri, e i codici del Capitolo 1 estendono i calcoli ad altri oggetti finiti. Una funzione su stringhe, su interi o su liste è calcolabile quando lo è la funzione che induce sui codici. Per gli interi usiamo il codice $\zeta(n) = 2n$ per $n \ge 0$ e $\zeta(n) = -2n - 1$ per $n < 0$, che elenca $0, -1, 1, -2, 2, \dots$ come $0, 1, 2, 3, 4, \dots$. Le liste di numeri naturali hanno i codici del @thm:rgm-sequence-coding, e le stringhe su $\{1, \dots, b\}$ i codici $\operatorname{str}_b$ della @prop:rgm-strings.

::: proposition prop:murec-strings (Calcolare sui codici) {lean="none: the proof is long and is left to a later pass"}
Le seguenti funzioni dei codici sono ricorsive primitive.

1. Per le stringhe su $\{1, \dots, b\}$: l'ultima lettera, il resto senza l'ultima lettera, l'aggiunta di una lettera in coda, la lunghezza e la concatenazione.
2. I passi tra i due codici di una stringa: da $\operatorname{str}_b(w)$ a $\operatorname{code}(w)$, il codice di $w$ come sequenza di lettere, e viceversa.
3. Per gli interi: il segno, il valore assoluto, l'addizione, la sottrazione e la moltiplicazione, sui codici $\zeta$.
4. Per le liste: la lunghezza, l'$i$-esimo elemento, l'aggiunta di un elemento in testa, la concatenazione e l'inversione.
:::

::: proof
1. La parte 2 della @prop:rgm-strings dà $\operatorname{last}(z) = \operatorname{rem}(z \mathbin{\dot -} 1, b) + 1$, $\operatorname{rest}(z) = \operatorname{quot}(z \mathbin{\dot -} \operatorname{last}(z), b)$ e la funzione $z \mapsto bz + c$, tutte ricorsive primitive per $z > 0$, e poste a $0$ per $z = 0$ per casi. Sia $\operatorname{rest}^{(n)}$ l'applicazione di $\operatorname{rest}$ $n$ volte, una ricorsione primitiva in $n$. Poiché $\operatorname{rest}(z) < z$ per $z > 0$, la lunghezza è $|z| = \mu n \le z \, [\, \operatorname{rest}^{(n)}(z) = 0 \,]$. La concatenazione è $(u, v) \mapsto u \cdot b^{|v|} + v$.
2. Da $\operatorname{str}_b$ a $\operatorname{code}$: sia $S(z, 0) = 0$ e $S(z, n + 1) = \operatorname{cons}(\operatorname{last}(\operatorname{rest}^{(n)}(z)), S(z, n))$. Allora $S(z, n)$ è il codice delle ultime $n$ lettere, in ordine, e il cambiamento è $S(z, |z|)$. Inverso: sia $V(w, 0) = 0$ e $V(w, n + 1) = b \, V(w, n) + \operatorname{entry}(w, n + 1)$; allora $V(w, \operatorname{lh}(w))$ è il codice $\operatorname{str}_b$ delle lettere di $w$.
3. Il segno dell'intero di codice $z$ è la parità di $z$, e il suo valore assoluto è $\operatorname{quot}(z + \operatorname{rem}(z, 2), 2)$. Ogni operazione è una definizione per casi sui due segni, con $+$, $\mathbin{\dot -}$ e $\cdot$ sui valori assoluti, e una codifica tramite $\zeta$ alla fine. Per esempio la somma di due interi di segni opposti ha valore assoluto $|a - b|$, che è $(a \mathbin{\dot -} b) + (b \mathbin{\dot -} a)$.
4. La lunghezza, le voci e $\operatorname{cons}$ sono ricorsive primitive per la @prop:prec-coding. La concatenazione delle liste $u$ e $v$ è $C(u, v, \operatorname{lh}(u))$ con $C(u, v, 0) = v$ e $C(u, v, n + 1) = \operatorname{cons}(\operatorname{entry}(u, \operatorname{lh}(u) \mathbin{\dot -} n), C(u, v, n))$, che mette le voci di $u$ davanti a $v$ dall'ultima alla prima. L'inversione di $u$ è $R(u, \operatorname{lh}(u))$ con $R(u, 0) = 0$ e $R(u, n + 1) = \operatorname{cons}(\operatorname{entry}(u, n + 1), R(u, n))$.
:::

La parte 2 spiega perché la scelta del codice non conta. Una funzione su stringhe è calcolabile per un codice esattamente quando lo è per l'altro, poiché i due differiscono per passi ricorsivi primitivi in entrambe le direzioni. Lo stesso ragionamento vale per due qualsiasi codici calcolabili l'uno dall'altro. Una macchina di Turing calcola direttamente su parole. Dà le stesse funzioni su stringhe che dà il calcolo sui codici. Ciò segue dal @thm:turm-equivalence e dall'esistenza di macchine di Turing che trasformano una parola nel numerale unario del suo codice e viceversa. Tali macchine si possono costruire con i metodi del Capitolo 2, ma il volume non usa questo fatto.

::: check chk:murec-equivalence
1. Calcola $\zeta(-3)$, $\zeta(3)$ e l'intero di codice $8$.
2. Per $z = \operatorname{str}_2(121) = 9$, calcola $|z|$, $S(z, 1)$, $S(z, 2)$ e $S(z, |z|)$ come codici di sequenze di lettere.
3. Quale freccia della @fig:murec-opening mostra che la funzione di Ackermann-Péter è calcolabile da una macchina di Turing?
:::
