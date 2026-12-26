---
title: Singolarità essenziali
source: content/N5-complex-analysis/05-laurent/05-laur-essential.md
source_hash: "f8ed4da5"
translator: agent
reviewed_by: ""
---

Vicino a una singolarità eliminabile una funzione resta limitata, e vicino a un polo tende a $\infty$. Vicino a una singolarità essenziale non accade nessuna delle due cose, e vale molto di più: i valori si avvicinano a ogni numero complesso.

## Il teorema di Casorati e Weierstrass

Il primo risultato su questi punti è il **teorema di Casorati-Weierstrass**.

::: theorem thm:laur-casorati-weierstrass (Teorema di Casorati-Weierstrass)
Sia $a$ una singolarità essenziale di $f$ e sia $f$ olomorfa su $D'(a, r)$. Allora per ogni $s$ con $0 < s \le r$, l'insieme dei valori $f(D'(a, s))$ è denso in $\mathbb{C}$.
:::

::: proof
Supponi il contrario. Allora esistono $s$, un punto $w \in \mathbb{C}$ e $\varepsilon > 0$ tali che $|f(z) - w| \ge \varepsilon$ per ogni $z \in D'(a, s)$. La funzione $h = 1/(f - w)$ è olomorfa su $D'(a, s)$ e $|h| \le 1/\varepsilon$. Per il @thm:laur-riemann-removable, $a$ è una singolarità eliminabile di $h$. La funzione $h$ non ha zeri su $D'(a, s)$, quindi non è identicamente nulla.

Se nell'estensione $h(a) \ne 0$, allora $f = w + 1/h$ è olomorfa vicino a $a$, e $a$ è eliminabile per $f$. Se $h(a) = 0$, allora $h$ ha uno zero di ordine finito $m$ in $a$. Per la @prop:laur-reciprocal, $f - w = 1/h$ ha un polo di ordine $m$ in $a$, e lo stesso vale per $f$, poiché $f$ e $f - w$ hanno la stessa parte principale. In entrambi i casi $a$ non è una singolarità essenziale, il che contraddice l'ipotesi.
:::

::: lean thm:laur-casorati-weierstrass
:::

Insieme al @thm:laur-riemann-removable e al @thm:laur-pole-order, il teorema classifica le singolarità secondo il comportamento di $|f|$ vicino a $a$. Il punto $a$ è eliminabile quando $f$ è limitata vicino a $a$, è un polo quando $|f(z)| \to \infty$, ed è essenziale quando $f(z)$ non ha limite in $\mathbb{C} \cup \{\infty\}$ per $z \to a$.

## La funzione $e^{1/z}$

Per $e^{1/z}$ vale molto più della densità. Ogni valore non nullo viene assunto, e infinite volte, in ogni disco privato del centro $0$.

::: example ex:laur-exp-values (I valori di $e^{1/z}$ vicino a $0$)
Sia $w \ne 0$. L'equazione $e^{1/z} = w$ vale quando $1/z = \operatorname{Log} w + 2\pi i k$ per un intero $k$ (@def:cps-principal-log). Le soluzioni sono dunque
$$ z_k = \frac{1}{\operatorname{Log} w + 2\pi i k} , \qquad |z_k| \le \frac{1}{2\pi |k| - \pi} \quad (k \ne 0) , $$
poiché $|\operatorname{Im} \operatorname{Log} w| \le \pi$. Tendono a $0$, quindi ogni disco privato del centro $D'(0, s)$ ne contiene infiniti. Il valore $0$ non è mai assunto, poiché $e^{1/z} \ne 0$.
:::

La @fig:laur-essential mostra perché $|e^{1/z}|$ assume ogni valore positivo vicino a $0$. Con $z = x + iy$ si ha $|e^{1/z}| = e^{\operatorname{Re}(1/z)}$ e $\operatorname{Re}(1/z) = x/(x^2 + y^2)$. Per $t \ne 0$ l'insieme di livello $\operatorname{Re}(1/z) = t$ è la circonferenza $|z - \frac{1}{2t}| = \frac{1}{2|t|}$ privata del punto $0$. Ognuna di queste circonferenze passa per $0$. Sull'asse immaginario $|e^{1/z}| = 1$.

::: figure fig:laur-essential {fig=n5-laur-essential width=0.5}
Le curve dove $|e^{1/z}| = e^t$ per $t = \pm 1, \pm 2, \pm 4$, e l'asse immaginario, dove $t = 0$. Sono circonferenze che passano per $0$, tangenti all'asse immaginario, di centro $\frac{1}{2t}$ e raggio $\frac{1}{2|t|}$. Le circonferenze con $t > 0$ stanno a destra. Ogni disco privato del centro $0$ le incontra tutte.
:::

La @fig:laur-casorati mostra i punti dove $e^{1/z}$ assume due valori assegnati. I punti relativi al valore $2i$ stanno sulla circonferenza $\operatorname{Re}(1/z) = \ln 2$ della @fig:laur-essential, e quelli relativi a $-1$ stanno sull'asse immaginario.

::: figure fig:laur-casorati {fig=n5-laur-casorati width=0.5}
I punti $z_k$ con $e^{1/z_k} = 2i$ (punti pieni) e con $e^{1/z_k} = -1$ (punti vuoti), per $1 \le |k| \le 8$, insieme alle circonferenze $|z| = 0.1$ e $|z| = 0.05$ e a un arco della circonferenza $\operatorname{Re}(1/z) = \ln 2$. I punti con $e^{1/z} = -1$ sono $1/((2k + 1)\pi i)$ sull'asse immaginario. Ogni disco centrato in $0$ contiene tutti i punti tranne un numero finito.
:::

## Il teorema di Picard

Nel 1879 e nel 1880 Émile Picard dimostrò che l'esempio $e^{1/z}$ rispecchia il caso generale. Enunciamo il suo teorema senza dimostrazione. Le dimostrazioni richiedono strumenti che questo libro non costruisce, come la funzione modulare o i teoremi di Bloch e Montel.

::: theorem thm:laur-picard (Grande teorema di Picard) {lean="none: the great theorem of Picard is not in Mathlib"}
Sia $a$ una singolarità essenziale di $f$. Allora in ogni disco privato del centro $a$ dove $f$ è olomorfa, $f$ assume ogni valore complesso infinite volte, con al più un'eccezione.
:::

La funzione $e^{1/z}$ omette il valore $0$, quindi un'eccezione può presentarsi. Un enunciato affine è il piccolo teorema di Picard: una funzione intera non costante assume ogni valore complesso con al più un'eccezione. La funzione $e^z$ omette $0$. L'@exr:laur-little-picard dimostra il piccolo teorema per le funzioni intere di ordine finito, con un teorema di fattorizzazione del Capitolo 11.

::: check chk:laur-essential
1. Trova tutti gli $z$ con $e^{1/z} = 1$, e quelli con $|z| < 0.01$.
2. Sia $a$ una singolarità essenziale di $f$. Dimostra che esistono punti $z_n \to a$ con $f(z_n) \to 0$.
3. Dimostra che $\sin(1/z)$ ha una singolarità essenziale in $0$, e trova punti $z_n \to 0$ con $\sin(1/z_n) = 2$.
:::
