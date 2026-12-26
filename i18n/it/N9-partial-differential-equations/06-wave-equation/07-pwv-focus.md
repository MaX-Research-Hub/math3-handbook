---
title: Fuoco e decadimento
source: content/N9-partial-differential-equations/06-wave-equation/07-pwv-focus.md
source_hash: "4bcc0e58"
translator: agent
reviewed_by: ""
---

## Dati radiali

Sia $n = 3$, $c = 1$, e siano $g$ e $h$ funzioni che dipendono solo da $|x|$. Scrivi $g(x) = \gamma(|x|)$ e $h(x) = \eta(|x|)$ con funzioni pari $\gamma$ ed $\eta$ su $\mathbb{R}$. Vale $\gamma(s) = g(se_1)$ ed $\eta(s) = h(se_1)$, quindi sono regolari quanto $g$ e $h$. Se $R$ è una rotazione, $u(Rx, t)$ è una soluzione con gli stessi dati. Quindi anche $u$ è radiale, e per $r = |x|$ la media di $u(\cdot, t)$ su $\partial B(0, r)$ è $u(x, t)$. Il @cor:pwv-string e la formula di d'Alembert danno per $r = |x| > 0$
$$ u(x, t) = \frac{(r + t) \gamma(r + t) + (r - t) \gamma(r - t)}{2r} + \frac{1}{2r} \int_{r - t}^{r + t} s \, \eta(s) \, ds . $$ {#eq:pwv-radial}

Lontano dall'origine questa è una somma di due onde con il fattore $\frac1r$. L'onda che corre verso il centro cresce come $\frac1r$.

::: proposition prop:pwv-focus (Perdita di una derivata in un fuoco) {lean="none: needs Kirchhoff's formula with radial data, which Mathlib does not have"}
Considera $u_{tt} = \Delta u$ in $\mathbb{R}^3$ con dati radiali.

1. Se $g(x) = \gamma(|x|)$ è di classe $C^3$ e $h(x) = \eta(|x|)$ è di classe $C^2$, allora $u(0, t) = \gamma(t) + t \gamma'(t) + t \eta(t)$ per $t \ge 0$.
2. Per ogni $\varepsilon > 0$ esiste una funzione radiale $g \in C^\infty(\mathbb{R}^3)$ con $g = 0$ per $|x| \ge 2$ e $\sup |g| \le \varepsilon$, la cui soluzione con $h = 0$ soddisfa $u(0, 1) = \frac1\varepsilon$.
3. Sia $g(x) = (1 - |x|^2)^{5/2}$ per $|x| \le 1$, $g(x) = 0$ per $|x| > 1$, e $h = 0$. Allora $g$ è di classe $C^2$ su $\mathbb{R}^3$, ma nessuna funzione di classe $C^2$ su $\mathbb{R}^3 \times [0, 1]$ risolve l'equazione con questi dati.
:::

::: proof
*Parte 1.* Le medie su $\partial B(0, t)$ sono $M_g(0, t) = \gamma(t)$ e $M_h(0, t) = \eta(t)$. Sostituisci nell'@eq:pwv-kirchhoff.

*Parte 2.* Sia $\chi \ge 0$ una funzione pari di classe $C^\infty$ su $\mathbb{R}$ con $\chi \le 1$, $\chi(1) = 1$ e $\chi(s) = 0$ tranne che per $\frac12 < |s| < \frac32$. Sia $\gamma(s) = \varepsilon \chi(s) \sin \frac{s - 1}{\varepsilon^2}$ per $s \ge 0$. Allora $g(x) = \gamma(|x|)$ è regolare, poiché è $0$ vicino all'origine. Vale $\gamma(1) = 0$ e $\gamma'(1) = \varepsilon \cdot \frac{1}{\varepsilon^2} = \frac1\varepsilon$. Per la parte 1, $u(0, 1) = \frac1\varepsilon$.

*Parte 3.* La funzione $\max(0, s)^{5/2}$ è di classe $C^2$ su $\mathbb{R}$, e $g$ è la sua composizione con $1 - |x|^2$. Quindi $g \in C^2$. Supponi che $u$ sia una soluzione di classe $C^2$ su $\mathbb{R}^3 \times [0, 1]$. Per il @cor:pwv-string la funzione $v = rM_u(0, r, t)$ è di classe $C^2$ con $v(r, 0) = r\gamma(r)$ e $v_t(r, 0) = 0$. Quindi la formula di d'Alembert vale per $v$, e per $t < 1$
$$ u(0, t) = v_r(0, t) = \frac{d}{dt} \big( t \gamma(t) \big) = \frac{d}{dt} \Big( t (1 - t^2)^{5/2} \Big) = (1 - t^2)^{3/2} (1 - 6t^2) . $$
Per $t \to 1$ la derivata seconda del secondo membro si comporta come $-15 (1 - t^2)^{-1/2}$ e non è limitata. Questo contraddice $u \in C^2(\mathbb{R}^3 \times [0, 1])$.
:::

Per la parte 2 nessuna stima $\sup_x |u(x, t)| \le C(t) \sup |g|$ può valere in $\mathbb{R}^3$. Il termine $t \sup|\nabla g|$ nell'@eq:pwv-kirchhoff-bound è necessario. Su una retta $\sup |g|$ bastava, per l'@eq:pwv-stability. La parte 3 mostra che la classe $C^3$ nel @thm:pwv-kirchhoff non si può sostituire con $C^2$. Lontano dal centro, l'@eq:pwv-radial non contiene derivate dei dati: la perdita avviene dove l'onda si incontra con sé stessa.

::: example ex:pwv-focus (Un guscio che corre verso il proprio centro)
Sia $h = 0$, e sia $\gamma(s) = \big( 1 - (s - 3)^2 \big)^4$ per $2 \le s \le 4$ e $\gamma = 0$ per gli altri $s \ge 0$. I dati sono un guscio di raggio $3$ con valore massimo $1$. Sono di classe $C^3$, poiché $\gamma$ e le sue tre derivate sono $0$ in $s = 2$ e $s = 4$. Il guscio si spezza in due metà, una che corre verso l'esterno e una che corre verso l'interno.

Per $t = 1.5$ il guscio interno ha raggio $1.5$, e il suo valore massimo è circa $\frac12 \cdot \frac{3}{1.5} = 1$. Al centro la soluzione è $u(0, t) = \gamma(t) + t\gamma'(t)$. È $0$ fino a $t = 2$, poi cresce fino a $5.62$ per $t = 2.667$, scende a $-5.96$ per $t = 3.414$, ed è $0$ da $t = 4$ in poi. I valori sono grandi per la presenza della derivata $\gamma'$.

Per $t > 4$ l'onda corre verso l'esterno. Per $r < t$ il secondo termine nell'@eq:pwv-radial è $-\frac{(t - r)\gamma(t - r)}{2r}$, poiché $\gamma$ è pari. Quindi il guscio interno esce dal fuoco con segno opposto. Per $t = 5$ ha valore $-\frac{3}{2 \cdot 2} = -0.75$ in $r = 2$, e il guscio esterno ha $\frac{3}{2 \cdot 8} = 0.1875$ in $r = 8$ (@fig:pwv-focus).
:::

::: figure fig:pwv-focus {fig=n9-pwv-focus width=0.95}
L'onda radiale dell'@ex:pwv-focus in funzione della distanza $r$ dal centro, (a) prima del fuoco per $t = 1.5$, (b) vicino al fuoco per $t = 2.667$, (c) dopo il fuoco per $t = 5$. La curva tratteggiata in (a) è il dato iniziale $\gamma$.
:::

## Decadimento

Dopo il fuoco l'onda si distribuisce su sfere sempre più grandi. La sua energia è l'integrale di $\frac12 (u_t^2 + |\nabla u|^2)$, e il Capitolo 8 mostra che non cambia. L'energia sta in un guscio di spessore fisso e di area vicina a $4\pi t^2$. Ci aspettiamo quindi che $u$ decada come $\frac1t$. La formula di Kirchhoff lo dimostra, con una costante.

::: proposition prop:pwv-decay (Decadimento in tre dimensioni) {lean="none: needs Kirchhoff's formula and surface integrals on spheres, which Mathlib does not have"}
Siano $g \in C^3(\mathbb{R}^3)$ e $h \in C^2(\mathbb{R}^3)$ nulli fuori dalla palla $B(0, a)$. Sia $|g| \le A$, $|\nabla g| \le A_1$ e $|h| \le B$ su $\mathbb{R}^3$. Allora per ogni $x \in \mathbb{R}^3$ e $t > 0$
$$ |u(x, t)| \le \frac at \big( A + aA_1 + aB \big) . $$ {#eq:pwv-decay}
La potenza di $t$ è la migliore possibile: se $g = 0$ e $h(x) = \eta(|x|) \ge 0$ non è identicamente $0$, allora $u(x, t) = \frac{1}{2t} \int_0^a s \, \eta(s) \, ds > 0$ per $|x| = t \ge \frac a2$.
:::

L'idea è che la parte di una sfera di raggio qualsiasi contenuta nella palla $B(0, a)$ ha area al più $4\pi a^2$. Nell'@eq:pwv-kirchhoff-surface questa area è divisa per $4\pi t^2$, e un fattore $t$ ritorna con $\nabla g$ e $h$. La dimostrazione è l'oggetto dell'@exr:pwv-decay.

La stima riguarda il valore massimo su tutto $x$. In un punto $x$ fissato la soluzione è $0$ dopo il tempo $|x| + a$, per il principio di Huygens.

::: check chk:pwv-focus
1. Sia $g = 0$ e $h(x) = |x|^2$. Trova $u(x, t)$ dall'@eq:pwv-radial.
2. Nell'@ex:pwv-focus, perché $u(0, t) = 0$ per $t \ge 4$?
3. Usa la @prop:pwv-decay per dati con $a = 1$, $A = 0$ e $B = 1$. Confronta la stima per $t = 5$ con il valore nell'@ex:pwv-sound.
:::
