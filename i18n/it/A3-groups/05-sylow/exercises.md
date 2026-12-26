---
title: Esercizi
source: content/A3-groups/05-sylow/exercises.md
source_hash: "f51cb7bb"
translator: agent
reviewed_by: ""
---

::: exercise exr:syl-small-groups {level=1}
Per ciascun gruppo, trova tutti i suoi sottogruppi di Sylow per ogni primo che divide il suo ordine, e verifica il @thm:syl-third.

1. $S_3$.
2. $D_5$.
3. $\mathbb{Z}/12$.
:::

::: exercise exr:syl-admissible-orders {level=1}
Elenca i valori di $n_p$ che il @thm:syl-third ammette, per ogni primo $p$ che divide l'ordine. Indica quali sottogruppi di Sylow devono essere normali.

1. Un gruppo di ordine 20.
2. Un gruppo di ordine 42.
3. Un gruppo di ordine 63.
4. Un gruppo di ordine 100.
:::

::: exercise exr:syl-gl2-f2 {level=1}
Il gruppo $\mathrm{GL}_2(\mathbb{F}_2)$ ha ordine 6. Trova i suoi 2-sottogruppi di Sylow e il suo 3-sottogruppo di Sylow, come insiemi di matrici. Quale di essi è $U_2(\mathbb{F}_2)$?
:::

::: exercise exr:syl-order-45 {level=1}
Sia $G$ un gruppo di ordine 45. Dimostra che $n_3 = n_5 = 1$, quindi entrambi i sottogruppi di Sylow sono normali.
:::

::: exercise exr:syl-pq-examples {level=2}
1. Dimostra che ogni gruppo di ordine 15, 33 o 35 è ciclico.
2. Trova dove la dimostrazione della @prop:syl-order-pq-cyclic non funziona per l'ordine 21.
3. Per quali primi $q$ ogni gruppo di ordine $3q$ è ciclico?
:::

::: exercise exr:syl-not-simple-orders {level=2}
Dimostra che nessun gruppo di ordine 20, 80 o 105 è semplice. Per l'ordine 80, conta gli elementi di ordine 5 quando $n_5 > 1$. Per l'ordine 105, conta gli elementi di ordine 5 e di ordine 7.
:::

::: exercise exr:syl-units {level=2}
Trova i sottogruppi di Sylow di $U(13)$ e di $U(28)$, entrambi di ordine 12. Dimostra che il 2-sottogruppo di Sylow di uno di essi è ciclico e che quello dell'altro non lo è.
:::

::: exercise exr:syl-gl2-f3 {level=2}
Sia $G = \mathrm{GL}_2(\mathbb{F}_3)$, di ordine 48.

1. Elenca gli elementi del 3-sottogruppo di Sylow $U_2(\mathbb{F}_3)$ e del suo coniugato mediante $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$.
2. Usa $n_3 = 4$ per contare gli elementi di ordine 3 in $G$.
3. Quali valori di $n_2$ ammette il @thm:syl-third? Il valore è 3; verifica che sia ammesso.
:::

::: exercise exr:syl-dihedral {level=2}
1. Sia $n$ dispari e $p$ un primo dispari che divide $n$. Dimostra che il $p$-sottogruppo di Sylow di $D_n$ è normale, e che $D_n$ ha $n$ 2-sottogruppi di Sylow.
2. Trova i 2-sottogruppi di Sylow di $D_6$, di ordine 12. Dimostra che ce ne sono tre, e dai il normalizzatore di uno di essi.
:::

::: exercise exr:syl-compute {level=2 compute=true}
Usa il pacchetto `examples/A3/sylow/`.

1. Per ogni ordine $n < 1000$ e ogni primo $p$ che divide $n$, elenca i valori di $n_p$ che il @thm:syl-third ammette. Quali ordini sotto 1000 hanno il maggior numero di valori ammessi di $n_2$?
2. Esegui l'@alg:syl-sieve con il limite 999. Quanti ordini lascia aperti? Verifica che gli ordini 60, 168, 360, 504 e 660 siano tra essi. Questi sono gli ordini dei gruppi semplici sotto 1000 che non sono ciclici.
:::

::: exercise exr:syl-binomial-proof {level=3}
Questo esercizio dà una seconda dimostrazione del @lem:syl-binomial-mod-p, con $n = p^k m$ e $p \nmid m$.

1. Dimostra che $\binom{n}{p^k} = m \prod_{i=1}^{p^k - 1} \frac{n - i}{p^k - i}$.
2. Sia $1 \leq i < p^k$, e sia $p^v$ la più grande potenza di $p$ che divide $i$. Dimostra che $p^v$ è anche la più grande potenza di $p$ che divide $n - i$ e $p^k - i$.
3. Dimostra che dopo aver semplificato per $p^v$, il numeratore e il denominatore del fattore relativo a $i$ sono congrui modulo $p$ e non sono multipli di $p$.
4. Concludi che $\binom{n}{p^k} \equiv m \pmod p$.
:::

::: exercise exr:syl-normalizer-overgroup {level=3}
Sia $P$ un $p$-sottogruppo di Sylow di un gruppo finito $G$, e sia $H$ un sottogruppo con $N_G(P) \subseteq H$. Dimostra che $N_G(H) = H$. Usa l'argomento di Frattini per $H$ dentro $N_G(H)$. Deduci la @prop:syl-normalizer-self come caso particolare.
:::

::: exercise exr:syl-p-subgroup-normalizer {level=3}
Sia $P$ un $p$-sottogruppo di Sylow di $G$ e $Q$ un $p$-sottogruppo con $Q \subseteq N_G(P)$.

1. Dimostra che $QP$ è un sottogruppo di $G$, e che il suo ordine è una potenza di $p$. Usa la @prop:cos-product-formula.
2. Concludi che $Q \subseteq P$.
3. Usa il punto 2 per dare un'altra dimostrazione di $n_p \equiv 1 \pmod p$: nell'azione di $P$ su $\operatorname{Syl}_p(G)$ per coniugio, mostra che $P$ è l'unico punto fisso senza usare il @thm:syl-second.
:::

::: exercise exr:syl-p2q {level=3}
Siano $p$ e $q$ primi distinti. Dimostra che nessun gruppo di ordine $p^2 q$ è semplice.

1. Se $p > q$, mostra che $n_p = 1$.
2. Se $p < q$ e $n_q > 1$, mostra che $n_q = p^2$, e che $q$ divide $p + 1$. Concludi che $p = 2$ e $q = 3$.
3. Concludi con il caso 1 della dimostrazione della @prop:syl-not-simple.
:::

::: exercise exr:syl-a5-counts {level=3}
Sia $G$ un gruppo semplice di ordine 60.

1. Mostra che $n_5 = 6$, e conta gli elementi di ordine 5.
2. Mostra che $n_3 = 10$. Escludi $n_3 = 4$ con l'azione sui 3-sottogruppi di Sylow, come nel caso 3 della dimostrazione della @prop:syl-not-simple.
3. Mostra che $n_2 \neq 3$ nello stesso modo. Verifica che $A_5$ ha $n_5 = 6$ e $n_3 = 10$.
:::

::: exercise exr:syl-order-132 {level=3}
Dimostra che nessun gruppo di ordine $132 = 4 \cdot 3 \cdot 11$ è semplice. Supponi che lo sia, e conta gli elementi di ordine 11 e di ordine 3.
:::

::: exercise exr:syl-sylow-1872 {level=4 source=sylow1872}
Sylow enunciò i suoi teoremi per gruppi di sostituzioni, cioè gruppi di permutazioni di un insieme finito. Dimostrò che un gruppo di questo tipo, di ordine $p^k m$, con $p \nmid m$, ha un sottogruppo di ordine $p^k$, che ce ne sono $1 + jp$ per un certo $j \geq 0$, e che sono coniugati.

1. Usa il teorema di Cayley (@thm:act-cayley) per mostrare che le tre affermazioni per i gruppi di permutazioni valgono per ogni gruppo finito.
2. Sia $p$ un primo. Trova il numero dei $p$-sottogruppi di Sylow di $S_p$. Usa il @thm:syl-third per dimostrare il teorema di Wilson, $(p - 1)! \equiv -1 \pmod p$.
3. Dimostra che la più grande potenza di $p$ che divide $(p^2)!$ è $p^{p+1}$.
4. Dividi $\{1, \dots, p^2\}$ in $p$ blocchi di $p$ numeri consecutivi. Sia $c_i$ il $p$-ciclo che permuta ciclicamente il blocco $i$, e sia $t$ la permutazione $x \mapsto x + p$, con i numeri presi modulo $p^2$ in $\{1, \dots, p^2\}$. Dimostra che il gruppo generato da $c_1, \dots, c_p$ e $t$ è un $p$-sottogruppo di Sylow di $S_{p^2}$.
:::

::: exercise exr:syl-wielandt-general {level=4 source=wielandt1959}
La dimostrazione del @thm:syl-first è dovuta a Wielandt. Questo esercizio la estende. Sia $|G| = p^k m$ con $p \nmid m$, e sia $0 \leq j \leq k$.

1. Sia $n = p^k m$. Mostra che $\binom{n}{p^j} = p^{k-j} m \binom{n - 1}{p^j - 1}$, e che $p$ non divide $\binom{n - 1}{p^j - 1}$. Usa il punto 2 dell'@exr:syl-binomial-proof per $\binom{n-1}{p^j - 1} = \prod_{i=1}^{p^j - 1} \frac{n - i}{i}$.
2. Fai agire $G$ sui suoi sottoinsiemi di cardinalità $p^j$ per moltiplicazione a sinistra. Mostra che la dimensione di qualche orbita non è divisibile per $p^{k-j+1}$.
3. Mostra che lo stabilizzatore di un sottoinsieme in un'orbita così ha ordine $p^j$. Quindi $G$ ha un sottogruppo di ordine $p^j$ per ogni $j \leq k$.
4. Mostra in altro modo che un gruppo di ordine $p^k$ ha un sottogruppo di ogni ordine $p^j$, per induzione con la @prop:act-p-group-center e il teorema di Cauchy.
:::
