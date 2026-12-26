---
title: La proprietà del valor medio
source: content/N5-complex-analysis/08-harmonic/02-harm-mean-value.md
source_hash: "ac4b145b"
translator: agent
reviewed_by: ""
---

Una funzione olomorfa ha nel centro di una circonferenza la media dei suoi valori sulla circonferenza (@prop:cif-mean-value). Le parti reali delle funzioni olomorfe ereditano questa proprietà, e quindi anche le funzioni armoniche.

## La media lungo una circonferenza

::: definition def:harm-mean-value-property (Proprietà del valor medio)
Una funzione continua $u \colon U \to \mathbb{R}$ su un insieme aperto $U$ ha la **proprietà del valor medio** quando per ogni $a \in U$ esiste un raggio $\rho_a > 0$ tale che
$$ u(a) = \frac{1}{2\pi} \int_0^{2\pi} u(a + re^{it}) \, dt \qquad \text{per } 0 < r < \rho_a . $$ {#eq:harm-mean}
:::

::: lean def:harm-mean-value-property
:::

La definizione richiede la media solo su circonferenze piccole. Le funzioni armoniche la soddisfano su tutte le circonferenze che, insieme al loro interno, sono contenute in $U$.

::: theorem thm:harm-mean-value (Teorema del valor medio per le funzioni armoniche)
Sia $u$ armonica su un insieme aperto $U$ e sia $\bar D(a, r) \subseteq U$. Allora l'@eq:harm-mean vale per questo $r$. In particolare $u$ ha la proprietà del valor medio.
:::

::: proof
Il disco chiuso è compatto e $U$ è aperto, quindi $D(a, R) \subseteq U$ per un opportuno $R > r$. Per il @thm:harm-conjugate-exists esiste una funzione olomorfa $f$ su $D(a, R)$ tale che $\operatorname{Re} f = u$. Prendi le parti reali nell'@eq:cif-mean-value.
:::

::: lean thm:harm-mean-value
:::

La @fig:harm-mean-value mostra i valori di una funzione armonica su una circonferenza. Stanno sopra e sotto il valore nel centro, e le aree sopra e sotto sono uguali.

::: figure fig:harm-mean-value {fig=n5-harm-mean-value width=0.6}
I valori $u(a + e^{it})$ per $0 \le t \le 2\pi$ della funzione armonica $u = e^x \cos y$ sulla circonferenza unitaria di centro $a = 0.5 + 0.3i$. La linea orizzontale è il valore $u(a) = e^{0.5} \cos 0.3 \approx 1.575$ nel centro, e la media della curva è lo stesso numero.
:::

## Il principio di massimo

::: theorem thm:harm-maximum (Principio di massimo)
Sia $U$ una regione e $u$ armonica su $U$.

1. Se $u$ ha un massimo locale o un minimo locale in un punto di $U$, allora $u$ è costante su $U$.
2. Se $U$ è limitata e $u$ si estende a una funzione continua su $\bar U$, allora $u$ assume il suo massimo e il suo minimo su $\bar U$ in punti del bordo $\partial U$.
:::

::: proof
1. Supponi che $u$ abbia un massimo locale $M = u(a)$, con $u \le M$ su $D(a, \rho)$. Per $0 < r < \rho$, il @thm:harm-mean-value dà
$$ 0 = \frac{1}{2\pi} \int_0^{2\pi} \big( M - u(a + re^{it}) \big) \, dt . $$
La funzione integranda è continua e non negativa, quindi è identicamente $0$. Così $u = M$ su $D(a, \rho)$.

Sia $E$ l'insieme dei punti di $U$ che ammettono un intorno su cui $u = M$. È aperto e contiene $a$. Sia $b \in U$ un punto di accumulazione di $E$ e prendi un disco $D(b, s) \subseteq U$. Su di esso $u = \operatorname{Re} f$ per una funzione olomorfa $f$. Il disco interseca $E$ in un insieme aperto non vuoto, e lì $f' = u_x - iu_y = 0$. Per il [[identity-theorem|teorema d'identità]], $f' = 0$ su $D(b, s)$, quindi $f$ è costante e $b \in E$. Dunque $E$ è chiuso in $U$. La regione $U$ è connessa, quindi $E = U$. Per un minimo locale applica il risultato a $-u$.

2. L'insieme $\bar U$ è compatto, quindi $u$ assume il suo massimo in un punto $b$. Se $b \in U$, il punto 1 implica che $u$ è costante su $U$ e, per continuità, su $\bar U$. Allora il massimo è assunto anche su $\partial U$, che non è vuoto poiché $U$ è limitata. Lo stesso vale per il minimo.
:::

::: lean thm:harm-maximum
:::

La dimostrazione del punto 1 mostra qualcosa di più: una funzione armonica su una regione che è costante su un sottoinsieme aperto non vuoto è costante. N2 ha dimostrato il punto 2 con un altro metodo (@prop:hder-no-interior-max).

## Il problema di Dirichlet

::: definition def:harm-dirichlet-problem (Problema di Dirichlet)
Sia $U$ una regione limitata e $g \colon \partial U \to \mathbb{R}$ continua. Il **problema di Dirichlet** per $U$ e $g$ consiste nel trovare una funzione $u$ continua su $\bar U$, armonica su $U$ e uguale a $g$ su $\partial U$.
:::

::: lean def:harm-dirichlet-problem
:::

In fisica, $g$ è una temperatura fissata sul bordo di una piastra e $u$ è la temperatura stazionaria all'interno. Oppure $g$ è il potenziale elettrico sul bordo di una regione priva di cariche e $u$ è il potenziale all'interno. La @sec:harm-physics ritorna a questi modelli.

::: corollary cor:harm-uniqueness (Unicità per il problema di Dirichlet)
Il problema di Dirichlet per una regione limitata ha al più una soluzione.
:::

::: proof
Siano $u_1$ e $u_2$ due soluzioni. Allora $w = u_1 - u_2$ è continua su $\bar U$, armonica in $U$ e vale $0$ su $\partial U$. Per il @thm:harm-maximum il suo massimo e il suo minimo su $\bar U$ sono entrambi $0$. Dunque $w = 0$.
:::

::: lean cor:harm-uniqueness
:::

Il corollario dà anche la stabilità. Se $u_1$ e $u_2$ risolvono il problema con valori al bordo $g_1$ e $g_2$, allora $|u_1 - u_2| \le \max_{\partial U} |g_1 - g_2|$ su $\bar U$. Piccoli errori nei valori al bordo producono piccoli errori all'interno.

L'esistenza è più delicata. Per il disco, la @sec:harm-dirichlet scrive la soluzione come integrale. Per una regione limitata generale il problema può non ammettere soluzione. Il disco privato del centro $0 < |z| < 1$ è un esempio: l'@exr:harm-perron ti chiede di dimostrarlo e di stabilire quando il metodo di Perron funziona.

La limitatezza è necessaria per l'unicità. Sul semipiano superiore, sia $u = 0$ sia $u = \operatorname{Im} z$ sono armoniche ed entrambe si annullano sull'asse reale.

::: check chk:harm-mean-value
1. Verifica @eq:harm-mean per $u = x^2 - y^2$, $a = 0$ e ogni $r > 0$ mediante integrazione diretta.
2. Sia $u$ armonica su $D(0, 2)$ con $u = 3$ sulla circonferenza $|z| = 1$. Quanto vale $u(0)$? Quanto vale $u$ su $D(0, 1)$?
3. Una funzione armonica non costante su $D(0, 1)$ può assumere il suo valore massimo su $D(0, 1/2)$ nel punto $0$?
:::
