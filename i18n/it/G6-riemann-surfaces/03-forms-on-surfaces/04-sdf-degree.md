---
title: Il grado di un differenziale
source: content/G6-riemann-surfaces/03-forms-on-surfaces/04-sdf-degree.md
source_hash: "d64813b8"
translator: agent
reviewed_by: ""
---

Una funzione meromorfa non nulla su una superficie compatta ha tanti zeri quanti poli. Per un differenziale meromorfo non nullo su una superficie di genere $g$ la differenza è $2g - 2$. La dimostrazione che diamo qui richiede una funzione meromorfa non costante sulla superficie.

## Contare zeri e poli

Sia $X$ una superficie di Riemann compatta e $\omega \neq 0$ un differenziale meromorfo su di essa. Per la Sezione 3.3 ha un numero finito di zeri e poli. Il *grado* di $\omega$ è il numero dei suoi zeri meno il numero dei suoi poli, contati con i loro ordini:
$$ \deg \omega = \sum_{p \in X} \operatorname{ord}_p \omega . $$ {#eq:sdf-degree-def}

::: theorem thm:sdf-degree (Grado di un differenziale) {lean="none: the proof needs the genus and the Riemann-Hurwitz formula, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $g$ su cui esiste una funzione meromorfa non costante. Allora per ogni differenziale meromorfo non nullo $\omega$ su $X$,
$$ \deg \omega = 2g - 2 . $$ {#eq:sdf-degree}
:::

::: proof
*Tutti i gradi sono uguali.* Siano $\omega$ e $\eta$ differenziali meromorfi non nulli. Per la @prop:sdf-quotient, $\omega = \varphi \, \eta$ con $\varphi$ funzione meromorfa non nulla, e $\deg \omega = \deg \eta + \sum_p \operatorname{ord}_p \varphi$. L'ultima somma è $0$. Se $\varphi$ è costante ogni termine è $0$. Altrimenti $\varphi$ assume il valore $0$ e il valore $\infty$ un numero uguale di volte, per il @thm:brc-degree.

*Il grado di $df$.* Sia $f$ una funzione meromorfa non costante. È un'applicazione olomorfa $X \to \mathbb{P}^1$ (@prop:rsurf-meromorphic-maps). Sia $n$ il suo grado (@def:brc-degree) e $e_p$ la sua molteplicità in $p$ (@def:brc-multiplicity). In un polo $p$ di $f$ l'ordine del polo è $e_p$. Quindi per l'@eq:sdf-order-df, $\operatorname{ord}_p (df)$ vale $e_p - 1$ se $f(p) \neq \infty$, e $- e_p - 1 = (e_p - 1) - 2 e_p$ se $f(p) = \infty$. La somma degli $e_p$ sui poli è $n$, quindi $\deg (df) = \sum_p (e_p - 1) - 2n$. La formula di Riemann-Hurwitz (@thm:brc-riemann-hurwitz) per $f \colon X \to \mathbb{P}^1$ dice $2g - 2 = n \cdot (-2) + \sum_p (e_p - 1)$. Quindi $\deg (df) = 2g - 2$.
:::

Il Capitolo 4 dimostra che ogni superficie di Riemann compatta ammette una funzione meromorfa non costante. Dopo, l'ipotesi si può togliere. Tutti gli esempi finora hanno queste funzioni.

Per una superficie $X$ come nel teorema ci sono tre casi.

- Per $g = 0$ il grado è $-2$, quindi ogni differenziale non nullo ha un polo, e $\Omega(X) = 0$.
- Per $g = 1$ il grado è $0$, quindi un differenziale olomorfo non nullo non ha zeri. Il rapporto di due differenziali di questo tipo è una funzione olomorfa, quindi è costante, e $\dim \Omega(X) \leq 1$.
- Per $g \geq 2$ un differenziale olomorfo non nullo ha esattamente $2g - 2$ zeri, contati con i loro ordini.

## Esempi

| Superficie | Genere | Differenziale | Zeri | Poli | Grado |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{P}^1$ | $0$ | $dz$ | nessuno | $\infty$, doppio | $-2$ |
| $\mathbb{C}/\Lambda$ | $1$ | $dz$ | nessuno | nessuno | $0$ |
| $y^2 = x^5 - 1$ | $2$ | $dx/y$ | $\infty$, doppio | nessuno | $2$ |
| $y^2 = x^5 - 1$ | $2$ | $x \, dx/y$ | $(0, \pm i)$, semplici | nessuno | $2$ |
| Quartica di Klein | $3$ | $dx/f_y$ | $(0 : 1 : 0)$, triplo, e $(1 : 0 : 0)$, semplice | nessuno | $4$ |

::: example ex:sdf-klein-zeros (L'ultima riga)
Sia $f = x^3 y + y^3 + x$ e $P = 1$. Sulla parte affine $\omega_1$ non ha zeri, poiché $x$ oppure $y$ è una carta lì. I punti all'infinito sono $(1 : 0 : 0)$ e $(0 : 1 : 0)$. Per l'@eq:sdf-plane-infinity con $Q = t^{d - 3} = t$, l'ordine di $\omega_1$ in $(1 : 0 : 0)$ è l'ordine di $t = Z/X$ lì. La curva è $s + s^3 t + t^3 = 0$ nella carta $X = 1$, quindi $t$ è una carta in $(0, 0)$ e l'ordine è $1$. In $(0 : 1 : 0)$ si scambiano $x$ e $y$. Nella carta $Y = 1$ con $r = X/Y$ e $t = Z/Y$ la curva è $r^3 + t + t^3 r = 0$. Quindi $r$ è una carta, $t = - r^3 + \cdots$, e l'ordine è $3$. Il totale è $4 = 2 \cdot 3 - 2$.
:::

Lo stesso ragionamento trova gli zeri di $\omega_P$ su qualsiasi curva piana liscia. Se $P^* (X, Y, Z) = Z^{d - 3} P(X/Z, Y/Z)$ è la forma omogenea di grado $d - 3$ associata a $P$, allora $\omega_P$ si annulla esattamente nei punti di $C$ dove $P^* = 0$.

::: check chk:sdf-degree
1. Trova gli zeri e i poli di $d\wp$ su $\mathbb{C}/\Lambda$ e verifica l'@eq:sdf-degree.
2. Un differenziale olomorfo su una superficie compatta $X$ ha esattamente due zeri, di ordini $1$ e $5$, e $X$ ammette una funzione meromorfa non costante. Trova il genere di $X$.
3. Trova gli zeri di $x \, dx/f_y$ sulla quartica di Klein, con i loro ordini.
:::
