---
title: Somme di arcotangenti
source: content/S19-trigonometry/11-inverse-trig/04-atr-sums.md
source_hash: "ab61d8b8"
translator: agent
reviewed_by: ""
---

La tangente di una somma ha una formula, @eq:afm-tan-sum del Capitolo 9:
$$ \tan(a + b) = \frac{\tan a + \tan b}{1 - \tan a \tan b} . $$
Se poniamo $a = \arctan x$ e $b = \arctan y$, otteniamo una regola per la somma di due arcotangenti. Dobbiamo controllare una cosa: l'arcotangente dà un angolo in $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$, ma $a + b$ può essere fuori da questo intervallo.

## La regola per la somma

::: theorem thm:atr-arctan-sum (Somma di arcotangenti)
Siano $x$ e $y$ numeri reali con $xy < 1$. Allora
$$ \arctan x + \arctan y = \arctan\frac{x + y}{1 - xy} . $$ {#eq:atr-arctan-sum}
:::

::: proof
Sia $a = \arctan x$ e $b = \arctan y$. Allora $-\pi < a + b < \pi$, e $\cos a > 0$, $\cos b > 0$. Per la formula di addizione del Capitolo 9,
$$ \cos(a + b) = \cos a \cos b - \sin a \sin b = \cos a \cos b \,(1 - \tan a \tan b) = \cos a \cos b \,(1 - xy) . $$
Poiché $xy < 1$, questa espressione è positiva. Un angolo in $(-\pi, \pi)$ con coseno positivo appartiene a $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$. Per il @thm:afm-tangent, $\tan(a + b) = \frac{x + y}{1 - xy}$. Quindi $a + b$ è l'angolo in $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ con questa tangente, cioè la sua arcotangente.
:::

::: example ex:atr-grid (Una somma su carta quadrettata)
Per il @thm:atr-arctan-sum, con $xy = \frac16 < 1$,
$$ \arctan\frac12 + \arctan\frac13 = \arctan\frac{\frac12 + \frac13}{1 - \frac16} = \arctan 1 = \frac{\pi}{4} . $$
La @fig:atr-grid lo mostra su carta quadrettata. L'angolo $a$ in $O$ verso il punto $P = (6, 2)$ è $\arctan\frac13$. In $P$ ruotiamo di un angolo retto verso $Q = (5, 5)$. Allora $PQ = \frac12 OP$, quindi l'angolo $b$ in $O$ tra $OP$ e $OQ$ è $\arctan\frac12$. Il punto $Q$ giace sulla retta $y = x$, quindi $a + b = \frac{\pi}{4}$.
:::

::: figure fig:atr-grid {fig=s19-atr-grid width=0.55}
Gli angoli $a = \arctan\frac13$ e $b = \arctan\frac12$ in $O$. Il triangolo $OPQ$ ha un angolo retto in $P$, e $Q$ giace sulla retta $y = x$. Quindi $a + b = \frac{\pi}{4}$.
:::

::: pitfall pit:atr-sum-branch (Controlla la condizione)
La formula dà $\arctan 2 + \arctan 3 = \arctan\frac{5}{1 - 6} = \arctan(-1) = -\frac{\pi}{4}$. Questo è sbagliato: entrambe le arcotangenti sono positive, quindi la somma è positiva. Qui $xy = 6 > 1$, e il teorema non si applica. La somma vera è $\pi - \frac{\pi}{4} = \frac{3\pi}{4}$, come mostra l'@exr:atr-arctan-sum-cases.
:::

## La formula di Machin

Nel 1706 John Machin usò somme di arcotangenti per calcolare 100 cifre di $\pi$. La sua formula è
$$ \frac{\pi}{4} = 4\arctan\frac15 - \arctan\frac{1}{239} . $$ {#eq:atr-machin}
Nell'@exr:dha-double-tan del Capitolo 10 abbiamo trovato il passaggio principale. Sia $a = \arctan\frac15$. Allora $\tan 2a = \frac{5}{12}$, $\tan 4a = \frac{120}{119}$ e $\tan\left(4a - \frac{\pi}{4}\right) = \frac{1}{239}$.

Dalla tangente otteniamo l'angolo solo se l'angolo appartiene a $\left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$. Poiché $0 < a < \arctan 1 = \frac{\pi}{4}$, si ha $0 < 4a < \pi$, e quindi $-\frac{\pi}{4} < 4a - \frac{\pi}{4} < \frac{3\pi}{4}$. La tangente di $4a - \frac{\pi}{4}$ è positiva e l'angolo è maggiore di $-\frac{\pi}{4}$, dunque l'angolo appartiene a $\left(0, \frac{\pi}{2}\right)$. Quindi $4a - \frac{\pi}{4} = \arctan\frac{1}{239}$, che è la formula richiesta. Una calcolatrice dà $4a - \frac{\pi}{4} \approx 0.00418$.

Perché è utile? Per $x$ piccolo, l'arcotangente di $x$ è vicina a $x$, e N1 dà una serie che la calcola. La serie è veloce quando $x$ è piccolo, come $\frac15$ e $\frac{1}{239}$. Formule di questo tipo furono il metodo principale per calcolare $\pi$ fino all'arrivo dei computer [@maor1998].

::: check chk:atr-sums
1. Dimostra che $\arctan\frac14 + \arctan\frac35 = \frac{\pi}{4}$.
2. Calcola $\arctan\frac{1}{2} + \arctan\frac{1}{4}$ come un'unica arcotangente.
3. Il @thm:atr-arctan-sum si applica a $\arctan(-2) + \arctan(-3)$? Calcola la somma.
:::
