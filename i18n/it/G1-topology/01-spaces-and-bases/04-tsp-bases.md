---
title: Basi
source: content/G1-topology/01-spaces-and-bases/04-tsp-bases.md
source_hash: "a10b7662"
translator: agent
reviewed_by: ""
---

Una topologia ha spesso troppi insiemi aperti per poterli elencare. In uno spazio metrico ogni insieme aperto è un'unione di palle, e le palle bastano per descrivere la topologia.

::: definition def:tsp-basis (Base)
Sia $X$ un insieme. Una **base** per una topologia su $X$ è una famiglia $\mathcal{B}$ di sottoinsiemi di $X$ con due proprietà.

1. Ogni $x \in X$ sta in un certo $B \in \mathcal{B}$.
2. Se $x \in B_1 \cap B_2$ con $B_1, B_2 \in \mathcal{B}$, esiste un $B_3 \in \mathcal{B}$ con $x \in B_3 \subseteq B_1 \cap B_2$.

La topologia generata da $\mathcal{B}$ ha come insiemi aperti gli insiemi $U$ tali che per ogni $x \in U$ esiste un $B \in \mathcal{B}$ con $x \in B \subseteq U$.
:::

::: lean def:tsp-basis
:::

La @fig:tsp-basis-criterion mostra la proprietà 2.

::: figure fig:tsp-basis-criterion {fig=g1-tsp-basis-criterion width=0.5}
Un punto $x$ in due insiemi della base $B_1$ e $B_2$, e un terzo insieme della base $B_3$ che contiene $x$ e sta in $B_1 \cap B_2$.
:::

::: theorem thm:tsp-basis-criterion (Criterio per le basi)
1. Sia $\mathcal{B}$ una base. La topologia generata da $\mathcal{B}$ è una topologia, e i suoi insiemi aperti sono le unioni di elementi di $\mathcal{B}$.
2. Sia $(X, \mathcal{T})$ uno spazio e $\mathcal{B} \subseteq \mathcal{T}$. Allora $\mathcal{B}$ è una base che genera $\mathcal{T}$ esattamente quando per ogni $U \in \mathcal{T}$ e ogni $x \in U$ esiste un $B \in \mathcal{B}$ con $x \in B \subseteq U$.
:::

::: proof
Per la parte 1, l'insieme vuoto è aperto perché non ha punti, e $X$ è aperto per la proprietà 1. Un'unione di insiemi aperti è aperta: un punto dell'unione appartiene a uno degli insiemi, e un insieme di base contenente quel punto sta in quell'insieme. Siano $U$ e $V$ aperti e $x \in U \cap V$. Scegli $B_1, B_2 \in \mathcal{B}$ con $x \in B_1 \subseteq U$ e $x \in B_2 \subseteq V$. La proprietà 2 dà $B_3$ con $x \in B_3 \subseteq U \cap V$. Ogni $B \in \mathcal{B}$ è aperto, poiché per ognuno dei suoi punti va bene $B$ stesso. Quindi le unioni di insieme della base sono aperte. Ogni aperto $U$ è l'unione degli insiemi della base scelti attorno ai suoi punti.

Per la parte 2, se $\mathcal{B}$ genera $\mathcal{T}$, la condizione è la definizione. Viceversa, supponi vera la condizione. Con $U = X$ dà la proprietà 1, e con l'insieme aperto $U = B_1 \cap B_2$ dà la proprietà 2. Ogni $U \in \mathcal{T}$ è aperto nella topologia generata da $\mathcal{B}$, per la condizione. Ogni insieme aperto in quella topologia è un'unione di elementi di $\mathcal{B} \subseteq \mathcal{T}$, quindi appartiene a $\mathcal{T}$.
:::

::: lean thm:tsp-basis-criterion
:::

Le palle di uno spazio metrico formano una base della sua topologia. Vale anche per le palle di raggio $1/m$. Gli intervalli aperti a estremi razionali formano una base numerabile di $\mathbb{R}$. Gli insiemi $\{x\}$ formano una base della topologia discreta. In uno spazio finito gli insiemi aperti minimi $U_x$ della @sec:tsp-closed formano una base, poiché ogni aperto $U \ni x$ contiene $U_x$.

## Contare le topologie finite

Una topologia su un insieme finito è determinata dagli insiemi $U_x$, poiché questi formano una base. Valgono due regole: $x \in U_x$, e se $y \in U_x$ allora $U_y \subseteq U_x$, poiché $U_x$ è un insieme aperto che contiene $y$. Viceversa, gli insiemi con queste regole sono gli aperti minimi della topologia che generano come base. Quindi una topologia sui punti $0, \dots, n - 1$ è una scelta degli insiemi $U_x$ con le due regole.

Il programma li costruisce un punto alla volta. Una topologia sui punti $0, \dots, k$ si restringe a una topologia su $0, \dots, k - 1$, con $U_y \setminus \{k\}$ al posto di $U_y$. Dato lo spazio più piccolo, il nuovo punto $k$ è determinato da due insiemi. L'insieme $S = U_k \setminus \{k\}$ è un'unione di insiemi $U_y$, quindi è aperto. L'insieme $T$ dei vecchi punti $y$ con $k \in U_y$ è chiuso, poiché $y \in T$ e $y \in U_z$ implicano $k \in U_z$. Vale anche $U_k \subseteq U_y$ per $y \in T$, quindi $S \subseteq U_y$.

::: algorithm alg:tsp-count (Contare le topologie su $n$ punti)
1. In ingresso: $n$. Parti dallo spazio senza punti.
2. Per $k = 0, \dots, n - 1$, sostituisci ogni spazio su $0, \dots, k - 1$ con le sue estensioni:
3. | Per ogni insieme aperto $S$ e ogni insieme chiuso $T$ con $S \subseteq U_y$ per ogni $y \in T$:
4. | | Poni $U_k = S \cup \{k\}$, e aggiungi $k$ a $U_y$ per ogni $y \in T$.
5. In uscita: il numero di spazi su $n$ punti.
:::

Ogni topologia su $n$ punti compare una volta sola, a partire dalle topologie sui suoi primi punti. La funzione Go esegue i passi 3 e 4. Visita gli spazi in profondità e li conta, quindi non deve memorizzarne l'elenco:

```go file=examples/G1/finitetop/finitetop.go region=extend
for _, S := range opens {
    for _, T := range closeds {
        ok := true
        for y := 0; y < n && ok; y++ {
            if T>>y&1 == 1 && S&^s.U[y] != 0 {
                ok = false
            }
        }
        if !ok {
            continue
        }
        u := make([]uint32, n+1)
        for y := 0; y < n; y++ {
            u[y] = s.U[y]
            if T>>y&1 == 1 {
                u[y] |= 1 << n
            }
        }
        u[n] = S | 1<<n
        f(Space{N: n + 1, U: u})
    }
}
```

I conteggi per $n = 0, \dots, 7$ sono 1, 1, 4, 29, 355, 6942, 209 527 e 9 535 241 (@fig:tsp-count). Non si conosce una formula chiusa per questi numeri.

::: figure fig:tsp-count {fig=g1-tsp-count width=0.8}
Il numero $T(n)$ di topologie su $n$ punti, su scala logaritmica in base 10. I conteggi sono del programma Go di questa sezione.
:::

## Topologie più fini

::: definition def:tsp-finer (Topologia più fine)
Siano $\mathcal{T}$ e $\mathcal{T}'$ due topologie su $X$. Allora $\mathcal{T}'$ è **più fine** di $\mathcal{T}$, e $\mathcal{T}$ è **più grossolana** di $\mathcal{T}'$, quando $\mathcal{T} \subseteq \mathcal{T}'$. È **strettamente più fine** anche quando $\mathcal{T} \ne \mathcal{T}'$.
:::

::: lean def:tsp-finer
:::

La topologia discreta è la topologia più fine su $X$, e quella indiscreta è la più grossolana.

::: proposition prop:tsp-finer-bases (Confronto tramite basi)
Siano $\mathcal{B}$ e $\mathcal{B}'$ basi che generano rispettivamente $\mathcal{T}$ e $\mathcal{T}'$. Allora $\mathcal{T}'$ è più fine di $\mathcal{T}$ esattamente quando per ogni $B \in \mathcal{B}$ e ogni $x \in B$ esiste un $B' \in \mathcal{B}'$ con $x \in B' \subseteq B$.
:::

::: proof
Se $\mathcal{T} \subseteq \mathcal{T}'$, allora ogni $B \in \mathcal{B}$ appartiene a $\mathcal{T}'$, e la parte 2 del @thm:tsp-basis-criterion dà $B'$. Viceversa, sia $U \in \mathcal{T}$ e $x \in U$. Scegli $B \in \mathcal{B}$ con $x \in B \subseteq U$, e poi $B'$ con $x \in B' \subseteq B$. Quindi $U \in \mathcal{T}'$.
:::

In $\mathbb{R}^2$ i dischi aperti e i quadrati aperti danno la stessa topologia, poiché ogni disco attorno a un punto contiene un quadrato lì attorno, e ogni quadrato contiene un disco.

::: example ex:tsp-sorgenfrey (La retta di Sorgenfrey)
Gli intervalli semiaperti $[a, b)$ con $a < b$ formano una base su $\mathbb{R}$: l'intersezione di due di essi è vuota o è di nuovo di questa forma. La **retta di Sorgenfrey** $\mathbb{R}_{\ell}$ è $\mathbb{R}$ con la topologia che generano. È strettamente più fine della topologia standard. Per $x \in (a, b)$ l'intervallo $[x, b)$ contiene $x$ e sta in $(a, b)$, quindi $\mathbb{R}_{\ell}$ è più fine per la @prop:tsp-finer-bases. L'insieme $[0, 1)$ è aperto in $\mathbb{R}_{\ell}$ ma non in $\mathbb{R}$, poiché nessun intervallo aperto attorno a $0$ sta in $[0, 1)$ (@fig:tsp-sorgenfrey).
:::

::: figure fig:tsp-sorgenfrey {fig=g1-tsp-sorgenfrey width=0.6}
In alto: l'intervallo semiaperto $[x, b)$ sta nell'intervallo aperto $(a, b)$. In basso: ogni intervallo aperto $(a', b')$ attorno a $x$ ha punti a sinistra di $x$, fuori da $[x, x + \varepsilon)$.
:::

Più una topologia è fine, più insiemi aperti ha e meno successioni convergono. La @fig:tsp-comparison confronta sei topologie su $\mathbb{R}$. La topologia cofinita è più grossolana di quella standard, poiché gli insiemi finiti sono chiusi in $\mathbb{R}$, e più grossolana di quella conumerabile. La topologia conumerabile non è confrontabile con quella standard: $(0, 1)$ è aperto solo nella topologia standard, e $\mathbb{R} \setminus \mathbb{Q}$ solo in quella conumerabile. Allo stesso modo non è confrontabile con $\mathbb{R}_{\ell}$, poiché ogni $[x, x + \varepsilon)$ contiene numeri razionali.

::: figure fig:tsp-comparison {fig=g1-tsp-comparison width=0.6}
Sei topologie su $\mathbb{R}$, le più fini in alto. Una linea unisce due topologie quando quella superiore è strettamente più fine di quella inferiore, senza topologie del diagramma in mezzo.
:::

::: check chk:tsp-bases
1. La famiglia degli intervalli aperti $(a, b)$ con $b - a < 1$ è una base della topologia standard su $\mathbb{R}$?
2. Gli intervalli chiusi $[a, b]$ con $a < b$ formano una base su $\mathbb{R}$? Gli intervalli $[a, b]$ con $a \le b$?
3. Dimostra che ogni insieme $[a, b)$ è chiuso in $\mathbb{R}_{\ell}$.
:::
