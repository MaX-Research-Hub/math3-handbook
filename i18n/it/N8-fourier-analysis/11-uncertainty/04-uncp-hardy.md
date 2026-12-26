---
title: Il principio di indeterminazione di Hardy
source: content/N8-fourier-analysis/11-uncertainty/04-uncp-hardy.md
source_hash: "5bf1d66d"
translator: agent
reviewed_by: ""
---

Una gaussiana $e^{-\pi a x^2}$ ha una trasformata che decade come $e^{-\pi \xi^2 / a}$. Una funzione e la sua trasformata non possono entrambe decadere più in fretta di questa coppia, e solo le gaussiane raggiungono il limite.

::: theorem thm:uncp-hardy (Teorema di Hardy) {lean="none: Mathlib has no Hardy uncertainty theorem"}
Siano $a, b, K > 0$ e sia $f : \mathbb{R} \to \mathbb{C}$ una funzione misurabile tale che
$$ |f(x)| \le K e^{-\pi a x^2} \ \text{ per quasi ogni }  x , \qquad |\hat f(\xi)| \le K e^{-\pi b \xi^2} \ \text{ per ogni }  \xi . $$ {#eq:uncp-hardy-bounds}

1. Se $ab = 1$, allora $f(x) = c \, e^{-\pi a x^2}$ quasi ovunque, per una costante $c$.
2. Se $ab > 1$, allora $f = 0$ quasi ovunque.
3. Se $ab < 1$, allora le funzioni che soddisfano l'@eq:uncp-hardy-bounds per qualche $K$ formano uno spazio vettoriale di dimensione infinita.
:::

Questo è il **principio di indeterminazione di Hardy**. La prima disuguaglianza rende $f$ integrabile, quindi $\hat f$ è definita in ogni punto. La @fig:uncp-hardy mostra i tre casi per $a = 1$.

::: figure fig:uncp-hardy {fig=n8-uncp-hardy width=1.0}
La maggiorante $e^{-\pi x^2}$ per $f$ (linea continua) e la gaussiana $e^{-\pi x^2 / b}$, la cui trasformata è $\sqrt b \, e^{-\pi b \xi^2}$ (linea tratteggiata), per $b = \frac12, 1, 2$. Una gaussiana $e^{-\pi a' x^2}$ soddisfa entrambe le disuguaglianze esattamente quando $1 \le a' \le \frac1b$. Per $b = \frac12$ queste sono le gaussiane comprese tra le due curve, per $b = 1$ ce n'è una, e per $b = 2$ non ce n'è nessuna.
:::

## Un principio di massimo per i settori

La dimostrazione estende $\hat f$ al piano complesso e usa maggiorazioni sugli assi. Il principio del modulo massimo richiede una regione limitata. Su un settore illimitato può non valere: $e^{-iz^2}$ ha modulo $1$ sui due lati del primo quadrante e modulo $e^{r^2}$ in $z = r e^{i\pi/4}$. Il risultato successivo dice che il principio vale per funzioni di crescita più lenta.

::: proposition prop:uncp-phragmen-lindelof (Principio di Phragmén-Lindelöf per un settore) {lean="none: Mathlib has the Phragmén-Lindelöf principle for strips and quadrants but not for a sector of any angle"}
Sia $0 < \theta \le \pi$ e $S = \{ r e^{i\varphi} : r > 0, \ 0 < \varphi < \theta \}$. Sia $G$ continua su $\overline S$ e olomorfa su $S$, con $|G| \le M$ sulle due semirette del bordo. Supponi che
$$ |G(z)| \le K e^{B |z|^\rho} \qquad (z \in S) $$ {#eq:uncp-sector-growth}
con costanti $K, B \ge 0$ e $0 \le \rho < \frac{\pi}{\theta}$. Allora $|G| \le M$ su $\overline S$.
:::

::: proof
Moltiplichiamo $G$ per una funzione che decade nel settore e che è vicina a $1$. Prendi $\sigma$ con $\rho < \sigma < \frac\pi\theta$ e per $\varepsilon > 0$ poni
$$ G_\varepsilon(z) = G(z) \exp\!\big( {-\varepsilon} \, (e^{-i\theta/2} z)^\sigma \big) , \qquad (r e^{i\psi})^\sigma = r^\sigma e^{i\sigma\psi} \ \text{ per }  |\psi| \le \tfrac\theta2 . $$
Il fattore ha modulo $\exp(-\varepsilon r^\sigma \cos \sigma\psi)$, e $\cos \sigma\psi \ge \cos \frac{\sigma\theta}{2} > 0$. Quindi $|G_\varepsilon| \le M$ sulle semirette. Sull'arco $|z| = R$,
$$ |G_\varepsilon(z)| \le K \exp\!\big( B R^\rho - \varepsilon R^\sigma \cos \tfrac{\sigma\theta}{2} \big) \to 0 \qquad (R \to \infty) . $$
Per $R$ abbastanza grande questa quantità è al più $M$ (se $M = 0$, sostituisci $M$ con un numero positivo). Per il @cor:cif-maximum-boundary, $|G_\varepsilon| \le M$ sulla parte di $\overline S$ con $|z| \le R$. Quindi $|G_\varepsilon| \le M$ su $\overline S$, e passando al limite per $\varepsilon \to 0$ ottieni $|G| \le M$.
:::

Per il quadrante $\theta = \frac\pi2$, e la condizione è $\rho < 2$. L'esempio $e^{-iz^2}$ ha $\rho = 2$, quindi la condizione non si può indebolire.

## La dimostrazione del teorema di Hardy

::: proof
Estendiamo $\hat f$ a una funzione intera $F$ e mostriamo che $e^{\pi z^2} F(z)$ è limitata.

Parte 1. Sostituisci $f(x)$ con $f(x / \sqrt a)$, la cui trasformata è $\sqrt a \hat f(\sqrt a \xi)$. Questo riduce l'enunciato al caso $a = b = 1$, con una nuova costante $K$. Poiché $e^{c|x|} f$ è integrabile per ogni $c$, la funzione $F(z) = \int f(x) e^{-2\pi i x z} \, dx$ è intera (Sezione 11.1), e
$$ |F(\xi + i\eta)| \le K \int_{\mathbb{R}} e^{-\pi x^2 + 2\pi x \eta} \, dx = K e^{\pi \eta^2} . $$ {#eq:uncp-hardy-entire}
Poni $G(z) = e^{\pi z^2} F(z)$. Poiché $|e^{\pi z^2}| = e^{\pi(\xi^2 - \eta^2)}$,
$$ |G(\xi + i\eta)| \le K e^{\pi \xi^2} , \qquad |G(\xi)| \le K \quad (\xi, \eta \in \mathbb{R}) . $$ {#eq:uncp-hardy-quotient}
Quindi $|G| \le K$ su entrambi gli assi. In un quadrante $G$ può crescere come $e^{\pi |z|^2}$, ed è proprio questo l'esponente $\rho = 2$ che la @prop:uncp-phragmen-lindelof esclude. Serve un passaggio in più.

Sia $\delta > 0$ e poni $G_\delta(z) = e^{i \delta z^2} G(z)$ nel primo quadrante. In $z = r e^{i\varphi}$ il nuovo fattore ha modulo $e^{-\delta r^2 \sin 2\varphi} \le 1$, quindi
$$ |G_\delta(r e^{i\varphi})| \le K \exp\!\big( r^2 \cos\varphi \, ( \pi \cos\varphi - 2\delta \sin\varphi ) \big) . $$
Scegli $\theta \in (0, \frac\pi2)$ con $\tan \theta \ge \frac{\pi}{2\delta}$. Per $\theta \le \varphi \le \frac\pi2$ l'esponente è al più $0$, quindi lì $|G_\delta| \le K$. Nel settore $0 < \varphi < \theta$ vale $|G_\delta| \le K$ su entrambe le semirette, e $|G_\delta(z)| \le K e^{\pi |z|^2}$. Ora $2 < \frac\pi\theta$, quindi la @prop:uncp-phragmen-lindelof si applica e dà $|G_\delta| \le K$. Quindi $|G_\delta| \le K$ su tutto il quadrante, e passando al limite per $\delta \to 0$ ottieni $|G| \le K$.

Le funzioni $G(-z)$, $\overline{G(\bar z)}$ e $\overline{G(-\bar z)}$ sono intere e soddisfano anch'esse l'@eq:uncp-hardy-quotient. Quindi $|G| \le K$ in tutti e quattro i quadranti. Per il teorema di Liouville (@thm:cif-liouville), $G$ è una costante $c$, e $\hat f(\xi) = c \, e^{-\pi \xi^2}$. Questa è la trasformata di $c \, e^{-\pi x^2}$, quindi $f(x) = c \, e^{-\pi x^2}$ quasi ovunque (@cor:ftr-injective). Se annulli il cambiamento di scala ottieni $c \, e^{-\pi a x^2}$ per la funzione originale.

Parte 2. Sia $a' = \frac1b < a$. Allora $|f(x)| \le K e^{-\pi a' x^2}$ e $a' b = 1$, quindi la parte 1 dà $f(x) = c \, e^{-\pi a' x^2}$ quasi ovunque. Per la disuguaglianza con $a$, $|c| \le K e^{-\pi (a - a') x^2}$ per quasi ogni $x$, quindi $c = 0$.

Parte 3. Scegli $a'$ con $a < a' < \frac1b$. Per ogni $n$, la trasformata di $x^n e^{-\pi a' x^2}$ è un polinomio moltiplicato per $e^{-\pi \xi^2 / a'}$ (@prop:ftr-derivative). Quindi la funzione e la sua trasformata soddisfano l'@eq:uncp-hardy-bounds per qualche $K$.
:::

Per l'@eq:uncp-hardy-entire, $F$ ha ordine al più $2$ (@def:ent-order), l'ordine di $e^{-\pi z^2}$ (@prop:ent-order-examples). Quindi questa crescita non basta a decidere il caso $ab = 1$. Lo fanno le maggiorazioni su entrambi gli assi.

::: check chk:uncp-hardy
1. Esiste una funzione $f \ne 0$ con $|f(x)| \le e^{-4x^2}$ e $|\hat f(\xi)| \le e^{-4\xi^2}$?
2. Per quali $\rho$ la @prop:uncp-phragmen-lindelof si applica nel semipiano superiore?
3. Quale passaggio della dimostrazione della parte 1 non funziona se si conosce la maggiorazione per $\hat f$ solo per $\xi \ge 0$?
:::
