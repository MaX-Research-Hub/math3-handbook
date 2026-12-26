---
title: Una carica puntiforme
source: content/N9-partial-differential-equations/04-green-poisson/01-pgn-opening.md
source_hash: "ba957fb0"
translator: agent
reviewed_by: ""
---

## La soluzione fondamentale

Una sorgente puntiforme nell'origine di $\mathbb{R}^n$ emette un'unità di calore per ogni unità di tempo. Lo stato è stazionario. Quanto è caldo alla distanza $r$? Il calore che attraversa la sfera di raggio $r$ in un'unità di tempo è $1$, per ogni $r$. Per simmetria il flusso è lo stesso in tutti i punti della sfera, la cui area è $n\omega_n r^{n-1}$. Quindi la temperatura $\varphi(r)$ soddisfa
$$ -\varphi'(r) = \frac{1}{n \omega_n r^{n-1}} . $$ {#eq:pgn-flux-density}
Integra, e ottieni $\varphi$ a meno di una costante. Per $n \ge 3$ scegli la costante in modo che $\varphi(r) \to 0$ al crescere di $r$. Per $n = 2$ questo non è possibile, e scegli $\varphi(1) = 0$.

::: definition def:pgn-phi (Soluzione fondamentale del laplaciano)
Per $x \in \mathbb{R}^n$, $x \ne 0$, poni
$$ \Phi(x) = -\frac{1}{2\pi} \log |x| \ \ (n = 2) , \qquad \Phi(x) = \frac{1}{n(n - 2)\omega_n} \, |x|^{2 - n} \ \ (n \ge 3) . $$ {#eq:pgn-phi}
:::

::: lean def:pgn-phi
:::

In $\mathbb{R}^3$ vale $\omega_3 = \frac{4\pi}{3}$ e $\Phi(x) = \frac{1}{4\pi|x|}$. Nel piano $\Phi$ è negativa per $|x| > 1$. La funzione è armonica per $x \ne 0$, per la @prop:plp-radial. Le sue derivate prime sono
$$ \nabla \Phi(x) = -\frac{x}{n \omega_n |x|^n} , \qquad |\nabla \Phi(x)| = \frac{1}{n \omega_n |x|^{n-1}} , $$ {#eq:pgn-gradient}
per ogni $n \ge 2$. La stessa funzione è il potenziale elettrico di una carica puntiforme $1$ in unità opportune, e $-\nabla\Phi$ è il campo della carica (@fig:pgn-opening). D'ora in poi usiamo il linguaggio dell'elettricità: una carica $q$ nel punto $a$ ha potenziale $q \, \Phi(x - a)$.

::: figure fig:pgn-opening {fig=n9-pgn-opening width=0.95}
(a) Il campo $-\nabla \Phi$ di una carica puntiforme e gli insiemi di livello di $\Phi$ in un piano passante per la carica, per $n = 3$. I valori di $\Phi$ sulle circonferenze seguono passi uguali, quindi le circonferenze si infittiscono vicino alla carica. (b) $\Phi(r)$ per $n = 2$ e $n = 3$. Per $n = 2$ il potenziale non resta sopra nessun numero per $r \to \infty$.
:::

::: example ex:pgn-flux (Il flusso attraverso ogni sfera)
Sulla sfera $\partial B(0, r)$ la normale esterna è $\nu = \frac{x}{r}$, quindi $\partial_\nu \Phi = \nabla\Phi \cdot \nu = -\frac{1}{n\omega_n r^{n-1}}$. Questa è costante sulla sfera, e
$$ \int_{\partial B(0, r)} \partial_\nu \Phi \, dS = -1 \qquad \text{per ogni } r > 0 . $$ {#eq:pgn-flux}
Se $\Phi$ avesse un prolungamento di classe $C^2$ a tutta la palla, il teorema della divergenza darebbe qui $0$. Tutto il flusso viene dal punto $0$.
:::

Per la @prop:cvar-power-integrable, $|x|^{-a}$ è integrabile intorno a $0$ se e solo se $a < n$. Quindi $\Phi$ e $\nabla\Phi$ sono [[locally-integrable-function|localmente integrabili]] su $\mathbb{R}^n$. Le derivate seconde hanno grandezza $|x|^{-n}$ e non lo sono. Perciò non possiamo mettere entrambe le derivate di $\Delta$ su $\Phi$.

## L'equazione di Poisson

Una carica distribuita con densità $f$ è una somma di cariche elementari $f(y) \, dy$ nei punti $y$. Il suo potenziale dovrebbe essere l'integrale dei potenziali.

::: definition def:pgn-newtonian (Potenziale newtoniano)
Sia $f$ continua su $\mathbb{R}^n$, con $f = 0$ all'esterno di una palla. Il **potenziale newtoniano** di $f$ è
$$ u(x) = \int_{\mathbb{R}^n} \Phi(x - y) f(y) \, dy = \int_{\mathbb{R}^n} \Phi(z) f(x - z) \, dz . $$ {#eq:pgn-newtonian}
:::

::: lean def:pgn-newtonian
:::

Gli integrali convergono, poiché $\Phi$ è localmente integrabile e $f$ è limitata e vale $0$ fuori da una palla. L'equazione $-\Delta u = f$ è l'**equazione di Poisson**.

::: theorem thm:pgn-newtonian (Il potenziale newtoniano risolve l'equazione di Poisson) {lean="none: Mathlib has no Newtonian potential and no derivative of a convolution with a singular kernel"}
Sia $f$ di classe $C^1$ su $\mathbb{R}^n$, con $f = 0$ all'esterno della palla $B(0, R)$. Allora il suo potenziale newtoniano $u$ è di classe $C^2$ su $\mathbb{R}^n$, e $-\Delta u = f$. Per ogni $i$ e $j$,
$$ \partial_i u(x) = \int \partial_i \Phi(z) \, f(x - z) \, dz , \qquad \partial_j \partial_i u(x) = \int \partial_i \Phi(z) \, \partial_j f(x - z) \, dz . $$ {#eq:pgn-derivatives}
:::

::: proof
L'idea è questa. Metti la prima derivata su $f$ e spostala su $\Phi$ con il teorema della divergenza, all'esterno di una palla piccola. Poi metti la seconda derivata su $f$. Così non si integra mai una derivata seconda di $\Phi$ vicino a $0$.

*Passo 1.* Fissa $\rho > 0$ e sia $|x| < \rho$. Se $f(x - z) \ne 0$ oppure $\nabla f(x - z) \ne 0$, allora $|x - z| \le R$, quindi $|z| < R' = R + \rho + 1$. Sia $M$ un maggiorante di $|f|$ e di $|\nabla f|$. Come funzione di $x_i$, la funzione integranda $\Phi(z) f(x - z)$ ha derivata $\Phi(z) \, \partial_i f(x - z)$, il cui valore assoluto è al più $M |\Phi(z)|$ per $|z| < R'$ e $0$ per gli altri $z$. Questa funzione maggiorante è integrabile e non dipende da $x$. Per il @thm:mct-parameter-derivative,
$$ \partial_i u(x) = \int \Phi(z) \, \partial_i f(x - z) \, dz . $$ {#eq:pgn-first-derivative}

*Passo 2.* Sia $0 < \varepsilon < 1$ e sia $A_\varepsilon$ il guscio $\varepsilon < |z| < R'$. Rispetto a $z$ vale $\partial_i f(x - z) = -\frac{\partial}{\partial z_i} f(x - z)$. Quindi su $A_\varepsilon$
$$ \Phi(z) \, \partial_i f(x - z) = \partial_i \Phi(z) \, f(x - z) - \frac{\partial}{\partial z_i} \big( \Phi(z) f(x - z) \big) . $$
Applica il teorema della divergenza dell'@eq:plp-divergence su $A_\varepsilon$ al campo $\Phi(z) f(x - z) e_i$. È nullo vicino alla sfera esterna. Sulla sfera interna la normale esterna di $A_\varepsilon$ è $-\frac{z}{\varepsilon}$. Quindi
$$ \int_{A_\varepsilon} \Phi(z) \, \partial_i f(x - z) \, dz = \int_{A_\varepsilon} \partial_i \Phi(z) \, f(x - z) \, dz + \int_{|z| = \varepsilon} \Phi(z) f(x - z) \, \frac{z_i}{\varepsilon} \, dS(z) . $$
In valore assoluto l'ultimo integrale è al più $M \cdot |\Phi(\varepsilon e_1)| \cdot n\omega_n \varepsilon^{n-1}$. Questo vale $M \varepsilon |\log \varepsilon|$ per $n = 2$ e $\frac{M \varepsilon}{n - 2}$ per $n \ge 3$, e tende a $0$ con $\varepsilon$. Gli altri due integrali tendono agli integrali su $\mathbb{R}^n$, per convergenza dominata, poiché $\Phi$ e $\partial_i \Phi$ sono integrabili per $|z| < R'$. Questa è la prima formula dell'@eq:pgn-derivatives.

*Passo 3.* In questa formula $x$ compare solo in $f$. Come nel passo 1, il valore assoluto della derivata dell'integrando rispetto a $x_j$ è al più $M |\nabla \Phi(z)|$ per $|z| < R'$ e $0$ per gli altri $z$. Questa funzione maggiorante è integrabile, e si ottiene la seconda formula. La funzione $\partial_j f$ è continua, e la stessa maggiorante permette di applicare la convergenza dominata per $x_k \to x$. Quindi le derivate seconde di $u$ sono continue. Lo sono anche le prime e $u$.

*Passo 4.* Poni $j = i$ nell'@eq:pgn-derivatives e somma:
$$ \Delta u(x) = \int \nabla\Phi(z) \cdot (\nabla f)(x - z) \, dz = \lim_{\varepsilon \to 0} \int_{A_\varepsilon} \nabla\Phi(z) \cdot (\nabla f)(x - z) \, dz . $$
Su $A_\varepsilon$ la funzione $\Phi$ è armonica. Quindi la divergenza del campo $f(x - z) \nabla \Phi(z)$ rispetto a $z$ è $-(\nabla f)(x - z) \cdot \nabla\Phi(z)$. Sulla sfera interna $\nabla\Phi(z) \cdot \big( {-\frac{z}{\varepsilon}} \big) = \frac{1}{n\omega_n \varepsilon^{n-1}}$, per l'@eq:pgn-gradient. Il teorema della divergenza dà
$$ \int_{A_\varepsilon} \nabla\Phi(z) \cdot (\nabla f)(x - z) \, dz = -\frac{1}{n \omega_n \varepsilon^{n-1}} \int_{|z| = \varepsilon} f(x - z) \, dS(z) = -M_f(x, \varepsilon) . $$ {#eq:pgn-small-sphere}
Poiché $f$ è continua, la media $M_f(x, \varepsilon)$ tende a $f(x)$. Quindi $\Delta u(x) = -f(x)$.
:::

Se $f$ è solo continua, $u$ è di classe $C^1$, ma le derivate seconde possono non esistere. [@gilbargtrudinger2001, Capitolo 4] contiene un esempio, e mostra inoltre che una condizione di Hölder su $f$ è sufficiente.

Due soluzioni differiscono per una funzione armonica, quindi ce ne sono molte. Per $n \ge 3$ il potenziale soddisfa $u(x) \to 0$ per $|x| \to \infty$, poiché $\Phi(x - y) \to 0$ uniformemente per $|y| \le R$. Una funzione armonica su $\mathbb{R}^n$ che tende a $0$ all'infinito è limitata, e il @cor:plp-liouville dice che è identicamente $0$. Perciò per $n \ge 3$ il potenziale newtoniano è l'unica soluzione che tende a $0$. Per $n = 2$ si comporta come $-\frac{1}{2\pi} \big( \int f \, dy \big) \log |x|$ per $|x|$ grande.

## Il significato di $-\Delta \Phi = \delta$

Sia $\varphi \in C_c^\infty(\mathbb{R}^n)$, cioè una funzione liscia nulla all'esterno di una palla. Poni $f(z) = \varphi(-z)$. Entrambe le derivate di $\Delta$ possono agire su $f$ nel modo del passo 1, quindi $\Delta u(0) = \int \Phi(z) \, \Delta\varphi(z) \, dz$. Per il @thm:pgn-newtonian questo vale $-f(0)$. Quindi
$$ \int_{\mathbb{R}^n} \Phi(z) \, \big( {-\Delta \varphi}(z) \big) \, dz = \varphi(0) \qquad \text{per ogni } \varphi \in C_c^\infty(\mathbb{R}^n) . $$ {#eq:pgn-delta}
Questo è il significato esatto della formula breve $-\Delta \Phi = \delta$. N7 definisce le derivate delle distribuzioni, e lì $E = -\Phi$ è una [[pde-fundamental-solution|soluzione fondamentale]] di $\Delta$.

## Una palla uniforme

::: example ex:pgn-uniform-ball (Il potenziale di una palla uniforme)
Sia $n = 3$, con $f = 1$ su $B(0, R)$ e $f = 0$ altrove. Somma i potenziali di gusci sottili. Per il teorema di Newton, cioè l'@eq:plp-newton, il guscio di raggio $s$ e spessore $ds$ ha massa $4\pi s^2 \, ds$ e potenziale $\frac{4\pi s^2 \, ds}{4\pi \max(s, |x|)}$. Per $r = |x| \le R$ e per $r \ge R$ si ottiene
$$ u = \int_0^r \frac{s^2}{r} \, ds + \int_r^R s \, ds = \frac{R^2}{2} - \frac{r^2}{6} , \qquad u = \int_0^R \frac{s^2}{r} \, ds = \frac{R^3}{3r} . $$ {#eq:pgn-uniform-ball}
All'esterno, la palla si comporta come una carica puntiforme con la sua massa totale $\frac{4\pi}{3} R^3$ collocata nel centro. Nel centro il potenziale è $\frac{R^2}{2}$, che è $\frac32$ volte il suo valore $\frac{R^2}{3}$ sulla superficie.

La densità salta sulla sfera $r = R$, quindi il @thm:pgn-newtonian non si applica lì. Le due formule coincidono per $r = R$, e così anche le loro derivate $-\frac{R}{3}$. Le derivate seconde sono $-\frac13$ all'interno e $\frac23$ all'esterno. Quindi $u$ è di classe $C^1$ ma non di classe $C^2$, e $-\Delta u = f$ vale lontano dalla sfera.
:::

::: check chk:pgn-opening
1. Calcola $\Phi(x)$ per $n = 4$, con $\omega_4 = \frac{\pi^2}{2}$.
2. Nel passo 2 della dimostrazione il termine di bordo tende a $0$, ma nel passo 4 tende a $-f(x)$. Quale ordine di grandezza dell'integrando sulla sfera piccola fa la differenza?
3. Una carica $2$ in $a$ e una carica $-1$ in $b$ si trovano in $B(0, 1)$. Quanto vale il flusso di $-\nabla u$ attraverso il bordo di $B(0, 1)$ per il loro potenziale $u$?
:::
