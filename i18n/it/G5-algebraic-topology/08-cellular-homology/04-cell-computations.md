---
title: Calcoli
source: content/G5-algebraic-topology/08-cellular-homology/04-cell-computations.md
source_hash: "754fa7cf"
translator: agent
reviewed_by: ""
---

La formula del bordo trasforma ogni calcolo in un conteggio di controimmagini con segni. Un solo strumento fa la maggior parte del lavoro. Sia $f \colon S^n \to S^n$ e sia $g$ un omeomorfismo di $S^n$ tale che $f \circ g = f$. Se $x$ è una controimmagine isolata di un punto, lo è anche $g(x)$. Intorno a $g(x)$ l'applicazione $f$ coincide con $f \circ g^{-1}$, e $g^{-1}$ manda il gruppo locale in $g(x)$ nel gruppo locale in $x$ con il suo grado locale. Questo grado locale è $\deg g^{-1} = \deg g$, per il @lem:cell-local-sum, poiché un omeomorfismo ricopre ogni punto una sola volta. Quindi
$$ \deg f |_{g(x)} = \deg g \cdot \deg f |_{x} . $$ {#eq:cell-symmetric}
In parole, una simmetria di grado $1$ copia il grado locale, mentre una simmetria di grado $-1$ ne cambia il segno.

## Spazi proiettivi

Per la @prop:cw-projective, $\mathbb{R}P^n$ ha una $e_k$-cella in ogni dimensione $0 \le k \le n$, e l'applicazione di attaccamento di $e_k$ è l'applicazione quoziente $\varphi \colon S^{k-1} \to \mathbb{R}P^{k-1}$. Quindi $C^{\mathrm{CW}}_k(\mathbb{R}P^n) = \mathbb{Z}$ per $0 \le k \le n$, e ogni $d_k$ è una moltiplicazione per un intero.

::: proposition prop:cell-rpn (Spazi proiettivi reali) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
Il bordo cellulare $d_k \colon C^{\mathrm{CW}}_k(\mathbb{R}P^n) \to C^{\mathrm{CW}}_{k-1}(\mathbb{R}P^n)$ è la moltiplicazione per $\pm (1 + (-1)^k)$, cioè per $0$ se $k$ è dispari e per $\pm 2$ se $k$ è pari. Quindi
$$ H_k(\mathbb{R}P^n) \cong \begin{cases} \mathbb{Z} & k = 0, \text{ oppure } k = n \text{ dispari}, \\ \mathbb{Z}/2 & k \text{ dispari}, \ 0 < k < n, \\ 0 & \text{altrimenti}. \end{cases} $$
:::

::: proof
Per $k = 1$, la $1$-cella è un laccio in un unico vertice, quindi $d_1 = 0$ per la parte 2 del @thm:cell-boundary-formula. Sia $k \ge 2$ e sia $f = q \circ \varphi \colon S^{k-1} \to \mathbb{R}P^{k-1} / \mathbb{R}P^{k-2} \cong S^{k-1}$. L'applicazione $\varphi$ manda $x$ e $-x$ sulla stessa retta, quindi $f \circ a = f$, dove $a$ è l'applicazione antipodale di $S^{k-1}$. Un punto $y$ della cella aperta $e_{k-1}$ ha due controimmagini $x$ e $-x$, una in ogni emisfero aperto $x_{k-1} > 0$ e $x_{k-1} < 0$.

Sull'emisfero superiore aperto, $\varphi$ è un omeomorfismo sulla cella aperta $e_{k-1}$, per la dimostrazione della @prop:cw-projective. Inoltre $q$ manda la cella aperta omeomorficamente sulla sfera meno il punto in cui è contratto il resto. Quindi $f$ manda un intorno di $x$ omeomorficamente su un intorno di $y$, e $\deg f |_x = \varepsilon = \pm 1$. Per l'@eq:cell-symmetric e la parte 1 della @prop:cell-antipodal, $\deg f |_{-x} = \deg a \cdot \varepsilon = (-1)^k \varepsilon$. Quindi $d_k = \deg f = \varepsilon (1 + (-1)^k)$ per il @lem:cell-local-sum e il @thm:cell-boundary-formula. Per $k \ge 3$ dispari c'è una via più breve: $d_{k-1} d_k = 0$ e $d_{k-1} = \pm 2$ è iniettiva, quindi $d_k = 0$.

Il complesso cellulare è
$$ 0 \to \mathbb{Z} \xrightarrow{d_n} \cdots \xrightarrow{0} \mathbb{Z} \xrightarrow{\pm 2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{\pm 2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \to 0 , $$
con $d_k = 0$ per $k$ dispari. Per $0 < k < n$ dispari, $\ker d_k = \mathbb{Z}$ e $\operatorname{im} d_{k+1} = 2 \mathbb{Z}$, da cui $\mathbb{Z}/2$. Per $0 < k \le n$ pari, $\ker d_k = 0$. Per $k = n$ dispari, $\ker d_n = \mathbb{Z}$ e dal grado superiore non arriva niente. E $H_0 = \mathbb{Z}$, poiché $d_1 = 0$. Il @thm:cell-cellular-singular dà i gruppi singolari.
:::

La @fig:cell-rpn-boundary mostra le due controimmagini per $k = 2$ e $k = 3$. Per $k = 3$ l'applicazione antipodale di $S^2$ ha grado $-1$, quindi i due emisferi ricoprono la $e_2$-cella con segni opposti e si cancellano. Per $k = 2$ l'applicazione antipodale di $S^1$ è una rotazione, e la circonferenza di bordo del disco percorre due volte $\mathbb{R}P^1$ nello stesso verso. Questa è la parola $a a$ della @fig:cw-rp2.

::: figure fig:cell-rpn-boundary {fig=g5-cell-rpn-boundary width=0.9}
L'applicazione di attaccamento della $k$-cella di $\mathbb{R}P^n$ vista sui due emisferi. (a) Per $k = 2$, tutte e due le metà della circonferenza $S^1$ percorrono una volta $\mathbb{R}P^1$ nello stesso verso, e $d_2 = 2$. (b) Per $k = 3$, i due emisferi di $S^2$ vanno sulla $2$-cella, e l'applicazione antipodale, di grado $-1$, li mette in corrispondenza con orientamenti opposti, quindi $d_3 = 1 - 1 = 0$.
:::

Quindi $\mathbb{R}P^5$ ha omologia $\mathbb{Z}$, $\mathbb{Z}/2$, $0$, $\mathbb{Z}/2$, $0$, $\mathbb{Z}$, e $\mathbb{R}P^4$ ha $\mathbb{Z}$, $\mathbb{Z}/2$, $0$, $\mathbb{Z}/2$, $0$. Il gruppo superiore $H_n(\mathbb{R}P^n)$ è $\mathbb{Z}$ per $n$ dispari e $0$ per $n$ pari. Il Capitolo 11 legge questo come orientabilità: $\mathbb{R}P^n$ è orientabile esattamente quando $n$ è dispari.

::: proposition prop:cell-cpn (Spazi proiettivi complessi) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
$H_k(\mathbb{C}P^n) \cong \mathbb{Z}$ per $k = 0, 2, \ldots, 2n$, e $H_k(\mathbb{C}P^n) = 0$ per tutti gli altri $k$.
:::

::: proof
Per la @prop:cw-projective, $\mathbb{C}P^n$ ha una cella in ogni dimensione pari $0, 2, \ldots, 2n$ e nessuna in dimensione dispari. Ogni $d_k$ parte da un gruppo nullo o ci arriva, quindi tutti i bordi sono $0$ e $H^{\mathrm{CW}}_k = C^{\mathrm{CW}}_k$. Poi usa il @thm:cell-cellular-singular.
:::

Questa dimostrazione non guarda nessuna applicazione di attaccamento. Le catene singolari non avrebbero dato $H_k(\mathbb{C}P^n)$ così in fretta, e perfino il complesso simpliciale di $\mathbb{C}P^2$ con il minor numero di vertici ne ha $9$, con $36$ $4$-simplessi. Il pacchetto `cellular` costruisce tutte e due le famiglie di complessi.

::: algorithm alg:cell-projective (I complessi cellulari degli spazi proiettivi)
1. In ingresso: $n \ge 1$ e il campo $\mathbb{R}$ oppure $\mathbb{C}$
2. per $\mathbb{R}$: poni $c_k = 1$ per $0 \le k \le n$, e sia $D_k$ la matrice $1 \times 1$ $(1 + (-1)^k)$ per $1 \le k \le n$
3. per $\mathbb{C}$: poni $c_k = 1$ per $k$ pari con $0 \le k \le 2n$ e $c_k = 0$ per $k$ dispari, e sia ogni $D_k$ la matrice vuota o nulla di dimensione $c_{k-1} \times c_k$
4. restituisci l'omologia del complesso $(c, D)$ con l'@alg:shom-homology
:::

Le funzioni `RPn` e `CPn` di `examples/G5/cellular/cellular.go` seguono l'@alg:cell-projective, e `Homology` chiama la forma normale di Smith del Capitolo 6. I test verificano l'omologia di $\mathbb{R}P^3$, $\mathbb{R}P^4$, $\mathbb{R}P^5$ e $\mathbb{C}P^3$ con la @prop:cell-rpn e la @prop:cell-cpn. Verificano anche che $\chi$ calcolata con le celle di $\mathbb{R}P^n$ e $\mathbb{C}P^n$ sia giusta per $n \le 10$.

## Spazi lenticolari

Sia $L$ lo spazio lenticolare della @prop:cw-lens, lo spazio delle orbite dell'azione di $\mathbb{Z}/m$ su $S^{2n-1} \subseteq \mathbb{C}^n$ data da $g(z) = (\zeta^{r_1} z_1, \ldots, \zeta^{r_n} z_n)$, con $\zeta = e^{2 \pi i / m}$ e ogni $r_i$ primo con $m$. Ha una cella in ogni dimensione $0, 1, \ldots, 2n - 1$, e $L(m, r)$ è il caso $n = 2$, $r_1 = 1$, $r_2 = r$. La $(2k - 2)$-cella è l'insieme delle orbite $\pi(z)$ con $z_j = 0$ per $j > k$ e $z_k$ reale e positivo. L'orbita di una semiretta $z_k > 0$ con $g$ è fatta di $m$ semirette, poiché $r_k$ è primo con $m$.

Quindi la $(2k - 1)$-cella aperta è $\pi(W)$, dove $W$ è l'insieme dei punti di $S^{2k-1}$ con $0 < \arg z_k < 2 \pi / m$. Due punti di $W$ nella stessa orbita differiscono per $g^j$ con $j r_k \equiv 0 \pmod m$, quindi $g^j$ è l'identità. Così $\pi$ manda $W$ omeomorficamente sulla cella aperta, e $g^0 W, \ldots, g^{m-1} W$ sono disgiunti.

La $2k$-cella è attaccata con l'applicazione quoziente $\pi \colon S^{2k-1} \to \pi(S^{2k-1})$ (@prop:cw-lens). Contrai in un punto il complementare della $(2k - 1)$-cella aperta e chiama $f$ la composizione. Un punto $y$ della cella aperta ha $m$ controimmagini, una in ogni insieme $g^j W$. Ogni applicazione $g^j$ è omotopa all'identità, con $t \mapsto (e^{2 \pi i t j r_1 / m} z_1, \ldots, e^{2 \pi i t j r_k / m} z_k)$, quindi $\deg g^j = 1$. L'applicazione $f$ manda $W$ omeomorficamente sulla sfera meno il punto in cui è contratto il resto, quindi il suo grado locale nella controimmagine in $W$ è un certo $\varepsilon = \pm 1$. Poiché $f \circ g = f$, l'@eq:cell-symmetric mostra che tutti gli $m$ gradi locali valgono $\varepsilon$. Quindi $d_{2k} = \pm m$ per $1 \le k \le n - 1$.

I bordi dispari $d_{2k-1}$ sono $0$. Per $k = 1$ questa è la parte 2 del @thm:cell-boundary-formula, poiché $L$ ha un solo vertice. Per $k \ge 2$, $d_{2k-2} d_{2k-1} = 0$ e $d_{2k-2} = \pm m$ è iniettiva, quindi $d_{2k-1} = 0$. L'@exr:cell-lens trova lo stesso risultato dai due emisferi della parte 3 della @prop:cw-lens. Quindi il complesso cellulare di $L$ è
$$ 0 \to \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{\pm m} \mathbb{Z} \xrightarrow{0} \cdots \xrightarrow{\pm m} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \to 0 , $$
e $H_k(L)$ è $\mathbb{Z}$ per $k = 0$ e $k = 2n - 1$, $\mathbb{Z}/m$ per $k$ dispari con $0 < k < 2n - 1$, e $0$ altrimenti. Per $L(m, r)$ questo è $\mathbb{Z}$, $\mathbb{Z}/m$, $0$, $\mathbb{Z}$, qualunque sia $r$. L'omologia non distingue $L(5, 1)$ da $L(5, 2)$, benché non abbiano nemmeno lo stesso tipo omotopico. Per $m = 2$ l'elenco è quello di $\mathbb{R}P^{2n-1}$. La funzione `Lens` costruisce questo complesso solo a partire da $m$ e $n$, poiché i bordi non dipendono dagli $r_i$. I test verificano i casi $m = 5$, $n = 2$, che copre ogni $L(5, r)$, e $m = 3$, $n = 3$.

## Superfici chiuse

Sia $w$ una parola di un poligono (@def:cw-polygon-word), con $E$ lettere, e sia $X_w$ la sua superficie. Per la @prop:cw-word-surface, $X_w$ è un complesso CW con $V$ vertici, $E$ lati e una $2$-cella. Chiama una lettera $x$ *attorta* in $w$ se compare due volte con lo stesso esponente, quindi $w$ è orientabile quando nessuna lettera è attorta.

::: proposition prop:cell-surfaces (Superfici chiuse) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
Sia $w$ una parola di un poligono con $E$ lettere, la cui superficie $X_w$ ha $V$ vertici, e sia $e$ la $2$-cella.

1. $d_2(e) = \sum \pm 2 x$, la somma sulle lettere attorte $x$ di $w$, con segno $+$ quando $x$ compare come $x \ldots x$ e $-$ quando compare come $x^{-1} \ldots x^{-1}$.
2. Se $w$ è orientabile, allora $H_2(X_w) \cong \mathbb{Z}$, e la classe $[X_w]$ con $j_2 [X_w] = e$ la genera. Inoltre $H_1(X_w) \cong \mathbb{Z}^{E - V + 1}$.
3. Se $w$ non è orientabile, allora $H_2(X_w) = 0$ e $H_1(X_w) \cong \mathbb{Z}^{E - V} \oplus \mathbb{Z}/2$.

In particolare $H_*(S^2) = (\mathbb{Z}, 0, \mathbb{Z})$, $H_*(M_g) = (\mathbb{Z}, \mathbb{Z}^{2g}, \mathbb{Z})$ e $H_*(N_h) = (\mathbb{Z}, \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2, 0)$.
:::

::: proof
Per la parte 1, applica il @thm:cell-boundary-formula con i gradi locali della @sec:cell-cellular. Un punto interno al lato $x$ ha una controimmagine su ognuno dei due lati del poligono etichettati $x$. In tutti e due, l'applicazione di attaccamento percorre il lato, in avanti per la lettera $x$ e all'indietro per $x^{-1}$. Questo dà i gradi locali $+1$ e $-1$, quindi il coefficiente di $x$ è la somma dei due esponenti. Vale $2$ per una lettera che compare come $x \ldots x$, $-2$ per una che compare come $x^{-1} \ldots x^{-1}$ e $0$ per una lettera non attorta.

Lo $1$-scheletro è un grafo connesso, poiché il bordo del poligono è un unico cammino chiuso che passa per tutti i vertici e i lati. Quindi $H_0 \cong \mathbb{Z}$, e $d_1$ ha rango $V - 1$. Il suo nucleo $K$ ha rango $E - V + 1$. È un addendo diretto di $\mathbb{Z}^E$, poiché $\mathbb{Z}^E / K$ si immerge nel gruppo abeliano libero $\mathbb{Z}^V$.

Se $w$ è orientabile, allora $d_2 = 0$. Quindi $H_2 = \ker d_2 = \mathbb{Z} e$, e l'applicazione iniettiva $j_2$ della dimostrazione del @thm:cell-cellular-singular manda un generatore in $e$. Inoltre $H_1 = K \cong \mathbb{Z}^{E - V + 1}$.

Se $w$ non è orientabile, sia $u = \sum \pm x$ la somma delle sue lettere attorte, con i segni della parte 1. Allora $d_2(e) = 2 u \neq 0$, quindi $\ker d_2 = 0$ e $H_2 = 0$. Poiché $d_1(2 u) = 0$, anche $u \in K$. Il vettore $u$ ha una componente $\pm 1$, quindi $\mathbb{Z}^E / \mathbb{Z} u$ è libero, e lo è anche il suo sottogruppo $K / \mathbb{Z} u$. Quindi $\mathbb{Z} u$ è un addendo diretto di $K$, con un complementare libero di rango $E - V$, e $H_1 = K / 2 \mathbb{Z} u \cong \mathbb{Z}^{E - V} \oplus \mathbb{Z}/2$.

Per l'elenco, $S^2$ è la parola $a a^{-1}$ con $V = 2$ ed $E = 1$, e $M_g$ e $N_h$ hanno $V = 1$ (@sec:svk-surfaces), con $E = 2 g$ ed $E = h$ rispettivamente.
:::

La @fig:cell-genus-two mostra l'ottagono di $M_2$. I suoi otto lati si leggono $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$, e ogni lettera compare una volta in avanti e una volta all'indietro, quindi $d_2 = 0$. Le superfici $M_g$ sono le superfici chiuse orientabili dell'elenco della @sec:svk-surfaces. Su ognuna di esse $[M_g]$ è il generatore di $H_2$ che usiamo per i gradi.

::: figure fig:cell-genus-two {fig=g5-cell-genus-two width=0.9}
La superficie $M_2$ di genere $2$ come complesso CW. (a) L'ottagono con la parola $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$; tutti e otto gli angoli sono un unico vertice. (b) Le celle: un vertice, quattro lacci $a_1, b_1, a_2, b_2$ e una $2$-cella. Ogni laccio è percorso una volta in ognuno dei due versi, quindi $d_2 = 0$, e $H_1 \cong \mathbb{Z}^4$.
:::

Ora possiamo mantenere la promessa della @sec:cell-degree. Sia $X = M_g$ e sia $c \colon X \to X / X^1$ la contrazione dello $1$-scheletro. Il quoziente è il disco con il bordo contratto in un punto, una sfera con il generatore dato da $\iota_2$. Per la @prop:exc-good-pair-quotient e la naturalità della successione della coppia, $c_*$ è la composizione
$$ H_2(X) \xrightarrow{j_2} H_2(X, X^1) \cong \tilde{H}_2(X / X^1) , $$
che manda $[X]$ in $e$ e poi nel generatore. Quindi $c$ ha grado $1$. Allo stesso modo, sia $1 \le h < g$ e strozza gli ultimi $g - h$ manici di $M_g$: contrai i lacci $a_{h+1}, b_{h+1}, \ldots, a_g, b_g$ nel vertice. Il quoziente ha un vertice, $2 h$ lati e una $2$-cella, attaccata lungo la parola di $M_h$, quindi è $M_h$. L'applicazione quoziente manda $e$ in $e$, quindi questa applicazione di contrazione $M_g \to M_h$ ha grado $1$.

## Prodotti di sfere e tori

Per complessi CW finiti $X$ e $Y$, i prodotti $e_\alpha \times e_\beta$ delle celle sono le celle di una struttura CW su $X \times Y$ [@hatcher2002, Teorema A.6]. Le loro applicazioni caratteristiche sono $\Phi_\alpha \times \Phi_\beta$ su $D^p \times D^q \cong D^{p+q}$. La sfera $S^n$ ha le celle $e^0$ e $e^n$, quindi $S^n \times S^m$ ha le quattro celle $e^0$, $e^n \times e^0$, $e^0 \times e^m$ e $e^n \times e^m$.

Per $n, m \ge 1$ tutti i bordi cellulari di $S^n \times S^m$ sono $0$. La cella $e^n \times e^0$ è attaccata con un'applicazione costante nel vertice, che ha grado $0$; per $n = 1$ è $d_1 = 0$. Lo stesso vale per $e^0 \times e^m$. La cella superiore può incontrare una cella di una dimensione inferiore solo se $m = 1$ oppure $n = 1$. Sia $m = 1$ e sia $f$ la sua applicazione di attaccamento su $\partial (D^n \times D^1)$, seguita dalla contrazione sulla sfera $e^n \times e^0$. Un punto di questa cella aperta ha le due controimmagini $(x, -1)$ e $(x, 1)$. La riflessione $r(x, t) = (x, -t)$ della sfera di bordo le scambia, ha grado $-1$ e soddisfa $f \circ r = f$. Quindi i due gradi locali si cancellano per l'@eq:cell-symmetric. Così
$$ H_k(S^n \times S^m) \cong \mathbb{Z}^{\#\{ i : k_i = k \}}, \qquad (k_1, k_2, k_3, k_4) = (0, n, m, n + m) , $$ {#eq:cell-sphere-product}
il gruppo libero sulle celle di dimensione $k$. Per esempio $S^2 \times S^2$ ha $\mathbb{Z}$, $0$, $\mathbb{Z}^2$, $0$, $\mathbb{Z}$, e per $S^2 \times S^1$ vedi l'@exr:cell-s2-s1.

L'$n$-toro $T^n = S^1 \times \cdots \times S^1$ ha una $e_I$-cella per ogni sottoinsieme $I$ di $\{ 1, \ldots, n \}$, di dimensione $|I|$. La $e_I$-cella può incontrare $e_{I \setminus i}$ per $i \in I$, e la stessa riflessione nella coordinata $t_i$ mostra che i gradi locali si cancellano a coppie. Quindi tutti i bordi sono $0$, e
$$ H_k(T^n) \cong \mathbb{Z}^{\binom{n}{k}} . $$ {#eq:cell-torus}
Qui $C^{\mathrm{CW}}_*(T^n)$ è l'algebra esterna su $n$ generatori di grado $1$, come gruppo graduato; il Capitolo 10 trova anche il prodotto. La funzione `Product` costruisce le celle di un prodotto con il bordo $d(e \times f) = d e \times f + (-1)^{\dim e} e \times d f$, che [@hatcher2002, Sezione 3.B] dimostra. I test verificano $T^3$, $T^4$, $\mathbb{R}P^2 \times S^1$ e $\mathbb{R}P^2 \times \mathbb{R}P^2$.

::: check chk:cell-computations
1. Scrivi il complesso cellulare di $\mathbb{R}P^6$ e ricava la sua omologia.
2. La bottiglia di Klein è $N_2$, con la parola $a a b b$. Trova $d_2$ e $H_1$, e confronta con la parola $a b a b^{-1}$ della @sec:cell-examples.
3. Trova l'omologia di $S^3 \times S^1 \times S^1$ dall'@eq:cell-sphere-product e con lo stesso ragionamento della riflessione.
:::
