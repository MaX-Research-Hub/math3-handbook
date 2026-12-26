---
title: Serie di funzioni complesse
source: content/N5-complex-analysis/02-complex-power-series/01-cps-series.md
source_hash: "33164024"
translator: agent
reviewed_by: ""
---

Una [[series|serie]] di numeri complessi $\sum_{n \ge 0} a_n$ converge quando le sue somme parziali $s_n = a_0 + \dots + a_n$ convergono in $\mathbb{C}$. Poiché $|\operatorname{Re} w|, |\operatorname{Im} w| \le |w| \le |\operatorname{Re} w| + |\operatorname{Im} w|$, la serie $\sum a_n$ converge esattamente quando convergono $\sum \operatorname{Re} a_n$ e $\sum \operatorname{Im} a_n$, e allora
$$ \sum_{n=0}^\infty a_n = \sum_{n=0}^\infty \operatorname{Re} a_n + i \sum_{n=0}^\infty \operatorname{Im} a_n . $$
I termini di una serie convergente tendono a $0$, poiché $a_n = s_n - s_{n-1}$.

## Convergenza assoluta

La serie $\sum a_n$ converge assolutamente quando converge $\sum |a_n|$, come in N1 (è la [[absolute-convergence|convergenza assoluta]]). Il piano $\mathbb{C}$ è completo, quindi una serie assolutamente convergente converge, come in N3 (@thm:nsp-absolute-series).

Due teoremi di N1 sulle serie assolutamente convergenti si estendono con le stesse dimostrazioni. Una [[rearrangement|permutazione]] di una serie assolutamente convergente converge assolutamente alla stessa somma (@prop:ser-rearrange-absolute). Il [[cauchy-product|prodotto di Cauchy]] di due serie assolutamente convergenti, la serie $\sum c_n$ con $c_n = \sum_{k=0}^{n} a_k b_{n-k}$, converge assolutamente al prodotto delle loro somme (@thm:cauchy-product).

## Convergenza uniforme su insiemi del piano

Sia $E$ un insieme di numeri complessi e siano $f_n \colon E \to \mathbb{C}$ funzioni. La successione $f_n$ converge uniformemente su $E$ a $f$ quando
$$ \sup_{z \in E} |f_n(z) - f(z)| \to 0 . $$
Questa è la definizione di [[uniform-convergence-metric|convergenza uniforme]] per applicazioni a valori nello spazio metrico $\mathbb{C}$, come in N3, Capitolo 7. Una serie $\sum f_n$ converge uniformemente su $E$ quando lo fanno le sue somme parziali. Un limite uniforme di funzioni continue è continuo (@thm:nsp-uniform-limit), quindi la somma di una serie uniformemente convergente di funzioni continue è continua.

N1 e N3 dimostrano il criterio seguente per funzioni reali (@thm:weierstrass-m-test, @prop:nsp-m-test). La dimostrazione per funzioni complesse è identica.

::: proposition prop:cps-m-test (Criterio di Weierstrass)
Siano $f_n \colon E \to \mathbb{C}$ funzioni su un insieme $E \subseteq \mathbb{C}$ e siano $M_n$ numeri con $|f_n(z)| \le M_n$ per ogni $z \in E$ e $\sum M_n < \infty$. Allora $\sum f_n$ converge assolutamente in ogni punto di $E$ e uniformemente su $E$, e la sua somma $f$ soddisfa
$$ \Big| f(z) - \sum_{k=0}^{n} f_k(z) \Big| \le \sum_{k=n+1}^{\infty} M_k \qquad \text{per ogni } z \in E . $$ {#eq:cps-m-test}
Se ogni $f_n$ è continua su $E$, allora $f$ è continua su $E$.
:::

::: proof
Per ogni $z$ la serie converge assolutamente per confronto con $\sum M_n$. La coda di $\sum f_k(z)$ dopo $n$ termini ha modulo al più $\sum_{k > n} M_k$, il che dà l'@eq:cps-m-test. Il secondo membro non dipende da $z$ e tende a $0$, quindi la convergenza è uniforme. L'ultima affermazione segue dal @thm:nsp-uniform-limit.
:::

::: lean prop:cps-m-test
:::

Il criterio di Weierstrass richiede maggioranti assoluti. Non riesce a vedere una serie che converge uniformemente solo perché i suoi termini si cancellano a vicenda, e l'@exr:cps-fejer fornisce una serie di questo tipo. Per le serie di potenze, tuttavia, il criterio di Weierstrass è lo strumento principale.

::: pitfall pit:cps-uniform-open
Una serie può convergere in ogni punto di un insieme aperto senza convergere uniformemente su di esso, come mostra la serie geometrica su $|z| < 1$: il suo resto $z^{n+1}/(1 - z)$ non è limitato lì. Con $M_n = r^n$ il criterio di Weierstrass dà la convergenza uniforme su ogni disco chiuso $|z| \le r$ con $r < 1$. Per la continuità questo non è un problema. Ogni punto del disco aperto appartiene a un disco di questo tipo chiuso, e la continuità in un punto dipende solo dai valori vicini.
:::

La convergenza uniforme su ogni compatto di un aperto è la nozione giusta per il resto del libro. Ogni compatto del disco unitario è contenuto in un disco chiuso $|z| \le r$ con $r < 1$, quindi la serie geometrica converge in questo senso sul disco unitario.

::: check chk:cps-series
1. La serie $\sum_{n \ge 0} \left( \frac{1 + i}{2} \right)^n$ converge? Trovane la somma.
2. Dimostra che $\sum_{n \ge 1} \frac{z^n}{n^3 + |z|}$ converge uniformemente su $|z| \le 1$.
3. Su quali dischi chiusi $|z| \le r$ il criterio di Weierstrass dà la convergenza uniforme di $\sum_{n \ge 0} 2^n z^n$?
:::
