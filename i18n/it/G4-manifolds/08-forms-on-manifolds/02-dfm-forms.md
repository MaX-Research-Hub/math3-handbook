---
title: Forme differenziali su varietà
source: content/G4-manifolds/08-forms-on-manifolds/02-dfm-forms.md
source_hash: "f13fea9d"
translator: agent
reviewed_by: ""
---

Una $1$-forma su una varietà è un campo di covettori, come nel Capitolo 7. Il riquadro (a) della @fig:dfm-opening disegna il differenziale $df$ di una funzione sul piano come la famiglia delle sue linee di livello. Una $2$-forma assegna un $2$-tensore alternato a ogni spazio tangente. Il riquadro (b) ne disegna una su $S^2$ come un campo di quadratini, ognuno con un verso di rotazione.

## Il fibrato dei tensori alternati

Sia $M$ una varietà liscia di dimensione $n$. Il Capitolo 7 ha costruito il fibrato $T^kT^*M$ la cui fibra in $p$ è $T^k(T_p^*M)$. All'interno di ogni fibra stanno i tensori alternati, $\Lambda^k(T_p^*M)$. Sia $\Lambda^kT^*M$ l'unione disgiunta di questi spazi, con la proiezione su $M$.

Sia $(U, (x^i))$ una carta. In ogni $p \in U$ i covettori $dx^1|_p, \dots, dx^n|_p$ formano la base duale dei vettori coordinati (@eq:tgt-df-coordinates). Così, per la @prop:dfm-wedge-basis, i tensori $dx^I|_p$ formano una base di $\Lambda^k(T_p^*M)$, e ogni $\alpha \in \Lambda^k(T_p^*M)$ è $\sum_I \alpha_I \, dx^I|_p$, con
$$ \alpha_I = \alpha\Big( \frac{\partial}{\partial x^{i_1}}\Big|_p, \dots, \frac{\partial}{\partial x^{i_k}}\Big|_p \Big) . $$ {#eq:dfm-components}
In una seconda carta $(\tilde{x}^j)$, l'@eq:tgt-covector-change scrive ogni $d\tilde{x}^j$ come combinazione dei $dx^i$. Fai il prodotto esterno di $k$ di questi e sviluppalo con l'@eq:dfm-wedge-det:
$$ d\tilde{x}^J = \sum_I \det\Big( \frac{\partial \tilde{x}^{j_a}}{\partial x^{i_b}} \Big)_{a, b = 1}^{k} \, dx^I . $$ {#eq:dfm-basis-change}
I coefficienti sono i minori $k \times k$ della matrice jacobiana, funzioni lisce sull'intersezione. Come nella @sec:vbd-constructions, i riferimenti $(dx^I)$ danno a $\Lambda^kT^*M$ la struttura di un fibrato vettoriale liscio di rango $\binom{n}{k}$, con i minori come funzioni di transizione. È un sottofibrato di $T^kT^*M$, e $\Lambda^1T^*M = T^*M$.

::: definition def:dfm-k-form (Forma differenziale)
Una **forma differenziale su una varietà** $M$, di grado $k$, o $k$-forma, è una sezione liscia $\omega$ di $\Lambda^kT^*M$: un $k$-tensore alternato $\omega_p$ su $T_pM$ in ogni punto $p$, liscio in $p$. Una $0$-forma è una funzione liscia. Indichiamo con $\Omega^k(M)$ lo spazio vettoriale delle $k$-forme su $M$.
:::

::: lean def:dfm-k-form
:::

Quindi una $k$-forma è un campo tensoriale covariante alternato di ordine $k$ (@def:tlie-tensor-field). In una carta è
$$ \omega = \sum_{I} \omega_I \, dx^I = \sum_{i_1 < \dots < i_k} \omega_{i_1 \dots i_k} \, dx^{i_1} \wedge \dots \wedge dx^{i_k} , $$ {#eq:dfm-form-coordinates}
con le componenti dell'@eq:dfm-components, e $\omega$ è liscia esattamente quando le sue componenti sono lisce in ogni carta di un atlante. Poiché $\Lambda^k(T_p^*M) = 0$ per $k > n$, non esistono forme non nulle di grado superiore a $n$. Le forme di grado $n$ sono le forme di grado massimo, e in una carta ognuna è $f \, dx^1 \wedge \dots \wedge dx^n$.

Le operazioni della @sec:dfm-alternating agiscono in ogni punto. Per $\alpha \in \Omega^k(M)$ e $\beta \in \Omega^l(M)$, il prodotto esterno $(\alpha \wedge \beta)_p = \alpha_p \wedge \beta_p$ è una $(k + l)$-forma. Le sue componenti in una carta sono somme di prodotti delle componenti di $\alpha$ e $\beta$ per l'@eq:dfm-wedge, quindi è liscia. Per una funzione $f$, $f \wedge \beta = f \beta$. Con il prodotto esterno, la somma $\Omega(M) = \bigoplus_k \Omega^k(M)$ è un'algebra, e in essa valgono le regole da 1 a 3. Per un campo vettoriale $X$, il prodotto interno $(i_X \omega)_p = i_{X_p} \omega_p$ è una $(k - 1)$-forma, con $i_X(\omega)(X_2, \dots, X_k) = \omega(X, X_2, \dots, X_k)$.

## Forme sulla sfera

La sfera ha una $2$-forma che misura l'area. Per $p \in S^2$ e $v, w \in T_pS^2 = p^\perp$ poni
$$ \omega_p(v, w) = \det(p, v, w) = p \cdot (v \times w) . $$ {#eq:dfm-area-form}
Questa è alternata e bilineare in $v$ e $w$. Per una coppia ortonormale $v$, $w$, il vettore $v \times w$ è $\pm p$, quindi $\omega_p(v, w) = \pm 1$. Il segno è $+$ quando $(v, w)$ ruota in senso antiorario visto dall'esterno, che è il verso dei quadratini della @fig:dfm-opening. Quindi $\omega_p(v, w)$ è l'area del parallelogramma di $v$ e $w$ con questo segno. Chiamiamo $\omega$ la forma d'area di $S^2$. Per l'@ex:dfm-oriented-plane con $\mathbf{n} = p$, $\omega$ è la restrizione alla sfera della $2$-forma
$$ \Phi = x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy $$ {#eq:dfm-area-form-r3}
di $\mathbb{R}^3$ ai vettori tangenti a $S^2$.

::: example ex:dfm-area-spherical (La forma d'area in coordinate sferiche)
Prendi le coordinate sferiche $x = \sin\varphi \cos\theta$, $y = \sin\varphi \sin\theta$, $z = \cos\varphi$, con $0 < \varphi < \pi$ e $\theta$ in un intervallo di lunghezza $2\pi$. I vettori coordinati sono
$$ \partial_\varphi = (\cos\varphi \cos\theta, \ \cos\varphi \sin\theta, \ -\sin\varphi) , \qquad \partial_\theta = (-\sin\varphi \sin\theta, \ \sin\varphi \cos\theta, \ 0) . $$
Il loro prodotto vettoriale è $\partial_\varphi \times \partial_\theta = \sin\varphi \, p$. Quindi $\omega(\partial_\varphi, \partial_\theta) = \sin\varphi$ per l'@eq:dfm-area-form, e per l'@eq:dfm-components
$$ \omega = \sin\varphi \, d\varphi \wedge d\theta . $$ {#eq:dfm-area-spherical}
La componente è positiva, quindi la carta $(\varphi, \theta)$ ruota nello stesso verso dei quadratini della @fig:dfm-opening. La cella $\pi/3 \le \varphi \le \pi/2$, $\pi/6 \le \theta \le \pi/3$ della @fig:dfm-area-form è un rettangolo nella carta. La sua area sulla sfera è $\int_{\pi/6}^{\pi/3} \int_{\pi/3}^{\pi/2} \sin\varphi \, d\varphi \, d\theta = \frac{\pi}{6} \cdot \frac12 = \frac{\pi}{12}$, per l'area di una superficie in N2. Archimede dà lo stesso numero: la fascia tra le quote $0$ e $\frac12$ ha area $2\pi \cdot \frac12$, e la cella è la frazione $\frac{1}{12}$ di essa.
:::

::: figure fig:dfm-area-form {fig=g4-dfm-area-form width=1.0}
La forma d'area di $S^2$ in due carte. (a) La cella $\pi/3 \le \varphi \le \pi/2$, $\pi/6 \le \theta \le \pi/3$ sulla sfera, dall'equatore fino alla latitudine $30^\circ$, con i vettori coordinati $\partial_\varphi$ e $\partial_\theta$ in un angolo. (b) La cella nella carta $(\varphi, \theta)$, disegnata con $\theta$ in orizzontale e $\varphi$ in verticale, un rettangolo; la sua area è l'integrale di $\sin\varphi$ su di essa, $\pi/12 \approx 0.2618$. (c) La cella nella carta stereografica dal polo nord, la parte della corona circolare $1 \le r \le \sqrt3$ tra gli angoli $\pi/6$ e $\pi/3$; l'integrale di $4/(1 + u^2 + v^2)^2$ su di essa è di nuovo $\pi/12$.
:::

Nella carta stereografica $(u, v) = \varphi_N(x, y, z)$ dell'@eq:smf-stereographic la stessa forma è
$$ \omega = -\frac{4}{(1 + u^2 + v^2)^2} \, du \wedge dv , $$ {#eq:dfm-area-stereo}
come dimostra l'@ex:dfm-stereo-pullback. Il segno è $-$: vista dall'esterno della sfera, la carta ruota in senso orario.

## Forme sul toro

Sul toro $T^2 = S^1 \times S^1$, due carte angolari dell'@ex:smf-torus differiscono per una traslazione di multipli di $2\pi$. Quindi i differenziali $d\theta$ e $d\varphi$ dei due angoli non dipendono dalla carta. Sono due $1$-forme su tutto $T^2$, benché $\theta$ e $\varphi$ non siano funzioni su $T^2$. Il loro prodotto esterno
$$ d\theta \wedge d\varphi $$
è una $2$-forma su $T^2$ che non è $0$ in nessun punto. Ogni $2$-forma su $T^2$ è $f \, d\theta \wedge d\varphi$ per una funzione liscia $f$ su $T^2$, poiché $\Lambda^2$ di uno spazio di dimensione $2$ ha dimensione $1$. Ogni $1$-forma è $a \, d\theta + b \, d\varphi$ con funzioni lisce $a$ e $b$. Il riquadro (c) della @fig:dfm-opening disegna $d\theta \wedge d\varphi$ sul quadrato con i lati opposti incollati: ogni cella piccola ha la stessa area e lo stesso verso di rotazione.

## Forme senza uno spazio ambiente

Una forma vive sugli spazi tangenti, quindi non ha bisogno di alcuno spazio attorno alla varietà. Due esempi del Capitolo 1 lo mostrano.

::: example ex:dfm-projective (Forme sul piano proiettivo)
Sia $\pi \colon S^2 \to \mathbb{R}P^2$ l'applicazione che manda $p$ nella retta $[p]$ (@def:smf-real-projective-space), e sia $a(p) = -p$ l'applicazione antipodale. Vicino a ogni punto $\pi$ è un diffeomorfismo, e $\pi \circ a = \pi$. Quindi una $k$-forma su $\mathbb{R}P^2$ è la stessa cosa di una $k$-forma $\eta$ su $S^2$ che coincide in $p$ e in $-p$. Qui il vettore $v$ in $p$ corrisponde a $da_p(v) = -v$ in $-p$, quindi la condizione si scrive $\eta_{-p}(-v_1, \dots, -v_k) = \eta_p(v_1, \dots, v_k)$.

La forma d'area non supera questa prova: $\omega_{-p}(-v, -w) = \det(-p, -v, -w) = -\omega_p(v, w)$. Quindi $\omega$ non viene da una forma su $\mathbb{R}P^2$. La forma $z \, \omega$ la supera, poiché anche il fattore $z$ cambia segno. La supera anche la $1$-forma $x \, dy - y \, dx$: in $-p$ su $-v$ dà $(-x)(-v^2) - (-y)(-v^1) = x v^2 - y v^1$. Quindi su $\mathbb{R}P^2$ c'è la $2$-forma $z \, \omega$, che è $0$ sull'immagine dell'equatore. Il Capitolo 9 mostra che ogni $2$-forma su $\mathbb{R}P^2$ ha uno zero, poiché $\mathbb{R}P^2$ non è orientabile.
:::

::: example ex:dfm-so3 (Forme sul gruppo delle rotazioni)
Gli elementi $R_{ij}$ di una matrice di rotazione sono funzioni lisce su $SO(3)$ (@thm:smf-so3), quindi i loro differenziali $dR_{ij}$ sono $1$-forme su $SO(3)$. Nell'identità, lo spazio tangente è lo spazio delle matrici antisimmetriche
$$ \hat{a} = \begin{pmatrix} 0 & -a_3 & a_2 \\ a_3 & 0 & -a_1 \\ -a_2 & a_1 & 0 \end{pmatrix} , \qquad a \in \mathbb{R}^3 , $$
e $dR_{ij}|_I(\hat{a}) = \hat{a}_{ij}$. Quindi $dR_{32}$, $dR_{13}$ e $dR_{21}$ assumono i valori $a_1$, $a_2$ e $a_3$ in $I$. Formano la base duale di $\hat{e}_1, \hat{e}_2, \hat{e}_3$, e la $3$-forma $dR_{32} \wedge dR_{13} \wedge dR_{21}$ ha valore $\det(a, b, c)$ su $(\hat{a}, \hat{b}, \hat{c})$ in $I$. Non è $0$ in $I$, quindi per continuità non è $0$ in un intorno di $I$. Il Capitolo 12 trasporta questa forma da $I$ a ogni punto mediante le traslazioni a sinistra, e ottiene una $3$-forma su $SO(3)$ che non è $0$ in nessun punto.
:::

## Le forme di N2 {#sec:dfm-forms-link-n2 link=N2}

N2 ha definito una [[differential-form|forma differenziale]] di grado $k$ su un insieme aperto $U \subseteq \mathbb{R}^n$ come un'espressione $\sum_I a_I \, dx_I$ (@def:k-form), con il prodotto esterno della @def:wedge-product. Un insieme aperto è una varietà con una carta, l'identità. In quella carta l'@eq:dfm-form-coordinates è l'espressione di N2, con $dx_i$ scritto $dx^i$. Quindi le forme di N2 sono le forme della @def:dfm-k-form sugli aperti di $\mathbb{R}^n$, e il [[wedge-product|prodotto esterno]] di N2 è il prodotto esterno di questa sezione. N2 leggeva i simboli $dx_I$ in modo formale; qui $dx^I|_p$ è un tensore alternato su $T_pU = \mathbb{R}^n$, il cui valore su vettori è un minore della loro matrice. La novità su una varietà è il cambio di carte dell'@eq:dfm-basis-change, che N2 incontrava come pullback per un cambio di variabili.

::: check chk:dfm-forms
1. Scrivi la $2$-forma $dx \wedge dy$ su $\mathbb{R}^2$ in coordinate polari $x = r \cos t$, $y = r \sin t$, con l'@eq:dfm-basis-change.
2. Nel punto $p = (0, 0, 1)$ di $S^2$, calcola $\omega_p(e_1, e_2)$ e $\omega_p(e_2, e_1)$.
3. La $1$-forma $z \, dz$ su $S^2$ viene da una forma su $\mathbb{R}P^2$?
:::
