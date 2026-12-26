---
title: Esercizi
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/exercises.md
source_hash: "d491faf1"
translator: agent
reviewed_by: ""
---

::: exercise exr:psv-rod-two {level=1}
Risolvi l'equazione del calore sulla barra $0 < x < \pi$ con estremità a $0$ e dato iniziale $\sin x + 3 \sin 2x$. A quale istante l'ampiezza della seconda onda è l'$1$ per cento dell'ampiezza della prima?
:::

::: exercise exr:psv-square-five {level=1}
Trova i primi cinque autovalori distinti del quadrato unitario e la molteplicità di ciascuno. Usa l'@eq:psv-box.
:::

::: exercise exr:psv-disc-data {level=1}
Trova la funzione armonica nel disco unitario con valori al bordo $\cos^2\theta$, come polinomio in $x$ e $y$. Poi scrivi la soluzione per una funzione continua $g(\theta)$ come serie in $r^m \cos m\theta$ e $r^m \sin m\theta$. Perché converge per $r < 1$?
:::

::: exercise exr:psv-p2 {level=1}
Scrivi $r^2 P_2(\cos\theta)$ e $r^3 P_3(\cos\theta)$ come polinomi in $x$, $y$, $z$, dove $z = r\cos\theta$. Verifica che il primo sia armonico. Quale funzione armonica nella palla unitaria ha valori al bordo $z^2$?
:::

::: exercise exr:psv-insulated {level=2}
Una barra $0 < x < L$ ha estremità isolate, $u_x = 0$. Sia $g$ continua su $[0, L]$. Risolvi l'equazione del calore con una serie di coseni e dimostra che $u$ è continua fino a $t = 0$. Invece del principio del massimo usa il fatto che $K_t * G$ è al più $\max |G|$ in valore assoluto, dove $K_t$ è il nucleo del calore (@eq:pht-kernel). Dimostra che $u$ tende alla media di $g$ e trova quanto rapidamente.
:::

::: exercise exr:psv-rectangle-ab {level=2}
Sia $a \ge b$. Trova gli autovalori del rettangolo $(0, a) \times (0, b)$. Quale rettangolo di area $1$ ha il più piccolo $\lambda_1$? Per quali $a$ e $b$ l'autovalore $\lambda_2$ è doppio? Quale prodotto corrisponde a $\lambda_3$ se $a > b$?
:::

::: exercise exr:psv-ball {level=2}
Dimostra che $\frac{\sin \pi r}{r}$, con valore $\pi$ in $0$, è un'autofunzione della palla unitaria in $\mathbb{R}^3$ con autovalore $\pi^2$. Perché $\lambda_1 = \pi^2$?
:::

::: exercise exr:psv-plucked {level=2}
Una corda di lunghezza $L$ viene tirata nel punto medio fino all'altezza $h$ e poi rilasciata. Quindi $g(x) = \frac{2h}{L} \min(x, L - x)$ e la velocità iniziale è $0$. Trova la serie. Dimostra che converge uniformemente e che vale l'@eq:psv-dalembert. Dove $u$ non è derivabile? In che senso $u$ risolve l'equazione delle onde?
:::

::: exercise exr:psv-trial-square {level=2}
Usa $x(1 - x)y(1 - y)$ come funzione test sul quadrato unitario. Confronta la maggiorazione con $\lambda_1$. Quale maggiorazione di $\pi$ ottieni?
:::

::: exercise exr:psv-poincare {level=3}
Dimostra la @prop:psv-poincare. Comincia da una funzione test su un segmento che va da un piano all'altro, e usa la sua serie di seni. Per l'ultima affermazione sia $(u_j)$ una successione di Cauchy rispetto alla norma $D(u, u)^{1/2}$.
:::

::: exercise exr:psv-dimension {level=3}
Dimostra la @prop:psv-dimension. Per polinomi $p$ e $q$ a coefficienti reali sia $p(\partial)$ l'operatore differenziale con $\partial_i$ al posto di $x_i$, e sia $[p, q] = (p(\partial) q)(0)$. Dimostra che è un prodotto scalare su $\mathcal{P}_l$ e che $[r^2 s, q] = [s, \Delta q]$. Per la parte 3 usa la seconda identità di Green nella palla unitaria.
:::

::: exercise exr:psv-addition {level=3}
Sia $Y_1, \dots, Y_{2l+1}$ una base ortonormale delle armoniche sferiche di grado $l$. Il teorema di addizione dice che per $\omega, y \in S$
$$ \sum_{j=1}^{2l+1} Y_j(\omega) Y_j(y) = \frac{2l+1}{4\pi} P_l(\omega \cdot y) . $$
Verificalo per $l = 1$ con un calcolo diretto. Poi dimostralo per ogni $l$.
:::

::: exercise exr:psv-monotone {level=3}
Dimostra il @cor:psv-monotone. Per i lati isolati gli autovalori di un rettangolo corrispondono ai prodotti di coseni della @prop:psv-rectangle, e il più piccolo è $0$. Trova un rettangolo contenuto nel quadrato unitario il cui secondo autovalore con lati isolati sia minore di quello del quadrato.
:::

::: exercise exr:psv-neumann-cube {level=3}
La funzione $N_1$ del @lem:psv-cube conta gli autovalori di un cubo con facce isolate.

1. Dimostra che $N_0$ e $N_1$ soddisfano la stessa legge dell'@eq:psv-weyl.
2. Sia $n = 2$. Dimostra che $N_1 - N_0 = 2\lfloor R \rfloor + 1$ ed esprimi il numero $L(R)$ di tutti gli $m \in \mathbb{Z}^2$ con $|m| \le R$ mediante $N_0$ e $\lfloor R \rfloor$.
3. È noto che $L(R) = \pi R^2 + o(R)$. Trova il secondo termine di $N_0$ e di $N_1$ per un quadrato e confronta i segni.
:::

::: exercise exr:psv-weyl-courant {level=4 source=weyl1912}
Weyl lavorò con operatori integrali e Courant con la formula min-max [@courant1920]. Per un operatore compatto autoaggiunto $T$ siano $\mu_1(T) \ge \mu_2(T) \ge \cdots$ i suoi autovalori positivi con le ripetizioni, seguiti da zeri se sono in numero finito.

1. Dimostra la disuguaglianza di Weyl $\mu_{i+j-1}(T_1 + T_2) \le \mu_i(T_1) + \mu_j(T_2)$ per $i, j \ge 1$.
2. Supponi che $k \mu_k(T_1) \to A$, $k \mu_k(T_2) \to 0$ e $k \mu_k(-T_2) \to 0$ per $k \to \infty$. Dimostra che $k \mu_k(T_1 + T_2) \to A$. Quindi una piccola variazione dell'operatore non cambia la legge.
3. Sia $U \subset \mathbb{R}^2$ limitato e aperto. Per $0 < \rho \le 1$ supponi che l'area dell'insieme dei punti a distanza al più $\rho$ da $\partial U$ sia al più $C_0 \rho$. Dimostra una maggiorazione dell'errore del tipo trovato da Courant,
$$ \Big| N(\lambda) - \frac{|U| \lambda}{4\pi} \Big| \le C \sqrt\lambda \log \lambda \qquad (\lambda \ge 2) . $$
Usa quadrati grandi lontani da $\partial U$ e quadrati piccoli vicino al bordo, con lati $1, \frac12, \frac14, \dots$ fino a circa $\frac{1}{\sqrt\lambda}$.
:::

::: exercise exr:psv-isospectral {level=4 source=gordonwebbwolpert1992}
Gordon, Webb e Wolpert trovarono due regioni piane non congruenti con gli stessi autovalori. Questa è la dimostrazione di Buser, Conway, Doyle e Semmler per una coppia di questo tipo [@buserconwaydoylesemmler1994].

Sia $T$ un triangolo vicino a uno equilatero, con lati $a$, $b$, $c$ di tre lunghezze diverse. Una copia incollata a un triangolo su uno dei suoi lati è l'immagine speculare rispetto a quel lato. La regione $U$ è l'interno dell'unione di sette triangoli. Incolla $1$, $2$, $4$ al triangolo $0$ sui lati $a$, $b$, $c$. Poi incolla $6$ a $1$ su $c$, $5$ a $2$ su $a$, e $3$ a $4$ su $b$. La regione $U'$ è costruita nello stesso modo a partire da $0'$, ma nel secondo passo incolla $6'$ a $1'$ su $b$, $5'$ a $2'$ su $c$, e $3'$ a $4'$ su $a$.

1. Dimostra che due aperti limitati con gli stessi autovalori hanno lo stesso volume se i loro bordi sono insiemi di misura nulla.
2. Piega una funzione $f$ su $U$ in sette funzioni $f_0, \dots, f_6$ su $T$. Cerca un'applicazione $f \mapsto f'$ da $V(U)$ a $V(U')$ che cominci con $f_0' = f_1 + f_2 + f_4$ e $f_1' = f_0 + f_5 - f_4$. Dimostra che manda autofunzioni in autofunzioni e che $U$ e $U'$ hanno gli stessi autovalori con le stesse molteplicità.
3. Dimostra che $U$ e $U'$ non sono congruenti.
:::

::: exercise exr:psv-count-disc {level=2 compute=true}
Calcola $N(\lambda)$ del disco unitario per $\lambda = 100$, $400$, $1000$, $2500$ e $10000$ dagli zeri delle funzioni di Bessel. Confronta con $\frac\lambda4$ e con $\frac\lambda4 - \frac{\sqrt\lambda}{2}$. Perché puoi fermarti al primo $m$ che non ha un zero $j_{m,k} \le \sqrt\lambda$?
:::

::: exercise exr:psv-lean {level=1 lean=true}
In Lean con Mathlib, dimostra che per ogni numero naturale $n$ la funzione $e^{-n^2 t} \sin nx$ risolve $u_t = u_{xx}$ e vale $0$ per $x = 0$ e $x = \pi$.
:::

## Approfondimenti

- Bernoulli sentì che una corda suona più toni insieme e concluse che ogni moto è una somma di onde sinusoidali. Che cosa dimostravano le sue orecchie, e che cosa no?
- Spiega a un compagno perché un tamburo non ha una nota definita, mentre una corda ce l'ha. Che cosa cambieresti in un tamburo per dargli una nota definita?
- La legge di Weyl «sente» l'area di un tamburo. Quali altri fatti potrebbe contenere un elenco di toni?
- Progetto: tendi una pellicola sottile su una ciotola rotonda, spargici sopra del sale, e canta lì vicino oppure avvicina un altoparlante. Disegna le linee su cui il sale si ferma per toni diversi, e trova $m$ e $k$ per ogni figura.
