---
title: Risposte e soluzioni
source: content/G12-lie-groups/07-peter-weyl-theorem/solutions.md
source_hash: "ed21c7be"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pewe-opening
1. Sull'equatore. Un asse orizzontale ha $n_3 = 0$, quindi l'altezza $n_3^2$ è $0$ per l'@eq:pewe-first-height.
2. È la media di $n_3^2$. Le tre coordinate di $\mathbf{n}$ hanno la stessa legge e $n_1^2 + n_2^2 + n_3^2 = 1$. Quindi la media è $\frac13$.
3. Per l'@eq:pewe-two-turns la probabilità è $\int_0^{\pi/2} \frac12\sin\frac\theta2 \, d\theta = 1 - \frac{\sqrt2}2 \approx 0.2929$. Per la misura di Haar è $\frac1\pi(\frac\pi2 - 1) = \frac12 - \frac1\pi \approx 0.1817$.
:::

::: answer chk:pewe-orthogonality
1. Per il lemma di Schur ogni rappresentazione irriducibile ha dimensione $1$. Quindi si tratta di un omomorfismo $G \to U(1)$, e il teorema afferma che omomorfismi distinti $G \to U(1)$ sono ortogonali in $L^2(G)$.
2. La costante $1$ è il coefficiente della rappresentazione banale, e $\varphi$ le è ortogonale.
3. Il numero $3$ è somma di quadrati di numeri interi solo come $1 + 1 + 1$. Quindi $U$ ha tre parti irriducibili, e nessuna due di esse è isomorfa.
:::

::: answer chk:pewe-convolution
1. È la funzione costante di valore $\int_G h \, dg$.
2. Ogni punto ha misura $\frac1N$, quindi $(T_kh)(g) = \frac1N \cdot N \cdot h(g) = h(g)$. Quindi $T_k$ è l'identità. Lo spazio $L^2(G)$ ha dimensione finita $N$, e in dimensione finita ogni applicazione lineare è compatta.
3. Vale $(\chi_V * h)(g) = \int \chi_V(gy^{-1})\,h(y) \, dy$ e $(h * \chi_V)(g) = \int h(y)\,\chi_V(y^{-1}g) \, dy$. Gli elementi $gy^{-1}$ e $y^{-1}g$ sono coniugati, perché $y(y^{-1}g)y^{-1} = gy^{-1}$. Quindi $\chi_V$ assume lo stesso valore in tutti e due.
:::

::: answer chk:pewe-theorem
1. Nella formula $f_j = \lambda_j^{-1}\,k * f_j$, che mostra che $f_j$ è continua, e nella dimensione finita di $E_j$. Il nucleo di $T_k$ può avere dimensione infinita.
2. Se $\widehat G$ è finito, allora $\mathcal{R}(G)$ è una somma di un numero finito di spazi $\mathcal{M}(V)$, quindi ha dimensione finita. Ma separa i punti di $G$ per la parte 3 del teorema. Un'algebra di funzioni che contiene le costanti e separa $n$ punti prende valori arbitrari in questi punti. Quindi la sua dimensione è almeno $n$, per ogni $n$.
3. $f$ è ortogonale a $\mathcal{R}(G)$, che è denso in $L^2(G)$. Quindi $\lVert f \rVert = 0$. Poiché $f$ è continua e gli insiemi aperti non vuoti hanno misura positiva, $f = 0$.
:::

::: answer chk:pewe-faithful
1. Quelli con $m$ dispari. L'elemento $-I$ agisce come $(-1)^m$, quindi per $m$ pari il nucleo non è $\{I\}$. Per $m$ dispari la matrice diagonale con gli elementi $e^{\pm it}$ ha autovalori $e^{ijt}$ con $j = m, m - 2, \dots, -m$. Se sono tutti uguali a $1$, allora $e^{it} = 1$ perché $j = 1$ compare. Ogni elemento di $SU(2)$ è coniugato a uno diagonale, quindi il nucleo è $\{I\}$.
2. Sia $(z, w)$ che agisce su $\mathbb{C}^2$ con la matrice diagonale con elementi $z$ e $w$. Una rappresentazione di dimensione $1$ è un carattere $z^aw^b$. Per $(a, b) \ne (0, 0)$ il suo nucleo contiene tutti gli $(e^{ibt}, e^{-iat})$, mentre per $(0, 0)$ è tutto il gruppo. Quindi la dimensione minima è $2$.
3. Per il lemma di Schur ogni elemento del centro agisce come uno scalare di valore assoluto $1$. Quindi il centro è isomorfo a un sottogruppo chiuso di $U(1)$. È $U(1)$ oppure un gruppo ciclico finito.
:::

::: answer chk:pewe-plancherel
1. $f$ è una funzione di classe, quindi $\hat f(V)$ è uno scalare con la traccia $\langle \chi_V, \chi_U \rangle$. Quindi $\hat f(U) = \frac1{d_U}I$, e $\hat f(V) = 0$ per $V \ne U$.
2. Le rappresentazioni irriducibili sono $e^{imt}$, e $\hat f(V)$ è il numero $c_m$. Quindi l'enunciato dice che $\frac1{2\pi}\int_0^{2\pi} |f|^2 \, dt = \sum_m |c_m|^2$, la formula di Parseval.
3. $f$ è costante. I coniugati delle funzioni $\varphi$ sono i coefficienti di tutte le rappresentazioni irriducibili non banali. Quindi $f$ è ortogonale a tutte queste, e nella sua serie resta solo il termine della rappresentazione banale. Allora $f = \int_G f \, dg$ in $L^2(G)$, e dappertutto per continuità.
:::

::: answer chk:pewe-unitary
1. Una volta, per l'@ex:pewe-regular con $d_V = 1$. Il sottospazio è formato dalle funzioni costanti.
2. In coordinate polari $f(r, \varphi - t) = e^{imt}f(r, \varphi)$. Quindi queste sono le funzioni $f = h(r)\,e^{-im\varphi}$ con $\int_0^\infty |h(r)|^2 \, r \, dr < \infty$.
3. Nell'integrale su $G$ nell'@eq:pewe-integrated, che richiede la massa totale finita di $\mu_G$, e nell'approssimazione di $k$ con una funzione rappresentante.
:::

::: answer chk:pewe-frobenius
1. Il numero è $\dim V_m^T$. Il gruppo $T$ agisce su $V_m$ con i pesi $m, m - 2, \dots, -m$, ognuno una volta. Il peso $0$ si verifica esattamente per $m$ pari. Quindi ogni $V_m$ con $m$ pari compare una volta, e gli altri non compaiono. Questo è corretto, perché $SU(2)/T = S^2$.
2. Tutti i vettori sono fissi per $H$, quindi $V$ compare $d_V$ volte. Questo è l'@ex:pewe-regular, per le traduzioni a sinistra.
3. La dimensione dello spazio dei vettori fissi è la media di $\chi_{2l}$ su $D$ (per il @cor:pewe-characters). Una mezza rotta ha $\chi_{2l}(180^\circ) = (-1)^l$. Quindi il numero è $\frac14(2l + 1 + 3(-1)^l)$. Per $l = 0, 1, 2, 3, 4$ ottieni $1, 0, 2, 1, 3$.
:::

::: answer chk:pewe-random-walk
1. $\chi_{2l}(180^\circ) = (-1)^l$, quindi $r_l = \frac{(-1)^l}{2l + 1}$. I valori assoluti sono gli stessi che per le rotazioni di $90^\circ$. Quindi il cammino ha gli stessi numeri $B_n$ e gli stessi limiti.
2. Sette. Vale $\frac12\sqrt{B_6} \approx 0.00206$ e $\frac12\sqrt{B_7} \approx 0.00069$.
3. $0$ oppure $1$. La media di $g$ su $N$ è la proiezione ortogonale su $V^N$. Questo spazio è invariante per $G$, perché $N$ è normale. Quindi è $\{0\}$ oppure $V$.
:::

## Esercizi

::: solution exr:pewe-circle
Per l'@ex:pewe-circle-coefficients le rappresentazioni irriducibili sono $e^{imt}$ con $m \in \mathbb{Z}$, e $\mathcal{M}(V) = \mathbb{C}e^{imt}$. Le funzioni continue su $U(1)$ sono le funzioni continue di periodo $2\pi$, e $\int_G f \, dg = \frac1{2\pi}\int_0^{2\pi} f \, dt$.

*Peter e Weyl.* Parte 1: ogni funzione continua di periodo $2\pi$ è limite uniforme di polinomi trigonometrici. Parte 2: questi polinomi sono densi in $L^2$. Parte 3: se $0 < t < 2\pi$, allora $e^{imt} \ne 1$ per qualche $m$, e $m = 1$ è un esempio.

*Serie di Fourier.* Le funzioni $e^{imt}$ formano un sistema ortonormale completo. Con $c_m = \frac1{2\pi}\int_0^{2\pi} f(t)\,e^{-imt} \, dt$ si ha $f = \sum_m c_me^{imt}$ in $L^2$ e $\lVert f \rVert^2 = \sum_m |c_m|^2$. I coefficienti di una convoluzione $f * h$ sono i prodotti dei coefficienti di $f$ e $h$.

*Funzioni di classe.* Il gruppo è abeliano, quindi ogni funzione è una funzione di classe. Il corollario dice lo stesso del teorema.
:::

::: solution exr:pewe-su2-entries
Calcola la media di $\overline{\varphi}\,\psi$ per due elementi $\varphi$, $\psi$ della matrice. Per due elementi diversi il prodotto è, a meno del segno, $\cos^2\eta$, $\sin^2\eta$ oppure $\cos\eta\sin\eta$ moltiplicato per una delle funzioni $e^{\pm 2i\xi}$, $e^{\pm 2i\zeta}$, $e^{\pm i\xi \pm i\zeta}$. Per esempio, $\bar a \cdot \bar a = \cos^2\eta \, e^{-2i\xi}$ per gli elementi $a$ e $\bar a$, e $\bar a b = \cos\eta\sin\eta \, e^{i(\zeta - \xi)}$. L'integrale rispetto a $\xi$ o rispetto a $\zeta$ è $0$. Questo è coerente con l'@eq:pewe-orthogonality, perché per elementi diversi $\langle v', v \rangle\langle w, w' \rangle = 0$.

Per valori uguali la media è
$$ \int_0^{\pi/2} \cos^2\eta\,\sin 2\eta \, d\eta = \int_0^{\pi/2} 2\cos^3\eta\,\sin\eta \, d\eta = \tfrac12 , \qquad \int_0^{\pi/2} \sin^2\eta\,\sin 2\eta \, d\eta = \tfrac12 . $$
Questo è $1/d_V$ con $d_V = 2$.
:::

::: solution exr:pewe-tensor
I tensori $v \otimes w$ generano $V \otimes W$. Quindi i coefficienti $\langle v \otimes w, g(v' \otimes w') \rangle = \langle v, gv' \rangle\langle w, gw' \rangle$ generano $\mathcal{M}(V \otimes W)$. Si tratta di prodotti $\varphi\psi$ di coefficienti di $V$ e $W$. Le funzioni $\varphi \in \mathcal{M}(V)$ e $\psi \in \mathcal{M}(W)$ sono somme di questi coefficienti, quindi ogni prodotto $\varphi\psi$ sta nello spazio generato.

Per $V = W = \mathbb{C}^2$ lo spazio è l'ingresso dei prodotti di due tra gli elementi $a$, $b$, $-\bar b$, $\bar a$. Questi sono, a meno del segno, le dieci funzioni
$$ a^2, \; b^2, \; \bar a^2, \; \bar b^2, \; ab, \; a\bar b, \; \bar ab, \; \bar a\bar b, \; a\bar a, \; b\bar b . $$
Per l'@eq:pewe-chi il carattere di $V_1 \otimes V_1$ è $(2\cos\frac\theta2)^2 = 2 + 2\cos\theta = \chi_2 + \chi_0$. Quindi $V_1 \otimes V_1 \cong V_2 \oplus V_0$ e $\mathcal{M}(V_1 \otimes V_1)$ ha dimensione $9 + 1 = 10$. Quindi le dieci funzioni costituiscono una base. La costante $1 = a\bar a + b\bar b$ sta nell'ingresso, come deve essere.
:::

::: solution exr:pewe-character-convolution
L'@eq:pewe-character-convolution con $\varphi = \chi_{V'}$ dà $\chi_V * \chi_V = \frac1{d_V}\chi_V$, e $\chi_V * \chi_{V'} = 0$ per $V \ne V'$ in $\widehat G$.

Sia $f = \sum_V a_V\chi_V$ una somma finita. Allora $f * f = \sum_V \frac{a_V^2}{d_V}\chi_V$. I caratteri sono indipendenti, quindi $f * f = f$ significa che $a_V^2 = d_Va_V$ per ogni $V$. Quindi $a_V$ è $0$ oppure $d_V$. Le soluzioni sono le somme $\sum_{V \in F} d_V\chi_V$ sugli insiemi finiti $F \subseteq \widehat G$.
:::

::: solution exr:pewe-abelian
Siano $x, y \in G$ e $c = xyx^{-1}y^{-1}$. Su uno spazio di dimensione $1$ gli elementi $x$ e $y$ agiscono con numeri, quindi $c$ agisce con $1$. Quindi $c$ agisce come identità su ogni rappresentazione irriducibile. Per la parte 3 del @thm:pewe-peter-weyl si ha $c = e$, quindi $xy = yx$.
:::

::: solution exr:pewe-finite
Ogni punto ha misura $\frac1N$ e $L^2(G)$ è lo spazio di tutte le funzioni su $G$. La sua dimensione è $N$. Per il @thm:pewe-plancherel esso ha una base con $d_V^2$ elementi per ogni $V \in \widehat G$. Quindi $\sum_V d_V^2 = N$.

Una funzione di classe è una funzione costante su ogni classe di coniugio. Quindi lo spazio delle funzioni di classe ha dimensione $c$. Per il @cor:pewe-class-functions i caratteri $\chi_V$ con $V \in \widehat G$ ne costituiscono una base. Quindi $\widehat G$ ha $c$ elementi.

Il gruppo delle permutazioni di tre elementi ha $N = 6$ elementi e tre classi: l'identità, le tre trasposizioni e i due cicli di lunghezza $3$. L'unico modo di scrivere $6$ come somma di tre quadrati di numeri interi positivi è $1 + 1 + 4$. Quindi le dimensioni sono $1$, $1$ e $2$.
:::

::: solution exr:pewe-cp2
Il gruppo $SU(3)$ agisce sui polinomi con $(gp)(z) = p(g^{-1}z)$. Scrivi $D = \sum_i \frac{\partial^2}{\partial z_i\partial\bar z_i}$. Questo è un quarto dell'operatore di Laplace di $\mathbb{R}^6 = \mathbb{C}^3$, quindi commuta con le applicazioni unitarie. Quindi $\mathcal{H}_k$ è invariante.

1\. Per $p = \sum c_{\alpha\beta}z^\alpha\bar z^\beta$ e $q = \sum d_{\alpha\beta}z^\alpha\bar z^\beta$ sia $[p, q] = \sum \alpha!\,\beta!\;\overline{c_{\alpha\beta}}\,d_{\alpha\beta}$. Questo è un prodotto scalare sui polinomi. Rispetto ad esso la moltiplicazione per $z_i$ è aggiunta di $\frac{\partial}{\partial z_i}$, perché $(\alpha_i + 1)\,\alpha! = (\alpha + \varepsilon_i)!$, dove $\varepsilon_i$ è il multi-indice con $1$ nella posizione $i$. Lo stesso vale per $\bar z_i$. Quindi la moltiplicazione per $|z|^2 = \sum_i z_i\bar z_i$ da $\mathcal{P}_{k-1}$ a $\mathcal{P}_k$ è aggiunta di $D \colon \mathcal{P}_k \to \mathcal{P}_{k-1}$. Quindi il nucleo $\mathcal{H}_k$ di $D$ è il complementare ortogonale di $|z|^2\mathcal{P}_{k-1}$ in $\mathcal{P}_k$.

Esistono $\binom{k+2}2$ monomi di grado $k$ in tre variabili, quindi $\dim\mathcal{P}_k = \binom{k+2}2^2$. La moltiplicazione per $|z|^2$ è iniettiva. Quindi
$$ \dim\mathcal{H}_k = \tbinom{k+2}2^2 - \tbinom{k+1}2^2 = \tfrac{(k+1)^2}4\big( (k + 2)^2 - k^2 \big) = (k + 1)^3 . $$

2\. Gli elementi di $H$ sono le matrici a blocchi con $A \in U(2)$ ed elemento $(\det A)^{-1}$ nella posizione $(3, 3)$. Fissa $p \in \mathcal{P}_k$ invariante per $H$. Scrivi $p = \sum_{j,l} p_{jl}\,z_3^j\bar z_3^l$, dove $p_{jl}$ è un polinomio in $z_1, z_2, \bar z_1, \bar z_2$ di grado $k - j$ in $z$ e $k - l$ in $\bar z$. L'elemento con $A = e^{it}I$ moltiplica il termine $(j, l)$ per $e^{-it((k-j) - (k-l))}e^{2it(j-l)} = e^{3it(j-l)}$. Quindi compaiono solo i termini con $j = l$. Gli elementi con $A \in SU(2)$ mostrano che $p_{jj}$ è invariante per $SU(2)$. Questo gruppo è transitivo su ogni sfera $|z_1|^2 + |z_2|^2 = r^2$. Quindi $p_{jj}$ dipende solo da $r$ ed è omogeneo di grado $2(k - j)$. Quindi $p_{jj} = c_j\,(|z_1|^2 + |z_2|^2)^{k-j}$. Viceversa, i $k + 1$ polinomi $|z_3|^{2j}(|z_1|^2 + |z_2|^2)^{k-j}$ con $0 \le j \le k$ sono fissati da $H$ e sono indipendenti.

3\. Un polinomio $p \in \mathcal{P}_k$ soddisfa $p(e^{it}z) = p(z)$. Quindi i suoi valori sulla sfera unitaria $S^5$ sono una funzione su $\mathbb{CP}^2$, cioè la funzione $g \mapsto p(g\mathbf{e}_3)$ in $L^2(G/H)$. L'applicazione da $\mathcal{P}_k$ alle funzioni è un $G$-morfismo iniettivo, perché $p$ è omogeneo e un polinomio che si annulla su $\mathbb{C}^3$ è $0$. Su $S^5$ si ha $|z|^2 = 1$. Per la parte 1 le funzioni di $\mathcal{P}_k$ sono la somma di quelle di $\mathcal{H}_0, \dots, \mathcal{H}_k$.

L'unione degli spazi $\mathcal{P}_k$ su $S^5$ è un'algebra con le costanti e con i coniugati. Separa i punti di $\mathbb{CP}^2$, perché per un versore $z$ i numeri $z_i\bar z_j$ sono gli elementi della proiezione sulla retta $\mathbb{C}z$. Per il @thm:sw-complex essa è densa in $C(\mathbb{CP}^2)$, e quindi in $L^2(\mathbb{CP}^2)$.

La decomposizione del passo 1 è invariata per $G$ e $|z|^2$ è invariante. Quindi $\dim\mathcal{H}_k^H = \dim\mathcal{P}_k^H - \dim\mathcal{P}_{k-1}^H = (k + 1) - k = 1$. Ogni parte irriducibile $W$ di $\mathcal{H}_k$ compare in $L^2(G/H)$, quindi $W^H \ne \{0\}$ per il @thm:pewe-frobenius. Poiché $\dim\mathcal{H}_k^H = 1$, c'è una sola parte e $\mathcal{H}_k$ è irriducibile. Per $k \ne k'$ le dimensioni sono diverse, quindi $\mathcal{H}_k \not\cong \mathcal{H}_{k'}$. Per il lemma di Schur la proiezione ortogonale di $\mathcal{H}_k$ su $\mathcal{H}_{k'}$ è $0$. Quindi gli spazi sono ortogonali a due a due.
:::

::: solution exr:pewe-random-angle
La legge di un passo è invariante per coniugio. La media di $\chi_{2l}$ è la media sull'angolo, quindi
$$ r_l = \frac1{2l + 1}\int_0^\pi \chi_{2l}(\theta)\,w(\theta) \, d\theta . $$
Per $w = \frac1\pi$ tutti i termini $2\cos j\theta$ di $\chi_{2l}$ hanno integrale $0$. Quindi $r_l = \frac1{2l + 1}$. Questi sono i valori assoluti dei fattori per rotazioni di $90^\circ$. Quindi $B_n$ e la limitazione coincidono.

Sia $r_l = 0$ per ogni $l \ge 1$. Anche la funzione $w_0 = (1 - \cos\theta)/\pi$ ha questa proprietà, perché sta nella misura di Haar. Quindi $\int \chi_{2l}w \, d\theta = \int \chi_{2l}w_0 \, d\theta$ per ogni $l \ge 0$. Le funzioni $\chi_0$ e $\chi_{2l} - \chi_{2l-2} = 2\cos l\theta$ generano tutti i polinomi in $\cos\theta$ e per il @cor:sw-trigonometric questi sono densi nelle funzioni continue su $[0, \pi]$. Quindi $w$ e $w_0$ danno a ogni funzione continua lo stesso integrale, e $w = w_0$ quasi dappertutto. Solo per la densità $(1 - \cos\theta)/\pi$ tutti i fattori con $l \ge 1$ sono uguali a $0$. Allora un solo passo ha già la legge $\mu_G$.
:::

::: solution exr:pewe-countable
Per il @cor:pewe-faithful possiamo assumere che $G$ sia un sottogruppo chiuso di $U(n)$. Sia $Q$ l'insieme di tutti i polinomi nelle componenti $g_{ij}$ e $\overline{g_{ij}}$ i cui coefficienti hanno parte reale e parte immaginaria razionali. Questo insieme è numerabile. I polinomi con coefficienti complessi arbitrari formano un'algebra con le costanti e i coniugati che separa i punti di $G$. Quindi sono densi in $C(G)$ per il @thm:sw-complex. Le componenti hanno valore assoluto al più $1$. Quindi una piccola variazione dei coefficienti cambia poco un polinomio nella norma del sup, e anche $Q$ è denso in $C(G)$.

Per il @thm:rmk-cc-dense $C(G)$ è denso in $L^2(G)$, quindi $Q$ è denso in $L^2(G)$. Metti $Q$ in una successione ed elimina ogni elemento che è una combinazione lineare degli elementi che lo precedono. Applica poi il metodo di Gram e Schmidt. Il risultato è un sistema ortonormale numerabile con span denso, quindi è completo.
:::

::: solution exr:pewe-infinite-torus
Un elemento di $G$ è una successione $z = (z_1, z_2, \dots)$ in $S^1$. Per $m = (m_1, \dots, m_r) \in \mathbb{Z}^r$ la funzione $\chi_m(z) = z_1^{m_1} \cdots z_r^{m_r}$ è un omomorfismo continuo $G \to U(1)$. I prodotti e i coniugati di queste funzioni sono ancora di questo tipo e separano i punti di $G$. Quindi il loro span è denso in $C(G)$ per il @thm:sw-complex, ed è denso in $L^2(G)$.

$G$ è abeliano, quindi ogni rappresentazione irriducibile ha dimensione $1$. Se una di queste non fosse isomorfa a un $\chi_m$, il suo carattere sarebbe ortogonale a tutti i $\chi_m$ e sarebbe $0$. Questo è e questa è e questa è una contraddizione. Quindi $\widehat G$ è l'insieme dei $\chi_m$, per ogni $r$.

Una rappresentazione $V$ di dimensione finita è una somma di un numero finito di $\chi_m$. Quindi esiste $r$ tale che solo le coordinate $z_1, \dots, z_r$ agiscono su $V$. L'elemento con $z_{r+1} = -1$ e tutte le altre coordinate uguali a $1$ agisce come l'identità. Quindi $V$ non è alimentata.
:::

::: solution exr:pewe-even
Se $\varphi$ è un coefficiente di una rappresentazione $V$ di $SO(3)$, allora $\varphi \circ \rho$ è un coefficiente della rappresentazione di $SU(2)$ su $V$ con $\rho$. È pari perché $\rho(-g) = \rho(g)$. L'applicazione è iniettiva perché $\rho$ è suriettiva.

Sia $\psi \in \mathcal{R}(SU(2))$ pari e scrivi $\psi = \sum_m \psi_m$ con $\psi_m \in \mathcal{M}(V_m)$. Poiché $-I$ agisce su $V_m$ come $(-1)^m$, si ha $\psi_m(-g) = (-1)^m\psi_m(g)$. Quindi $0 = \psi(g) - \psi(-g) = 2\sum_{m \text{ dispari}} \psi_m(g)$. Le $\psi_m$ sono a due a due ortogonali, quindi $\psi_m = 0$ per $m$ dispari. Per $m$ pari la rappresentazione $V_m$ deriva da una rappresentazione di $SO(3)$, quindi $\psi_m = \varphi_m \circ \rho$ con $\varphi_m \in \mathcal{R}(SO(3))$. Quindi $\psi = \big( \sum_m \varphi_m \big) \circ \rho$.

Allo stesso modo una funzione dispari in $\mathcal{R}(SU(2))$ è una somma di coefficienti dei $V_m$ con $m$ dispari, e tutti questi coefficienti sono dispari. Così compaiono esattamente i $V_m$ con $m$ dispari, di dimensione pari.
:::

::: solution exr:pewe-limit
Per il @lem:pewe-small-kernel esiste per ogni $j \ge 1$ una rappresentazione $U_j$ il cui nucleo è contenuto nella palla di raggio $\frac1j$ centrata in $e$. Sia $N_j$ il nucleo di $U_1 \oplus \dots \oplus U_j$. Si tratta di sottogruppi normali chiusi con $N_j \supseteq N_{j+1}$, e $\bigcap_j N_j = \{e\}$. Con un prodotto scalare invariante si ottiene un omomorfismo continuo iniettivo da $G/N_j$ a un gruppo unitario. $G/N_j$ è compatto, quindi si tratta di un omeomorfismo sull'immagine, che è un sottogruppo chiuso e un gruppo di Lie compatto (@thm:gsub-closed-subgroup).

Sia $L$ il gruppo delle successioni nell'esercizio, come sottospazio del prodotto dei gruppi $G/N_j$. L'applicazione $\Phi(g) = (gN_1, gN_2, \dots)$ è un omomorfismo continuo in $L$. Il suo nucleo è $\bigcap_j N_j = \{e\}$, quindi $\Phi$ è iniettiva.

$\Phi$ è suriettiva: sia $(x_j) \in L$. Ogni $x_j$ è una classe laterale di $N_j$, quindi è un sottoinsieme non vuoto e compatto di $G$. Che $x_{j+1}$ vada in $x_j$ significa $x_{j+1} \subseteq x_j$. Quindi $x_1 \supseteq x_2 \supseteq \cdots$ sono insiemi non vuoti e compatti, e la loro intersezione contiene qualche $g$. Allora $gN_j = x_j$ per ogni $j$.

Quindi $\Phi$ è una biiezione continua da uno spazio compatto a uno spazio di Hausdorff. La sua inversa è continua.
:::

::: solution exr:pewe-uniform
Supponi che la successione sia uniformemente distribuita e sia $\varphi$ un coefficiente di una rappresentazione irriducibile non banale. Allora $\int_G \varphi \, dg = 0$, perché $\varphi$ è ortogonale alle costanti. Quindi le medie di $\varphi(x_n)$ tendono a $0$.

Viceversa, supponi che le medie tendano a $0$ per tutte queste $\varphi$. Per la costante $1$ tutte le medie valgono $1$. Ognuna $\psi \in \mathcal{R}(G)$ è una combinazione lineare di $1$ e di funzioni $\varphi$ di questo tipo, quindi $\frac1N\sum_{n \le N} \psi(x_n) \to \int_G \psi \, dg$. Per $f \in C(G)$ e $\varepsilon > 0$ scegli $\psi \in \mathcal{R}(G)$ con $\lVert f - \psi \rVert_\infty \le \varepsilon$ (@thm:pewe-peter-weyl). Allora
$$ \Big| \frac1N\sum_{n \le N} f(x_n) - \int_G f \, dg \Big| \le 2\varepsilon + \Big| \frac1N\sum_{n \le N} \psi(x_n) - \int_G \psi \, dg \Big| , $$
e il secondo membro è minore di $3\varepsilon$ per $N$ abbastanza grande.

Per $x = e^{i\alpha} \in U(1)$ e $m \ne 0$ dobbiamo considerare le medie di $x^{mn}$. Se $x^m \ne 1$, allora $\big| \sum_{n \le N} x^{mn} \big| \le 2/|x^m - 1|$ e le medie tendono a $0$. Se $x^m = 1$, allora tutte le medie valgono $1$. Quindi la successione $x, x^2, x^3, \dots$ è uniformemente distribuita esattamente quando $x$ non è una radice dell'unità, cioè quando $\frac\alpha{2\pi}$ è irrazionale.
:::

::: solution exr:pewe-dense
1\. Le potenze di $x$ commutano tra loro. Se fossero dense, per continuità tutti gli elementi di $SU(2)$ commuterebbero. Ma $ij = k$ e $ji = -k$.

2\. Vale $(3 + 4i)^2 = -7 + 24i = (3 + 4i) + 5(-2 + 4i)$. Poni $(3 + 4i)^n = (3 + 4i) + 5u$, dove $u$ ha coordinate intere. Allora
$$ (3 + 4i)^{n+1} = (3 + 4i)^2 + 5u(3 + 4i) = (3 + 4i) + 5\big( -2 + 4i + u(3 + 4i) \big) . $$
Quindi per induzione tutti gli $(3 + 4i)^n - (3 + 4i)$ con $n \ge 1$ hanno coordinate divisibili per $5$. Se $a^n = 1$ con $n \ge 1$, allora $(3 + 4i)^n = 5^n$ avrebbe coordinate divisibili per $5$, e anche $3 + 4i$ le avrebbe. Questo è falso.

Quindi $a = e^{i\alpha}$ non è una radice dell'unità. Per l'@exr:pewe-uniform le sue potenze sono distribuite uniformemente sulla circonferenza $C_i = \{\cos t + i\sin t\}$, e quindi sono dense in essa. Lo stesso calcolo con $j$ al posto di $i$ mostra che le potenze di $b$ sono dense in $C_j = \{\cos t + j\sin t\}$.

Sia $H$ la chiusura dell'insieme di tutti i prodotti di potenze $a^n$ e $b^n$ con $n \in \mathbb{Z}$. Questo insieme è un sottogruppo, quindi $H$ è un sottogruppo chiuso, ed è un gruppo di Lie (@thm:gsub-closed-subgroup). Contiene $C_i$ e $C_j$. Quindi il suo algebra di Lie contiene $i$ e $j$ e anche $[i, j] = ij - ji = 2k$. Questo è tutto l'algebra di Lie di $SU(2)$, quindi $H$ contiene un intorno di $1$. Quindi $H$ è aperto. È anche chiuso, e $SU(2) = S^3$ è connesso. Quindi $H = SU(2)$. Le potenze negative non sono necessarie, perché $a^{-1}$ e $b^{-1}$ sono limiti di potenze positive.
:::

::: solution exr:pewe-tannaka
*Passo 1: somme e vettori fissi.* Gli inclusioni di $V$ e $V'$ in $V \oplus V'$ sono applica $G$-equivarianti. Quindi $u_{V \oplus V'} = u_V \oplus u_{V'}$. Se ogni $g \in G$ agisce come identità su $W$, allora ogni $w \in W$ definisce un'applicazione $G$-equivariante $\mathbb{C} \to W$, $c \mapsto cw$. Quindi $u_Ww = w$, e $u_W = I$.

*Passo 2: $u_V$ è unitario.* Scegli un prodotto scalare invariante su $V$. L'applicazione $s \colon \overline V \otimes V \to \mathbb{C}$, $s(\bar v \otimes w) = \langle v, w \rangle$, è lineare ed è un'applicazione $G$-equivariante. Quindi
$$ \langle u_Vv, u_Vw \rangle = s\big( u_{\overline V}\bar v \otimes u_Vw \big) = s\big( u_{\overline V \otimes V}(\bar v \otimes w) \big) = u_{\mathbb{C}}\,s(\bar v \otimes w) = \langle v, w \rangle . $$

*Passo 3: $u_V = \rho(g)$ per qualche $g$.* Qui $\rho \colon G \to U(V)$ è la rappresentazione. Sia $K = \rho(G)$ e $u = u_V$, e supponi che $u \notin K$. Allora $K$ e $Ku$ sono sottoinsiemi compatti disgiunti di $U(V)$. La funzione che vale $0$ su $K$ e $1$ su $Ku$ è continua su $K \cup Ku$. Per il @thm:sw-complex esiste un polinomio $F$ negli elementi della matrice e nei loro coniugati tale che $|F| \le \frac14$ su $K$ e $|F - 1| \le \frac14$ su $Ku$.

Come nella dimostrazione della @prop:pewe-algebra c'è una somma $W$ di prodotti tensoriali di copie di $V$ e $\overline V$ e di rappresentazioni banali $\mathbb{C}$, e ci sono $p, q \in W$ tali che
$$ F(x) = \langle p, x_Wq \rangle \qquad \text{per ogni } x \in U(V) . $$
Qui $x_W$ è l'applicazione su $W$ che si ottiene da $x$ su $V$, da $\bar x$ su $\overline V$ e da $1$ su $\mathbb{C}$. Per $x = \rho(g)$ questa è $g|_W$. Per $x = u$ è $u_W$, per le ipotesi e il Passo 1. Quindi per $x = \rho(g)u$ è $g|_Wu_W$.

La media $P = \int_G g|_W \, dg$ è la proiezione sullo spazio $W^G$ dei vettori fissi, ed è un'applicazione $G$-equivariante. Quindi $Pu_W = u_WP$, e per il Passo 1 $u_WP = P$. Quindi
$$ \int_G F(\rho(g)u) \, dg = \langle p, Pu_Wq \rangle = \langle p, Pq \rangle = \int_G F(\rho(g)) \, dg . $$
Il primo membro dista al più $\frac14$ da $1$, mentre quello di destra dista al più $\frac14$ da $0$. Questa è e questa è e questa è una contraddizione. Quindi $u_V \in \rho(G)$.

*Passo 4: un unico $g$ per tutti i $V$.* Per ogni $V$ sia $K_V$ l'insieme di tutti i $g \in G$ tali che $g|_V = u_V$. È chiuso e non è vuoto per il Passo 3. Per il Passo 1 vale $K_{V_1} \cap \dots \cap K_{V_r} = K_{V_1 \oplus \dots \oplus V_r}$, quindi un numero finito di questi insiemi ha un punto comune. Poiché $G$ è compatto, tutti essi hanno un punto comune $g$. Allora $u_V = g|_V$ per ogni $V$.

*Unicità.* Se $g$ e $g'$ hanno questa proprietà, allora $g^{-1}g'$ agisce come identità su ogni $V$. Quindi $g = g'$ per la parte 3 del @thm:pewe-peter-weyl.
:::

::: solution exr:pewe-planes
Sia $h$ un passo e sia $T = \operatorname{tr} h = n - 2a$. La legge di $h$ non cambia se coniughiamo $h$ con un elemento di $O(n)$. Poni $n \ge 10$.

1\. La media di $h$ su $\mathbb{C}^n$ commuta con $O(n)$. Una matrice che commuta con tutte le matrici diagonali a elementi $\pm 1$ è diagonale. Se commuta anche con le matrici di permutazione, è scalare. Quindi la media è $r_1I$ con $r_1 = 1 - \frac{2a}n$. I passi sono indipendenti, quindi la media del prodotto è $r_1^mI$ e la sua traccia $nr_1^m$ è la media di $T_m$.

2\. Identifica $\mathbb{C}^n \otimes \mathbb{C}^n$ con le matrici $n \times n$ $X$, dove $h$ agisce con $hXh^{\top}$. La traccia di questa azione è $T^2$. Le tre parti invarianti sono $\mathbb{C}I$, le matrici antisimmetriche $\Lambda$ e le matrici simmetriche $S$ di traccia $0$. Sia $Q$ la media dell'azione di $h$.

*$Q$ è uno scalare su $\Lambda$.* La matrice diagonale con elementi $\varepsilon_i = \pm 1$ moltiplica $E_{ij} - E_{ji}$ per $\varepsilon_i\varepsilon_j$. Queste funzioni di $\varepsilon$ sono diverse per coppie diverse $i < j$. Quindi $Q$ è diagonale in questa base. Le matrici di permutazione permutano la base a meno di segno, quindi tutti gli elementi diagonali sono uguali.

*$Q$ è uno scalare su $S$.* Allo stesso modo $Q$ è uno scalare $s$ sull'ambiente generato dalle $E_{ij} + E_{ji}$ con $i < j$. La rotazione di $45^\circ$ nel piano delle prime due coordinate trasforma $E_{11} - E_{22}$ in $E_{12} + E_{21}$. Quindi $Q = s$ anche su $E_{11} - E_{22}$ e, per mutamento di indici, su ogni $E_{ii} - E_{jj}$. Queste matrici generano le matrici diagonali di traccia $0$.

*I scalari.* Gli autovalori di $h$ sono $e^{i\theta}$, $e^{-i\theta}$ e $n - 2$ volte $1$. Le tracce su $\Lambda$ e $S$ sono le somme dei prodotti di due autovalori. Con $d_\Lambda = \frac{n(n-1)}2$ e $d_S = \frac{(n-1)(n+2)}2$ esse valgono $d_\Lambda - 2(n - 2)a$ e
$$ d_S - 2(1 - \cos 2\theta) - 2(n - 2)a = d_S - 2a(n + 2 - 2a) , $$
perché $1 - \cos 2\theta = 2\sin^2\theta = 2a(2 - a)$. Quindi gli scalari sono
$$ r_\Lambda = 1 - \frac{4a(n - 2)}{n(n - 1)} , \qquad r_S = 1 - \frac{4a(n + 2 - 2a)}{(n - 1)(n + 2)} , $$
e la media di $T_m^2$ è $1 + d_\Lambda r_\Lambda^m + d_Sr_S^m$.

3\. *Un limite per la varianza.* Vale $r_1^2 = 1 - \frac{4a}n + \frac{4a^2}{n^2}$ e $0 < a \le 2$. Un calcolo dà
$$ r_\Lambda - r_1^2 = \frac{4a}{n(n - 1)} - \frac{4a^2}{n^2} \le \frac{16}{n^2} , \qquad r_S - r_1^2 = -\frac{4a}{n(n - 1)} + \frac{8a^2}{(n - 1)(n + 2)} - \frac{4a^2}{n^2} \le \frac{16}{n^2} . $$
Per $n \ge 10$ i numeri $r_1$, $r_\Lambda$ e $r_S$ sono positivi. Quindi sia $r_\Lambda^m$ sia $r_S^m$ sono al più
$$ r_1^{2m}\Big( 1 + \frac{16}{n^2r_1^2} \Big)^m \le r_1^{2m}\exp\Big( \frac{16m}{n^2r_1^2} \Big) . $$
Poiché $m \le \frac{n\log n}{2a}$, l'esponente tende a $0$ per $n \to \infty$. Sia $M_n = nr_1^m$ la media di $T_m$. Poiché $d_\Lambda + d_S = n^2 - 1$, la varianza di $T_m$ è al più $1 + \delta_nM_n^2$ con $\delta_n \to 0$.

*La media.* Vale $\log M_n = \log n + m\log(1 - \frac{2a}n) = \log n - \frac{2am}n + O(\frac m{n^2})$. Per la scelta di $m$ questa tende a $c$. Quindi $M_n \to e^c$.

*Measure di Haar.* Per $g \in SO(n)$ casuale con questa legge, moltiplica a sinistra per una matrice diagonale con $-1$ in due posizioni. Questo mostra che $g_{ii}$ ha media $0$, e lo stesso vale per $g_{ii}g_{jj}$ con $i \ne j$. La media di $g_{ii}^2$ è $\frac1n$. Quindi la traccia ha media $0$ e varianza $1$.

*Il test.* Sia $A$ l'insieme delle rotazioni con traccia maggiore di $\frac12M_n$. Per la disuguaglianza di Chebyshev si ha $\mu_{SO(n)}(A) \le 4/M_n^2$. La probabilità che $T_m \le \frac12M_n$ è al più $4(1 + \delta_nM_n^2)/M_n^2$. Quindi la distanza è almeno $1 - \frac8{M_n^2} - 4\delta_n$, e questa tende a $1 - 8e^{-2c}$.
:::

::: solution exr:pewe-sixty
Dall'@eq:pewe-chi si ha $(2l + 1)r_l = \sin((2l + 1)30^\circ)/\sin 30^\circ$. Questi numeri si ripetono con periodo $6$: $1, 2, 1, -1, -2, -1$. Quindi i fattori per $l = 0, \dots, 11$ sono
$$ 1, \; \tfrac23, \; \tfrac15, \; -\tfrac17, \; -\tfrac29, \; -\tfrac1{11}, \; \tfrac1{13}, \; \tfrac2{15}, \; \tfrac1{17}, \; -\tfrac1{19}, \; -\tfrac2{21}, \; -\tfrac1{23} . $$
Per $n = 1$ la somma $B_1 = \sum_{l \ge 1} ((2l + 1)r_l)^2$ è infinita e non esiste un limite. La funzione `Bound` dà gli altri valori:

| $n$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\frac12\sqrt{B_n}$ | $0.7566$ | $0.4483$ | $0.2965$ | $0.1975$ | $0.1317$ | $0.0878$ | $0.0585$ | $0.0390$ | $0.0260$ |

Così dal limite la distanza è al massimo $0.05$ dopo $9$ giri. Con giri di $90^\circ$ è $0.0606$ dopo tre giri e $0.0190$ dopo quattro, quindi quattro giri bastano. Il motivo è il fattore $r_1$, che è $\frac23$ per $60^\circ$ e $\frac13$ per $90^\circ$.
:::

::: solution exr:pewe-lean
La somma $s = \sum_g \rho(g)v$ è fissa per ogni $h \in G$, perché $hg$ percorre tutti gli elementi di $G$ al variare di $g$. Quindi $s = 0$, e $\sum_g f(\rho(g)v) = f(s) = 0$. Per $V$ irriducibile e non banale e $f(w) = \langle u, w \rangle$ ciò afferma che la media del coefficiente matriciale $\langle u, gv \rangle$ è $0$.

```lean
import Mathlib.Basic.Complex.Basic
import Mathlib.RepresentationTheory.Basic

example {G V : Type*} [Group G] [Fintype G] [AddCommGroup V] [Module ℂ V]
    (ρ : Representation ℂ G V) (h0 : ∀ w, (∀ g, ρ g w = w) → w = 0)
    (f : V →ₗ[ℂ] ℂ) (v : V) : ∑ g, f (ρ g v) = 0 := by
  have h : ∑ g, ρ g v = 0 := by
    apply h0
    intro k
    rw [map_sum, ← Equiv.sum_comp (Equiv.mulLeft k) (fun g => ρ g v)]
    simp [map_mul]
  rw [← map_sum, h, map_zero]
```
```
:::
