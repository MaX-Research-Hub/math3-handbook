---
title: Soluzioni
source: content/G7-algebraic-varieties/04-dimension-of-varieties/solutions.md
source_hash: "ea5fcbd3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:vdim-opening
1. L'equazione $z^2 = z$ dà $z = 0$ oppure $z = 1$. Per $z = 0$ valgono le altre due equazioni, mentre per $z = 1$ danno $x = y = 0$. Quindi le componenti sono il piano $z = 0$ e il punto $(0, 0, 1)$. Le dimensioni dovrebbero essere $2$ e $0$.
2. I polinomi $x$ e $x - 1$ non hanno uno zero comune. I polinomi $z$ e $xy(x - y)$ non hanno un fattore comune, e i loro zeri comuni formano tre rette nel piano $z = 0$.
3. Un punto $[s^3 : s^2t : st^2 : t^3]$ con $s^3 = 0$ ha $s = 0$. Quindi solo $[0 : 0 : 0 : 1]$ appartiene a tutte e due. Sulla retta $x = y = 0$ le forme $xz - y^2$ e $xw - yz$ si annullano, mentre $yw - z^2$ è uguale a $-z^2$, che non si annulla sulla retta.
:::

::: answer chk:vdim-definition
1. L'origine, la retta $x = y = 0$ e il cono formano una catena di lunghezza $2$. Non può essere raffinata: il cono è una superficie irriducibile, quindi tutte le catene alle quali non si può aggiungere alcun insieme hanno lunghezza $2$ per il @thm:vdim-trdeg.
2. Le componenti di $V(xy, xz)$ sono il piano $x = 0$ e la retta $y = z = 0$. Quindi la dimensione è $2$. L'insieme aperto $x \ne 0$ è la retta privata dell'origine, e la sua dimensione è $1$.
3. La chiusura $Y$ dell'immagine è irriducibile. Il nucleo di $k[y_1, \dots, y_m] \to k[x_1, \dots, x_n]$, $y_i \mapsto f_i$, è $I(Y)$. Quindi $k[Y] \cong k[f_1, \dots, f_m]$ e $k(Y) \cong k(f_1, \dots, f_m)$. Ora usa il @thm:vdim-trdeg.
:::

::: answer chk:vdim-finite
1. Sì. Sia $s$ la coordinata del punto di arrivo. Allora $t$ è una radice del polinomio monico $T^3 - T - s$ su $k[s]$, quindi $k[t]$ è generato da $1, t, t^2$ come $k[s]$-modulo.
2. La proiezione dimentica $y$. Quindi l'applicazione è $[s : t] \mapsto [s^2 : t^2]$. Se $\operatorname{char} k \ne 2$, le fibre sopra $[1 : 0]$ e $[0 : 1]$ hanno un punto, mentre tutte le altre ne hanno due. Se $\operatorname{char} k = 2$, ogni fibra ha un punto.
3. In $p$ tutte le forme $L_0, \dots, L_{n - 1}$ sono nulle, quindi la formula non ha valore in quel punto. La dimostrazione usa $p \notin X$ per trovare una forma in $I(X)$ con il termine $x_n^d$. Questo dà l'equazione monica.
:::

::: answer chk:vdim-cutting
1. L'insieme $V(x)$ è la retta $x = 0$, una componente di $X$. La sua dimensione è $1$, non $0$. La varietà $X$ non è irriducibile e $x$ si annulla su una sua componente.
2. Non può essere vuoto, poiché $m = 2 \le r = 2$ nel @cor:vdim-many-equations. Può essere una curva, per esempio se $F = G$ e $F$ non si annulla su $X$.
3. In $\mathbb{P}^4$ sì: i piani $x_0 = x_1 = 0$ e $x_2 = x_3 = 0$ hanno in comune solo il punto $[0 : 0 : 0 : 0 : 1]$. In $\mathbb{P}^3$ no: l'intersezione non è vuota e ogni componente ha dimensione almeno $2 + 2 - 3 = 1$.
:::

::: answer chk:vdim-fibres
1. La fibra sopra $(a, b)$ è la curva $xy = a$ nel piano $z = b$. Ha dimensione pura $1$ per ogni punto. Per $a \ne 0$ è un'iperbole irriducibile, mentre per $a = 0$ è fatta di due rette.
2. Ogni componente di una fibra non vuota ha dimensione almeno $2 - 1 = 1$. Quindi nessuna fibra è finita e non vuota. Una fibra può essere vuota, per esempio per la proiezione di $V(xy - 1) \times \mathbb{A}^1$ sulla coordinata $x$.
3. No. L'immagine $C$ è densa in $\mathbb{A}^2$. Se $C$ fosse aperto in un insieme chiuso, questo insieme chiuso conterrebbe la chiusura $\mathbb{A}^2$, quindi $C$ sarebbe aperto in $\mathbb{A}^2$. Ma nessun intorno dell'origine è contenuto in $C$.
:::

::: answer chk:vdim-irreducible
1. Il determinante è un'equazione, non costante e non $0$. Quindi la dimensione è $n^2 - 1$. Con $m = n$ e $r = n - 1$ la formula dà la codimensione $(n - (n - 1))^2 = 1$.
2. Sì. La prima proiezione è chiusa e suriettiva, e ogni fibra è un punto. Quindi si applica il @thm:vdim-irreducible, e la dimensione è $n$. La varietà è la diagonale, che è isomorfa a $\mathbb{P}^n$.
3. Sia $X = (\{ p \} \times \mathbb{P}^1) \cup (\mathbb{P}^1 \times \{ q \})$ con la prima proiezione. La fibra sopra $p$ è una retta, e la fibra sopra qualsiasi altro punto è un punto. Tutte le fibre sono irriducibili, ma $X$ ha due componenti.
:::

::: answer chk:vdim-hypersurface-model
1. La differenza delle equazioni è $y^2 - z^2 = 2$. Quindi l'immagine sta sull'iperbole $(y - z)(y + z) = 2$, e $x = y^2 - 1$ dà l'applicazione inversa. Quindi la proiezione è un isomorfismo su questa iperbole.
2. La derivata di $T^p - a_1$ è $0$, e $k(t)$ non è separabile su $k(a_1)$. L'elemento $a_2$ è una buona scelta: $k(t)$ ha grado $p + 1$ su $k(a_2)$, e la derivata di $T^{p + 1} - a_2$ è $T^p$, che non ha radici comuni con esso.
3. Nel teorema dell'elemento primitivo. Senza un elemento primitivo avremmo bisogno di più di una nuova coordinata oltre a $t_1, \dots, t_r$.
:::

::: answer chk:vdim-computing
1. L'ideale di un'ipersuperficie è generato da una forma, il prodotto dei fattori irriducibili della sua equazione. Quindi la prima risposta è sì. Un piano e una retta che non ci sta dentro hanno dimensioni $2$ e $1$, quindi la loro unione non ha dimensione pura. Non è un'intersezione completa insiemistica.
2. Un buon insieme non contiene tutte e due le variabili di nessuno dei tre prodotti. Gli insiemi $\{ x, z \}$, $\{ x, w \}$ e $\{ y, w \}$ sono buoni. Di tre variabili, due sono sempre vicine nell'elenco $x, y, z, w$. Quindi la dimensione è $2$.
3. Il numero di punti è $q^{3m} + q^{2m}$, e per il teorema è $q^{mr}$ a meno di una costante moltiplicata per $q^{m(r - 1/2)}$. Per $m$ grande questo è possibile solo se $r = 3$.
:::

## Esercizi

::: solution exr:vdim-axes
Se due delle coordinate di un punto non sono $0$, allora uno dei prodotti non è $0$. Quindi $X$ è l'unione dei tre assi. Questi sono rette, quindi sono irriducibili, e nessuna di esse contiene un'altra. Quindi $X$ ha dimensione pura $1$.

Prendi $xyz$ e $xy + yz + zx$. Tutti e due si annullano su $X$. Viceversa, supponi che tutti e due si annullino in un punto. Una coordinata è $0$, diciamo $x = 0$. Allora il secondo polinomio è $yz$, quindi un'altra coordinata è $0$ anche lei, e il punto appartiene a un asse. Gli altri casi sono analoghi per simmetria.
:::

::: solution exr:vdim-sl
Il gruppo è l'insieme degli zeri della funzione $\det - 1$ su $\mathbb{A}^{n^2}$. Questa funzione non è $0$, poiché il suo valore nella matrice nulla è $-1$. Il suo insieme degli zeri contiene la matrice identità, quindi non è vuoto. Per il @thm:vdim-hypersurface ha dimensione pura $n^2 - 1$.
:::

::: solution exr:vdim-conics
Sia $S_2$ lo spazio delle forme di grado $2$ in $x, y, z$. La sua dimensione è $6$. Siano $p \ne q$ i punti dati. Fissa i vettori di coordinate di $p$ e $q$. Allora le applicazioni $F \mapsto F(p)$ e $F \mapsto F(q)$ sono applicazioni lineari $S_2 \to k$. Quindi la condizione $F(p) = F(q) = 0$ definisce un sottospazio lineare $W$ di $S_2$.

Le due applicazioni sono linearmente indipendenti. Per una forma lineare $L$ con $L(p) = 0$ e $L(q) \ne 0$, la forma $L^2$ è $0$ in $p$ e non in $q$. Lo stesso vale con $p$ e $q$ scambiati. Quindi $\dim W = 6 - 2 = 4$, e le coniche per $p$ e $q$ formano un sottospazio lineare di dimensione $3$.
:::

::: solution exr:vdim-cusp
L'anello $k[C] = k[x, y]/(y^2 - x^3)$ è generato da $1$ e $y$ come modulo su $k[x]$, poiché $y^2 = x^3$. È generato da $1, x, x^2$ su $k[y]$, poiché $x^3 = y^2$. L'insieme $C$ e la retta sono affini, quindi tutte e due le applicazioni sono finite.

Per l'applicazione $x$, la fibra sopra $0$ è data da $y^2 = 0$ e ha un punto. La fibra sopra $1$ è data da $y^2 = 1$. Ha due punti se $\operatorname{char} k \ne 2$, e un punto se $\operatorname{char} k = 2$. Per l'applicazione $y$, la fibra sopra $0$ ha un punto. La fibra sopra $1$ è data da $x^3 = 1$. Ha tre punti se $\operatorname{char} k \ne 3$, e un punto se $\operatorname{char} k = 3$, poiché allora $x^3 - 1 = (x - 1)^3$.
:::

::: solution exr:vdim-proper-subset
1. Se $Y = \emptyset$, allora $\dim Y = -1 < \dim X$. Altrimenti sia $Z_0 \subsetneq \dots \subsetneq Z_s$ una catena di sottoinsiemi chiusi irriducibili di $Y$ con $s = \dim Y$. Una catena così esiste: la dimensione di ogni componente di $Y$ è un numero finito per il @thm:vdim-trdeg. Gli $Z_i$ sono chiusi in $X$, perché $Y$ è chiuso. Inoltre $Z_s \subseteq Y \subsetneq X$ e $X$ è irriducibile. Quindi $Z_0 \subsetneq \dots \subsetneq Z_s \subsetneq X$ è una catena in $X$ e $\dim X \ge s + 1$.
2. Sia $X = V(xz, yz) \subseteq \mathbb{A}^3$ e sia $Y$ il piano $z = 0$. Allora $Y \ne X$ e $\dim Y = 2 = \dim X$.
:::

::: solution exr:vdim-product
*Riduzione.* Siano $X_i$ e $Y_j$ le componenti di $X$ e $Y$. Gli insiemi $X_i \times Y_j$ sono chiusi e irriducibili e ricoprono $X \times Y$. Quindi $\dim(X \times Y)$ è il massimo tra i numeri $\dim(X_i \times Y_j)$ e possiamo supporre che $X$ e $Y$ siano irriducibili. Gli aperti non vuoti hanno la stessa dimensione, quindi possiamo anche supporre che $X$ e $Y$ siano affini.

*Il grado di trascendenza.* Sia $r = \dim X$ e $s = \dim Y$. Per A5, @thm:aclo-degree-invariant, alcuni generatori di $k[X]$ formano una base di trascendenza $u_1, \dots, u_r$ di $k(X)$ su $k$. Allo stesso modo prendi $v_1, \dots, v_s \in k[Y]$. Consideriamo tutti questi elementi come funzioni su $X \times Y$. Il campo $k(X \times Y)$ è generato da $k[X]$ e $k[Y]$. I loro elementi sono algebrici su $k(u_1, \dots, u_r)$ e su $k(v_1, \dots, v_s)$. Quindi $k(X \times Y)$ è algebrico su $k(u_1, \dots, u_r, v_1, \dots, v_s)$.

*Indipendenza.* Sia $P(u, v) = 0$ su $X \times Y$ per un polinomio $P = \sum_\alpha c_\alpha(v)u^\alpha$ su $k$. Fissa $q \in Y$. La funzione $\sum_\alpha c_\alpha(v(q))u^\alpha$ è $0$ su $X$, e le $u_i$ sono algebricamente indipendenti su $k$. Quindi $c_\alpha(v(q)) = 0$ per ogni $\alpha$. Questo vale per ogni $q$. Quindi $c_\alpha(v) = 0$ in $k[Y]$, e il polinomio $c_\alpha$ è $0$, poiché le $v_j$ sono algebricamente indipendenti. Perciò $P = 0$. Così le $r + s$ funzioni formano una base di trascendenza, e $\dim(X \times Y) = r + s$ per il @thm:vdim-trdeg.
:::

::: solution exr:vdim-curve-finite
Sia $q \in Y$. La fibra $\varphi^{-1}(q)$ è chiusa in $X$ e non coincide con $X$, poiché $\varphi$ non è costante. Quindi la sua dimensione è minore di $1$ per l'@exr:vdim-proper-subset, ed è un insieme finito. Per la @prop:vdim-finite-fibres il morfismo $\varphi$ è finito. Per la @prop:vdim-finite la sua immagine è chiusa e ha dimensione $1$. È irriducibile come immagine di un insieme irriducibile.
:::

::: solution exr:vdim-plane-to-line
Sia $\varphi : \mathbb{P}^n \to \mathbb{P}^1$ un morfismo non costante. La sua immagine è chiusa in $\mathbb{P}^1$ (@cor:mrat-image), irriducibile e non è un punto. Quindi è $\mathbb{P}^1$. Scegli due punti distinti $q$ e $q'$ di $\mathbb{P}^1$, una componente $Z$ di $\varphi^{-1}(q)$ e una componente $Z'$ di $\varphi^{-1}(q')$. Per il @thm:vdim-fibres tutte e due hanno dimensione almeno $n - 1$. Poiché $2(n - 1) \ge n$ per $n \ge 2$, gli insiemi $Z$ e $Z'$ hanno un punto comune per il @thm:vdim-intersection. Ma fibre diverse sono disgiunte, una contraddizione.
:::

::: solution exr:vdim-two-surfaces
1. I piani $x = y = 0$ e $z = w = 0$ in $\mathbb{A}^4$ hanno in comune solo l'origine. Il teorema dà il limite $2 + 2 - 4 = 0$ per la dimensione, quindi qui si ha un'uguaglianza.
2. Se $x = y = 0$ oppure $z = w = 0$, allora $xw - yz = 0$. Quindi tutti e due i piani appartengono a $Q$. Se il limite del teorema fosse valido con $Q$ di dimensione $3$ al posto di $\mathbb{A}^4$, ogni componente dell'intersezione avrebbe dimensione almeno $2 + 2 - 3 = 1$. Ma l'intersezione è un singolo punto. La dimostrazione non funziona perché la diagonale di $Q$ non è data da tre equazioni in $Q \times Q$ vicino all'origine.
:::

::: solution exr:vdim-codimension-one
Siano $X_1, \dots, X_l$ le componenti di $X$. Fissa $i$. Poiché $X_i \ne \mathbb{P}^n$, esiste una forma non nulla in $I(X_i)$. L'ideale $I(X_i)$ è primo, quindi contiene un fattore irriducibile $F_i$ di questa forma, e $F_i$ è una forma come fattore di una forma. Per la fattorizzazione unica l'ideale $(F_i)$ è primo. Quindi $V(F_i)$ è irriducibile con ideale $(F_i)$ e per il @thm:vdim-hypersurface la sua dimensione è $n - 1$. Il sottoinsieme chiuso $X_i$ di $V(F_i)$ ha la stessa dimensione. Quindi $X_i = V(F_i)$ per l'@exr:vdim-proper-subset, e $I(X_i) = (F_i)$.

Le componenti sono diverse, quindi nessun $F_i$ è un multiplo costante di un altro. Sia $F = F_1 \cdots F_l$. Allora $X = V(F)$ è un'ipersuperficie. Un polinomio appartiene a $I(X) = I(X_1) \cap \dots \cap I(X_l)$ esattamente quando ogni $F_i$ lo divide, cioè quando $F$ lo divide. Quindi $I(X) = (F)$.
:::

::: solution exr:vdim-semicontinuous
*Parte 1, riduzione.* Procediamo per induzione su $\dim X$, per tutte le varietà $X$ e tutti i $\varphi$. Per $X = \emptyset$ non c'è nulla da dimostrare. Siano $X_1, \dots, X_l$ le componenti di $X$, e sia $e_i(p)$ il numero $e(p)$ relativo alla restrizione $\varphi_i$ di $\varphi$ a $X_i$. Il numero $e(p)$ è la massima dimensione di un sottoinsieme chiuso irriducibile della fibra che contiene $p$. Ogni sottoinsieme così sta in qualche $X_i$. Quindi $e(p)$ è il massimo degli $e_i(p)$ con $p \in X_i$, e
$$ \{ p \in X : e(p) \ge m \} = \bigcup_{i = 1}^l \{ p \in X_i : e_i(p) \ge m \} . $$
Perciò basta trattare ogni $X_i$, e possiamo supporre che $X$ sia irriducibile. Sostituisci a $Y$ la chiusura di $\varphi(X)$. Questo non cambia le fibre, e ora $\varphi$ è dominante e $Y$ è irriducibile. Sia $r = \dim X$ e $s = \dim Y$.

*Parte 1, $X$ irriducibile.* Se $m \le r - s$, allora l'insieme è $X$ per la parte 1 del @thm:vdim-fibres. Sia $m > r - s$ e sia $V \subseteq Y$ l'insieme aperto della parte 2 di quel teorema. Se $\varphi(p) \in V$, allora $e(p) = r - s < m$. Quindi l'insieme è contenuto in $X' = \varphi^{-1}(Y \setminus V)$. Questo è un sottoinsieme chiuso di $X$ e non coincide con tutto $X$, quindi $\dim X' < r$. Per $p \in X'$ tutta la fibra per $p$ è contenuta in $X'$, quindi $e(p)$ è lo stesso numero per $\varphi : X' \to Y$. Per induzione l'insieme è chiuso in $X'$, e quindi in $X$.

*Parte 2.* Per $m \ge 0$ la dimensione di $\varphi^{-1}(q)$ è almeno $m$ esattamente quando $q = \varphi(p)$ per un punto $p$ con $e(p) \ge m$. Quindi l'insieme nella parte 2 è l'immagine dell'insieme chiuso della parte 1, ed è chiuso per ipotesi. Se $X$ è proiettiva, allora ogni sottoinsieme chiuso di $X$ è una varietà proiettiva, e la sua immagine è chiusa (@cor:mrat-image).
:::

::: solution exr:vdim-nilpotent
*Equazioni.* Una matrice $A$ è nilpotente esattamente quando il suo polinomio caratteristico è $T^n$, cioè quando tutti i suoi autovalori sono $0$. Quindi $N$ è l'insieme degli zeri comuni degli $n$ coefficienti di $T^{n - 1}, \dots, 1$ in $\det(T - A)$. Sono polinomi negli elementi di $A$. Quindi $N$ è chiuso, contiene la matrice nulla e ogni sua componente ha dimensione almeno $n^2 - n$ per il @cor:vdim-many-equations.

*Parametri.* Sia $U$ lo spazio delle matrici strettamente triangolari superiori. Ha dimensione $n(n - 1)/2$. Una matrice nilpotente ha forma triangolare con autovalori $0$ sulla diagonale. Quindi il morfismo
$$ \psi : \mathrm{GL}_n(k) \times U \to N , \qquad (g, u) \mapsto gug^{-1} $$
è suriettivo. Il suo dominio è irriducibile, come sottoinsieme aperto di uno spazio affine. Quindi $N$ è irriducibile.

*Le fibre.* Sia $B$ il gruppo delle matrici triangolari superiori invertibili. È aperto in uno spazio di dimensione $n(n + 1)/2$. Se $\psi(g, u) = A$, allora anche $\psi(gb, b^{-1}ub) = A$ per $b \in B$, e $b^{-1}ub \in U$. L'applicazione $B \to \psi^{-1}(A)$, $b \mapsto (gb, b^{-1}ub)$, è un isomorfismo su un sottoinsieme chiuso della fibra: l'immagine è l'insieme di tutti gli $(h, v)$ in $\mathrm{GL}_n(k) \times U$ con $g^{-1}h \in B$ e $v = h^{-1}Ah$. Quindi ogni fibra ha dimensione almeno $n(n + 1)/2$. Per la parte 2 del @thm:vdim-fibres qualche fibra ha dimensione $n^2 + n(n - 1)/2 - \dim N$. Quindi
$$ \dim N \le n^2 + \frac{n(n - 1)}2 - \frac{n(n + 1)}2 = n^2 - n . $$
Insieme alla prima limitazione ottieni $\dim N = n^2 - n$.
:::

::: solution exr:vdim-linear-subspace
Abbiamo bisogno di questa osservazione: per un numero finito di varietà proiettive non vuote $Z_1, \dots, Z_l$ esiste una forma lineare che non si annulla su nessuna di esse. Le forme lineari che si annullano su $Z_i$ formano un sottospazio lineare proprio di $S_1$. Poiché $k$ è infinito, $S_1$ non è l'unione di un numero finito di sottospazi propri.

1. Sia $L_0$ una forma lineare che non si annulla su nessuna componente di $X$. Per il @thm:vdim-hypersurface ogni componente di $X \cap V(L_0)$ ha dimensione al più $r - 1$. Ripeti con una forma $L_1$ che non si annulli su nessuna componente di $X \cap V(L_0)$, e così via. Dopo $r + 1$ passi non resta nulla, quindi $X \cap V(L_0, \dots, L_r) = \emptyset$. Il sottospazio lineare $\Lambda = V(L_0, \dots, L_r)$ ha dimensione almeno $n - r - 1$. Per la parte 2 la sua dimensione è minore di $n - r$, poiché non incontra $X$. Quindi è $n - r - 1$.
2. Sia $\Lambda$ un sottospazio lineare di dimensione $s \ge n - r$ e sia $X_1$ una componente di $X$ di dimensione $r$. Allora $r + s \ge n$, quindi per il @thm:vdim-intersection $X_1 \cap \Lambda \ne \emptyset$.
3. Sia $M = \mathbb{A}^{(r + 1)(n + 1)}$. L'insieme $Z$ di tutti gli $(x, (L_0, \dots, L_r))$ in $X \times M$ con $L_0(x) = \dots = L_r(x) = 0$ è chiuso, poiché queste equazioni sono omogenee in $x$ e polinomiali nei coefficienti delle $L_i$ (@prop:mrat-product). Per il @thm:mrat-complete l'immagine di $Z$ in $M$ è chiusa. L'immagine è formata dagli elenchi che hanno uno zero comune in $X$. Quindi gli altri elenchi formano un insieme aperto, e non è vuoto per la parte 1.
:::

::: solution exr:vdim-two-quadrics
*Le quadriche per $C$.* Sia $S_2$ lo spazio delle forme quadratiche in $x, y, z, w$, di dimensione $10$. Sostituisci $x = s^3$, $y = s^2t$, $z = st^2$, $w = t^3$. Si ottiene così un'applicazione lineare da $S_2$ allo spazio delle forme binarie di grado $6$, di dimensione $7$. L'applicazione è suriettiva, poiché ogni monomio $s^{6 - i}t^i$ è prodotto di due dei quattro monomi. Quindi le forme quadratiche che si annullano su $C$ formano uno spazio di dimensione $3$. Le tre forme @eq:vdim-three-quadrics sono linearmente indipendenti e stanno in questo spazio, quindi formano una base. A meno di segni sono i minori $2 \times 2$ della matrice con righe $\ell = (x, y, z)$ e $\ell' = (y, z, w)$. Sviluppa un determinante lungo la sua prima riga. Vediamo che le forme per $C$ sono esattamente i determinanti $Q_c = \det(c, \ell, \ell')$ con le righe $c \in k^3$, $\ell$ e $\ell'$, e che $c \mapsto Q_c$ è lineare e biiettiva.

*Due di essi.* Sia $C = V(Q_c, Q_{c'})$. Se $c$ e $c'$ sono linearmente dipendenti, allora l'insieme degli zeri di $Q_c$ e $Q_{c'}$ contiene una superficie quadrica oppure è $\mathbb{P}^3$. La sua dimensione è almeno $2$, una contraddizione. Quindi $c$ e $c'$ sono indipendenti. Esiste un vettore $v \in k^3$, $v \ne 0$, tale che $c \cdot v = c' \cdot v = 0$, dove il punto è la somma dei prodotti delle coordinate. Considera le due equazioni lineari
$$ \ell \cdot v = v_1x + v_2y + v_3z = 0 , \qquad \ell' \cdot v = v_1y + v_2z + v_3w = 0 $$
in $\mathbb{P}^3$. I loro zeri comuni contengono una retta $\Lambda$. In un punto di $\Lambda$ i tre vettori $c, \ell, \ell'$ stanno nel piano di tutti gli $a \in k^3$ con $a \cdot v = 0$. Quindi sono linearmente dipendenti, e $Q_c = 0$ in quel punto. Allo stesso modo $Q_{c'} = 0$. Perciò $\Lambda \subseteq V(Q_c, Q_{c'}) = C$.

Ma $C$ non contiene alcuna retta. Un piano incontra $C$ in al più tre punti (@ex:pvar-planes-cubic). Un piano che contiene $\Lambda$ avrebbe infiniti punti comuni con $C$. Questa contraddizione dimostra che due forme quadratiche non hanno mai $C$ come insieme degli zeri comuni.
:::

::: solution exr:vdim-lang-weil
La parte 2 usa il teorema di Lang e Weil, che è citato nella @sec:vdim-computing e non è dimostrato in questo libro. Le parti 1 e 3 sono dimostrazioni complete.

1. Sia $X$ l'insieme degli zeri di $f_1, \dots, f_h \in \mathbb{F}_q[x_1, \dots, x_n]$ e sia $A = \mathbb{F}_q[x_1, \dots, x_n]/(f_1, \dots, f_h)$. Poiché $X \ne \emptyset$, si ha $A \ne 0$. Per la normalizzazione di Noether sul campo $\mathbb{F}_q$ (A7, @prop:nlst-finite-field-normalization) esistono $y_1, \dots, y_d \in A$ algebricamente indipendenti su $\mathbb{F}_q$ tali che $A$ sia finito su $\mathbb{F}_q[y_1, \dots, y_d]$. Passa ora da $\mathbb{F}_q$ a $k$. L'anello $A_k = k[x_1, \dots, x_n]/(f_1, \dots, f_h)$ è finito su $k[y_1, \dots, y_d]$ e gli $y_i$ restano algebricamente indipendenti: una base di $A$ su $\mathbb{F}_q$ è una base di $A_k$ su $k$. Quindi $\dim A_k = d$ (A7, @cor:nlst-polynomial-dimension). Gli anelli $A_k$ e $k[X]$ differiscono solo per elementi nilpotenti, quindi hanno gli stessi ideali primi, e $d = r$. Ogni coordinata $x_i$ soddisfa un'equazione monica di un certo grado $d_i$ con coefficienti in $\mathbb{F}_q[y_1, \dots, y_r]$. Un punto di $X(\mathbb{F}_{q^m})$ ha valori di $y_1, \dots, y_r$ in $\mathbb{F}_{q^m}$, quindi ci sono al più $q^{mr}$ elenchi di valori. Per ogni elenco ci sono al più $c = d_1 \cdots d_n$ punti. Quindi $\lvert X(\mathbb{F}_{q^m}) \rvert \le c\, q^{mr}$.
2. Siano $X_1, \dots, X_l$ le componenti di dimensione $r$ e $X_{l + 1}, \dots, X_t$ le altre. Un punto di $X$ che non è contato esattamente una volta in $\sum_{i \le l} \lvert X_i(\mathbb{F}_{q^m}) \rvert$ appartiene a qualche $X_i \cap X_j$ con $i < j \le l$ o a qualche $X_j$ con $j > l$. Tutti questi insiemi sono insiemi degli zeri di polinomi su $\mathbb{F}_q$ e le loro dimensioni sono al più $r - 1$. Per la parte 1 hanno in totale al più $c_1q^{m(r - 1)}$ punti, per una costante $c_1$. Un punto è contato al più $l$ volte, quindi
$$ \Bigl\lvert \, \lvert X(\mathbb{F}_{q^m}) \rvert - \sum_{i \le l} \lvert X_i(\mathbb{F}_{q^m}) \rvert \, \Bigr\rvert \le l\,c_1q^{m(r - 1)} . $$
Ogni $X_i$ con $i \le l$ è irriducibile su $k$. Per il teorema di Lang e Weil $\lvert X_i(\mathbb{F}_{q^m}) \rvert$ differisce da $q^{mr}$ al più di una costante per $q^{m(r - 1/2)}$. Somma queste $l$ disuguaglianze e quella precedente.
3. Un punto $(a, b) \ne (0, 0)$ con $a^2 = -b^2$ ha $b \ne 0$ e $(a/b)^2 = -1$. Il gruppo $\mathbb{F}_{3^m}^\times$ è ciclico di ordine $3^m - 1$, quindi contiene un elemento di ordine $4$ esattamente quando $4$ divide $3^m - 1$, cioè quando $m$ è pari. Per $m$ dispari c'è un solo punto. Per $m$ pari l'insieme è costituito dalle due rette $x = iy$ e $x = -iy$ con $i^2 = -1$, quindi ha $2 \cdot 3^m - 1$ punti. Qui $r = 1$ e il numero di punti differisce da $3^m$ di $3^m - 1$ in tutti e due i casi. Questo non è al più $c \cdot 3^{m/2}$ per $m$ grande. La varietà è irriducibile su $\mathbb{F}_3$, ma non su $k$. Le due componenti non sono insiemi degli zeri di polinomi su $\mathbb{F}_3$, quindi nemmeno la parte 2 si applica.
:::

::: solution exr:vdim-n-hypersurfaces
La dimostrazione è completa. Segue l'idea di Eisenbud e Evans: si lavora con una forma alla volta e così l'insieme cattivo si riduce.

1. Possiamo scegliere le coordinate in modo che $p = [0 : \dots : 0 : 1] \in X$, poiché $X \ne \emptyset$. Poni $S' = k[x_0, \dots, x_{n - 1}]$ e $S = S'[x_n]$. L'insieme $C_B$ è formato da $p$ e da tutti i punti le cui prime $n$ coordinate danno un punto di $B$. Per $B = \mathbb{P}^{n - 1}$ si ha $C_B = \mathbb{P}^n$ e $\dim B + 1 = n$. Quindi l'enunciato per questa $B$ è il teorema.
2. Sia $B$ irriducibile e sia $P \subseteq S'$ il suo ideale primo. Una forma $h \in S$ è un polinomio in $x_n$ a coefficienti in $S'$. Scrivi $\bar{h}$ per lo stesso polinomio con coefficienti nel dominio $S'/P$. Se $\bar{h} = 0$ per ogni forma $h \in I(X)$, allora $C_B \subseteq X$, e $g = 0$ e $B' = \emptyset$ vanno bene. Altrimenti scegli una forma $g \in I(X)$ con $\bar{g} \ne 0$ tale che il grado $e$ di $\bar{g}$ in $x_n$ sia il più piccolo possibile. Sia $\rho \in S'$ una forma la cui classe è il coefficiente direttore di $\bar{g}$, quindi $\rho \notin P$. Sia $h \in I(X)$ una forma. La divisione con resto dà, per un opportuno $N$,
$$ \bar\rho^N\bar{h} = u\,\bar{g} + v , \qquad u, v \in (S'/P)[x_n] , \quad \deg v < e . $$
Possiamo prendere $u$ e $v$ omogenee. Solleva $u$ a una forma in $S$. Allora $v$ è la classe della forma $\rho^Nh - ug$, che appartiene a $I(X)$. Per la scelta di $e$ ottieni $v = 0$. Sia $x \ne p$ un punto di $C_B$ con $\rho(x) \ne 0$ e $g(x) = 0$. I polinomi in $P$ si annullano in $x$, quindi possiamo calcolare con classi, e $\rho(x)^Nh(x) = u(x)g(x) = 0$. Quindi $h(x) = 0$ per ogni forma $h \in I(X)$, e $x \in X$. Quindi $g$ basta fuori da $C_{B'}$ con $B' = B \cap V(\rho)$.
3. Dimostriamo l'enunciato per induzione su $d = \dim B$. Per $d = -1$ si ha $C_B = \{ p \} \subseteq X$, e nessuna forma è necessaria. Sia $d \ge 0$ e siano $B_1, \dots, B_l$ le componenti di $B$. Il passo 2 dà una forma $g_i \in I(X)$ e una forma $\rho_i \in S'$ per ogni $B_i$, dove $\rho_i = 1$ se $g_i = 0$. Per ogni $i$ scegli una forma $h_i \in S'$ che si annulla su tutte le $B_j$ con $j \ne i$, ma non su $B_i$. Esiste, poiché $B_j \not\supseteq B_i$. Prendi un prodotto di una forma per ogni $j$. Scegli una forma lineare $L \in S'$ che non si annulla su nessuna $B_i$. Ora poni
$$ g = \sum_{i = 1}^l L^{m_i}h_ig_i , $$
dove i numeri $m_i \ge 0$ rendono tutti i termini non nulli forme dello stesso grado. Allora $g \in I(X)$. Su $C_{B_i}$ resta solo il termine con indice $i$.

Sia $B' = \bigcup_i B_i \cap V(\rho_ih_iL)$. Questo è un insieme chiuso. L'ideale di $B_i$ è primo e non contiene nessuno tra $\rho_i$, $h_i$, $L$. Quindi $B_i \cap V(\rho_ih_iL) \ne B_i$ e $\dim B' \le d - 1$. Per induzione esistono $d$ forme in $I(X)$ i cui zeri comuni in $C_{B'}$ sono i punti di $X \cap C_{B'}$ (si aggiunge la forma $0$ se ce ne sono meno di quante ne servano). Insieme a $g$ si hanno così $d + 1$ forme in $I(X)$. Sia $x \in C_B$ uno zero comune di queste forme. Se $x = p$ oppure $x \in C_{B'}$, allora $x \in X$. Altrimenti $\pi(x)$ appartiene a qualche $B_i$ e non a $V(\rho_ih_iL)$. Allora $0 = g(x) = L(x)^{m_i}h_i(x)g_i(x)$ dà $g_i(x) = 0$ e $x \in X$ per il passo 2. Questo dimostra l'enunciato.
:::

::: solution exr:vdim-monomials
1. Il programma dell'@alg:vdim-monomial e un elenco di tutti i punti danno questa tabella.

| $n$ | $\dim P_n$ | $q = 2$ | $q = 3$ | $q = 5$ |
| --- | --- | --- | --- | --- |
| 2 | 1 | 3 | 5 | 9 |
| 3 | 2 | 5 | 11 | 29 |
| 4 | 2 | 8 | 21 | 65 |
| 5 | 3 | 13 | 43 | 181 |
| 6 | 3 | 21 | 85 | 441 |

2. Un punto sta in $P_n$ esattamente quando nessuna coppia di coordinate vicine è composta da due valori tutti e due diversi da $0$. Se $x_n = 0$, allora le prime $n - 1$ coordinate formano un punto qualsiasi di $P_{n - 1}$. Se $x_n \ne 0$, ci sono $q - 1$ valori possibili per $x_n$, poi $x_{n - 1} = 0$, e le prime $n - 2$ coordinate formano un punto qualsiasi di $P_{n - 2}$. Quindi
$$ N_n(q) = N_{n - 1}(q) + (q - 1)N_{n - 2}(q) , \qquad N_0 = 1 , \quad N_1 = q , $$
dove $P_1 = \mathbb{A}^1$ e $P_0$ è un punto. Questo dà
$$ \begin{aligned} N_2 &= 2q - 1 , & N_3 &= q^2 + q - 1 , & N_4 &= 3q^2 - 2q , \\ N_5 &= q^3 + 3q^2 - 4q + 1 , & N_6 &= 4q^3 - 2q^2 - 2q + 1 . \end{aligned} $$
I valori per $q = 2, 3, 5$ coincidono con la tabella. Il grado di $N_n$ è $\dim P_n$. Il coefficiente direttore è il numero delle componenti di dimensione massima, cioè degli insiemi di $\dim P_n$ variabili senza elementi vicini. Per $n = 4$ questi sono $\{ x_1, x_3 \}$, $\{ x_1, x_4 \}$ e $\{ x_2, x_4 \}$. Questo è coerente con la parte 2 dell'@exr:vdim-lang-weil.
:::

::: solution exr:vdim-lean
```lean
import Mathlib.Topology.KrullDimension

example {X : Type*} [TopologicalSpace X] (Y : Set X) :
    topologicalKrullDim Y ≤ topologicalKrullDim X :=
  Topology.IsInducing.topologicalKrullDim_le Topology.IsInducing.subtypeVal
```

L'inclusione `Subtype.val : Y → X` induce la topologia di `Y`. Il lemma manda un sottoinsieme chiuso irriducibile di `Y` nella sua chiusura in `X`. Questa applicazione conserva le inclusioni strette, come nella dimostrazione del @thm:vdim-trdeg, quindi una catena in `Y` dà una catena della stessa lunghezza in `X`.
:::
