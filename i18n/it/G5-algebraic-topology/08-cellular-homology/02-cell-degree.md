---
title: Il grado di un'applicazione tra sfere
source: content/G5-algebraic-topology/08-cellular-homology/02-cell-degree.md
source_hash: "e07d60f9"
translator: agent
reviewed_by: ""
---

Per il @thm:exc-spheres, $H_n(S^n) \cong \mathbb{Z}$ per $n \ge 1$. Un omomorfismo $\mathbb{Z} \to \mathbb{Z}$ è una moltiplicazione per un intero, e l'intero non dipende dalla scelta di un generatore, poiché $-1$ volte un generatore è l'unico altro generatore. Così a ogni applicazione $S^n \to S^n$ corrisponde un intero.

::: definition def:cell-degree (Grado) {lean="none: the definition uses the homology of spheres, which Mathlib does not have"}
1. Sia $n \ge 1$ e sia $f \colon S^n \to S^n$ un'applicazione. Il **grado di un'applicazione tra sfere** $f$ è l'intero $\deg f$ tale che $f_*(\alpha) = (\deg f) \, \alpha$ per ogni $\alpha \in H_n(S^n)$.
2. Siano $X$ e $Y$ spazi con $H_n(X) \cong H_n(Y) \cong \mathbb{Z}$, e scegli dei generatori $[X]$ di $H_n(X)$ e $[Y]$ di $H_n(Y)$. Il grado di un'applicazione $f \colon X \to Y$ è l'intero $\deg f$ tale che $f_*[X] = (\deg f) [Y]$.
:::

Nella parte 2 il grado cambia segno quando cambia segno uno dei due generatori, e non cambia quando cambiano tutti e due. La parte 2 vale per applicazioni tra due sfere della stessa dimensione che non sono proprio lo stesso insieme, come il bordo $\partial D^{n+1}$ e un quoziente $D^n / \partial D^n$, una volta fissato un generatore su ognuna. Vale anche per le superfici chiuse orientabili. Per il @thm:exc-spheres e la successione di Mayer-Vietoris della @sec:exc-mayer-vietoris, $H_2(S^2) \cong \mathbb{Z}$ e $H_2(M_g) \cong \mathbb{Z}$ per la superficie $M_g$ di parola $a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$. Una scelta del generatore svolge il ruolo di un orientamento della superficie, e $\deg f$ conta quante volte $f$ ricopre la superficie immagine, con i segni.

Per $n = 1$ il grado è il grado di un laccio del Capitolo 2. Sia $f(1) = 1$ e sia $\omega(t) = e^{2 \pi i t}$ il laccio che genera $\pi_1(S^1, 1)$ (@thm:fgrp-circle). Allora $f_*[\omega] = [f \circ \omega] = d [\omega]$ in $\pi_1$, con $d$ il grado del laccio $f \circ \omega$ nel senso della @def:fgrp-loop-degree. L'applicazione di Hurewicz $h$ del @thm:shom-hurewicz commuta con $f_*$. È un isomorfismo, poiché $\pi_1(S^1)$ è abeliano. Quindi $f_*$ è moltiplicazione per $d$ anche su $H_1(S^1)$, e $\deg f = d$. Se $f(1) \neq 1$, componi $f$ con una rotazione, che è omotopa all'identità.

## Proprietà

La *sospensione* di un'applicazione $f \colon S^n \to S^n$ è l'applicazione $S f$ di $S(S^n) \cong S^{n+1}$ che manda il punto $(x, t)$ in $(f(x), t)$. Sulla sfera conserva l'ultima coordinata e applica $f$ a ogni sezione orizzontale, ingrandita fino a una sfera unitaria.

::: theorem thm:cell-degree-properties (Proprietà del grado) {lean="none: the statement uses the degree of a map of spheres, which this library has not defined yet"}
Sia $n \ge 1$ e siano $f, g \colon S^n \to S^n$ applicazioni.

1. $\deg \mathrm{id} = 1$ e $\deg (g \circ f) = \deg g \cdot \deg f$.
2. Se $f$ e $g$ sono omotope, allora $\deg f = \deg g$.
3. Se $f$ non è suriettiva, allora $\deg f = 0$.
4. Se $f$ è un'equivalenza omotopica, allora $\deg f = \pm 1$.
5. La sospensione $S f \colon S^{n+1} \to S^{n+1}$ ha $\deg S f = \deg f$.
6. Ogni riflessione di $S^n$ rispetto a un iperpiano passante per $0$ ha grado $-1$.
:::

::: proof
La parte 1 vale perché $\mathrm{id}_* = \mathrm{id}$ e $(g \circ f)_* = g_* f_*$. La parte 2 è l'invarianza per omotopia (@thm:shom-homotopy-invariance). Per la parte 3, sia $p$ un punto che $f$ non raggiunge. Allora $f$ si fattorizza attraverso $S^n \setminus \{ p \}$, che è omeomorfo a $\mathbb{R}^n$ per proiezione stereografica e quindi è contraibile. Il suo gruppo $H_n$ è $0$ poiché $n \ge 1$, quindi $f_* = 0$. Per la parte 4, un'inversa omotopica $g$ dà $\deg g \cdot \deg f = \deg \mathrm{id} = 1$ per le parti 1 e 2, e gli unici interi con questa proprietà sono $\pm 1$.

Per la parte 5, l'isomorfismo $\tilde{H}_{n+1}(S X) \cong \tilde{H}_n(X)$ della @prop:exc-suspension è naturale. La sua dimostrazione usa l'applicazione di bordo della coppia $(C X, X)$ e l'applicazione quoziente $C X \to S X$, e un'applicazione $f \colon X \to X$ induce applicazioni del cono e della sospensione che commutano con tutte e due. Così con l'isomorfismo, $(S f)_*$ su $H_{n+1}(S^{n+1})$ corrisponde a $f_*$ su $H_n(S^n)$, e tutte e due sono moltiplicazioni per lo stesso intero.

Per la parte 6, prima sia $n = 1$ e sia $r(x_0, x_1) = (-x_0, x_1)$. In notazione complessa $r(z) = -\bar{z}$, e il laccio $r \circ \omega$ è $t \mapsto -e^{-2 \pi i t} = e^{i \pi (1 - 2 t)}$. Si solleva a $t \mapsto \frac{1}{2} - t$, quindi ha grado $-1$. Per $n \ge 2$, la riflessione $r(x_0, \ldots, x_n) = (-x_0, x_1, \ldots, x_n)$ è la sospensione della stessa riflessione di $S^{n-1}$, e la parte 5 dà il grado $-1$ per induzione. Sia $r_u$ la riflessione rispetto all'iperpiano ortogonale a un versore $u$, e sia $R_\theta$ la rotazione di angolo $\theta$ in un piano che contiene $\nu = (1, 0, \ldots, 0)$ e $u$, con $R_\theta \nu = u$. Allora $r_u = R_\theta \, r \, R_\theta^{-1}$. Le rotazioni $R_{s \theta}$ per $0 \le s \le 1$ formano un'omotopia dall'identità a $R_\theta$, quindi $\deg r_u = \deg r = -1$ per le parti 1 e 2.
:::

Una riflessione inverte il verso in cui girano le circonferenze piccole. La @fig:cell-reflection mostra una circonferenza piccola su $S^2$ che gira in senso antiorario vista dall'esterno, e la sua immagine con la riflessione rispetto a un piano, che gira in senso orario. Il grado $-1$ è la forma omologica di questa inversione.

::: figure fig:cell-reflection {fig=g5-cell-reflection width=0.75}
La riflessione $r$ di $S^2$ rispetto al piano verticale passante per il centro. Una circonferenza piccola $c$ a destra del piano, orientata in senso antiorario vista dall'esterno, va nella circonferenza $r(c)$ a sinistra, orientata in senso orario. L'applicazione $r$ ha grado $-1$.
:::

L'applicazione antipodale $a(x) = -x$ è la composizione delle $n + 1$ riflessioni rispetto agli iperpiani coordinati. Questo ne determina il grado, e il grado controlla poi ogni applicazione senza punti fissi.

::: proposition prop:cell-antipodal (L'applicazione antipodale) {lean="none: the statement uses the degree of a map of spheres, which this library has not defined yet"}
Sia $n \ge 1$ e sia $a \colon S^n \to S^n$ l'applicazione antipodale.

1. $\deg a = (-1)^{n+1}$.
2. Se $f \colon S^n \to S^n$ non ha punti fissi, allora $f$ è omotopa a $a$, e $\deg f = (-1)^{n+1}$.
3. Se $f(x) \neq -x$ per ogni $x$, allora $f$ è omotopa all'identità, e $\deg f = 1$.
:::

::: proof
La parte 1 segue dalla parte 6 e dalla parte 1 del @thm:cell-degree-properties. Per la parte 2, il segmento da $f(x)$ a $-x$ non passa per $0$. Infatti se $(1 - t) f(x) - t x = 0$, prendendo le lunghezze ottieni $1 - t = t$, quindi $t = \frac{1}{2}$ e $f(x) = x$. Così
$$ h_t(x) = \frac{(1 - t) f(x) - t x}{| (1 - t) f(x) - t x |} $$
è un'omotopia da $f$ a $a$. La parte 3 è lo stesso ragionamento con il segmento da $f(x)$ a $x$.
:::

Per $n$ pari, $a$ ha grado $-1$, quindi $a$ non è omotopa all'identità. Per $n$ dispari lo è: in coordinate complesse su $S^{2k-1} \subseteq \mathbb{C}^k$, le applicazioni $x \mapsto e^{i \pi t} x$ per $0 \le t \le 1$ formano un'omotopia dall'identità a $a$. Le stesse coordinate danno un campo tangente su ogni sfera di dimensione dispari.

::: proposition prop:cell-hairy-ball (Campi tangenti sulle sfere) {lean="none: the proof needs the degree of the antipodal map, which this library has not stated yet"}
Sia $n \ge 1$. La sfera $S^n$ ammette un campo vettoriale tangente continuo senza zeri, cioè un'applicazione $v \colon S^n \to \mathbb{R}^{n+1}$ con $v(x) \perp x$ e $v(x) \neq 0$ per ogni $x$, esattamente quando $n$ è dispari.
:::

::: proof
Per $n = 2k - 1$, poni $v(x_0, x_1, \ldots, x_{2k-2}, x_{2k-1}) = (-x_1, x_0, \ldots, -x_{2k-1}, x_{2k-2})$. Allora $v(x) \cdot x = 0$ e $|v(x)| = |x| = 1$. Viceversa, sia $v$ un campo di questo tipo e dividilo per la sua lunghezza, così che $|v(x)| = 1$. Allora
$$ h_t(x) = \cos(\pi t) \, x + \sin(\pi t) \, v(x) $$
ha lunghezza $1$, poiché $x \perp v(x)$. È un'omotopia dall'identità a $a$. Quindi $1 = \deg a = (-1)^{n+1}$ per la @prop:cell-antipodal, e $n$ è dispari.
:::

Per $n = 2$ questo è il teorema della palla pelosa: non puoi pettinare una palla coperta di peli senza lasciare un ciuffo ribelle. G3 lo dimostra per campi differenziabili su superfici con $\chi \neq 0$. Qui il campo è solo continuo, e la dimensione è un numero pari qualsiasi. Un solo zero basta. Il campo della @fig:cell-hairy-ball viene dal campo costante $(1, 0)$ del piano per proiezione stereografica dal polo nord $N$, e $N$ è il suo unico zero.

::: figure fig:cell-hairy-ball {fig=g5-cell-hairy-ball width=0.8}
Un campo tangente su $S^2$ con un solo zero, nel polo nord $N$. (a) Il campo vicino a $N$ nella carta $w = 1 / \bar{z}$ della proiezione stereografica, dove è $-w^2$. (b) Lungo una circonferenza piccola attorno a $N$ la direzione del campo compie due giri, quindi il laccio delle direzioni ha grado $2$.
:::

Vicino a $N$ il campo costante del piano diventa un campo che compie due giri attorno a una circonferenza piccola. Il laccio delle sue direzioni ha grado $2 = 1 + (-1)^2$, e l'@exr:cell-hopf1927 dimostra che un campo su $S^n$ con un solo zero attorno allo zero compie sempre $1 + (-1)^n$ giri.

## Gradi locali

Un'applicazione che ricopre un punto più volte ha un grado che somma i contributi delle controimmagini. Sia $f \colon S^n \to S^n$ con $n \ge 1$, e sia $y$ un punto la cui controimmagine è un insieme finito $\{ x_1, \ldots, x_m \}$. Scegli un insieme aperto $V$ che contiene $y$ e insiemi aperti disgiunti $U_i$ con $x_i \in U_i$ e $f(U_i) \subseteq V$. Allora $f$ manda la coppia $(U_i, U_i \setminus x_i)$ in $(V, V \setminus y)$.

Per ogni punto $x$ di un insieme aperto $U$ di $S^n$ le applicazioni
$$ H_n(S^n) \xrightarrow{j} H_n(S^n, S^n \setminus x) \xleftarrow{k} H_n(U, U \setminus x) $$ {#eq:cell-local-groups}
sono isomorfismi. L'applicazione $j$ è un isomorfismo per la successione della coppia (@prop:exc-pair-sequence), poiché $S^n \setminus x \cong \mathbb{R}^n$ è contraibile. L'applicazione $k$ è un isomorfismo per escissione (@thm:exc-excision), togliendo l'insieme chiuso $S^n \setminus U$ dall'insieme aperto $S^n \setminus x$. Così il generatore scelto di $H_n(S^n)$ determina un generatore di ogni gruppo locale $H_n(U, U \setminus x)$.

::: definition def:cell-local-degree (Grado locale) {lean="none: the definition uses relative homology, which Mathlib does not have"}
In questa situazione, il **grado locale** $\deg f |_{x_i}$ di $f$ in $x_i$ è l'intero $d$ tale che $f_*(\alpha_i) = d \, \beta$, dove $\alpha_i$ e $\beta$ sono i generatori di $H_n(U_i, U_i \setminus x_i)$ e $H_n(V, V \setminus y)$ dati dall'@eq:cell-local-groups.
:::

Insiemi più piccoli $U_i$ e $V$ danno lo stesso intero, poiché le inclusioni delle coppie più piccole commutano con le applicazioni dell'@eq:cell-local-groups. Quindi il grado locale dipende solo dal comportamento di $f$ vicino a $x_i$. Se $f$ coincide vicino a $x_i$ con un omeomorfismo $h$ di $S^n$, allora $\deg f |_{x_i}$ è il grado locale di $h$ in $x_i$. Per il lemma successivo, questo è $\deg h = \pm 1$, poiché $h$ ricopre ogni punto una volta sola.

::: lemma lem:cell-local-sum (Il grado è una somma di gradi locali) {lean="none: the statement uses the local degree, which this library has not defined yet"}
In questa situazione, $\deg f = \sum_{i=1}^{m} \deg f |_{x_i}$.
:::

::: proof
Sia $U = U_1 \cup \cdots \cup U_m$ e $F = \{ x_1, \ldots, x_m \}$. Considera il diagramma
$$ \begin{array}{ccc} H_n(S^n) & \xrightarrow{f_*} & H_n(S^n) \\ \downarrow & & \downarrow \\ H_n(S^n, S^n \setminus F) & \xrightarrow{f_*} & H_n(S^n, S^n \setminus y) \\ \uparrow & & \uparrow \\ \bigoplus_i H_n(U_i, U_i \setminus x_i) & \xrightarrow{\oplus f_*} & H_n(V, V \setminus y) \end{array} $$
in cui le applicazioni verticali vengono da inclusioni di coppie. Il diagramma commuta. L'applicazione in basso a sinistra è un isomorfismo per escissione di $S^n \setminus U$, poiché le catene dell'unione disgiunta $U$ si spezzano sulle $U_i$. Le applicazioni verticali a destra sono gli isomorfismi dell'@eq:cell-local-groups.

Sia $\gamma$ il generatore scelto di $H_n(S^n)$. L'inclusione di $(S^n, S^n \setminus F)$ in $(S^n, S^n \setminus x_i)$ annulla gli addendi con indice $\ne i$ e sull'$i$-esimo addendo è $k$. Quindi l'immagine di $\gamma$ nel gruppo in basso a sinistra è $\alpha_1 + \cdots + \alpha_m$, per la definizione degli $\alpha_i$. La sua immagine in $H_n(V, V \setminus y)$ è $\sum_i (\deg f |_{x_i}) \, \beta$ lungo la riga inferiore e $(\deg f) \, \beta$ lungo la riga superiore.
:::

L'applicazione $f(z) = z^k$ della circonferenza, con $k \ge 1$, mostra come funziona. Il punto $1$ ha le $k$ controimmagini $e^{2 \pi i j / k}$ (@fig:cell-local-degree). Vicino a ognuna $f$ manda un arco piccolo su un arco attorno a $1$ e conserva il senso antiorario. Lì coincide con un omeomorfismo della circonferenza che conserva il verso. Un omeomorfismo di questo tipo ha un sollevamento che aumenta di $2 \pi$, quindi il suo grado è $1$. Così ogni grado locale è $1$, e $\deg f = k$, come nel Capitolo 2.

::: figure fig:cell-local-degree {fig=g5-cell-local-degree width=0.8}
L'applicazione $f(z) = z^3$ della circonferenza. Le tre controimmagini del punto $1$ sono le radici cubiche dell'unità. Un arco piccolo attorno a ognuna va una volta su un arco piccolo attorno a $1$, in senso antiorario, quindi ogni grado locale è $1$, e $\deg f = 1 + 1 + 1 = 3$.
:::

L'applicazione $z \mapsto \bar{z}^k$ ha grado $-k$, e l'applicazione costante ha grado $0$. Per la parte 5 del @thm:cell-degree-properties, le sospensioni di queste applicazioni hanno gli stessi gradi in ogni dimensione. Quindi per ogni $n \ge 1$ e ogni intero $k$ esiste un'applicazione $S^n \to S^n$ di grado $k$. Un teorema di Hopf, non dimostrato in questo volume, afferma che il grado classifica queste applicazioni: due applicazioni $S^n \to S^n$ sono omotope esattamente quando i loro gradi sono uguali.

## Applicazioni tra superfici

La parte 2 della @def:cell-degree dà il grado di un'applicazione tra due superfici chiuse con $H_2 \cong \mathbb{Z}$, una volta scelti i generatori. Un'applicazione $f \colon S^2 \to T^2$ ha grado $0$. Infatti il piano $\mathbb{R}^2$ ricopre $T^2$, e $S^2$ è semplicemente connessa, quindi $f$ si solleva a un'applicazione $S^2 \to \mathbb{R}^2$ (@cor:covr-simply-connected-lift). Così $f$ si fattorizza attraverso uno spazio contraibile, e $f_* = 0$ su $H_2$. Nella direzione opposta, contrarre lo $1$-scheletro di $T^2$ in un punto dà un'applicazione $T^2 \to T^2 / T^1 \cong S^2$ di grado $\pm 1$. La @sec:cell-computations lo dimostra, con il generatore di $H_2$ dato dalla $2$-cella.

::: check chk:cell-degree
1. Trova il grado dell'applicazione antipodale di $S^1$, $S^2$ e $S^3$. Quale delle tre è omotopa all'identità?
2. Sia $f(x_0, x_1, x_2) = (x_0, x_1, |x_2|)$ su $S^2$. Trova le controimmagini del polo nord $(0, 0, 1)$ e i loro gradi locali, e verifica il @lem:cell-local-sum.
3. Dimostra che un'applicazione $S^2 \to S^2$ di grado $0$ ha un punto fisso e un punto $x$ con $f(x) = -x$.
:::
