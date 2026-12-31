---
title: Il teorema
source: content/G5-algebraic-topology/03-van-kampen/03-svk-theorem.md
source_hash: "fd66965e"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra il teorema che calcola il gruppo di un'unione a partire dai gruppi dei pezzi, e lo applica ai wedge. La figura a otto è il primo caso di prova, e la @fig:svk-cover mostra i due insiemi aperti che usiamo.

::: figure fig:svk-cover {fig=g5-svk-cover width=0.9}
La figura a otto come unione di due insiemi aperti. (a) L'insieme $U$ è la circonferenza di sinistra con un arco aperto della circonferenza di destra; si retrae per deformazione sulla circonferenza di sinistra. (b) L'insieme $V$ è la circonferenza di destra con un arco aperto della circonferenza di sinistra. (c) L'intersezione $U \cap V$ è una croce di quattro archi aperti in $x_0$, che è contraibile.
:::

## L'enunciato

Sia $X$ l'unione degli insiemi aperti $U_\alpha$, $\alpha \in A$, ognuno dei quali contiene il punto base $x_0$. Scrivi $\pi_1(U)$ per $\pi_1(U, x_0)$. L'inclusione $U_\alpha \to X$ induce un omomorfismo $j_\alpha \colon \pi_1(U_\alpha) \to \pi_1(X)$ (@def:fgrp-induced), e l'inclusione $U_\alpha \cap U_\beta \to U_\alpha$ induce $i_{\alpha\beta} \colon \pi_1(U_\alpha \cap U_\beta) \to \pi_1(U_\alpha)$. Per il @thm:svk-free-product-universal gli $j_\alpha$ danno un omomorfismo
$$ \Phi \colon \mathop{\ast}_{\alpha} \pi_1(U_\alpha) \to \pi_1(X) . $$
Per $\omega \in \pi_1(U_\alpha \cap U_\beta)$, il laccio che rappresenta $\omega$ dà la stessa classe in $X$ sia che tu lo consideri in $U_\alpha$ sia in $U_\beta$. Quindi $j_\alpha i_{\alpha\beta} = j_\beta i_{\beta\alpha}$, e $\Phi$ annulla ogni elemento $i_{\alpha\beta}(\omega)\, i_{\beta\alpha}(\omega)^{-1}$.

::: theorem thm:svk-van-kampen (Seifert e van Kampen) {lean="none: Mathlib has no theorem of Seifert and van Kampen"}
Sia $X$ l'unione degli insiemi aperti $U_\alpha$ che sono connessi per archi e contengono $x_0$.

1. Se ogni intersezione $U_\alpha \cap U_\beta$ è connessa per archi, allora $\Phi$ è suriettivo.
2. Se inoltre ogni intersezione $U_\alpha \cap U_\beta \cap U_\gamma$ è connessa per archi, allora il nucleo di $\Phi$ è la chiusura normale $N$ degli elementi $i_{\alpha\beta}(\omega)\, i_{\beta\alpha}(\omega)^{-1}$ per tutti $\alpha$, $\beta$ e $\omega \in \pi_1(U_\alpha \cap U_\beta)$. Quindi $\Phi$ induce un isomorfismo $\bigl( \mathop{\ast}_{\alpha} \pi_1(U_\alpha) \bigr) / N \cong \pi_1(X)$.

In particolare, sia $X = U \cup V$ con $U$, $V$ aperti, e con $U$, $V$ e $U \cap V$ connessi per archi e contenenti $x_0$. Allora le inclusioni inducono un isomorfismo
$$ \pi_1(U) \ast_{\pi_1(U \cap V)} \pi_1(V) \cong \pi_1(X) . $$
:::

L'ultima frase è il caso di due insiemi: le intersezioni triple sono $U$, $V$ oppure $U \cap V$, e la chiusura normale è la $N$ della @def:svk-amalgam, per le applicazioni $i_{UV}$ e $i_{VU}$. Quindi il **teorema di Seifert-van Kampen** afferma due cose. Ogni elemento di $\pi_1(X)$ è un prodotto di classi di lacci nei pezzi. Le sole relazioni tra questi prodotti sono quelle ovvie, che provengono dai lacci nelle intersezioni.

## La suriettività, con il numero di Lebesgue

La parte 1 afferma che ogni laccio in $X$ è un prodotto di lacci nei pezzi. La dimostrazione taglia il laccio in pezzi corti, come nella @fig:svk-factorization.

::: figure fig:svk-factorization {fig=g5-svk-factorization width=0.9}
Un laccio $f$ in $x_0$ in $U \cup V$, tagliato nei punti $f(s_1)$, $f(s_2)$ e $f(s_3)$ in quattro pezzi, ognuno in $U$ o in $V$. I cammini tratteggiati $g_i$ vanno in $U \cap V$ da $x_0$ a $f(s_i)$. Ogni pezzo, con un cammino tratteggiato a ogni estremità, è un laccio in $x_0$ in un insieme.
:::

::: proof
Dimostriamo la parte 1. Sia $f$ un laccio in $x_0$ in $X$. Gli insiemi $f^{-1}(U_\alpha)$ formano un ricoprimento aperto dell'intervallo compatto $I$. Per il lemma del numero di Lebesgue (@thm:cpt-lebesgue-number) esiste una partizione $0 = s_0 < s_1 < \dots < s_m = 1$ tale che ogni $f([s_{i-1}, s_i])$ sta in un insieme, che chiamiamo $U_i$. Sia $f_i$ il cammino $f$ su $[s_{i-1}, s_i]$, riscalato al dominio $I$. Allora $f$ è una parametrizzazione di $f_1 \cdot f_2 \cdots f_m$, quindi i due lacci sono omotopi, come nella Sezione 2.2.

Il punto $f(s_i)$ appartiene a $U_i \cap U_{i+1}$, che è connesso per archi e contiene $x_0$. Quindi per $0 < i < m$ esiste un cammino $g_i$ in $U_i \cap U_{i+1}$ da $x_0$ a $f(s_i)$, come nella @fig:svk-factorization. Siano $g_0$ e $g_m$ il cammino costante in $x_0$. Inseriamo $\bar{g}_i \cdot g_i$, che è omotopo al cammino costante, in ogni punto $f(s_i)$:
$$ f \simeq (g_0 \cdot f_1 \cdot \bar{g}_1) \cdot (g_1 \cdot f_2 \cdot \bar{g}_2) \cdots (g_{m-1} \cdot f_m \cdot \bar{g}_m) . $$
L'$i$-esimo fattore $h_i = g_{i-1} \cdot f_i \cdot \bar{g}_i$ è un laccio in $x_0$ in $U_i$. Quindi $[f] = j_{U_1}[h_1] \cdots j_{U_m}[h_m]$ appartiene all'immagine di $\Phi$.
:::

## Il nucleo, con una griglia

La parte 2 afferma che ogni relazione tra lacci nei pezzi proviene dalle intersezioni. Una relazione è un'omotopia, quindi la dimostrazione taglia un'omotopia in pezzi piccoli, come la parte 1 ha tagliato un laccio. Una *fattorizzazione* di una classe $[f] \in \pi_1(X)$ è un prodotto formale $[h_1] \cdots [h_k]$, dove ogni $h_i$ è un laccio in $x_0$ in qualche $U_{\alpha_i}$, $[h_i] \in \pi_1(U_{\alpha_i})$ è la sua classe lì, e $h_1 \cdots h_k \simeq f$ in $X$. Quindi una fattorizzazione è una parola nel prodotto libero la cui immagine con $\Phi$ è $[f]$. Due fattorizzazioni si dicono *equivalenti* quando una si trasforma nell'altra con una successione finita di due mosse e delle loro inverse:

(a) sostituire due termini adiacenti $[h_i][h_{i+1}]$ con $[h_i \cdot h_{i+1}]$, quando tutti e due appartengono allo stesso $\pi_1(U_\alpha)$;

(b) considerare un termine $[h_i] \in \pi_1(U_\alpha)$ come elemento di $\pi_1(U_\beta)$, quando il laccio $h_i$ appartiene a $U_\alpha \cap U_\beta$.

La mossa (a) non cambia l'elemento del prodotto libero. La mossa (b) non cambia la sua immagine nel quoziente $Q = \bigl( \mathop{\ast}_{\alpha} \pi_1(U_\alpha) \bigr) / N$, poiché sostituisce $i_{\alpha\beta}(\omega)$ con $i_{\beta\alpha}(\omega)$, dove $\omega$ è la classe di $h_i$ in $\pi_1(U_\alpha \cap U_\beta)$. Quindi fattorizzazioni equivalenti hanno la stessa immagine in $Q$. Il cuore della dimostrazione è l'affermazione che due fattorizzazioni qualsiasi di una stessa classe sono equivalenti. La parte 2 ne segue. Se $\Phi(w) = 1$ per una parola $w$, allora $w$ e la parola vuota sono due fattorizzazioni della classe banale, quindi hanno la stessa immagine in $Q$. Cioè, $w \in N$. La dimostrazione dell'affermazione ha quattro passi.

1. Tagliamo l'omotopia in rettangoli piccoli con il numero di Lebesgue, ognuno mandato in un insieme $U_\alpha$. Spostiamo le righe in modo che ogni vertice appartenga al massimo a tre rettangoli (@fig:svk-homotopy-grid).
2. Colleghiamo $x_0$ all'immagine di ogni vertice con un cammino nell'intersezione degli insiemi dei rettangoli in quel vertice.
3. Camminiamo dal bordo inferiore del quadrato al bordo superiore, un rettangolo alla volta, e associamo una fattorizzazione a ogni cammino.
4. Verifichiamo che un passo attraverso un rettangolo cambia la fattorizzazione solo con le mosse, e che la prima e l'ultima fattorizzazione sono equivalenti alle due date.

::: figure fig:svk-homotopy-grid {fig=g5-svk-homotopy-grid width=0.85}
Il quadrato $I \times I$ di un'omotopia $F$, tagliato in rettangoli con le righe sfalsate come mattoni, in modo che ogni vertice appartenga al massimo a tre rettangoli. I primi nove rettangoli sono ombreggiati. Il cammino spesso $\gamma_9$ va dal bordo sinistro al bordo destro e li separa dal resto. Spingendo $\gamma_9$ attraverso il rettangolo $R_{10}$ ottieni $\gamma_{10}$.
:::

::: proof
Dimostriamo l'affermazione. Siano $[h_1] \cdots [h_k]$ e $[h'_1] \cdots [h'_l]$ due fattorizzazioni di $[f]$. Esiste allora un'omotopia di cammini $F \colon I \times I \to X$ da $h_1 \cdots h_k$ a $h'_1 \cdots h'_l$, con $F(0, t) = F(1, t) = x_0$ per ogni $t$.

Passo 1. Gli insiemi $F^{-1}(U_\alpha)$ formano un ricoprimento aperto del quadrato compatto. Sia $\delta > 0$ un numero di Lebesgue di questo ricoprimento (@thm:cpt-lebesgue-number), in modo che ogni sottoinsieme di diametro minore di $\delta$ sia mandato in un insieme. Prendi partizioni $0 = s_0 < \dots < s_m = 1$ e $0 = t_0 < \dots < t_n = 1$ con passi minori di $\delta / 4$, con $n$ dispari, e con i punti di diramazione dei due prodotti tra gli $s_i$. Nelle righe $2, 4, \dots, n - 1$ spostiamo ogni bordo verticale interno verso destra di meno di un quarto del passo più piccolo, come nella @fig:svk-homotopy-grid. Le righe inferiore e superiore non si spostano. Ora ogni rettangolo ha diametro minore di $\delta$, quindi è mandato in un insieme, e ogni vertice appartiene al massimo a tre rettangoli. Numeriamo i rettangoli $R_1, \dots, R_{mn}$ riga per riga, da sinistra a destra in ogni riga, a partire dal basso. Sia $U_r$ un insieme che contiene $F(R_r)$.

Passo 2. Chiamiamo vertici gli angoli dei rettangoli. Per ogni vertice $v$ con $F(v) = x_0$ sia $g_v$ il cammino costante. Per ogni altro vertice $v$ scegli un cammino $g_v$ da $x_0$ a $F(v)$ che sta nell'intersezione degli insiemi $U_r$ dei rettangoli che contengono $v$. Questa intersezione ha al massimo tre insiemi, quindi è connessa per archi. Per un vertice $v$ sul bordo inferiore chiediamo di più. Appartiene a uno o due rettangoli e al dominio di un fattore $h_i$, e prendiamo $g_v$ nell'intersezione dei loro insiemi e di $U_{\alpha_i}$. Questa è un'intersezione di al massimo tre insiemi, quindi il cammino esiste. Facciamo lo stesso per il bordo superiore e i fattori $h'_i$.

Passo 3. Per $0 \le r \le mn$ sia $\gamma_r$ il cammino lungo i bordi dei rettangoli dal bordo sinistro del quadrato al bordo destro che separa $R_1, \dots, R_r$ dagli altri rettangoli. Quindi $\gamma_0$ è il bordo inferiore e $\gamma_{mn}$ è il bordo superiore. L'applicazione $F$ manda i bordi sinistro e destro in $x_0$, quindi $F \gamma_r$ è un laccio in $x_0$. Percorre una successione di bordi di rettangoli. In ogni vertice $v$ del percorso, inseriamo $\bar{g}_v \cdot g_v$. Questo scrive $F \gamma_r$, a meno di omotopia, come un prodotto di lacci $g_v \cdot F e \cdot \bar{g}_w$, uno per ogni bordo $e$ da $v$ a $w$. Ogni tale laccio appartiene all'insieme di ogni rettangolo che ha $e$ come bordo, per la scelta dei cammini $g$. Scegli uno di questi insiemi per ogni bordo. Questo dà una fattorizzazione di $[F \gamma_r]$. Inoltre $[F \gamma_r] = [f]$. Nel quadrato convesso, $\gamma_r$ è omotopo, con gli estremi fissi, al cammino che percorre il bordo sinistro, lungo $\gamma_0$, e lungo il bordo destro. L'applicazione $F$ manda i due segmenti verticali in $x_0$, quindi $F \gamma_r \simeq F \gamma_0 = h_1 \cdots h_k \simeq f$. Una scelta diversa degli insiemi dà una fattorizzazione equivalente, per la mossa (b).

Passo 4. I cammini $\gamma_r$ e $\gamma_{r+1}$ coincidono tranne che lungo i bordi di $R_{r+1}$. Usiamo $U_{r+1}$ come insieme per ogni bordo di $\gamma_r$ e di $\gamma_{r+1}$ in $R_{r+1}$. Per la mossa (a), i termini di questi bordi si combinano in un solo termine per ogni cammino. I due lacci combinati sono omotopi in $U_{r+1}$, per $F$ ristretta a $R_{r+1}$, quindi i due termini sono uguali in $\pi_1(U_{r+1})$. Perciò le fattorizzazioni di $\gamma_r$ e $\gamma_{r+1}$ sono equivalenti.

Sul bordo inferiore i vertici nel dominio di $h_i$ hanno i loro cammini in $U_{\alpha_i}$. Quindi i termini dei bordi in quel dominio stanno in $U_{\alpha_i}$, e la mossa (b) li considera lì. Per la mossa (a) si combinano nella classe di $g_v \cdot h_i \cdot \bar{g}_w$, dove $v$ e $w$ sono gli estremi del dominio di $h_i$. Questi sono punti di diramazione, quindi $F(v) = F(w) = x_0$ e $g_v$, $g_w$ sono costanti. Quindi la fattorizzazione di $\gamma_0$ è equivalente a $[h_1] \cdots [h_k]$. Allo stesso modo la fattorizzazione di $\gamma_{mn}$ è equivalente a $[h'_1] \cdots [h'_l]$. Per il passo 4, tutte le fattorizzazioni intermedie sono equivalenti, e l'affermazione è dimostrata.
:::

## Wedge

Il primo utilizzo è il wedge di spazi (@def:spq-wedge). Siano $X_\alpha$ degli spazi con punti $x_\alpha$, e supponi che ogni $x_\alpha$ abbia un intorno aperto $W_\alpha$ in $X_\alpha$ che si retrae per deformazione su $x_\alpha$. Per esempio, un arco aperto di una circonferenza intorno a un punto, o una palla aperta in una sfera, ha questa proprietà.

::: proposition prop:svk-wedge (Il gruppo di un wedge) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Sia ogni $X_\alpha$ connesso per archi, con un intorno $W_\alpha$ di $x_\alpha$ come sopra. Allora le inclusioni $X_\alpha \to \bigvee_\beta X_\beta$ inducono un isomorfismo
$$ \mathop{\ast}_{\alpha} \pi_1(X_\alpha, x_\alpha) \cong \pi_1 \Bigl( \bigvee_\beta X_\beta, x_0 \Bigr) , $$
dove $x_0$ è il punto del wedge che proviene dagli $x_\alpha$.
:::

::: proof
Sia $U_\alpha$ l'immagine nel wedge di $X_\alpha$ e dei $W_\beta$ per $\beta \neq \alpha$. La sua controimmagine nell'unione disgiunta è $X_\alpha \sqcup \bigsqcup_{\beta \neq \alpha} W_\beta$, che è aperto, quindi $U_\alpha$ è aperto. Le retrazioni per deformazione dei $W_\beta$, con l'identità su $X_\alpha$, formano un'omotopia sull'unione disgiunta che rispetta l'incollaggio. La restrizione di un'applicazione quoziente a un insieme aperto saturo è un'applicazione quoziente sulla sua immagine, come nell'@ex:htpy-punctured-torus. Quindi per il @cor:htpy-quotient-homotopy l'omotopia passa al wedge, come una retrazione per deformazione di $U_\alpha$ su $X_\alpha$. Quindi $U_\alpha$ è connesso per archi, e l'inclusione induce un isomorfismo $\pi_1(X_\alpha) \cong \pi_1(U_\alpha)$ (@lem:htpy-deformation-equivalence, @thm:fgrp-homotopy-invariance). Per $\alpha \neq \beta$ l'intersezione $U_\alpha \cap U_\beta$, e ogni intersezione tripla di insiemi distinti, è il wedge dei $W_\gamma$. Si retrae su $x_0$ nello stesso modo, quindi è connesso per archi con gruppo banale. Ora il @thm:svk-van-kampen si applica, e $N$ è banale.
:::

Il wedge di circonferenze indicizzato da un insieme $J$ ha come intorni $W_j$ gli archi aperti intorno al punto base. Ogni circonferenza ha gruppo $\mathbb{Z}$, generato dal laccio che la percorre una volta (@thm:fgrp-circle). Per l'@ex:svk-free-group, il prodotto libero di copie di $\mathbb{Z}$ è un gruppo libero.

::: example ex:svk-figure-eight (La figura a otto)
Il gruppo $\pi_1(S^1 \vee S^1, x_0)$ è il gruppo libero su $[a]$ e $[b]$. Le parole ridotte $a b$ e $b a$ sono diverse, quindi $[a][b] \neq [b][a]$, e i lacci $a \cdot b$ e $b \cdot a$ della @fig:svk-opening non sono omotopi. Questo risponde alla domanda della @sec:svk-examples. La dimostrazione della @prop:svk-wedge usa gli insiemi $U$ e $V$ della @fig:svk-cover. Il grafo theta $\Theta$ e il toro meno un punto hanno il tipo omotopico della figura a otto (@prop:htpy-theta, @ex:htpy-punctured-torus), quindi hanno lo stesso gruppo $F_2$ (@thm:fgrp-homotopy-invariance). Il piano meno i punti $p = (-1, 0)$ e $q = (1, 0)$ è l'unione di $U = \{ x < \tfrac12 \} \setminus \{ p \}$ e $V = \{ x > -\tfrac12 \} \setminus \{ q \}$. Ognuno è un insieme convesso meno un punto, e si retrae lungo i raggi da quel punto su una piccola circonferenza attorno al punto, quindi il suo gruppo è $\mathbb{Z}$. L'intersezione è una striscia, che è convessa. Quindi il caso di due insiemi dà di nuovo il gruppo $\mathbb{Z} \ast \mathbb{Z} = F_2$. La Sezione 5.3 di F6 ha enunciato questo risultato per la figura a otto.
:::

Più in generale, il wedge di $n$ circonferenze ha gruppo $F_n$. Poiché $F_n$ ha abelianizzazione $\mathbb{Z}^n$, i wedge di $n$ circonferenze per $n$ diversi hanno tipi omotopici diversi.

Le ipotesi del teorema sono necessarie. La circonferenza è l'unione di due archi aperti $U$ e $V$, tutti e due contraibili, la cui intersezione ha due componenti per archi. Se il teorema si applicasse, $\pi_1(S^1)$ sarebbe banale, ma è $\mathbb{Z}$. L'@exr:svk-arcs-circle esamina questo caso, e la sezione sui collegamenti alla fine del capitolo spiega come rimediarlo con più punti base.

::: check chk:svk-theorem
1. Sia $X = S^2$ l'unione di $U = S^2 \setminus \{ N \}$ e $V = S^2 \setminus \{ S \}$, dove $N$ e $S$ sono i poli. Che cosa dà il @thm:svk-van-kampen per $\pi_1(S^2)$?
2. Sia $X = S^1 \vee S^1 \vee S^1$ con i lacci $a$, $b$, $c$. Il laccio $a \cdot b \cdot \bar{a} \cdot \bar{b} \cdot c$ è nullomotopo?
3. Nella dimostrazione della parte 1, perché il cammino $g_i$ non si può prendere solo in $U_i$?
:::
