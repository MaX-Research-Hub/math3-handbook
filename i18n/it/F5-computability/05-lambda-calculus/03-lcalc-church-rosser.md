---
title: "Il teorema di Church-Rosser"
source: content/F5-computability/05-lambda-calculus/03-lcalc-church-rosser.md
source_hash: "586b8af7"
translator: agent
reviewed_by: ""
---

Un termine con due redex può essere ridotto in due modi. Se potessero terminare in due forme normali diverse, un termine non avrebbe un unico valore. Questa sezione dimostra che non è così.

::: theorem thm:lcalc-church-rosser (Teorema di Church-Rosser) {lean="none: the proof needs parallel reduction, and it is long"}
Se $M \twoheadrightarrow_\beta N_1$ e $M \twoheadrightarrow_\beta N_2$, allora esiste un termine $P$ tale che $N_1 \twoheadrightarrow_\beta P$ e $N_2 \twoheadrightarrow_\beta P$.
:::

Il **teorema di Church-Rosser** è detto anche confluenza della riduzione β. Se un singolo passo chiudesse un rombo, $N_1 \to_\beta P$ e $N_2 \to_\beta P$, i rombi ricoprirebbero qualsiasi coppia di riduzioni. Ma un passo può copiare un redex, e allora servono due passi per raggiungere l'altro lato (@fig:lcalc-diamond, a sinistra). La soluzione, dovuta a Tait e Martin-Löf, contrae insieme le copie.

La *riduzione parallela* $M \Rightarrow N$ è definita da quattro regole:

1. $x \Rightarrow x$;
2. se $M \Rightarrow M'$, allora $\lambda x.\, M \Rightarrow \lambda x.\, M'$;
3. se $M \Rightarrow M'$ e $N \Rightarrow N'$, allora $M N \Rightarrow M' N'$;
4. se $M \Rightarrow M'$ e $N \Rightarrow N'$, allora $(\lambda x.\, M) N \Rightarrow M'[N'/x]$.

Quindi $M \Rightarrow N$ contrae in un colpo qualsiasi insieme di redex di $M$, e $M \Rightarrow M$. Lo *sviluppo completo* $M^*$ li contrae tutti:
$$ x^* = x, \quad (\lambda x.\, M)^* = \lambda x.\, M^*, \quad ((\lambda x.\, M) N)^* = M^*[N^*/x], \quad (M N)^* = M^* N^* \text{ altrimenti}. $$ {#eq:lcalc-development}

::: figure fig:lcalc-diamond {fig=f5-lcalc-diamond width=1.0}
A sinistra: un passo β su ciascun lato non chiude il rombo, poiché il passo esterno copia il redex interno. Al centro: il triangolo, $M \Rightarrow N$ implica $N \Rightarrow M^*$. A destra: i rombi di $\Rightarrow$ ricoprono il rettangolo determinato da due riduzioni.
:::

::: proof
1. *$\to_\beta \subseteq\, \Rightarrow\, \subseteq \twoheadrightarrow_\beta$.* Un passo parallelo contrae i suoi redex uno dopo l'altro, partendo da quelli più interni. Quindi $\twoheadrightarrow_\beta$ è la chiusura riflessiva e transitiva di $\Rightarrow$.
2. *Se $M \Rightarrow M'$ e $N \Rightarrow N'$, allora $M[N/x] \Rightarrow M'[N'/x]$.* Per induzione sulla derivazione di $M \Rightarrow M'$. L'unico caso non banale è la regola 4, con $M = (\lambda y.\, P) Q$ e $M' = P'[Q'/y]$. Per induzione, $P[N/x] \Rightarrow P'[N'/x]$ e $Q[N/x] \Rightarrow Q'[N'/x]$, quindi la regola 4 dà $M[N/x] \Rightarrow P'[N'/x]\, [\, Q'[N'/x]/y \,]$. Questo è $M'[N'/x]$ per la @prop:lcalc-substitution.
3. *Triangolo: se $M \Rightarrow N$, allora $N \Rightarrow M^*$.* Per induzione su $M$. Per un redex $M = (\lambda x.\, P) Q$, si ha o $N = (\lambda x.\, P') Q'$ oppure $N = P'[Q'/x]$, con $P \Rightarrow P'$ e $Q \Rightarrow Q'$. Per induzione $P' \Rightarrow P^*$ e $Q' \Rightarrow Q^*$. Nel primo caso la regola 4 dà $N \Rightarrow P^*[Q^*/x] = M^*$, nel secondo lo fa il punto 2. Gli altri casi sono diretti.
4. *Ricoprimento.* Per il punto 3, due passi paralleli da $M$ si incontrano in $M^*$. Dati $M = A_0 \Rightarrow A_1 \Rightarrow \dots \Rightarrow A_m = N_1$ e $M = B_0 \Rightarrow \dots \Rightarrow B_n = N_2$, si riempie il rettangolo della @fig:lcalc-diamond con $m n$ rombi. Il suo vertice opposto $P$ è raggiungibile da $N_1$ e da $N_2$, e il punto 1 conclude il teorema.
:::

::: theorem thm:lcalc-unique-normal-form (Conseguenze della confluenza) {lean="none: the proof needs the Church-Rosser theorem, which this library has not stated yet"}
1. Se $M =_\beta N$, allora $M$ e $N$ hanno un ridotto comune: $M \twoheadrightarrow_\beta P$ e $N \twoheadrightarrow_\beta P$ per un certo $P$.
2. Un termine ha al massimo una forma normale β, a meno di α-equivalenza.
3. Se $M =_\beta N$ e $N$ è in forma normale β, allora $M \twoheadrightarrow_\beta N$.
4. Due forme normali β diverse non sono β-convertibili.
:::

::: proof
1. $M =_\beta N$ è una catena $M = M_0, \dots, M_k = N$ di passi singoli in una delle due direzioni. Per induzione su $k$, $M$ e $M_{k - 1}$ hanno un ridotto comune $P$. Se $M_{k - 1} \to_\beta M_k$, il @thm:lcalc-church-rosser unisce $P$ e $M_k$; l'altro caso è diretto.
2. Due forme normali di $M$ hanno un ridotto comune, e una forma normale si riduce solo a sé stessa.
3. Per il punto 1, $M$ e $N$ hanno un ridotto comune $P$, e $P = N$, poiché $N$ è normale.
4. Come nel punto 2, per il punto 1.
:::

Il punto 4 rende il calcolo coerente: $\lambda x y.\, x \ne_\beta \lambda x y.\, y$. Il punto 3 dice che un termine β-uguale a un numerale si riduce a esso.

## Standardizzazione

La confluenza non dice che ogni riduzione trovi la forma normale: su $(\lambda x.\, y)\, \Omega$ l'ordine applicativo non lo fa mai. Una strategia lo fa sempre.

::: theorem thm:lcalc-standardization (Standardizzazione e normalizzazione) {lean="none: the proof is long and is left to a later pass"}
Se $M$ ha una forma normale β $N$, allora l'ordine normale raggiunge $N$ da $M$ in un numero finito di passi.
:::

::: proof
Ecco un abbozzo. Una riduzione è *standard* quando nessun passo contrae un residuo di un redex che si trovava a sinistra di un redex contratto prima. Per il teorema di standardizzazione di Curry e Feys, se $M \twoheadrightarrow_\beta N$, allora una riduzione standard conduce da $M$ a $N$ [@curry1958]. Sia $N$ normale e sia $R$ il redex più a sinistra e più esterno di $M$. Se il primo passo contraesse un altro redex, nessun passo successivo potrebbe contraere il residuo di $R$, che persiste, ma $N$ non ha redex. Lo stesso vale per ogni passo successivo, quindi la riduzione standard è la riduzione in ordine normale.
:::

Quindi l'ordine normale si ferma esattamente quando il termine ha una forma normale. Questa è la ricerca che la @sec:lcalc-equivalence codifica mediante numeri. Il prezzo è la velocità, poiché l'ordine normale copia argomenti non ridotti.

::: check chk:lcalc-church-rosser
1. Dai lo sviluppo completo di $(\lambda x.\, x x)((\lambda y.\, y) z)$ e verifica che ogni termine della @fig:lcalc-reduction-graph lo raggiunga in un passo parallelo.
2. Perché il punto 2 del @thm:lcalc-unique-normal-form fallisce senza confluenza? Dai un piccolo esempio astratto con quattro oggetti.
:::
