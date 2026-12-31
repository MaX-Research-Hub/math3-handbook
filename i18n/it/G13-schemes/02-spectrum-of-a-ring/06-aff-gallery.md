---
title: Una galleria
source: content/G13-schemes/02-spectrum-of-a-ring/06-aff-gallery.md
source_hash: "6aaa2084"
translator: agent
reviewed_by: ""
---

## Otto schemi affini

La @fig:aff-gallery disegna otto spettri, e la tabella dà i loro punti. In essa $R$ è un [[discrete-valuation-ring|anello di valutazione discreta]] con campo delle frazioni $K$ e campo residuo $k_R$, per esempio $\mathbb{Z}_{(p)}$, e $k$ è un campo.

::: figure fig:aff-gallery {fig=g13-aff-gallery width=0.95}
Otto spettri. Un punto pieno è un punto chiuso, e un punto vuoto è un punto che non è chiuso. Una barra larga in un punto significa che la sua spiga ha elementi nilpotenti non nulli. Nell'ultima figura le linee vanno da un punto alle sue specializzazioni: il punto generico del piano, tre delle infinite curve per l'origine e l'origine.
:::

| anello | punti | campi residui | funzioni nilpotenti |
| --- | --- | --- | --- |
| $k$ | uno | $k$ | solo $0$ |
| $k[\varepsilon]$ | uno | $k$ | tutti i $b\varepsilon$ |
| $R$ | uno chiuso, uno aperto | $k_R$ e $K$ | solo $0$ |
| $\mathbb{Z}$ | $(p)$ e $(0)$ | $\mathbb{F}_p$ e $\mathbb{Q}$ | solo $0$ |
| $\mathbb{Z}[i]$ | $(\pi)$ e $(0)$ | campi finiti e $\mathbb{Q}(i)$ | solo $0$ |
| $\mathbb{Z}/12$ | due, entrambi aperti e chiusi | $\mathbb{F}_2$ e $\mathbb{F}_3$ | $0$ e $6$ |
| $k[x] \times k$ | una retta e un altro punto | quelli della retta, e $k$ | solo $0$ |
| $k[x, y]_{(x, y)}$ | l'origine, le curve, il punto generico | $k$, campi delle funzioni delle curve, $k(x, y)$ | solo $0$ |

*Un anello di valutazione discreta.* I primi sono l'ideale massimale e $(0)$. Gli aperti sono $\varnothing$, $\{\eta\}$ e l'intero spazio, con gli anelli $0$, $K$ e $R$. Questo spazio è un pezzetto di una curva liscia: un punto $s$ e il punto generico.

*Gli interi e i numeri interi gaussiani.* Entrambi gli anelli sono domini a ideali principali, e i primi gaussiani $\pi$ sono elencati nel @thm:ufd-gaussian-primes. Un aperto non vuoto esclude un numero finito di punti chiusi. La spiga di $\operatorname{Spec}\mathbb{Z}$ in $(p)$ è $\mathbb{Z}_{(p)}$, e in $(0)$ è $\mathbb{Q}$.

*Un anello artiniano.* Per il @thm:rcrt-crt abbiamo $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$. Lo spettro è formato da due punti, e ciascuno di essi è aperto. I loro anelli sono le spighe $\mathbb{Z}/4$ e $\mathbb{Z}/3$ (@prop:lclz-z12). In generale un anello artiniano è un prodotto finito di anelli locali artiniani (@thm:nart-structure). Quindi il suo spettro è un insieme finito con la topologia discreta, e ogni punto porta il suo anello locale.

*Un prodotto.* L'elemento $e = (1, 0)$ di $k[x] \times k$ è un idempotente, quindi lo spazio non è connesso (@prop:lrs-idempotents). È unione disgiunta di una retta e di un punto, come dimostri nell'@exr:aff-product per due anelli qualsiasi. Per un numero infinito di schemi affini non vuoti l'unione disgiunta non è affine, perché non è quasicompatta.

*Un piano vicino a un punto.* I primi di $A = k[x, y]_{(x, y)}$ sono i primi di $k[x, y]$ contenuti in $(x, y)$ (@thm:lclz-prime-correspondence). Sono $(0)$, i primi $(f)$ con $f$ irriducibile e $f(0, 0) = 0$, e $(x, y)$. Quindi questo spazio ha un punto chiuso, e ogni chiuso non vuoto lo contiene. Le curve per l'origine ci sono, ma nessuno degli altri loro punti chiusi.

## Un aperto che non è affine

Ogni aperto principale $D(f)$ è uno schema affine. Sulla retta su $k$ ogni aperto è un qualche $D(f)$, poiché tutti gli ideali sono principali. Ora sia $U$ il piano privato dell'origine. È l'unione di $D(x)$ e $D(y)$, poiché solo l'origine contiene sia $x$ sia $y$ (@fig:aff-punctured). Una funzione razionale ha i suoi poli lungo un'intera curva, e una curva non entra nell'origine. Quindi ci si aspetta che tutte le funzioni su $U$ siano polinomi.

::: figure fig:aff-punctured {fig=g13-aff-punctured width=0.95}
Il piano privato dell'origine come unione di due aperti principali. Su $D(x)$ le funzioni possono avere una potenza di $x$ come denominatore, e su $D(y)$ una potenza di $y$. Una funzione sull'unione sta in entrambi gli anelli, e allora non ha denominatore.
:::

::: proposition prop:aff-punctured (Il piano privato dell'origine non è affine) {lean="none: the proof is long and is left to a later pass"}
Sia $k$ un campo, sia $X = \operatorname{Spec} k[x, y]$, sia $o$ il punto $(x, y)$, e sia $U = X \setminus \{o\}$ con il fascio $\mathcal{O}_U = \mathcal{O}_X|_U$.

1. La restrizione $k[x, y] = \Gamma(X, \mathcal{O}_X) \to \Gamma(U, \mathcal{O}_U)$ è un isomorfismo.
2. $U$ non è uno schema affine.
:::

::: proof
Un primo che contiene $x$ e $y$ è l'ideale massimale $(x, y)$. Quindi il chiuso $\{o\}$ è $V(x, y)$, e $U = D(x) \cup D(y)$.

1. Per la condizione di fascio una funzione su $U$ è una coppia di una funzione $g$ su $D(x)$ e di una funzione $h$ su $D(y)$ con la stessa restrizione a $D(xy)$. L'anello $k[x, y]_{xy}$ ha come base su $k$ i monomi $x^iy^j$ con $i, j \in \mathbb{Z}$. Il sottoanello $k[x, y]_x$ è generato dai monomi con $j \ge 0$, e $k[x, y]_y$ da quelli con $i \ge 0$. Quindi $g = h$ in $k[x, y]_{xy}$ sta nel sottospazio generato dai monomi con $i \ge 0$ e $j \ge 0$, e questo è $k[x, y]$. Perciò ogni funzione su $U$ è la restrizione di un polinomio. Due polinomi con la stessa restrizione sono uguali in $k[x, y]_{xy}$, che contiene $k[x, y]$, quindi sono uguali.

2. Supponi che $U$ sia uno schema affine. L'inclusione $j : U \to X$ è un morfismo di schemi affini, e sulle funzioni globali è la restrizione della parte 1, un isomorfismo. Per il @cor:aff-duality $j$ è un isomorfismo, e allora è una biiezione sui punti. Ma $o$ non sta in $U$. Questa è una contraddizione.
:::

L'anello delle funzioni di $U$ è l'anello dell'intero piano, e $\operatorname{Spec}$ di quest'anello rimette l'origine al suo posto: l'applicazione canonica $u_U$ del @cor:aff-canonical-map è l'inclusione $U \to X$. In G7 lo stesso ragionamento ha mostrato che il piano privato dell'origine non è una varietà affine (@prop:mrat-punctured). Nell'@exr:aff-punctured-ring fai lo stesso su un anello arbitrario $A$.

Su uno schema affine, le funzioni senza zero comune generano l'ideale unità. Su $U$ le funzioni $x$ e $y$ non hanno zero comune, ma $1 = cx + dy$ non ha soluzione con $c, d \in k[x, y]$. G14 misura questo difetto con gruppi di coomologia.

::: check chk:aff-gallery
1. Trova i punti e gli aperti di $\operatorname{Spec}\mathbb{Z}/30$ e di $\operatorname{Spec} k[x]/(x^2(x - 1))$. Dove sono le funzioni nilpotenti non nulle?
2. Dimostra che $\operatorname{Spec} k[x, y]$ privato del chiuso $V(xy)$ è affine, e trova il suo anello.
3. Quale anello ottieni se ripeti la parte 1 della @prop:aff-punctured per la retta, cioè per $D(x) \subseteq \operatorname{Spec} k[x]$?
4. L'unione di $D(2)$ e $D(3)$ in $\operatorname{Spec}\mathbb{Z}[x]$ è uno schema affine?
:::
