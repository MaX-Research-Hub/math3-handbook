---
title: I caratteri di GL2 su un campo finito
source: content/A8-representations-of-finite-groups/06-mackey-theory/06-mck-gl2.md
source_hash: "86249b7c"
translator: agent
reviewed_by: ""
---

A4, Sezione 10.8, ha contato le classi di coniugio di $\mathrm{GL}_2$ su un campo finito. Questa sezione trova tutti i suoi caratteri irriducibili e i loro gradi. L'induzione dalle matrici triangolari dà la maggior parte di essi, la formula di Mackey stabilisce quali sono irriducibili e un conteggio con il gruppo affine trova il resto.

In tutto quello che segue, $F$ è un campo finito con $q$ elementi, e $G = \mathrm{GL}_2(F)$, di ordine $(q^2 - 1)(q^2 - q) = q(q - 1)^2(q + 1)$.

## Le classi

Per la @prop:canf-classes-gl2, $G$ ha $q^2 - 1$ classi in quattro famiglie. La @fig:mck-gl2-classes le disegna per $q = 5$.

| Famiglia | Rappresentante | Classi | Elementi in una classe | Rette fissate |
| --- | --- | --- | --- | --- |
| scalare | $aI$ | $q - 1$ | $1$ | $q + 1$ |
| un blocco | $J(a) = \begin{pmatrix} a & 1 \\ 0 & a \end{pmatrix}$ | $q - 1$ | $q^2 - 1$ | $1$ |
| spezzata | $\operatorname{diag}(a, b)$, $a \ne b$ | $(q - 1)(q - 2)/2$ | $q(q + 1)$ | $2$ |
| ellittica | nessun autovalore in $F$ | $q(q - 1)/2$ | $q(q - 1)$ | $0$ |

L'ultima colonna conta le rette per $0$ in $F^2$ che la matrice manda in sé stesse, le sue rette proprie. Una matrice ellittica $g$ ha un polinomio caratteristico irriducibile $f$ di grado $2$. L'anello $F[g]$ è isomorfo a $F[x]/(f)$, che è un campo con $q^2$ elementi per la @prop:rquo-irreducible-maximal e il @thm:rquo-adjoin-root. La dimostrazione in A4 mostra che il centralizzatore di $g$ è $F[g]^{\times}$, di ordine $q^2 - 1$. Quindi un elemento ellittico è un elemento non nullo di un campo $E$ con $q^2$ elementi, che agisce su $E \cong F^2$ per moltiplicazione.

::: figure fig:mck-gl2-classes {fig=a8-mck-gl2-classes width=0.95}
I $480$ elementi di $\mathrm{GL}_2$ sul campo con $5$ elementi, in quattro bande, una per ogni famiglia. La larghezza di una banda è il suo numero di elementi: $4 \cdot 1 = 4$ scalari, $4 \cdot 24 = 96$ con un blocco, $6 \cdot 30 = 180$ spezzate e $10 \cdot 20 = 200$ ellittiche. I tratti dentro una banda separano le sue classi.
:::

## Matrici triangolari e rette

Sia $B$ il sottogruppo delle matrici triangolari superiori in $G$, di ordine $q(q - 1)^2$. Sia $T$ il gruppo delle matrici diagonali e $U$ quello delle matrici $\begin{pmatrix} 1 & b \\ 0 & 1 \end{pmatrix}$. L'applicazione $B \to T$ che conserva la diagonale è un omomorfismo con nucleo $U$, quindi $U$ è normale in $B$ e $B/U \cong T$.

Il gruppo $G$ agisce sulle $q + 1$ rette per $0$ in $F^2$, e l'azione è transitiva. Lo stabilizzatore della retta $L_0 = \langle e_1 \rangle$ è $B$. Quindi le classi laterali sinistre $xB$ corrispondono alle rette $xL_0$, e $\operatorname{Ind}_B^G 1$ è il carattere di permutazione $\pi$ sulle rette (@prop:indr-induced-perm). Sia $w = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$.

::: proposition prop:mck-bruhat (Due classi laterali doppie) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
$G = B \sqcup BwB$, e $B \cap wBw^{-1} = T$.
:::

::: proof
Per la Sezione 6.1, le classi laterali doppie $B \backslash G/B$ corrispondono alle orbite di $B$ sulle rette. Il gruppo $B$ fissa $L_0$. Le altre rette sono $\langle (x, 1) \rangle$ per $x \in F$, e $\begin{pmatrix} 1 & b \\ 0 & 1 \end{pmatrix}$ manda $\langle (x, 1) \rangle$ in $\langle (x + b, 1) \rangle$. Quindi $B$ è transitivo su queste $q$ rette, e ci sono due orbite. La matrice $w$ manda $L_0$ in $\langle e_2 \rangle \ne L_0$, quindi $B$ e $BwB$ sono le due classi laterali doppie. Infine, $wBw^{-1}$ è il gruppo delle matrici triangolari inferiori, e interseca $B$ in $T$.
:::

La @prop:mck-double-coset-size conferma le dimensioni: $|BwB| = |B|^2/|T| = q^2(q - 1)^2$, e $|B| + |BwB| = q(q - 1)^2(q + 1) = |G|$. La @fig:mck-lines mostra le due orbite per $q = 5$.

::: figure fig:mck-lines {fig=a8-mck-lines width=0.8}
Le $6$ rette per $0$ nel piano su $\mathbb{Z}/5$, disegnate come punti su una circonferenza: la retta $L_0 = \langle (1, 0) \rangle$ in alto, e le rette $\langle (x, 1) \rangle$ per $x = 0, \dots, 4$. Il gruppo $B$ fissa $L_0$. La matrice con $b = 1$ in $U$ sposta le altre cinque rette in un ciclo, come mostrano le frecce. Quindi $B$ ha due orbite, e $G = B \sqcup BwB$.
:::

## Il carattere di Steinberg

L'azione sulle rette è doppiamente transitiva, poiché $G$ manda ogni coppia di vettori indipendenti in ogni altra coppia. Per il @thm:indr-doubly-transitive, $\pi - 1$ è irriducibile, come trovato nel Capitolo 5.

::: definition def:mck-steinberg (Carattere di Steinberg)
La **rappresentazione di Steinberg** di $G$ è la rappresentazione irriducibile con carattere $\mathrm{St} = \pi - 1$, dove $\pi = \operatorname{Ind}_B^G 1$ è il carattere di permutazione sulle $q + 1$ rette.
:::

::: lean def:mck-steinberg
:::

::: proposition prop:mck-steinberg (Valori del carattere di Steinberg) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
Il carattere $\mathrm{St}$ è irriducibile di grado $q$. I suoi valori nelle classi scalare, un blocco, spezzata ed ellittica sono $q$, $0$, $1$ e $-1$.
:::

::: proof
È irriducibile per l'osservazione qui sopra. Il valore $\pi(g)$ è il numero di rette fissate da $g$, dall'ultima colonna della tabella. Sottraiamo $1$.
:::

## La serie principale

Siano $\alpha$ e $\beta$ caratteri lineari di $F^{\times}$. Allora
$$ (\alpha \otimes \beta)\begin{pmatrix} a & b \\ 0 & d \end{pmatrix} = \alpha(a)\beta(d) $$
è un carattere lineare di $B$, poiché la diagonale di un prodotto di matrici triangolari è il prodotto delle diagonali. È $1$ su $U$.

::: definition def:mck-principal-series (Serie principale)
La **rappresentazione della serie principale** $W(\alpha, \beta)$ è $\operatorname{Ind}_B^G(\alpha \otimes \beta)$, di grado $[G : B] = q + 1$. Scriviamo $W(\alpha, \beta)$ anche per il suo carattere.
:::

::: lean def:mck-principal-series
:::

::: theorem thm:mck-principal-series (La serie principale) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
Siano $\alpha, \beta, \alpha', \beta'$ caratteri lineari di $F^{\times}$.

1. $\langle W(\alpha, \beta), W(\alpha', \beta') \rangle = [\alpha = \alpha', \beta = \beta'] + [\alpha = \beta', \beta = \alpha']$, dove $[\,\cdot\,]$ vale $1$ quando la condizione è soddisfatta e $0$ altrimenti.
2. Se $\alpha \ne \beta$, allora $W(\alpha, \beta)$ è irriducibile, e $W(\alpha, \beta) = W(\beta, \alpha)$. Insiemi diversi $\{\alpha, \beta\}$ danno caratteri diversi.
3. $W(\alpha, \alpha) = \alpha(\det) + \alpha(\det)\,\mathrm{St}$, ed entrambi i termini sono irriducibili.
4. Per $g \in G$, $W(\alpha, \beta)(g) = \sum_L \alpha(\lambda_L)\beta(\det g/\lambda_L)$, con la somma sulle rette $L$ fissate da $g$, dove $\lambda_L$ è l'autovalore di $g$ su $L$.
:::

::: proof
Per il punto 1, usiamo il @cor:mck-intertwining con $H = K = B$ e i rappresentanti $1, w$. Il termine per $1$ è $\langle \alpha \otimes \beta, \alpha' \otimes \beta' \rangle_B$. Caratteri lineari distinti sono ortogonali, e $\alpha \otimes \beta = \alpha' \otimes \beta'$ esattamente quando $\alpha = \alpha'$ e $\beta = \beta'$, dai valori in $\operatorname{diag}(a, 1)$ e $\operatorname{diag}(1, d)$. Per $w$, il gruppo $K_w$ è $T$, e $w^{-1}\operatorname{diag}(a, d)w = \operatorname{diag}(d, a)$. Quindi ${}^w(\alpha \otimes \beta)$ è $\beta \otimes \alpha$ su $T$, e il termine per $w$ è $\langle \beta \otimes \alpha, \alpha' \otimes \beta' \rangle_T$, che vale $1$ esattamente quando $\beta = \alpha'$ e $\alpha = \beta'$.

Il punto 2 segue dal punto 1 per il @thm:chor-irreducibility. Due caratteri irriducibili con prodotto scalare $1$ sono uguali.

Per il punto 3, $\det$ ristretto a $B$ è $ad$, quindi $\alpha \otimes \alpha = \operatorname{Res}_B(\alpha \circ \det)$. Per la @prop:indr-push-pull, $W(\alpha, \alpha) = \alpha(\det) \cdot \operatorname{Ind}_B^G 1 = \alpha(\det)(1 + \mathrm{St})$. Moltiplicare per $\alpha(\det)$, di valore assoluto $1$, conserva la norma, quindi $\alpha(\det)\mathrm{St}$ è irriducibile.

Per il punto 4, la classe laterale $xB$ corrisponde alla retta $L = xL_0$, e $x^{-1}gx \in B$ esattamente quando $g$ fissa $L$. La matrice $x^{-1}gx$ è allora triangolare con diagonale $\lambda_L$ e $\det g/\lambda_L$. Applichiamo $(\ast)$ della Sezione 6.2.
:::

L'elenco finora ha $q - 1$ caratteri $\alpha(\det)$ di grado $1$, $q - 1$ caratteri $\alpha(\det)\mathrm{St}$ di grado $q$, e $(q - 1)(q - 2)/2$ caratteri $W(\alpha, \beta)$ di grado $q + 1$. Sono distinti. L'applicazione $\det$ è suriettiva su $F^{\times}$, quindi gli $\alpha(\det)$ sono diversi, e per il punto 1 i caratteri $W$ per insiemi diversi $\{\alpha, \beta\}$ non hanno una componente in comune. In tutto ci sono $(q - 1)(q + 2)/2$ caratteri. Ci sono $q^2 - 1$ classi, quindi mancano ancora $q(q - 1)/2$ caratteri irriducibili.

## Caratteri cuspidali

::: definition def:mck-cuspidal (Rappresentazione cuspidale)
Una rappresentazione irriducibile $V$ di $G$ è una **rappresentazione cuspidale** quando nessun vettore non nullo di $V$ è fissato da $U$.
:::

::: lean def:mck-cuspidal
:::

::: theorem thm:mck-gl2-degrees (I caratteri irriducibili di GL2) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
Il gruppo $G$ ha i seguenti $q^2 - 1$ caratteri irriducibili:

1. i $q - 1$ caratteri $\alpha(\det)$, di grado $1$;
2. i $q - 1$ caratteri $\alpha(\det)\mathrm{St}$, di grado $q$;
3. i $(q - 1)(q - 2)/2$ caratteri $W(\alpha, \beta)$ con $\alpha \ne \beta$, di grado $q + 1$;
4. $q(q - 1)/2$ caratteri cuspidali, ciascuno di grado $q - 1$.
:::

::: proof
Innanzitutto, una rappresentazione irriducibile $V$ è cuspidale esattamente quando il suo carattere non è nell'elenco da 1 a 3. Lo spazio $V^U$ dei vettori fissati da $U$ è mandato in sé stesso da $B$, poiché $U$ è normale in $B$. Se $V^U \ne 0$, allora $B$ agisce su di esso attraverso il gruppo abeliano $B/U \cong T$, quindi una certa retta in $V^U$ è stabile per $B$. Il gruppo $B$ agisce su di essa per un carattere $\alpha \otimes \beta$, quindi per reciprocità $V$ è una componente di $W(\alpha, \beta)$, ed è nell'elenco. Viceversa, se $V$ è una componente di $W(\alpha, \beta)$, allora $\operatorname{Res}_B V$ contiene $\alpha \otimes \beta$ per reciprocità, che è $1$ su $U$. Quindi $V^U \ne 0$.

Quindi i $q(q - 1)/2$ caratteri mancanti sono quelli cuspidali. Sia $P$ il gruppo delle matrici $\begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix}$. Manda l'insieme dei vettori $(x, 1)$ in sé stesso tramite $x \mapsto ax + b$, quindi $P \cong \operatorname{Aff}(F)$, con $U$ come le traslazioni. Sia $\chi$ cuspidale. Per la @prop:mck-affine-group, i caratteri irriducibili di $P$ sono $q - 1$ caratteri lineari che valgono $1$ su $U$ e $\psi_{q-1}$. Se uno di questi $q - 1$ caratteri lineari fosse una componente di $\operatorname{Res}_P\chi$, darebbe un vettore non nullo fissato da $U$. Quindi $\operatorname{Res}_P\chi = m\,\psi_{q-1}$ con $m \ge 1$, e $\chi(1) \ge q - 1$.

Ora contiamo. Per il @cor:chor-sum-squares, i gradi cuspidali soddisfano
$$ \sum_{\chi \text{ cuspidale}}\chi(1)^2 = |G| - (q - 1)(1 + q^2) - \frac{(q - 1)(q - 2)}{2}(q + 1)^2 = \frac{q(q - 1)}{2}(q - 1)^2. $$
Ci sono $q(q - 1)/2$ termini, ciascuno almeno $(q - 1)^2$. Quindi ciascuno è esattamente $(q - 1)^2$.
:::

Per $q = 3$ le quattro famiglie hanno $2 + 2 + 1 + 3 = 8$ caratteri, dei gradi $1, 1, 3, 3, 4, 2, 2, 2$, come nel Capitolo 4. Per $q = 5$ hanno $4 + 4 + 6 + 10 = 24$ caratteri, e per $q = 7$, $6 + 6 + 15 + 21 = 48$. La @fig:mck-gl2-degrees mostra come i quadrati dei gradi riempiono $|G|$. Per $q = 7$, $6 + 294 + 960 + 756 = 2016$. Per $q = 2$ il teorema vale ancora, con $G \cong S_3$. Il suo unico carattere cuspidale ha grado $1$: è il segno, che non è della forma $\alpha(\det)$.

::: figure fig:mck-gl2-degrees {fig=a8-mck-gl2-degrees width=0.95}
La somma dei quadrati dei gradi di $\mathrm{GL}_2$ sui campi con $3$, $5$ e $7$ elementi, come barre di lunghezza $|G| = 48$, $480$ e $2016$, ciascuna ridotta alla stessa larghezza. Le quattro parti sono i caratteri lineari, i caratteri $\alpha(\det)\mathrm{St}$, la serie principale e i caratteri cuspidali. Per $q = 7$ le parti sono $6$, $294$, $960$ e $756$.
:::

## Calcolo dei gradi

Il pacchetto `examples/A8/mackey` costruisce $G$ per un primo $q$, come permutazioni dei $q^2 - 1$ vettori non nulli, e segue la dimostrazione.

::: algorithm alg:mck-gl2 (Gradi di GL2 su un campo primo)
Ingressi: un primo $q \ge 3$. Output: i caratteri della serie principale, e il numero e il grado dei caratteri cuspidali.

1. Costruisci $G$ e $B$, e le loro classi.
2. Per ogni coppia $i \le j$ di indici di caratteri lineari di $F^{\times}$, induci $\alpha_i \otimes \alpha_j$ da $B$ a $G$. Per $i < j$ tieni $W(\alpha_i, \alpha_j)$. Per $i = j$ tieni $\alpha_i(\det)$ e $W(\alpha_i, \alpha_i) - \alpha_i(\det)$.
3. Verifica che i caratteri tenuti siano ortonormali.
4. Sottrai i quadrati dei loro gradi da $|G|$. Il numero di caratteri cuspidali è il numero di classi meno il numero di caratteri tenuti. Trova il grado $d$ tale che $d^2$ per questo numero sia uguale al resto.
:::

```go file=examples/A8/mackey/mackey.go region=gl2
var irr [][]characters.Cyc
for i := range m {
    for j := i; j < m; j++ {
        ab := characters.FromPerm(clB, m, func(b groups.Perm) characters.Cyc {
            e := Entries(p, b)
            return lin(i, e[0][0]).Mul(lin(j, e[1][1]))
        })
        w := induce.Induce(cl, clB, in, ab)
        if i < j {
            irr = append(irr, w)
            continue
        }
        det := characters.FromPerm(cl, m, func(g groups.Perm) characters.Cyc { return lin(i, Det(p, g)) })
        st := make([]characters.Cyc, len(w))
        for c := range w {
            st[c] = w[c].Sub(det[c])
        }
        irr = append(irr, det, st)
    }
}
rest := int64(len(cl.G.Elems))
for _, chi := range irr {
    d, _ := chi[0].Rational()
    rest -= d.Num().Int64() * d.Num().Int64()
}
cusp := len(cl.Rep) - len(irr)
deg := int64(0)
for deg*deg*int64(cusp) < rest {
    deg++
}
```

Qui `lin(i, a)` è $\alpha_i(a) = \zeta^{i\ell}$ per $a = r^{\ell}$, con $r$ il più piccolo generatore di $F^{\times}$ e $\zeta = e^{2\pi i/(q - 1)}$. La funzione `Entries` legge la matrice dalla permutazione. Il controllo del passo 3 viene eseguito dopo l'elenco, nella funzione `Principal`. I test confermano i gradi $1, 1, 2, 2, 2, 3, 3, 4$ per $q = 3$, i $24$ gradi per $q = 5$ (quattro di $1$, dieci di $4$, quattro di $5$, sei di $6$), e i $48$ gradi per $q = 7$.

::: check chk:mck-gl2
1. Trova $|B|$, $|T|$ e $|U|$ per $q = 4$, e verifica che $|B| = |T|\,|U|$.
2. Calcola $W(\alpha, \beta)$ in $\operatorname{diag}(a, b)$ con $a \ne b$ dal punto 4 del @thm:mck-principal-series.
3. Quanti caratteri cuspidali ha $\mathrm{GL}_2$ sul campo con $4$ elementi, e di quale grado?
:::
