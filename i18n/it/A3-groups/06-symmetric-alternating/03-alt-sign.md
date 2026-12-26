---
title: Trasposizioni e segno
source: content/A3-groups/06-symmetric-alternating/03-alt-sign.md
source_hash: "d3c71aae"
translator: agent
reviewed_by: ""
---

Le permutazioni più semplici dopo l'identità scambiano due punti. Ogni permutazione è un prodotto di scambi di questo tipo, in molti modi. Il numero di scambi non è fisso, ma in A1 abbiamo visto che la sua parità lo è (@lem:sign-exchange). Questa sezione dimostra di nuovo che il segno è un omomorfismo, senza determinanti, e legge il segno dal tipo di ciclo.

## Le trasposizioni generano

::: definition def:alt-transposition (Trasposizione)
Una **trasposizione** è un 2-ciclo $(a\ b)$: scambia i due punti $a \neq b$ e fissa tutti gli altri punti.
:::

Una trasposizione è la propria inversa. Un ciclo è un prodotto di trasposizioni, tutte con il primo punto del ciclo:
$$ (a_1\ a_2\ \dots\ a_k) = (a_1\ a_k)(a_1\ a_{k-1}) \cdots (a_1\ a_3)(a_1\ a_2) . $$ {#eq:alt-cycle-transpositions}
Per verificare ciò, segui un punto da destra a sinistra. Il punto $a_1$ va in $a_2$ nel primo fattore, e i fattori successivi fissano $a_2$. Un punto $a_i$ con $1 < i < k$ resta fisso finché il fattore $(a_1\ a_i)$ non lo manda in $a_1$, e il fattore successivo $(a_1\ a_{i+1})$ lo manda in $a_{i+1}$. Il punto $a_k$ va in $a_1$ nell'ultimo fattore. Per esempio, $(1\ 2\ 3) = (1\ 3)(1\ 2)$ e $(1\ 5\ 9\ 4) = (1\ 4)(1\ 9)(1\ 5)$.

::: proposition prop:alt-transpositions-generate (Le trasposizioni generano)
Sia $n \geq 2$.

1. Ogni permutazione in $S_n$ è un prodotto di trasposizioni.
2. Ogni permutazione in $S_n$ è un prodotto delle $n - 1$ trasposizioni adiacenti $(1\ 2), (2\ 3), \dots, (n-1\ n)$.
:::

::: proof
1. L'identità è $(1\ 2)(1\ 2)$. Ogni altra permutazione è un prodotto di cicli per il @thm:alt-cycle-decomposition, e ogni ciclo è un prodotto di trasposizioni per l'@eq:alt-cycle-transpositions.
2. Per il punto 1, è sufficiente scrivere ogni trasposizione $(i\ j)$ con $i < j$ come prodotto di quelle adiacenti. Procediamo per induzione su $j - i$. Per $j = i + 1$ non c'è nulla da fare. Per $j > i + 1$, la regola del cambio di nomi (@eq:alt-relabel) dà
$$ (i\ j) = (i\ i{+}1)\,(i{+}1\ j)\,(i\ i{+}1) , $$
poiché $(i\ i{+}1)$ è la propria inversa e scambia le etichette $i$ e $i + 1$. Il fattore centrale ha distanza minore $j - i - 1$, quindi è un prodotto di trasposizioni adiacenti per induzione.
:::

I prodotti di trasposizioni adiacenti sono i diagrammi di fili della @fig:alt-adjacent-swaps. Ogni incrocio scambia i fili in due posizioni vicine. È la figura dei fili già vista (@fig:permutation-sign), disegnata un incrocio alla volta.

::: figure fig:alt-adjacent-swaps {fig=a3-alt-adjacent-swaps width=0.7}
Tre scambi di vicini portano l'elenco $1\ 2\ 3\ 4$ in $3\ 1\ 4\ 2$: prima nelle posizioni 2 e 3, poi nelle posizioni 3 e 4, poi nelle posizioni 1 e 2. L'elenco $3\ 1\ 4\ 2$ ha le tre inversioni $3 > 1$, $3 > 2$ e $4 > 2$, e qualsiasi ordinamento per scambi ne usa un numero dispari.
:::

## Il segno è un omomorfismo

A1 ha definito il segno $\operatorname{sgn} \sigma = (-1)^{N(\sigma)}$, con $N(\sigma)$ il numero di inversioni dell'elenco $\sigma(1), \dots, \sigma(n)$ (@def:permutation-sign). Il Capitolo 3 ha dimostrato che $\operatorname{sgn}$ è un omomorfismo tramite la regola del prodotto per i determinanti. Ecco una dimostrazione con sole trasposizioni.

::: proposition prop:alt-sign-hom (Il segno di un prodotto)
Per ogni $\sigma, \tau \in S_n$,
$$ \operatorname{sgn}(\sigma\tau) = \operatorname{sgn} \sigma \operatorname{sgn} \tau . $$
Una trasposizione ha segno $-1$, e un prodotto di $m$ trasposizioni ha segno $(-1)^m$. Un $k$-ciclo ha segno $(-1)^{k-1}$.
:::

::: proof
Sia $t = (i\ j)$ con $i < j$. L'elenco di $\sigma t$ è $\sigma(t(1)), \dots, \sigma(t(n))$. È l'elenco di $\sigma$ con gli elementi nelle posizioni $i$ e $j$ scambiati. Quindi $\operatorname{sgn}(\sigma t) = -\operatorname{sgn} \sigma$ per il @lem:sign-exchange. Con $\sigma = e$ ciò dà $\operatorname{sgn} t = -1$.

Ora scrivi $\tau = t_1 t_2 \cdots t_m$ come prodotto di trasposizioni (@prop:alt-transpositions-generate). Applicando il primo passo $m$ volte si ottiene $\operatorname{sgn}(\sigma t_1 \cdots t_m) = (-1)^m \operatorname{sgn} \sigma$. Con $\sigma = e$ ciò dà $\operatorname{sgn} \tau = (-1)^m$, e quindi $\operatorname{sgn}(\sigma\tau) = \operatorname{sgn} \sigma \operatorname{sgn} \tau$. Un $k$-ciclo è un prodotto di $k - 1$ trasposizioni per l'@eq:alt-cycle-transpositions, quindi il suo segno è $(-1)^{k-1}$.
:::

Quindi una permutazione non può essere contemporaneamente un prodotto di un numero pari e di un numero dispari di trasposizioni. Il segno di una permutazione si legge ora dal suo tipo di ciclo: un ciclo di lunghezza pari è dispari, e un ciclo di lunghezza dispari è pari. La permutazione della @fig:alt-cycle-arrows, con tipo $4 + 3 + 2$, ha segno $(-1)^3 (-1)^2 (-1)^1 = 1$. In generale, se $\sigma \in S_n$ ha $c$ cicli, punti fissi inclusi, allora $\operatorname{sgn} \sigma = (-1)^{n - c}$, poiché un ciclo di lunghezza $k$ contribuisce con $k - 1$ all'esponente.

## Il gruppo alternato

::: definition def:alt-alternating-group (Gruppo alternato)
Una permutazione $\sigma$ è una **permutazione pari** se $\operatorname{sgn} \sigma = 1$ e una **permutazione dispari** se $\operatorname{sgn} \sigma = -1$. Le permutazioni pari in $S_n$ formano il **gruppo alternato**
$$ A_n = \ker(\operatorname{sgn} : S_n \to \{1, -1\}) . $$
:::

Come nucleo, $A_n$ è un sottogruppo normale di $S_n$. Per $n \geq 2$ il segno è suriettivo, poiché $\operatorname{sgn}(1\ 2) = -1$. Quindi $S_n / A_n$ ha ordine 2 per il primo teorema di isomorfismo (@thm:hom-first-isomorphism), e $|A_n| = n!/2$. Le permutazioni dispari formano l'altra classe laterale, $(1\ 2) A_n$.

I casi piccoli sono $A_2 = \{e\}$ e $A_3 = \{e, (1\ 2\ 3), (1\ 3\ 2)\}$, un gruppo ciclico di ordine 3. Il gruppo $A_4$ ha 12 elementi: l'identità, i tre prodotti di due trasposizioni disgiunte e gli otto 3-cicli. In $S_5$ le classi pari sono le quattro caselle colorate della @fig:alt-classes-s5, con i tipi $1+1+1+1+1$, $2+2+1$, $3+1+1$ e $5$, e $1 + 15 + 20 + 24 = 60$.

Con l'applicazione $\sigma \mapsto M_\sigma$ alle matrici di permutazione, $\operatorname{sgn} \sigma = \det M_\sigma$. Quindi $A_n$ è l'insieme delle permutazioni la cui matrice appartiene a $\mathrm{SL}_n$. Facciamo agire il gruppo delle rotazioni del cubo sulle quattro diagonali, come nella @sec:act-orbit-stabilizer. Le rotazioni che danno permutazioni pari delle diagonali sono l'identità, le 8 rotazioni di un terzo di giro attorno a un asse per un vertice e i 3 mezzi giri attorno a un asse per una faccia.

::: check chk:alt-sign
1. Trova i segni di $(1\ 2\ 3\ 4)$, $(1\ 2)(3\ 4\ 5)$ e $(1\ 2\ 3)(4\ 5\ 6\ 7\ 8)$.
2. Scrivi $(1\ 4)$ come prodotto di trasposizioni adiacenti.
3. La permutazione di $\{1, \dots, 8\}$ con la riga inferiore $2\ 1\ 4\ 3\ 6\ 5\ 8\ 7$ è pari o dispari?
:::
