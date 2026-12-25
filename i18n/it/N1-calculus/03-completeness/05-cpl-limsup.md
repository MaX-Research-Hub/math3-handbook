---
title: Limite superiore e limite inferiore
source: content/N1-calculus/03-completeness/05-cpl-limsup.md
source_hash: "234fcb4e"
translator: agent
reviewed_by: ""
---

Una successione limitata può non avere limite, ma ha sempre un massimo e un minimo tra i limiti delle sue sottosuccessioni. Questi due numeri dicono tra quali valori la successione continua a oscillare al crescere di $n$. Esistono per ogni successione limitata, e questo li rende un buono strumento quando non si sa ancora se un limite esiste.

## L'estremo superiore delle code

Sia $(a_n)$ limitata. Per ogni $n$ prendiamo l'estremo superiore e l'estremo inferiore della coda da $n$ in poi:
$$ S_n = \sup \{ a_k : k \ge n \} , \qquad I_n = \inf \{ a_k : k \ge n \} . $$
Esistono per la completezza. La coda da $n + 1$ in poi fa parte della coda da $n$, quindi il suo estremo superiore non è maggiore e il suo estremo inferiore non è minore:
$$ I_1 \le I_2 \le I_3 \le \dots \le S_3 \le S_2 \le S_1 . $$
Quindi $(S_n)$ è decrescente e limitata inferiormente da $I_1$, e $(I_n)$ è crescente e limitata superiormente da $S_1$. Entrambe convergono per il @thm:monotone-convergence.

::: definition def:limsup (Limite superiore)
Il **limite superiore** di una successione limitata $(a_n)$ è
$$ \limsup_{n \to \infty} a_n = \lim_{n \to \infty} \sup \{ a_k : k \ge n \} = \inf_{n \ge 1} \sup \{ a_k : k \ge n \} . $$
:::

::: definition def:liminf (Limite inferiore)
Il **limite inferiore** di una successione limitata $(a_n)$ è
$$ \liminf_{n \to \infty} a_n = \lim_{n \to \infty} \inf \{ a_k : k \ge n \} = \sup_{n \ge 1} \inf \{ a_k : k \ge n \} . $$
:::

In ogni definizione, la seconda uguaglianza viene dal @thm:monotone-convergence: una successione decrescente tende al suo estremo inferiore, e una crescente al suo estremo superiore. Poiché $I_n \le S_n$ per ogni $n$, la @prop:limit-preserves-le dà $\liminf a_n \le \limsup a_n$.

::: example ex:cpl-limsup-alternating (Una successione che oscilla tra due valori)
Sia $a_n = (-1)^n (1 + 1/n)$. Il termine massimo della coda da $n$ in poi è il primo termine pari in essa, quindi $S_n = 1 + 1/m$, dove $m$ è il più piccolo numero pari con $m \ge n$. Per esempio $S_1 = S_2 = \tfrac32$ e $S_3 = S_4 = \tfrac54$. Allo stesso modo $I_n = -(1 + 1/m')$, dove $m'$ è il più piccolo numero dispari con $m' \ge n$. Quindi
$$ \limsup_{n \to \infty} a_n = 1 , \qquad \liminf_{n \to \infty} a_n = -1 . $$
La @fig:cpl-limsup-liminf disegna le due curve a gradini.
:::

::: figure fig:cpl-limsup-liminf {fig=n1-limsup-liminf width=1}
La successione $a_n = (-1)^n (1 + 1/n)$ per $n = 1, \dots, 24$. I gradini superiori sono $S_n = \sup \{ a_k : k \ge n \}$ e scendono verso $\limsup a_n = 1$; i gradini inferiori sono $I_n = \inf \{ a_k : k \ge n \}$ e salgono verso $\liminf a_n = -1$. I gradini cambiano solo nei termini in cui la coda perde il suo elemento massimo o il suo elemento minimo.
:::

Altri esempi:

1. $a_n = 1/n$: $S_n = 1/n$ e $I_n = 0$, quindi entrambi valgono 0.
2. $a_n = (-1)^n$: $S_n = 1$ e $I_n = -1$ per ogni $n$, quindi $\limsup a_n = 1$ e $\liminf a_n = -1$.
3. $a_n = \cos(n \pi / 3)$: i valori si ripetono con periodo 6 e sono $\tfrac12, -\tfrac12, -1, -\tfrac12, \tfrac12, 1$. Quindi $\limsup a_n = 1$ e $\liminf a_n = -1$.

Nota che $\limsup a_n$ può non essere un termine della successione, e che $\sup_n a_n$ può essere maggiore. Per $a_n = (-1)^n (1 + 1/n)$ l'estremo superiore di tutti i termini è $\tfrac32$, ma il limite superiore è 1. Un numero finito di termini cambia l'estremo superiore, ma non cambia il limite superiore.

## Un criterio con epsilon

La definizione è un limite di estremi superiori, il che è difficile da usare in una dimostrazione. La proposizione seguente dice che cosa significa $\limsup a_n = L$ per i termini stessi.

::: proposition prop:limsup-characterization (Limite superiore con epsilon)
Sia $(a_n)$ limitata e $L \in \mathbb{R}$. Allora $L = \limsup a_n$ se e solo se, per ogni $\varepsilon > 0$:

1. $a_n < L + \varepsilon$ per tutti gli $n$ a partire da un certo indice $N$, e
2. $a_n > L - \varepsilon$ per infiniti $n$.
:::

::: proof
Supponiamo che $L = \limsup a_n$ e sia $\varepsilon > 0$. Poiché $S_n$ decresce verso $L$, esiste un $N$ tale che $S_N < L + \varepsilon$, e allora $a_n \le S_N < L + \varepsilon$ per $n \ge N$. Questa è la condizione 1. Inoltre $S_n \ge L$ per ogni $n$, poiché $L$ è l'estremo inferiore degli $S_n$. Quindi $L - \varepsilon$ è minore dell'estremo superiore $S_n$ della coda da $n$ in poi, e per la @prop:reals-sup-approx esiste un $k \ge n$ tale che $a_k > L - \varepsilon$. Ciò vale per ogni $n$, quindi vale per infiniti $k$. Questa è la condizione 2.

Supponiamo ora che valgano le condizioni 1 e 2, e sia $\varepsilon > 0$. Per la condizione 1, $S_n \le L + \varepsilon$ per $n \ge N$, e quindi $\limsup a_n \le L + \varepsilon$. Per la condizione 2, ogni coda contiene un termine maggiore di $L - \varepsilon$, quindi $S_n > L - \varepsilon$ per ogni $n$, e $\limsup a_n \ge L - \varepsilon$. Ciò vale per ogni $\varepsilon > 0$, quindi $\limsup a_n = L$.
:::

::: lean prop:limsup-characterization
:::

A parole: solo un numero finito di termini sta sopra $L + \varepsilon$, ma infiniti stanno sopra $L - \varepsilon$. Lo stesso vale per il limite inferiore con le disuguaglianze invertite.

## Il massimo limite di una sottosuccessione

::: proposition prop:cpl-limsup-subsequence (Il massimo e il minimo limite delle sottosuccessioni)
Sia $(a_n)$ limitata. Allora esiste una sottosuccessione che tende a $\limsup a_n$, ed esiste una sottosuccessione che tende a $\liminf a_n$. Se una sottosuccessione tende a $x$, allora $\liminf a_n \le x \le \limsup a_n$.
:::

::: proof
Sia $L = \limsup a_n$. Scegliamo $n_1 < n_2 < \dots$ passo per passo. Per $\varepsilon = 1/k$, la condizione 1 della @prop:limsup-characterization dà un $N_k$, e la condizione 2 dà un indice $n_k > \max\{ n_{k-1}, N_k \}$ con $a_{n_k} > L - 1/k$. Allora $L - 1/k < a_{n_k} < L + 1/k$, quindi $a_{n_k} \to L$. La dimostrazione per $\liminf a_n$ è identica.

Se $a_{n_k} \to x$, allora $I_{n_k} \le a_{n_k} \le S_{n_k}$ per ogni $k$. Le sottosuccessioni $(S_{n_k})$ e $(I_{n_k})$ tendono a $\limsup a_n$ e $\liminf a_n$ per la @prop:cpl-subsequence-limit, e la @prop:limit-preserves-le dà le disuguaglianze.
:::

Quindi $\limsup a_n$ è il massimo limite di una sottosuccessione convergente, e $\liminf a_n$ è il minimo. La proposizione fornisce una terza dimostrazione del @thm:bolzano-weierstrass, e questa dimostrazione identifica il limite.

::: proposition prop:cpl-converges-iff-equal (Convergenza tramite limsup e liminf)
Una successione limitata $(a_n)$ converge se e solo se $\limsup a_n = \liminf a_n$. Il valore comune è allora il limite.
:::

::: proof
Se $\limsup a_n = \liminf a_n = L$, allora $I_n \le a_n \le S_n$, ed entrambe le successioni esterne tendono a $L$. Quindi $a_n \to L$ per il @thm:squeeze. Se $a_n \to L$, allora la successione intera è una sottosuccessione di sé stessa che tende a $L$, e ogni sottosuccessione tende a $L$ per la @prop:cpl-subsequence-limit. Per la @prop:cpl-limsup-subsequence i numeri $\limsup a_n$ e $\liminf a_n$ sono limiti di sottosuccessioni, quindi entrambi sono uguali a $L$.
:::

Per una successione non limitata superiormente scriviamo $\limsup a_n = \infty$, e per una non limitata inferiormente $\liminf a_n = -\infty$. Con queste convenzioni ogni successione ha un limite superiore e un limite inferiore. Il criterio della radice del Capitolo 4 (la @prop:ser-root-test) richiede il limite di $\sqrt[n]{a_n}$. Esso vale con $\limsup \sqrt[n]{a_n}$ al posto di quel limite, e così decide anche quando le radici non hanno limite. L'@exr:cpl-root-test-limsup chiede la dimostrazione.

::: check chk:cpl-limsup
1. Trova $\limsup a_n$ e $\liminf a_n$ per $a_n = (-1)^n + 1/n$.
2. Trova $\sup_n a_n$ e $\limsup a_n$ per $a_n = 1 + (-1)^n / n$.
3. Una successione limitata ha $\limsup a_n = 3$. Può accadere che infiniti termini siano maggiori di $3.01$? Può accadere che infiniti termini siano maggiori di $2.99$? E deve accadere per forza?
:::
