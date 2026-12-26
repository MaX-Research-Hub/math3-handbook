---
title: Le curve ellittiche e la legge di addizione
source: content/N5-complex-analysis/13-elliptic/05-ell-curves.md
source_hash: "7949fb31"
translator: agent
reviewed_by: ""
---

L'equazione differenziale @eq:ell-differential-equation dice che il punto $(\wp(z), \wp'(z))$ appartiene alla curva $y^2 = 4x^3 - g_2 x - g_3$. Questa sezione mostra che $z \mapsto (\wp(z), \wp'(z))$ identifica il toro $\mathbb{C}/\Lambda$ con questa curva.

## La curva di un reticolo

::: definition def:ell-elliptic-curve (Curva ellittica)
Siano $g_2, g_3 \in \mathbb{C}$ con $g_2^3 - 27 g_3^2 \ne 0$. La **curva ellittica** con questi invarianti è l'insieme
$$ E = \{ (x, y) \in \mathbb{C}^2 : y^2 = 4x^3 - g_2 x - g_3 \} \cup \{ O \} , $$
dove $O$ è un punto aggiuntivo, il *punto all'infinito*.
:::

::: lean def:ell-elliptic-curve
:::

La condizione su $g_2$ e $g_3$ afferma che il polinomio $4x^3 - g_2 x - g_3$ ha tre radici distinte. Allora la curva non ha punti singolari: le due derivate parziali di $y^2 - 4x^3 + g_2 x + g_3$ sono $2y$ e $-(12 x^2 - g_2)$, e si annullano contemporaneamente solo in una radice multipla del polinomio. L'@exr:ell-real-cubics esamina una curva che non soddisfa la condizione.

Per $g_2$ e $g_3$ reali possiamo disegnare i punti reali. La @fig:ell-cubic mostra due casi. Se il polinomio ha tre radici reali $e_1 > e_2 > e_3$, i punti reali formano un ovale su $[e_3, e_2]$ e un ramo non limitato su $[e_1, \infty)$. Se ha una sola radice reale, formano un unico pezzo.

::: figure fig:ell-cubic {fig=n5-ell-cubic width=1}
I punti reali di due curve ellittiche. A sinistra: $y^2 = 4x^3 - 4x$ ha le radici $-1, 0, 1$, e i suoi punti reali formano un ovale e un ramo. A destra: $y^2 = 4x^3 + 4x$ ha una sola radice reale, e i suoi punti reali formano un unico pezzo. In entrambi i casi la curva è simmetrica rispetto a $y \mapsto -y$.
:::

::: proposition prop:ell-torus-curve (Il toro è una curva) {lean="none: rests on thm:ell-zeros-poles"}
Sia $E$ la curva ellittica con gli invarianti $g_2, g_3$ di $\Lambda$. L'applicazione
$$ \Phi(z) = (\wp(z), \wp'(z)) \quad (z \notin \Lambda), \qquad \Phi(0) = O $$ {#eq:ell-phi}
è ben definita su $\mathbb{C}/\Lambda$ ed è una biiezione da $\mathbb{C}/\Lambda$ su $E$.
:::

::: proof
L'applicazione è ben definita perché $\wp$ e $\wp'$ sono ellittiche, e i suoi valori appartengono a $E$ per il @thm:ell-differential-equation. Il discriminante non è $0$ per la @prop:ell-distinct-roots.

Suriettività: sia $(x, y) \in E$. La funzione $\wp - x$ ha ordine $2$, quindi per il @thm:ell-zeros-poles ha uno zero $z$. Poiché $\wp$ è pari, anche $-z$ è uno zero. Inoltre $\wp'(z)^2 = 4x^3 - g_2 x - g_3 = y^2$, dunque $y = \wp'(z)$ oppure $y = -\wp'(z) = \wp'(-z)$. Perciò $(x, y) = \Phi(z)$ oppure $(x, y) = \Phi(-z)$.

Iniettività: solo i punti del reticolo vanno in $O$. Sia $\Phi(z) = \Phi(w)$ con $z, w \notin \Lambda$. Allora $z$ e $w$ sono zeri di $\wp - \wp(z)$. Questa funzione ha ordine $2$, e i suoi zeri sono $z$ e $-z$, quindi $w \equiv z$ oppure $w \equiv -z$. Nel secondo caso $\wp'(z) = \wp'(w) = \wp'(-z) = -\wp'(z)$, dunque $\wp'(z) = 0$, e per la @prop:ell-distinct-roots $z$ è un semiperiodo. Allora $-z \equiv z$, e comunque $w \equiv z$.
:::

Per un reticolo rettangolare con $\omega_1 > 0$ e $\omega_2 \in i\mathbb{R}$, la @fig:ell-wp-real mostra da dove vengono i punti reali. Sull'asse reale $\wp$ assume valori in $[e_1, \infty)$, e $\Phi$ manda la circonferenza $\mathbb{R}/\mathbb{Z}\omega_1$ sul ramo. Sulla retta $\frac{\omega_2}{2} + \mathbb{R}$, $\wp$ assume valori in $[e_3, e_2]$, e $\Phi$ manda questa seconda circonferenza sull'ovale. Quindi i due pezzi reali della curva sono due delle circonferenze della @fig:ell-torus.

## Il teorema di addizione

L'applicazione $\Phi$ trasporta l'addizione del toro sulla curva. Il teorema seguente dà le coordinate di $\Phi(z + w)$ in termini di quelle di $\Phi(z)$ e $\Phi(w)$.

::: theorem thm:ell-addition (Teorema di addizione) {lean="none: the addition theorem of the Weierstrass function is not in Mathlib; the proof is long"}
Per $z, w \in \mathbb{C}$ con $z, w, z + w \notin \Lambda$ e $\wp(z) \ne \wp(w)$,
$$ \wp(z + w) = -\wp(z) - \wp(w) + \frac14 \left( \frac{\wp'(z) - \wp'(w)}{\wp(z) - \wp(w)} \right)^2 . $$ {#eq:ell-addition}
:::

::: proof
Sia $m = \frac{\wp'(z) - \wp'(w)}{\wp(z) - \wp(w)}$ e $b = \wp'(z) - m \wp(z)$. La retta $y = m x + b$ passa per $\Phi(z)$ e $\Phi(w)$. La funzione
$$ f(u) = \wp'(u) - m \wp(u) - b $$
è ellittica di ordine $3$, con un polo triplo in ogni punto del reticolo e nessun altro polo. Si annulla in $z$ e $w$. Per il @thm:ell-zeros-poles ha un terzo zero $u$ in un parallelogramma fondamentale, contato con la molteplicità. Per il @thm:ell-abel la somma dei tre zeri è congruente alla somma dei tre poli, che è $0$. Quindi $u \equiv -(z + w)$, e il punto $\Phi(-(z + w))$ appartiene anch'esso alla retta.

Ora poni $x = \wp(u)$ per uno zero $u$ di $f$. Allora $(m x + b)^2 = \wp'(u)^2 = 4x^3 - g_2 x - g_3$, quindi $x$ è una radice di
$$ q(x) = 4x^3 - g_2 x - g_3 - (m x + b)^2 = 4x^3 - m^2 x^2 - (g_2 + 2mb) x - g_3 - b^2 . $$
Quindi $\wp(z)$, $\wp(w)$ e $\wp(z + w)$ sono radici di $q$. Supponiamo dapprima che questi tre numeri siano distinti. Allora sono tutte le radici di $q$, e la loro somma è $\frac{m^2}{4}$, che è l'@eq:ell-addition.

Per eliminare questa ipotesi, fissa $z$ e fai variare $w$. Entrambi i membri dell'@eq:ell-addition sono funzioni meromorfe di $w$ su $\mathbb{C}$. I tre numeri sono distinti a meno che $w \equiv \pm z$, $w \equiv -2z$, $2w \equiv -z$ oppure $w \equiv 0$, poiché $\wp(a) = \wp(c)$ solo per $a \equiv \pm c$. Questi valori di $w$ formano un insieme discreto. Quindi i due membri coincidono fuori da un insieme discreto, e per il teorema d'identità (@thm:cif-identity) coincidono ovunque siano entrambi definiti.
:::

Il limite $w \to z$ nell'@eq:ell-addition dà la *formula di duplicazione*. Il quoziente nella formula tende a $\wp''(z)/\wp'(z)$, quindi
$$ \wp(2z) = -2 \wp(z) + \frac14 \left( \frac{\wp''(z)}{\wp'(z)} \right)^2 , $$ {#eq:ell-duplication}
e con l'@eq:ell-wp-second questa è una funzione razionale di $\wp(z)$. L'@exr:ell-duplication la esplicita.

## La legge di gruppo sulla curva

La dimostrazione del @thm:ell-addition contiene una regola geometrica. Tre punti $\Phi(z_1)$, $\Phi(z_2)$, $\Phi(z_3)$ su una retta soddisfano $z_1 + z_2 + z_3 \equiv 0$. Il punto $\Phi(-z)$ è il riflesso di $\Phi(z)$ rispetto all'asse $x$, poiché $\wp$ è pari e $\wp'$ è dispari. Definiamo quindi una somma su $E$ mediante la *costruzione con la corda*: per sommare $P$ e $Q$, traccia la retta per i due punti, prendi il suo terzo punto $R$ sulla curva e rifletti $R$ per ottenere $P + Q$. La @fig:ell-addition mostra la costruzione.

::: figure fig:ell-addition {fig=n5-ell-addition width=0.6}
La costruzione con la corda su $y^2 = 4x^3 - 4x + 4$. La retta per $P$ e $Q$ incontra la curva in un terzo punto $R$. Il riflesso di $R$ rispetto all'asse $x$ è $P + Q$.
:::

Alcuni casi richiedono attenzione. Se $P = Q$, la retta è la tangente in $P$. Se $Q$ è il riflesso di $P$, la retta è verticale e il suo terzo punto è $O$, quindi $P + Q = O$. Il punto $O$ è l'elemento neutro, e l'opposto di $(x, y)$ è $(x, -y)$.

Per la @prop:ell-torus-curve e la dimostrazione del @thm:ell-addition, la costruzione con la corda soddisfa
$$ \Phi(z + w) = \Phi(z) + \Phi(w) . $$ {#eq:ell-group-law}
Quindi la costruzione con la corda rende $E$ un gruppo abeliano, e $\Phi$ è un isomorfismo di gruppi. La proprietà associativa è la parte più difficile di una dimostrazione algebrica diretta. Qui segue dalla proprietà associativa in $\mathbb{C}$. L'@exr:ell-group-law chiede la dimostrazione algebrica in un caso particolare.

Le formule della costruzione con la corda usano solo le operazioni del campo. Quindi per $g_2$ e $g_3$ in un campo $K$, i punti di $E$ con coordinate in $K$ formano un sottogruppo. I punti con $y = 0$ sono i tre punti $\Phi(\frac{\omega_1}{2})$, $\Phi(\frac{\omega_1 + \omega_2}{2})$, $\Phi(\frac{\omega_2}{2})$, e hanno ordine $2$ nel gruppo.

::: check chk:ell-curves
Sulla curva $y^2 = 4x^3 - 4x + 4$ della @fig:ell-addition: (a) verifica che $g_2^3 - 27 g_3^2 \ne 0$; (b) usa la costruzione con la corda per sommare $P = (0, 2)$ e $Q = (1, 2)$; (c) trova i punti $P \ne O$ con coordinate reali tali che $P + P = O$.
:::
