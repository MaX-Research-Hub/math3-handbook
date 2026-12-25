---
title: Il teorema di Rolle
source: content/N1-calculus/08-mean-value/02-mvt-rolle.md
source_hash: "38e1567f"
translator: agent
reviewed_by: ""
---

Una funzione derivabile che inizia e finisce alla stessa altezza deve cambiare verso da qualche parte, e in quel punto la sua retta tangente è orizzontale. Questo è il teorema di Rolle. La dimostrazione unisce due risultati: il teorema di Weierstrass fornisce un punto in cui la funzione cambia verso, e il teorema di Fermat fornisce la tangente orizzontale in quel punto.

::: theorem thm:rolle (Teorema di Rolle)
Sia $f$ continua su $[a, b]$ e derivabile su $(a, b)$, con $a < b$ e $f(a) = f(b)$. Allora esiste un $c \in (a, b)$ tale che $f'(c) = 0$.
:::

::: proof
Per il @thm:extreme-value, $f$ ammette un valore massimo $M$ e un valore minimo $m$ su $[a, b]$. Se $M = m$, allora $f$ è costante e $f'(c) = 0$ per ogni $c \in (a, b)$. Se $M > m$, allora almeno uno tra $M$ e $m$ è diverso dal valore comune $f(a) = f(b)$. Supponiamo che lo sia $M$, e sia $f(c) = M$. Allora $c$ non è né $a$ né $b$, quindi $c \in (a, b)$. Il massimo in $c$ è un massimo locale e $f$ è derivabile in $c$. Per il @thm:fermat-extremum, $f'(c) = 0$. Il caso di $m$ è analogo.
:::

::: lean thm:rolle
:::

Nella @fig:mvt-rolle il teorema fornisce due punti.

::: figure fig:mvt-rolle {fig=n1-rolle width=0.8}
Il grafico di $f(x) = 1 + \tfrac15 x(x - 2.6)(x - 4)$ su $[0, 4]$, con $f(0) = f(4) = 1$. Il teorema di Rolle garantisce almeno un punto con tangente orizzontale. Questa funzione ne ha due, un massimo locale vicino a $1.03$ e un minimo locale vicino a $3.37$, segnati con le loro tangenti a colori.
:::

Il teorema ha bisogno di tutte le sue ipotesi. Su $[-1, 1]$ la funzione $|x|$ assume valori uguali agli estremi, ma la sua derivata è $-1$ oppure $1$ e non è mai 0: manca la derivabilità in 0. Su $[0, 1]$ la funzione con $f(x) = x$ per $x < 1$ e $f(1) = 0$ è derivabile su $(0, 1)$ con $f' = 1$: manca la continuità in 1. Il teorema dice che esiste un punto $c$, ma non dove si trova. Nella @fig:mvt-rolle i due punti sono le radici di un'equazione di secondo grado, ma per la maggior parte delle funzioni non esiste una formula.

Il teorema di Rolle conta le radici. Se $f(r) = f(s) = 0$ con $r < s$, allora $f'$ ha una radice tra $r$ e $s$. Quindi tra due radici di $f$ c'è una radice di $f'$, e se $f'$ non ha radici in un intervallo, allora $f$ vi ha al massimo una radice.

::: example ex:mvt-one-root (Esattamente una radice)
L'equazione $x^5 + x - 1 = 0$ ha esattamente una radice reale. Sia $f(x) = x^5 + x - 1$. Allora $f(0) = -1 < 0 < 1 = f(1)$, quindi per il @thm:intermediate-value $f$ ha una radice in $(0, 1)$. Se $f$ avesse due radici $r < s$, il teorema di Rolle fornirebbe un $c$ con $f'(c) = 0$. Ma $f'(x) = 5x^4 + 1 \ge 1$ per ogni $x$. Quindi la radice è unica.
:::

Rolle trovò il suo teorema proprio così, come strumento per le radici delle equazioni polinomiali; se ne parla nelle note. L'@exr:mvt-poly-roots lo usa per dimostrare che un polinomio di grado $n$ ha al massimo $n$ radici reali.

::: pitfall pit:mvt-rolle-converse
Il teorema di Rolle non dice che $f(a) = f(b)$ quando $f'(c) = 0$ per un certo $c$. La funzione $x^3 - 3x$ su $[0, 2]$ ha $f'(1) = 0$, ma $f(0) = 0$ e $f(2) = 2$. Il teorema va in un solo verso: dai valori uguali alla tangente orizzontale.
:::

::: check chk:mvt-rolle
1. Verifica le ipotesi del teorema di Rolle per $x^2 - 2x$ su $[0, 2]$ e trova tutti i punti $c$ di cui parla il teorema.
2. Dimostra che $x^3 + 2x + 1 = 0$ ha esattamente una radice reale.
3. Sia $f(x) = 1 - x^{2/3}$ su $[-1, 1]$. Allora $f(-1) = f(1) = 0$. Esiste un $c$ tale che $f'(c) = 0$? Quale ipotesi del teorema di Rolle non è soddisfatta?
:::
