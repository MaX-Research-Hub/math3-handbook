---
title: La regola di Murnaghan-Nakayama
source: content/A8-representations-of-finite-groups/09-young-tableaux/07-ytab-mn.md
source_hash: "d03b98e4"
translator: agent
reviewed_by: ""
---

La formula degli uncini dà $\chi^\lambda(1)$. I valori di $\chi^\lambda$ sulle altre classi si ottengono con una regola che toglie un ciclo alla volta, e per ogni ciclo una striscia di caselle dal diagramma.

## Strisce di bordo

Siano $\nu \subseteq \lambda$ partizioni, con il diagramma di $\nu$ contenuto in quello di $\lambda$. Il **diagramma sghembo** $\lambda/\nu$ è l'insieme delle caselle di $\lambda$ che non appartengono a $\nu$. Due caselle sono adiacenti se hanno un lato in comune.

::: definition def:ytab-border-strip (Striscia di bordo)
Un diagramma sghembo $\gamma = \lambda/\nu$ è una **striscia di bordo** di $\lambda$ se ha queste proprietà: non è vuoto, due sue caselle qualsiasi sono collegate da una catena di caselle adiacenti di $\gamma$, e non contiene alcun quadrato $2 \times 2$ di caselle. La sua **dimensione** $|\gamma|$ è il numero delle sue caselle, e la sua **altezza** $\operatorname{ht}(\gamma)$ è il numero delle sue righe meno $1$.
:::

::: lean def:ytab-border-strip
:::

Una striscia di bordo è detta anche uncino marginale. Corre lungo il bordo inferiore destro di $\lambda$, e, se la togliamo, resta il diagramma $\nu$. La @fig:ytab-border-strips mostra le tre strisce di bordo di dimensione $3$ di $(4, 3, 2, 1)$.

::: figure fig:ytab-border-strips {fig=a8-ytab-border-strips width=0.95}
Le tre strisce di bordo di dimensione $3$ di $(4, 3, 2, 1)$, in ombra. Togliendole si ottengono $(2, 2, 2, 1)$, $(4, 1, 1, 1)$ e $(4, 3)$. Ciascuna striscia occupa due righe, quindi ciascuna ha altezza $1$.
:::

Le strisce di dimensione $1$ sono gli angoli, con altezza $0$. Un diagramma $\lambda$ è esso stesso una striscia di bordo esattamente quando non contiene alcun quadrato $2 \times 2$, cioè quando $\lambda = (n - k, 1^k)$ è un uncino. La sua altezza è allora $k$.

## La regola

::: theorem thm:ytab-murnaghan-nakayama (La regola di Murnaghan-Nakayama) {lean="none: Mathlib does not have the Murnaghan-Nakayama rule, and its proof is long and left to a later pass"}
Sia $\lambda$ una partizione di $n$, e sia $\sigma \in S_n$ con cicli di lunghezza $\rho_1, \dots, \rho_l$, in qualsiasi ordine. Sia $\sigma'$ una permutazione di $n - \rho_1$ numeri con cicli di lunghezza $\rho_2, \dots, \rho_l$. Allora
$$ \chi^\lambda(\sigma) = \sum_\gamma (-1)^{\operatorname{ht}(\gamma)}\,\chi^{\lambda \setminus \gamma}(\sigma') , $$ {#eq:ytab-murnaghan-nakayama}
dove $\gamma$ varia sulle strisce di bordo di $\lambda$ di dimensione $\rho_1$, $\lambda \setminus \gamma$ è il diagramma rimanente, e $\chi^\emptyset = 1$.
:::

Enunciamo la regola senza dimostrazione. L'@exr:ytab-mn-proof traccia una dimostrazione a partire dalla formula di Frobenius, e l'@exr:ytab-n-cycle-mn ricava dalla regola il caso di un solo ciclo. Questa è la **regola di Murnaghan-Nakayama**. Per $\rho_1 = 1$, le strisce sono gli angoli, e la regola coincide con la regola di ramificazione del @thm:ytab-branching in $\sigma \in S_{n - 1}$.

L'uso ripetuto della regola produce una somma su catene di strisce, che la @fig:ytab-mn rappresenta come un albero. Ciascun cammino dalla radice al diagramma vuoto contribuisce con il prodotto dei suoi segni. Prendiamo $\lambda = (3, 3)$ e il tipo di ciclo $(2, 2, 2)$. Le due strisce di dimensione $2$ di $(3, 3)$ lasciano $(3, 1)$ con altezza $0$ e $(2, 2)$ con altezza $1$. Allora $\chi^{(3, 1)}$ in $(2, 2)$ vale $-1$, e $\chi^{(2, 2)}$ in $(2, 2)$ vale $1 + 1 = 2$. Quindi
$$ \chi^{(3, 3)}\big((1\ 2)(3\ 4)(5\ 6)\big) = -1 - 2 = -3 , $$
il valore nella tabella di $S_6$ che l'@alg:symr-gram-schmidt calcola nell'@exr:symr-s6-table.

::: figure fig:ytab-mn {fig=a8-ytab-mn width=0.95}
L'albero della regola di Murnaghan-Nakayama per $\chi^{(3, 3)}$ nel tipo di ciclo $(2, 2, 2)$. Ogni segmento toglie una striscia di bordo di dimensione $2$ e porta il suo segno $(-1)^{\operatorname{ht}}$. I tre cammini verso il diagramma vuoto danno $-1$, $-1$ e $-1$, quindi il valore è $-3$.
:::

## Il valore in un $n$-ciclo

::: proposition prop:ytab-n-cycle (Caratteri in un $n$-ciclo) {lean="none: the proof rests on the Murnaghan-Nakayama rule, which is left to a later pass"}
Sia $c \in S_n$ un $n$-ciclo. Allora $\chi^\lambda(c) = (-1)^k$ se $\lambda = (n - k, 1^k)$ per un certo $k$, e $\chi^\lambda(c) = 0$ altrimenti.
:::

::: proof
Un tabloide di forma $\mu$ è fissato da $c$ solo se ogni riga è unione di cicli di $c$, quindi $\xi^\mu(c) = 1$ se $\mu = (n)$, e $0$ altrimenti. Per il @thm:ytab-young-rule,
$$ \sum_\lambda K_{\lambda\mu}\,\chi^\lambda(c) = \xi^\mu(c) \qquad (\mu \vdash n) . $$
La matrice di Kostka è unitriangolare, quindi è invertibile, e queste equazioni determinano i valori $\chi^\lambda(c)$. Basta quindi verificare che i valori dichiarati le soddisfino. Sia $\mu$ una partizione con $l$ parti. In un riempimento di $(n - k, 1^k)$ di contenuto $\mu$ contato da $K$, gli $1$ riempiono l'inizio della prima riga. La prima colonna sotto di essi contiene $k$ numeri distinti di $\{2, \dots, l\}$ in ordine crescente, e gli altri numeri riempiono la prima riga in ordine crescente. Ciascuna scelta dei $k$ numeri dà un riempimento, quindi $K_{(n - k, 1^k)\mu} = \binom{l - 1}{k}$. Allora
$$ \sum_k (-1)^k\binom{l - 1}{k} = (1 - 1)^{l - 1} , $$
che vale $1$ se $l = 1$, cioè $\mu = (n)$, e $0$ altrimenti.
:::

Per esempio, $\chi^{(3, 2)}$ si annulla in un $5$-ciclo. La regola dice lo stesso, poiché $(3, 2)$ contiene un quadrato $2 \times 2$ e quindi non ha alcuna striscia di bordo di dimensione $5$.

## Calcolo della tabella

Il programma conserva una partizione con $k$ parti come l'insieme dei $k$ numeri $\lambda_i + k - i$. Questi numeri sono distinti, e il diagramma si ricostruisce da essi. Togliere una striscia di bordo di dimensione $r$ vuol dire diminuire di $r$ uno dei numeri, portandolo in una posizione che non appartiene all'insieme e che è almeno $0$. La sua altezza è il numero di elementi dell'insieme strettamente compresi tra la vecchia e la nuova posizione. L'@exr:ytab-mn-proof chiede una dimostrazione di questi fatti.

::: algorithm alg:ytab-mn (Caratteri con la regola di Murnaghan-Nakayama)
Ingressi: una partizione $\lambda$ e un tipo di ciclo $\rho$ della stessa dimensione. Output: il valore di $\chi^\lambda$ nella classe $\rho$.

1. Se $\rho$ è vuoto, restituisci $1$ se $\lambda$ è vuoto e $0$ altrimenti. Se il valore per $\lambda$ e $\rho$ è in memoria, restituiscilo.
2. Per ogni numero $b$ dell'insieme di $\lambda$ tale che $b - \rho_1 \ge 0$ non appartenga all'insieme, sostituisci $b$ con $b - \rho_1$, conta l'altezza e aggiungi il valore segnato del nuovo diagramma in $(\rho_2, \dots)$.
3. Memorizza la somma e restituiscila.
:::

```go file=examples/A8/young/young.go region=mn
r := rho[0]
var chi int64
for i, b := range beta {
    if b-r < 0 || used[b-r] {
        continue
    }
    height := 0
    for _, c := range beta {
        if b-r < c && c < b {
            height++
        }
    }
    nb := append([]int(nil), beta...)
    nb[i] = b - r
    sort.Sort(sort.Reverse(sort.IntSlice(nb)))
    var nu Partition
    for j, c := range nb {
        if p := c - (k - 1 - j); p > 0 {
            nu = append(nu, p)
        }
    }
    term := Char(nu, rho[1:])
    if height%2 == 1 {
        term = -term
    }
    chi += term
}
```

La memoria conserva i valori per i diagrammi più piccoli, comuni a molti rami dell'albero. Il test verifica che la regola dia la tabella dell'@alg:symr-gram-schmidt per ogni $n \le 7$, che include la tabella di $S_6$ dell'@exr:symr-s6-table. Verifica inoltre la @prop:ytab-n-cycle per $n \le 9$.

::: check chk:ytab-mn
1. Trova le strisce di bordo di dimensione $2$ di $(3, 2)$ e le loro altezze.
2. Calcola $\chi^{(3, 2)}$ nel tipo di ciclo $(2, 2, 1)$ con la regola.
3. Usa la @prop:ytab-n-cycle per trovare $\chi^{(2, 1, 1)}$ e $\chi^{(2, 2)}$ in un $4$-ciclo.
:::
