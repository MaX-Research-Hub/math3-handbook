---
title: Prime applicazioni
source: content/G5-algebraic-topology/02-fundamental-group/06-fgrp-applications.md
source_hash: "6b6810b8"
translator: agent
reviewed_by: ""
---

Il gruppo $\pi_1(S^1) \cong \mathbb{Z}$ e le regole per gli omomorfismi indotti rispondono già a diverse domande rimaste aperte. Questa sezione dimostra che il disco non ha retrazione sul bordo, il teorema del punto fisso di Brouwer nel piano e il teorema fondamentale dell'algebra. Mostra che le sfere $S^n$ con $n \ge 2$ sono semplicemente connesse, il che distingue il piano dallo spazio, e dimostra il teorema di Borsuk-Ulam per $S^2$.

## Nessuna retrazione

::: corollary cor:fgrp-no-retraction (Nessuna retrazione del disco)
Non esiste una retrazione di $D^2$ sulla sua circonferenza di bordo $S^1$.
:::

::: proof
Sia $i \colon S^1 \to D^2$ l'inclusione e supponi che $r \colon D^2 \to S^1$ sia una retrazione. Allora $r_* i_* = \mathrm{id}$ su $\pi_1(S^1, (1, 0)) \cong \mathbb{Z}$, per la @sec:fgrp-functor. Ma $i_*$ manda in $\pi_1(D^2, (1, 0))$, che è banale per l'@ex:fgrp-convex. Quindi $r_* i_*$ è banale, e $\mathbb{Z}$ non è il gruppo banale.
:::

Questo risolve tre affermazioni dei volumi precedenti. G1 afferma dopo il teorema di Tietze (@thm:ury-tietze) che l'identità di $S^1$ non si estende a un'applicazione da $D^2$ su $S^1$. F6 afferma che l'inclusione $S^1 \to D^2$ è un monomorfismo di $\mathsf{Top}$ che non si spezza. Il Capitolo 1 afferma che $S^1$ non è un retratto di $D^2$. Per la @prop:htpy-nullhomotopic-extends l'identità di $S^1$ non è nullomotopa, il che era stato ottenuto anche con il @thm:fgrp-circle.

## Punti fissi

::: theorem thm:fgrp-brouwer (Teorema del punto fisso di Brouwer nel piano) {lean="none: the proof needs the retraction of the disc onto its boundary along rays, and it is long"}
Ogni applicazione $g \colon D^2 \to D^2$ ha un punto fisso, un punto $x$ tale che $g(x) = x$.
:::

::: proof
Supponi che $g(x) \ne x$ per ogni $x$. Per $x \in D^2$ poni $u(x) = (x - g(x)) / |x - g(x)|$ e sia $r(x)$ il punto in cui il raggio da $g(x)$ per $x$ lascia il disco (@fig:fgrp-brouwer). Quindi $r(x) = x + \lambda u(x)$, dove $\lambda \ge 0$ risolve $|x + \lambda u(x)|^2 = 1$, cioè $\lambda^2 + 2 \lambda \, x \cdot u(x) + |x|^2 - 1 = 0$. Poiché $|x| \le 1$, questa equazione di secondo grado ha la soluzione
$$ \lambda(x) = -x \cdot u(x) + \sqrt{(x \cdot u(x))^2 + 1 - |x|^2} \ \ge 0 , $$
che dipende continuamente da $x$. Quindi $r \colon D^2 \to S^1$ è continua. Se $|x| = 1$, allora $x \cdot (x - g(x)) = 1 - x \cdot g(x) \ge 0$, poiché $|g(x)| \le 1$, quindi $x \cdot u(x) \ge 0$ e $\lambda(x) = 0$. Così $r(x) = x$ su $S^1$ e $r$ è una retrazione, il che contraddice il @cor:fgrp-no-retraction.
:::

::: figure fig:fgrp-brouwer {fig=g5-fgrp-brouwer width=0.6}
La retrazione costruita da un'applicazione $g$ del disco senza punti fissi. Il raggio da $g(x)$ per $x$ incontra la circonferenza di bordo in $r(x)$. Un punto $y$ sulla circonferenza è la propria immagine $r(y)$, quindi $r$ sarebbe una retrazione del disco sulla circonferenza.
:::

Il teorema vale per ogni spazio omeomorfo a $D^2$. Per il quadrato $Q = [-1, 1]^2$, poni $\mu(x) = \max(|x_1|, |x_2|)$ e $\varphi(x) = (|x| / \mu(x)) \, x$ per $x \ne 0$, con $\varphi(0) = 0$. Allora $\varphi$ manda $D^2$ su $Q$, con inversa $\psi(y) = (\mu(y) / |y|) \, y$. Tutte e due le applicazioni sono continue in $0$, poiché $|\varphi(x)| \le \sqrt{2} \, |x|$ e $|\psi(y)| \le |y|$. Per un'applicazione $g \colon Q \to Q$, l'applicazione $\psi \circ g \circ \varphi$ di $D^2$ ha un punto fisso $x$, e allora $\varphi(x)$ è un punto fisso di $g$. Mescola una tazza di caffè e lascia che si depositi: se ogni punto della superficie si muove continuamente verso un punto della superficie, almeno un punto resta dov'era. In dimensione $1$ un'applicazione $g \colon [0, 1] \to [0, 1]$ ha un punto fisso per il teorema dei valori intermedi, applicato a $g(x) - x$, che è $\ge 0$ in $0$ e $\le 0$ in $1$. Il Capitolo 7 dimostra il teorema per $D^n$ con l'omologia.

A volte basta una retrazione, senza un omeomorfismo. Supponi che $C \subseteq \mathbb{R}^2$ sia compatto, convesso e non vuoto. Ogni $x \in \mathbb{R}^2$ ha un punto più vicino $\nu(x)$ in $C$, poiché $C$ è compatto. È unico: se $y \ne y'$ in $C$ sono tutti e due alla minima distanza $d$ da $x$, allora il loro punto medio $m$ appartiene a $C$ e $|x - m|^2 = d^2 - \frac14 |y - y'|^2 < d^2$. Per ogni $k \in C$ ottieni $(x - \nu(x)) \cdot (k - \nu(x)) \le 0$, altrimenti i punti $\nu(x) + t (k - \nu(x))$ di $C$ con $t > 0$ piccolo sarebbero più vicini a $x$. Applica ciò a $x$ con $k = \nu(y)$ e a $y$ con $k = \nu(x)$, e somma i due risultati. Si ottiene $|\nu(x) - \nu(y)|^2 \le (x - y) \cdot (\nu(x) - \nu(y)) \le |x - y| \, |\nu(x) - \nu(y)|$, quindi $|\nu(x) - \nu(y)| \le |x - y|$ e $\nu$ è continua. Ora sia $g \colon C \to C$ un'applicazione e sia $D$ un disco chiuso che contiene $C$. L'applicazione $g \circ \nu \colon D \to D$ ha un punto fisso $x$ per il teorema, poiché $D$ è omeomorfa a $D^2$. Il punto $x = g(\nu(x))$ appartiene a $C$, quindi $\nu(x) = x$ e $g(x) = x$. Così ogni applicazione di un insieme compatto e convesso del piano in se stesso ha un punto fisso.

::: example ex:fgrp-positive-matrix (Un autovettore positivo)
Sia $M$ una matrice $3 \times 3$ a elementi positivi. Il triangolo $\Delta = \{ x \in \mathbb{R}^3 : x_1, x_2, x_3 \ge 0, \ x_1 + x_2 + x_3 = 1 \}$ è compatto e convesso, e sta in un piano, che è una copia di $\mathbb{R}^2$. Per $x \in \Delta$ il vettore $M x$ ha componenti positive. Quindi $g(x) = M x / ((M x)_1 + (M x)_2 + (M x)_3)$ è un'applicazione da $\Delta$ a $\Delta$ e ha un punto fisso $x$. Allora $M x = \kappa x$ con $\kappa = (M x)_1 + (M x)_2 + (M x)_3 > 0$, e $x = M x / \kappa$ ha componenti positive. Quindi $M$ ha un autovalore positivo con un autovettore le cui componenti sono tutte positive. È una parte del teorema di Perron e Frobenius, che A2 dimostra per matrici $n \times n$ con l'algebra lineare (@thm:man-perron-frobenius).
:::

::: example ex:fgrp-vector-field (Un campo vettoriale uscente)
Sia $v \colon D^2 \to \mathbb{R}^2$ un'applicazione con $x \cdot v(x) > 0$ per ogni $x \in S^1$, così che $v$ punti verso l'esterno sul bordo. Allora $v(x) = 0$ per un certo $x \in D^2$. Supponi il contrario. Allora $u = v / |v|$ manda $D^2$ in $S^1$, quindi la sua restrizione a $S^1$ si estende a $D^2$ ed è nullomotopa per la @prop:htpy-nullhomotopic-extends. Per $x \in S^1$ e $t \in I$ ottieni $x \cdot ((1 - t) x + t u(x)) = (1 - t) + t \, x \cdot u(x) > 0$, quindi $(1 - t) x + t u(x) \ne 0$. Così
$$ H(x, t) = \frac{(1 - t) x + t u(x)}{|(1 - t) x + t u(x)|} $$
è un'omotopia su $S^1$ dall'identità a $u$. Quindi l'identità di $S^1$ è nullomotopa, cosa che il @thm:fgrp-circle esclude. Lo stesso vale quando $v$ è entrante, applicando il risultato a $-v$. Il Capitolo 8 dimostra con il grado delle applicazioni delle sfere che una sfera di dimensione pari non ha un campo di vettori tangenti non nulli.
:::

## Il teorema fondamentale dell'algebra

::: corollary cor:fgrp-algebra (Teorema fondamentale dell'algebra)
Ogni polinomio $g(z) = z^n + c_{n-1} z^{n-1} + \dots + c_1 z + c_0$ a coefficienti complessi con $n \ge 1$ ha una radice in $\mathbb{C}$.
:::

::: proof
Supponi che $g$ non abbia radici. Per $\rho \ge 0$ poni $\gamma_\rho(s) = g(\rho e^{2\pi i s})$, un laccio in $\mathbb{C} \setminus \{ 0 \}$. Sia $R > 1$ e $R > |c_0| + \dots + |c_{n-1}|$. L'applicazione $(s, t) \mapsto \gamma_{tR}(s) / |\gamma_{tR}(s)|$ soddisfa la condizione del @lem:fgrp-degree-homotopy, quindi $\deg \gamma_R = \deg \gamma_0 = 0$, poiché $\gamma_0$ è costante. Ora poni $g_t(z) = z^n + t (c_{n-1} z^{n-1} + \dots + c_0)$ per $t \in I$. Per $|z| = R$,
$$ |c_{n-1} z^{n-1} + \dots + c_0| \le (|c_{n-1}| + \dots + |c_0|) R^{n-1} < R^n = |z^n| , $$
quindi $g_t$ non ha radici sulla circonferenza $|z| = R$. Di nuovo per il @lem:fgrp-degree-homotopy, il laccio $\gamma_R = g_1(R e^{2\pi i s})$ ha il grado di $g_0(R e^{2\pi i s}) = R^n e^{2\pi i n s}$, che è $\deg \omega_n = n$. Quindi $n = 0$, una contraddizione.
:::

La dimostrazione conta quante volte l'immagine di una circonferenza grande gira attorno a $0$. S23 dimostra il teorema con il valore minimo di $|g|$ (@thm:fta-fundamental) e N5 lo dimostra con il teorema di Liouville.

## Sfere e la dimensione dello spazio

::: proposition prop:fgrp-sphere (Le sfere sono semplicemente connesse) {lean="none: this library has not stated it yet"}
Per $n \ge 2$ la sfera $S^n$ è semplicemente connessa.
:::

La dimostrazione è l'@exr:fgrp-sphere. Un laccio che evita un punto $N$ di $S^n$ sta in $S^n \setminus \{ N \}$, che è omeomorfo a $\mathbb{R}^n$ con la proiezione stereografica della dimostrazione della @prop:tcpt-sphere. Quindi è omotopo come cammino a una costante per l'@ex:fgrp-convex. Ma esistono lacci che passano per ogni punto di $S^2$, le curve che riempiono lo spazio, che non costruiamo qui. Quindi il laccio deve prima essere allontanato da un punto. Taglia $I$ con il @thm:cpt-lebesgue-number in pezzi, ognuno con l'immagine in un emisfero aperto. In un emisfero, sostituisci ogni pezzo con l'arco di una circonferenza massima con gli stessi estremi. La proiezione centrale dell'emisfero su un piano tangente manda questi archi in segmenti, quindi ogni sostituzione è un'omotopia di cammini. Il nuovo laccio sta su un numero finito di circonferenze massime. Per $n \ge 2$ questi non coprono $S^n$, quindi il nuovo laccio evita un punto (@fig:fgrp-sphere-loop). Con la proposizione, la sfera $S^2$, il toro e la circonferenza hanno i gruppi $1$, $\mathbb{Z}^2$ e $\mathbb{Z}$, quindi due qualsiasi di questi spazi non sono omotopicamente equivalenti, per il @thm:fgrp-homotopy-invariance.

::: figure fig:fgrp-sphere-loop {fig=g5-fgrp-sphere-loop width=0.85}
Un laccio su $S^2$ allontanato da un punto. (a) Un laccio in $x_0$ che passa per il punto $N$. (b) Il laccio dopo che ogni pezzo breve è stato sostituito con un arco di una circonferenza massima. Il nuovo laccio evita $N$ e si restringe a $x_0$ in $S^2 \setminus \{ N \}$, che è omeomorfo al piano.
:::

::: corollary cor:fgrp-plane-not-space (Il piano non è lo spazio) {lean="none: the proof needs that the spheres are simply connected, which this library has not stated yet"}
Per $n \ge 3$ il piano $\mathbb{R}^2$ non è omeomorfo a $\mathbb{R}^n$.
:::

::: proof
Sia $h \colon \mathbb{R}^2 \to \mathbb{R}^n$ un omeomorfismo e poni $y = h(0)$. Allora $h$ si restringe a un omeomorfismo da $\mathbb{R}^2 \setminus \{ 0 \}$ su $\mathbb{R}^n \setminus \{ y \}$. Per la @prop:htpy-punctured-space e il @thm:fgrp-homotopy-invariance, il primo spazio ha il gruppo $\pi_1(S^1) \cong \mathbb{Z}$ e il secondo ha il gruppo $\pi_1(S^{n-1})$, che è banale per la @prop:fgrp-sphere, poiché $n - 1 \ge 2$. Spazi omeomorfi hanno gruppi isomorfi, per la @sec:fgrp-functor, quindi questo è impossibile.
:::

Questo mantiene la promessa di G1 dopo la @prop:tcon-r-r2 e di N3 dopo l'@ex:mcon-line-plane: i punti di taglio distinguono $\mathbb{R}$ da $\mathbb{R}^2$, e il gruppo fondamentale dello spazio forato distingue $\mathbb{R}^2$ da $\mathbb{R}^n$. Rimuovendo un punto da $\mathbb{R}^m$ e $\mathbb{R}^n$ con $3 \le m < n$ si ottengono in tutti e due i casi spazi semplicemente connessi. Il Capitolo 7 li distingue con l'omologia.

## Borsuk-Ulam per la sfera

Un'applicazione $h \colon S^1 \to S^1$ è dispari quando $h(-z) = -h(z)$ per ogni $z$.

::: lemma lem:fgrp-odd-degree (Applicazioni dispari della circonferenza) {lean="none: the statement uses the degree of a map of the circle, which this library has not defined yet"}
Un'applicazione dispari $h \colon S^1 \to S^1$ ha grado dispari.
:::

::: proof
Sia $\tilde{f}$ un sollevamento di $h \circ \omega_1$. Per $s \in [0, \frac12]$ ottieni $\omega_1(s + \frac12) = -\omega_1(s)$, quindi $p(\tilde{f}(s + \frac12)) = h(-\omega_1(s)) = -h(\omega_1(s)) = p(\tilde{f}(s) + \frac12)$. Così $\tilde{f}(s + \frac12) - \tilde{f}(s) - \frac12$ è un intero per ogni $s \in [0, \frac12]$. Dipende continuamente da $s$, quindi è una costante $k$, per l'argomento nella dimostrazione del @lem:fgrp-unique-lift. Allora
$$ \deg h = \bigl( \tilde{f}(1) - \tilde{f}(\tfrac12) \bigr) + \bigl( \tilde{f}(\tfrac12) - \tilde{f}(0) \bigr) = (k + \tfrac12) + (k + \tfrac12) = 2k + 1 . $$
:::

::: theorem thm:fgrp-borsuk-ulam-two (Teorema di Borsuk-Ulam per la sfera) {lean="none: the proof needs that an odd map of the circle has odd degree, which this library has not stated yet"}
Per ogni applicazione $f \colon S^2 \to \mathbb{R}^2$ esiste un punto $x$ tale che $f(x) = f(-x)$.
:::

::: proof
Supponi che $f(x) \ne f(-x)$ per ogni $x$. Allora $g(x) = (f(x) - f(-x)) / |f(x) - f(-x)|$ è un'applicazione $S^2 \to S^1$ con $g(-x) = -g(x)$. La sua restrizione $h$ all'equatore $\{ (x_1, x_2, 0) \}$, una copia di $S^1$, è dispari, quindi $\deg h$ è dispari per il @lem:fgrp-odd-degree. Ma $h$ si estende all'emisfero superiore, che la proiezione $(x_1, x_2, x_3) \mapsto (x_1, x_2)$ manda omeomorficamente su $D^2$. Quindi $h$ è nullomotopa per la @prop:htpy-nullhomotopic-extends, e il suo grado è $0$ per il @lem:fgrp-degree-homotopy. Zero è pari, una contraddizione.
:::

Supponi che la temperatura e la pressione dell'aria sulla superficie della Terra dipendano continuamente dal punto. Allora l'applicazione $x \mapsto (\text{temperatura}, \text{pressione})$ parte da $S^2$ e arriva in $\mathbb{R}^2$, quindi esistono due punti antipodali con la stessa temperatura e la stessa pressione. In dimensione $1$ lo stesso vale per il teorema dei valori intermedi. Per un'applicazione $f \colon S^1 \to \mathbb{R}$, la funzione $d(z) = f(z) - f(-z)$ soddisfa $d(-z) = -d(z)$. Perciò cambia segno oppure è $0$ su una semicirconferenza, e in quel caso ha uno zero. Quindi sull'equatore esistono due punti antipodali con la stessa temperatura. Il teorema mostra anche che nessun sottoinsieme del piano è omeomorfo a $S^2$: un'applicazione iniettiva $S^2 \to \mathbb{R}^2$ dovrebbe avere $f(x) \ne f(-x)$ per ogni $x$.

::: check chk:fgrp-applications
1. Ogni applicazione dalla corona circolare $1 \le |x| \le 2$ in se stesso ha un punto fisso?
2. Nella dimostrazione del @cor:fgrp-algebra per $g(z) = z^2 + 1$, quale valore di $R$ funziona?
3. Quale passo nella dimostrazione del @cor:fgrp-plane-not-space non funziona per $\mathbb{R}^3$ e $\mathbb{R}^4$?
:::
