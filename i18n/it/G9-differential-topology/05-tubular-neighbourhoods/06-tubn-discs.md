---
title: Tutti i dischi sono uguali
source: content/G9-differential-topology/05-tubular-neighbourhoods/06-tubn-discs.md
source_hash: "1019ae84"
translator: agent
reviewed_by: ""
---

Ritaglia un disco da una sfera, vicino al polo nord o vicino all'equatore, piccolo o con una forma strana. Il resto è sempre un disco. Questa sezione dimostra un enunciato di questo tipo per ogni varietà connessa e poi lo usa per sommare varietà.

Sia $D^n \subset \mathbb{R}^n$ la palla unitaria chiusa. Un disco incorporato in una varietà $n$-dimensionale $M$ è un embedding liscio $f \colon D^n \to M$. Se $M$ è orientata, allora $f$ conserva l'orientazione in tutti i punti di $D^n$ o in nessuno.

## Il teorema del disco

::: lemma lem:tubn-gl (Cammini di matrici) {lean="none: Mathlib has no statement on the components of the general linear group over the reals in this form"}
Sia $n \geq 1$. Per ogni matrice reale invertibile $n \times n$ $L$ esiste un cammino liscio di matrici invertibili da $L$ a $I$ se $\det L > 0$, e a $R = \operatorname{diag}(-1, 1, \dots, 1)$ se $\det L < 0$.
:::

::: proof
Aggiungere $c$ volte una riga a un'altra riga equivale a moltiplicare per una matrice elementare. La stessa matrice con $tc$ al posto di $c$ dà un cammino verso l'identità. Con passi di questo tipo l'eliminazione di Gauss trasforma $L$ in una matrice diagonale. Un cammino di matrici diagonali porta gli elementi a $\pm 1$. Due elementi $-1$ diventano $1$ con una rotazione di angolo $\pi$ nel loro piano. Così resta al più un $-1$, e una rotazione di angolo $\pi/2$ in un piano lo sposta in prima posizione. Il determinante mantiene il suo segno. Incolla i pezzi con la funzione a gradino $h$, e il cammino è liscio.
:::

::: theorem thm:tubn-disc (Teorema del disco) {lean="none: Mathlib has no isotopies between smooth embeddings"}
Sia $M$ una varietà connessa senza bordo di dimensione $n \geq 1$, e siano $f_0, f_1 \colon D^n \to M$ embedding lisci.

1. Se $M$ è orientabile, supponi che rispetto a un'orientazione di $M$ tutte e due le applicazioni preservino o tutte e due invertano l'orientazione. Allora esiste un'isotopia ambiente $\Phi$ di $M$ con supporto compatto tale che $\Phi_1 \circ f_0 = f_1$.
2. Se $M$ non è orientabile, tale $\Phi$ esiste senza alcuna condizione.

Per una varietà connessa $X$ con bordo lo stesso vale per i dischi in $X \setminus \partial X$.
:::

Questo è il **teorema del disco**. Per $n = 0$ la varietà è un punto e non c'è nulla da dimostrare.

::: proof
*Passo 1: spostare i centri.* Sia $\widetilde{M}$ il rivestimento doppio di orientazione della @def:stk-orientation-cover. I suoi punti sono le coppie $(p, o)$ con un'orientazione $o$ di $T_pM$. Un'isotopia ambiente $\Phi$ porta una tale coppia in $(\Phi_1(p), d\Phi_1(o))$. Chiama due coppie equivalenti se un'isotopia ambiente con supporto compatto ne porta una nell'altra.

Ogni classe è aperta. Sia $(p, o)$ dato e sia $\psi$ una carta da un intorno $O$ di $p$ su $\mathbb{R}^n$ positiva rispetto a $o$. Per ogni $q \in O$ esiste un'isotopia ambiente $\Phi$ con supporto compatto in $O$ tale che $\Phi_1(p) = q$ (@lem:oint-move-points per la varietà $O$). Il determinante di $d(\Phi_t)$ nella carta $\psi$ non è mai $0$, ed è $1$ per $t = 0$. Quindi $d\Phi_1$ porta $o$ nell'orientazione di $T_qM$ per cui $\psi$ è positiva. Queste coppie formano un intorno di $(p, o)$ in $\widetilde{M}$.

Le classi sono aperte e disgiunte, quindi ognuna è anche chiusa, ed è un'unione di componenti di $\widetilde{M}$. Per $i = 0, 1$ sia $o_i$ l'immagine dell'orientazione standard di $\mathbb{R}^n$ con $d(f_i)_{\mathbf{0}}$. Se $M$ non è orientabile, $\widetilde{M}$ è connessa, quindi $(f_0(\mathbf{0}), o_0)$ e $(f_1(\mathbf{0}), o_1)$ sono equivalenti. Se $M$ ha un'orientazione, le coppie di questa orientazione formano una copia della varietà connessa $M$, e lo fanno anche le coppie dell'orientazione opposta. Per ipotesi tutte e due le coppie stanno nella stessa copia, quindi sono equivalenti. Quindi dopo un'isotopia ambiente possiamo supporre che $f_0(\mathbf{0}) = f_1(\mathbf{0}) = p$ e $o_0 = o_1$.

*Passo 2: rendere i dischi lineari.* Sia $\psi$ una carta da un intorno di $p$ su $\mathbb{R}^n$ con $\psi(p) = \mathbf{0}$ positiva rispetto a $o_0$. Per $r > 0$ abbastanza piccolo l'immagine $f_i(rD^n)$ sta nel dominio di $\psi$. Le applicazioni $x \mapsto f_i(sx)$ con $s$ da $1$ a $r$ formano un'isotopia. L'applicazione $g(x) = \psi(f_i(rx))$ è un embedding di $D^n$ in $\mathbb{R}^n$ con $g(\mathbf{0}) = \mathbf{0}$. Come nel @lem:tubn-microscope, per $S = \{\mathbf{0}\}$, le applicazioni $\tfrac1t g(tx)$ formano un'isotopia da $g$ all'applicazione lineare $L = dg_{\mathbf{0}}$. Per la scelta di $\psi$ si ha $\det L > 0$, e il @lem:tubn-gl dà un'isotopia da $L$ all'identità. Quindi $f_i$ è isotopa a $\psi^{-1}|_{D^n}$ per $i = 0$ e per $i = 1$.

*Passo 3.* Quindi $f_0$ e $f_1$ sono isotope. Per il @thm:tubn-isotopy-extension esiste un'isotopia ambiente con $\Phi_1 \circ f_0 = f_1$.

*Con un bordo.* La varietà $X \setminus \partial X$ è connessa se lo è $X$, poiché un cammino in $X$ si può spingere all'interno lungo un collare. Applica il teorema a essa e prolunga $\Phi$ all'identità.
:::

Se $M$ è orientabile, la condizione è necessaria, poiché un'isotopia ambiente conserva ogni orientazione. In un nastro di Möbius puoi vedere la parte 2: sposta un piccolo disco con una freccia dipinta una volta lungo l'asse centrale. Il disco torna al suo posto, ma la sua orientazione si inverte.

::: corollary cor:tubn-disc-complement (Rimuovere un disco) {lean="none: Mathlib has no isotopies between smooth embeddings"}
Sia $M$ connessa senza bordo, di dimensione $n \geq 1$. La varietà $M \setminus f(\operatorname{int} D^n)$ non dipende dall'embedding $f \colon D^n \to M$, a meno di diffeomorfismi.
:::

::: proof
L'immagine di $f$ è anche l'immagine di $f \circ R$, che ha l'altra orientazione. Quindi possiamo scegliere l'orientazione di $f_1$ come nel teorema.
:::

Per $M = S^n$ prendi un emisfero come immagine di $f$. Il resto è l'altro emisfero. Quindi il complementare dell'interno di ogni disco $n$-dimensionale incorporato in $S^n$ è diffeomorfo a $D^n$.

## La somma connessa

Siano $M$ e $N$ varietà $n$-dimensionali connesse e orientate senza bordo. Ritaglia un disco da ognuna di esse e incolla le due sfere di bordo. La @fig:tubn-sum mostra questo per due superfici.

::: figure fig:tubn-sum {fig=g9-tubn-sum width=1.0}
La somma connessa di due superfici. (a) Due tori, ognuno privato di un disco aperto. (b) Le circonferenze di bordo vengono incollate e, con i loro collari, formano un tubo. Le circonferenze arancioni sono gli estremi esterni dei due collari. Il risultato ha genere $2$.
:::

::: definition def:tubn-connected-sum (Somma connessa di varietà lisce) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $n \geq 2$, e siano $M$ e $N$ varietà $n$-dimensionali connesse e orientate senza bordo. Sia $f \colon D^n \to M$ un embedding che conserva l'orientazione, e $g \colon D^n \to N$ uno che la inverte. La **somma connessa di varietà lisce** $M$ e $N$ è
$$ M \# N = \bigl( M \setminus f(\operatorname{int} D^n) \bigr) \cup_\varphi \bigl( N \setminus g(\operatorname{int} D^n) \bigr) , \qquad \varphi = g \circ f^{-1} \colon f(S^{n-1}) \to g(S^{n-1}) . $$ {#eq:tubn-connected-sum}
:::

Le orientazioni combaciano. La sfera $f(S^{n-1})$ ha un'orientazione come bordo di $f(D^n)$ e quella opposta come bordo di $M \setminus f(\operatorname{int} D^n)$, e lo stesso vale per $g$. Quindi sui bordi dei due pezzi $f$ inverte e $g$ conserva l'orientazione di $S^{n-1}$. Allora $\varphi$ inverte le orientazioni del bordo. Per la parte 4 della @prop:tubn-gluing, $M \# N$ ha un'orientazione che coincide con quelle di $M$ e $N$ sui due pezzi.

::: theorem thm:tubn-connected-sum (Le somme connesse sono ben definite) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $n \geq 2$, e siano $M$, $N$ e $P$ varietà $n$-dimensionali connesse e orientate senza bordo. Tutti i diffeomorfismi seguenti conservano le orientazioni.

1. A meno di diffeomorfismo, $M \# N$ non dipende da $f$, da $g$ e dai collari. È connessa.
2. $M \# N \cong N \# M$.
3. $(M \# N) \# P \cong M \# (N \# P)$.
4. $M \# S^n \cong M$.
:::

::: proof
*Parte 1.* Siano $f'$ e $g'$ altri embedding. Per il @thm:tubn-disc esistono diffeomorfismi $\alpha$ di $M$ e $\beta$ di $N$ tali che $\alpha \circ f = f'$ e $\beta \circ g = g'$. Quindi $\alpha$ manda $M \setminus f(\operatorname{int} D^n)$ in $M \setminus f'(\operatorname{int} D^n)$, e $\beta$ fa lo stesso in $N$. Inoltre $\varphi' \circ \alpha = g' \circ f'^{-1} \circ \alpha = g' \circ f^{-1} = \beta \circ \varphi$ su $f(S^{n-1})$. La parte 2 della @prop:tubn-isotopic-gluing dà un diffeomorfismo tra le somme, e conserva le orientazioni poiché $\alpha$ e $\beta$ lo fanno. Per i collari usa la parte 3 della @prop:tubn-gluing, la cui applicazione conserva pure l'orientazione. Per la @prop:trnv-complement la varietà $M$ privata del punto $f(\mathbf{0})$ è connessa, e il disco forato si può spingere verso il suo bordo. Quindi tutti e due i pezzi sono connessi e si incontrano.

*Parte 2.* Per $N \# M$ usa gli embedding $g \circ R$ in $N$ e $f \circ R$ in $M$, con la riflessione $R$. Hanno le orientazioni giuste. L'applicazione di incollaggio è $f \circ R \circ (g \circ R)^{-1} = \varphi^{-1}$. Quindi tutte e due le somme sono lo stesso spazio.

*Parte 3.* Grazie alla parte 1 possiamo scegliere il disco di $M \# N$ che viene rimosso per la somma con $P$ dentro il pezzo $N \setminus g(D^n)$. Allo stesso modo scegli il disco di $N \# P$ per la somma con $M$ dentro la parte di $N$. Così tutti e due i membri sono $N$ privato di due dischi aperti disgiunti, con $M$ e $P$ privati di un disco aperto incollati alle due sfere di bordo con le stesse applicazioni.

*Parte 4.* Sia $\sigma$ la riflessione di $S^n$ che scambia gli emisferi e fissa l'equatore. Sia $g$ un diffeomorfismo da $D^n$ all'emisfero inferiore che inverte l'orientazione. Allora $g^+ = \sigma \circ g$ manda $D^n$ sull'emisfero superiore, conserva l'orientazione e coincide con $g$ su $S^{n-1}$. La varietà $M$ è l'unione di $X_1 = M \setminus f(\operatorname{int} D^n)$ e $f(D^n)$. Per il @cor:tubn-cut essa è diffeomorfa a $X_1 \cup_{\mathrm{id}} f(D^n)$. Prendi l'identità di $X_1$ e $\beta = g^+ \circ f^{-1} \colon f(D^n) \to S^n \setminus g(\operatorname{int} D^n)$. Su $f(S^{n-1})$ si ha $\varphi = g \circ f^{-1} = \beta$. Quindi la parte 2 della @prop:tubn-isotopic-gluing dice che $X_1 \cup_{\mathrm{id}} f(D^n)$ e $M \# S^n$ sono diffeomorfe.
:::

*Due verifiche in basse dimensioni.* Per $n = 2$ la somma di una superficie di genere $g$ e una di genere $g'$ ha genere $g + g'$. Per $n = 1$ l'@eq:tubn-connected-sum ha ancora senso per due circonferenze, e dà una circonferenza: due archi incollati a tutti e due gli estremi. Ma per $M = N = \mathbb{R}$ dà due rette, poiché una retta privata di un intervallo aperto ha due pezzi. Per questo la definizione richiede $n \geq 2$.

## Che cosa fanno le orientazioni

Scrivi $-N$ per $N$ con l'orientazione opposta. Le somme $M \# N$ e $M \# (-N)$ possono essere varietà diverse, anche se si dimenticano le orientazioni.

::: proposition prop:tubn-sum-homology (Coomologia di una somma connessa) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Siano $M$ e $N$ varietà compatte, connesse e orientate senza bordo di dimensione $n \geq 2$. Esistono applicazioni $c_M \colon M \# N \to M$ e $c_N \colon M \# N \to N$ di grado $1$ tali che
$$ H^k(M) \oplus H^k(N) \to H^k(M \# N) , \qquad (x, y) \mapsto c_M^*x + c_N^*y $$ {#eq:tubn-sum-cohomology}
è un isomorfismo per $0 < k < n$. Se i gradi di $x$ e $y$ sono positivi, allora $c_M^*x \smile c_N^*y = 0$. Se $n = 2m$, allora la [[intersection-form|forma di intersezione]] di $M \# N$ è la somma ortogonale di $Q_M$ e $Q_N$.
:::

::: proof
Sia $B$ la cucitura. Sia $c_M$ l'identità su $M \setminus f(\operatorname{int} D^n)$ all'esterno di un collare del suo bordo. Sul collare essa dilata radialmente i segmenti sul disco $f(D^n)$, in modo che $B$ vada in $f(\mathbf{0})$. L'altro pezzo va in $f(\mathbf{0})$ pure. Definisci $c_N$ allo stesso modo. Allora $(c_M, c_N)$ è un'applicazione da $M \# N$ alla somma wedge $M \vee N$, in cui $f(\mathbf{0})$ e $g(\mathbf{0})$ sono un punto. Manda $B$ in questo punto ed è iniettiva all'esterno di $B$. Quindi è l'applicazione quoziente $M \# N \to (M \# N)/B \cong M \vee N$. Un valore regolare di $c_M$ all'esterno di $f(D^n)$ e del collare ha un solo controimmagine, con segno $+1$. Quindi $c_M$ ha grado $1$.

La cucitura ha un bicollare, quindi la coppia è buona. Per la @prop:exc-good-pair-quotient e la successione esatta della coppia, nella sua forma per la coomologia, la successione
$$ \tilde{H}^{k-1}(B) \to \tilde{H}^k(M \vee N) \to \tilde{H}^k(M \# N) \to \tilde{H}^k(B) $$ {#eq:tubn-sum-sequence}
è esatta. Qui $B$ è una sfera di dimensione $n - 1$. Per $0 < k < n - 1$ tutti e due gli estremi sono $0$. Per $k = n - 1$ l'estremo sinistro è $0$, e la successione prosegue con
$$ H^{n-1}(M \# N) \to H^{n-1}(B) \cong \mathbb{Z} \to H^n(M \vee N) \cong \mathbb{Z}^2 \to H^n(M \# N) \cong \mathbb{Z} \to 0 . $$ {#eq:tubn-sum-top}
Il nucleo di un omomorfismo da $\mathbb{Z}^2$ su $\mathbb{Z}$ è isomorfo a $\mathbb{Z}$. Quindi l'immagine della seconda applicazione è infinita, questa applicazione è iniettiva, e la prima applicazione è $0$. Quindi l'@eq:tubn-sum-cohomology è un isomorfismo per $0 < k < n$.

Il prodotto $c_M^*x \smile c_N^*y$ deriva da un prodotto su $M \vee N$, e le sue restrizioni a $M$ e a $N$ sono $x \smile 0$ e $0 \smile y$. Quindi è $0$. Per $x, x' \in H^m(M)$ il grado dà
$$ \langle c_M^*x \smile c_M^*x', [M \# N] \rangle = \langle x \smile x', [M] \rangle . $$ {#eq:tubn-sum-form}
Lo stesso vale per $N$, e i prodotti misti sono $0$.
:::

::: example ex:tubn-forms (Tre varietà di dimensione 4)
Sia $x \in H^2(\mathbb{C}P^2)$ un generatore. Con l'orientazione complessa $\langle x \smile x, [\mathbb{C}P^2] \rangle = 1$, e con l'orientazione opposta il valore è $-1$. Quindi la @prop:tubn-sum-homology e il prodotto esterno per $S^2 \times S^2$ (@prop:cup-cross-ring) danno le matrici

| varietà | $\mathbb{C}P^2 \# \mathbb{C}P^2$ | $\mathbb{C}P^2 \# (-\mathbb{C}P^2)$ | $S^2 \times S^2$ |
| --- | --- | --- | --- |
| forma di intersezione | $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ | $\begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ | $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ |
| valori $Q(a, a)$ | $u^2 + v^2$ | $u^2 - v^2$ | $2uv$ |

Tutte e tre le varietà sono semplicemente connesse: rimuovere una palla non cambia il gruppo di una varietà di dimensione $4$ (@prop:trnv-complement), e poi si applica il teorema di Seifert e van Kampen. Tutte e tre hanno gli stessi gruppi di coomologia. La prima forma ha valori di un solo segno, e le altre due hanno tutti e due i segni. La terza forma ha solo valori pari $Q(a, a)$, e la seconda ha il valore $1$. Un'equivalenza omotopica conserva la forma a meno di un segno, quindi nessuna due delle tre varietà sono omotopicamente equivalenti. In particolare $M \# N$ e $M \# (-N)$ possono essere diverse.
:::

Se una delle due varietà non è orientabile, la scelta scompare. Sia $M$ connessa e non orientabile, e siano $f$ e $g$ embedding qualsiasi. Sostituire $g$ con $g \circ R$ ha lo stesso effetto su $\varphi = g \circ f^{-1}$ come sostituire $f$ con $f \circ R$. Per la parte 2 del @thm:tubn-disc questo cambia $M \# N$ solo per un diffeomorfismo. Quindi $M \# N$ è ben definita senza orientazioni se $M$ o $N$ non è orientabile, e le dimostrazioni delle parti da 2 a 4 del @thm:tubn-connected-sum funzionano ancora. Nella parte 3, se $M$ non è orientabile e $N$ e $P$ lo sono, scegli prima le orientazioni di $N$ e $P$.

::: example ex:tubn-rp2-sum (Due piani proiettivi)
Un tubo chiuso di una retta in $\mathbb{R}P^2$ è un nastro di Möbius, per la @prop:mint-one-sided. Il resto è un disco: nelle coordinate $[x, y, z]$ la retta $z = 0$ ha il tubo chiuso $z^2 \leq x^2 + y^2$, e il suo complementare è $x^2 + y^2 < z^2$. Quindi $\mathbb{R}P^2$ privato di un disco aperto è un nastro di Möbius chiuso. Quindi $\mathbb{R}P^2 \# \mathbb{R}P^2$ consiste di due nastri di Möbius, incollate lungo le loro circonferenze di bordo. Per l'@exr:tubn-two-discs ogni diffeomorfismo di una circonferenza è isotopo a una rotazione o a una riflessione di $S^1$. Tutte queste si prolungano al nastro di Möbius. Per la @prop:tubn-isotopic-gluing la somma è il doppio del nastro di Möbius, e questa è la bottiglia di Klein (@exr:tubn-double-mobius). G5 dimostra lo stesso risultato nella @prop:cw-klein-rp2 con poligoni, a meno di omeomorfismo.
:::

::: check chk:tubn-discs
1. Nella dimostrazione del @thm:tubn-disc, dove usiamo che $M$ è connessa?
2. Sia $f \colon D^2 \to \mathbb{R}^2$ l'inclusione e $f_1 = f \circ R$. Esiste un'isotopia ambiente di $\mathbb{R}^2$ da $f$ a $f_1$? Ne esiste una tra le immagini $f(D^2)$ e $f_1(D^2)$?
3. Qual è la forma di intersezione della somma di tre copie di $\mathbb{C}P^2$ e una copia di $-\mathbb{C}P^2$?
4. Dimostra che $\mathbb{R}^n \# \mathbb{R}^n$ è diffeomorfa a $S^{n-1} \times \mathbb{R}$, per $n \geq 2$.
:::
