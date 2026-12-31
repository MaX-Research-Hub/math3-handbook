---
title: Unicità
source: content/G9-differential-topology/05-tubular-neighbourhoods/04-tubn-uniqueness.md
source_hash: "27bfaf29"
translator: agent
reviewed_by: ""
---

Si può disegnare un tubo di una curva con segmenti normali diritti, oppure piegati, spessi o sottili. Questa sezione mostra che per una $S$ compatta tutte le scelte sono la stessa cosa a meno di un'isotopia ambiente che lascia $S$ fissa.

## La derivata normale

Sia $S$ una sottovarietà compatta di $M$, tutte e due senza bordo, e sia $e \colon \nu_S \to M$ un tubo come nella @sec:tubn-tubes. Per $(z, v) \in \nu_S$ sia $A_e(z, v)$ la parte normale della derivata di $t \mapsto e(z, tv)$ in $t = 0$, cioè la sua proiezione ortogonale sulla fibra di $\nu_S$ sopra $z$. L'applicazione $A_e \colon \nu_S \to \nu_S$ è lineare sulle fibre. È un isomorfismo di fibrati: $de$ in $(z, \mathbf{0})$ è un isomorfismo e l'identità su $T_zS$, quindi induce un isomorfismo su $T_zM / T_zS$. Chiamiamo $A_e$ la *derivata normale* di $e$. Per i tubi del @thm:tubn-tubular è l'identità.

## Al microscopio

Guarda $S$ attraverso un microscopio. Se si ingrandisce sempre di più un piccolo intorno di un punto di $S$, le fibre piegate sembrano dritte, come nella @fig:tubn-microscope. L'ingrandimento con fattore $1/t$ è un'isotopia, e in $t = 0$ la figura è lineare.

::: figure fig:tubn-microscope {fig=g9-tubn-microscope width=1.0}
Le immagini delle fibre e delle rette parallele a $S$ con un'applicazione $f$ con $f(z, \mathbf{0}) = z$, osservate a tre scale. (a) L'applicazione $f_1 = f$. (b) L'applicazione $f_t$ per $t = 1/3$, che è la parte di $f$ vicino a $S$, ingrandita tre volte nella direzione normale. (c) Il limite $f_0$ è lineare su ogni fibra.
:::

::: lemma lem:tubn-microscope (Microscopio) {lean="none: Mathlib has no normal bundle of a submanifold"}
Sia $c > 0$ e sia $f$ un embedding liscio dell'insieme aperto $D_{2c}\nu_S = \{ |v| < 2c \}$ in $\nu_S$, con $f(z, \mathbf{0}) = (z, \mathbf{0})$ per ogni $z \in S$. Sia $m_t(z, v) = (z, tv)$. Le applicazioni
$$ f_t = m_{1/t} \circ f \circ m_t \quad (0 < t \leq 1) , \qquad f_0(z, v) = (z, A_f(z, v)) $$ {#eq:tubn-microscope}
formano un'applicazione liscia su $D_{2c}\nu_S \times [0, 1]$. Qui $A_f$ è la derivata normale di $f$, definita come per i tubi a partire dalla derivata lungo $S$. Ogni $f_t$ è un embedding liscio che è l'identità su $S$.
:::

::: proof
Per $t > 0$ l'applicazione $f_t$ è liscia in tutte le variabili, ed è un embedding liscio come composizione di embedding lisci. L'applicazione $f_0$ è un isomorfismo di fibrati. La differenziabilità in $t = 0$ è una questione locale. Sia $z_0 \in S$. Scegli un intorno $V$ di $z_0$ in $S$ con coordinate e una banalizzazione di $\nu_S$ sopra $V$, e sia $x_0$ il punto di coordinate di $z_0$. Lì $f(x, y) = (p(x, y), q(x, y))$ per $x$ vicino a $x_0$ e $y \in \mathbb{R}^k$ piccolo, con $p(x, \mathbf{0}) = x$ e $q(x, \mathbf{0}) = \mathbf{0}$. Per il teorema fondamentale del calcolo
$$ q(x, y) = \int_0^1 \frac{d}{ds} q(x, sy) \, ds = B(x, y) \, y , \qquad B(x, y) = \int_0^1 \frac{\partial q}{\partial y}(x, sy) \, ds . $$ {#eq:tubn-hadamard}
La matrice $B$ è liscia in $(x, y)$. L'applicazione $m_{1/t}$ moltiplica la coordinata sulla fibra per $1/t$ in ogni banalizzazione, quindi per $t > 0$
$$ f_t(x, y) = \Bigl( p(x, ty) , \ \tfrac1t \, q(x, ty) \Bigr) = \bigl( p(x, ty) , \ B(x, ty) \, y \bigr) . $$ {#eq:tubn-smooth-at-zero}
Il secondo membro è liscio in $(x, y, t)$, anche in $t = 0$, per $x$ vicino a $x_0$ e $ty$ piccolo. Per $t = 0$ è $(x, B(x, \mathbf{0}) y)$. Poiché $B(x, \mathbf{0}) = \frac{\partial q}{\partial y}(x, \mathbf{0})$, questa è $f_0$.
:::

## Il teorema

::: theorem thm:tubn-uniqueness (Unicità dei tubi) {lean="none: Mathlib has no tubular neighbourhoods"}
Sia $S \subseteq M$ una sottovarietà compatta, tutte e due senza bordo, e siano $e_0, e_1 \colon \nu_S \to M$ tubi di $S$. Poni $A = A_{e_1}^{-1} \circ A_{e_0}$. Per ogni $c > 0$ esiste un'isotopia ambiente $\Phi$ di $M$ con supporto compatto tale che $\Phi_t(z) = z$ per ogni $z \in S$ e per ogni $t$, e
$$ \Phi_1 \circ e_0 = e_1 \circ A \qquad \text{su } \overline{D}_c\nu_S . $$ {#eq:tubn-uniqueness}
:::

::: proof
Tutte le isotopie qui sotto sono applicazioni sulla varietà compatta $\overline{D}_c\nu_S$ con bordo, e sono l'identità su $S$.

*Passo 1: dentro l'altro tubo.* Poiché $S$ è compatta, esiste un $r \in (0, 1)$ tale che $e_0(D_{2rc}\nu_S) \subseteq e_1(\nu_S)$. Le applicazioni $e_0 \circ m_s$ con $s$ che varia da $1$ a $r$ formano un'isotopia da $e_0$ a $e_0 \circ m_r$.

*Passo 2: il microscopio.* L'applicazione $f = e_1^{-1} \circ e_0 \circ m_r$ è un embedding liscio di $D_{2c}\nu_S$ in $\nu_S$. Per il @lem:tubn-microscope le applicazioni $e_1 \circ f_t$ con $t$ che varia da $1$ a $0$ formano un'isotopia da $e_0 \circ m_r$ a $e_1 \circ f_0$. Per la regola della catena $A_f = A_{e_1}^{-1} \circ A_{e_0} \circ m_r = A \circ m_r$.

*Passo 3: ritorno alla dimensione originale.* Le applicazioni $e_1 \circ A \circ m_s$ con $s$ che varia da $r$ a $1$ formano un'isotopia da $e_1 \circ f_0$ a $e_1 \circ A$.

Quindi gli embedding lisci $e_0$ e $e_1 \circ A$ di $\overline{D}_c\nu_S$ sono isotope, con un'isotopia $F$ che è l'identità su $S$. Il @thm:tubn-isotopy-extension dà $\Phi$ con $\Phi_t \circ F_0 = F_t$. Per $t = 1$ questa è l'@eq:tubn-uniqueness, e per $z \in S$ dice $\Phi_t(z) = z$.
:::

L'isomorfismo $A$ è necessario. Ruota tutti i vettori normali di una retta in $\mathbb{R}^3$ di un angolo che cresce lungo la retta. Il risultato è di nuovo un tubo, con un'altra derivata normale su $S$. In generale un'isotopia che fissa $S$ non può eliminarlo: sopra una circonferenza in $\mathbb{R}^3$ il numero di giri completi resta invariante.

Per $S$ un punto in $M = \mathbb{R}^n$ e $c = 1$ questo dice che una palla incorporata può essere portata alla sua parte lineare. La @sec:tubn-discs parte da qui.

## Tubi chiusi come insiemi

L'insieme $e(\overline{D}_c\nu_S)$ non dipende dalla scelta di $e$ e $c$, a meno di un'isotopia ambiente.

::: corollary cor:tubn-closed-tubes (I tubi chiusi sono unici) {lean="none: Mathlib has no tubular neighbourhoods"}
Siano $e_0$ e $e_1$ tubi della sottovarietà compatta $S$ di $M$, e siano $c, c' > 0$. Esiste un'isotopia ambiente $\Phi$ con supporto compatto che fissa i punti di $S$, tale che $\Phi_1(e_0(\overline{D}_c\nu_S)) = e_1(\overline{D}_{c'}\nu_S)$. Quindi le varietà $e(\overline{D}_c\nu_S)$ e $M \setminus e(D_c\nu_S)$ non dipendono da $e$ e $c$, a meno di diffeomorfismi.
:::

::: proof
Per il teorema possiamo partire da $e_1 \circ A$. Su ogni fibra poni $B = (A^{\mathsf T}A)^{-1/2}$, la radice quadrata definita positiva. È liscia in $z$, poiché la radice quadrata è un'applicazione liscia sulle matrici definite positive, come inversa del diffeomorfismo locale $X \mapsto X^2$. Per $0 \leq s \leq 1$ l'applicazione $(1 - s) I + s B$ è definita positiva, quindi $A_s = A \, ((1 - s) I + s B)$ è invertibile. Le applicazioni $e_1 \circ A_s$ su $\overline{D}_c\nu_S$ formano un'isotopia da $e_1 \circ A$ a $e_1 \circ O$ con $O = A (A^{\mathsf T}A)^{-1/2}$. Questa $O$ conserva le lunghezze, poiché $O^{\mathsf T}O = I$. Quindi $O$ manda $\overline{D}_c\nu_S$ su se stesso. Un'ultima isotopia $e_1 \circ O \circ m_s$ con $s$ che varia da $1$ a $c'/c$ cambia il raggio. Prolunga le isotopie con il @thm:tubn-isotopy-extension.
:::

::: example ex:tubn-knot-exterior (L'esterno di un nodo)
Sia $C \subset \mathbb{R}^3$ un nodo, cioè l'immagine di un embedding liscio di $S^1$. Il suo tubo chiuso $T$ è diffeomorfo a $S^1 \times D^2$, poiché $\nu_C$ è orientabile e quindi banale (@exr:vbd-tube-curve). Per il @cor:tubn-closed-tubes la varietà $\mathbb{R}^3 \setminus \operatorname{int} T$ dipende solo da $C$. È l'*esterno* del nodo, una varietà con un toro come bordo. Per il @cor:tubn-complements nodi isotopi hanno esterni diffeomorfi.

L'insieme $T$ è determinato, ma non un diffeomorfismo $T \cong S^1 \times D^2$. I tubi $e \circ A_j$, con $A_j$ la rotazione della fibra dell'angolo $\varphi$ di $j\varphi$, sono diversi per interi $j$ diversi. Questa scelta di $j$ è un *framing* del nodo. Nella @sec:tubn-gluing la scelta conta: incollaggi diversi lungo $\partial T$ danno varietà diverse.
:::

::: check chk:tubn-uniqueness
1. Calcola $f_t$ e $f_0$ per $f(z, y) = (z + y^2, \, y + zy^2)$ vicino a $S = \{ y = 0 \}$ nel piano.
2. Perché la dimostrazione del @thm:tubn-uniqueness ha bisogno del Passo 1?
3. Sia $S$ un punto. Che cos'è $\nu_S$, e che cosa dice il @cor:tubn-closed-tubes?
4. Dove la dimostrazione usa che $S$ è compatta? Indica due punti.
:::
