---
title: Soluzioni
source: content/G12-lie-groups/08-maximal-tori/solutions.md
source_hash: "2d4f2d34"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mtor-opening
1. Sì. La rotazione di $180^\circ$ attorno a un asse perpendicolare a $u$ trasforma $u$ in $-u$. La rotazione di $\theta$ attorno a $-u$ è la rotazione di $-\theta$ attorno a $u$.
2. Tutti e due gli angoli sono $180^\circ$.
3. I due angoli possono essere scambiati e tutti e due i segni possono essere cambiati contemporaneamente. Con il loro prodotto e l'identità si ottengono $4$ modifiche. Il @pit:mtor-even mostra per una coppia di angoli che un singolo segno non può cambiare.
:::

::: answer chk:mtor-tori
1. Per $(e^i, e^{2i})$ si ha $x_1 = \frac{1}{2\pi}$ e $x_2 = \frac{2}{2\pi}$. Quindi $2x_1 - x_2 = 0$ e questo non è un generatore. Per $e^i$ il numero $x_1 = \frac{1}{2\pi}$ è irrazionale, quindi questo è un generatore.
2. $i\mathfrak{t}$ è formato dalle matrici $\operatorname{diag}(a, -a)$ con $a$ reale. $X_*(T)$ è formato da quelle con $a \in \mathbb{Z}$. $X^*(T)$ è formato dalle $m\theta_1$ con $m \in \mathbb{Z}$, dove $\theta_1$ è la funzione $a$.
3. In un gruppo finito l'unico toro è $\{e\}$. In un toro $T$ l'unico toro massimale è $T$.
:::

::: answer chk:mtor-weyl-group
1. Allora $T = G = N(T)$, quindi $W$ è banale.
2. Il toro massimale è $T = SO(2)$. È normale, quindi $N(T) = O(2)$ e $W$ ha due elementi. Una riflessione agisce su $T$ con $t \mapsto t^{-1}$.
3. Per esempio $\begin{pmatrix} 0 & 1 & 0 \\ -1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}$, con determinante $1$.
:::

::: answer chk:mtor-conjugacy
1. $2 + 2 = 4$.
2. Sia $s$ questo elemento. Se $q(gT, t) = s$, allora $t = g^{-1}sg \in T$ ha ordine $2$. Quindi $t = s$ e $g$ commuta con $s$. Per l'@ex:mtor-weyl-su2 e l'@ex:mtor-centralizer-so3 si ha $g \in N(T)$. Quindi ci sono due preimmagini, $(T, s)$ e $(nT, s)$. L'applicazione $\operatorname{Ad}(s^{-1})$ è $-1$ su $\mathfrak{m}$, che ha dimensione $2$. Quindi il determinante è $(-2)^2 = 4$.
3. Le matrici scalari sono centrali. Viceversa, una matrice centrale appartiene al toro diagonale, quindi è $\operatorname{diag}(a, b)$. Appartiene anche al toro delle matrici unitarie con autovettori $(1, 1)$ e $(1, -1)$. Allora $(a, b)$ è un multiplo di $(1, 1)$, quindi $a = b$.
:::

::: answer chk:mtor-centralizers
1. Una matrice che commuta con $S$ lascia invariante il piano delle prime due coordinate e il terzo asse. Quindi $Z_G(S) = U(2) \times U(1)$, come matrici a blocchi.
2. Tre numeri di valore assoluto $1$ con somma $0$ sono $z, z\omega, z\omega^2$. Il loro prodotto è $z^3 = 1$, quindi sono $1, \omega, \omega^2$. Gli angoli sono $\frac{2\pi}3, 0, -\frac{2\pi}3$. Questo è il punto al centro del triangolo.
3. Sì, la matrice di permutazione che scambia i due vettori della base trasforma uno nell'altro per coniugio. In un toro il coniugio non fa nulla, quindi due elementi sono coniugati solo se sono uguali.
:::

::: answer chk:mtor-roots
1. $\Phi$ genera $i\mathfrak{t}^*$ esattamente quando nessun $H \ne 0$ in $i\mathfrak{t}$ soddisfa $\alpha(H) = 0$ per tutte le $\alpha$. Per l'@eq:mtor-root-spaces questi $H$ formano $i\mathfrak{z}$. Per il @cor:gliea-center $\mathfrak{z}$ è l'algebra di Lie di $Z(G)$. È $0$ esattamente quando il gruppo compatto $Z(G)$ è discreto, cioè finito.
2. Per $SU(2)$ la funzione $\theta_1$ è una base di $X^*(T)$, e $\alpha = 2\theta_1$. Per $SO(3)$ la base $H_1$ di $X_*(T)$ soddisfa $\alpha(H_1) = 1$ per l'@ex:mtor-coroots. Quindi $\alpha$ è una base di $X^*(T)$.
3. $n_\alpha^2 = \varphi_\alpha(J^2) = \varphi_\alpha(-I)$. Questo vale $-I$ per $U(2)$ e $I$ per $SO(3)$.
:::

::: answer chk:mtor-weyl-roots
1. I riflessi sono $\theta_1 = \theta_2$ e $\theta_1 = -\theta_2$. Dividono il piano in $4$ camere. $W$ è composto da $e$, dallo scambio degli angoli, dallo scambio con cambio di tutti e due i segni, e dal cambio di tutti e due i segni.
2. Tre punti. Lo stabilizzatore è composto da $e$ e dallo scambio delle prime due componenti.
3. Le radici sono $\pm2\theta_1$ e $\pm2\theta_2$, con i due cerchi di $SU(2) \times SU(2)$. Quindi $W$ è composto dai $4$ cambi di segno di $\theta_1$ e $\theta_2$. Lo spazio $i\mathfrak{t}$ è $\mathbb{R}^3$ e una camera è il prodotto di un quadrante aperto e di una retta.
:::

::: answer chk:mtor-classical
1. Le radici assumono come valori $e^{i\theta_1}$, $e^{i\theta_2}$, $e^{i(\theta_1 \pm \theta_2)}$ e i loro inversi. Per $R(\pi, 0)$ il secondo vale $1$, quindi questo elemento è singolare. Per $R(\pi, \frac\pi2)$ i valori sono $-1$, $i$, $-i$, $i$, quindi è regolare.
2. Qui $e^\alpha$ è iniettiva su $T$ per il controllo 2 della Sezione 8.6. Quindi $U_\alpha = S_\alpha = \{I\}$ e $K_\alpha = G$. L'insieme singolare è $\{I\}$.
3. Tutti e due hanno dimensione $10$ e $|W| = 8$. Il centro è $\{I\}$ per $SO(5)$ e $\{\pm I\}$ per $Sp(2)$.
:::

::: answer chk:mtor-computing
1. $Q(v_1, v_2, v_3) = (v_3, v_1, v_2)$, quindi $Qx = x$ e $x$ genera una retta. Un autovettore perpendicolare ad esso è $x' = \frac{1}{\sqrt2}(1, -1, 0)$. Allora $Qx' = \frac{1}{\sqrt2}(0, 1, -1)$ e $c = -\frac12$. Quindi $Qx' + \frac12x' = \frac{1}{2\sqrt2}(1, 1, -2)$. La sua lunghezza è $\frac{\sqrt3}2$ e $y = \frac{1}{\sqrt6}(1, 1, -2)$. L'angolo è di $120^\circ$. Le colonne $x', y, x$ di $P$ hanno determinante $1$.
2. Gli angoli in $[0, 2\pi)$ sono $\pi, \pi, 0$ con somma $2\pi$. Quindi $k = 1$ e il punto è $(\pi, 0, -\pi)$. È il punto medio di uno spigolo, dove $\theta_3 = \theta_1 - 2\pi$.
3. Il nucleo di $\operatorname{ad} X$ è costituito dalle matrici in $\mathfrak{su}(3)$ con un blocco di dimensione $2$ e un blocco di dimensione $1$. Ha dimensione $4$ e non è abeliano. Il controllo nel passo 6 lo rivela. La radice $\theta_1 - \theta_2$ è $0$ in $X$.
:::

## Esercizi

::: solution exr:mtor-so4
$T$ è costituito dalle $R(\theta_1, \theta_2)$. Per la @prop:mtor-classical $W$ ha $4$ elementi. Le matrici corrispondenti sono: $I$; la matrice di permutazione che scambia $\mathbf{e}_1$ con $\mathbf{e}_3$ e $\mathbf{e}_2$ con $\mathbf{e}_4$; la matrice $\operatorname{diag}(1, -1, 1, -1)$, che cambia tutti e due i segni; e il prodotto delle ultime due. Tutte hanno determinante $1$.
:::

::: solution exr:mtor-seven-cycle
Numera le coordinate lungo il ciclo. Come nell'@ex:mtor-shift, i vettori con coordinate $\cos(2\pi jk/7)$ e $\sin(2\pi jk/7)$ generano un piano ruotato di $\frac{2\pi k}7$, per $k = 1, 2, 3$. Il vettore $(1, \dots, 1)$ è fisso. Quindi gli angoli sono $\frac{360^\circ}7k$ per $k = 1, 2, 3$, cioè circa $51.4^\circ$, $102.9^\circ$ e $154.3^\circ$.
:::

::: solution exr:mtor-diag-i
$A = d(\frac\pi2)$ e $A^{-1} = d(-\frac\pi2)$. Per l'@eq:mtor-j funziona $g = J$. Tutte le soluzioni sono gli elementi di $JT$, perché $T$ è il centralizzatore di $A$ in $SU(2)$.
:::

::: solution exr:mtor-product-rank
I gradi sono $3$, $2$ e $3$, quindi il grado è $8$. Il normalizzatore di $T_1 \times T_2 \times T_3$ è il prodotto dei normalizzatori. Quindi $|W| = 3! \cdot 2^2 2! \cdot 2^3 3! = 6 \cdot 8 \cdot 48 = 2304$.
:::

::: solution exr:mtor-independent
Sia $\lambda \in X^*(T)$ e $c = e^\lambda(t)$, quindi $e^\lambda(t^n) = c^n$. Per $\lambda = 0$ tutte le medie valgono $1$ e $\int_T 1 = 1$. Per $\lambda \ne 0$ si ha $c \ne 1$, perché i numeri sono indipendenti. Allora
$$ \Big| \frac1N\sum_{n=1}^N c^n \Big| = \frac1N\Big| \frac{c(c^N - 1)}{c - 1} \Big| \le \frac{2}{N|c - 1|} \to 0 . $$
Anche l'integrale di $e^\lambda$ è $0$: scegli $s \in T$ tale che $e^\lambda(s) \ne 1$. Poiché la misura è invariante, $\int e^\lambda = e^\lambda(s)\int e^\lambda$. Quindi l'enunciato vale per le somme finite dei $e^\lambda$ e per loro parti reali e immaginarie.

Le funzioni reali tra le somme finite delle $e^\lambda$ formano un'algebra, perché $e^\lambda e^\mu = e^{\lambda + \mu}$. Contiene le costanti e separa i punti: due punti diversi di $U(1)^r$ differiscono in una coordinata, e la sua parte reale o immaginaria è diversa. Per il @thm:sw-stone-weierstrass l'algebra è densa nelle funzioni continue reali. Sia $|f - g| \le \varepsilon$ con $g$ nell'algebra. Allora le medie di $f$ e $g$ differiscono al più di $\varepsilon$, e likewise gli integrali. Così le medie di $f$ sono entro $3\varepsilon$ da $\int_T f$ per $N$ sufficientemente grande. Per $f$ complessa prendi le due parti.

Se le potenze di $t$ non incontrassero un insieme aperto non vuoto $U$, prendi una funzione continua $f \ge 0$ che è $0$ fuori da $U$ e non identicamente nulla. Tutte le medie sarebbero $0$, ma $\int_T f > 0$. Quindi le potenze sono dense.
:::

::: solution exr:mtor-powers
Per il @cor:mtor-exp-onto $x = \exp X$ con $X \in \mathfrak{g}$. Poni $y = \exp(\frac1kX)$. Allora $y^k = \exp X = x$.

Sia $y \in SL(2, \mathbb{R})$ con $y^2 = \operatorname{diag}(-2, -\frac12)$. Allora $y$ commuta con $y^2$, che ha due autovalori distinti. Quindi $y$ è diagonale a coefficienti reali, e i coefficienti di $y^2$ non sono negativi. Questa è una contraddizione.
:::

::: solution exr:mtor-abelian-so3
La risposta è: i gruppi $T_u$ di tutte le rotazioni attorno a un asse $u$, e i gruppi formati da $I$ e dalle rotazioni di $180^\circ$ attorno a tre assi perpendicolari.

Sia $A$ un sottogruppo abeliano massimale. *Caso 1: qualche $a \in A$ ha un angolo diverso da $0$ o $180^\circ$.* Sia $u$ il suo asse e $\theta$ il suo angolo, e sia $g \in A$. Poiché $g$ commuta con $a$, esso lascia invariante la retta dei vettori fissi di $a$, quindi $gu = \pm u$. Se $gu = -u$, allora $a = gag^{-1}$ è la rotazione di angolo $\theta$ attorno a $-u$. Questa è $a^{-1}$, e $a \ne a^{-1}$. Quindi $gu = u$ e $g \in T_u$. Quindi $A \subseteq T_u$, e $A = T_u$ perché $A$ è massimale.

*Caso 2: tutti gli elementi di $A$ tranne $I$ sono rotazioni di $180^\circ$.* Il gruppo $\{I\}$ non è massimale. Sia $a \in A$ la rotazione di $180^\circ$ attorno a $u$. Il gruppo $\{I, a\}$ è contenuto in $T_u$, quindi non è massimale. Quindi $A$ contiene una rotazione $b \ne a$ di $180^\circ$ attorno a un asse $v$. Poiché $b$ lascia invariata la retta $\mathbb{R}u$ e $v \ne \pm u$, si ha $bu = -u$, quindi $v$ è perpendicolare a $u$. Nella base $u, v, u \times v$ si ha $a = \operatorname{diag}(1, -1, -1)$ e $b = \operatorname{diag}(-1, 1, -1)$. Una rotazione che commuta con $a$ e $b$ lascia fissi tutti gli autospazi comuni, cioè i tre assi. È quindi diagonale con elementi $\pm 1$, e $A$ è contenuta nel gruppo delle quattro matrici di questo tipo con determinante $1$. Questo gruppo è abeliano, quindi $A$ vi coincide.

Tutti e due i tipi di gruppi sono massimali: per $T_u$ per l'argomento del caso 1, e per il gruppo di Klein per l'ultimo argomento del caso 2.
:::

::: solution exr:mtor-weyl-even
Sia $G = SO(2n + 1)$, sia $H = SO(2n)$ e sia $T$ il toro massimale comune. Un elemento del normalizzatore di $T$ in $G$ conserva la retta dei vettori fissati da $T$, l'ultimo asse. Quindi è una matrice a blocchi con $h \in O(2n)$ e un elemento $\varepsilon = \det h = \pm1$. Appartiene a $H$ esattamente quando $\varepsilon = 1$. Per gli elementi di $T$ questo vale, quindi $\varepsilon$ è un omomorfismo dal gruppo di Weyl di $G$ a $\{\pm1\}$. Il gruppo di Weyl di $H$ è il suo nucleo.

Lo scambio di due piani di coordinate è il prodotto di due scambi di vettori di base, quindi $\varepsilon = 1$. Il cambio di segno di un angolo si ottiene con una riflessione del suo piano, quindi $\varepsilon = -1$. Quindi il nucleo è formato dalle permutazioni con un numero pari di cambi di segno. Il suo ordine è $2^{n-1}n!$.
:::

::: solution exr:mtor-trivial-weyl
Sia $G_0$ la componente dell'identità di $G$. È un gruppo di Lie compatto e connesso, e $T \subseteq G_0$ è un toro massimale di esso. Il suo gruppo di Weyl è contenuto in $N(T)/T$, quindi è banale. Per la parte 3 del @thm:mtor-weyl-roots si ha $G_0 = T$. La componente dell'identità è un sottogruppo normale di $G$. Quindi $G = N(G_0) = N(T) = T$.
:::

::: solution exr:mtor-fixed-points
Il punto $gT$ è fisso esattamente quando $sgT = gT$ per ogni $s \in T$. Questo significa che $g^{-1}sg \in T$ per ogni $s$, quindi $g^{-1}Tg \subseteq T$. Tutti e due sono tori della stessa dimensione, quindi coincidono, e $g \in N(T)$. Quindi i punti fissi sono i $|W|$ punti $nT$. Per $SU(2)$ e $S^2$ come nell'@ex:mtor-degree-two, $T$ fa ruotare la sfera attorno all'asse $\mathbf{i}$. I punti fissi sono $\mathbf{i}$ e $-\mathbf{i}$.
:::

::: solution exr:mtor-order-two
Per il @cor:mtor-classes cerchiamo gli elementi di ordine $2$ in $T$, a meno di $W$. In $SU(4)$ sono le matrici diagonali con elementi $\pm1$ diverse da $I$. Il determinante è $1$, quindi il numero di elementi uguali a $-1$ è $2$ o $4$. $W$ permuta gli elementi. Quindi ci sono due classi, quella di $\operatorname{diag}(-1, -1, 1, 1)$ e quella di $-I$.

In $SO(5)$ sono le $R(\theta_1, \theta_2)$ con $\theta_j \in \{0, \pi\}$, non tutte e due $0$. Lo scambio degli angoli appartiene a $W$. Quindi ci sono due classi, quelle di $R(\pi, 0)$ e $R(\pi, \pi)$. Hanno due e quattro autovalori uguali a $-1$.
:::

::: solution exr:mtor-full-rank
Sia $T'$ un toro massimale di $H$. È un toro di $G$ di dimensione $\operatorname{rank} G$. Appartiene a un toro massimale di $G$, che ha la stessa dimensione, quindi è un toro massimale di $G$. Per il @cor:mtor-center $Z(G) \subseteq T' \subseteq H$. Per $G = SU(2)$ e $H = \{I\}$ il centro $\{\pm I\}$ non appartiene a $H$.
:::

::: solution exr:mtor-hunt
*Parte 1.* Sia $T = \exp\mathfrak{t}$ (@prop:mtor-maximal) e sia $H_0 \in \mathfrak{t}$ tale che $\exp H_0$ sia un generatore topologico di $T$. Se $[H_0, Y] = 0$, allora $\operatorname{Ad}(\exp H_0)Y = Y$. Quindi $\operatorname{Ad}(s)Y = Y$ per ogni $s \in T$, e $Y$ commuta con $\mathfrak{t}$. Poiché $\mathfrak{t}$ è massimale, $Y \in \mathfrak{t}$.

*Parte 2.* Usa un prodotto scalare che $\operatorname{Ad}(G)$ lascia invariante. L'orbita è compatta, quindi esiste un punto più vicino $X'$. Tutti i punti dell'orbita hanno la stessa lunghezza, quindi $\langle X', H_0 \rangle$ è il valore massimo di $\langle \cdot, H_0 \rangle$ sull'orbita. Per $Y \in \mathfrak{g}$ la funzione $s \mapsto \langle \operatorname{Ad}(\exp sY)X', H_0 \rangle$ ha un massimo in $s = 0$. Quindi la sua derivata in quel punto è $0$:
$$ 0 = \langle [Y, X'], H_0 \rangle = -\langle [X', Y], H_0 \rangle = \langle Y, [X', H_0] \rangle . $$
Questo vale per ogni $Y$, quindi $[X', H_0] = 0$. Per la parte 1, $X' \in \mathfrak{t}$.

*Parte 3.* Sia $H'_0 \in \mathfrak{t}'$ come nella parte 1 per $\mathfrak{t}'$. Per la parte 2 esiste un $g \in G$ tale che $\operatorname{Ad}(g)H'_0 \in \mathfrak{t}$. Quindi ogni elemento di $\mathfrak{t}$ commuta con $\operatorname{Ad}(g)H'_0$. Gli elementi che commutano con esso formano $\operatorname{Ad}(g)\mathfrak{t}'$. Quindi $\mathfrak{t} \subseteq \operatorname{Ad}(g)\mathfrak{t}'$. Lo spazio a destra è abeliano e $\mathfrak{t}$ è massimale, quindi sono uguali. Con $\exp$ si ottiene lo stesso per i tori massimali.

Questa dimostrazione non usa il grado. Non dimostra che ogni elemento di $G$ appartiene a un toro. Per questo serve inoltre che $\exp$ sia suriettiva.
:::

::: solution exr:mtor-generator-fixed
*Parte 1.* Il punto $gT$ è fisso esattamente quando $g^{-1}tg \in T$. Allora tutte le potenze di $t$, e quindi il gruppo $T$, appartengono a $gTg^{-1}$. Quindi $g \in N(T)$ e i punti fissi sono i $|W|$ punti $nT$. La curva $n\exp(sX)T$ con $X \in \mathfrak{m}$ va in
$$ tn\exp(sX)T = nt'\exp(sX)T = n\exp\big( s\operatorname{Ad}(t')X \big)T , \qquad t' = n^{-1}tn . $$
Quindi $df_t = \operatorname{Ad}(t')|_{\mathfrak{m}}$ in questa identificazione. Poiché $t'$ è un generatore topologico di $T$, gli autovalori non sono reali e vengono a coppie $\mu, \bar\mu$, come nella dimostrazione del @thm:mtor-conjugacy. Quindi $\det(1 - df_t) = \prod|1 - \mu|^2 > 0$.

*Parte 2.* Se $x = hyh^{-1}$, allora $gT \mapsto hgT$ manda i punti fissi di $f_y$ in quelli di $f_x$. Quindi possiamo supporre $x \in T$. Il punto $gT$ è fisso esattamente quando $x \in gTg^{-1}$. Se $x$ è regolare, questo significa $gTg^{-1} = T$, e ci sono $|W|$ punti fissi. Se $x$ è singolare, la componente dell'identità $K$ di $Z_G(x)$ è più grande di $T$ (@lem:mtor-regular). Per $k \in K$ si ha $xkT = kxT = kT$. Quindi tutti i punti di $K/T$ sono fissi. Questa è una varietà di dimensione positiva, quindi ce ne sono infiniti.
:::

::: solution exr:mtor-commutator
*Nessun vettore fisso.* Il centro è finito, quindi $\mathfrak{z} = 0$ e le radici generano $i\mathfrak{t}^*$. Quindi $\alpha_1, \dots, \alpha_\ell$ è una base di $i\mathfrak{t}^*$, e coradici $\alpha_1^\vee, \dots, \alpha_\ell^\vee$ formano una base di $i\mathfrak{t}$, perché $\alpha_j^\vee$ è un multiplo di $H_{\alpha_j}$. Sia $wH = H$. Poiché $s_{\alpha_1}$ è la propria inversa, $s_{\alpha_2} \cdots s_{\alpha_\ell}H = s_{\alpha_1}H$. Sottrai $H$ da tutti e due i membri. Per l'@eq:mtor-coroot il primo membro diventa una combinazione di $\alpha_2^\vee, \dots, \alpha_\ell^\vee$, mentre il secondo membro diventa $-\alpha_1(H)\alpha_1^\vee$. I coradici sono indipendenti, quindi $\alpha_1(H) = 0$ e $s_{\alpha_2} \cdots s_{\alpha_\ell}H = H$. Ripetendo questo argomento ottieni $\alpha_j(H) = 0$ per ogni $j$. Quindi $H = 0$.

*Commutatori.* Quindi l'applicazione lineare $w - 1$ è invertibile su $i\mathfrak{t}$, e anche su $\mathfrak{t}$. Sia $t = \exp Z$ con $Z \in \mathfrak{t}$. Esiste $Y \in \mathfrak{t}$ tale che $wY - Y = Z$. Sia $w = nT$. Allora
$$ t = \exp(wY)\exp(-Y) = n\exp(Y)n^{-1}\exp(Y)^{-1} . $$
Quindi ogni elemento di $T$ è un commutatore. Un coniugato di un commutatore è un commutatore e, per il @thm:mtor-conjugacy, i coniugati di $T$ ricoprono $G$.
:::

::: solution exr:mtor-maximal-rank
Sia $H$ un sottogruppo di tale tipo. Un toro massimale di $H$ è un toro massimale di $G$, come nell'@exr:mtor-full-rank. Dopo una coniugazione è il toro $T$ dell'@ex:mtor-classical-tori. L'algebra di Lie complessificata di $H$ contiene $\mathfrak{t}_{\mathbb{C}}$ e $\operatorname{Ad}(T)$ la lascia invariante. Quindi è la somma di $\mathfrak{t}_{\mathbb{C}}$ e degli $\mathfrak{g}_\alpha$ per $\alpha$ in un insieme $\Psi \subseteq \Phi$. È invariante per $\sigma$, quindi $\Psi = -\Psi$. Se $\alpha, \beta \in \Psi$ e $\alpha + \beta \in \Phi$, allora $\alpha + \beta \in \Psi$, perché $[\mathfrak{g}_\alpha, \mathfrak{g}_\beta] = \mathfrak{g}_{\alpha + \beta}$ (@prop:rtsp-string, @prop:mtor-roots-a9). Il gruppo connesso $H$ è determinato dalla sua algebra di Lie, e quindi da $\Psi$.

*$SU(n)$.* Scrivi $j \sim k$ se $j = k$ oppure $\theta_j - \theta_k \in \Psi$. Per le due proprietà di $\Psi$ questa è una relazione di equivalenza. Dopo una permutazione delle coordinate, le classi sono intervalli di lunghezze $n_1, \dots, n_m$. Quindi l'algebra di Lie di $H$ è formata dalle matrici in $\mathfrak{su}(n)$ con blocchi di queste dimensioni. Il gruppo $S(U(n_1) \times \dots \times U(n_m))$ delle matrici a blocchi con determinante $1$ ha questa algebra di Lie. È connesso, perché ogni suo elemento è coniugato in esso a un elemento di $T$. Quindi $H$ è questo gruppo. Per $m = 1$ è $SU(n)$, e per $m = n$ è $T$.

*$Sp(2)$.* Le radici sono quelle corte $\pm\theta_1 \pm \theta_2$ e quelle lunghe $\pm2\theta_1$, $\pm2\theta_2$. Supponi dapprima che $\Psi$ non abbia radici corte. Allora $\Psi$ è vuota, oppure ha una coppia di radici lunghe, oppure tutte e due le coppie. Possiamo scambiare gli angoli, quindi nel secondo caso essa è $\pm2\theta_1$. Ora supponi che $\Psi$ abbia una radice corta. Dopo un cambio di segno di $\theta_2$, se necessario, è $\pm(\theta_1 - \theta_2)$. Se $\Psi$ contiene anche $\theta_1 + \theta_2$, allora le somme e le differenze $2\theta_1$ e $2\theta_2$ appartengono a $\Psi$, quindi $\Psi = \Phi$. Se contiene $2\theta_2$ oppure $2\theta_1$, allora contiene $(\theta_1 - \theta_2) + 2\theta_2 = 2\theta_1 - (\theta_1 - \theta_2) = \theta_1 + \theta_2$, e di nuovo $\Psi = \Phi$. Quindi a meno di coniugio esistono al più cinque gruppi, e tutti esistono:

| $\Psi$ | $H$ | $\dim H$ |
| --- | --- | --- |
| vuoto | $T = U(1) \times U(1)$ | $2$ |
| $\pm2\theta_1$ | $Sp(1) \times U(1)$ | $4$ |
| $\pm2\theta_1, \pm2\theta_2$ | $Sp(1) \times Sp(1)$ | $6$ |
| $\pm(\theta_1 - \theta_2)$ | $U(2)$, le matrici a coefficienti complessi | $4$ |
| $\Phi$ | $Sp(2)$ | $10$ |

I due gruppi di dimensione $4$ non sono isomorfi. Il centro di $Sp(1) \times U(1)$ è $\{\pm1\} \times U(1)$, che non è connesso, e il centro di $U(2)$ è una circonferenza.
:::

::: solution exr:mtor-random-angles
Il test `TestRandomAngles` di `examples/G12/tori` lo fa con `haar.RandomOrthogonal` e `TorusForm`. Per un seed fisso, gli angoli medi sono $151.76^\circ$ e $68.89^\circ$. Come controllo del programma usiamo la traccia $1 + 2\cos\theta_1 + 2\cos\theta_2$. La sua media è $-0.0013$ e la media del suo quadrato è $0.9982$. Per la teoria del Capitolo 7 i valori esatti sono $0$ e $1$, perché $\mathbb{C}^5$ è una rappresentazione irriducibile.

Ci sono pochi punti vicino ai bordi $\theta_2 = 0$ e $\theta_1 = \theta_2$. Solo $33$ dei $10{,}000$ punti hanno $\theta_2 < 10^\circ$ oppure $\theta_1 - \theta_2 < 10^\circ$. Questa striscia occupa la parte $1 - (\frac89)^2 \approx 21.0\,\%$ dell'area del triangolo. Su questi due bordi $e^{\theta_2}$ oppure $e^{\theta_1 - \theta_2}$ vale $1$, quindi i loro punti sono le classi singolari. Per la @prop:mtor-singular-codimension l'insieme singolare ha codimensione $3$ in $G$. Ci si aspetta quindi che gli elementi a distanza inferiore a $\varepsilon$ da esso abbiano una misura dell'ordine di $\varepsilon^3$, e non $\varepsilon$.

Il terzo spigolo $\theta_1 = \pi$ non è di questo tipo. Lì $e^{\theta_1} = -1$ e i punti interni dello spigolo sono regolari. I punti si avvicinano ad esso. Il Capitolo 9 calcola la densità esatta. È una costante moltiplicata per $(\cos\theta_1 - \cos\theta_2)^2(1 - \cos\theta_1)(1 - \cos\theta_2)$.
:::

::: solution exr:mtor-lean
Sia $t = gsg^{-1}$ e sia $C$ il centralizzatore di $s$ in $G$. Poiché $P$ è abeliano e contiene $s$ e $t$, sia $P$ sia $g^{-1}Pg$ stanno in $C$. Sono sottogruppi di Sylow di $G$, quindi sono sottogruppi di Sylow di $C$. Per il teorema di Sylow in $C$ esiste un $h \in C$ tale che $h(g^{-1}Pg)h^{-1} = P$. Poni $n = gh^{-1}$. Allora $nPn^{-1} = P$ e $nsn^{-1} = gsg^{-1} = t$. Nella @prop:mtor-conjugate-in-t i tori massimali prendono il posto dei sottogruppi di Sylow, e nel @thm:mtor-conjugacy il posto del teorema di Sylow.

Mathlib ha questo risultato come lemma, per $g^{-1}sg$ al posto di $gsg^{-1}$.

```lean
import Mathlib.GroupTheory.Transfer

example {G : Type*} [Group G] [Finite G] {p : ℕ} [Fact p.Prime] (P : Sylow p G)
    (hP : ∀ a ∈ P, ∀ b ∈ P, a * b = b * a) (s t g : G) (hs : s ∈ P) (ht : t ∈ P)
    (h : t = g * s * g⁻¹) :
    ∃ n ∈ Subgroup.normalizer (P : Set G), t = n * s * n⁻¹ := by
  have hC : IsMulCommutative (P : Subgroup G) :=
    ⟨⟨fun a b => Subtype.ext (hP a a.2 b b.2)⟩⟩
  obtain ⟨n, hn, e⟩ := P.conj_eq_normalizer_conj_of_mem s g⁻¹ hs (by simpa [← h] using ht)
  exact ⟨n⁻¹, inv_mem hn, by simpa [h] using e⟩
```
```
:::
