---
title: Il grafo di Cayley come spazio metrico
source: content/G17-geometric-group-theory/01-cayley-graphs/03-wmet-graph.md
source_hash: "28951121"
translator: agent
reviewed_by: ""
---

La metrica delle parole conosce solo numeri interi. Nel piano ci si può fermare anche in ogni punto di un cammino minimo. Nel grafo di Cayley i lati colmano i vuoti tra gli elementi.

## Lati di lunghezza uno

In A3 il grafo di Cayley di $G$ e $S$ ha una freccia da $g$ a $gs$, etichettata $s$, per ogni $g \in G$ e ogni $s \in S$ (@def:cos-cayley-graph). Ora ne facciamo uno spazio. Prendi un punto per ogni $g \in G$ e una copia $e_{g,s}$ di $[0, 1]$ per ogni coppia $(g, s)$, e incolla l'inizio di $e_{g,s}$ a $g$ e la sua fine a $gs$. Questo è un grafo nel senso della @def:svk-graph, e scriviamo $\mathrm{Cay}(G, S)$ per esso.

Se $s$ ha ordine $2$, allora $e_{g,s}$ va da $g$ a $gs$, e $e_{gs,s}$ torna indietro, quindi ci sono due lati tra $g$ e $gs$. In un disegno una coppia così diventa un solo segmento, poiché le distanze non vedono la differenza. Nella @sec:wmet-loops incolliamo dischi ai lati, e lì teniamo tutti e due.

Percorrere $e_{g,s}$ moltiplica per $s$ a destra, e percorrerlo all'indietro moltiplica per $s^{-1}$. Quindi una parola $w = x_1 \cdots x_k$ e un vertice $g$ danno un cammino di lati da $g$ attraverso $gx_1$, $gx_1x_2$ e così via fino a $gw$. Diciamo che questo cammino *legge* $w$. Poiché $S$ genera $G$, il grafo è connesso (@prop:cos-cayley-connected).

Diamo a ogni lato la lunghezza $1$. La distanza $d(p, q)$ di due punti di $\mathrm{Cay}(G, S)$ è la minima lunghezza di un cammino da $p$ a $q$ formato da un numero finito di lati e di pezzi di lati. Il minimo esiste. Il cammino o resta in un solo lato, oppure lascia il lato di $p$ attraverso uno dei suoi estremi, segue un cammino di lati ed entra nel lato di $q$ attraverso un estremo. Questa distanza è una metrica: i cammini si possono invertire e incollare.

::: definition def:wmet-geodesic-space (Spazio geodetico)
Sia $(X, d)$ uno spazio metrico. Una *geodetica* da $p$ a $q$ in $X$ è un'applicazione $c \colon [0, L] \to X$ con $c(0) = p$, $c(L) = q$ e $d(c(s), c(t)) = |s - t|$ per ogni $s, t \in [0, L]$. Lo spazio $X$ è uno **spazio metrico geodetico** se ogni coppia di suoi punti è unita da una geodetica.
:::

Quindi $L = d(p, q)$, e una geodetica è un cammino minimo. In geometria riemanniana una geodetica deve essere un cammino minimo solo tra punti vicini.

::: proposition prop:wmet-cayley-geodesic (Il grafo di Cayley è geodetico)
Sia $S$ un insieme di generatori di $G$.

1. $\mathrm{Cay}(G, S)$ è uno spazio metrico geodetico, e sui suoi vertici la distanza è la metrica delle parole $d_S$.
2. Ogni $k \in G$ agisce con l'isometria che manda $g$ in $kg$ e $e_{g,s}$ in $e_{kg,s}$. Solo $k = 1$ ha un punto fisso.
:::

::: proof
Un cammino di minima lunghezza da $g$ a $h$ non ha punti di inversione all'interno di un lato, quindi è un cammino di lati. Legge una parola $w$ con $gw = h$, cioè una parola che rappresenta $g^{-1}h$. Quindi la sua minima lunghezza è $|g^{-1}h|_S$. Ora percorri un cammino di minima lunghezza da $p$ a $q$ con velocità $1$. Ogni suo pezzo è un cammino minimo tra i suoi estremi, poiché un pezzo più corto darebbe un cammino più corto. Quindi il cammino è una geodetica.

L'applicazione della parte 2 rispetta l'incollaggio, poiché l'estremo di $e_{kg,s}$ è $kgs$. Conserva le lunghezze dei cammini e ha un'inversa, quindi è un'isometria. Per $k \ne 1$ sposta ogni vertice $g$ in $kg \ne g$ e ogni lato $e_{g,s}$ in un altro lato $e_{kg,s}$.
:::

Tra due punti possono esserci molte geodetiche. Prendi $\mathbb{Z}^2$ con i generatori $(1,0)$ e $(0,1)$, e $p, q \ge 0$. Una geodetica da $(0,0)$ a $(p, q)$ è una parola con $p$ lettere di un tipo e $q$ dell'altro. Quindi ce ne sono $\binom{p+q}{p}$.

## Quali grafi sono grafi di Cayley?

Dimentica le etichette, le direzioni e i lacci, e unisci due vertici con al più un segmento. Chiamiamo il risultato il *grafo di Cayley semplice* di $G$ e $S$. Per $1 \notin S$ due vertici $g, h$ sono vicini esattamente quando $g^{-1}h$ oppure $h^{-1}g$ sta in $S$. Il prossimo teorema riconosce questi grafi per la loro simmetria. Un gruppo agisce liberamente e transitivamente su un insieme $V$ se per ogni $u, v \in V$ esiste esattamente un $g$ nel gruppo con $gu = v$.

::: theorem thm:wmet-sabidussi (Teorema di Sabidussi)
Sia $G$ un gruppo, e sia $\Gamma$ un grafo connesso senza lacci né lati multipli, in cui ogni vertice ha un numero finito di vicini. Queste due affermazioni sono equivalenti.

1. $\Gamma$ è isomorfo al grafo di Cayley semplice di $G$ e di un insieme finito $S$ di generatori con $1 \notin S$.
2. $G$ agisce su $\Gamma$ con automorfismi, e l'azione sull'insieme $V$ dei vertici è libera e transitiva.
:::

::: proof
Supponi 1. Il gruppo $G$ agisce sul grafo di Cayley semplice con $k \cdot g = kg$. Questo conserva la vicinanza, poiché $(kg)^{-1}(kh) = g^{-1}h$. Per due vertici $u, v$ l'unico $k$ con $ku = v$ è $vu^{-1}$.

Supponi 2. Scegli un vertice $v_0$ e sia $S$ l'insieme degli $s \in G$ per cui $sv_0$ è un vicino di $v_0$. Elementi $s$ distinti danno vicini distinti, quindi $S$ è finito e $1 \notin S$, poiché non ci sono lacci. L'applicazione $\varphi \colon G \to V$, $\varphi(g) = gv_0$, è una biiezione. I vertici $gv_0$ e $hv_0$ sono vicini esattamente quando lo sono $v_0$ e $g^{-1}hv_0$, cioè quando $g^{-1}h \in S$. Se $s \in S$, allora $s^{-1}$ porta i vicini $v_0, sv_0$ in $s^{-1}v_0, v_0$, quindi $s^{-1} \in S$. Quindi $\varphi$ è un isomorfismo dal grafo di Cayley semplice di $G$ e $S$ a $\Gamma$, una volta che sappiamo che $S$ genera $G$. Sia $g \in G$. Poiché $\Gamma$ è connesso, esistono vertici $v_0 = g_0v_0, g_1v_0, \dots, g_kv_0 = gv_0$, ognuno vicino del precedente, con $g_0 = 1$ e $g_k = g$. Allora $s_i = g_{i-1}^{-1}g_i \in S$, e $g = s_1 s_2 \cdots s_k$.
:::

Il teorema è dovuto a Sabidussi [@sabidussi1958]. L'azione nella parte 2 può non essere libera sui lati. Se $s \in S$ ha ordine $2$, allora $gsg^{-1}$ scambia i vertici $g$ e $gs$, quindi fissa il punto medio del segmento tra essi.

::: example ex:wmet-hexagon (Un grafo e due gruppi)
Un esagono è il grafo di Cayley semplice di $\mathbb{Z}/6$ con $S = \{1\}$: il gruppo agisce con rotazioni. È anche il grafo di Cayley semplice di $S_3$ con $S = \{ (1\ 2), (2\ 3) \}$. Il prodotto $(1\ 2)(2\ 3)$ ha ordine $3$, quindi il cammino che usa i due generatori a turno visita tutti e sei gli elementi e poi si chiude. Qui i generatori agiscono come riflessioni, i cui assi passano per i punti medi di due lati vicini. Quindi il grafo non determina il gruppo.
:::

::: check chk:wmet-graph
1. In quale caso $\mathrm{Cay}(G, S)$ ha due lati tra $1$ e $s$?
2. Qual è la distanza in $\mathrm{Cay}(\mathbb{Z}, \{1\})$ dal punto medio del lato $e_{0,1}$ al vertice $4$?
3. Quante geodetiche vanno da $(0, 0)$ a $(2, 2)$ in $\mathbb{Z}^2$ con i generatori $(1, 0)$ e $(0, 1)$?
4. Il gruppo $\mathbb{Z}/6$ agisce liberamente e transitivamente sui sei vertici di un prisma triangolare. Quale insieme $S$ dà il prisma?
:::
