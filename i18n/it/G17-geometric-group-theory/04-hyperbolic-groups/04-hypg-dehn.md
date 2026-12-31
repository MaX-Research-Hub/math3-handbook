---
title: L'algoritmo di Dehn
source: content/G17-geometric-group-theory/04-hyperbolic-groups/04-hypg-dehn.md
source_hash: "9444b6c5"
translator: agent
reviewed_by: ""
---

Per mostrare che una parola $w$ è $1$ in un gruppo $G = \langle S \mid R \rangle$ possiamo inserire e cancellare relatori, e nel frattempo la parola può diventare molto più lunga. Dehn trovò gruppi in cui un solo passo accorcia ogni $w$ di questo tipo.

Un coniugato ciclico di una parola $xy$ è la parola $yx$. Indichiamo con $R^{\pm}$ l'insieme finito di tutti i coniugati ciclici delle parole $r$ e $r^{-1}$ con $r \in R$.

::: definition def:hypg-dehn-presentation (Presentazione di Dehn)
Sia $S$ un insieme finito di generatori di $G$ e sia $R$ un insieme finito di parole che sono $1$ in $G$. $\langle S \mid R \rangle$ è una **presentazione di Dehn** di $G$ se ogni parola ridotta $w$ non vuota che è $1$ in $G$ ha una parte $u$ tale che $uv \in R^{\pm}$ per una parola $v$ con $\ell(v) < \ell(u)$.
:::

In una parola così, $w = xuy$, possiamo sostituire $u$ con $v^{-1}$. La nuova parola è più corta e ha lo stesso valore in $G$.

::: algorithm alg:hypg-dehn-algorithm (Algoritmo di Dehn)
In ingresso: una parola $w$ nelle lettere $S^{\pm 1}$ e una presentazione di Dehn. In uscita: una parola con lo stesso valore, vuota esattamente quando $w = 1$ in $G$.

1. Cancella le parti $ss^{-1}$ e $s^{-1}s$ finché $w$ è ridotta.
2. Cerca una parte $u$ di $w$ con $uv \in R^{\pm}$ e $\ell(v) < \ell(u)$. Se non ce ne sono, restituisci $w$.
3. Sostituisci $u$ con $v^{-1}$ e torna al passo 1.
:::

Ogni giro accorcia $w$, quindi l'algoritmo si ferma. Una parola finale non vuota non è $1$ in $G$, per definizione.

::: proposition prop:hypg-dehn-area (Presentazioni di Dehn e area)
Sia $\langle S \mid R \rangle$ una presentazione di Dehn di $G$. Allora è una presentazione di $G$, e
$$ \operatorname{Area}(w) \leq \ell(w) \qquad \text{per ogni parola } w \text{ che è } 1 \text{ in } G . $$ {#eq:hypg-linear}
:::

::: proof
Nel gruppo libero $F(S)$ abbiamo $xuy = x(uv)x^{-1} \cdot xv^{-1}y$. Quindi ogni sostituzione stacca un coniugato di un relatore o del suo inverso, poiché un coniugato ciclico è un coniugato. Ci sono al più $\ell(w)$ sostituzioni finché la parola non è vuota. Quindi $w$ è un prodotto di al più $\ell(w)$ coniugati di questo tipo.
:::

Una presentazione finita soddisfa una **disuguaglianza isoperimetrica lineare** se esiste una costante $K$ tale che $\operatorname{Area}(w) \leq K \, \ell(w)$ per tutte le parole $w$ che sono $1$ in $G$. Nel piano la disuguaglianza isoperimetrica maggiora un'area con il quadrato della lunghezza del bordo. Il gruppo $\mathbb{Z}^2$ ha solo questa stima più debole (@prop:wmet-area-square).

## Ogni gruppo iperbolico ne ha una

::: theorem thm:hypg-dehn (Presentazioni di Dehn dei gruppi iperbolici)
Sia $G$ $\delta$-iperbolico rispetto all'insieme finito di generatori $S$, e sia $k > 8\delta + 1$ un intero. Sia $R$ l'insieme di tutte le parole ciclicamente ridotte di lunghezza minore di $2k$ che non sono vuote e sono $1$ in $G$. Allora $\langle S \mid R \rangle$ è una presentazione di Dehn di $G$. In particolare $G$ è finitamente presentato e la sua funzione di Dehn è al più lineare.
:::

::: proof
Una parola $u$ è geodetica se $\ell(u)$ è la lunghezza dell'elemento $u$ di $G$. Sia $w$ una parola ridotta non vuota che è $1$ in $G$.

*Una parte di $w$ con al più $k$ lettere non è geodetica.* Supponi che tutte queste parti siano geodetiche. Il cammino di $w$ nel grafo di Cayley è un'applicazione $c \colon [0, \ell(w)] \to \mathrm{Cay}(G, S)$. Se $|s - t| \leq k - 1$, allora $s$ e $t$ appartengono a un intervallo di lunghezza al più $k$ con estremi interi, o all'intervallo intero se $\ell(w) < k$. Su di esso $c$ è una geodetica. Quindi $c$ è una $(k-1)$-geodetica locale con $k - 1 > 8\delta$. Per il @thm:hypg-local-geodesic i suoi estremi sono diversi, quindi $w \neq 1$ in $G$, una contraddizione.

*Questa parte dà un relatore.* Sia $u$ la parte più corta di $w$ che non è geodetica e sia $v$ una parola geodetica con $u = v$ in $G$. Allora $\ell(v) < \ell(u) \leq k$, quindi $uv^{-1}$ ha meno di $2k$ lettere ed è $1$ in $G$. È ciclicamente ridotta: $u$ e $v$ sono ridotte. Se tutte e due terminassero con la stessa lettera, potremmo cancellarla, e $u$ senza la sua ultima lettera sarebbe una parte più corta non geodetica. Lo stesso vale per le prime lettere. Se $v$ è vuota e $u = su's^{-1}$, allora $u'$ non è vuota e $u' = 1$ in $G$, ancora una contraddizione. Quindi $uv^{-1} \in R$. L'ultima frase del teorema è la @prop:hypg-dehn-area.
:::

*I tempi.* Un passo sposta una lettera, oppure cerca in una tabella fissa una parola di al più $k$ lettere. La tabella contiene le parole $u$ con al più $k$ lettere che non sono geodetiche, ognuna con una parola geodetica $v$. Usa due pile. All'inizio la pila destra contiene $w$, con la prima lettera in cima, e la pila sinistra è vuota. Sposta una lettera da destra a sinistra. Se le ultime $1, 2, \dots$ oppure $k$ lettere sulla sinistra formano una parola $u$ della tabella, allora togli $u$ e metti $v$ sulla pila destra. Alla fine la pila destra è vuota e tutte le parti con al più $k$ lettere sulla sinistra sono geodetiche. Per la dimostrazione qui sopra, la pila sinistra è vuota esattamente quando $w = 1$ in $G$.

Sia $n = \ell(w)$. Ci sono al più $n$ sostituzioni, e ognuna rimette al più $k - 1$ lettere sulla pila destra. Quindi al più $n + (k - 1)n = kn$ lettere si spostano da destra a sinistra, con al più $k$ ricerche dopo ogni spostamento. Quindi il numero di passi per il problema della parola è al più una costante volta $n$.

Viceversa, un gruppo finitamente presentato con una disuguaglianza isoperimetrica lineare è iperbolico [@gromov1987; @bridsonhaefliger1999, Capitolo III.H]. Questo vale già se la funzione di Dehn cresce più lentamente di $n^2$ [@papasoglu1995]. Non dimostriamo questi due teoremi e non li usiamo.

## Un relatore per una superficie

Per un gruppo di superficie un relatore basta. Sia $G = \langle a, b, c, d \mid r \rangle$ con $r = [a, b][c, d]$. Questo è il gruppo $\pi_1(M_2)$. Prendi l'ottagono $P$, i suoi vertici $v_0, \dots, v_7$, i moti $t_k$ e il gruppo $\Gamma$ del @thm:qiso-octagon per il genere $2$.

::: lemma lem:hypg-tiling-graph (I lati della tassellazione)
Esistono generatori $a, b, c, d$ di $\Gamma$ tali che $g \mapsto gv_0$ è un isomorfismo dal grafo di Cayley di $\Gamma$ rispetto a $\{ a, b, c, d \}$ al grafo dei vertici e lati degli ottagoni $\gamma P$. In ogni vertice ci sono otto lati e otto ottagoni. I lati di ogni ottagono, letti in direzione positiva da un vertice opportuno, danno la parola $[a, b][c, d]$.
:::

::: proof
Tutti i vertici degli ottagoni stanno in un'orbita di $\Gamma$, e $\Gamma$ agisce liberamente. Quindi $g \mapsto gv_0$ è una biiezione da $\Gamma$ all'insieme dei vertici. Sia $v_k = h_kv_0$ con $h_k \in \Gamma$, $h_0 = 1$, e sia $x_k = h_k^{-1}h_{k+1}$, con indici modulo $8$. Il moto $t_k$ manda il lato $j(k)$ sul lato $k$ in direzione inversa, quindi con $j = j(k)$ abbiamo $t_kh_{j+1} = h_k$ e $t_kh_j = h_{k+1}$. Quindi $x_k = h_{j+1}^{-1}h_j = x_{j(k)}^{-1}$. Per $a = x_0$, $b = x_1$, $c = x_4$, $d = x_5$ otteniamo $x_2 = a^{-1}$, $x_3 = b^{-1}$, $x_6 = c^{-1}$, $x_7 = d^{-1}$. Il prodotto $x_0x_1 \cdots x_7 = h_0^{-1}h_0$ è $1$, quindi $[a, b][c, d] = 1$ in $\Gamma$.

Il lato $k$ di $\gamma P$ va da $gv_0$ a $gx_kv_0$ con $g = \gamma h_k$. Quindi per un dato $g$ ci sono otto lati che partono da $gv_0$ quando ogni ottagono è letto in direzione positiva, uno per ogni $k$. Ogni lato in $gv_0$ è uno di questi, poiché parte da lì per uno dei suoi due ottagoni. Gli otto lati hanno direzioni diverse, quindi gli $x_k$ sono otto elementi distinti. Ogni $h_k$ è un prodotto di elementi $x_i$, e $t_k = h_kh_{j+1}^{-1}$. Quindi $a, b, c, d$ generano $\Gamma$.
:::

::: lemma lem:hypg-surface-dehn (L'algoritmo di Dehn per il genere 2)
Sia $w$ una parola ridotta in $a^{\pm1}, b^{\pm1}, c^{\pm1}, d^{\pm1}$ non vuota che è $1$ in $G$ o in $\Gamma$. Allora $w$ ha una parte con almeno $6$ lettere che è una parte di un coniugato ciclico di $r$ o $r^{-1}$. Quindi $\langle a, b, c, d \mid r \rangle$ è una presentazione di Dehn di $G$ e di $\Gamma$, e $G \cong \Gamma$. Ogni parola $w$ che è $1$ in $G$ ha $\operatorname{Area}(w) \leq \frac14 \ell(w)$.
:::

::: proof
Poiché $r = 1$ in $\Gamma$, una parola che è $1$ in $G$ è $1$ in $\Gamma$. Quindi sia $w = 1$ in $\Gamma$. Per il @lem:hypg-tiling-graph $w$ dà un cammino chiuso nel grafo della tassellazione. Non torna mai indietro sul lato da cui proviene. Fermati al primo vertice che il cammino incontra per la seconda volta. La parte tra le due visite è un poligono chiuso $p$ che non interseca se stesso. Sia $B$ il numero dei suoi lati. Per il teorema di Jordan (@thm:exc-jordan-brouwer) racchiude una regione compatta $D$. Nessun lato della tassellazione attraversa $p$ tranne in un vertice, quindi $D$ è un'unione di $F \geq 1$ ottagoni (@fig:hypg-dehn). Se $F = 1$, allora tutte le $8$ lettere di un coniugato ciclico di $r^{\pm1}$ stanno in $w$. Sia $F \geq 2$.

*Un conteggio di angoli.* Per un vertice $v$ su $p$ sia $d(v)$ il numero di ottagoni di $D$ in $v$. L'angolo di $D$ in $v$ è $d(v)\frac{\pi}{4}$. Un poligono nel piano può essere suddiviso in $B - 2$ triangoli con diagonali. Lo stesso vale nel piano iperbolico, poiché l'applicazione $z \mapsto \frac{2z}{1 + |z|^2}$ del disco trasforma le rette in corde. Quindi $D$ ha area $(B - 2)\pi - \sum_v d(v)\frac{\pi}{4}$ (@prop:ccs-hyperbolic-area). Ma $D$ è formata da $F$ ottagoni con area $4\pi$ (@ex:qiso-octagon-numbers). Quindi
$$ \sum_{v \in p} \bigl( 4 - d(v) \bigr) = 8 + 16F . $$ {#eq:hypg-angles}

*I tratti.* Per un ottagono $f$ in $D$ sia $e(f)$ il numero dei suoi lati su $p$. Formano $\rho(f)$ tratti di lati consecutivi di $f$. Poiché $F \geq 2$, $e(f) \leq 7$. Ogni lato di $p$ appartiene a un ottagono in $D$, quindi $\sum_f e(f) = B$. Un vertice $v$ su $p$ ha $d(v) = 1$ esattamente quando si trova all'interno di un tratto, quindi i vertici così sono $\sum_f (e(f) - \rho(f))$. Tutti gli altri hanno $d(v) \geq 2$. Quindi il primo membro dell'@eq:hypg-angles è al più $2B + \sum_f (e(f) - \rho(f))$, e
$$ \sum_f \bigl( 3e(f) - \rho(f) - 16 \bigr) \geq 8 . $$
Un termine è positivo solo per $e(f) = 7$, con valore $4$, e per $e(f) = 6$ e $\rho(f) = 1$, con valore $1$. Quindi almeno due ottagoni hanno un tratto di almeno $6$ lati. Il vertice dove $p$ inizia e finisce si trova all'interno di al più uno dei due tratti. L'altro tratto è una parte di $w$ con almeno $6$ lettere.

*Le conseguenze.* Se $uv$ è un coniugato ciclico di $r^{\pm1}$ con $\ell(u) \geq 6$, allora $\ell(v) \leq 2$. Quindi abbiamo una presentazione di Dehn di $G$ e di $\Gamma$, e $G \cong \Gamma$ per la @prop:hypg-dehn-area. Una sostituzione accorcia la parola di almeno $4$, quindi ce ne sono al più $\frac14 \ell(w)$.
:::

::: figure fig:hypg-dehn {fig=g17-hypg-dehn width=1.0}
(a) Un cammino chiuso nel grafo della tassellazione a ottagoni. Racchiude tre ottagoni, e ognuno dei due esterni ha $7$ dei suoi $8$ lati sul cammino. (b) L'ottavo lato dell'ottagono destro sostituisce questi $7$, quindi il cammino attraversa l'ottagono.
:::

Lo stesso conteggio funziona per ogni genere $g \geq 2$ e dà un tratto di almeno $4g - 2$ delle $4g$ lettere. Per il genere $1$ deve fallire, poiché $\mathbb{Z}^2$ non è iperbolico. In un rettangolo grande nessun quadrato ha più di due dei suoi quattro lati sul bordo.

::: example ex:hypg-dehn-run (Una parola di lunghezza 16)
Sia $w = c\,a\,b\,a^{-1}b^{-1}d^{-1}a\,b\,a^{-1}b^{-1}c\,d\,d\,c^{-1}d^{-1}c^{-1}$. La relazione dice $[a, b]\,c\,d\,c^{-1}d^{-1} = 1$, quindi $d^{-1}[a, b]\,c\,d = c$. Le lettere da $6$ a $12$ di $w$ sono il primo membro. Sostituiscile con $c$ e ottieni $c\,[a, b]\,c\,d\,c^{-1}d^{-1}c^{-1}$, una parola di lunghezza $10$. Le sue lettere da $2$ a $9$ sono $r$, e $cc^{-1}$ avanza. Quindi $w = 1$, con due sostituzioni. Il commutatore $aca^{-1}c^{-1}$ non ha una parte con $6$ lettere, quindi $a$ e $c$ non commutano.
:::

::: check chk:hypg-dehn
1. $\langle a, b \mid [a, b] \rangle$ ha la proprietà della @def:hypg-dehn-presentation? Prova con $w = [a^2, b^2]$.
2. Quali parole di lunghezza al più $5$ sono $1$ in $\pi_1(M_2)$?
3. La definizione richiede solo che le parole di $R$ siano $1$ in $G$. Perché la @prop:hypg-dehn-area dà una presentazione?
:::
