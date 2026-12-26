---
title: La scomposizione in pratica
source: content/A4-rings/06-irreducibility/06-irrt-factoring.md
source_hash: "d97b4bb4"
translator: agent
reviewed_by: ""
---

I criteri visti finora rispondono a una domanda: $f$ è irriducibile? Un sistema di algebra computazionale deve anche trovare i fattori quando esistono. Questa sezione descrive come lo fa, prima su $\mathbb{F}_p$ e poi su $\mathbb{Z}$. Dimostriamo i passi principali e accenniamo agli altri.

## Su un campo finito

Il metodo più semplice estende l'@alg:irrt-finite-field. Prova i polinomi monici $g$ di grado $1, 2, \dots$ uno dopo l'altro, e divide $f$ per $g$ tutte le volte che è possibile. Un fattore trovato in questo modo è irriducibile, perché i suoi eventuali fattori hanno grado minore e sono stati già eliminati. La ricerca si ferma quando il grado del resto è minore del doppio del grado corrente, e allora il resto è irriducibile. La funzione `FactorFp` del pacchetto funziona così, e i suoi test verificano che il prodotto dei fattori restituisca $f$ per molti polinomi casuali su $\mathbb{F}_2$, $\mathbb{F}_3$, $\mathbb{F}_5$ e $\mathbb{F}_7$. Per esempio,
$$ x^5 + x + 1 = (x^2 + x + 1)(x^3 + x^2 + 1) \quad \text{su }  \mathbb{F}_2 . $$

Il costo cresce come $p^{n/2}$, il che è troppo lento per $p$ o $n$ grandi. Tre passi migliori derivano dalla @prop:irrt-frobenius-product.

1. *Fattori ripetuti.* Per il @lem:irrt-squarefree, un fattore quadrato di $f$ divide $\gcd(f, Df)$. Quindi un $\gcd(f, Df)$ non costante è un fattore proprio di $f$, a meno che $Df = 0$. Nel caso $Df = 0$, in $f$ compaiono solo potenze $x^{pk}$, e $f = h^p$ per un opportuno $h$ per l'applicazione di Frobenius. In ogni caso il problema si riduce a un polinomio privo di quadrati.
2. *Gradi distinti.* Per un $f$ privo di quadrati, il massimo comune divisore di $f$ e $x^{p^d} - x$ è il prodotto dei fattori irriducibili di $f$ il cui grado divide $d$. Prendendo $d = 1, 2, 3, \dots$ uno dopo l'altro, ed eliminando i fattori trovati, si ordinano i fattori per grado. La potenza $x^{p^d}$ si calcola modulo $f$ per elevamenti ripetuti a quadrato, così i suoi coefficienti non diventano mai grandi.
3. *Gradi uguali.* Un prodotto di più fattori irriducibili dello stesso grado richiede un passo aggiuntivo, per esempio il metodo di Berlekamp qui sotto.

Il secondo passo dà il criterio di Ben-Or che la funzione `IsIrreducible` del pacchetto `fpoly` utilizza. Un polinomio $f$ di grado $n$ su $\mathbb{F}_p$ è irriducibile esattamente quando $\gcd(f, x^{p^d} - x) = 1$ per $d = 1, \dots, \lfloor n/2 \rfloor$. Infatti, un $f$ riducibile ha un fattore irriducibile di un certo grado $d \leq n/2$, e tale fattore divide $x^{p^d} - x$. Viceversa, i fattori irriducibili di $x^{p^d} - x$ hanno grado al più $d < n$, quindi non dividono un $f$ irriducibile di grado $n$.

## Il metodo di Berlekamp

Nel 1967 Berlekamp scoprì che l'algebra lineare può scomporre un polinomio privo di quadrati [@berlekamp1967]. Sia $f$ monico e privo di quadrati di grado $n$, con $r$ fattori irriducibili $g_1, \dots, g_r$. Sia $A = \mathbb{F}_p[x]/(f)$, uno spazio vettoriale su $\mathbb{F}_p$ con base $1, x, \dots, x^{n-1}$. L'applicazione di Frobenius $\beta \mapsto \beta^p$ di $A$ è additiva e fissa gli elementi di $\mathbb{F}_p$, quindi è un'applicazione lineare $Q$. Sia $B$ il nucleo di $Q - I$, l'insieme dei $\beta$ con $\beta^p = \beta$.

Il teorema cinese dei resti del Capitolo 7 mostra che $A$ è isomorfo al prodotto dei campi $K_i = \mathbb{F}_p[x]/(g_i)$. In un campo $K_i$, le soluzioni di $\beta^p = \beta$ sono le radici di $x^p - x$. Sono i $p$ elementi di $\mathbb{F}_p$, per il piccolo teorema di Fermat, e non ce ne sono altri, per il @thm:pring-roots. Quindi $B$ corrisponde alle tuple $(c_1, \dots, c_r)$ con ogni $c_i$ in $\mathbb{F}_p$, e
$$ \dim B = r , $$
il numero di fattori irriducibili di $f$. L'eliminazione di Gauss sulla matrice di $Q - I$ calcola $B$. Se $\dim B = 1$, allora $f$ è irriducibile. Altrimenti prendiamo un $h$ in $B$ non costante. Allora $h \equiv c_i$ modulo $g_i$ per costanti $c_i$ non tutte uguali, e
$$ f = \prod_{c \in \mathbb{F}_p} \gcd(f, h - c) $$
scompone $f$ in almeno due fattori non costanti, poiché $\gcd(f, h - c)$ è il prodotto dei $g_i$ con $c_i = c$.

::: example ex:irrt-berlekamp (Un caso semplice del metodo di Berlekamp)
Sia $f = x^3 + x + 2$ su $\mathbb{F}_5$. Modulo $f$ calcoliamo $x^5 \equiv 3x^2 + x + 2$ e $x^{10} \equiv 4x^2 + 2$. Quindi $Q$ manda $1, x, x^2$ in $1$, $2 + x + 3x^2$ e $2 + 4x^2$. Il nucleo di $Q - I$ è formato dagli $a_0 + a_1 x + a_2 x^2$ con $a_1 + a_2 = 0$, quindi $\dim B = 2$, e $f$ ha due fattori irriducibili. Prendiamo $h = x - x^2$. Allora $\gcd(f, h - 3) = x + 1$ e $\gcd(f, h - 2) = x^2 - x + 2$, come nell'@ex:irrt-cubics-f5.
:::

Il costo del metodo di Berlekamp cresce come una potenza di $n$ moltiplicata per $p$. Metodi successivi sostituiscono il fattore $p$ con una potenza di $\log p$, usando elementi casuali di $B$. I dettagli si trovano in Knuth [@knuth1997] e in Lidl e Niederreiter [@lidl1997].

## Sugli interi

Un fattore di $f$ su $\mathbb{Z}$ ha coefficienti limitati, quindi esiste solo un numero finito di candidati. Il limite deriva dalle radici complesse.

::: proposition prop:irrt-factor-bound (Un limite sui coefficienti di un fattore)
Sia $f = a_n x^n + \dots + a_0$ in $\mathbb{Z}[x]$ di grado $n \geq 1$, e poniamo
$$ B = 1 + \max_{i < n} \frac{\lvert a_i \rvert}{\lvert a_n \rvert} . $$

1. Ogni radice complessa $z$ di $f$ soddisfa $\lvert z \rvert < B$.
2. Se $g = b_k x^k + \dots + b_0$ in $\mathbb{Z}[x]$ divide $f$, allora $\lvert b_j \rvert \leq \lvert b_k \rvert \binom{k}{j} B^{k - j}$ per ogni $j$, e $\lvert b_k \rvert \leq \lvert a_n \rvert$.
:::

::: proof
1. Sia $M = \max_{i < n} \lvert a_i \rvert$. Se $M = 0$, l'unica radice è $0$, e $B = 1$. Sia $M > 0$ e $\lvert z \rvert \geq B$. Allora $\lvert z \rvert > 1$, e
$$ \Big\lvert \sum_{i < n} a_i z^i \Big\rvert \leq M \sum_{i < n} \lvert z \rvert^i = M \frac{\lvert z \rvert^n - 1}{\lvert z \rvert - 1} < \frac{M}{\lvert z \rvert - 1} \lvert z \rvert^n \leq \lvert a_n \rvert \lvert z \rvert^n , $$
poiché $\lvert z \rvert - 1 \geq B - 1 = M / \lvert a_n \rvert$. Quindi $a_n z^n$ non può cancellare gli altri termini, e $f(z) \neq 0$.
2. Il coefficiente direttore $b_k$ divide $a_n$, quindi $\lvert b_k \rvert \leq \lvert a_n \rvert$. Per il teorema fondamentale dell'algebra, $g = b_k (x - z_1) \cdots (x - z_k)$ su $\mathbb{C}$, e ogni $z_i$ è una radice di $f$, quindi $\lvert z_i \rvert < B$. Moltiplicando, $b_j = \pm b_k e_{k-j}$, dove $e_m$ è la somma dei prodotti di $m$ radici. Ha $\binom{k}{m}$ termini, ciascuno di valore assoluto minore di $B^m$. Quindi $\lvert b_j \rvert \leq \lvert b_k \rvert \binom{k}{k-j} B^{k-j}$, e $\binom{k}{k-j} = \binom{k}{j}$.
:::

Per $x^4 + 4$ si ottiene $B = 5$, e un fattore monico di secondo grado ha $\lvert b_1 \rvert \leq 2 \cdot 5 = 10$ e $\lvert b_0 \rvert \leq 25$. I veri fattori $x^2 \pm 2x + 2$ sono ben dentro questi limiti. La @fig:irrt-factor-bound mostra un esempio più grande. Il limite è grossolano, e se ne conoscono di più stretti [@knuth1997], ma qualsiasi limite finito rende la ricerca finita.

::: figure fig:irrt-factor-bound {fig=a4-irrt-factor-bound width=0.9}
Il limite della @prop:irrt-factor-bound per $f = x^6 + x^5 - 3x^4 + x^3 + x^2 - 9x + 3 = (x^3 - 3x + 1)(x^3 + x^2 + 3)$, dove $B = 10$. A sinistra: le radici complesse di $f$ nel piano, tutte dentro la circonferenza di raggio $B$. Si trovano dentro la circonferenza tratteggiata di raggio 1,9. A destra: per un fattore monico di grado 3, il limite $\binom{3}{j} 10^{3-j}$ sul coefficiente di $x^j$, come colonne alte su scala logaritmica, accanto ai coefficienti $1, 3, 0, 1$ del fattore $x^3 - 3x + 1$, come colonne corte.
:::

Una ricerca su tutti i polinomi a coefficienti interi entro il limite è ancora troppo lenta. Nel 1969 Zassenhaus diede il piano che i sistemi usano ancora oggi [@zassenhaus1969]:

1. si rende $f$ primitivo e privo di quadrati;
2. si sceglie un primo $p$ che non divide il coefficiente direttore, tale che $\overline{f}$ sia privo di quadrati, e si scompone $\overline{f}$ su $\mathbb{F}_p$;
3. si sollevano i fattori modulo $p$ a fattori modulo $p^k$, dove $p^k$ è più del doppio del limite della @prop:irrt-factor-bound; questo passo è il lemma di Hensel, una forma del metodo di Newton;
4. per ogni insieme di fattori sollevati, si calcola il prodotto, si prendono i coefficienti modulo $p^k$ nell'intervallo tra $-p^k/2$ e $p^k/2$, e si verifica per divisione se il prodotto è un fattore di $f$ su $\mathbb{Z}$.

La scelta $p^k > 2 \cdot \text{limite}$ nel passo 3 fa funzionare il passo 4. Per un $f$ monico, un fattore monico su $\mathbb{Z}$ è congruo modulo $p^k$ a un prodotto di fattori sollevati, e i suoi coefficienti sono gli unici rappresentanti nell'intervallo. Il passo 4 è dove $x^4 + 1$ costa tempo. Modulo ogni primo ha almeno due fattori, e l'algoritmo deve provare ogni sottoinsieme prima di concludere che solo il prodotto completo, cioè $f$ stesso, divide $f$. Per polinomi di grado grande che si scompongono in molti pezzi modulo ogni primo, il numero di sottoinsiemi cresce esponenzialmente. Un metodo basato su reticoli, trovato nel 1982, elimina questa crescita.

::: check chk:irrt-factoring
1. Calcola $\gcd(f, Df)$ per $f = x^3 + x^2 + x + 1$ su $\mathbb{F}_2$, e trova il fattore ripetuto.
2. Su $\mathbb{F}_3$, calcola $\gcd(x^4 + 1, x^9 - x)$. Che cosa ti dice sui fattori di $x^4 + 1$?
3. Calcola $B$ per $f = 2x^3 - 5x + 3$, e limita i coefficienti di un fattore $x + b_0$.
4. Perché il passo 4 del piano di Zassenhaus richiede $p^k$ maggiore del doppio del limite, e non solo maggiore del limite?
:::
