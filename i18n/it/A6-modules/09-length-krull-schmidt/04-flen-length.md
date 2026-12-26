---
title: Lunghezza
source: content/A6-modules/09-length-krull-schmidt/04-flen-length.md
source_hash: "f7ac277c"
translator: agent
reviewed_by: ""
---

## La lunghezza è additiva

::: theorem thm:flen-length-additive (La lunghezza è additiva)
Sia $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ una successione esatta breve di moduli. Allora $B$ ha lunghezza finita esattamente quando $A$ e $C$ hanno lunghezza finita, e in tal caso
$$ \ell(B) = \ell(A) + \ell(C) . $$ {#eq:flen-additive}
:::

::: proof
Sia $N = f(A) = \ker g$. Allora $N \cong A$, e $B/N \cong C$ per il primo teorema di isomorfismo. Per il @thm:flen-finite-length e la @prop:flen-extension, applicata a entrambe le condizioni sulle catene, $B$ ha lunghezza finita esattamente quando la hanno $N$ e $B/N$.

Siano $N = N_0 \supset \dots \supset N_r = 0$ e $B/N = Q_0 \supset \dots \supset Q_s = 0$ serie di composizione. Per la corrispondenza, $Q_i = P_i/N$ per sottomoduli $B = P_0 \supset \dots \supset P_s = N$, e $P_{i-1}/P_i \cong Q_{i-1}/Q_i$ per il terzo teorema di isomorfismo. Quindi
$$ B = P_0 \supset \dots \supset P_s = N_0 \supset \dots \supset N_r = 0 $$
è una serie di composizione di $B$, di lunghezza $s + r = \ell(C) + \ell(A)$.
:::

::: lean thm:flen-length-additive
:::

I fattori di composizione di $B$ sono quelli di $A$ insieme a quelli di $C$. Ne derivano tre regole.

::: corollary cor:flen-length-rules (Regole per la lunghezza)
Siano $M$ e $N$ di lunghezza finita.

1. $\ell(M \oplus N) = \ell(M) + \ell(N)$.
2. Se $N \subseteq M$ e $\ell(N) = \ell(M)$, allora $N = M$.
3. Per un endomorfismo $f$ di $M$, le tre condizioni «$f$ è iniettiva», «$f$ è suriettiva» e «$f$ è un isomorfismo» sono equivalenti.
:::

::: proof
Il punto 1 è l'@eq:flen-additive per $0 \to M \to M \oplus N \to N \to 0$. Nel punto 2, $\ell(M/N) = 0$, quindi $M/N = 0$. Per il punto 3, la successione $0 \to \ker f \to M \to f(M) \to 0$ dà $\ell(M) = \ell(\ker f) + \ell(f(M))$. Se $f$ è iniettiva, allora $\ell(f(M)) = \ell(M)$, e $f(M) = M$ per il punto 2. Se $f$ è suriettiva, allora $\ell(\ker f) = 0$, quindi $\ker f = 0$.
:::

::: lean cor:flen-length-rules
:::

Il punto 3 non vale per $\mathbb{Z}$: la moltiplicazione per $2$ è iniettiva e non suriettiva. In $\mathbb{Z}(p^\infty)$, la moltiplicazione per $p$ è suriettiva, poiché il gruppo è divisibile, e non iniettiva.

## Moduli ciclici su un dominio a ideali principali

::: proposition prop:flen-zn-length (La lunghezza di $R/(a)$) {lean="none: the proof needs a composition series built from a prime factorization, a long argument that is not in Lean yet"}
Sia $R$ un dominio a ideali principali, e sia $a = p_1 p_2 \cdots p_t$ con i $p_i$ primi, non necessariamente distinti.

1. $R/(a)$ ha lunghezza $t$, e i suoi fattori di composizione sono gli $R/(p_i)$, ciascuno tante volte quante $p_i$ compare in $a$.
2. In particolare, per $n \geq 1$, $\ell(\mathbb{Z}/n)$ è il numero $\Omega(n)$ dei fattori primi di $n$, contati con molteplicità, e $\ell(k[x]/(f))$ è il numero dei fattori irriducibili monici di $f \neq 0$, contati con molteplicità.
3. Un gruppo abeliano finito $G$ ha $\ell(G) = \Omega(|G|)$.
:::

::: proof
I sottomoduli di $R/(p)$ sono gli $I/(p)$ per ideali $I \supseteq (p)$. Poiché $(p)$ è massimale (@prop:ufd-pid-irreducible-maximal), $R/(p)$ è semplice. Per il punto 1, procediamo per induzione su $t$. Se $t = 0$, allora $R/(a) = 0$. Altrimenti $a = p_1 b$, e la moltiplicazione per $p_1$ manda $R/(b)$ su $(p_1)/(a)$. È iniettiva poiché $R$ è un dominio d'integrità. Quindi
$$ 0 \to R/(b) \xrightarrow{p_1} R/(a) \to R/(p_1) \to 0 $$
è esatta, e il @thm:flen-length-additive dà il punto 1. Il punto 2 è il punto 1 per $\mathbb{Z}$ e per $k[x]$. Per il punto 3, $G$ è finito, quindi ha lunghezza finita. Un $\mathbb{Z}$-modulo semplice è generato da ogni elemento non nullo, quindi è $\mathbb{Z}/n$ con $n \neq 0$, poiché $\mathbb{Z}$ non è semplice. Per il punto 1, $n$ è primo. Gli ordini dei fattori di una serie di composizione moltiplicati danno $|G|$, per il teorema di Lagrange, quindi ce ne sono $\Omega(|G|)$.
:::

Ad esempio $\ell(\mathbb{Z}/60) = \Omega(2^2 \cdot 3 \cdot 5) = 4$, come nell'@ex:flen-z60. Su $\mathbb{Q}$, $x^4 - x^2 = x^2(x - 1)(x + 1)$, quindi $\ell(\mathbb{Q}[x]/(x^4 - x^2)) = 4$. Su $\mathbb{Q}$, $x^2 + 1$ è irriducibile, quindi $\ell(\mathbb{Q}[x]/(x^2 + 1)) = 1$, e su $\mathbb{C}$ la lunghezza è $2$. La lunghezza dipende dall'anello: come spazio vettoriale su $\mathbb{Q}$, $\mathbb{Q}[x]/(x^2 + 1)$ ha lunghezza $2$. La @fig:flen-length mostra $\Omega(n)$ per $n \leq 30$.

::: figure fig:flen-length {fig=a6-flen-length width=0.95}
La lunghezza $\ell(\mathbb{Z}/n) = \Omega(n)$ per $n = 1, \dots, 30$, con un grafico a barre. Il colore in evidenza segna i primi, che hanno lunghezza $1$. Le barre più alte sono quelle di $n = 16$ e $n = 24$, di lunghezza $4$.
:::

Per il punto 3, tutti i gruppi abeliani di ordine $n$ hanno la stessa lunghezza e gli stessi fattori di composizione. Quindi la lunghezza non distingue $\mathbb{Z}/4$ da $\mathbb{Z}/2 \oplus \mathbb{Z}/2$.

::: algorithm alg:flen-length (La lunghezza a partire da una scomposizione) {lean="none: the proof that the method is correct rests on the length of a quotient of a principal ideal domain, which is not in Lean yet"}
Ingressi: i fattori invarianti $d_1, \dots, d_s \geq 1$ di un gruppo abeliano finito $G = \bigoplus \mathbb{Z}/d_i$. Uscita: $\ell(G)$ e i fattori di composizione.

1. $\ell \gets 0$, e $c(p) \gets 0$ per ogni primo $p$
2. per $i = 1, \dots, s$: $\quad m \gets d_i$
3. $\quad$ per $p = 2, 3, \dots$ finché $p^2 \leq m$: finché $p \mid m$: $m \gets m/p$, $c(p) \gets c(p) + 1$, $\ell \gets \ell + 1$
4. $\quad$ se $m > 1$: $c(m) \gets c(m) + 1$, $\ell \gets \ell + 1$
5. restituisci $\ell$ e i $\mathbb{Z}/p$ con $c(p) > 0$, ciascuno $c(p)$ volte
:::

Per il @cor:flen-length-rules e la @prop:flen-zn-length, il risultato è corretto. Il lavoro è di $O(\sqrt{d_i})$ divisioni per ogni $i$. Il pacchetto `examples/A6/length` lo implementa, e fa lo stesso per $\mathbb{F}_p[x]/(f)$, con divisioni di prova per i polinomi monici, un grado dopo l'altro:

```go file=examples/A6/length/length.go region=factors
for _, d := range inv {
    m := d
    for p := int64(2); p*p <= m; p++ {
        for m%p == 0 {
            m /= p
            c[p]++
        }
    }
    if m > 1 {
        c[m]++ // the last prime factor is larger than the square root
    }
}
```

## Spazi vettoriali su un anello a divisione

::: proposition prop:flen-vector-space (Lunghezza su un anello a divisione)
Sia $D$ un anello a divisione.

1. $D$ è semplice come modulo sinistro su se stesso.
2. $\ell(D^n) = n$. Quindi $D^m \cong D^n$ solo quando $m = n$, e una catena propria di sottomoduli di $D^n$ ha al più $n + 1$ termini.
:::

::: proof
Un ideale sinistro $L \neq 0$ di $D$ contiene qualche $d \neq 0$, quindi contiene $d^{-1}d = 1$, e $L = D$. Questo è il punto 1. Il punto 2 segue dal punto 1 del @cor:flen-length-rules, e dal punto 2 del @thm:flen-jordan-holder.
:::

::: lean prop:flen-vector-space
:::

Quindi la dimensione di uno spazio su $D$ è la sua lunghezza, come su un campo. Si ottiene di nuovo che un anello a divisione ha numero di base invariante, come ha mostrato il @thm:lmod-ibn-division.

::: check chk:flen-length
1. Calcola $\ell(\mathbb{Z}/72)$ e i fattori di composizione.
2. Calcola la lunghezza di $\mathbb{F}_2[x]/(x^4 + x)$ come $\mathbb{F}_2[x]$-modulo.
3. Sia $0 \to \mathbb{Z}/4 \to B \to \mathbb{Z}/6 \to 0$ esatta. Calcola $\ell(B)$ e $|B|$.
:::
