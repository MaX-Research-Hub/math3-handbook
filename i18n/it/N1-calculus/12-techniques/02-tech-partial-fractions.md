---
title: Fratti semplici
source: content/N1-calculus/12-techniques/02-tech-partial-fractions.md
source_hash: "f87a3ba4"
translator: agent
reviewed_by: ""
---

Una funzione razionale è un quoziente $P/Q$ di due polinomi. A scuola sommi le frazioni: $\frac{4/3}{x - 1} + \frac{5/3}{x + 2} = \frac{3x + 1}{(x - 1)(x + 2)}$. La scomposizione in fratti semplici va nella direzione opposta. Spezza una funzione razionale in parti semplici, e ogni parte semplice ha una primitiva nella tabella. La @fig:tech-partial-fractions mostra la scomposizione di questo esempio.

::: figure fig:tech-partial-fractions {fig=n1-partial-fractions width=1}
La funzione razionale $f(x) = \frac{3x + 1}{(x - 1)(x + 2)}$ (scura) e le sue due parti semplici $\frac{4/3}{x - 1}$ e $\frac{5/3}{x + 2}$ (chiare e tratteggiate). Ogni parte ha un polo, e $f$ li ha entrambi. In ogni $x$ l'altezza di $f$ è la somma delle due altezze; in $x = 3$ vale $\frac23 + \frac13 = 1$.
:::

## Il metodo in un esempio

Per scomporre $f(x) = \frac{3x + 1}{(x - 1)(x + 2)}$, cerchiamo numeri $A$ e $B$ tali che
$$ \frac{3x + 1}{(x - 1)(x + 2)} = \frac{A}{x - 1} + \frac{B}{x + 2} \quad\text{per ogni } x \ne 1, -2 . $$
Moltiplichiamo per $(x - 1)(x + 2)$ e otteniamo $3x + 1 = A(x + 2) + B(x - 1)$ per $x \ne 1, -2$. Due polinomi che coincidono in infiniti punti sono uguali, quindi questa uguaglianza vale per ogni $x$. In $x = 1$ si ottiene $4 = 3A$, e in $x = -2$ si ottiene $-5 = -3B$. Quindi $A = \tfrac43$ e $B = \tfrac53$. Il trucco ha un nome, la regola della copertura: $A$ è il valore che $f$ assume in 1 quando copri il fattore $(x - 1)$. Ora la tabella dà, per esempio,
$$ \int_2^4 \frac{3x + 1}{(x - 1)(x + 2)} \, dx = \Big[ \tfrac43 \ln(x - 1) + \tfrac53 \ln(x + 2) \Big]_2^4 = \tfrac43 \ln 3 + \tfrac53 \ln \tfrac32 \approx 2.1406 . $$

## Il teorema

Un polinomio reale di secondo grado $x^2 + px + q$ è irriducibile quando non ha radici reali, cioè quando $p^2 < 4q$. Completando il quadrato si ha $x^2 + px + q = (x + p/2)^2 + d^2$ con $d = \sqrt{q - p^2/4} > 0$. Il trinomio ha le due radici complesse $z = -p/2 \pm i d$, che non sono reali.

::: theorem thm:partial-fractions (Fratti semplici)
Siano $P$ e $Q$ polinomi reali, con $\deg P < \deg Q$ e coefficiente direttore di $Q$ uguale a 1. Supponi che
$$ Q(x) = (x - a_1)^{m_1} \cdots (x - a_r)^{m_r} \, (x^2 + p_1 x + q_1)^{n_1} \cdots (x^2 + p_s x + q_s)^{n_s} , $$
con numeri reali distinti $a_i$ e trinomi irriducibili distinti $x^2 + p_j x + q_j$. Allora esistono numeri reali $A_{ik}$, $B_{jk}$ e $C_{jk}$ tali che
$$ \frac{P(x)}{Q(x)} = \sum_{i=1}^{r} \sum_{k=1}^{m_i} \frac{A_{ik}}{(x - a_i)^k} + \sum_{j=1}^{s} \sum_{k=1}^{n_j} \frac{B_{jk} x + C_{jk}}{(x^2 + p_j x + q_j)^k} $$ {#eq:tech-partial-fractions}
per ogni $x$ con $Q(x) \ne 0$.
:::

::: lean thm:partial-fractions
:::

::: proof
Procediamo per induzione sul grado di $Q$. Se $\deg Q = 0$, allora $Q = 1$ e $P = 0$, e la somma vuota va bene. Sia $\deg Q \ge 1$ e supponiamo la tesi per tutti i denominatori di grado minore.

Caso 1: $Q$ ha un fattore reale. Scriviamo $Q = (x - a)^m R$, dove $a = a_1$, $m = m_1$ e $R$ è il prodotto degli altri fattori, quindi $R(a) \ne 0$. Sia $A = P(a)/R(a)$. Allora il polinomio $P - AR$ ha uno zero in $a$, quindi per la divisione tra polinomi $P - AR = (x - a) P_1$ per un polinomio $P_1$. Dunque
$$ \frac{P}{Q} = \frac{A R}{(x - a)^m R} + \frac{P - A R}{(x - a)^m R} = \frac{A}{(x - a)^m} + \frac{P_1}{(x - a)^{m-1} R} . $$
Qui $\deg(P - AR) \le \max(\deg P, \deg R) < \deg Q$, quindi $\deg P_1 < \deg Q - 1$, che è il grado del nuovo denominatore $(x - a)^{m-1} R$. Per l'ipotesi induttiva l'ultima frazione ha la forma dell'@eq:tech-partial-fractions.

Caso 2: $Q$ ha solo fattori di secondo grado. Scriviamo $Q = S^n R$, dove $S = x^2 + p_1 x + q_1$, $n = n_1$, e $R$ è il prodotto degli altri fattori. Sia $z = -p_1/2 + i d$ una radice complessa di $S$, con $d > 0$. Osserviamo prima che un polinomio reale $T$ con $T(z) = 0$ è un multiplo di $S$. Infatti dividiamo $T$ per $S$: $T = S U + \alpha x + \beta$ con $\alpha$ e $\beta$ reali. Allora $\alpha z + \beta = 0$. La parte immaginaria dà $\alpha d = 0$, quindi $\alpha = 0$, e poi $\beta = 0$. Inoltre $R(z) \ne 0$. Infatti $R(z)$ è il prodotto dei valori $S_j(z)$ degli altri fattori di secondo grado $S_j$. Se $S_j(z) = 0$, allora $S_j$ è un multiplo di $S$. Entrambi hanno grado 2 e coefficiente direttore 1, quindi $S_j = S$, che è falso. Sia $w = P(z)/R(z)$, un numero complesso. Poiché la parte immaginaria di $z$ è $d \ne 0$, esistono numeri reali $B$ e $C$ con $B z + C = w$: basta prendere $B = \operatorname{Im} w / d$ e $C = \operatorname{Re} w - B \operatorname{Re} z$. Allora il polinomio reale $P - (Bx + C) R$ ha uno zero in $z$, quindi è $S P_1$ per un polinomio reale $P_1$. Come nel caso 1,
$$ \frac{P}{Q} = \frac{B x + C}{S^n} + \frac{P_1}{S^{n-1} R} , $$
e $\deg P_1 < \deg Q - 2$, il grado di $S^{n-1} R$. L'ipotesi induttiva conclude la dimostrazione.
:::

I numeri $A_{ik}$, $B_{jk}$ e $C_{jk}$ sono unici. In pratica li trovi con la regola della copertura, confrontando i coefficienti o sostituendo valori di $x$. Se $\deg P \ge \deg Q$, prima dividi: $P = Q U + P_0$ con $\deg P_0 < \deg Q$, quindi $P/Q = U + P_0/Q$, e il polinomio $U$ ha una primitiva per la regola delle potenze. Il teorema suppone che $Q$ sia un prodotto di fattori lineari reali e di fattori trinomi irriducibili. Ogni polinomio reale ha una scomposizione di questo tipo. Segue dal teorema fondamentale dell'algebra, che afferma che ogni polinomio non costante ha una radice complessa. Lo dimostra il volume di analisi complessa.

## Integrazione delle parti semplici

Le parti semplici sono di due tipi. Per il primo tipo la tabella dà, su ogni intervallo che non contiene $a$,
$$ \int \frac{dx}{x - a} = \ln \lvert x - a \rvert , \qquad \int \frac{dx}{(x - a)^k} = -\frac{1}{(k - 1)(x - a)^{k-1}} \quad (k \ge 2) . $$
Qui $\int f$ senza estremi di integrazione significa una primitiva di $f$. Per il secondo tipo, scrivi $S = x^2 + px + q = (x + p/2)^2 + d^2$ e spezza il numeratore come $Bx + C = \tfrac B2 (2x + p) + (C - \tfrac{Bp}{2})$. Poiché $S' = 2x + p$, il primo pezzo è $\tfrac B2 S'/S^k$, e le regole 2 e 3 della @sec:tech-table lo integrano: in $\tfrac B2 \ln S$ per $k = 1$, e in $\tfrac B2 S^{1-k}/(1 - k)$ per $k \ge 2$. Per il secondo pezzo la sostituzione $u = (x + p/2)/d$ dà
$$ \int \frac{dx}{S^k} = \frac{1}{d^{2k-1}} \int \frac{du}{(1 + u^2)^k} . $$
Per $k = 1$ si ottiene $\frac1d \arctan \frac{x + p/2}{d}$. Per $k \ge 2$, l'integrazione per parti abbassa $k$ di uno (@exr:tech-quadratic-recursion).

::: corollary cor:tech-rational-antiderivative (Primitive di funzioni razionali)
Sia $P/Q$ una funzione razionale, con $Q$ come nel @thm:partial-fractions. Su ogni intervallo che non contiene uno zero di $Q$ ha una primitiva che è somma di una funzione razionale, di multipli di $\ln \lvert x - a \rvert$ e $\ln(x^2 + px + q)$, e di multipli di $\arctan$ di funzioni lineari.
:::

::: example ex:tech-repeated-factor (Un fattore ripetuto)
Scomponi $\frac{1}{x(x + 1)^2} = \frac{A}{x} + \frac{B}{x + 1} + \frac{C}{(x + 1)^2}$. La regola della copertura in 0 dà $A = 1/(0 + 1)^2 = 1$. In $-1$, copri $(x + 1)^2$ e ottieni $C = 1/(-1) = -1$. Per $B$, confronta i coefficienti di $x^2$ dopo aver moltiplicato per $x(x + 1)^2$: $0 = A + B$, quindi $B = -1$. Verifica in $x = 1$: $1 - \tfrac12 - \tfrac14 = \tfrac14 = \frac{1}{1 \cdot 4}$. Dunque
$$ \int_1^2 \frac{dx}{x (x + 1)^2} = \Big[ \ln x - \ln(x + 1) + \frac{1}{x + 1} \Big]_1^2 = \ln \tfrac43 - \tfrac16 \approx 0.1210 . $$
:::

::: example ex:tech-quadratic-factor (Un trinomio irriducibile)
Il trinomio $x^2 + 2x + 5 = (x + 1)^2 + 4$ non ha radici reali. Spezza il numeratore: $x + 3 = \tfrac12 (2x + 2) + 2$. Allora
$$ \int_0^1 \frac{x + 3}{x^2 + 2x + 5} \, dx = \tfrac12 \big[ \ln(x^2 + 2x + 5) \big]_0^1 + 2 \Big[ \tfrac12 \arctan \frac{x + 1}{2} \Big]_0^1 = \tfrac12 \ln \tfrac85 + \frac\pi4 - \arctan \tfrac12 \approx 0.5568 . $$
Qui $d = 2$, e la sostituzione $u = (x + 1)/2$ ha prodotto il fattore $\tfrac12$. Il valore $\arctan \tfrac12 \approx 0.4636$ viene dal Capitolo 16.
:::

Alcuni integrali diventano razionali dopo una sostituzione. Per $\int_0^4 \frac{dx}{1 + \sqrt x}$, poni $x = u^2$ con $u \in [0, 2]$, quindi $dx = 2u \, du$ per il @thm:substitution. L'integrale diventa
$$ \int_0^2 \frac{2u}{1 + u} \, du = \int_0^2 \Big( 2 - \frac{2}{1 + u} \Big) du = 4 - 2 \ln 3 \approx 1.8028 . $$

::: pitfall pit:tech-improper-fraction
Il teorema richiede $\deg P < \deg Q$. Per $\frac{x^2}{x^2 - 1}$, il tentativo $\frac{A}{x - 1} + \frac{B}{x + 1}$ non funziona, poiché quella somma tende a 0 per $x \to \infty$, mentre $\frac{x^2}{x^2 - 1}$ tende a 1. Esegui prima la divisione: $\frac{x^2}{x^2 - 1} = 1 + \frac{1}{x^2 - 1} = 1 + \frac{1/2}{x - 1} - \frac{1/2}{x + 1}$.
:::

::: check chk:tech-partial-fractions
1. Scomponi $\frac{1}{x^2 - 4}$ in fratti semplici.
2. Calcola $\int_3^5 \frac{dx}{x^2 - 4}$.
3. Quale forma dà il @thm:partial-fractions per $\frac{x}{(x^2 + 1)^2}$, e qual è una sua primitiva?
:::
