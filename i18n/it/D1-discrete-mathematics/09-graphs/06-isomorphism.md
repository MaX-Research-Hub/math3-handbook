---
title: Isomorfismo
source: content/D1-discrete-mathematics/09-graphs/06-isomorphism.md
source_hash: "329a55d9"
translator: agent
reviewed_by: ""
---

Un grafo è un insieme di vertici e un insieme di coppie, e i nomi dei vertici sono solo nomi. La rete stradale non cambia quando numeriamo le città in un ordine diverso. Questa sezione dice quando due grafi sono uguali a meno dei nomi, e come dimostrare che due grafi non lo sono.

## Stesso grafo, altri nomi

La @fig:isomorphic-pair disegna un grafo due volte. Il primo disegno è $K_{3,3}$ con le etichette dispari in una riga e quelle pari nell'altra. Nel secondo gli stessi sei vertici sono disposti attorno a un esagono. Gli archi sono i sei lati e le tre diagonali lunghe, e sono di nuovo le nove coppie di un'etichetta dispari e una pari. Quindi i due disegni mostrano lo stesso insieme di vertici e lo stesso insieme di archi: sono un solo grafo.

::: figure fig:isomorphic-pair {fig=d1-isomorphic-pair width=0.85}
Due disegni di $K_{3,3}$. Nel primo: i lati $\{1, 3, 5\}$ e $\{2, 4, 6\}$ in due righe. Nel secondo: i vertici attorno a un esagono, con i sei lati e le tre diagonali lunghe $14$, $25$, $36$. Ogni arco unisce un'etichetta dispari a una pari.
:::

Ora rinomina i vertici dell'esagono come $a, b, c, d, e, f$ in ordine. Il nuovo grafo $H$ ha altri vertici, quindi non è uguale a $K_{3,3}$, ma l'applicazione $1 \mapsto a$, $2 \mapsto b$, ..., $6 \mapsto f$ trasporta gli archi dell'uno sugli archi dell'altro. Questa è l'idea della definizione seguente.

::: definition def:graph-isomorphism (Isomorfismo)
Siano $G$ e $H$ grafi. Un **isomorfismo** da $G$ a $H$ è una biiezione $f\colon V(G) \to V(H)$ tale che per tutti i vertici $u, v$ di $G$,
$$ uv \in E(G) \iff f(u) f(v) \in E(H) . $$
Quando esiste un isomorfismo da $G$ a $H$, i grafi sono **isomorfi**, e scriviamo $G \cong H$.
:::

::: lean def:graph-isomorphism
:::

La condizione ha due direzioni. Un arco va in un arco, e un non arco va in un non arco. Poiché $f$ è una biiezione, $f$ induce una biiezione da $E(G)$ a $E(H)$, quindi grafi isomorfi hanno lo stesso numero di archi.

::: proposition prop:graph-isomorphism-equivalence (L'isomorfismo è una relazione di equivalenza)
Per tutti i grafi $G$, $H$, $K$: $G \cong G$; se $G \cong H$ allora $H \cong G$; e se $G \cong H$ e $H \cong K$ allora $G \cong K$.
:::

::: proof
L'applicazione identità di $V(G)$ è un isomorfismo da $G$ a $G$. Se $f$ è un isomorfismo da $G$ a $H$, allora la sua inversa $f^{-1}$ è una biiezione, e per $x = f(u)$ e $y = f(v)$ la condizione diventa $f^{-1}(x) f^{-1}(y) \in E(G) \iff xy \in E(H)$. Quindi $f^{-1}$ è un isomorfismo da $H$ a $G$. Se $f\colon G \to H$ e $g\colon H \to K$ sono isomorfismi, allora $g \circ f$ è una biiezione e $uv \in E(G) \iff f(u)f(v) \in E(H) \iff g(f(u)) g(f(v)) \in E(K)$.
:::

::: lean prop:graph-isomorphism-equivalence
:::

Così i grafi si suddividono in [classi di isomorfismo]{.idx}. Quando diciamo «il» grafo di Petersen o «il» ciclo $C_5$, intendiamo una classe: va bene qualsiasi grafo che vi appartiene. Le classi sono i [grafi non etichettati]{.idx}, e i grafi su un insieme fisso $V$ sono i [grafi etichettati]{.idx}.

::: example ex:graph-c5-self-complementary ($C_5$ è isomorfo al suo complementare)
Sia $G = C_5$ con gli archi $12$, $23$, $34$, $45$, $51$. Il suo complementare ha le altre cinque coppie, $13$, $35$, $52$, $24$, $41$, che formano il ciclo $1, 3, 5, 2, 4$. L'applicazione $f$ con $f(1) = 1$, $f(2) = 3$, $f(3) = 5$, $f(4) = 2$, $f(5) = 4$ manda $12 \mapsto 13$, $23 \mapsto 35$, $34 \mapsto 52$, $45 \mapsto 24$ e $51 \mapsto 41$. Questi sono i cinque archi di $\overline{G}$. La biiezione manda i 5 archi sui 5 archi, e quindi manda anche i 5 non archi sui 5 non archi. Così $f$ è un isomorfismo e $C_5 \cong \overline{C_5}$.
:::

## Invarianti

Per dimostrare che due grafi sono isomorfi, diamo un isomorfismo e verifichiamo gli archi. Per dimostrare che non lo sono, non possiamo provare a mano tutte le $n!$ biiezioni. Troviamo una proprietà che un grafo ha e l'altro no.

::: definition def:graph-invariant (Invariante)
Un **invariante** di un grafo è una proprietà o un numero che è lo stesso per due grafi isomorfi qualsiasi.
:::

::: lean def:graph-invariant
:::

::: proposition prop:isomorphism-invariants (Alcuni invarianti)
Se $G \cong H$, allora $G$ e $H$ hanno lo stesso numero di vertici, lo stesso numero di archi, la stessa sequenza dei gradi e lo stesso numero di triangoli, e $\overline{G} \cong \overline{H}$.
:::

::: proof
Sia $f$ un isomorfismo da $G$ a $H$. È una biiezione sui vertici, e abbiamo visto che induce una biiezione sugli archi. Per un vertice $v$, l'applicazione $f$ manda i vicini di $v$ nei vicini di $f(v)$, e ogni vicino di $f(v)$ ha la forma $f(u)$ con $u$ vicino di $v$. Quindi $f$ manda $N(v)$ su $N(f(v))$ e $\deg_H f(v) = \deg_G v$. Così la lista dei gradi di $H$ è la lista dei gradi di $G$ in un ordine diverso, e le liste ordinate coincidono. Un triangolo $\{u, v, w\}$ di $G$ ha le sue tre coppie in $E(G)$, quindi $\{f(u), f(v), f(w)\}$ è un triangolo di $H$. Lo stesso ragionamento con $f^{-1}$ riporta i triangoli di $H$, quindi i conteggi coincidono. Infine, $f$ manda i non archi in non archi in entrambe le direzioni, che è la condizione per un isomorfismo da $\overline{G}$ a $\overline{H}$.
:::

::: lean prop:isomorphism-invariants
:::

Un invariante può solo distinguere i grafi. Due grafi possono coincidere su tutti gli invarianti della @prop:isomorphism-invariants e nondimeno non essere isomorfi, ma quando differiscono su uno, non sono isomorfi. La @fig:non-isomorphic mostra due grafi con 6 vertici, 9 archi e sequenza dei gradi $(3, 3, 3, 3, 3, 3)$. Il prisma ha due triangoli. Il grafo $K_{3,3}$ non ne ha nessuno, poiché è bipartito e un triangolo richiederebbe due suoi vertici nello stesso lato. Quindi non sono isomorfi.

::: figure fig:non-isomorphic {fig=d1-non-isomorphic width=0.85}
Due grafi cubici su sei vertici. Il primo è $K_{3,3}$, che non ha triangoli. Il secondo è il prisma, con due triangoli colorati uniti da tre archi. Le sequenze dei gradi coincidono, ma il numero di triangoli no.
:::

I capitoli seguenti aggiungono altri invarianti, come il numero di componenti connesse (Capitolo 10) e il numero cromatico (Capitolo 13). Ciascuno fornisce un test in più.

::: pitfall pit:graph-same-degrees (Sequenze dei gradi uguali non bastano)
«Entrambi i grafi hanno sequenza dei gradi $(3, 3, 3, 3, 3, 3)$, quindi sono isomorfi» è falso, come mostra la @fig:non-isomorphic. Invarianti uguali sono una condizione necessaria. Per dimostrare un isomorfismo, da' la biiezione e verifica tutti gli archi.
:::

## Quanti grafi?

::: proposition prop:graph-count-labelled (Grafi etichettati)
Il numero di grafi su un insieme fisso di $n$ vertici è $2^{\binom{n}{2}}$.
:::

::: proof
Un grafo su $V$ è una scelta dell'insieme degli archi, che è un sottoinsieme delle $\binom{n}{2}$ coppie di $V$. Un insieme con $\binom{n}{2}$ elementi ha $2^{\binom{n}{2}}$ sottoinsiemi.
:::

::: lean prop:graph-count-labelled
:::

Per $n = 3$ questo dà 8 grafi etichettati, ma solo 4 a meno di isomorfismo, uno per ogni numero di archi. Una classe di isomorfismo contiene al più $n!$ grafi etichettati su $V$, uno per ogni biiezione di $V$ in sé, e spesso meno. Quindi il numero di grafi non etichettati su $n$ vertici è almeno
$$ \frac{2^{\binom{n}{2}}}{n!} . $$ {#eq:graph-unlabelled-bound}
Per $n = 1, 2, 3, 4$ i numeri sono $1, 2, 4, 11$, e l'@exr:graph-unlabelled-four disegna gli 11. La stima è debole per $n$ piccolo, ma per $n$ grande quasi tutte le classi hanno proprio $n!$ elementi, quindi la stima dà l'ordine di grandezza corretto del conteggio.

Nessuno conosce un algoritmo che stabilisca in tempo polinomiale in $n$ se due grafi su $n$ vertici sono isomorfi. Babai ha dimostrato nel 2016 che il tempo $\exp\big((\log n)^c\big)$ per una costante $c$ basta [@babai2016].

::: check chk:graph-isomorphism
1. Il cammino $P_4$ e la stella $K_{1,3}$ sono isomorfi? Da' un invariante o un isomorfismo.
2. Quanti grafi etichettati su $\{1, 2, 3, 4\}$ hanno esattamente 2 archi? In quante classi di isomorfismo cadono?
3. Dimostra che $\overline{P_4} \cong P_4$.
:::
