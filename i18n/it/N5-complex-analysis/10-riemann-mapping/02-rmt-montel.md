---
title: Il teorema di Montel
source: content/N5-complex-analysis/10-riemann-mapping/02-rmt-montel.md
source_hash: "85cbc456"
translator: agent
reviewed_by: ""
---

In $\mathbb{C}$ ogni successione limitata ammette una sottosuccessione convergente. In $C(U)$ ciò non vale: le funzioni $\sin(kx)$ su un intervallo sono limitate da $1$, e nessuna sottosuccessione converge uniformemente. Per le funzioni olomorfe una maggiorazione basta. Una maggiorazione per una famiglia di funzioni olomorfe ne dà una anche per le derivate su insiemi più piccoli, per le stime di Cauchy, e il teorema di Arzelà-Ascoli completa la dimostrazione.

## Famiglie localmente limitate e normali

::: definition def:rmt-locally-bounded (Famiglia localmente limitata)
Sia $U$ un insieme aperto. Una famiglia $\mathcal{F}$ di funzioni su $U$ è **localmente limitata** se per ogni compatto $K \subseteq U$ esiste un numero $M_K$ tale che $|f(z)| \le M_K$ per ogni $f \in \mathcal{F}$ e ogni $z \in K$.
:::

::: lean def:rmt-locally-bounded
:::

È equivalente chiedere una maggiorazione vicino a ogni punto: ogni $a \in U$ ha un disco $D(a, r)$ su cui tutti gli elementi di $\mathcal{F}$ sono limitati da uno stesso numero. Infatti un insieme compatto è ricoperto da un numero finito di dischi di questo tipo. Una famiglia limitata su tutto $U$ da un unico numero è una **famiglia localmente limitata**, ma il viceversa non vale. La famiglia $\{ n z^n : n \ge 1 \}$ su $\mathbb{D}$ è limitata da $\max_n n r^n$ su $\bar D(0, r)$, ma non è limitata su $\mathbb{D}$.

::: definition def:rmt-normal-family (Famiglia normale)
Una famiglia $\mathcal{F} \subseteq H(U)$ è una **famiglia normale** se ogni successione in $\mathcal{F}$ ammette una sottosuccessione che converge localmente uniformemente su $U$.
:::

::: lean def:rmt-normal-family
:::

Il limite può non appartenere a $\mathcal{F}$, ma appartiene a $H(U)$ per il @thm:cif-weierstrass. Nel linguaggio degli spazi metrici, $\mathcal{F}$ è normale esattamente quando la sua chiusura in $H(U)$ è compatta. Alcuni testi ammettono anche le sottosuccessioni che tendono localmente uniformemente a $\infty$. Noi no.

::: example ex:rmt-powers (Le potenze di z)
Sia $f_n(z) = z^n$. Su $\mathbb{D}$ la famiglia è limitata da $1$, e $f_n \to 0$ localmente uniformemente, poiché $|z^n| \le r^n$ su $\bar D(0, r)$. Quindi la famiglia è normale su $\mathbb{D}$. Su una regione che contiene un punto $a$ con $|a| = 1$ non è normale. Una sottosuccessione convergente localmente uniformemente convergerebbe su un disco attorno ad $a$. Quel disco contiene punti $z$ con $|z| > 1$, dove $|z^n| \to \infty$. La @fig:rmt-montel mostra le funzioni sull'asse reale.
:::

::: figure fig:rmt-montel {fig=n5-rmt-montel width=0.5}
Le funzioni $x^n$ su $[0, 1.25]$ per $n = 1, 3, 8, 20, 50$, troncate all'altezza $1.25$. A sinistra di $1$ tendono a $0$ uniformemente su ogni intervallo $[0, r]$ con $r < 1$. A destra di $1$ crescono senza limite.
:::

## L'equicontinuità dalle stime di Cauchy

::: proposition prop:rmt-equicontinuous (Le famiglie localmente limitate sono equicontinue)
Sia $\mathcal{F} \subseteq H(U)$ localmente limitata e sia $K \subseteq U$ compatto. Allora esiste un numero $L$ tale che $|f(z) - f(w)| \le L |z - w|$ per ogni $f \in \mathcal{F}$ e ogni $z, w \in K$ con $|z - w| < r$, dove $r > 0$ dipende solo da $K$ e $U$. In particolare le restrizioni degli elementi di $\mathcal{F}$ a $K$ formano una famiglia equicontinua (@def:asc-equicontinuous).
:::

::: proof
La distanza $d$ da $K$ all'insieme chiuso $\mathbb{C} \setminus U$ è positiva, poiché $K$ è compatto. Scegli $r > 0$ con $3 r < d$ e poni $K' = \{ z : \operatorname{dist}(z, K) \le 2 r \}$. Allora $K'$ è un sottoinsieme compatto di $U$, e $|f| \le M$ su $K'$ per ogni $f \in \mathcal{F}$. Ogni punto $\zeta$ con $\operatorname{dist}(\zeta, K) \le r$ soddisfa $\bar D(\zeta, r) \subseteq K'$, quindi per le stime di Cauchy (@thm:cif-estimates) si ha $|f'(\zeta)| \le M/r$. Siano $z, w \in K$ con $|z - w| < r$. Il segmento $[z, w]$ è contenuto in $D(z, r)$, dove $|f'| \le M/r$, dunque
$$ |f(z) - f(w)| = \Big| \int_{[w, z]} f'(\zeta) \, d\zeta \Big| \le \frac{M}{r} |z - w| . $$
Quindi $L = M/r$ funziona. Dato $\varepsilon > 0$, il numero $\delta = \min(r, \varepsilon / L)$ va bene per ogni $f$ in ogni punto di $K$.
:::

::: lean prop:rmt-equicontinuous
:::

## Il teorema di Montel

::: theorem thm:rmt-montel (Teorema di Montel)
Una famiglia localmente limitata $\mathcal{F} \subseteq H(U)$ è normale. I limiti delle sue successioni convergenti sono olomorfi su $U$.
:::

::: proof
Sia $(f_k)$ una successione in $\mathcal{F}$ e sia $(K_n)$ un'esaustione di $U$. Sull'insieme compatto $K_1$ le funzioni $f_k$ sono limitate da un unico numero ed equicontinue per la @prop:rmt-equicontinuous. Le parti reali $\operatorname{Re} f_k$ su $K_1$ formano allora una famiglia limitata ed equicontinua in $C(K_1)$, quindi per il teorema di Arzelà-Ascoli (@thm:asc-arzela-ascoli) una loro sottosuccessione converge uniformemente su $K_1$. Applica di nuovo il teorema alle parti immaginarie di questa sottosuccessione. Si ottiene una sottosuccessione $(f_{1, k})$ di $(f_k)$ che converge uniformemente su $K_1$.

 Allo stesso modo $(f_{1, k})$ ammette una sottosuccessione $(f_{2, k})$ che converge uniformemente su $K_2$, e così via. La successione diagonale $g_k = f_{k, k}$ è una sottosuccessione di $(f_k)$ e, a partire dall'indice $n$, è una sottosuccessione di $(f_{n, k})$, come nella @prop:asc-diagonal. Quindi $(g_k)$ converge uniformemente su ogni $K_n$. Ogni sottoinsieme compatto di $U$ è contenuto in qualche $K_n$, dunque $(g_k)$ converge localmente uniformemente. Il suo limite è olomorfo per il @thm:cif-weierstrass.
:::

::: lean thm:rmt-montel
:::

Chiamiamo il @thm:rmt-montel **teorema di Montel**. Dà la compattezza senza altro lavoro, una volta nota una maggiorazione, e nel teorema di rappresentazione conforme la maggiorazione viene dal disco: una famiglia di applicazioni in $\mathbb{D}$ è limitata da $1$. Vale anche il viceversa: una famiglia normale è localmente limitata (@exr:rmt-montel-converse). Quindi in $H(U)$ un insieme ha chiusura compatta esattamente quando è localmente limitato, come in $\mathbb{C}^n$, dove un insieme ha chiusura compatta esattamente quando è limitato.

::: example ex:rmt-normal-families (Normali e non normali)
La famiglia di tutte le funzioni olomorfe $f \colon \mathbb{D} \to \mathbb{D}$ è limitata da $1$, quindi è normale. La famiglia $\{ n z : n \ge 1 \}$ su $\mathbb{D}$ non è normale: in $z = 1/2$ i valori $n/2$ non ammettono alcuna sottosuccessione convergente. La famiglia dei polinomi $p$ con $|p| \le 1$ su $\mathbb{D}$ è normale, e tra i suoi limiti compare $e^{z - 1}$, che non è un polinomio. Quindi il limite di una famiglia normale può uscire dalla famiglia stessa.
:::

L'ultima affermazione è facile da verificare. I polinomi $s_n(z) = e^{-1} \sum_{k = 0}^{n} \frac{z^k}{k!}$ soddisfano $|s_n(z)| \le e^{-1} \sum_{k} \frac{1}{k!} = 1$ su $\mathbb{D}$, e $s_n \to e^{z - 1}$ localmente uniformemente.

::: check chk:rmt-montel
Quali di queste famiglie su $\mathbb{D}$ sono normali: (a) $\{ z^n + 1/n \}$; (b) $\{ e^{n z} \}$; (c) $\{ f \in H(\mathbb{D}) : |f(z)| \le \frac{1}{1 - |z|} \}$?
:::
