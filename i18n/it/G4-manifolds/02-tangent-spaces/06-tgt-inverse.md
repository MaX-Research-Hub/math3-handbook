---
title: Il teorema della funzione inversa sulle varietà
source: content/G4-manifolds/02-tangent-spaces/06-tgt-inverse.md
source_hash: "fa5e6b6c"
translator: agent
reviewed_by: ""
---

N2 ha dimostrato il teorema della funzione inversa per applicazioni tra aperti di $\mathbb{R}^n$. Poiché le varietà in carte assomigliano ad aperti di $\mathbb{R}^n$, il teorema si estende senza fatica. Questa sezione lo enuncia, lo usa sul piano proiettivo e mantiene due promesse del Capitolo 1.

## Il teorema

::: theorem thm:tgt-inverse-function (Teorema della funzione inversa per le varietà) {lean="none: Mathlib has the inverse function theorem only for maps of normed spaces"}
Sia $F \colon M \to N$ un'applicazione liscia tra varietà della stessa dimensione $n$, e sia $p \in M$. Se $dF_p \colon T_pM \to T_{F(p)}N$ è un isomorfismo, allora esistono aperti $U \ni p$ e $V \ni F(p)$ tali che $F|_U \colon U \to V$ è un diffeomorfismo.
:::

::: proof
Prendi carte $(U_0, \varphi)$ in $p$ e $(V_0, \psi)$ in $F(p)$ con $F(U_0) \subseteq V_0$, e poni $\hat{F} = \psi \circ F \circ \varphi^{-1}$. Per l'@eq:tgt-differential-coordinates, la matrice jacobiana $D\hat{F}(\varphi(p))$ è la matrice di $dF_p$, quindi è invertibile. Per il teorema della funzione inversa di N2 (@thm:inverse-function), esistono aperti $W \ni \varphi(p)$ e $W' \ni \psi(F(p))$ tali che $\hat{F} \colon W \to W'$ è una biiezione con inversa liscia. Poni $U = \varphi^{-1}(W)$ e $V = \psi^{-1}(W')$. Allora $F|_U = \psi^{-1} \circ \hat{F} \circ \varphi$ è una composizione di diffeomorfismi $U \to W \to W' \to V$.
:::

Un'applicazione liscia $F$ è un [[local-diffeomorphism|diffeomorfismo locale]] quando ogni punto di $M$ ha un intorno aperto $U$ tale che $F(U)$ è aperto e $F|_U \colon U \to F(U)$ è un diffeomorfismo. Questa è la nozione di N2, con le varietà al posto degli aperti. Per il @thm:tgt-inverse-function e la regola della catena, $F$ è un diffeomorfismo locale esattamente quando $dF_p$ è un isomorfismo in ogni punto $p$. Un diffeomorfismo locale è un'applicazione aperta, poiché manda ogni aperto piccolo su un aperto.

Un diffeomorfismo locale può non essere iniettivo. L'applicazione $\theta \mapsto (\cos\theta, \sin\theta)$ da $\mathbb{R}$ a $S^1$ è un diffeomorfismo locale, e avvolge la retta sulla circonferenza infinite volte. Un diffeomorfismo locale biiettivo è un diffeomorfismo, poiché la sua inversa è liscia intorno a ogni punto.

## Il rivestimento doppio del piano proiettivo

::: proposition prop:tgt-double-cover (La sfera riveste due volte il piano proiettivo) {lean="none: the statement uses the smooth structure of the projective plane, which this library has not defined yet"}
L'applicazione quoziente $\pi \colon S^2 \to \mathbb{R}P^2$ è un diffeomorfismo locale. Ogni punto $[\mathbf{x}]$ ha esattamente due controimmagini $\pm\mathbf{x}/\lVert \mathbf{x} \rVert$. Ogni dominio di carta affine $U_i = \{ x^i \ne 0 \}$ ha come controimmagine $\{ x^i > 0 \} \cup \{ x^i < 0 \}$, due emisferi aperti, e $\pi$ manda ogni emisfero in modo diffeomorfo su $U_i$.
:::

::: proof
Le due controimmagini vengono dalla @def:smf-real-projective-space. Prendi $i = 3$, quindi $U_3 = \{ z \ne 0 \}$ con la carta $\varphi_3[x : y : z] = (x/z, y/z)$. Sull'emisfero superiore aperto $H_+ = \{ z > 0 \}$, l'applicazione $\varphi_3 \circ \pi$ è $(x, y, z) \mapsto (x/z, y/z)$, che è liscia. La sua inversa è $\mathbf{a} \mapsto (\mathbf{a}, 1)/\sqrt{1 + \lVert \mathbf{a} \rVert^2}$, il punto di $H_+$ sulla retta per $(\mathbf{a}, 1)$. Questa inversa è liscia in $\mathbb{R}^3$, quindi è liscia a valori in $S^2$ in ogni carta stereografica. Quindi $\pi|_{H_+} \colon H_+ \to U_3$ è un diffeomorfismo. Lo stesso vale per $H_- = \{ z < 0 \}$, con inversa $\mathbf{a} \mapsto -(\mathbf{a}, 1)/\sqrt{1 + \lVert \mathbf{a} \rVert^2}$. Le altre carte affini funzionano allo stesso modo, e i sei emisferi aperti ricoprono $S^2$.
:::

Possiamo vederlo anche dal rappresentante locale @eq:tgt-quotient-local, $\hat{\pi}(\mathbf{u}) = 2\mathbf{u}/(s - 1)$ con $s = \lVert \mathbf{u} \rVert^2$. La sua matrice jacobiana è
$$ D\hat{\pi}(\mathbf{u}) = \frac{2}{s - 1} \, I - \frac{4}{(s - 1)^2} \, \mathbf{u}\mathbf{u}^{\mathsf T} . $$
Il vettore $\mathbf{u}$ è un autovettore con autovalore $2/(s - 1) - 4s/(s - 1)^2 = -2(s + 1)/(s - 1)^2$, e un vettore ortogonale a $\mathbf{u}$ ha autovalore $2/(s - 1)$. Quindi
$$ \det D\hat{\pi}(\mathbf{u}) = -\frac{4(s + 1)}{(s - 1)^3} , $$ {#eq:tgt-double-cover-det}
che non si annulla mai dove $s \ne 1$. In $\mathbf{u} = (2, 0)$ vale $-20/27$, e in $\mathbf{u} = (0.5, 0)$ vale $320/27$. Il pacchetto `examples/G4/tangent` calcola la matrice jacobiana con l'@alg:tgt-pushforward e trova $-0.740741$ e $11.851852$, gli stessi valori con sei cifre decimali.

Il segno del determinante cambia tra i due emisferi $s < 1$ e $s > 1$ della carta $\varphi_N$, che sono l'emisfero australe e quello boreale. L'applicazione antipodale manda uno sull'altro, e $\pi$ non riesce a distinguerli. Il Capitolo 9 ne ricava la dimostrazione che $\mathbb{R}P^2$ non è orientabile. La @fig:tgt-double-cover mostra due dischi piccoli attorno a $\mathbf{p}$ e $-\mathbf{p}$ che vengono mandati su un unico disco di $\mathbb{R}P^2$.

::: figure fig:tgt-double-cover {fig=g4-tgt-double-cover width=1.0}
Il rivestimento doppio $S^2 \to \mathbb{R}P^2$. (a) Due dischi piccoli su $S^2$ attorno ai punti antipodali $\mathbf{p}$ e $-\mathbf{p}$, ognuno con una direzione segnata. (b) La loro immagine comune nella carta affine $\varphi_3$ di $\mathbb{R}P^2$. Le due direzioni segnate arrivano ruotate in sensi opposti, poiché l'applicazione antipodale inverte l'orientamento della sfera.
:::

## Invarianza della dimensione e del bordo

Il Capitolo 1 ha usato due fatti che non ha dimostrato. Il primo è che la dimensione di una varietà liscia è ben definita. Il secondo è che nessun punto di una varietà con bordo è insieme un punto interno e un punto di bordo. Tutti e due seguono dall'algebra lineare del differenziale.

::: theorem thm:tgt-invariance (Invarianza della dimensione e del bordo) {lean="none: this library has not stated it yet"}
1. Se un aperto non vuoto di $\mathbb{R}^m$ è diffeomorfo a un aperto di $\mathbb{R}^n$, allora $m = n$. Quindi una varietà liscia non vuota ha una sola dimensione.
2. Sia $M$ una varietà liscia con bordo. Nessun punto di $M$ è insieme un punto interno e un punto di bordo. Quindi $M$ è l'unione disgiunta di $\operatorname{Int} M$ e $\partial M$.
:::

::: proof
1. Sia $F \colon U \to V$ un diffeomorfismo e $\mathbf{a} \in U$. Per il @thm:tgt-chain-rule, $dF_{\mathbf{a}} \colon T_{\mathbf{a}}U \to T_{F(\mathbf{a})}V$ è un isomorfismo. Per il @thm:tgt-basis i due spazi hanno dimensioni $m$ e $n$, quindi $m = n$. Se una varietà avesse carte in un punto con valori in $\mathbb{R}^m$ e $\mathbb{R}^n$, la loro applicazione di transizione sarebbe un diffeomorfismo tra aperti non vuoti di $\mathbb{R}^m$ e $\mathbb{R}^n$.

2. Supponi che $p$ abbia una carta $(U, \varphi)$ con $\varphi(p)$ nell'aperto $\{ x^n > 0 \}$, e una carta $(V, \psi)$ con $\psi(p) \in \partial\mathbb{H}^n$. Restringi $U$ in modo che $U \subseteq V$ e $\varphi(U) \subseteq \{ x^n > 0 \}$. Allora $\varphi(U)$ è aperto in $\mathbb{R}^n$. L'applicazione $\tau = \psi \circ \varphi^{-1} \colon \varphi(U) \to \mathbb{H}^n$ è liscia, con valori in $\mathbb{H}^n$. La sua inversa $\sigma = \varphi \circ \psi^{-1}$ è liscia su $\psi(U)$ nel senso del Capitolo 1: intorno a $\psi(p)$ si estende a un'applicazione liscia $\tilde{\sigma}$ su un aperto di $\mathbb{R}^n$. Da $\tilde{\sigma} \circ \tau = \mathrm{id}$ intorno a $\varphi(p)$ e dalla regola della catena, $D\tilde{\sigma}(\psi(p)) \, D\tau(\varphi(p)) = I_n$. Quindi la matrice quadrata $D\tau(\varphi(p))$ è invertibile. Per il @thm:inverse-function, $\tau$ manda un intorno di $\varphi(p)$ su un aperto di $\mathbb{R}^n$ che contiene $\psi(p)$. Ogni aperto di $\mathbb{R}^n$ che contiene un punto con $x^n = 0$ contiene punti con $x^n < 0$. Ma $\tau$ ha valori in $\mathbb{H}^n$: una contraddizione.
:::

Per le varietà topologiche tutte e due le affermazioni valgono comunque, ma il differenziale non è disponibile. G5 le dimostra con l'omologia. Le dimostrazioni lisce qui sopra mostrano l'uso tipico del differenziale: una domanda sulle applicazioni diventa una domanda sulle applicazioni lineari, e l'algebra lineare dà la risposta.

::: check chk:tgt-inverse
1. In quali punti $F(x, y) = (e^x \cos y, e^x \sin y)$ è un diffeomorfismo locale di $\mathbb{R}^2$? È un diffeomorfismo sulla sua immagine?
2. Dimostra che l'applicazione $S^1 \to S^1$, $z \mapsto z^2$ in notazione complessa, è un diffeomorfismo locale, e conta le controimmagini di ogni punto.
3. La parte 1 del @thm:tgt-invariance riguarda i diffeomorfismi. Perché la sua dimostrazione non funziona per gli omeomorfismi tra aperti di $\mathbb{R}^m$ e $\mathbb{R}^n$?
:::
