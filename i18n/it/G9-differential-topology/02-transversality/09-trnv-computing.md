---
title: Conteggio dopo una spinta
source: content/G9-differential-topology/02-transversality/09-trnv-computing.md
source_hash: "06f20686"
translator: agent
reviewed_by: ""
---

Quante volte due curve si incontrano? Questa sezione calcola il numero e lo dimostra, anche per tutte le curve vicine.

## Curve e scatole

Siano $P$ e $Q$ curve chiuse regolari nel piano con parametri in $[0, 1]$. Le loro componenti sono somme finite di termini $a \cos 2\pi kt$ e $b \sin 2\pi kt$. Sia
$$ F(s, t) = P(s) - Q(t) , \qquad DF(s, t) = \bigl( P'(s) \;\; {-Q'(t)} \bigr) . $$ {#eq:trnv-crossing-map}
Le intersezioni sono gli zeri di $F$. In uno zero, $P$ e $Q$ sono trasversali esattamente quando la matrice $2 \times 2$ $DF$ è invertibile. La @fig:trnv-count mostra due curve con le loro intersezioni.

::: figure fig:trnv-count {fig=g9-trnv-count width=0.95}
Due curve chiuse e le loro intersezioni. (a) Le curve nel piano, con un punto in ogni intersezione. (b) Il quadrato dei parametri $(s, t)$. La prima componente di $F$ si annulla sulle linee viola, la seconda sulle linee verdi. Le scatole sono quelle del certificato, una attorno a ogni zero di $F$.
:::

Per intervalli $s$ e $t$ un programma può calcolare due intervalli che contengono le componenti di $F$ sulla scatola $B = s \times t$, e quattro per le voci di $DF$. Ogni operazione arrotonda l'estremo inferiore per difetto e quello superiore per eccesso. Così gli intervalli sono corretti nonostante gli errori di arrotondamento.

::: algorithm alg:trnv-crossings (Le intersezioni di due curve chiuse)
Input: $F$ come nell'@eq:trnv-crossing-map, una larghezza minima $w$, e un limite $\mu \geq 0$ per una spinta. Tutti gli intervalli si allargano di $\mu$ a tutti e due gli estremi.

1. Dividi $[0, 1]^2$ in scatole e mettile in un elenco. Ripeti i passi da 2 a 4 finché l'elenco è vuoto.
2. Prendi una scatola $B$ dall'elenco. Se un intervallo per $F(B)$ mostra che una componente di $F$ non ha zeri su $B$, scarta $B$.
3. Altrimenti usa l'@alg:trnv-certificate su una scatola leggermente più grande $B'$. Se trova esattamente uno zero in $B'$, registralo, a meno che lo stesso zero non sia già stato registrato. Se non trova alcuno zero in $B'$, scarta $B$.
4. Se il passo 3 non decide nulla, dividi $B$ in quattro scatole e mettile nell'elenco. Se $B$ è più piccola di $w$, fermati e rispondi "indeterminato".

Output: l'elenco delle intersezioni, oppure "indeterminato".
:::

::: algorithm alg:trnv-certificate (Esattamente uno zero trasversale in una scatola)
Input: una scatola $B$ con centro $c$, e gli intervalli per $F(c)$ e per $DF(B)$.

1. Prendi la matrice dei punti medi degli intervalli per $DF(B)$ e calcola un'inversa approssimata $Y$ in virgola mobile. È ammessa qualsiasi $Y$ invertibile.
2. Calcola una scatola che contenga
$$ K(B) = c - Y F(c) + \bigl( I - Y \, DF(B) \bigr) (B - c) . $$ {#eq:trnv-krawczyk}

Output: "esattamente uno zero, ed è trasversale" se $K(B)$ è nell'interno di $B$. "Nessuno zero" se $K(B)$ e $B$ non hanno punti in comune. Altrimenti "nessuna decisione".
:::

*Perché questa è una dimostrazione.* Sia $T(z) = z - Y F(z)$. Per il teorema del valore medio in ogni componente, $T(B) \subseteq K(B)$. Uno zero di $F$ in $B$ è un punto fisso di $T$, quindi sta in $K(B)$. Questo dà la risposta "nessuno zero". Ora supponi che $K(B)$ sia nell'interno di $B$ e sia $r = (r_1, r_2)$ le semilarghezze di $B$. Le semilarghezze di $K(B)$ sono minori di $r$. Quindi per ogni matrice $A$ negli intervalli per $DF(B)$ le voci soddisfano $\sum_j |(I - YA)_{ij}| \, r_j < r_i$. Quindi $I - YA$ ha norma minore di $1$ rispetto alla norma $\max_i |v_i|/r_i$. Quindi $YA$ è invertibile, e anche $A$ è invertibile. L'applicazione $T$ manda $B$ in se stessa ed è una contrazione, quindi ha esattamente un punto fisso in $B$. Poiché $Y$ è invertibile, questo è l'unico zero di $F$ in $B$, e lì $DF$ è invertibile.

Questa funzione calcola la scatola $K(B)$.

```go file=examples/G9/transversality/curves.go region=krawczyk
// krawczyk encloses c - Y F(c) + (I - Y DF(b)) (b - c), where c is the centre
// of b and Y is an approximate inverse of the middle points of DF(b).
func (p Pair) krawczyk(b Box) (k Box, ok bool) {
    c := Box{Point(b[0].Mid()), Point(b[1].Mid())}
    f, _ := p.at(c)
    _, d := p.at(b)
    y, ok := inverse(d)
    if !ok {
        return b, false
    }
    for i := range k {
        k[i] = c[i]
        for j := range b {
            // e is the entry (i, j) of I - Y DF(b).
            e := Point(0)
            if i == j {
                e = Point(1)
            }
            for l := range f {
                e = e.Sub(Point(y[i][l]).Mul(d[l][j]))
            }
            k[i] = k[i].Sub(Point(y[i][j]).Mul(f[j]))
            k[i] = k[i].Add(e.Mul(b[j].Sub(c[j])))
        }
    }
    return k, true
}
```

Due zeri registrati sono diversi se le loro scatole $K$ non hanno punti in comune. Sono uguali se una scatola $K$ è contenuta nella scatola $B'$ dell'altro. Se nessuna delle due condizioni vale, la risposta è "indeterminato". Qui $s$ e $s + 1$ contano come lo stesso parametro, e così $t$ e $t + 1$.

## Che cosa dimostra il conteggio

Se l'algoritmo termina con un elenco, allora le curve sono trasversali e l'elenco è completo. Con $\mu > 0$ questo vale per ogni coppia di curve la cui applicazione differisce da $F$ al più di $\mu$, in ogni componente e in ogni derivata parziale prima. Tutte queste coppie hanno lo stesso numero di intersezioni. Gli intervalli contengono i valori per ogni coppia entro $\mu$, quindi la stessa esecuzione con le stesse scatole è una dimostrazione per ognuna di esse. Il testo dopo il @cor:trnv-constant-count mostra che un limite di questo tipo esiste, e qui $\mu$ è un numero noto. Se le curve si toccano, la risposta è sempre "indeterminato".

::: example ex:trnv-ellipse (Un conteggio a mano e con un programma)
Sia $P$ la circonferenza unitaria e sia $Q$ l'ellisse $(x/1.5)^2 + (y/0.7)^2 = 1$. *A mano:* le equazioni sono lineari in $x^2$ e $y^2$ e danno $x^2 = 459/704$ e $y^2 = 245/704$. Quindi ci sono quattro intersezioni $(\pm 0.8075, \pm 0.5899)$. *Con un programma:* il test trova quattro scatole certificate, e ognuna contiene uno di questi punti. Con $\mu = 2^{-7}$ certifica comunque quattro intersezioni.
:::

I test del pacchetto `examples/G9/transversality` considerano anche 200 coppie di curve casuali con termini fino a $k = 3$. Per ogni coppia il numero certificato è pari, come il Capitolo 3 dimostrerà per tutte le curve chiuse trasversali nel piano. Una spinta casuale minore di $\mu$ non cambia il numero. Queste esecuzioni dimostrano il conteggio per le coppie che trattano, purché il programma e l'aritmetica del computer siano corretti.

::: check chk:trnv-computing
1. Due circonferenze di raggio $1$ si toccano esternamente. Che cosa risponde il programma, e che cosa risponde dopo una spinta di una circonferenza di $0.01$ lungo la retta dei centri?
2. Perché il passo 3 dell'@alg:trnv-crossings usa una scatola $B'$ più grande di $B$?
3. L'algoritmo termina con 6 intersezioni per $\mu = 10^{-3}$. Che cosa sai su una coppia di curve i cui valori e derivate differiscono al più di $10^{-4}$ da quelli di $P$ e $Q$?
:::
