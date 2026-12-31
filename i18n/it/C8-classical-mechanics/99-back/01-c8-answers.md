---
title: Risposte alla verifica
source: content/C8-classical-mechanics/99-back/01-c8-answers.md
source_hash: "b1fa1c5d"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:c8-are-you-ready all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione di N4, G4, N2, A1 o A2 che insegna la competenza, e l'etichetta del risultato principale. Se hai sbagliato una domanda, leggi quella sezione e poi rifai la domanda.

1. Gli equilibri sono gli zeri di $(y, -\sin x)$, quindi sono $(0, 0)$ e $(\pm\pi, 0)$. Il potenziale è $V(x) = -\cos x$. Ha un minimo in $x = 0$, quindi l'origine è un centro. In $x = \pm\pi$ la linearizzazione ha la matrice con righe $(0, 1)$ e $(1, 0)$, con autovalori $\pm 1$, quindi questi punti sono selle. L'energia $E = y^2/2 - \cos x$ vale $1$ nei selle, quindi le orbite che li collegano stanno sul livello $E = 1$. In $x = 0$ hanno velocità $|y| = 2$. (N4, Sezioni 11.1 e 11.3, @cor:phpl-minimum.)
2. Il polinomio caratteristico è $x^2 + 1$, con radici $\pm i$. Quindi $x(t) = a\cos t + b\sin t$, e le condizioni iniziali danno $x(t) = \cos t$. Il periodo è $2\pi$. Ogni soluzione $a\cos t + b\sin t$ ha periodo $2\pi$, quindi il periodo non dipende dall'ampiezza. (N4, Sezione 2.6, @thm:lsys-order-n-basis.)
3. La matrice ha righe $(0, 1)$ e $(-1, -1)$, la traccia $-1$ e il determinante $1$. I suoi autovalori sono le radici di $\lambda^2 + \lambda + 1$, cioè $(-1 \pm i\sqrt{3})/2$. Tutti e due hanno parte reale $-1/2 < 0$, quindi l'origine è un fuoco stabile, ed è asintoticamente stabile. (N4, Sezione 2.4, @thm:lsys-classification, e Sezione 10.1, @def:lyap-asymptotic.)
4. Il sistema è $x'' = -V'(x)$ con $V(x) = -x^2/2 + x^4/4$. Quindi $H = y^2/2 - x^2/2 + x^4/4$ è un primo integrale. Verifica: $\nabla H \cdot (y, x - x^3) = (x^3 - x) y + y (x - x^3) = 0$. (N4, Sezione 3.7, @def:exu-first-integral, e Sezione 11.3, @thm:phpl-energy.)
5. Il sistema è $x' = y$, $y' = -x$. Le soluzioni con condizioni iniziali $(1, 0)$ e $(0, 1)$ sono $(\cos t, -\sin t)$ e $(\sin t, \cos t)$. A $t = 2\pi$ tutte e due tornano al punto di partenza, quindi la matrice di monodromia è l'identità $I$, e la sua traccia è $2$. (N4, Sezione 5.6, @def:lvar-monodromy.)
6. Con $f(x) = x$ e $h = 0.1$ le quattro pendenze sono $s_1 = 1$, $s_2 = 1.05$, $s_3 = 1.0525$ e $s_4 = 1.10525$. Il passo dà $x_1 = 1 + \frac{0.1}{6}(s_1 + 2s_2 + 2s_3 + s_4) = 1.105170833$. Questo è $1 + h + h^2/2 + h^3/6 + h^4/24$, il polinomio di Taylor di $e^h$ di grado 4. Poiché $e^{0.1} = 1.105170918$, l'errore è circa $8.5 \times 10^{-8}$. (N4, Sezione 1.7, @alg:foe-rk4.)
7. Sia $F = x^2 + y^2 - z^2$. Il suo differenziale $dF = 2(x, y, -z)$ è nullo solo nell'origine, che non appartiene a $F = 1$. Quindi 1 è un valore regolare, e $F = 1$ è una sottovarietà regolare di dimensione 2, un iperboloide di una falda. L'insieme $F = 0$ è un cono doppio. L'origine è un punto critico su di esso, e il cono non è una sottovarietà regolare di nessuna dimensione vicino al suo vertice. (G4, Sezione 3.5, @thm:sie-regular-level-set.)
8. $SO(3)$ è una sottovarietà regolare dello spazio delle matrici $3 \times 3$, e $T_I SO(3)$ è lo spazio delle matrici antisimmetrice, $B^{\mathsf{T}} = -B$. Una matrice antisimmetrica $3 \times 3$ è determinata dai suoi tre elementi sopra la diagonale, quindi la dimensione è $3$. (G4, Sezione 3.5, @prop:sie-orthogonal-group.)
9. Il campo è il campo lineare $A\mathbf{x}$ con $A$ di righe $(1, 1)$ e $(0, 1)$. Poiché $A = I + N$ con $N^2 = 0$, ottieni $e^{tA} = e^t(I + tN)$. Quindi $\theta_t(x, y) = e^t (x + ty, \ y)$ per ogni $t$, e il campo è completo. (G4, Sezione 5.3, @def:vff-flow, e N4, Sezione 2.2, @thm:lsys-exp-solution.)
10. Per una funzione $f$, $X(Yf) = x \, \partial_y (y f_x) = x f_x + xy f_{xy}$ e $Y(Xf) = y \, \partial_x (x f_y) = y f_y + xy f_{xy}$. La differenza è $x f_x - y f_y$. Quindi $[X, Y] = x \, \partial/\partial x - y \, \partial/\partial y$. (G4, Sezione 5.6, @def:vff-lie-bracket.)
11. $d(x \, dy) = dx \wedge dy$. (G4, Sezione 8.4, @def:dfm-exterior-derivative.)
12. Per un vettore $w$, $(i_X(dx \wedge dy))(w) = (dx \wedge dy)(\partial/\partial x, w) = dy(w)$. Quindi $i_X(dx \wedge dy) = dy$. (G4, Sezione 8.1, @def:dfm-interior-product.)
13. Il gradiente è $(3x^2 - 3, 2y)$, quindi i punti critici sono $(1, 0)$ e $(-1, 0)$. L'hessiana è la matrice diagonale con elementi $6x$ e $2$. In $(1, 0)$ è definita positiva, quindi $f$ ha lì un minimo locale, di valore $-2$. In $(-1, 0)$ i suoi elementi sono $-6$ e $2$, quindi è un punto di sella, di valore $2$. (N2, Sezione 7.3, @thm:second-derivative-test-rn.)
14. Il polinomio caratteristico è $(2 - \lambda)^2 - 1$, con radici $1$ e $3$. Gli autovettori sono $(1, 1)$ per $1$ e $(1, -1)$ per $3$. Sono ortogonali, come afferma il teorema spettrale. (A1, Sezione 12.2, @thm:spectral-real.)
15. La forma è $B(x, y) = x^{\mathsf{T}} M y$, dove $M$ ha gli elementi $1$ sopra la diagonale nelle posizioni $(1, 2)$, $(2, 3)$ e $(3, 4)$, e $-1$ nelle posizioni speculari. Poiché $M^{\mathsf{T}} = -M$, ottieni $B(x, x) = 0$, quindi $B$ è alternante. Il suo determinante è $1$, quindi il rango è $4$ e $B$ è non degenere. Una base simplettica è $e_1 = u_1$, $f_1 = u_2$, $e_2 = u_3 + u_1$, $f_2 = u_4$, nella base standard $u_1, \dots, u_4$. (A2, Sezione 10.6, @thm:form-symplectic-basis.)
