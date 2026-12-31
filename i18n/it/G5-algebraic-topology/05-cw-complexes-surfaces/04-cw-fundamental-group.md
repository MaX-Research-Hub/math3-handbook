---
title: Il gruppo fondamentale di un complesso CW
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/04-cw-fundamental-group.md
source_hash: "17d47b16"
translator: agent
reviewed_by: ""
---

Il Capitolo 3 ha trovato il gruppo di un grafo (@thm:svk-graph-free), l'effetto dell'attaccamento di dischi (@thm:svk-attach-cell) e il fatto che le celle di dimensione $3$ o superiore non cambiano niente (@prop:svk-higher-cells). Per un complesso CW questi tre risultati si combinano. Il gruppo dipende solo dal $2$-scheletro, e le celle danno una presentazione: un generatore per ogni lato fuori da un albero massimale, e una relazione per ogni $2$-cella.

## Complessi connessi

::: lemma lem:cw-connected (Complessi connessi) {lean="none: this library has not stated it yet"}
Per un complesso CW non vuoto $X$, le condizioni seguenti sono equivalenti.

1. $X$ è connesso.
2. $X$ è connesso per archi.
3. Lo $1$-scheletro $X^1$ è un grafo connesso.
:::

::: proof
Uno spazio connesso per archi è connesso, quindi 2 implica 1.

Supponi 3. Mostriamo che ogni punto $x$ di $X$ è unito per un cammino a una $0$-cella, per induzione sulla dimensione $n$ della cella aperta che contiene $x$. Per $n = 0$ non c'è niente da dimostrare. Per $n \ge 1$, scrivi $x = \Phi_\alpha(y)$. Un segmento in $D^n$ unisce $y$ a un punto $z$ di $S^{n-1}$, quindi $\Phi_\alpha$ lo manda in un cammino da $x$ a $\varphi_\alpha(z)$. Il punto $\varphi_\alpha(z)$ appartiene a una cella di dimensione inferiore. Poiché $X^1$ è connesso, due $0$-celle sono unite da un cammino in $X^1$. Quindi 3 implica 2.

Supponi 1. Il grafo $X^1$ è unione disgiunta delle sue componenti, che sono sottografi aperti e chiusi (@sec:svk-graphs). Per ogni componente $c$ costruiamo insiemi aperti e chiusi $X^n_c \subseteq X^n$, disgiunti per $c$ diversi, con unione $X^n$ e con $X^n_c \cap X^{n-1} = X^{n-1}_c$. Sia $X^1_c = c$. Per $n \ge 2$, la sfera $S^{n-1}$ è connessa, quindi l'immagine di ogni applicazione di attaccamento $\varphi_\alpha$ sta in uno degli insiemi aperti e chiusi $X^{n-1}_c$. Sia $X^n_c$ l'insieme $X^{n-1}_c$ insieme alle $n$-celle aperte attaccate in esso. La sua controimmagine in $X^{n-1}$ è $X^{n-1}_c$, e la sua controimmagine in ogni palla $D^n_\alpha$ è la palla intera o vuota. Quindi per la parte 3 del @lem:cw-attach, $X^n_c$ è chiuso, e lo è anche il suo complementare, l'unione degli altri insiemi $X^n_{c'}$. Sia $X_c$ l'unione degli insiemi $X^n_c$. Per la condizione 3 della @def:cw-complex, $X_c$ e il suo complementare sono chiusi in $X$. Poiché $X$ è connesso, c'è una sola componente $c$, e questo dà 3.
:::

## Il 2-scheletro

::: theorem thm:cw-two-skeleton (Il gruppo vive sul 2-scheletro) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Sia $X$ un complesso CW connesso e sia $x_0$ una $0$-cella. L'inclusione $X^2 \to X$ induce un isomorfismo $\pi_1(X^2, x_0) \to \pi_1(X, x_0)$.
:::

::: proof
Per $n \ge 2$, lo scheletro $X^n$ è un complesso CW con lo stesso $1$-scheletro di $X$, quindi è connesso per archi per il @lem:cw-connected. Per $n \ge 3$, lo spazio $X^n$ si ottiene da $X^{n-1}$ attaccando celle di dimensione $n$. Per la @prop:svk-higher-cells per una famiglia di celle, l'inclusione induce un isomorfismo $\pi_1(X^{n-1}, x_0) \to \pi_1(X^n, x_0)$. Per induzione, l'inclusione $X^2 \to X^n$ induce un isomorfismo per ogni $n \ge 2$.

Ogni $X^n$ è un sottospazio di $X$ per la parte 1 del @lem:cw-topology. Quindi un'applicazione in $X$ la cui immagine sta in $X^n$ è un'applicazione continua in $X^n$. Sia $\gamma$ un laccio in $X$ in $x_0$. La sua immagine è compatta, quindi sta in qualche $X^n$ per il @thm:cw-compact-finite. La sua classe in $\pi_1(X^n)$ proviene da $\pi_1(X^2)$, quindi l'applicazione del teorema è suriettiva. Sia $\gamma$ un laccio in $X^2$ e sia $H \colon I \times I \to X$ un'omotopia con gli estremi fissi da $\gamma$ al laccio costante. L'immagine di $H$ è compatta, quindi sta in qualche $X^n$. Allora $[\gamma] = 1$ in $\pi_1(X^n)$, e quindi $[\gamma] = 1$ in $\pi_1(X^2)$. Quindi l'applicazione è iniettiva.
:::

La compattezza dei lacci e delle omotopie è il punto principale. Per un complesso di dimensione finita $N$, l'induzione termina a $X^N = X$, e l'argomento con gli insiemi compatti non è necessario.

## Una presentazione dalle celle

Sia $X$ un complesso CW connesso e sia $T$ un albero massimale del grafo $X^1$ (@lem:svk-maximal-tree). Fissa una $0$-cella $x_0$. Per un vertice $v$, sia $p_v$ un cammino in $T$ da $x_0$ a $v$. Per un lato $e$ da $v$ a $w$, il laccio $\gamma_e = p_v \cdot e \cdot \bar{p}_w$ è il laccio del @thm:svk-graph-free. Per una $2$-cella $\beta$, scegli un cammino $h_\beta$ in $X^1$ da $x_0$ a $\varphi_\beta(1)$. La classe di $h_\beta \cdot \varphi_\beta \cdot \bar{h}_\beta$ in $\pi_1(X^1, x_0)$ è una parola $r_\beta$ nelle classi $[\gamma_e]$, per i lati $e$ esterni a $T$.

::: proposition prop:cw-presentation (Una presentazione dalle celle) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Con questa notazione, $\pi_1(X, x_0)$ ha la presentazione con un generatore per ogni lato $e$ esterno a $T$ e una relazione $r_\beta$ per ogni $2$-cella $\beta$.
:::

::: proof
Per il @thm:cw-two-skeleton possiamo sostituire $X$ con $X^2$. Il gruppo $\pi_1(X^1, x_0)$ è libero sulle classi $[\gamma_e]$ (@thm:svk-graph-free). Lo spazio $X^2$ si ottiene da $X^1$ attaccando le $2$-celle. Per il @thm:svk-attach-cell per molti dischi, $\pi_1(X^2, x_0)$ è il quoziente di questo gruppo libero rispetto alla chiusura normale delle parole $r_\beta$.
:::

Le parole $r_\beta$ si possono leggere quando l'applicazione di attaccamento percorre lati. Supponi che $\varphi_\beta$ percorra una volta i lati $e_1^{\epsilon_1}, \ldots, e_k^{\epsilon_k}$ in questo ordine, dove $\epsilon_i = \pm 1$ dà la direzione. Siano $v_0, v_1, \ldots, v_k = v_0$ i vertici che attraversa, con $v_0 = \varphi_\beta(1)$, e scegli $h_\beta = p_{v_0}$. Allora il laccio è omotopo al prodotto dei lacci $p_{v_{i-1}} \cdot e_i^{\epsilon_i} \cdot \bar{p}_{v_i}$, poiché ogni $\bar{p}_{v_i} \cdot p_{v_i}$ al centro si cancella. Per un lato $e_i$ in $T$ il fattore è un laccio nell'albero, che è contraibile, quindi il fattore è $1$. Per un lato esterno a $T$ il fattore è $[\gamma_{e_i}]^{\epsilon_i}$. Quindi la relazione $r_\beta$ è la parola dei lati lungo il bordo di $\beta$, con i lati di $T$ cancellati.

::: example ex:cw-presentations (Spazi proiettivi)
Per $n \ge 2$, lo spazio $\mathbb{R}P^n$ ha una cella in ogni dimensione (@prop:cw-projective). Il suo $1$-scheletro è una circonferenza, con un vertice e un lato $a$, e l'albero è il vertice. La $2$-cella è attaccata lungo $a a$. Quindi $\pi_1(\mathbb{R}P^n) \cong \langle a \mid a^2 \rangle \cong \mathbb{Z}/2$, come nell'@ex:svk-cyclic. Lo stesso vale per $\mathbb{R}P^\infty$. Lo $1$-scheletro di $\mathbb{C}P^n$ è un punto, quindi $\mathbb{C}P^n$ è semplicemente connesso. Un complesso CW connesso finito ha una presentazione finita del suo gruppo. Per il @thm:svk-every-group ogni gruppo è il gruppo di un complesso CW di dimensione al più $2$.
:::

La presentazione dipende dalla struttura, ma il gruppo no. Il toro mostra questo con la struttura più fine della @fig:cw-skeleta.

::: example ex:cw-torus-presentation (Il toro da quattro quadrati)
Indica i vertici della @fig:cw-skeleta con $v_{ij}$ per $i, j \in \{ 0, 1 \}$, leggendo modulo $2$. Sia $h_{ij}$ il lato da $v_{ij}$ a $v_{i+1, j}$ e sia $u_{ij}$ il lato da $v_{ij}$ a $v_{i, j+1}$. Il quadrato $s_{ij}$ con angolo in basso a sinistra $v_{ij}$ è attaccato lungo $h_{ij} u_{i+1, j} h_{i, j+1}^{-1} u_{ij}^{-1}$. Considera l'albero $T$ con i lati $h_{00}$, $u_{00}$ e $u_{10}$. I cinque generatori sono $h_{10}$, $h_{01}$, $h_{11}$, $u_{01}$ e $u_{11}$. Elimina i lati di $T$ dalle quattro parole:
$$ s_{00} \colon h_{01}^{-1} , \qquad s_{10} \colon h_{10} h_{11}^{-1} , \qquad s_{01} \colon h_{01} u_{11} u_{01}^{-1} , \qquad s_{11} \colon h_{11} u_{01} h_{10}^{-1} u_{11}^{-1} . $$
Le prime tre relazioni danno $h_{01} = 1$, $h_{11} = h_{10}$ e $u_{11} = u_{01}$. Ponendo $a = h_{10}$ e $b = u_{01}$, l'ultima relazione diventa $a b a^{-1} b^{-1}$. Quindi il gruppo è $\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$, come nella @prop:svk-surfaces.
:::

## Grafi come bouquet

Un complesso CW di dimensione al più $1$ è un grafo. La proprietà di estensione dell'omotopia del @thm:cw-hep ora copre anche i grafi infiniti. La proposizione seguente usa anche l'@exr:svk-tree-contractible risolto nel Capitolo 3: ogni albero è contraibile.

::: proposition prop:cw-graph-bouquet (Un grafo è un bouquet a meno di omotopia) {lean="none: Mathlib has no bouquet of circles"}
Sia $X$ un complesso CW connesso di dimensione al più $1$ e sia $T$ un albero massimale. Allora $X$ ha il tipo omotopico del bouquet indicizzato dai lati esterni a $T$ (@def:svk-bouquet).
:::

::: proof
L'albero $T$ è un sottografo, quindi è un sottocomplesso. È contraibile per l'@exr:svk-tree-contractible, e per il @lem:htpy-tree quando è finito. Per la @prop:cw-quotient-contractible, l'applicazione quoziente $X \to X/T$ è un'equivalenza omotopica. L'albero contiene tutti i vertici, quindi $X/T$ ha un vertice, e ogni lato esterno a $T$ diventa una circonferenza per quel vertice (@prop:spq-circle).
:::

Questa è l'osservazione dopo la @def:svk-bouquet, ora con una dimostrazione della proprietà di estensione dell'omotopia per tutti i lati insieme. Per un grafo finito con $V$ vertici e $E$ lati, il bouquet ha $E - V + 1$ circonferenze, come nel @cor:svk-graph-rank. Il grafo di Cayley di $F_2$ è un albero, quindi è contraibile, e il bouquet è un punto.

::: check chk:cw-fundamental-group
1. Un complesso CW $X$ ha una $0$-cella, tre $1$-celle $a$, $b$, $c$ e due $2$-celle attaccate lungo $a b c$ e $a c b$. Scrivi una presentazione di $\pi_1(X)$. Il gruppo è abeliano?
2. Perché $S^n$ è semplicemente connesso per $n \ge 2$, per il @thm:cw-two-skeleton e la struttura dell'@ex:cw-sphere-one-cell?
3. Nell'@ex:cw-torus-presentation, prendi l'albero con i lati $h_{00}$, $h_{01}$ e $u_{00}$. Quali lati sono ora i generatori?
:::
