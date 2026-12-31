---
title: Una retta con un punto all'infinito sugli interi
source: content/G13-schemes/03-schemes-and-gluing/01-schm-opening.md
source_hash: "90f61400"
translator: agent
reviewed_by: ""
---

## Due rette e una regola

Su un campo $k$, un punto della retta proiettiva è un rapporto $(x_0 : x_1)$. Se $x_0 \ne 0$, è dato dal numero $t = x_1/x_0$. Se $x_1 \ne 0$, è dato da $u = x_0/x_1$. Se entrambi sono non nulli, allora $u = 1/t$. Quindi $\mathbb{P}^1$ è formato da due copie della retta, incollate dove $t \ne 0$ e $u \ne 0$ (@ex:vspc-origins). La regola $u = 1/t$ ha coefficienti in $\mathbb{Z}$, quindi nulla in essa richiede un campo.

Prendi $U_0 = \operatorname{Spec}\mathbb{Z}[t]$ e $U_1 = \operatorname{Spec}\mathbb{Z}[u]$, due rette affini sugli interi (@sec:aff-points). L'aperto $D(t) \subseteq U_0$ ha anello $\mathbb{Z}[t, t^{-1}]$ e $D(u) \subseteq U_1$ ha anello $\mathbb{Z}[u, u^{-1}]$. L'isomorfismo di anelli con $u \mapsto t^{-1}$ dà un isomorfismo $D(t) \to D(u)$ (@cor:aff-duality). Per il @thm:lrs-glue-spaces le due rette si incollano in uno spazio localmente anellato. Questa è la *retta proiettiva su* $\mathbb{Z}$, e la indichiamo con $\mathbb{P}^1_{\mathbb{Z}}$.

Un punto di $U_0$ che non appartiene a $D(t)$ è un ideale primo che contiene $t$. Questi sono $(t)$ e $(p, t)$ per i numeri primi $p$. Quindi $\mathbb{P}^1_{\mathbb{Z}}$ è formato da $U_1$ e da un punto in più nella fibra sopra ogni numero primo e sopra $(0)$.

## Le funzioni

Una funzione su $\mathbb{P}^1_{\mathbb{Z}}$ è una coppia di un polinomio $f(t) \in \mathbb{Z}[t]$ e un polinomio $g(u) \in \mathbb{Z}[u]$ che coincidono sull'intersezione, cioè
$$ f(t) = g(t^{-1}) \quad \text{in } \mathbb{Z}[t, t^{-1}] . $$
Il primo membro non ha potenze negative di $t$, e il secondo non ha potenze positive. Quindi $f = g$ è una costante, e le funzioni globali su $\mathbb{P}^1_{\mathbb{Z}}$ sono gli interi. Se $\mathbb{P}^1_{\mathbb{Z}}$ fosse affine, sarebbe isomorfo a $\operatorname{Spec}\mathbb{Z}$ (@cor:aff-canonical-map). Ma la sua fibra sopra $2$ ha più di un punto. Quindi non è affine, e non possiamo studiarlo con un solo anello.

## Cammini e dove si incontrano

Siano $a$ e $b$ interi coprimi. Per un primo $p$ non sono entrambi $0$ in $\mathbb{F}_p$, quindi $(a : b)$ è un punto della retta proiettiva su $\mathbb{F}_p$. Questi punti formano il cammino del numero $t = b/a$ nella @fig:schm-opening. Il cammino di un intero $c$ è $(1 : c)$, e il cammino di $\infty$ è $(0 : 1)$.

Due cammini $(a : b)$ e $(c : d)$ passano per lo stesso punto sopra $p$ esattamente quando i due vettori sono proporzionali in $\mathbb{F}_p^2$, cioè quando
$$ p \ \text{ divide } \ ad - bc . $$ {#eq:schm-meet}
Per $0$ e $2$ il determinante è $1 \cdot 2 - 0 \cdot 1 = 2$, quindi i cammini si incontrano solo sopra $2$. Per $3/5$ e $\infty$ è $5 \cdot 1 - 3 \cdot 0 = 5$. Per $3/5$ e $2$ è $5 \cdot 2 - 3 \cdot 1 = 7$. Per un intero $c$ e $\infty$ è $1$, quindi un intero non si incontra mai con $\infty$.

Su un campo, due punti distinti di $\mathbb{P}^1$ restano distinti. Su $\mathbb{Z}$, i cammini di due numeri razionali distinti possono incontrarsi in un numero finito di primi, e la @sec:schm-computing trova questi primi con un programma. Nella @sec:schm-projective-points vedremo che il cammino è un morfismo $\operatorname{Spec}\mathbb{Z} \to \mathbb{P}^1_{\mathbb{Z}}$.

::: check chk:schm-opening
1. Per quali punti passa il cammino di $4/9$ sopra $2$, $3$, $5$ e $7$?
2. Sopra quali primi si incontrano i cammini di $1/2$ e $5/3$?
3. Incolla le due rette con $u = -1/t$. Trova le funzioni globali. Il risultato è isomorfo a $\mathbb{P}^1_{\mathbb{Z}}$?
4. Puoi incollare le due rette con $u = 2/t$?
:::
