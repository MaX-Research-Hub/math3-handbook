---
title: La formula di Freudenthal
source: content/A9-lie-algebras/12-weyl-character-formula/05-wchf-freudenthal.md
source_hash: "33b7a65c"
translator: agent
reviewed_by: ""
---

L'elemento di Casimir agisce su $L(\lambda)$ come un numero. Calcoliamo la sua traccia su uno spazio di peso in due modi. Otteniamo una regola che determina ogni molteplicità a partire da quelle dei pesi superiori.

## Il valore dell'elemento di Casimir

Sia $c$ l'elemento di Casimir della forma di Killing $\kappa$ di $\mathfrak{g}$. Scegliamo la base adatta alle radici. Per la @prop:rtsp-orthogonality, $\kappa$ accoppia $L_\alpha$ con $L_{-\alpha}$, e $H$ è ortogonale a tutti gli spazi delle radici. Per $\alpha \in \Phi^+$ scegliamo $x_\alpha \in L_\alpha$ e $y_\alpha \in L_{-\alpha}$ con $\kappa(x_\alpha, y_\alpha) = 1$. Allora $[x_\alpha, y_\alpha] = t_\alpha$ per il @lem:rtsp-root-facts, dove $t_\alpha \in H$ soddisfa $\mu(t_\alpha) = (\mu, \alpha)$ per ogni $\mu \in H^*$. Scegliamo basi duali $h_1, \dots, h_\ell$ e $h'_1, \dots, h'_\ell$ di $H$. Allora
$$ c = \sum_{i=1}^{\ell} h_ih'_i + \sum_{\alpha \in \Phi^+} (x_\alpha y_\alpha + y_\alpha x_\alpha) . $$ {#eq:wchf-casimir}

La prima somma agisce su un vettore di peso $\mu$ come $\sum_i \mu(h_i)\mu(h'_i)$. Questo numero è $(\mu, \mu)$. Infatti da $\mu(h) = \kappa(t_\mu, h)$ si ha $t_\mu = \sum_i \kappa(t_\mu, h'_i)h_i$, quindi $\kappa(t_\mu, t_\mu) = \sum_i \kappa(t_\mu, h'_i)\kappa(h_i, t_\mu)$.

::: proposition prop:wchf-casimir-value (Valore su un modulo di peso massimo) {lean="none: Mathlib has no Casimir element of a semisimple Lie algebra"}
Sia $\lambda \in H^*$. L'elemento di Casimir $c$ della forma di Killing agisce su ogni modulo di peso massimo di peso massimo $\lambda$ come il numero
$$ \chi_\lambda(c) = (\lambda, \lambda + 2\rho) = (\lambda + \rho, \lambda + \rho) - (\rho, \rho) . $$
:::

::: proof
Per la @prop:wchf-center-scalar basta considerare un vettore di peso massimo $v$. Abbiamo $x_\alpha v = 0$, quindi
$$ (x_\alpha y_\alpha + y_\alpha x_\alpha)v = [x_\alpha, y_\alpha]v = \lambda(t_\alpha)v = (\lambda, \alpha)v . $$
La somma su $\alpha \in \Phi^+$ è $(\lambda, 2\rho)v$. Aggiungendo la parte che viene da $H$ si ottiene $(\lambda, \lambda) + (\lambda, 2\rho)$. La seconda espressione del numero segue dalla bilinearità.
:::

Per un altro multiplo $t\kappa$ della forma di Killing, sia l'elemento di Casimir sia la forma su $H^*$ vengono moltiplicati per $t^{-1}$. Così la formula resta valida quando entrambi appartengono alla stessa forma.

::: example ex:wchf-casimir-two-forms (Due forme)
Per $\mathfrak{sl}_2$ la forma $\operatorname{tr}(xy)$ dà $(\alpha, \alpha) = 2$. Con $\lambda = \lambda(h)\rho$ e $\rho = \tfrac12\alpha$ il valore è $\tfrac12\lambda(h)(\lambda(h) + 2)$, come nell'@eq:wchf-sl2-scalar. La forma di Killing dà un quarto di questo.

Per $\mathfrak{sl}_3$ la forma $\operatorname{tr}(xy)$ dà $(\alpha, \alpha) = 2$ per tutte le radici. Allora $(a\omega_1 + b\omega_2, a\omega_1 + b\omega_2) = \tfrac23(a^2 + ab + b^2)$, e il valore su $L(a, b)$ è
$$ \tfrac23(a^2 + ab + b^2) + 2(a + b) . $$ {#eq:wchf-casimir-sl3}
Su $L(1, 0)$, $L(1, 1)$ e $L(2, 0)$ questo dà $\tfrac83$, $6$ e $\tfrac{20}{3}$. Sono i numeri dell'@ex:ssla-casimir-sl3 e dell'@ex:ssla-casimir-tensor. L'elemento di Casimir della forma di Killing ha un sesto di questi valori.
:::

## La norma diminuisce

::: lemma lem:wchf-norm (Il peso massimo è il più lontano dal punto $-\rho$) {lean="none: needs the theorem of the highest weight and the Weyl group action on weights; Mathlib has neither"}
Sia $\lambda \in \Lambda^+$ e sia $\mu \neq \lambda$ un peso di $L(\lambda)$. Allora $\lvert\mu + \rho\rvert < \lvert\lambda + \rho\rvert$.
:::

::: proof
Sia $\mu'$ il peso dominante nell'orbita di $\mu$. È un peso di $L(\lambda)$, quindi l'@eq:hwm-norm dà $(\mu, \mu) = (\mu', \mu') \leq (\lambda, \lambda)$. Inoltre $\lambda - \mu = \sum k_i\alpha_i$ con interi $k_i \geq 0$ non tutti nulli. Per la @prop:wchf-rho, $(\rho, \alpha_i) = \tfrac12(\alpha_i, \alpha_i) > 0$. Quindi $(\lambda, \rho) - (\mu, \rho) > 0$. Ora $\lvert\mu + \rho\rvert^2 = (\mu, \mu) + 2(\mu, \rho) + (\rho, \rho)$, e la tesi segue.
:::

## La formula

::: theorem thm:wchf-freudenthal (Formula di Freudenthal) {lean="none: needs the Casimir element and the theorem of the highest weight, which Mathlib does not have"}
Siano $\lambda \in \Lambda^+$ e $\mu \in \Lambda$, e poniamo $m(\mu) = \dim L(\lambda)_\mu$. Allora
$$ \bigl(\lvert\lambda + \rho\rvert^2 - \lvert\mu + \rho\rvert^2\bigr)\, m(\mu) = 2\sum_{\alpha \in \Phi^+}\sum_{k \geq 1} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$ {#eq:wchf-freudenthal}
:::

Questa è la **formula di Freudenthal**. La somma è finita, perché $L(\lambda)$ ha solo un numero finito di pesi. Se $\mu$ è un peso e $\mu \neq \lambda$, allora il fattore del primo membro è positivo per il @lem:wchf-norm. Quindi la formula determina $m(\mu)$ a partire dalle molteplicità dei pesi $\mu + k\alpha$, che sono tutti superiori a $\mu$. La formula non cambia quando la forma viene moltiplicata per un numero positivo.

::: proof
L'idea è calcolare la traccia di $c$ su $V_\mu$, dove $V = L(\lambda)$. Per ogni radice positiva, la traccia di $x_\alpha y_\alpha$ su $V_\mu$ è una somma lungo la retta $\mu, \mu + \alpha, \mu + 2\alpha, \dots$

*Una radice.* Sia $\alpha \in \Phi^+$. L'operatore $y_\alpha$ manda $V_\nu$ in $V_{\nu - \alpha}$, e $x_\alpha$ riporta indietro. Sia $g_\alpha(\nu)$ la traccia di $x_\alpha y_\alpha$ su $V_\nu$, con $g_\alpha(\nu) = 0$ se $V_\nu = 0$. Per applicazioni lineari $A : X \to Y$ e $B : Y \to X$ tra spazi di dimensione finita, $\operatorname{tr}(BA) = \operatorname{tr}(AB)$. Con $X = V_\nu$, $Y = V_{\nu + \alpha}$, $A = x_\alpha$ e $B = y_\alpha$ si vede che la traccia di $y_\alpha x_\alpha$ su $V_\nu$ è $g_\alpha(\nu + \alpha)$. La differenza $x_\alpha y_\alpha - y_\alpha x_\alpha = t_\alpha$ agisce su $V_\nu$ come il numero $(\nu, \alpha)$. Quindi
$$ g_\alpha(\nu) - g_\alpha(\nu + \alpha) = (\nu, \alpha)\, m(\nu) . $$ {#eq:wchf-trace-step}
Sommiamo queste equazioni per $\nu = \mu, \mu + \alpha, \mu + 2\alpha, \dots$. Da un certo punto in poi tutti i termini sono $0$, quindi
$$ g_\alpha(\mu) = \sum_{k \geq 0} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$ {#eq:wchf-trace-sum}

*Tutte le radici.* Per la @prop:wchf-casimir-value la traccia di $c$ su $V_\mu$ è $(\lambda, \lambda + 2\rho)\,m(\mu)$. Per l'@eq:wchf-casimir questa traccia è anche
$$ (\mu, \mu)\, m(\mu) + \sum_{\alpha \in \Phi^+} \bigl(g_\alpha(\mu) + g_\alpha(\mu + \alpha)\bigr) . $$
Per l'@eq:wchf-trace-step e l'@eq:wchf-trace-sum la parentesi è $(\mu, \alpha)m(\mu) + 2\sum_{k \geq 1} (\mu + k\alpha, \alpha)m(\mu + k\alpha)$. La somma dei numeri $(\mu, \alpha)$ è $(\mu, 2\rho)$. Quindi
$$ \bigl((\lambda, \lambda + 2\rho) - (\mu, \mu + 2\rho)\bigr)m(\mu) = 2\sum_{\alpha \in \Phi^+}\sum_{k \geq 1} (\mu + k\alpha, \alpha)\, m(\mu + k\alpha) . $$
Il fattore a sinistra è $\lvert\lambda + \rho\rvert^2 - \lvert\mu + \rho\rvert^2$.
:::

La dimostrazione non suppone che $\mu$ sia un peso né che $\mu \neq 0$. Per $\mu = 0$ la somma a destra è $2\sum_\alpha\sum_{k \geq 1} k(\alpha, \alpha)m(k\alpha)$.

::: example ex:wchf-freudenthal-22 (Il modulo $L(2, 2)$ di $\mathfrak{sl}_3$)
Poniamo $(\alpha, \alpha) = 2$. Allora $\lvert(a, b)\rvert^2 = \tfrac23(a^2 + ab + b^2)$, e $(\nu, \alpha_1)$, $(\nu, \alpha_2)$ sono le coordinate di $\nu$. Poniamo $\theta = \alpha_1 + \alpha_2 = (1, 1)$. Qui $\lambda + \rho = (3, 3)$ ha norma $18$, e $m(2, 2) = 1$. Basta trattare i pesi dominanti, poiché $W$ conserva le molteplicità.

- $\mu = (3, 0) = \lambda - \alpha_2$. Il fattore è $18 - 14 = 4$. L'unico peso superiore sulle tre rette è $\mu + \alpha_2 = (2, 2)$, con $((2, 2), \alpha_2) = 2$. Quindi $4m = 2 \cdot 2$ e $m(3, 0) = 1$. Per simmetria $m(0, 3) = 1$.
- $\mu = (1, 1)$. Il fattore è $18 - 8 = 10$. I pesi superiori sono $\mu + \alpha_1 = (3, 0)$, $\mu + \alpha_2 = (0, 3)$ e $\mu + \theta = (2, 2)$. Quindi $10m = 2(3 + 3 + 4) = 20$ e $m(1, 1) = 2$.
- $\mu = 0$. Il fattore è $18 - 2 = 16$. Per ciascuna delle tre radici positive, $\alpha$ sta nell'orbita di $(1, 1)$ e $2\alpha$ nell'orbita di $(2, 2)$. Quindi $16m = 2 \cdot 3 \cdot (2 \cdot 2 + 4 \cdot 1) = 48$ e $m(0) = 3$.

La @fig:wchf-freudenthal-steps mostra i passaggi. Lo stesso metodo dà la @fig:wchf-64.
:::

::: figure fig:wchf-freudenthal-steps {fig=a9-wchf-freudenthal-steps width=0.98}
Le molteplicità di $L(2, 2)$ nell'ordine del calcolo. Il primo pannello ha l'orbita di $(2, 2)$. Il secondo aggiunge le orbite di $(3, 0)$ e $(0, 3)$, il terzo aggiunge l'orbita di $(1, 1)$, e l'ultimo aggiunge $0$. I nuovi pesi sono contrassegnati da un anello spesso. Le rette mostrano i pesi che entrano nella somma per un nuovo peso dominante.
:::

::: figure fig:wchf-64 {fig=a9-wchf-64 width=0.72}
I $37$ pesi del modulo $L(3, 3)$ di $\mathfrak{sl}_3$ con le loro molteplicità $1, 2, 3, 4$. I quattro gusci hanno $18$, $12$, $6$ e $1$ pesi. Quindi la dimensione è $18 \cdot 1 + 12 \cdot 2 + 6 \cdot 3 + 1 \cdot 4 = 64$.
:::

## L'algoritmo

::: algorithm alg:wchf-freudenthal (Molteplicità dall'alto verso il basso)
Ingressi: gli interi $\langle\alpha_i, \alpha_j\rangle$ e un peso dominante $\lambda$. Uscita: $m(\mu)$ per tutti i $\mu$ dominanti $\leq \lambda$.

1. Elenca i pesi dominanti $\mu \leq \lambda$ con l'@alg:hwm-dominant, in modo che la somma dei coefficienti di $\lambda - \mu$ non decresca. Poni $m(\lambda) = 1$.
2. Per ogni $\mu \neq \lambda$ dell'elenco, in ordine, e ogni $\alpha \in \Phi^+$, scorri $\nu = \mu + \alpha, \mu + 2\alpha, \dots$ finché $\nu$ è un peso. Trova $m(\nu)$ come $m(\nu')$ per il peso dominante $\nu'$ nell'orbita di $\nu$. Aggiungi $2(\nu, \alpha)m(\nu)$ a una somma.
3. Dividi la somma per $(\lambda + \mu + 2\rho, \lambda - \mu)$ per ottenere $m(\mu)$.
:::

Il divisore è il fattore dell'@eq:wchf-freudenthal. Possiamo fermarci al primo $\nu$ che non è un peso. Infatti la somma degli spazi $V_{\mu + k\alpha}$ è un modulo della copia di $\mathfrak{sl}_2$ associata ad $\alpha$, e i suoi pesi sono $\langle\mu, \alpha\rangle + 2k$. Per la @prop:sltw-symmetric le molteplicità crescono fino al centro e poi decrescono, quindi la successione dei pesi è senza buchi. Il peso dominante $\nu'$ viene prima di $\mu$ nell'elenco: per la @prop:hwm-weight-set tutti i pesi nella sua orbita sono $\leq \nu'$, quindi $\mu < \nu \leq \nu'$.

```go file=examples/A9/characters/characters.go region=freudenthal
m := map[string]int{fmt.Sprint(lambda): 1}
for _, x := range dominant[1:] { // from the top down
    sum := 0
    for k, alpha := range s.positive {
        nu := plus(x.mu, s.asWeight[k])
        for m[fmt.Sprint(top(c, nu))] > 0 { // nu is a weight
            sum += 2 * s.form(nu, alpha) * m[fmt.Sprint(top(c, nu))]
            nu = plus(nu, s.asWeight[k])
        }
    }
    factor := 0 // (lambda + mu + 2 rho, lambda - mu)
    for j, g := range x.gamma {
        factor += (lambda[j] + x.mu[j] + 2) * g * s.lengths[j]
    }
    m[fmt.Sprint(x.mu)] = sum / factor
}
return m
```

Per $E_8$, i pesi dominanti di $L(\omega_1)$ sono $\omega_1$, $\omega_8$ e $0$. Le orbite hanno $2160$, $240$ e $1$ elementi, e il programma trova le molteplicità $1$, $7$ e $35$. Quindi $\dim L(\omega_1) = 2160 + 7 \cdot 240 + 35 = 3875$.

::: check chk:wchf-freudenthal
1. La forma di Killing ha valore di Casimir $1$ sul modulo aggiunto di un'algebra semplice. Quale equazione per la radice massima $\theta$ ne consegue?
2. Usa l'@eq:wchf-freudenthal per $\mathfrak{sl}_2$ per dimostrare che tutti i pesi di $V(m)$ hanno molteplicità $1$.
3. Nel passaggio 2 dell'@alg:wchf-freudenthal, quali $\nu$ compaiono per $\mathfrak{sl}_3$, $\lambda = (1, 1)$ e $\mu = 0$?
:::
