---
title: Lacci e relazioni
source: content/G17-geometric-group-theory/01-cayley-graphs/04-wmet-loops.md
source_hash: "57fcd6ff"
translator: agent
reviewed_by: ""
---

Le relazioni di un gruppo sono i lacci del suo grafo di Cayley. Una presentazione sceglie alcuni di questi lacci e afferma che danno tutti gli altri. Incolliamo un disco lungo ogni laccio scelto e mostriamo che il risultato non ha buchi.

## Parole che si chiudono

Sia $\langle S \mid R \rangle$ una presentazione di $G$ (@def:pres-presentation), quindi $R$ è un insieme di parole ridotte in $F(S)$ e $G \cong F(S)/\langle\langle R \rangle\rangle$. Escludiamo la parola vuota da $R$. D'ora in poi $S$ è un insieme di lettere con un'applicazione in $G$. Due lettere possono rappresentare lo stesso elemento e una lettera può rappresentare $1$.

Il cammino da $g$ che legge una parola $w$ termina in $gw$. Si chiude esattamente quando $w = 1$ in $G$, cioè se $w \in \langle\langle R \rangle\rangle$. Questo non dipende da $g$. Quindi ogni relatore $r \in R$ dà un laccio in ogni vertice $g$.

Chiamiamo lo spazio del @thm:svk-every-group il *complesso di presentazione* $K$. Ha un vertice $x_0$, una circonferenza per ogni lettera $s \in S$ e un disco per ogni $r \in R$, incollato lungo il laccio $\varphi_r$ che legge $r$. Il suo gruppo fondamentale è $F(S)/\langle\langle R \rangle\rangle \cong G$.

::: definition def:wmet-cayley-complex (Complesso di Cayley)
Il **complesso di Cayley** $X$ della presentazione $\langle S \mid R \rangle$ si costruisce dal grafo di Cayley di $G$ e $S$ incollando un disco $D_{g,r}$ per ogni coppia $(g, r)$ con $g \in G$ e $r \in R$. La circonferenza di bordo di $D_{g,r}$ è divisa in $\ell(r)$ archi uguali e percorre il cammino da $g$ che legge $r$, un arco per ogni lettera.
:::

::: example ex:wmet-plane-complex (Il piano come complesso di Cayley)
Il gruppo $\mathbb{Z}^2$ ha la presentazione $\langle x, y \mid [x, y] \rangle$ (@prop:pres-z2). Il suo grafo di Cayley è la griglia quadrata nel piano. Il cammino da $g$ che legge $xyx^{-1}y^{-1}$ percorre il quadrato con vertice in basso a sinistra $g$. Quindi $D_{g,r}$ riempie questo quadrato e il complesso di Cayley è il piano (@fig:wmet-complex). Il complesso di presentazione è il toro e il piano è il suo rivestimento universale.
:::

::: figure fig:wmet-complex {fig=g17-wmet-complex width=0.9}
(a) Il complesso di presentazione di $\langle x, y \mid xyx^{-1}y^{-1} \rangle$: un vertice, due circonferenze e un disco, disegnato come un quadrato i cui lati opposti sono incollati. (b) Una parte del complesso di Cayley, con lati da $g$ a $gx$, a destra, e da $g$ a $gy$, in alto. Il laccio in $g$ che legge $xyx^{-1}y^{-1}$ è il bordo del disco ombreggiato $D_{g,r}$. Ogni vertice è l'angolo $g$ di esattamente un quadrato.
:::

C'è un disco per ogni *coppia* $(g, r)$ e coppie diverse possono avere la stessa circonferenza di bordo, con punti di partenza diversi. Questo accade se $r$ è una potenza propria.

::: example ex:wmet-cyclic-complex (Gruppi ciclici finiti)
Prendi $\mathbb{Z}/2 = \langle a \mid a^2 \rangle$. Il grafo di Cayley ha i vertici $1$ e $a$ e i due lati $e_{1,a}$ e $e_{a,a}$, che formano una circonferenza. I due dischi $D_{1,a^2}$ e $D_{a,a^2}$ riempiscono tutti e due questa circonferenza, quindi $X$ è una sfera. Il complesso di presentazione è il piano proiettivo e $X$ è il suo rivestimento doppio. Per $\mathbb{Z}/3 = \langle a \mid a^3 \rangle$ tre dischi riempiono un triangolo. Se ce ne fosse solo uno, $\mathbb{Z}/3$ fisserebbe il suo centro.
:::

## Il rivestimento universale

::: theorem thm:wmet-cayley-complex (Il complesso di Cayley è il rivestimento universale)
Sia $K$ il complesso di presentazione e $X$ il complesso di Cayley di una presentazione $\langle S \mid R \rangle$ di $G$.

1. $X$ è semplicemente connesso.
2. Sia $p \colon X \to K$ l'applicazione che manda ogni lato $e_{g,s}$ sulla circonferenza $s$ e ogni disco $D_{g,r}$ sul disco $r$ con l'identità. Allora $p$ è un rivestimento. Quindi $X$ è il rivestimento universale di $K$.
3. $G$ agisce su $X$ con $k \cdot e_{g,s} = e_{kg,s}$ e $k \cdot D_{g,r} = D_{kg,r}$. È un'azione di rivestimento e le sue orbite sono le fibre di $p$.
:::

::: proof
L'applicazione $p$ rispetta l'incollaggio, poiché il bordo di $D_{g,r}$ legge $r$. Quindi è continua. Mostriamo che è un rivestimento. I punti interni al disco $r$ sono uniformemente rivestiti dai dischi aperti $D_{g,r}$. Per gli altri punti sia $W$ la palla aperta di raggio $\frac12$ attorno a $x_0$ nel grafo di $K$, oppure uno dei lati aperti. Sia $U \subseteq K$ l'insieme aperto formato da $W$ e da tutti i punti $\rho e^{i\theta}$ con $\rho > \frac12$ nei dischi il cui punto di bordo $e^{i\theta}$ va in $W$.

Se $W$ è la palla attorno a $x_0$, allora la sua controimmagine nel grafo di $X$ è unione disgiunta delle palle aperte $W_h$ di raggio $\frac12$ attorno ai vertici $h$. Ogni $W_h$ contiene la prima metà di $e_{h,s}$ e la seconda metà di $e_{hs^{-1},s}$ per ogni $s$, quindi $p$ lo manda biiettivamente su $W$. Sia $r = r_ir_i'$, dove $r_i$ consiste nelle prime $i$ lettere di $r$. L'angolo di $D_{g,r}$ dopo $i$ lettere è in $gr_i$. Quindi per ogni $r$ e ogni $i < \ell(r)$ esattamente uno dei dischi $D_{g,r}$ ha il suo angolo numero $i$ in $h$, cioè quello con $g = hr_i^{-1}$. Sia $U_h$ l'unione di $W_h$ con i pezzi di disco in questi angoli. Allora $p^{-1}(U)$ è l'unione disgiunta degli $U_h$ e $p$ manda ogni $U_h$ biiettivamente su $U$. Un insieme in $U_h$ o in $U$ è aperto esattamente quando le sue controimmagini nei lati e nei dischi sono aperte, quindi queste biiezioni sono omeomorfismi. Se $W$ è un lato aperto, lo stesso ragionamento funziona con un insieme per ogni lato $e_{h,s}$.

Per la parte 1 sia $\gamma$ un laccio in $X$ nel vertice $1$. Per il @thm:svk-attach-cell, considerando tutti i dischi insieme, il $\pi_1$ del grafo va su tutto $\pi_1(X, 1)$. Quindi possiamo supporre che $\gamma$ sia un cammino di lati (@thm:svk-graph-free). Si chiude, quindi la parola $w$ che legge è $1$ in $G$. Allora $w \in \langle\langle R \rangle\rangle$ e il laccio $p \circ \gamma$, che legge $w$ in $K$, è nullomotopo. Poiché $p$ è un rivestimento, $p_*$ è iniettiva (@prop:covr-injective), quindi $\gamma$ è nullomotopo in $X$.

Nella parte 3 l'elemento $k$ manda $U_h$ in $U_{kh}$ e permuta gli altri fogli nello stesso modo. Per $k \ne 1$ nessun foglio va in se stesso, quindi questa è un'azione di rivestimento (@def:covr-action). L'orbita di $e_{g,s}$ consiste in tutti i lati con etichetta $s$, e lo stesso vale per vertici e dischi, quindi le orbite sono le fibre di $p$.
:::

Senza relatori, $X$ è il grafo di Cayley di un gruppo libero e il teorema afferma che questo grafo è un albero. In generale afferma che i dischi dei relatori riempiono *ogni* laccio nel grafo di Cayley. La @sec:wmet-dehn conta quanti dischi servono.

## Gruppi finitamente presentati

::: definition def:wmet-finitely-presented (Gruppo finitamente presentato)
Un gruppo è un **gruppo finitamente presentato** se ha una presentazione $\langle S \mid R \rangle$ in cui $S$ e $R$ sono finiti.
:::

I gruppi finiti, i gruppi liberi di rango finito e $\mathbb{Z}^2$ sono finitamente presentati. La prossima proposizione mostra che nessun insieme finito di generatori è una scelta sbagliata.

::: proposition prop:wmet-fp-generators (Un numero finito di relatori basta)
Sia $G$ finitamente presentato e sia $\langle T \mid Q' \rangle$ una presentazione di $G$ in cui $T$ è finito. Allora esiste un sottoinsieme finito $Q'' \subseteq Q'$ con $G = \langle T \mid Q'' \rangle$. In particolare ogni insieme finito di generatori di $G$ fa parte di una presentazione finita.
:::

::: proof
Sia $\langle S \mid R \rangle$ una presentazione finita di $G$. Per ogni lettera $s \in S$ scegli una parola $\alpha(s) \in F(T)$ che rappresenta lo stesso elemento di $G$. Per ogni $t \in T$ scegli nello stesso modo una parola $\beta(t) \in F(S)$. Queste scelte si estendono a omomorfismi $\alpha \colon F(S) \to F(T)$ e $\beta \colon F(T) \to F(S)$ (@thm:pres-universal) e tutti e due mantengono l'elemento designato di $G$. Sia
$$ Q = \{ \alpha(r) : r \in R \} \cup \{ t^{-1}\alpha(\beta(t)) : t \in T \} , $$ {#eq:wmet-new-relators}
e sia $N$ la chiusura normale di $Q$ in $F(T)$. Sia $M$ il nucleo di $F(T) \to G$. Ogni elemento di $Q$ rappresenta $1$, quindi $N \subseteq M$.

Per l'altra inclusione sia $w \in M$. Modulo $N$ ogni lettera $t$ è uguale ad $\alpha(\beta(t))$, quindi $w$ è uguale ad $\alpha(\beta(w))$. La parola $\beta(w)$ rappresenta $1$ in $G$, quindi è un prodotto di coniugati di elementi $r^{\pm 1}$ con $r \in R$. Allora $\alpha(\beta(w))$ è un prodotto di coniugati di elementi $\alpha(r)^{\pm 1}$, che stanno in $N$. Quindi $w \in N$ e $M = N$.

La chiusura normale di $Q'$ è anch'essa $M$. Quindi ognuno degli elementi, in numero finito, $q \in Q$ è un prodotto di un numero finito di coniugati di elementi di $Q'$ e dei loro inversi. Sia $Q''$ l'insieme finito degli elementi di $Q'$ che compaiono in questi prodotti. Allora $Q$ sta nella chiusura normale di $Q''$ e questa chiusura normale sta in $M$. Quindi è $M$. Per l'ultima frase prendi $Q' = M \setminus \{ 1 \}$.
:::

Un gruppo finitamente generato può non essere finitamente presentato. La @sec:wmet-gallery introduce il gruppo del lampionaio, che ha due generatori, e il Capitolo 6 dimostra che non ha una presentazione finita.

::: check chk:wmet-loops
1. Quanti dischi del complesso di Cayley di $\langle x, y \mid [x, y] \rangle$ contengono un dato lato nel loro bordo?
2. La presentazione $\langle a \mid a^5 \rangle$ ha un complesso di Cayley con quanti vertici, lati e dischi?
3. Dove termina il cammino da $g$ che legge le prime $i$ lettere $r_i$ di un relatore $r$, e dove porta da lì il resto di $r$?
4. Usa i relatori dell'@eq:wmet-new-relators per passare da $\mathbb{Z} = \langle a \mid \varnothing \rangle$ ai generatori $T = \{ u, v \}$ con $u = a^2$, $v = a^3$, $a = u^{-1}v$.
:::
