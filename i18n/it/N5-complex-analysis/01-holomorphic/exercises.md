---
title: Esercizi
source: content/N5-complex-analysis/01-holomorphic/exercises.md
source_hash: "ac04a0b7"
translator: agent
reviewed_by: ""
---

::: exercise exr:hol-arithmetic {level=1}
Scrivi ogni numero nella forma $a + bi$.

1. $(3 - 2i) + (1 + 5i)(2 - i)$.
2. $\dfrac{1 + i}{2 - 3i}$.
3. $i^{2027}$ e $(1 - i)^{10}$.
:::

::: exercise exr:hol-moduli {level=1}
1. Calcola $|3 + 4i|$, $|(1 + i)^7|$ e $\left| \dfrac{(2 + i)^3}{(1 - 2i)^2} \right|$ senza sviluppare le potenze.
2. Dimostra che $\overline{1/z} = 1/\bar z$ e $|z^n| = |z|^n$ per $z \neq 0$ e ogni intero $n$.
3. Descrivi gli insiemi $\{ z : |z - 1| = |z + 1| \}$ e $\{ z : |z - i| < |z + i| \}$.
:::

::: exercise exr:hol-polar-roots {level=1}
1. Scrivi $1 - \sqrt3 i$ e $-5$ in forma polare e indica i loro argomenti principali.
2. Calcola $(1 - \sqrt3 i)^{6}$ con l'@eq:hol-de-moivre.
3. Trova le tre radici cubiche di $i$ nella forma $a + bi$ e le quattro soluzioni di $z^4 = -16$.
:::

::: exercise exr:hol-cr-check {level=1}
Scrivi ogni funzione come $u + iv$, verifica le equazioni di Cauchy-Riemann e stabilisci dove è olomorfa. Calcola $f'$ dove esiste.

1. $f(z) = z^3 - 2z$.
2. $f(z) = 1/z$ su $\mathbb{C} \setminus \{0\}$.
3. $f(x + iy) = x^2 + iy^2$.
:::

::: exercise exr:hol-parallelogram {level=2}
1. Dimostra la legge del parallelogramma $|z + w|^2 + |z - w|^2 = 2|z|^2 + 2|w|^2$ e spiega il nome.
2. Dimostra che $|z + w| = |z| + |w|$ per $z, w \neq 0$ esattamente quando $w = tz$ per un numero reale $t > 0$.
3. Siano $|z| < 1$ e $|w| < 1$. Dimostra che $|1 - \bar w z|^2 - |z - w|^2 = (1 - |z|^2)(1 - |w|^2)$ e deduci $\left| \dfrac{z - w}{1 - \bar w z} \right| < 1$.
:::

::: exercise exr:hol-inversion-sphere {level=2}
Sia $R$ la rotazione di $\mathbb{R}^3$ dell'angolo $\pi$ attorno all'asse $X_1$, $R(X_1, X_2, X_3) = (X_1, -X_2, -X_3)$.

1. Dimostra che $R(P(z)) = P(1/z)$ per $z \neq 0$, dove $P$ è la proiezione stereografica, e che $R$ scambia $P(0)$ e $P(\infty)$.
2. Deduci che $z \mapsto 1/z$, con $0 \mapsto \infty$ e $\infty \mapsto 0$, è un'isometria rispetto alla distanza cordale.
3. Deduci dal @thm:hol-stereographic-circles che $1/z$ trasforma l'insieme delle circonferenze e delle rette di $\mathbb{C}$ in sé.
:::

::: exercise exr:hol-where-differentiable {level=2}
1. Dimostra che $f(z) = |z|^2$ è derivabile in senso complesso in $0$ e in nessun altro punto.
2. Trova i punti in cui $f(z) = z \operatorname{Re} z$ è derivabile in senso complesso. È olomorfa su qualche insieme aperto?
3. Sia $f(x + iy) = \sqrt{|xy|}$. Dimostra che $f$ soddisfa l'@eq:hol-cauchy-riemann in $0$, ma non è derivabile in senso complesso in $0$.
:::

::: exercise exr:hol-harmonic-conjugate {level=2}
1. Dimostra che $u = x^3 - 3xy^2$ è armonica e trova tutte le $v$ tali che $u + iv$ sia olomorfa su $\mathbb{C}$. Scrivi $u + iv$ come funzione di $z$.
2. Fai lo stesso per $u = e^{x} \cos y - 2xy$.
3. Dimostra che $u = x^2 + 2y^2$ non è la parte reale di alcuna funzione olomorfa.
:::

::: exercise exr:hol-grid-compute {level=2 compute=true}
Usa il pacchetto `examples/N5/cplx`, oppure un programma tuo, per l'applicazione $f(z) = (z - 1)/(z + 1)$.

1. Disegna le immagini delle rette $x = a$ per $a = 0, \pm\tfrac12, \pm1, \pm2$, e delle rette $y = b$ per gli stessi valori, con $|x|, |y| \le 4$. Quali rette passano per il polo $-1$ e come le tratta il programma?
2. Indovina le immagini dell'asse immaginario e del semipiano destro, e dimostra la tua congettura.
3. Calcola l'errore nelle equazioni di Cauchy-Riemann in $z = 2 + i$ con i passi $h = 10^{-2}, 10^{-4}, 10^{-6}$ e spiega come varia con $h$.
:::

::: exercise exr:hol-lean {level=2 lean=true}
In Mathlib un numero complesso $z$ ha la norma `‖z‖`, il modulo della @def:hol-modulus, e il coniugato `conj z`, con la notazione dello scope `ComplexConjugate`. Dimostra in Lean:

1. `‖z * w‖ = ‖z‖ * ‖w‖` e `‖z + w‖ ≤ ‖z‖ + ‖w‖`;
2. `z * conj z = ((‖z‖ ^ 2 : ℝ) : ℂ)`, che è l'@eq:hol-z-zbar;
3. la legge del parallelogramma dell'@exr:hol-parallelogram.

Cerca i lemmi di Mathlib con `exact?` o nella documentazione.
:::

::: lean exr:hol-lean
:::

::: exercise exr:hol-cr-polar {level=3}
Sia $f$ derivabile in senso complesso in $a = r_0(\cos\theta_0 + i \sin\theta_0) \neq 0$ e poni $f(r\cos\theta + i r\sin\theta) = U(r, \theta) + i V(r, \theta)$.

1. Mostra che $U_r = \frac1r V_\theta$ e $V_r = -\frac1r U_\theta$ in $(r_0, \theta_0)$. Confronta i rapporti incrementali di $f$ lungo il raggio e lungo la circonferenza passante per $a$.
2. Mostra che $f'(a) = (\cos\theta_0 - i\sin\theta_0)(U_r + i V_r)$.
3. Usa il punto 1 per mostrare che $f(z) = \ln|z| + i \operatorname{Arg} z$ soddisfa le equazioni su $\mathbb{C} \setminus (-\infty, 0]$, e calcola $f'$.
:::

::: exercise exr:hol-line-constant {level=3}
Sia $U$ una regione e $f \in H(U)$.

1. Supponi che tutti i valori di $f$ stiano su una retta $\{ c + tw : t \in \mathbb{R} \}$ con $w \neq 0$. Dimostra che $f$ è costante, applicando la @prop:hol-modulus-constant a $(f - c)/w$.
2. Supponi che $\operatorname{Re} f$ e $\operatorname{Im} f$ soddisfino $a \operatorname{Re} f + b \operatorname{Im} f = 0$ con $(a, b) \neq (0, 0)$ reali. Dimostra che $f$ è costante.
3. Supponi che $f$ e $\bar f$ siano entrambe olomorfe su $U$. Dimostra che $f$ è costante.
:::

::: exercise exr:hol-angles {level=3}
Siano $\gamma_1, \gamma_2 \colon (-1, 1) \to U$ curve derivabili con $\gamma_1(0) = \gamma_2(0) = a$ e velocità non nulle $\gamma_1'(0)$, $\gamma_2'(0)$. L'angolo da $\gamma_1$ a $\gamma_2$ in $a$ è un argomento di $\gamma_2'(0) / \gamma_1'(0)$.

1. Sia $f$ derivabile in senso complesso in $a$ con $f'(a) \neq 0$. Dimostra che $(f \circ \gamma_j)'(0) = f'(a) \gamma_j'(0)$ e che $f$ conserva l'angolo da $\gamma_1$ a $\gamma_2$.
2. Dimostra che $z \mapsto \bar z$ cambia il segno di ogni angolo.
3. Dimostra che $f(z) = z^2$ trasforma due rette per $0$ con angolo $\alpha$ fra loro in due raggi con angolo $2\alpha$. Usa questo fatto per spiegare l'angolo $\pi/4$ in $0$ della @fig:hol-level-curves.
:::

::: exercise exr:hol-looman {level=4 source=looman1923}
Il teorema di Looman e Menchoff afferma: una funzione continua su un insieme aperto le cui quattro derivate parziali esistono in ogni punto e soddisfano l'@eq:hol-cauchy-riemann in ogni punto è olomorfa. Questo esercizio dimostra il caso in cui le derivate parziali sono continue e mostra che la continuità di $f$ non si può eliminare.

1. Deduci il caso delle derivate parziali continue dal @thm:hol-cr-sufficient e spiega perché il caso generale è più difficile.
2. Poni $g(x + iy) = e^{-x}(\cos y - i \sin y)$, $f(z) = g(1/z^4)$ per $z \neq 0$ e $f(0) = 0$. Dimostra che $f$ è olomorfa su $\mathbb{C} \setminus \{0\}$ per l'@ex:hol-exponential-cr e la @prop:hol-rules.
3. Dimostra che $f(t) \to 0$ e $f(it) \to 0$ per $t \to 0$ con $t$ reale, e deduci che le quattro derivate parziali di $f$ esistono in $0$ e vi sono nulle. Quindi l'@eq:hol-cauchy-riemann vale ovunque.
4. Dimostra che $|f(z)| = e^{1/t^4}$ per $z = t(1 + i)/\sqrt 2$ con $t \neq 0$ reale. Quindi $f$ non è continua in $0$ e non è olomorfa su $\mathbb{C}$.
:::

::: exercise exr:hol-no-three {level=4 source=hurwitz1898}
Hurwitz dimostrò che un prodotto bilineare su $\mathbb{R}^n$ con $|xy| = |x||y|$ esiste solo per $n = 1, 2, 4, 8$. Questo esercizio dimostra che non esiste per $n = 3$. Supponi che $\mathbb{R}^3$ ammetta un prodotto bilineare con $|xy| = |x||y|$ per ogni $x, y$, dove $|\cdot|$ è la norma euclidea.

1. Per $x \in \mathbb{R}^3$ poni $L_x$ l'applicazione lineare $y \mapsto xy$. Dimostra che $L_x^{\mathsf T} L_x = |x|^2 I$.
2. Siano $u, v$ ortonormali. Applica il punto 1 a $x = u + tv$ per $t$ reale e deduci $L_u^{\mathsf T} L_v + L_v^{\mathsf T} L_u = 0$.
3. Dimostra che $A = L_u^{\mathsf T} L_v$ soddisfa $A^{\mathsf T} = -A$ e $A^{\mathsf T} A = I$, quindi $A^2 = -I$.
4. Calcola i determinanti in $A^2 = -I$ e giungi a una contraddizione. Perché il ragionamento non funziona in $\mathbb{R}^2$, dove il prodotto complesso esiste?
:::
