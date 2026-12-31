---
title: Esercizi
source: content/G9-differential-topology/04-oriented-intersection/exercises.md
source_hash: "1a762d0f"
translator: agent
reviewed_by: ""
---

::: exercise exr:oint-sine {level=1}
Sia $X$ il grafico di $y = \sin x$ nel piano, orientato verso destra, e sia $Z$ l'asse $x$, orientato verso destra.

1. Trova il segno di ogni intersezione di $X$ con $Z$ usando @eq:oint-sign.
2. Prendi la parte di $X$ sopra $[-10, 10]$. Qual è la somma dei segni? Perché non deve essere $0$, e perché la somma su una tale parte può essere solo $-1$, $0$ oppure $1$?
:::

::: exercise exr:oint-double {level=1}
Sia $V(x, y) = (x^2 - y^2, 2xy)$.

1. Trova l'indice dello zero $\mathbf{0}$ dall'angolo di $V$ sulla circonferenza unitaria.
2. Trova gli zeri di $(x^2 - y^2 - \varepsilon, 2xy)$ per $\varepsilon > 0$ e per $\varepsilon < 0$ e i loro indici dal determinante. Confronta con la parte 1.
:::

::: exercise exr:oint-gradients {level=1}
1. Trova l'indice in $\mathbf{0}$ del gradiente di $xy$ e del gradiente di $x^3 - 3xy^2$.
2. Sia $f$ la parte reale di $z^n$ per $n \geq 2$. Dimostra che il suo gradiente è $n \bar{z}^{n-1}$ e trova l'indice.
3. Quante valli scendono dal punto $\mathbf{0}$ del grafico di $f$? Esprimi l'indice con questo numero.
:::

::: exercise exr:oint-square-plus-one {level=1}
Sia $f(z) = z^2 + 1$ e $f(\infty) = \infty$, un'applicazione della sfera $\mathbb{C} \cup \{\infty\}$ in sé.

1. Dimostra che $f$ è liscia vicino a $\infty$ e trova il suo grado dalle controimmagini di $0$.
2. Qual è il grado di $z \mapsto \bar{z}^2 + 1$?
3. Trova i punti fissi di $f$ e verifica l'@eq:oint-lefschetz.
:::

::: exercise exr:oint-lean-index {level=1 lean=true}
L'indice del campo $z^k$ in $0$ è $\frac{1}{2\pi i} \oint \frac{(z^k)'}{z^k} \, dz$ su una circonferenza attorno a $0$. Dimostra in Lean che questo numero è $k$ per ogni intero $k$. Per $k < 0$ il campo $z^k$ è $\bar{z}^{|k|}$ per una funzione positiva.

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral
import Mathlib.Analysis.Calculus.Deriv.ZPow

open Complex Real

example (k : ℤ) (R : ℝ) (hR : 0 < R) :
    (2 * π * I)⁻¹ * ∮ z in C(0, R), deriv (fun w : ℂ => w ^ k) z / z ^ k = k := by
  sorry
```
:::

::: exercise exr:oint-circle-self {level=2}
Sia $N$ una superficie connessa orientabile senza bordo e sia $C \subset N$ una sottovarietà che è una circonferenza, con un'orientazione.

1. Dimostra che $C \cdot C = 0$ senza usare la @prop:oint-symmetry: trova un cammino omotopo a $C$ che non incontra $C$.
2. Dimostra che $N \setminus C$ è connesso esattamente quando esiste un laccio $f$ in $N$ con $I(f, C) = 1$.
:::

::: exercise exr:oint-symmetry-linear {level=2}
Sia $V$ uno spazio vettoriale orientato e siano $A, B \subseteq V$ sottospazi orientati con $A + B = V$, di codimensioni $\alpha$ e $\beta$. Orienta $A \cap B$ come controimmagine di $B$ con l'inclusione $A \to V$.

1. Dimostra che $A \cap B = (-1)^{\alpha\beta} \, B \cap A$ come spazi orientati.
2. Quale parte della @prop:oint-symmetry è il caso $\alpha + \beta = \dim V$?
3. Sia $A$ il piano $z = 0$ con base $(\mathbf{e}_1, \mathbf{e}_2)$ e $B$ il piano $x = 0$ con base $(\mathbf{e}_2, \mathbf{e}_3)$ in $\mathbb{R}^3$. Trova la direzione di $A \cap B$ e quella di $B \cap A$.
:::

::: exercise exr:oint-outward-ball {level=2}
Sia $D \subset \mathbb{R}^m$ la palla unitaria chiusa, $m \geq 1$, e sia $V \colon D \to \mathbb{R}^m$ continua.

1. Sia $V(\mathbf{x}) \cdot \mathbf{x} > 0$ su $\partial D$. Dimostra con il grado di $V/|V|$ su $\partial D$ che $V$ ha uno zero.
2. Dimostra che basta che $V(\mathbf{x})$ non sia della forma $-c\mathbf{x}$ con $c \geq 0$ su $\partial D$.
3. Deduci il teorema di Brouwer: ogni funzione continua $f \colon D \to D$ ha un punto fisso.
4. Nella parte 1, supponi che $V$ abbia un numero finito di zeri. Qual è la somma dei loro indici?
:::

::: exercise exr:oint-hairy-sphere {level=2}
1. Dimostra con il @thm:oint-poincare-hopf che ogni campo vettoriale continuo su $S^{2n}$ ha uno zero, per $n \geq 1$.
2. Trova un campo su $S^2$ con esattamente uno zero, e il suo indice.
3. Esiste un campo su $S^2$ i cui zeri abbiano tutti indice $-1$? Uno i cui zeri abbiano tutti indice $1$ e ce ne siano tre?
:::

::: exercise exr:oint-product-field {level=2}
1. Scrivi un campo senza zeri su $S^1 \times S^2$.
2. Siano $M$ e $N$ varietà chiuse. Usa il campo $(V(x), W(y))$ su $M \times N$ per dimostrare $\chi(M \times N) = \chi(M)\chi(N)$ con il @thm:oint-poincare-hopf.
3. Siano $M$ e $N$ connesse e supponi che $M \times N$ ammetta un campo senza zeri. $M$ o $N$ ne ammette uno?
:::

::: exercise exr:oint-link-direction {level=2}
Siano $K$ e $L$ due curve chiuse orientate e sconnesse in $\mathbb{R}^3$.

1. Come cambia $\operatorname{lk}(K, L)$ se una curva cambia orientazione, e se cambiano tutte e due?
2. Sia $\rho$ una riflessione di $\mathbb{R}^3$. Dimostra che $\operatorname{lk}(\rho(K), \rho(L)) = - \operatorname{lk}(K, L)$.
3. Un movimento continuo di $\mathbb{R}^3$ è una famiglia di omeomorfismi che parte dall'identità. Supponi che un tale movimento porti $K$ nella sua immagine speculare $\rho(K)$ e $L$ in $\rho(L)$, con le orientazioni. Quanto vale $\operatorname{lk}(K, L)$?
:::

::: exercise exr:oint-surface-sphere {level=2}
Sia $\Sigma$ una superficie chiusa connessa orientabile.

1. Dimostra che un'applicazione $f \colon \Sigma \to S^2$ è omotopa a un'applicazione costante esattamente quando $\int_\Sigma f^* \sigma = 0$, dove $\sigma$ è la forma d'area di $S^2$.
2. Sia $\Sigma \subset \mathbb{R}^3$ e sia $n \colon \Sigma \to S^2$ il versore normale con $\mathbb{R}n(x) \oplus T_x\Sigma = \mathbb{R}^3$. Sia $\pm \mathbf{v}$ un valore regolare di $n$. Dimostra che $V(x) = \mathbf{v} - (\mathbf{v} \cdot n(x)) \, n(x)$ è un campo su $\Sigma$ con zeri non degeneri, e che $\deg n = \chi(\Sigma)/2$.
3. Per quali $\Sigma \subset \mathbb{R}^3$ l'applicazione $n$ è omotopa a un'applicazione costante?
:::

::: exercise exr:oint-gauss-random {level=2 compute=true}
Prendi curve chiuse casuali $x(t) = \sum_{f=1}^3 (\mathbf{a}_f \cos ft + \mathbf{b}_f \sin ft)$ in $\mathbb{R}^3$ i cui coefficienti sono distribuiti normalmente con deviazione standard $1/f$.

1. Per $50$ coppie di curve con distanza almeno $0.15$, confronta l'integrale di Gauss calcolato con la formula dei trapezi con il numero dell'@alg:oint-linking per poligoni sulle curve. Quali numeri di allacciamento compaiono? Quanto è grande l'errore dell'integrale con $400$ punti su ogni curva?
2. Che cosa va storto per due curve che si avvicinano molto? Di cosa ha bisogno il poligono, perché il suo numero di allacciamento sia quello della curva?
:::

::: exercise exr:oint-torus-fixed {level=3}
Sia $A$ una matrice $n \times n$ a interi con $\det(1 - A) \neq 0$ e sia $f_A$ l'applicazione di $T^n = \mathbb{R}^n/\mathbb{Z}^n$ con questa matrice. Per il @thm:lef-torus essa ha $|\det(1 - A)|$ punti fissi. Sia $f \colon T^n \to T^n$ continua e omotopa a $f_A$.

1. Dimostra che $f$ è data da un'applicazione $F(x) = Ax + g(x)$ di $\mathbb{R}^n$, dove $g$ è continua e ha periodi $\mathbb{Z}^n$.
2. Dimostra che $F(x) = x + c$ ha una soluzione per ogni $c \in \mathbb{Z}^n$.
3. Deduci che $f$ ha almeno $|\det(1 - A)|$ punti fissi.
4. Supponi che $f$ sia liscia con punti fissi non degeneri. Qual è la somma dei loro segni?
:::

::: exercise exr:oint-odd-euler {level=3}
Sia $M$ una varietà chiusa di dimensione $m$.

1. Confronta gli indici di $V$ e $-V$ e dimostra che $\chi(M) = 0$ per $m$ dispari senza usare l'omologia a coefficienti modulo $2$. Serve un'orientazione?
2. Sia $M$ connessa e orientabile. Dimostra che $\Delta \cdot \Delta = \chi(M)$ in $M \times M$, e dai una seconda dimostrazione per $m$ dispari.
3. Sia $\phi_t$ un flusso continuo su una varietà chiusa $M$ con $\chi(M) \neq 0$. Dimostra che tutti i $\phi_t$ hanno un punto fisso comune.
:::

::: exercise exr:oint-hopf-map {level=3}
Sia $S^3 = \{(z, w) \in \mathbb{C}^2 : |z|^2 + |w|^2 = 1\}$ e sia $p \colon S^3 \to S^2 = \mathbb{C} \cup \{\infty\}$, $p(z, w) = z/w$, l'applicazione di Hopf. Per due curve orientate disgiunte in $S^3$, prendi un punto esterno a tutte e due e definisci il numero di allacciamento come quello delle loro immagini con la proiezione stereografica da quel punto, che conserva l'orientazione. Usa senza dimostrazione il fatto che il punto non conta.

1. Dimostra che $p^{-1}(0)$ e $p^{-1}(\infty)$ hanno numero di allacciamento $\pm 1$. Dimostra che due fibre qualsiasi distinte di $p$ hanno lo stesso numero di allacciamento $h = \pm 1$, con le orientazioni indotte dalle controimmagini.
2. Sia $q \colon S^2 \to S^2$ liscia di grado $d$ e siano $a \neq b$ valori regolari di $q$. Dimostra che $(q \circ p)^{-1}(a)$ e $(q \circ p)^{-1}(b)$ hanno numero di allacciamento $d^2 h$.
:::

::: exercise exr:oint-cp2-maps {level=3}
1. Sia $d \geq 2$ e $f([x, y, z]) = [x^d, y^d, z^d]$ su $\mathbb{C}P^2$. Trova tutti i punti fissi, dimostra che sono non degeneri con segno $+1$ e conta quanti sono.
2. Sia $f \colon \mathbb{C}P^2 \to \mathbb{C}P^2$ continua. Per G5, $f$ agisce su $H^2$ come moltiplicazione per un intero $d$ e su $H^4$ come $d^2$. Dimostra che $f$ ha un punto fisso (confronta la @prop:lef-even-projective), e che una $f$ liscia con punti fissi non degeneri e $d \neq 0, -1$ ne ha almeno tre.
3. Dimostra che $\mathbb{C}P^2$ non ha un'applicazione in sé di grado $-1$.
:::

::: exercise exr:oint-calugareanu {level=4 source=fuller1971}
Un nastro è una curva chiusa liscia $x(s)$ in $\mathbb{R}^3$ senza punti doppi, con lunghezza d'arco $s \in \mathbb{R}/\ell\mathbb{Z}$, e un campo liscio $u(s)$ di versori con $u \perp T = x'$. Per $\varepsilon > 0$ abbastanza piccolo, la curva $K$ e il suo secondo bordo $K_\varepsilon$, $x + \varepsilon u$, sono sconnesse. Sia $\operatorname{Lk} = \operatorname{lk}(K, K_\varepsilon)$ e
$$ \operatorname{Tw} = \frac{1}{2\pi} \oint \det(T, u, u') \, ds , \qquad \operatorname{Wr} = \frac{1}{4\pi} \oint \oint \frac{\det \bigl( x(s) - x(t), \, x'(s), \, x'(t) \bigr)}{|x(s) - x(t)|^3} \, ds \, dt . $$
Questi sono il numero di allacciamento, il *twist* e il *writhe*. Dimostra la formula di Călugăreanu
$$ \operatorname{Lk} = \operatorname{Wr} + \operatorname{Tw} . $$ {#eq:oint-calugareanu}

1. Sia $A$ l'insieme delle coppie $(s, t)$ con $s \leq t \leq s + \ell$, dove $(s, t)$ e $(s + \ell, t + \ell)$ sono identificate. Dimostra che $e(s, t) = (x(t) - x(s))/|x(t) - x(s)|$ si prolunga a un'applicazione liscia $A \to S^2$, con $e(s, s) = T(s)$ e $e(s, s + \ell) = -T(s)$. Deduci che $4\pi \operatorname{Wr} = \int_A e^*\sigma$ è finito.
2. Per $c(s, \varphi) = \cos\varphi \, u(s) + \sin\varphi \, T(s)$, $|\varphi| \leq \pi/2$, dimostra che $\int c^* \sigma = 4\pi \operatorname{Tw}$.
3. Sia $\lambda_\varepsilon$ l'applicazione dell'@eq:oint-linking per $K$ e $K_\varepsilon$, e sia $h > 0$ piccolo. Studia $\int \lambda_\varepsilon^*\sigma$ sulla parte $|t - s| \geq h$ e sulla striscia $|t - s| \leq h$, facendo prima $\varepsilon \to 0$ e poi $h \to 0$, e dimostra l'@eq:oint-calugareanu.
4. Calcola $\operatorname{Wr}$ per una curva piana. Quali dei tre numeri dipendono solo dalla curva $x$ e quali sono interi?
:::

## Approfondimento

- Prendi una cintura, fai un giro completo e chiudi la fibbia. Ora appoggia la cintura chiusa su un tavolo in modo che stia piatta, con un laccio. Dove è finito il giro? Usa i termini dell'@exr:oint-calugareanu.
- Una carta meteorologica della Terra mostra alcuni punti senza vento. Un amico conta tre punti di bonaccia e dice che ognuno è il centro di una tempesta con circonferenze attorno. È possibile? Quale altro tipo di punto di bonaccia deve esserci?
- Due persone contano le intersezioni di due curve chiuse nello stesso diagramma e ottengono segni diversi per ogni intersezione. Che cosa possono avere di diverso nelle loro convenzioni? Quali enunciati di questo capitolo restano validi per tutti e due?

*Progetto.* Scrivi un programma che legga il disegno di un campo vettoriale piano, una griglia di frecce. Dai giri delle frecce sui bordi dei quadratini, individua i quadratini con indice diverso da $0$. Provalo sull'@ex:oint-powers aggiungendo un piccolo errore a ogni freccia. Quando una griglia grossa dà un indice sbagliato, anche se la somma su tutti i quadratini è comunque corretta?
