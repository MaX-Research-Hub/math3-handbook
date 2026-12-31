---
title: Numeri che rivelano
source: content/G9-differential-topology/08-cobordism/06-cobd-numbers.md
source_hash: "5f0c419d"
translator: agent
reviewed_by: ""
---

Come si dimostra che una varietà non è bordo? Non si possono esaminare tutte le $W$ compatte. Serve un numero che sia $0$ per ogni bordo. Questa sezione presenta due numeri di questo tipo, con dimostrazioni complete: la caratteristica di Eulero modulo $2$ e la segnatura.

## La caratteristica di Eulero modulo 2

::: proposition prop:cobd-euler (La caratteristica di Eulero modulo 2) {lean="none: Mathlib has no cobordism relation"}
Se una varietà chiusa $M$ è bordo, allora $\chi(M)$ è pari. Quindi $[M] \mapsto \chi(M) \bmod 2$ è un omomorfismo di anelli ben definito $\mathfrak{N}_* \to \mathbb{Z}/2$.
:::

::: proof
Sia $M = \partial W$ con $W$ compatta. Se $\dim M$ è dispari, allora $\chi(M) = 0$ (@prop:pdual-odd-euler). Se $\dim M$ è pari, allora $\chi(M) = 2\chi(W)$ per l'@eq:hndl-euler-boundary. La caratteristica di Eulero è additiva rispetto alle unioni disgiunte. Se $M$ e $M'$ sono cobordanti, allora $M \sqcup M'$ è bordo, quindi $\chi(M) + \chi(M')$ è pari. Le varietà chiuse hanno tipo di omotopia di complessi CW finiti (@thm:mrse-cw). Quindi per un prodotto vale $\chi(M \times N) = \chi(M)\chi(N)$ per il @thm:cup-kunneth con coefficienti in $\mathbb{R}$.
:::

La chirurgia mostra la stessa cosa: per l'@eq:cobd-surgery-euler ogni chirurgia modifica $\chi$ di $0$ o $\pm 2$. L'@exr:cobd-double dà una terza dimostrazione, con il doppio di $W$.

::: example ex:cobd-rp-even (Spazi proiettivi che non sono bordo)
$\chi(\mathbb{R}P^{2k}) = 1$, $\chi(\mathbb{C}P^{2k}) = 2k + 1$, e un prodotto di questi spazi ha anch'esso caratteristica di Eulero dispari. Quindi nessuno di essi è bordo. In particolare $\mathfrak{N}_n \neq 0$ per ogni $n$ pari. Per $k = 1$ questo è l'ultimo passo della @prop:cobd-low.
:::

Il numero non vede tutto. $\mathbb{R}P^4$ e $\mathbb{R}P^2 \times \mathbb{R}P^2$ hanno tutti e due $\chi = 1$, ma non sono cobordanti (@exr:cobd-rp4).

## La segnatura

Sia $M$ una varietà chiusa orientabile di dimensione $n = 4k$ con $k \geq 0$. La forma
$$ Q_M(x, y) = \langle x \smile y, [M] \rangle , \qquad x, y \in H^{2k}(M; \mathbb{R}) , $$ {#eq:cobd-form}
è simmetrica, poiché $2k$ è pari, e non degenere per il @thm:pdual-pairing. Se $M$ non è connessa, è la somma ortogonale delle forme delle componenti. La **segnatura di una varietà** $M$ è la segnatura $\sigma(M) = n_+ - n_-$ di questa forma, cioè il numero di quadrati positivi meno il numero di quadrati negativi. Nella @def:form-signature il termine indica la coppia $(n_+, n_-)$, mentre qui indica la differenza. Per $n = 0$ è la somma dei segni dei punti. Se $4$ non divide $n$, poni $\sigma(M) = 0$, e anche $\sigma(\emptyset) = 0$.

::: lemma lem:cobd-half (Metà dello spazio è isotropa) {lean="none: Mathlib has sigPos and sigNeg for a quadratic form, but no statement about an isotropic subspace of half the dimension; the statement for the dimensions of a positive and a negative definite part is the Lean exercise of this chapter"}
Sia $Q$ una forma bilineare simmetrica non degenere su uno spazio vettoriale reale $V$ di dimensione $2r$. Se esiste un sottospazio $L$ di dimensione $r$ tale che $Q(x, y) = 0$ per ogni $x, y \in L$, allora la segnatura di $Q$ è $0$.
:::

::: proof
Sia $V = P \oplus N$ con $Q$ definita positiva su $P$ e definita negativa su $N$. Un vettore in $L \cap P$ soddisfa $Q(x, x) = 0$, quindi è $0$. Quindi $\dim L + \dim P \leq 2r$, cioè $\dim P \leq r$. Analogamente $\dim N \leq r$. La somma è $2r$, quindi $\dim P = \dim N = r$.
:::

::: theorem thm:cobd-signature (La segnatura è un invariante di cobordismo) {lean="none: Mathlib has no fundamental class and no signature of a manifold"}
Siano $M$, $M'$ e $N$ varietà chiuse orientabili.

1. $\sigma(M \sqcup M') = \sigma(M) + \sigma(M')$ quando $\dim M = \dim M'$, e $\sigma(-M) = -\sigma(M)$.
2. Se $M$ è il bordo orientato di una varietà compatta orientabile, allora $\sigma(M) = 0$.
3. $\sigma(M \times N) = \sigma(M) \, \sigma(N)$.

Quindi $\sigma \colon \Omega_* \to \mathbb{Z}$ è un omomorfismo di anelli.
:::

La parte 1 segue dalla definizione, poiché $[-M] = -[M]$. Il cuore è la parte 2. La @fig:cobd-half ne mostra l'idea: le classi che si prolungano su $W$ riempiono metà della coomologia centrale.

::: figure fig:cobd-half {fig=g9-cobd-half width=0.9}
(a) La forma di $S^2 \times S^2$ è $2xy$ su $\mathbb{R}^2$. È positiva nella parte ombreggiata. La retta $L$ proviene da $W = D^3 \times S^2$. Sta tra la parte positiva e quella negativa, quindi ci sono tante direzioni positive quante negative. (b) La forma di $\mathbb{C}P^2 \sqcup \mathbb{C}P^2$ è $x^2 + y^2$. Nessuna retta è isotropa, quindi non esiste una $W$ orientata.
:::

::: proof (Parte 2)
Sia $M = \partial W$, $\dim M = 4k$, e sia $p = 2k$. Per $k = 0$ l'enunciato è l'@eq:oint-sum-zero, quindi supponi $k \geq 1$. Tutta la coomologia ha coefficienti reali. Sia $i \colon M \to W$ l'inclusione e sia
$$ L = i^* H^p(W) \subseteq H^p(M) . $$

*$L$ è isotropa.* Per il teorema di de Rham rappresentiamo due classi di $H^p(W)$ con forme chiuse $\omega$ e $\omega'$ su $W$. Per il teorema di Stokes
$$ Q_M(i^*[\omega], i^*[\omega']) = \int_{\partial W} \omega \wedge \omega' = \int_W d(\omega \wedge \omega') = 0 . $$ {#eq:cobd-stokes}

*$L$ ha metà della dimensione.* Considera la successione esatta lunga della coppia $(W, M)$. La spezziamo in $H^p(M)$:
$$ 0 \to H^0(W, M) \to H^0(W) \to H^0(M) \to \dots \to H^p(W, M) \to H^p(W) \to L \to 0 , $$ {#eq:cobd-left}
$$ 0 \to H^p(M)/L \to H^{p+1}(W, M) \to H^{p+1}(W) \to \dots \to H^{4k+1}(W, M) \to H^{4k+1}(W) \to 0 . $$ {#eq:cobd-right}
Tutte e due sono esatte, poiché $L$ è l'immagine di $H^p(W)$ e quindi il nucleo dell'applicazione successiva. Per il @thm:hndl-duality e il @thm:coh-uct le dimensioni reali soddisfano
$$ \dim H^j(W, M) = \dim H^{4k+1-j}(W) , \qquad \dim H^j(M) = \dim H^{4k-j}(M) . $$
Quindi la seconda successione, letta da destra a sinistra, ha le stesse dimensioni della prima: $H^{4k+1}(W)$ corrisponde a $H^0(W, M)$, $H^{4k+1}(W, M)$ corrisponde a $H^0(W)$, $H^{4k}(M)$ corrisponde a $H^0(M)$, e così via, fino a $H^{p+1}(W, M)$, che corrisponde a $H^p(W)$. In una successione esatta la somma alternata delle dimensioni è $0$, quindi l'ultima dimensione è determinata dalle altre. Quindi $\dim L = \dim H^p(M)/L$, cioè $\dim H^p(M) = 2 \dim L$. Ora il @lem:cobd-half dà $\sigma(M) = 0$.
:::

::: proof (Parte 3)
Sia $m = \dim M$ e $n = \dim N$. Se $4$ non divide $m + n$, tutti e due i membri sono $0$. Sia $m + n = 4k$. Per il @thm:mrse-cw e il @thm:cup-kunneth, con coefficienti reali,
$$ H^{2k}(M \times N) = \bigoplus_i A_i , \qquad A_i = H^i(M) \otimes H^{2k-i}(N) . $$
Il prodotto di $a \otimes b \in A_i$ con $a' \otimes b' \in A_j$ è $\pm (a \smile a') \otimes (b \smile b')$. È $0$ in grado superiore a meno che $i + j = m$. Quindi la forma è la somma ortogonale delle parti $A_i \oplus A_{m-i}$ con $i < m/2$ e, per $m$ pari, la parte $A_{m/2}$. Tutte queste parti sono non degeneri. Nelle prime $A_i$ è isotropa, e $\dim A_i = \dim A_{m-i}$ per la dualità su $M$ e $N$. Quindi queste parti hanno segnatura $0$ per il @lem:cobd-half. Se $m$ è dispari, non c'è altra parte, e anche $\sigma(M)\sigma(N) = 0$.

Sia $m$ pari. Allora $n$ è pari, e su $A_{m/2} = H^{m/2}(M) \otimes H^{n/2}(N)$ la forma è $\pm Q_M \otimes Q_N$ con segno $(-1)^{(m/2)(n/2)}$. Supponi che $4$ divida $m$ e $n$. Il segno è $+$. In basi che diagonalizzano $Q_M$ e $Q_N$ il prodotto tensoriale è diagonale con i prodotti degli elementi diagonali. Quindi la segnatura è il prodotto $\sigma(M)\sigma(N)$. Nell'altro caso $m \equiv n \equiv 2$ modulo $4$. Allora $Q_M$ e $Q_N$ sono alternanti. Per la forma normale delle forme alternanti (@thm:form-symplectic-basis) esiste un sottospazio isotropo $L' \subset H^{m/2}(M)$ di dimensione metà. Quindi $L' \otimes H^{n/2}(N)$ è isotropo di dimensione metà, e la segnatura è $0$, come volevamo.
:::

::: example ex:cobd-cp2 (Il piano proiettivo complesso)
$H^2(\mathbb{C}P^2; \mathbb{R})$ ha base $a$ con $\langle a \smile a, [\mathbb{C}P^2] \rangle = 1$, quindi $\sigma(\mathbb{C}P^2) = 1$. Analogamente $\sigma(\mathbb{C}P^{2k}) = 1$ per ogni $k$. Quindi $\mathbb{C}P^{2k}$ ha ordine infinito in $\Omega_{4k}$. La sua caratteristica di Eulero è dispari, quindi non è bordo nemmeno senza orientazione. Per $S^2 \times S^2$ la matrice della forma è $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ con segnatura $0$, e infatti $S^2 \times S^2$ è il bordo di $D^3 \times S^2$.
:::

I due numeri di questa sezione sono correlati. *Per ogni $M$ chiuso orientabile di dimensione $4k$ si ha $\chi(M) \equiv \sigma(M)$ modulo $2$.* Per la dualità i numeri di Betti $b_i$ e $b_{4k-i}$ sono uguali, quindi $\chi(M) \equiv b_{2k}$. La segnatura è la differenza di due numeri la cui somma è $b_{2k}$.

In dimensione 4 la segnatura decide tutto. Per la parte 3 del @thm:cobd-ring $\Omega_4$ è generata da $[\mathbb{C}P^2]$, e $\sigma(\mathbb{C}P^2) = 1$. Quindi $[M] = \sigma(M) [\mathbb{C}P^2]$, e *una varietà chiusa orientabile di dimensione 4 è bordo di una 5-varietà compatta orientabile esattamente quando la sua segnatura è $0$*.

## Numeri caratteristici

In dimensione 8 la segnatura non basta: $\mathbb{C}P^4$ e $\mathbb{C}P^2 \times \mathbb{C}P^2$ hanno tutti e due $\sigma = 1$, ma per il @thm:cobd-ring le loro classi sono indipendenti. Che cos'altro c'è? La costruzione di Thom ci dice dove cercare. Una varietà chiusa $M^n \subset \mathbb{R}^{n+k}$ ha l'applicazione $\nu \colon M \to \mathrm{Gr}(k, \mathbb{R}^N)$ alla grassmanniana. Ogni classe $c \in H^n(\mathrm{Gr}; \mathbb{Z}/2)$ dà un numero $\langle \nu^* c, [M] \rangle \in \mathbb{Z}/2$. Se $M = \partial W$, l'applicazione $\nu$ si prolunga a $W$, come si è visto nella dimostrazione del @thm:cobd-thom. Quindi $\nu^*c$ è la restrizione di una classe di $W$, e il numero è $0$. Questi sono i *numeri caratteristici* di $M$.

G11 costruisce le classi in questione. Per ogni fibrato vettoriale $E \to B$ esistono le *classi di Stiefel-Whitney* $w_i(E) \in H^i(B; \mathbb{Z}/2)$ e le *classi di Pontryagin* $p_i(E) \in H^{4i}(B; \mathbb{Z})$. Per $E = TM$ si scrive $w_i(M)$ e $p_i(M)$. La classe $w_1(M)$ è il carattere di orientazione: il suo valore su un laccio è $1$ se il laccio inverte l'orientazione. Un prodotto di classi $w_i(M)$ di grado totale $n = \dim M$ ha un valore su $[M]$, un *numero di Stiefel-Whitney*. Un prodotto di $p_i(M)$ di grado totale $n = 4k$ dà un *numero di Pontryagin*. Per esempio, $w_n(M)$ ha valore $\chi(M) \bmod 2$.

::: theorem thm:cobd-numbers (I numeri caratteristici decidono: Thom e Wall, enunciati senza dimostrazione) {lean="none: Mathlib has no characteristic classes of vector bundles"}
1. Due varietà chiuse della stessa dimensione sono cobordanti esattamente quando hanno gli stessi numeri di Stiefel-Whitney.
2. Due varietà chiuse orientabili della stessa dimensione sono cobordanti con orientazione esattamente quando hanno gli stessi numeri di Stiefel-Whitney e gli stessi numeri di Pontryagin.
:::

La parte 1 si trova in [@thom1954]. La parte 2 è il risultato principale di [@wall1960b]. Per il @thm:cobd-signature la segnatura è un omomorfismo $\Omega_{4k} \to \mathbb{Z}$, quindi deve essere una combinazione razionale di numeri di Pontryagin. Per $k = 1$ e $k = 2$ è
$$ \sigma(M^4) = \tfrac{1}{3} \langle p_1, [M] \rangle , \qquad \sigma(M^8) = \tfrac{1}{45} \langle 7p_2 - p_1^2, [M] \rangle . $$ {#eq:cobd-l-genus}
Questo è il teorema della segnatura di Hirzebruch in basse dimensioni [@milnorstasheff1974, Sezione 19]. I denominatori hanno una conseguenza. Una 8-varietà chiusa liscia con $\sigma = 8$ e $p_1 = 0$ avrebbe $7p_2 = 360$ su $[M]$, ma $360$ non è multiplo di $7$. Quindi una varietà così non esiste. Tuttavia il Capitolo 10 costruisce una 8-varietà con bordo di questo tipo a partire dalla forma $E_8$, e questa contraddizione porta alla luce una sfera di dimensione $7$ non diffeomorfa a $S^7$.

::: check chk:cobd-numbers
1. $M$ è chiusa, orientabile, di dimensione $4k$ e ammette un diffeomorfismo che inverte l'orientazione. Quanto vale $\sigma(M)$? Che cosa si deduce per $\mathbb{C}P^2$?
2. Calcola $\sigma$ e $\chi$ di $\mathbb{C}P^2 \mathbin{\#} \mathbb{C}P^2 \mathbin{\#} (-\mathbb{C}P^2)$. Questa varietà è bordo, con orientazione o senza?
3. Dove nella dimostrazione della parte 2 del @thm:cobd-signature si usa che $W$ è orientata?
:::
