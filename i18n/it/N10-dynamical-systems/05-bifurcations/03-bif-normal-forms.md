---
title: Forme normali
source: content/N10-dynamical-systems/05-bifurcations/03-bif-normal-forms.md
source_hash: "daf7291d"
translator: agent
reviewed_by: ""
---

Il test del @thm:bif-saddle-node usa solo $f_{xx}$ e $f_\mu$ in un punto. Gli altri coefficienti di Taylor non cambiano il quadro: due punti fissi si incontrano e scompaiono. Questa sezione lo dice in modo preciso. Due famiglie con lo stesso quadro si chiamano equivalenti, e una famiglia semplice che rappresenta tutte le famiglie con una data biforcazione è la sua forma normale. Lo strumento principale è il metodo di Poincaré: un cambiamento polinomiale di variabili elimina ogni termine dello sviluppo di Taylor che non è risonante.

## Famiglie equivalenti

::: definition def:bif-normal-form (Famiglie equivalenti, forma normale)
Siano $f(x, \mu)$ e $g(y, \nu)$ due famiglie di applicazioni su $\mathbb{R}^n$, vicino a $(0, 0)$. Sono **localmente topologicamente equivalenti** se esistono un omeomorfismo $\nu = \varphi(\mu)$ di intorni di $0$ in $\mathbb{R}$ con $\varphi(0) = 0$, e omeomorfismi $h_\mu$ di intorni di $0$ in $\mathbb{R}^n$, continui in $\mu$, tali che
$$ h_\mu \circ f_\mu = g_{\varphi(\mu)} \circ h_\mu $$
ovunque i due membri siano definiti. Per le famiglie di flussi chiediamo che $h_\mu$ mandi le orbite di $f_\mu$ sulle orbite di $g_{\varphi(\mu)}$ e conservi il verso del tempo. Una **forma normale di una biforcazione** è una famiglia polinomiale alla quale ogni famiglia che soddisfa le condizioni della biforcazione è localmente topologicamente equivalente.
:::

Per i flussi la definizione permette un cambio di velocità, come nell'equivalenza topologica dei flussi (@sec:sst-peixoto). Questo è necessario: vicino a una piega il tempo per attraversare il collo di bottiglia dipende dalla famiglia, ma le orbite no.

::: example ex:bif-straighten-fold (Raddrizzare una piega)
La famiglia $x' = \mu - x^2 + x^3$ ha i suoi equilibri sulla curva $\mu = x^2 - x^3$. Per $x < 1$ poni $y = x\sqrt{1 - x}$, quindi $y^2 = x^2 - x^3$. Allora $x' = \mu - y^2$, e
$$ y' = \frac{dy}{dx} \, x' = k(y) \, (\mu - y^2) , \qquad \frac{dy}{dx} = \frac{2 - 3x}{2\sqrt{1 - x}} , $$
dove $k(y) > 0$ per $x < \frac23$. Il fattore $k$ cambia la velocità ma non le orbite né il loro verso. Perciò per $x < \frac23$ la famiglia è localmente topologicamente equivalente a $y' = \mu - y^2$, con $\varphi(\mu) = \mu$ e $h_\mu(x) = x\sqrt{1 - x}$ per ogni $\mu$. La curva degli equilibri diventa la parabola $\mu = y^2$ (@fig:bif-normal-form).
:::

::: figure fig:bif-normal-form {fig=n10-bif-normal-form panels=2 width=1.0}
(a) Gli equilibri di $x' = \mu - x^2 + x^3$ sulla curva $\mu = x^2 - x^3$, attrattivi (tratto spesso) e repulsivi (tratteggiati), con le rette orizzontali nei valori di $x$ in cui $y = x\sqrt{1 - x}$ assume i valori $-0.6, -0.4, \ldots, 0.2$. (b) Lo stesso quadro nella variabile $y$: la curva diventa la parabola $\mu = y^2$ della forma normale, e le rette sono equispaziate.
:::

La tabella elenca le forme normali delle biforcazioni di questo capitolo. Per ciascuna, ogni famiglia che supera il test della biforcazione è localmente topologicamente equivalente a una delle due, a seconda del segno [@kuznetsov2004, Capitoli 3 e 4]. In questo capitolo dimostriamo le parti che riguardano i punti fissi e le orbite periodiche; per l'esistenza degli omeomorfismi $h_\mu$ rimandiamo a Kuznetsov.

| biforcazione | forma normale | test |
|:--|:--|:--|
| piega di un flusso | $x' = \nu \pm x^2$ | @prop:foe-saddle-node |
| piega di un'applicazione | $x \mapsto x + \nu \pm x^2$ | @thm:bif-saddle-node |
| transcritica | $x' = \nu x \pm x^2$ | @prop:bif-transcritical |
| forcone | $x' = \nu x \pm x^3$ | @exr:bif-pitchfork-theorem |
| Hopf | $r' = \nu r \pm r^3$, $\theta' = 1$ | @thm:bif-hopf |
| flip | $x \mapsto -(1 + \nu)x \pm x^3$ | @thm:bif-flip |
| Neimark-Sacker | $r \mapsto (1 + \nu) r \pm r^3$, $\theta \mapsto \theta + \theta_0$ (a questo ordine) | @thm:bif-neimark-sacker |

## Eliminazione dei termini

Sia $f$ un'applicazione di classe $C^{k+1}$ vicino al suo punto fisso $0$ in $\mathbb{R}^n$, con $A = Df(0)$, e sviluppa
$$ f(x) = Ax + f_2(x) + f_3(x) + \cdots + f_k(x) + O(\lVert x \rVert^{k+1}) , $$
dove $f_m$ è un'applicazione polinomiale omogenea di grado $m$. Prova il cambio di variabili $x = h(y) = y + h_m(y)$, con $h_m$ omogenea di grado $m \ge 2$. È invertibile vicino a $0$, con $h^{-1}(z) = z - h_m(z) + O(\lVert z \rVert^{2m - 1})$. Nella nuova variabile l'applicazione è $g = h^{-1} \circ f \circ h$. Calcolala fino al grado $m$. Prima di tutto $f(h(y)) = Ay + A h_m(y) + f_2(y) + \cdots + f_m(y) + O(\lVert y \rVert^{m+1})$. Un termine $f_j(y + h_m(y))$ con $j \ge 2$ differisce da $f_j(y)$ solo nei gradi $j - 1 + m \ge m + 1$. Poi l'applicazione $h^{-1}$ sottrae $h_m(Ay) + O(\lVert y \rVert^{m+1})$. Quindi
$$ g(y) = Ay + f_2(y) + \cdots + f_{m-1}(y) + \big( f_m(y) + A h_m(y) - h_m(Ay) \big) + O(\lVert y \rVert^{m+1}) . $$ {#eq:bif-homological}
I termini di grado minore di $m$ restano uguali, e il termine di grado $m$ cambia di $L_A h_m = A h_m - h_m \circ A$. L'equazione $L_A h_m = -f_m$ è l'**equazione omologica**. Se ha soluzione, il termine di grado $m$ scompare.

Quando $A$ è diagonale, $L_A$ è facile da calcolare sui monomi. Siano $\lambda_1, \ldots, \lambda_n$ gli autovalori, $e_i$ i vettori della base e $y^\alpha = y_1^{\alpha_1} \cdots y_n^{\alpha_n}$ con $|\alpha| = \alpha_1 + \cdots + \alpha_n$. Per $h_m(y) = y^\alpha e_i$,
$$ L_A (y^\alpha e_i) = \lambda_i y^\alpha e_i - (\lambda_1 y_1)^{\alpha_1} \cdots (\lambda_n y_n)^{\alpha_n} e_i = (\lambda_i - \lambda^\alpha) \, y^\alpha e_i , $$
con $\lambda^\alpha = \lambda_1^{\alpha_1} \cdots \lambda_n^{\alpha_n}$. Quindi $L_A$ è diagonale nella base dei monomi, e può eliminare il monomio $y^\alpha e_i$ a meno che $\lambda_i = \lambda^\alpha$. Questa è proprio una risonanza nel senso della @def:hgr-resonance.

::: theorem thm:bif-normal-form (Forma normale di Poincaré)
Sia $f$ un'applicazione di classe $C^{k+1}$ vicino al suo punto fisso $0$ in $\mathbb{R}^n$, e sia $A = Df(0)$ diagonale, eventualmente su $\mathbb{C}$. Esiste un cambiamento polinomiale di variabili $x = y + h_2(y) + \cdots + h_k(y)$ dopo il quale
$$ g(y) = Ay + g_2(y) + \cdots + g_k(y) + O(\lVert y \rVert^{k+1}) , $$
dove ogni $g_m$ è una somma di monomi risonanti: monomi $y^\alpha e_i$ con $|\alpha| = m$ e $\lambda_i = \lambda^\alpha$. Per un campo vettoriale $x' = f(x)$ vale lo stesso con la condizione di risonanza $\lambda_i = \alpha_1 \lambda_1 + \cdots + \alpha_n \lambda_n$.
:::

::: proof
Prendi in ordine $m = 2, 3, \ldots, k$. Al passo $m$ scrivi il termine attuale di grado $m$ come somma di monomi $c_{\alpha, i} y^\alpha e_i$. Per ogni monomio non risonante poni in $h_m$ il termine $y^\alpha e_i$ moltiplicato per $-c_{\alpha, i}/(\lambda_i - \lambda^\alpha)$, e applica il cambiamento $y + h_m(y)$. Per l'@eq:bif-homological i monomi non risonanti di grado $m$ scompaiono, quelli risonanti restano, e i termini di grado inferiore non cambiano. I termini di grado più alto cambiano, ma se ne occupano i passi successivi. Per un campo vettoriale, il cambiamento $x = y + h_m(y)$ trasforma $x' = Ax + \cdots$ in
$$ y' = \big( I + Dh_m(y) \big)^{-1} f(y + h_m(y)) = Ay + \cdots + \big( f_m(y) + A h_m(y) - Dh_m(y) \, Ay \big) + O(\lVert y \rVert^{m+1}) , $$
e $Dh_m(y) Ay = \langle \alpha, \lambda \rangle y^\alpha e_i$ per $h_m = y^\alpha e_i$. Il resto è uguale.
:::

Quando $A$ ha una coppia di autovalori complessi, diagonalizza su $\mathbb{C}$ e lavora con $z$ e $\bar z$ come due variabili. Il cambiamento si può scegliere in modo che mandi punti coniugati in punti coniugati, quindi viene da un cambio di variabili reale. Per una famiglia $f(x, \mu)$ gli stessi passi funzionano con coefficienti dipendenti da $\mu$, purché i monomi eliminati restino lontani dalla risonanza: $\lambda_i(\mu) - \lambda(\mu)^\alpha$ resta allora lontano da $0$ per $\mu$ piccolo.

## Tre esempi

*Un moltiplicatore $1$ in una dimensione.* Qui $\lambda = 1$ e $\lambda^m = 1$ per ogni $m$, quindi ogni monomio è risonante e non si può eliminare niente. Infatti il cambiamento $x = y + cy^2$ lascia uguale $x \mapsto x + ax^2 + bx^3$ fino al grado $3$ (@exr:bif-normal-form-cubic). Resta da cambiare la scala di $x$ e il parametro, e questo porta una piega a $x \mapsto x + \nu \pm x^2$.

*Un moltiplicatore $-1$.* Qui $\lambda^m = (-1)^m$, che coincide con $\lambda = -1$ solo per $m$ dispari. Quindi il termine quadratico si può eliminare e quello cubico no. Per $f(x) = -x + ax^2 + bx^3 + O(x^4)$ l'equazione omologica di grado $2$ è $(\lambda - \lambda^2)c = -2c = -a$, quindi $c = a/2$. Il cambiamento $x = y + \frac a2 y^2$ dà
$$ g(y) = -y + (a^2 + b) \, y^3 + O(y^4) . $$ {#eq:bif-flip-normal}
Il coefficiente $a^2 + b$ ritorna nel teorema del flip.

*Una coppia $\pm i\omega$ di un campo vettoriale nel piano.* Nella variabile complessa $z = x + iy$ la parte lineare è $z' = i\omega z$, e la seconda variabile $\bar z$ ha autovalore $-i\omega$. Il monomio $z^p \bar z^q$ nell'equazione per $z$ è risonante quando $i\omega = p \, i\omega - q \, i\omega$, cioè $p = q + 1$. Quindi i monomi risonanti sono $z|z|^2, z|z|^4, \ldots$, e tutti i monomi di grado pari si possono eliminare. Per una famiglia i cui autovalori sono $\lambda(\mu) = \alpha(\mu) \pm i\omega(\mu)$ con $\alpha(0) = 0$, questo dà
$$ z' = \lambda(\mu) z + c_1(\mu) \, z|z|^2 + O(|z|^5) . $$ {#eq:bif-hopf-normal}
Scrivi $z = re^{i\theta}$. Allora $r' + ir\theta' = e^{-i\theta} z'$, e le parti reale e immaginaria danno
$$ r' = \alpha(\mu) r + a(\mu) r^3 + O(r^5) , \qquad \theta' = \omega(\mu) + b(\mu) r^2 + O(r^4) , $$ {#eq:bif-hopf-polar}
con $a = \operatorname{Re} c_1$ e $b = \operatorname{Im} c_1$. Questa è la forma polare del @thm:lzn-hopf, e $a(0)$ decide la biforcazione di Hopf.

::: check chk:bif-normal-forms
1. Un'applicazione del piano ha parte lineare diagonale con autovalori $\frac12$ e $\frac14$. Quali monomi di grado $2$ e $3$ sono risonanti?
2. Trova il cambiamento $x = y + cy^2$ che elimina il termine quadratico di $x \mapsto -x + x^2$, e il coefficiente cubico della nuova applicazione.
3. Per un campo vettoriale nel piano con autovalori $\pm i\omega$, il monomio $z^2 \bar z$ è risonante nell'equazione per $z$? E $z^3$?
:::
