---
title: Soluzioni massimali
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/03-exu-maximal.md
source_hash: "d3173ab5"
translator: agent
reviewed_by: ""
---

Il teorema locale fornisce una soluzione su un intervallo che dipende da un rettangolo. Un rettangolo più grande, oppure un rettangolo attorno a un punto successivo della soluzione, fornisce un intervallo più lungo. Questa sezione mette tutti questi pezzi insieme in un'unica soluzione sull'intervallo più grande possibile. In tutto quello che segue, $\mathbf{f} \colon U \to \mathbb{R}^n$ è continua e localmente lipschitziana in $\mathbf{x}$.

## Incollaggio

::: lemma lem:exu-gluing (Le soluzioni si incollano)
Siano $\mathbf{x}$ e $\mathbf{y}$ soluzioni dell'@eq:exu-system sugli intervalli $J_1$ e $J_2$, e sia $\mathbf{x}(\tau) = \mathbf{y}(\tau)$ per un $\tau \in J_1 \cap J_2$. Allora l'applicazione $\mathbf{z}$ su $J_1 \cup J_2$ con $\mathbf{z} = \mathbf{x}$ su $J_1$ e $\mathbf{z} = \mathbf{y}$ su $J_2$ è ben definita, ed è una soluzione.
:::

::: proof
Per il @lem:exu-uniqueness, $\mathbf{x} = \mathbf{y}$ su $J_1 \cap J_2$, quindi $\mathbf{z}$ è ben definita. I due intervalli si intersecano, quindi $J_1 \cup J_2$ è un intervallo. Sia $\mathbf{x}_0 = \mathbf{z}(\tau)$ e sia $t \in J_1 \cup J_2$. Se $t \in J_1$, allora l'intervallo tra $\tau$ e $t$ sta in $J_1$, dove $\mathbf{z} = \mathbf{x}$, e l'equazione integrale per $\mathbf{x}$ dà
$$ \mathbf{z}(t) = \mathbf{x}_0 + \int_\tau^t \mathbf{f}(s, \mathbf{z}(s)) \, ds . $$
Se $t \in J_2$, vale lo stesso con $\mathbf{y}$. Quindi $\mathbf{z}$ soddisfa l'equazione integrale su $J_1 \cup J_2$. Su ogni intervallo tra $\tau$ e un punto $t$, l'applicazione $\mathbf{z}$ coincide con $\mathbf{x}$ o con $\mathbf{y}$, quindi è continua lì, e così è continua su $J_1 \cup J_2$. Per il @lem:ode-integral-equation, $\mathbf{z}$ è una soluzione.
:::

La @fig:exu-gluing illustra il lemma per $y' = y^2 - t$, l'esempio guida del Capitolo 1. Due soluzioni su intervalli sovrapposti prendono lo stesso valore in $t = 0$ e insieme danno una soluzione sull'unione degli intervalli.

::: figure fig:exu-gluing {fig=n4-exu-gluing width=0.75}
Due soluzioni di $y' = y^2 - t$ con $y(0) = 0.5$: una su $[-2, 0.5]$ (blu, continua) e una su $[-0.5, 4]$ (arancione, tratteggiata). Le barre sotto l'asse mostrano i due intervalli. Sulla sovrapposizione in ombra $[-0.5, 0.5]$ le soluzioni coincidono e insieme formano un'unica soluzione su $[-2, 4]$.
:::

## La soluzione massimale

::: definition def:exu-maximal (Soluzione massimale)
Una soluzione $\mathbf{x} \colon J \to \mathbb{R}^n$ dell'@eq:exu-system è una **soluzione massimale** se non esiste alcuna soluzione su un intervallo $\tilde J \supsetneq J$ che coincida con $\mathbf{x}$ su $J$. Il suo intervallo $J$ è allora l'**intervallo massimale** della soluzione.
:::

::: lean def:exu-maximal
:::

Quindi una soluzione massimale non può essere estesa. Il teorema successivo afferma che ogni punto di $U$ appartiene al grafico di una e una sola soluzione massimale, e che ogni altra soluzione per quel punto ne è una parte.

::: theorem thm:exu-maximal (La soluzione massimale)
Sia $\mathbf{f}$ continua e localmente lipschitziana in $\mathbf{x}$ sull'insieme aperto $U$, e sia $(t_0, \mathbf{x}_0) \in U$. Allora:

1. Esiste esattamente una soluzione massimale $\mathbf{x}$ con $\mathbf{x}(t_0) = \mathbf{x}_0$.
2. Il suo intervallo massimale è aperto: $J = (\omega_-, \omega_+)$ con $-\infty \le \omega_- < t_0 < \omega_+ \le \infty$.
3. Ogni soluzione del problema @eq:exu-system, @eq:exu-initial è la restrizione di $\mathbf{x}$ a un sottointervallo di $J$.
:::

::: proof
Sia $J$ l'unione degli intervalli di tutte le soluzioni del problema. Per il @thm:exu-picard-lindelof ce n'è almeno una, quindi $J$ è un intervallo che contiene $t_0$ e più di un punto. Per $t \in J$, poniamo $\mathbf{x}(t) = \mathbf{y}(t)$, dove $\mathbf{y}$ è una qualsiasi soluzione del problema definita in $t$. Due tali soluzioni coincidono in $t_0$, quindi coincidono in $t$ per il @lem:exu-uniqueness, e $\mathbf{x}$ è ben definita.

Per ogni $t \in J$, prendiamo una soluzione $\mathbf{y}$ del problema definita in $t$. Il suo intervallo contiene $t_0$ e $t$, e sull'intervallo tra essi $\mathbf{x} = \mathbf{y}$. Quindi $\mathbf{x}$ è continua su ogni intervallo tra $t_0$ e un punto di $J$, dunque su $J$, e soddisfa l'equazione integrale @eq:exu-integral in $t$. Per il @lem:ode-integral-equation, $\mathbf{x}$ è una soluzione su $J$. Ogni soluzione del problema ha il suo intervallo contenuto in $J$ e coincide con $\mathbf{x}$ lì, il che è la parte 3.

La soluzione $\mathbf{x}$ è massimale: una soluzione su un intervallo più grande che coincida con $\mathbf{x}$ sarebbe una soluzione del problema e il suo intervallo starebbe in $J$. Una seconda soluzione massimale del problema è una restrizione di $\mathbf{x}$ per la parte 3, e poiché è massimale coincide con $\mathbf{x}$. Questo dimostra la parte 1.

Per la parte 2, supponiamo che $J$ contenga il suo estremo destro $\omega_+$. Allora $(\omega_+, \mathbf{x}(\omega_+)) \in U$, e il @thm:exu-picard-lindelof fornisce una soluzione $\mathbf{y}$ su $[\omega_+ - h, \omega_+ + h]$ con $\mathbf{y}(\omega_+) = \mathbf{x}(\omega_+)$. Per il @lem:exu-gluing, $\mathbf{x}$ e $\mathbf{y}$ si incollano in una soluzione del problema su $J \cup [\omega_+, \omega_+ + h]$, che è più grande di $J$. Questa è una contraddizione con la definizione di $J$. Lo stesso vale per l'estremo sinistro.
:::

Gli estremi $\omega_-$ e $\omega_+$ dipendono dal punto iniziale. Quando dobbiamo esplicitarlo, scriviamo $J(t_0, \mathbf{x}_0)$ per l'intervallo massimale. Il teorema fornisce una funzione su tutto $U$: per ogni punto passa esattamente una soluzione massimale. I grafici di due soluzioni massimali sono uguali o disgiunti, poiché un punto comune le renderebbe soluzioni dello stesso problema di Cauchy. Quindi i grafici delle soluzioni massimali riempiono $U$ senza intersecarsi, come fanno le soluzioni nei campi di direzioni del Capitolo 1.

::: example ex:exu-quadratic-maximal (Le soluzioni massimali di $y' = y^2$)
Per $y' = y^2$ su $U = \mathbb{R}^2$ e $y(0) = c$, la separazione delle variabili dà $y = c/(1 - ct)$ per $c \ne 0$. Per $c > 0$ questa è una soluzione su $(-\infty, 1/c)$ e tende a $\infty$ per $t \to 1/c$, quindi non può essere prolungata oltre $1/c$. Il suo intervallo massimale è $(-\infty, 1/c)$. Per $c < 0$ l'intervallo massimale è $(1/c, \infty)$, e per $c = 0$ la soluzione $y = 0$ vive su $\mathbb{R}$. La formula $c/(1 - ct)$ per $c > 0$ definisce anche una funzione su $(1/c, \infty)$. Quella funzione è una soluzione massimale diversa, per il punto $(2/c, -c)$, per esempio.
:::

L'esempio mostra i due modi in cui la formula di una soluzione può trarre in inganno. Fornisce l'intervallo solo dopo che abbiamo trovato dove la soluzione si interrompe, e può unire due soluzioni massimali in un'unica espressione, come aveva avvertito l' @pit:foe-general-solution.

::: check chk:exu-maximal
1. Trova la soluzione massimale di $y' = -y^2$, $y(0) = 1$, e il suo intervallo massimale.
2. Sia $\mathbf{x}$ una soluzione massimale su $(\omega_-, \omega_+)$ e sia $t_1 \in (\omega_-, \omega_+)$. Perché $\mathbf{x}$ è anche la soluzione massimale per $(t_1, \mathbf{x}(t_1))$?
3. Perché un intervallo massimale non può essere della forma $(\omega_-, \omega_+]$?
:::
