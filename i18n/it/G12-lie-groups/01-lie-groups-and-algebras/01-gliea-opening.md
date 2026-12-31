---
title: Due piccole rotazioni
source: content/G12-lie-groups/01-lie-groups-and-algebras/01-gliea-opening.md
source_hash: "2dd93133"
translator: agent
reviewed_by: ""
---

A9 ha sviluppato il commutatore di due piccole matrici vicino a $I$ al secondo ordine (@prop:lalg-group-commutator). Novità: una formula esatta per le quattro rotazioni, valida per tutti gli angoli.

Metti una scatola su un tavolo. Ruotala di un angolo $t$ attorno all'asse $x$, poi di $t$ attorno all'asse $y$, poi indietro di $t$ attorno a $x$, e indietro di $t$ attorno a $y$. Gli assi sono fissi nella stanza. La scatola torna nella sua posizione iniziale?

Siano $X = \hat{e}_1$, $Y = \hat{e}_2$ e $Z = \hat{e}_3$ le matrici di $\mathfrak{so}(3)$ per i tre assi. Per la @prop:lgp-so3-cross, $[X, Y] = Z$. Le rotazioni di $t$ attorno a $x$ e $y$ sono $R_x(t) = e^{tX}$ e $R_y(t) = e^{tY}$ (@prop:lgp-rodrigues). La prima rotazione sta a destra, quindi le quattro rotazioni insieme sono
$$ P(t) = R_y(-t) \, R_x(-t) \, R_y(t) \, R_x(t) . $$ {#eq:gliea-four-turns}

::: proposition prop:gliea-four-turns (L'angolo delle quattro rotazioni) {lean="none: the statement uses the angle of a rotation of space, which this library has not defined yet"}
Per $0 \le t \le \pi$, $P(t)$ è una rotazione di angolo
$$ \theta(t) = 4 \arcsin\big( \sin^2 \tfrac{t}{2} \big) $$ {#eq:gliea-angle}
attorno a un certo asse, e $P(t) = I - t^2 [X, Y] + t^3 S(t)$ con $S(t)$ limitato per $0 \le t \le 1$.
:::

::: proof
Poni $c = \cos \frac t2$, $s = \sin \frac t2$, $p = c + s\mathbf{i}$ e $q = c + s\mathbf{j}$. Per il @thm:lgp-su2-so3, $R_x(t) = \rho(p)$ e $R_y(t) = \rho(q)$, quindi $P(t) = \rho(\bar q \bar p q p)$. Ora
$$ pq = c^2 + cs\,\mathbf{i} + cs\,\mathbf{j} + s^2 \mathbf{k} , \qquad qp = c^2 + cs\,\mathbf{i} + cs\,\mathbf{j} - s^2 \mathbf{k} . $$
La parte reale di $\bar q \bar p q p = \overline{pq} \, qp$ è il prodotto scalare di $pq$ e $qp$ in $\mathbb{R}^4$. È $c^4 + 2c^2s^2 - s^4 = 1 - 2s^4$, perché $(c^2 + s^2)^2 = 1$. D'altra parte, il @thm:lgp-su2-so3 dà la parte reale $\cos \frac\theta2 = 1 - 2\sin^2\frac\theta4$ di una rotazione di angolo $\theta$. Quindi $\sin\frac\theta4 = s^2$ per un $\theta$ compreso tra $0$ e $2\pi$.

Per la seconda affermazione, sostituisci $-Y$ e $-X$ al posto di $X$ e $Y$ nella @prop:lalg-group-commutator. Il termine quadratico è $[-Y, -X] = [Y, X] = -[X, Y]$.
:::

Poiché $\sin^2\frac t2 = \frac{t^2}{4} - \frac{t^4}{48} + \cdots$, l'angolo è $\theta(t) = t^2 - \frac{t^4}{12} + \cdots$. La @fig:gliea-commutator lo confronta con $t^2$.

::: figure fig:gliea-commutator {fig=g12-gliea-commutator width=0.85}
L'angolo $\theta(t)$ delle quattro rotazioni rispetto all'angolo $t$ di ogni rotazione (linea piena), e la parabola $t^2$ (tratteggiata), tutti e due in gradi. Per $t$ piccolo le due curve coincidono. Per $t = 90^\circ$ l'angolo è $120^\circ$ e la parabola dà $141.4^\circ$.
:::

::: example ex:gliea-four-turns (Piccole rotazioni e quarti di giro)
Per $t = 0.1$, @eq:gliea-angle dà $\theta = 0.00999$, cioè $0.5725^\circ$. Il prodotto
$$ R_y(-0.1) \, R_x(-0.1) \, R_y(0.1) \, R_x(0.1) $$
ha vettore di rotazione (asse per angolo) $(0.0005, -0.0005, -0.00997)$. Questo è vicino al vettore $(0, 0, -0.01)$ pari a $-[X, Y]/100$. Quindi la scatola ruota di circa mezzo grado e ruota all'indietro attorno all'asse verticale.

Per $t = 90^\circ$ si ha $\sin^2 45^\circ = \frac12$, e $\theta = 4 \cdot 30^\circ = 120^\circ$. Il prodotto manda $e_1 \mapsto -e_2$, $e_2 \mapsto e_3$, $e_3 \mapsto -e_1$. È un terzo di un giro completo attorno alla diagonale $(1, -1, -1)$, che è lontana dall'asse verticale.
:::

::: pitfall pit:gliea-moving-axes
Se gli assi sono fissi nella scatola e ruotano con essa, ogni nuova rotazione sta a destra. Il prodotto è allora $R_x(t) R_y(t) R_x(-t) R_y(-t) = I + t^2[X, Y] + \cdots$, e la scatola ruota in avanti attorno all'asse verticale. Un errore di segno in una parentesi spesso deriva da un cambio di ordine come questo.
:::

Le due parti dell'esempio pongono due domande diverse. L'[[lie-algebra-of-group|algebra di Lie]] ha il commutatore, e il commutatore dà l'effetto delle rotazioni piccole. Quanto sa dell'effetto delle rotazioni grandi? Il Capitolo 2 dà la prima parte della risposta: vicino a $e$, il commutatore determina tutto il prodotto. Il Capitolo 4 dà la seconda parte: ciò che resta è la forma del gruppo come spazio. Questo capitolo prepara tutte e due. Riunisce i gruppi che studiamo e mostra come passare da un gruppo alla sua algebra di Lie e ritorno a fatti sul gruppo.

::: check chk:gliea-opening
1. Trova $P(t)$ per $t = 180^\circ$ senza una formula, e confronta con l'@eq:gliea-angle.
2. Di quale angolo ruota la scatola per $t = 60^\circ$?
3. Quanto può essere grande $t$ perché la scatola ruoti al massimo di un grado?
:::
