---
title: Esercizi
source: content/D3-graph-theory/01-graph-connectivity/exercises.md
source_hash: "5b564e21"
translator: agent
reviewed_by: ""
---

::: exercise exr:kcon-small-values {level=1 compute=true}
Trova $\kappa$, $\kappa'$ e $\delta$ di ciascun grafo e verifica le tue risposte con `Kappa` e `EdgeKappa` di `examples/D3/flow`.

1. $K_{2,4}$.
2. Il cubo $Q_3$.
3. La ruota $W_5$.
4. La rete della @fig:kcon-opening.
5. Il grafo della @fig:kcon-fan.
:::

::: exercise exr:kcon-blocks-example {level=1}
Il grafo $G$ ha i vertici $1, \dots, 10$ e gli archi $12$, $13$, $23$, $34$, $45$, $46$, $56$, $67$, $78$, $79$, $89$ e $5\,10$. Trova i suoi vertici di taglio, i suoi ponti e i suoi blocchi, e disegna il suo albero dei blocchi. Quali blocchi sono blocchi foglia?
:::

::: exercise exr:kcon-cube-ears {level=1}
Scrivi una decomposizione in orecchie del cubo $Q_3$. Quanti cammini ha? Riesci a sceglierne una in cui ogni orecchia dopo $P_0$ abbia lunghezza 1 o 3?
:::

::: exercise exr:kcon-cube {level=2}
Dimostra che $\kappa(Q_d) = d$ per ogni $d \ge 1$. Usa il fatto che $Q_d$ è formato da due copie di $Q_{d-1}$ collegate da un accoppiamento perfetto.
:::

::: exercise exr:kcon-leaf-block {level=2}
Sia $G$ connesso con $\delta(G) \ge 2$ e supponi che $G$ abbia un vertice di taglio. Dimostra che ogni blocco foglia di $G$ è 2-connesso, e quindi che $G$ ha almeno due blocchi 2-connessi. Dai un esempio in cui qualche altro blocco è un ponte.
:::

::: exercise exr:kcon-line-graph {level=2}
Il [grafo delle linee]{.idx} $L(H)$ di un grafo $H$ ha per vertici gli archi di $H$, e due di essi sono adiacenti quando condividono un estremo. Deduci il @thm:kcon-menger-edge dalla seconda parte del @thm:kcon-menger. Aggiungi a $G$ un nuovo vertice $x'$ adiacente a $x$ e un nuovo vertice $y'$ adiacente a $y$, e applica il teorema di Menger in $L(G')$ ai vertici $x'x$ e $yy'$.
:::

::: exercise exr:kcon-diameter-two {level=2}
Dimostra che un grafo $G$ in cui ogni coppia di vertici è a distanza al più 2 soddisfa $\kappa'(G) = \delta(G)$. Prendi un taglio per archi minimo $[X, \overline{X}]$ con meno di $\delta(G)$ archi, mostra che $\lvert X \rvert > \delta(G)$ e trova due vertici a distanza almeno 3.
:::

::: exercise exr:kcon-dirac-sharp {level=2}
Sia $k \ge 2$. Mostra che $K_{k, k+1}$ è $k$-connesso, ma nessun ciclo passa per tutti i $k + 1$ vertici del suo lato maggiore. Quindi $k$ non può essere sostituito da $k + 1$ nella @prop:kcon-dirac-cycle.
:::

::: exercise exr:kcon-block-tree {level=3}
Completa la dimostrazione del @thm:kcon-block-tree: mostra che il grafo dei blocchi non ha cicli. Supponi che abbia il ciclo $B_1\,c_1\,B_2\,c_2 \dots B_r\,c_r\,B_1$ e mostra che $B_1 \cup \dots \cup B_r$ è connesso e non ha vertici di taglio.
:::

::: exercise exr:kcon-closed-ears {level=3}
Dimostra il @thm:kcon-closed-ears. Per una direzione, mostra che aggiungere un'orecchia, aperta o chiusa, a un grafo senza ponti dà un grafo senza ponti. Per l'altra, segui la dimostrazione che (1) implica (3) nel @thm:kcon-whitney-two-connected.
:::

::: exercise exr:kcon-robbins {level=3}
Un'[orientazione]{.idx} di un grafo $G$ assegna a ogni arco $uv$ una delle due direzioni $uv$ e $vu$. È [forte]{.idx} quando il grafo orientato risultante ha un cammino orientato da ogni vertice a ogni altro vertice. Dimostra il teorema di Robbins [@robbins1939]: un grafo connesso ha un'orientazione forte se e solo se non ha ponti. Usa il @thm:kcon-closed-ears.
:::

::: exercise exr:kcon-halin-two {level=3}
Un grafo 2-connesso $G$ è [minimalmente 2-connesso]{.idx} quando $G - e$ non è 2-connesso per ogni arco $e$. Dimostra che un grafo minimalmente 2-connesso ha un vertice di grado 2. Considera l'ultima orecchia di una decomposizione in orecchie.
:::

::: exercise exr:kcon-edge-mader {level=3}
Sia $k \ge 1$. Dimostra che ogni grafo con $n \ge 2$ vertici e più di $(k - 1)(n - 1)$ archi ha un sottografo $k$-connesso per archi. Prendi un sottografo $H$ con $m_H > (k - 1)(n_H - 1)$ e con il minor numero possibile di vertici. Deduci che, per $k \ge 2$, un grado medio almeno $2k - 2$ basta per avere un sottografo $k$-connesso per archi, e confronta con il @thm:kcon-mader.
:::

::: exercise exr:kcon-whitney-sharp {level=3}
Mostra che il @thm:kcon-whitney-inequality non si può migliorare: per tutti gli interi $1 \le a \le b \le c$ esiste un grafo con $\kappa = a$, $\kappa' = b$ e $\delta = c$. Parti da due copie disgiunte di $K_{c+1}$ e aggiungi $b$ archi tra loro.
:::

::: exercise exr:kcon-fewer-pairs {level=3}
Siano $v_1, \dots, v_n$ i vertici di un grafo $G$ che non è completo, con $\kappa(G) = k$. Dimostra che $\kappa(G)$ è il minimo numero locale $\kappa(v_i, v_j)$ sulle coppie con $i \le k + 1$, $j > i$ e $v_iv_j$ non arco. Ricavane una versione di `Kappa` che non conosce $k$ in anticipo ed esegue `Local` meno volte.
:::

::: exercise exr:kcon-konig-menger {level=3}
Deduci il teorema di Kőnig (il @thm:konig) dalla prima parte del @thm:kcon-menger, e il teorema di Hall (il @thm:hall) dal teorema di Kőnig.
:::

::: exercise exr:kcon-goring-directed {level=4}
La dimostrazione di Göring [@goring2000] funziona per grafi non orientati. Spiega quale passo non funziona quando $G$ è un grafo orientato, $e$ è un arco e i cammini $A$-$B$ sono orientati. Poi dimostra la forma orientata della prima parte del @thm:kcon-menger dal @thm:kcon-menger-directed, dividendo ogni vertice in un arco.
:::
