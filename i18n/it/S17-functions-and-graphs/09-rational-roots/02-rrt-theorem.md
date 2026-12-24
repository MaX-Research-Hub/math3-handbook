---
title: Il teorema delle radici razionali
source: content/S17-functions-and-graphs/09-rational-roots/02-rrt-theorem.md
source_hash: "7bf1895c"
translator: agent
reviewed_by: ""
---

Il polinomio $f(x) = 2x^3 + 3x^2 - 8x + 3$ dell'apertura ha la radice $\frac{1}{2}$, che non è un numero intero. Che cosa possiamo dire di una radice di questo tipo? Supponiamo che una frazione $\frac{p}{q}$ sia una radice. Sostituiamo in $f$ e moltiplichiamo per $q^3$:
$$ 2p^3 + 3p^2q - 8pq^2 + 3q^3 = 0. $$
Ogni termine tranne l'ultimo ha il fattore $p$, e ogni termine tranne il primo ha il fattore $q$. Quindi
$$ 3q^3 = -p\left(2p^2 + 3pq - 8q^2\right), \qquad 2p^3 = -q\left(3p^2 - 8pq + 3q^2\right). $$
Quindi $p$ divide $3q^3$ e $q$ divide $2p^3$. Se la frazione è ridotta ai minimi termini, allora $p$ e $q$ non hanno fattori primi comuni. Allora i fattori $q^3$ e $p^3$ non aiutano la divisibilità, e ci si aspetta che $p$ divida 3 e $q$ divida 2. Il lemma seguente rende esatto questo passo.

## Un lemma sui numeri coprimi

Ricorda da S10 che due interi sono coprimi quando il loro unico divisore comune positivo è 1. La divisibilità non dipende dai segni: $b$ divide $m$ esattamente quando $-b$ divide $m$, ed esattamente quando $b$ divide $-m$.

::: lemma lem:rrt-coprime (Un fattore coprimo non aiuta)
Siano $b$, $c$ e $m$ interi con $b \ne 0$. Se $b$ e $c$ sono coprimi e $b$ divide $cm$, allora $b$ divide $m$.
:::

::: proof
I segni non contano, quindi possiamo supporre $b > 0$. Usiamo l'induzione sul numero $k$ di fattori primi di $b$, contati con le ripetizioni. Per esempio, $12 = 2 \cdot 2 \cdot 3$ ha $k = 3$.

Se $k = 0$, allora $b = 1$, e 1 divide $m$.

Ora sia $k \ge 1$ e supponiamo che il lemma sia vero per ogni numero positivo con $k - 1$ fattori primi. Sia $P$ un fattore primo di $b$ e scriviamo $b = Pb'$. Allora $b'$ ha $k - 1$ fattori primi. Poiché $P$ divide $b$ e $b$ divide $cm$, il primo $P$ divide $cm$. Per la @prop:prm-euclid, applicata ai numeri interi $|c|$ e $|m|$, il primo $P$ divide $c$ oppure $m$. Non divide $c$: altrimenti $P$ sarebbe un divisore comune di $b$ e $c$ maggiore di 1. Quindi $P$ divide $m$, e possiamo scrivere $m = Pm'$.

Ora $Pb'$ divide $cPm'$, quindi $cPm' = Pb'e$ per un intero $e$. Semplifichiamo per $P \ne 0$ e otteniamo $cm' = b'e$, quindi $b'$ divide $cm'$. Ogni divisore comune di $b'$ e $c$ divide $b$ e $c$, quindi $b'$ e $c$ sono coprimi. Per l'ipotesi induttiva, $b'$ divide $m'$. Allora $b = Pb'$ divide $Pm' = m$.
:::

Useremo il lemma più volte di seguito. Se $b$ e $c$ sono coprimi e $b$ divide $c^km$, il lemma dà che $b$ divide $c^{k-1}m$, poi che $b$ divide $c^{k-2}m$, e dopo $k$ passi che $b$ divide $m$.

## Il teorema

::: theorem thm:rrt-rational-root (Il teorema delle radici razionali)
Sia $f(x) = a_nx^n + a_{n-1}x^{n-1} + \cdots + a_1x + a_0$ un polinomio a coefficienti interi, con $n \ge 1$ e $a_n \ne 0$. Siano $p$ e $q$ interi coprimi con $q > 0$. Se $\frac{p}{q}$ è una radice di $f$, allora $p$ divide il termine noto $a_0$ e $q$ divide il coefficiente direttore $a_n$. Questo enunciato è il **teorema delle radici razionali**.
:::

::: proof
Da $f\left(\frac{p}{q}\right) = 0$, moltiplichiamo per $q^n$. Il termine $a_k\left(\frac{p}{q}\right)^k$ diventa $a_kp^kq^{n-k}$, quindi
$$ a_np^n + a_{n-1}p^{n-1}q + \cdots + a_1pq^{n-1} + a_0q^n = 0. $$
Tutti i termini tranne l'ultimo hanno il fattore $p$. Quindi
$$ a_0q^n = -p\left(a_np^{n-1} + a_{n-1}p^{n-2}q + \cdots + a_1q^{n-1}\right). $$
La parentesi è un intero, quindi $p$ divide $a_0q^n$. Se $p = 0$, allora da questa equazione $a_0 = 0$, e 0 divide 0. Se $p \ne 0$, allora $p$ e $q$ sono coprimi, e il @lem:rrt-coprime, usato $n$ volte, dà che $p$ divide $a_0$.

Allo stesso modo, tutti i termini tranne il primo hanno il fattore $q$:
$$ a_np^n = -q\left(a_{n-1}p^{n-1} + a_{n-2}p^{n-2}q + \cdots + a_0q^{n-1}\right). $$
Quindi $q$ divide $a_np^n$. Poiché $q$ e $p$ sono coprimi, il @lem:rrt-coprime, usato $n$ volte, dà che $q$ divide $a_n$.
:::

Ogni numero razionale si può scrivere come frazione $\frac{p}{q}$ ridotta ai minimi termini con $q > 0$ (@prop:gcl-simplest). Quindi il teorema fornisce un elenco finito che contiene ogni radice razionale: le frazioni $\pm\frac{p}{q}$, dove $p$ è un divisore positivo di $a_0$ e $q$ è un divisore positivo di $a_n$. Qui serve $a_0 \ne 0$. Se $a_0 = 0$, prima si raccoglie il fattore $x$, come nella Sezione 1.

::: example ex:rrt-opening-list (L'equazione dell'apertura)
Per $f(x) = 2x^3 + 3x^2 - 8x + 3$, il numeratore $p$ divide 3 e il denominatore $q$ divide 2. Con $p \in \{1, 3\}$ e $q \in \{1, 2\}$ e con entrambi i segni si ottengono otto candidati, elencati nella @fig:rrt-candidates:
$$ \pm 1, \quad \pm 3, \quad \pm\tfrac{1}{2}, \quad \pm\tfrac{3}{2}. $$
Li verifichiamo. $f(1) = 2 + 3 - 8 + 3 = 0$ e $f(-3) = -54 + 27 + 24 + 3 = 0$. Inoltre
$$ f\left(\tfrac{1}{2}\right) = \tfrac{2}{8} + \tfrac{3}{4} - 4 + 3 = 0. $$
Quindi le radici sono 1, $-3$ e $\frac{1}{2}$, e $f(x) = (x - 1)(x + 3)(2x - 1)$. Il fattore è $2x - 1$, non $x - \frac{1}{2}$, in modo che i coefficienti restino interi e il coefficiente direttore sia 2.
:::

::: figure fig:rrt-candidates {fig=s17-rrt-candidates width=0.8}
I candidati per $2x^3 + 3x^2 - 8x + 3$. La riga superiore ha denominatore 1 e quella inferiore ha denominatore 2. I numeratori sono 1 e 3, con entrambi i segni. Le tre radici $-3$, 1 e $\frac{1}{2}$ sono evidenziate.
:::

## Polinomi monici

Un polinomio [[monic-polynomial|monico]] ha coefficiente direttore 1. Allora il denominatore di una radice deve dividere 1.

::: corollary cor:rrt-monic (Radici razionali di un polinomio monico)
Sia $f$ un polinomio monico a coefficienti interi. Allora ogni radice razionale di $f$ è un numero intero, e divide il termine noto se il termine noto non è 0.
:::

::: proof
Scriviamo una radice razionale come $\frac{p}{q}$ ridotta ai minimi termini con $q > 0$. Per il @thm:rrt-rational-root, $q$ divide il coefficiente direttore 1. Quindi $q = 1$, e la radice è l'intero $p$. Se $a_0 \ne 0$, allora $p$ divide $a_0$ per lo stesso teorema.
:::

::: example ex:rrt-monic (Una cubica monica senza radici razionali)
Sia $f(x) = x^3 - 3x + 1$. Per il @cor:rrt-monic, una radice razionale è un intero che divide 1, quindi è 1 oppure $-1$. Ma $f(1) = 1 - 3 + 1 = -1$ e $f(-1) = -1 + 3 + 1 = 3$. Quindi $f$ non ha radici razionali.

La @fig:rrt-monic mostra che $f$ ha comunque tre radici reali. Sono vicine a $-1.88$, $0.35$ e $1.53$, e tutte e tre sono irrazionali. Da $f(0) = 1$, $f(1) = -1$ e $f(2) = 3$ si vedono cambi di segno tra 0 e 1 e tra 1 e 2. Nella Sezione 5 vedremo perché le formule abituali non danno queste radici in forma semplice.
:::

::: figure fig:rrt-monic {fig=s17-rrt-monic width=0.8}
Il grafico di $f(x) = x^3 - 3x + 1$. Gli unici candidati sono $\pm 1$, con i valori $f(-1) = 3$ e $f(1) = -1$. Il grafico attraversa tre volte l'asse $x$, in numeri irrazionali.
:::

## Minimi termini

::: example ex:rrt-lowest-terms (Un controesempio: una frazione non ridotta ai minimi termini)
Il numero $\frac{2}{4}$ è una radice di $f(x) = 2x - 1$. Ma il numeratore 2 non divide il termine noto $-1$, e il denominatore 4 non divide il coefficiente direttore 2. Questo non contraddice il teorema, perché $\frac{2}{4}$ non è ridotta ai minimi termini. Ridotta ai minimi termini è $\frac{1}{2}$, e 1 divide $-1$ e 2 divide 2.
:::

::: pitfall pit:rrt-candidates-not-roots (Un candidato non è una radice)
Il teorema fornisce un elenco di numeri che possono essere radici. Non dice che qualcuno di loro lo sia davvero. Per $x^3 - 3x + 1$ l'elenco è $\pm 1$, e nessuno dei due è una radice. Ogni candidato va verificato. Se nessun candidato supera la verifica, il polinomio non ha radici razionali. Può comunque avere radici irrazionali.
:::

::: check chk:rrt-theorem
1. Elenca i candidati per $3x^3 - x^2 + 6x - 2$ e trova la radice razionale.
2. Un polinomio a coefficienti interi ha coefficiente direttore 6 e termine noto 10. Quali tra $\frac{5}{3}$, $\frac{2}{5}$, $\frac{5}{6}$ e $\frac{1}{4}$ possono essere radici?
3. Dimostra che $x^4 + 3x^2 + 7x - 1$ non ha radici razionali.
:::
