---
title: Soluzioni
source: content/G9-differential-topology/10-exotic-spheres/solutions.md
source_hash: "090a386e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:exot-opening
1. Prendi un atlante di $M$ e componi ogni carta con $g^{-1}$. I cambi di carta su $S^7$ sono $(x_2 g^{-1})(x_1 g^{-1})^{-1} = x_2 x_1^{-1}$. Questi sono i cambi di carta di $M$, quindi sono lisci.
2. Nessuno. Tutti e tre i numeri derivano dall'omologia e dal prodotto cup. Varietà omeomorfe hanno gli stessi valori.
3. Incolliamo lungo un omeomorfismo dei bordi. I punti interni di $W$ e $D^8$ hanno intorni che sono aperti in $\mathbb{R}^8$. In un punto di giunzione due semispazi sono incollati lungo un omeomorfismo dei loro bordi. Prolunghiamo questo omeomorfismo a un semispazio come prodotto. Così il punto ha un intorno omeomorfo a un aperto di $\mathbb{R}^8$.
:::

::: answer chk:exot-bundles
1. L'incollamento è $(u, v) \sim (u/|u|^2, \, vu/|u|)$. Il coniugato di $vu$ è $\bar{u}\bar{v}$. Quindi $(u, v) \mapsto (\bar{u}, \bar{v})$ in tutte e due le carte è un diffeomorfismo da $M_{0,1}$ a $M_{1,0}$, e $M_{1,0} \cong S^7$ per l'@ex:exot-hopf.
2. Per $h + j = \pm 2$.
3. Il grado di $u \mapsto u^{h+j}$ è un grado sulla sfera unitaria. L'intersezione delle due parti è $|u| = 1$, e lì il denominatore nell'@eq:exot-gluing è $1$.
4. Allora $u^hvu^j = u^{h+j}v$, e conterebbe solo $h + j$.
:::

::: answer chk:exot-reeb
1. $u' = 2/4 = \frac12$ e $v' = \mathbf{i}$, poiché $u$ è reale e commuta con $v$. Quindi $u'' = \frac12 \mathbf{i}^{-1} = -\frac12\mathbf{i}$. Tutte e due le parti reali sono $0$ e $f = 0$ in tutte e due le formule.
2. Per $h + j = 2$ ottieni $u'' = u^{h-1}v^{-1}u^{-h}$. La sua parte reale è $\operatorname{Re}(v^{-1}u^{-1})$ e questa non è $\operatorname{Re}(v)/|u|$. Le potenze di $u$ non si cancellano. Il metodo deve fallire, poiché una funzione di Morse con due punti critici renderebbe $M_{h,j}$ una sfera, ma $H_3 = \mathbb{Z}/2$.
3. Il livello $f = 0$. Contiene anche la fibra $u'' = 0$.
:::

::: answer chk:exot-invariant
1. Per $M_{3,-2}$ si ha $k = 5$ e $\ell = 24 \equiv 3$. Per $M_{4,-3}$ si ha $k = 7$ e $\ell = 48 \equiv 6$. Tutte e due sono esotiche.
2. La varietà $N$ deve essere liscia. Solo per una varietà liscia chiusa si dispone del fibrato tangente e dell'@eq:exot-signature-theorem con un intero $p_2[N]$.
3. $\sigma = -1$ e $p_1^2 = -36$. Quindi $\ell = -72 + 1 = -71 \equiv -1 \equiv 6$ modulo $7$.
4. Il prodotto $p_1 \smile p_1$ sta in $H^8(W)$, e questo gruppo è $0$ se $W$ è connessa con bordo. Per ottenere un numero, $p_1$ deve provenire da $H^4(W, \partial W)$ in un unico modo.
:::

::: answer chk:exot-plumbing
1. La matrice è $\begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ con determinante $3$. La successione della coppia mostra che $H_3(\partial W)$ è il conucleo, $\mathbb{Z}/3$.
2. Un laccio che attraversa i fibrati lungo il ciclo, da quadrato a quadrato, non è contraibile. Contrai ogni fibrato in un punto della sua base e ogni quadrato in un arco. Ottieni così un'applicazione di $W$ nel grafo che manda il laccio sul ciclo.
3. Il numero di Eulero di $\varepsilon^4$ è $0$. Quindi la matrice ha $0$ sulla diagonale. È pari e ha segnatura $0$, quindi la parte 1 non vale, e $\ell(\partial W) = 0$, quindi la parte 4 non vale. La parte 2 resta vera. Anche la parte 3 resta vera, perché il determinante di questa matrice è di nuovo $1$.
:::

::: answer chk:exot-group
1. $[\Sigma] = [-\Sigma] = -[\Sigma]$, quindi $2[\Sigma] = 0$. Allora $2\ell(\Sigma) = 0$ in $\mathbb{Z}/7$ e $\ell(\Sigma) = 0$.
2. L'arco deve avere codimensione almeno $3$ in $W$. Altrimenti il suo complementare potrebbe non essere semplicemente connesso. La sfera $S^{n-1}$ deve essere connessa e per l'@exr:hcob-minus-disc serve $n \geq 3$.
3. $1 + 6 \equiv 0$ modulo $7$. Il numero $\ell$ non decide. Con l'@eq:exot-mu-bundle la somma dà $28\mu = 1 + 6 = 7 \neq 0$, quindi è esotica.
4. Sia $\Psi$ un prolungamento di $\psi$. Manda il primo disco di $\Sigma_{\varphi\psi}$ sul primo disco di $\Sigma_\varphi$ con $\Psi$ e il secondo disco sul secondo con l'identità. Un punto di bordo $x$ va in $\psi(x)$, che viene identificato con $\varphi(\psi(x))$. Così le due applicazioni si incollano e la parte 2 della @prop:tubn-isotopic-gluing dà un diffeomorfismo.
:::

::: answer chk:exot-table
1. $k = 3$: $2^4 (2^5 - 1) \cdot 2 = 16 \cdot 31 \cdot 2 = 992$.
2. $h(h-1)/2$ vale $0, 1, 3, 6$ per $h = 1, 2, 3, 4$. Solo $M_{1,0}$.
3. $28\mu = 7 \cdot 6/2 = 21 \neq 0$. Quindi è esotica, anche se $\ell$ non lo vede.
4. I numeri sono $3$ e $1$. Quindi $[M_{3,-2}] = 3[M_{2,-1}]$.
:::

::: answer chk:exot-computing
1. $k = 9$, $p_1^2 = 324$, $\sigma = 1$. Quindi $\ell = 647 \equiv 3$ modulo $7$ e $28\mu = 320/32 = 10$. Infatti $10 \equiv 3$ modulo $7$.
2. $4k^2 - 4 = 4(k-1)(k+1)$, e $k - 1$ e $k + 1$ sono due numeri pari consecutivi. Uno di essi è divisibile per $4$. Quindi il prodotto è divisibile per $32$.
3. È corretto per $k = 2$ e $k = 4$, dove il numeratore è $1$. Per $k = 3$ ottiene $16 \cdot 31 = 496$. Il numeratore $2$ manca, e l'ordine è $992$.
:::

::: answer chk:exot-g28-link
1. Per il @thm:hcob-disc $P \cong D^8$, quindi $\Sigma \cong S^7$. Una chirurgia all'interno di $W$ non cambia la segnatura. Per vederlo, incolla la stessa $-W$ a $W$ e alla nuova varietà. La traccia della chirurgia è un cobordismo tra le due varietà chiuse. Ma $\sigma(P) = 0$.
:::

## Esercizi

::: solution exr:exot-zero-bundle
Per $h = j = 0$ l'incollaggio è $(u, v) \sim (u/|u|^2, v)$. Quindi $M_{0,0} = S^4 \times S^3$. Tutti i gruppi sono liberi e il teorema di Künneth dà $H_k = \mathbb{Z}$ per $k = 0, 3, 4, 7$ e $0$ per gli altri $k$. Questa è l'@eq:exot-homology con $h + j = 0$, poiché $\mathbb{Z}/0 = \mathbb{Z}$. Gli stessi gruppi si hanno esattamente per tutti gli $M_{h,-h}$.
:::

::: solution exr:exot-seven-values
Con $k = 2h - 1$ i numeri $k^2 - 1$ sono $0, 8, 24, 48, 80, 120, 168$. Modulo $7$ si ottiene
$$ 0, \ 1, \ 3, \ 6, \ 3, \ 1, \ 0 . $$
Quindi $M_{h,1-h}$ è esotica per $h = 2, 3, 4, 5, 6$. Per $h = 1$ è $S^7$. Per $h = 7$ il numero $\ell$ non dà nessuna risposta. Nella @sec:exot-table vediamo che $M_{7,-6}$ è anch'essa esotica.
:::

::: solution exr:exot-chain-determinant
Sia $d_m$ il determinante. La matrice ha $2$ sulla diagonale e $1$ accanto ad essa. Sviluppa lungo l'ultima riga: $d_m = 2d_{m-1} - d_{m-2}$, con $d_0 = 1$ e $d_1 = 2$. La successione $m + 1$ soddisfa questa relazione.

Come nella dimostrazione della @prop:exot-e8-plumbing, $H^4(\partial W)$ è il conucleo di $J$, la cui matrice è la matrice del plumbing $A$. Per dualità $H_3(\partial W) \cong \mathbb{Z}^m / A\mathbb{Z}^m$, un gruppo di ordine $m + 1$. È ciclico. Infatti se $a_1, \dots, a_m$ sono le classi della base, le colonne danno $2a_1 + a_2 = 0$ e $a_{i-1} + 2a_i + a_{i+1} = 0$. Quindi $a_1$ genera tutto. Perciò $H_3(\partial W) \cong \mathbb{Z}/(m+1)$, e il bordo non è mai una sfera di omologia per $m \geq 1$.
:::

::: solution exr:exot-standard-classes
$h(h-1)/2 \equiv 0$ modulo $28$ significa che $56 = 8 \cdot 7$ divide $h(h - 1)$. I numeri $h$ e $h - 1$ non hanno divisori comuni. Quindi $8$ divide uno di essi e $7$ divide uno di essi. Questo dà quattro casi modulo $56$:

- $h \equiv 0$ modulo $8$ e modulo $7$: $h \equiv 0$;
- $h \equiv 1$ modulo $8$ e modulo $7$: $h \equiv 1$;
- $h \equiv 0$ modulo $8$ e $h \equiv 1$ modulo $7$: $h \equiv 8$;
- $h \equiv 1$ modulo $8$ e $h \equiv 0$ modulo $7$: $h \equiv 49$.

Per il @thm:exot-eells-kuiper il più piccolo $h > 1$ è $8$. Quindi $M_{8,-7}$ è diffeomorfa a $S^7$, sebbene il fibrato non sia isomorfo a quello di $M_{1,0}$: qui $p_1 = \pm 30\iota$.
:::

::: solution exr:exot-mirror-bundle
1. La coniugazione è moltiplicativa a meno dell'ordine, $\overline{xy} = \bar{y}\bar{x}$, ma noi coniughiamo solo $u$. Per $u \neq 0$ si ha $\bar{u} = |u|^2u^{-1}$. Quindi $\bar{u}^{-h} = |u|^{-2h}u^h$, e
$$ \frac{\bar{u}^{-h} \, v \, \bar{u}^{-j}}{|u|^{-h-j}} = \frac{u^h v u^j}{|u|^{h+j}} = v' . $$
Il primo membro è la seconda coordinata dell'immagine in $M_{-h,-j}$. La prima è $\bar{u}/|u|^2 = \overline{u'}$. Quindi l'applicazione è $(u', v') \mapsto (\overline{u'}, v')$ nella seconda carta, ed è liscia lì. È l'inversa di se stessa. La coniugazione di $\mathbb{R}^4$ cambia il segno di tre coordinate. Quindi l'applicazione $(u, v) \mapsto (\bar{u}, v)$ inverte l'orientazione della prima carta, e quindi quella della varietà connessa.
2. Il coniugato di $v' = u^hvu^j/|u|^{h+j}$ è $\bar{u}^j\bar{v}\bar{u}^h/|u|^{h+j} = u^{-j}\bar{v}u^{-h}/|u|^{-h-j}$. Quindi il codominio è $M_{-j,-h}$, e l'applicazione è $(u', v') \mapsto (u', \overline{v'})$ nella seconda carta. Su $S^3$ l'applicazione $v \mapsto \bar{v}$ ha grado $-1$. Quindi l'orientazione viene di nuovo invertita.
3. Componi le due applicazioni. Prima $M_{h,j} \to M_{-h,-j}$, poi la parte 2 con i numeri $-h$ e $-j$ dà $M_{-h,-j} \to M_{j,h}$. La composizione conserva l'orientazione, e per $j = 1 - h$ questo è l'enunciato. Il numero $k = h - j$ diventa $-k$, e $k^2 - 1$ non cambia. Questo è coerente con la parte 1 del @thm:exot-milnor-invariant.
:::

::: solution exr:exot-euler-number
Tutti i $c_i$ sono reali, quindi tutti i fattori commutano tra loro e con $u$.

1. La sezione è $v' = u^h s(u) u^j/|u|^e = s(u)u^e/|u|^e$. Per $u = u'/|u'|^2$ si ha $\bar{u} = (u')^{-1}$, quindi $\bar{u} - c_i = (u')^{-1}(1 - c_iu')$, e $u^e = |u'|^{-2e}(u')^e$. Si ha inoltre $|u|^{-e} = |u'|^e$ e $(1 + |u|^2)^{-e/2} = |u'|^e(1 + |u'|^2)^{-e/2}$. Tutte le potenze di $u'$ e $|u'|$ si cancellano, e
$$ v' = \frac{(1 - c_1u') \cdots (1 - c_eu')}{(1 + |u'|^2)^{e/2}} . $$
Questa è liscia per ogni $u'$, e per $u' = 0$ vale $1$.
2. In $\mathbb{H}$ un prodotto è $0$ solo se un fattore è $0$. Quindi gli zeri sono $u = c_1, \dots, c_e$. La derivata in $c_i$ è $w \mapsto r\bar{w}$, dove $r \neq 0$ è un numero reale: il prodotto di tutti i $c_i - c_l$ con $l \neq i$, diviso per un numero positivo. Come applicazione di $\mathbb{R}^4$ ha determinante $-r^4 < 0$. Quindi tutti gli zeri sono non degeneri con segno $-1$. Per l'@eq:oint-euler-zeros il numero di Eulero è $-e$, se $S^4$ ha l'orientazione della coordinata $u$ e la fibra quella di $v$. L'applicazione $u \mapsto u/|u|^2$ inverte l'orientazione di $\mathbb{R}^4$. Quindi per l'orientazione di $S^4$ data da $u'$ il numero di Eulero è $+(h + j)$.
3. Per $e = -m < 0$ prendi $v = (u - c_1) \cdots (u - c_m)/(1 + |u|^2)^{m/2}$. Lo stesso calcolo, con $u^{-1} = \overline{u'}$, dà $v' = (1 - c_1\overline{u'}) \cdots (1 - c_m\overline{u'})/(1 + |u'|^2)^{m/2}$. Le derivate negli zeri sono $w \mapsto rw$ con determinante $r^4 > 0$. Quindi il numero di Eulero è $m = -e$ per l'orientazione data da $u$, come prima. Per $e = 0$ la sezione $v = 1$, $v' = 1$ non ha zeri.
:::

::: solution exr:exot-tree-boundary
*I pezzi.* Sia $S(E_i)$ il fibrato in sfere unitarie dell'$i$-esimo fibrato. È l'unione di due copie di $D^m \times S^{m-1}$ con intersezione $S^{m-1} \times S^{m-1}$. Per $m \geq 3$ le due parti sono semplicemente connesse e l'intersezione è connessa per archi. Quindi $S(E_i)$ è semplicemente connesso. Il vertice abbia $d$ archi e sia $B_i$ l'$S(E_i)$ privato delle parti aperte sopra i $d$ dischi. La parte sopra un disco si ritrae sulla fibra nel suo centro. Quindi $B_i$ è, a meno di omotopia, $S(E_i)$ privato di $d$ fibre. Una fibra ha codimensione $m \geq 3$. Per la parte 2 della @prop:trnv-complement $B_i$ è semplicemente connesso.

*L'unione.* Il bordo $\partial W$ è l'unione di tutti i $B_i$. Per ogni arco due pezzi si incollano lungo l'insieme sul bordo del disco, che è $S^{m-1} \times S^{m-1}$. Questo insieme è connesso per archi. Aggiungi i pezzi nell'ordine dell'albero. Ogni nuovo pezzo incontra l'unione dei precedenti esattamente in un insieme di questo tipo. Per il @thm:svk-van-kampen, con intorni a collare, ogni passo produce uno spazio semplicemente connesso.

*Il caso $m = 2$.* Le parti $D^2 \times S^1$ non sono semplicemente connesse. Una fibra ha codimensione $2$ soltanto. Per un vertice con $TS^2$ il bordo è l'insieme di tutti i versori tangenti a $S^2$. Questo è $SO(3)$ e il suo gruppo fondamentale ha due elementi (@thm:lgp-su2-so3).
:::

::: solution exr:exot-times-line
$\Sigma$ è omeomorfa a $S^7$, quindi i prodotti sono omeomorfi. Sia $F \colon \Sigma \times \mathbb{R} \to S^7 \times \mathbb{R}$ un diffeomorfismo.

*Il pezzo.* L'insieme $\Sigma_0 = F(\Sigma \times 0)$ è compatto. Scegli $a$ in modo che stia in $S^7 \times (-a, a)$. Il complementare di $\Sigma_0$ ha due componenti, $F(\Sigma \times (0, \infty))$ e $F(\Sigma \times (-\infty, 0))$. Gli insiemi connessi $S^7 \times [a, \infty)$ e $S^7 \times (-\infty, -a]$ non incontrano $\Sigma_0$. Quindi ognuno è contenuto in una componente. Se tutti e due fossero nella stessa componente, la chiusura dell'altra sarebbe un sottoinsieme chiuso di $S^7 \times [-a, a]$ e quindi compatto. Ma $\Sigma \times [0, \infty)$ non è compatto. Dopo un cambio di segno in $\mathbb{R}$, sia $S^7 \times [a, \infty) \subset F(\Sigma \times (0, \infty))$. Poni
$$ U = F(\Sigma \times [0, \infty)) , \qquad W = U \cap \bigl( S^7 \times (-\infty, a] \bigr) . $$
$W$ è un sottoinsieme chiuso di $S^7 \times [-a, a]$. Quindi è una varietà compatta con bordo $\Sigma_0 \sqcup (S^7 \times a)$.

*È un h-cobordismo.* $U$ è l'unione di $W$ e $S^7 \times [a, \infty)$. Spingi la seconda parte verso $S^7 \times a$. Quindi $W$ è un retratto per deformazione di $U$. L'inclusione $\Sigma_0 \to U$ è un'equivalenza omotopica, e lo è anche $\Sigma_0 \to W$. Quindi $W$ è semplicemente connessa e $H_*(W, \Sigma_0) = 0$. Per la @prop:hcob-homology-form $W$ è un h-cobordismo.

*Fine.* Per la parte 1 del @cor:hcob-diffeomorphic $\Sigma \cong \Sigma_0 \cong S^7$. Questa è una contraddizione.
:::

::: solution exr:exot-codimension-one
*Da 1 a 3.* $S^n$ è l'equatore di $S^{n+1}$.

*Da 3 a 2.* Sia $\Sigma \subset S^{n+1}$ la sottovarietà. I primi due passi nella soluzione dell'@exr:hcob-schoenflies usano solo il fatto che l'ipersuperficie è semplicemente connessa. Quindi $\Sigma$ divide $S^{n+1}$ in due parti, e le loro chiusure $P$ e $P'$ sono compatte, semplicemente connesse con bordo $\Sigma$. Il terzo passo usa solo il fatto che l'ipersuperficie ha l'omologia di $S^n$. Quindi $P$ ha l'omologia di un punto.

*Da 2 a 1.* Sia $\Sigma = \partial P$. Allora $P$ ha dimensione $n + 1 \geq 6$, e $P$ e $\partial P$ sono semplicemente connesse. Per il @thm:hcob-disc $P \cong D^{n+1}$. Quindi $\Sigma \cong S^n$.

Un'ipersuperficie in $\mathbb{R}^{n+1}$ lo è anche in $S^{n+1} = \mathbb{R}^{n+1} \cup \{\infty\}$. Quindi nessuna sfera esotica lo è.
:::

::: solution exr:exot-other-functions
1. Per l'@eq:exot-gluing con $h + j = -1$ si ha $u' = u/|u|^2$ e $v' = |u| \, u^hvu^j$. Quindi
$$ u'' = v'u' = \frac{u^h v u^{j+1}}{|u|} = \frac{u^h v u^{-h}}{|u|} . $$
Quindi $\operatorname{Re}(u'') = \operatorname{Re}(v)/|u|$ e $|u''| = 1/|u|$. Come nell'@eq:exot-function-second si ha $f = \operatorname{Re}(u'')/\sqrt{1 + |u''|^2}$. L'applicazione $(u', v') \mapsto (v'u', v')$ è un diffeomorfismo di $\mathbb{H} \times S^3$ con inversa $(u'', v') \mapsto ((v')^{-1}u'', v')$. Quindi $f$ è liscia nella seconda carta. Per l'@eq:exot-no-critical non ha punti critici lì. Nella prima carta la funzione coincide con quella del @thm:exot-topological-sphere. I punti critici sono quindi $(0, 1)$ con valore $1$ e indice $7$, e $(0, -1)$ con valore $-1$ e indice $0$.
2. Risolvi l'@eq:exot-gluing rispetto a $u$ e $v$. Si ottiene $u = u'/|u'|^2$ e
$$ v = |u|^{h+j}u^{-h}v'u^{-j} = \frac{(u')^{-h}v'(u')^{-j}}{|u'|^{-h-j}} . $$
Quindi se si scambiano i nomi delle due carte, $M_{h,j}$ diventa $M_{-h,-j}$. Per $h + j = 1$ i nuovi numeri hanno somma $-1$ e $g$ è la funzione della parte 1. I suoi punti critici sono $u' = 0$, $v' = \pm 1$. Sono non degeneri con indici $7$ e $0$. Su $S^7 = M_{1,0}$ questa è la funzione $\operatorname{Re}(a)$ e $f$ è $\operatorname{Re}(b)$.
:::

::: solution exr:exot-e8-minors
1. Comincia dall'estremo del ramo con $q$ vertici, va' al vertice centrale e poi lungo il ramo con due vertici. Questa è una catena di $q + 3$ vertici, e il vertice centrale ha numero $q + 1$. Il vertice singolo è l'ultimo. Per l'@exr:exot-chain-determinant i primi $q + 3$ minori sono $2, 3, \dots, q + 4$. Per l'ultimo sviluppa lungo l'ultima riga, che ha l'elemento $1$ nella colonna $q + 1$ e $2$ in fondo:
$$ \det A_q = 2(q + 4) - \det C . $$
Qui $C$ è la matrice della catena privata del vertice $q + 1$. Si spezza in due catene, una con $q$ e una con $2$ vertici. Quindi $\det C = 3(q + 1)$, e $\det A_q = 2q + 8 - 3q - 3 = 5 - q$.
2. Per $q = 4$ i minori sono $2, 3, 4, 5, 6, 7, 8, 1$. Sono tutti positivi, quindi la matrice è definita positiva per il criterio dei minori principali, e la segnatura è $8$.
3. Per $q = 6$ ci sono dieci vertici. I minori sono $2, 3, \dots, 10, -1$. I primi nove mostrano che la forma è definita positiva su un sottospazio di dimensione $9$. Il determinante è negativo, quindi c'è una direzione negativa. La segnatura è $9 - 1 = 8$. Il determinante è $-1$, quindi la dimostrazione della @prop:exot-e8-plumbing funziona: il bordo $\Sigma$ è una sfera di omotopia, $p_1 = 0$ e $\ell = -8 \equiv 6$. Inoltre $28\mu(\Sigma) = -4 \cdot 8/32 = -1$, il numero di $\Sigma_E$. Per il @thm:exot-eells-kuiper $\Sigma \cong \Sigma_E$ con l'orientazione conservata.
:::

::: solution exr:exot-seven-classes
1. Sia $\Sigma_r$ la somma connessa di $r$ copie di $M_{2,-1}$, per $r = 0, 1, \dots, 6$, con $\Sigma_0 = S^7$. Per il @thm:exot-milnor-invariant si ha $\ell(\Sigma_r) = r$ in $\mathbb{Z}/7$. Quindi i sette numeri sono distinti e non esiste nessun diffeomorfismo che conservi l'orientazione fra due di essi.
2. Prendi $\Sigma_0, \Sigma_1, \Sigma_2, \Sigma_3$. Un diffeomorfismo fra $\Sigma_r$ e $\Sigma_s$ dà $r \equiv s$ oppure $r \equiv -s$ modulo $7$. Per $r$ e $s$ distinti compresi fra $0$ e $3$ questo è impossibile, poiché $0 < r + s < 7$. Tutte e quattro sono sfere di omotopia, quindi per il @thm:hcob-poincare sono omeomorfe a $S^7$. Trasporta i loro atlanti su $S^7$ con omeomorfismi.
:::

::: solution exr:exot-minus-point
Sia $f \colon D^n \to \Sigma$ un embedding con $f(\mathbf{0}) = p$. Scegli un diffeomorfismo $\alpha \colon (0, 1] \to (\frac12, 1]$ che è l'identità vicino a $1$. L'applicazione $f(\rho u) \mapsto f(\alpha(\rho)u)$ per $0 < \rho \leq 1$, e l'identità fuori da $f(D^n)$, è un diffeomorfismo da $\Sigma \setminus \{p\}$ a $\Sigma \setminus f(\frac12D^n)$. Il secondo insieme è l'interno della varietà compatta $\Sigma \setminus f(\frac12 \operatorname{int} D^n)$. Per la parte 1 del @thm:hcob-poincare questa varietà è diffeomorfa a $D^n$. Un diffeomorfismo manda l'interno nell'interno. Quindi $\Sigma \setminus \{p\} \cong \operatorname{int} D^n \cong \mathbb{R}^n$.

«Esotica» dipende solo dal modo in cui viene aggiunto il punto $p$. Una carta intorno a $p$ stabilisce quali funzioni su $\mathbb{R}^7$ sono lisce all'infinito. Per $S^7$ si tratta delle funzioni lisce in $x/|x|^2$. Per una sfera esotica sono altre funzioni, e nessun diffeomorfismo di $\mathbb{R}^7$ trasforma le une nelle altre.
:::

::: solution exr:exot-mapping-class
1. Per la parte 1 della @prop:exot-twisted $\Sigma_\varphi$ è omeomorfa a $S^7$, quindi è una sfera di omotopia orientata. Siano $\varphi_0$ e $\varphi_1$ isotopi. Per la parte 1 della @prop:tubn-isotopic-gluing esiste un diffeomorfismo da $\Sigma_{\varphi_0}$ a $\Sigma_{\varphi_1}$ che è l'identità sul primo disco. Quindi conserva l'orientazione.
2. Sia $r$ una riflessione di $D^7$. Sia $f$ l'inclusione del secondo disco in $\Sigma_\varphi$ dopo $r$. Il secondo disco ha l'orientazione di $-D^7$, quindi $f$ conserva l'orientazione. Sia $g$ l'inclusione del primo disco in $\Sigma_\psi$ dopo $r$. Inverte l'orientazione. Calcoliamo $\Sigma_\varphi \# \Sigma_\psi$ con $f$ e $g$. Il primo disco di $\Sigma_\varphi$ e il secondo disco di $\Sigma_\psi$ restano. Un punto di bordo $x$ del primo disco è il punto $\varphi(x)$ del secondo disco di $\Sigma_\varphi$, che è $f(r\varphi(x))$. L'applicazione di incollaggio $g \circ f^{-1}$ lo manda in $g(r\varphi(x))$, il punto $\varphi(x)$ del primo disco di $\Sigma_\psi$. Questo è il punto $\psi(\varphi(x))$ del secondo disco. Quindi il risultato è $D^7 \cup_{\psi\varphi} (-D^7) = \Sigma_{\psi\varphi}$. Poiché $\Theta_7$ è commutativo, $[\Sigma_{\psi\varphi}] = [\Sigma_\varphi] + [\Sigma_\psi]$ mostra che l'applicazione è un omomorfismo.
3. È suriettiva per la parte 3 della @prop:exot-twisted. Per la parte 2 di questa proposizione e la parte 3 del @thm:exot-group il nucleo è costituito dalle classi di tutti i $\varphi$ che si prolungano a un diffeomorfismo di $D^7$. Quindi $\Theta_7$ è il gruppo di tutti i diffeomorfismi di $S^6$ che conservano l'orientazione modulo quelli che si prolungano a $D^7$.
:::

::: solution exr:exot-brieskorn
Questo è un teorema di Brieskorn [@brieskorn1966]. Mostriamo il primo passo, citiamo due fatti e facciamo il conteggio.

*Il link è una varietà.* Sia $f = \sum z_i^{a_i}$. Il gradiente di $f$ ha come componenti $a_iz_i^{a_i - 1}$, quindi $0$ è un valore regolare di $f$ lontano dall'origine. Sia $m$ il minimo comune multiplo degli $a_i$. Per $t > 0$ l'applicazione $z_i \mapsto t^{m/a_i}z_i$ moltiplica $f$ per $t^m$. Quindi manda l'insieme $f = 0$ in se stesso. La norma cresce con $t$ e la sua derivata non è $0$. Così la sfera $|z| = 1$ incontra $f = 0$ in modo trasversale e il link è una varietà chiusa di dimensione $7$.

*Due fatti.* Per $\delta \neq 0$ abbastanza piccolo l'insieme $F = \{ f = \delta, |z| \leq 1 \}$ è una 8-varietà compatta, parallelizzabile e 3-connessa, e il suo bordo è diffeomorfo al link. Brieskorn dimostra che per questi esponenti il link è una sfera di omotopia. Calcola inoltre la segnatura: a meno di un segno comune $\sigma(F) = n_+ - n_-$. Qui $n_+$ è il numero di tutti gli $(i_1, \dots, i_5)$ con $0 < i_l < a_l$ la cui somma $s = \sum i_l/a_l$ è compresa tra $0$ e $1$ modulo $2$, e $n_-$ è il numero di quelli con $s$ compresa tra $1$ e $2$ modulo $2$.

*Il conteggio.* Sia $a = (6r - 1, 3, 2, 2, 2)$. Allora $s = \frac32 + \frac{i}{3} + x$ con $i \in \{1, 2\}$ e $x = \frac{l}{6r - 1}$, $0 < l < 6r - 1$. Per $i = 1$ il numero $s$ sta tra $0$ e $1$ modulo $2$ esattamente se $x > \frac16$. Questo significa $l \geq r$, e ci sono $5r - 1$ valori di $l$ di questo tipo. Per $i = 2$ la condizione è $x < \frac56$, e con $x \mapsto 1 - x$ si ottengono di nuovo $5r - 1$ valori. Quindi $n_+ = 10r - 2$. Ci sono $2(6r - 2)$ termini, e $n_- = 2r - 2$. Perciò $\sigma(F) = \pm 8r$.

*La classe.* $F$ è parallelizzabile, quindi $p_1 = 0$. Per l'@eq:exot-eells-kuiper si ha $28\mu = \mp 4 \cdot 8r/32 = \mp r$. Per $r = 1, \dots, 28$ questi sono tutti i numeri modulo $28$. Per il @thm:exot-eells-kuiper i link rappresentano tutti gli elementi di $\Theta_7$. Per $r = 28$ si ottiene la sfera standard.
:::

::: solution exr:exot-gromoll-meyer
Questo è un teorema di Gromoll e Meyer [@gromollmeyer1974]. Mostriamo che il quoziente è una varietà e descriviamo il resto.

*L'azione è libera.* Sia $A = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$. Allora $q \cdot A = \begin{pmatrix} qa\bar{q} & qb \\ qc\bar{q} & qd \end{pmatrix}$. Le colonne di $A$ hanno lunghezza $1$, quindi $b$ e $d$ non sono tutti e due $0$. Se $q \cdot A = A$, allora $qb = b$ e $qd = d$, e quindi $q = 1$. Il gruppo $S^3$ è compatto. Quindi il quoziente $\Sigma$ è una varietà liscia di dimensione $\dim Sp(2) - 3 = 10 - 3 = 7$.

*La curvatura.* $Sp(2)$ è un gruppo compatto con una metrica invariante a sinistra e a destra. La sua curvatura sezionale è $\frac14|[X, Y]|^2 \geq 0$ per $X$ e $Y$ ortonormali. Il gruppo $S^3$ agisce per isometrie. Quindi il quoziente ha una metrica per la quale la proiezione conserva le lunghezze dei vettori perpendicolari alle orbite. Per una formula di O'Neill la curvatura del quoziente è almeno quella del piano corrispondente sopra. Quindi non è mai negativa.

*Quale varietà?* Nell'articolo $\Sigma$ viene identificata con uno dei fibrati di Milnor su $S^4$ il cui numero $\ell$ non è $0$. Allora il @thm:exot-seven-spheres mostra che è esotica. Questa parte non la dimostriamo.
:::

::: solution exr:exot-boundary-orders
Chiama `BoundaryOrders(25)`, poiché $4 \cdot 25 - 1 = 99$. L'elenco ha $24$ elementi. I primi nove sono nella tabella della @sec:exot-computing. Alcuni degli altri sono:

| $k$ | dimensione | ordine di $bP_{4k}$ | cifre |
| --- | --- | --- | --- |
| 11 | 43 | 341653284209033216 | 18 |
| 12 | 47 | 8316321134799694594048 | 22 |
| 13 | 51 | 740764429532373450752 | 21 |
| 24 | 95 | 55552840215877228416487781563639526990270253279022678016 | 56 |
| 25 | 99 | 6275595633711632555934157060425864943527467403792351232 | 55 |

Quindi l'ordine in dimensione $99$ ha $55$ cifre. Gli ordini non crescono con $k$: l'ordine in dimensione $95$ è maggiore.

*Un primo.* Scrivi l'ordine come $2^{2k-2} \cdot (2^{2k-1} - 1) \cdot c$, dove $c$ è il numeratore. Il fattore $2^{2k-1} - 1$ è dispari e maggiore di $1$. Quindi l'ordine è una potenza di $2$ per un primo esattamente quando $2^{2k-1} - 1$ è primo e $c$ è una potenza di $2$. Per $2k - 1 \leq 49$ il numero $2^{2k-1} - 1$ è primo esattamente per $2k - 1 = 3, 5, 7, 13, 17, 19, 31$, cioè per $k = 2, 3, 4, 7, 9, 10, 16$. I numeratori per questi valori di $k$ sono
$$ 1, \ 2, \ 1, \ 2, \ 87734, \ 174611, \ 7709321041217 . $$
Gli ultimi tre non sono potenze di $2$. Quindi la risposta è $k = 2, 3, 4, 7$ e gli ordini sono $4 \cdot 7$, $32 \cdot 31$, $64 \cdot 127$ e $8192 \cdot 8191$. Il programma trova lo stesso elenco quando divide ogni ordine per la sua potenza di $2$ e verifica il resto con `ProbablyPrime`. Per un numero che non è primo questo test può fallire solo con una probabilità piccola.
:::

::: solution exr:exot-lean-values
Il numero $(k^2 - 1) \bmod 7$ dipende solo da $k \bmod 7$. Così l'insieme infinito diventa l'elenco dei sette resti. La tattica `omega` dimostra che uno di loro si presenta e `simp` calcola ogni caso.

```lean
import Mathlib.LinearAlgebra.Matrix.Cartan.Basic
import Mathlib.Algebra.Ring.Parity
import Mathlib.Tactic

theorem milnor_values (k : ℤ) (_hk : Odd k) :
    (k ^ 2 - 1) % 7 = 0 ∨ (k ^ 2 - 1) % 7 = 1 ∨
      (k ^ 2 - 1) % 7 = 3 ∨ (k ^ 2 - 1) % 7 = 6 := by
  have h : k % 7 = 0 ∨ k % 7 = 1 ∨ k % 7 = 2 ∨ k % 7 = 3 ∨
      k % 7 = 4 ∨ k % 7 = 5 ∨ k % 7 = 6 := by omega
  rcases h with h | h | h | h | h | h | h <;>
    simp [pow_two, Int.sub_emod, Int.mul_emod, h]

theorem all_values : ∀ r ∈ ({0, 1, 3, 6} : Finset ℤ),
    ∃ k : ℤ, Odd k ∧ (k ^ 2 - 1) % 7 = r := by
  intro r hr
  simp only [Finset.mem_insert, Finset.mem_singleton] at hr
  rcases hr with rfl | rfl | rfl | rfl
  · exact ⟨1, ⟨0, by norm_num⟩, by norm_num⟩
  · exact ⟨3, ⟨1, by norm_num⟩, by norm_num⟩
  · exact ⟨5, ⟨2, by norm_num⟩, by norm_num⟩
  · exact ⟨7, ⟨3, by norm_num⟩, by norm_num⟩

theorem plumbing_does_not_close (p₂ : ℤ) : 45 * 8 ≠ 7 * p₂ := by
  omega

#check @CartanMatrix.E₈_det
```

L'ipotesi che $k$ sia dispari non viene usata, per questo il suo nome inizia con il segno `_`. Non è un caso: $k$ e $k + 7$ hanno lo stesso resto modulo $7$ e uno dei due è dispari. Il secondo teorema mostra che si ottengono tutti e quattro i valori, per $k = 1, 3, 5, 7$. Il terzo afferma che $p_2 = 45 \cdot 8/7$ non è un numero intero. Questo è l'ultimo passo per il plumbing.

Il determinante della matrice di plumbing è presente anche in Mathlib. La riga `#check @CartanMatrix.E₈_det` stampa un teorema: il determinante della matrice di Cartan di $E_8$ è $1$. Quella matrice ha $-1$ in corrispondenza di ogni arco al posto del nostro $1$. Colora i vertici dell'albero con due colori in modo che ogni arco abbia tutti e due i colori. Cambia il segno di tutte le righe e colonne di un colore. Allora ogni elemento fuori diagonale cambia segno una volta, la diagonale resta invariata e il determinante non cambia.
:::
