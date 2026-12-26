---
title: La formula integrale
source: content/N5-complex-analysis/04-integral-formula/01-cif-formula.md
source_hash: "1c2da256"
translator: agent
reviewed_by: ""
---

Il teorema di Cauchy del Capitolo 3 dice che l'integrale di una funzione olomorfa lungo una curva chiusa in un disco è $0$. Lo stesso teorema, applicato a un quoziente, dà molto di più: i valori della funzione all'interno di una circonferenza sono determinati dai suoi valori sulla circonferenza. Tutti i risultati di questo capitolo derivano da quella formula.

## La formula su un disco

Il primo passo è un fatto sugli insiemi aperti. Se $U$ è aperto e il disco chiuso $\bar D(a, r)$ è contenuto in $U$, allora un disco aperto leggermente più grande $D(a, R)$ con $R > r$ è anch'esso contenuto in $U$. Il disco chiuso è compatto, il complementare di $U$ è chiuso, e la distanza tra un insieme compatto e un insieme chiuso disgiunto è positiva (@cor:mcont-nearest-point). Se tale distanza è $\delta$, qualsiasi $R < r + \delta$ va bene.

::: theorem thm:cif-integral-formula (Formula integrale di Cauchy)
Sia $U$ un insieme aperto, sia $f$ olomorfa su $U$ e sia $\bar D(a, r) \subseteq U$. Allora per ogni $z$ con $|z - a| < r$,
$$ f(z) = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$ {#eq:cif-formula}
:::

::: proof
Scegli $R > r$ con $D(a, R) \subseteq U$ e fissa $z$ con $|z - a| < r$. Definisci $g$ su $D(a, R)$ ponendo
$$ g(\zeta) = \frac{f(\zeta) - f(z)}{\zeta - z} \quad (\zeta \neq z), \qquad g(z) = f'(z) . $$
La funzione $g$ è olomorfa su $D(a, R) \setminus \{z\}$ per la @prop:hol-rules, ed è continua in $z$ perché $f$ è derivabile in quel punto. Per il @thm:cint-cauchy-disc, applicato con l'unico punto eccezionale $p = z$, l'integrale di $g$ lungo $C(a, r)$ è $0$. Quindi
$$ \oint_{C(a, r)} \frac{f(\zeta)}{\zeta - z} \, d\zeta = f(z) \oint_{C(a, r)} \frac{d\zeta}{\zeta - z} = 2\pi i \, n\big(C(a, r), z\big) f(z) . $$
L'indice $n(C(a, r), z)$ è costante sul disco $D(a, r)$, che è connesso e non incontra la circonferenza (@thm:cint-index-integer). Nel centro vale $1$ per la @prop:cint-circle-powers. Quindi vale $1$ in $z$, e la formula segue.
:::

::: lean thm:cif-integral-formula
:::

La formula @eq:cif-formula è la **formula integrale di Cauchy**. È un enunciato privo di analogo per le funzioni reali. Una funzione derivabile su un intervallo non è determinata dai suoi valori ai due estremi, mentre una funzione olomorfa su un disco è determinata dai suoi valori sulla circonferenza che fa da bordo. I pesi che la formula assegna ai valori sulla circonferenza sono i moduli $1/|\zeta - z|$ della @fig:cif-opening.

Per un punto $z$ esterno al disco chiuso lo stesso integrale è $0$. Allora $\zeta \mapsto f(\zeta)/(\zeta - z)$ è olomorfa sul disco $D(a, R')$ con $R' = \min(R, |z - a|) > r$, e si applica il @thm:cint-cauchy-disc. Sulla circonferenza stessa l'integrale in generale non esiste.

::: example ex:cif-integrals (Integrali con la formula)
La formula trasforma gli integrali in valori. Per la circonferenza $|\zeta| = 2$ e il punto $1$,
$$ \oint_{|\zeta| = 2} \frac{e^\zeta}{\zeta - 1} \, d\zeta = 2\pi i \, e . $$
Per $\oint_{|\zeta| = 2} \frac{d\zeta}{\zeta^2 + 1}$ scrivi $\frac{1}{\zeta^2 + 1} = \frac{1}{2i} \big( \frac{1}{\zeta - i} - \frac{1}{\zeta + i} \big)$. La formula con $f = 1$ dà $2\pi i$ per ciascun termine, quindi l'integrale è $0$. Per la circonferenza $|\zeta| = 1$, il fattore $\frac{1}{\zeta + i}$ non presenta problemi, mentre $\frac{1}{\zeta - i}$ ha il suo polo sulla circonferenza, e l'integrale non esiste.
:::

::: pitfall
La formula richiede il disco chiuso contenuto in $U$, non soltanto quello aperto. La funzione $f(z) = 1/(1 - z)$ è olomorfa su $\mathbb{D}$, ma sulla circonferenza $C(0, 1)$ non è nemmeno definita in $1$. Prendi una circonferenza $C(0, r)$ con $r < 1$ e fai crescere $r$ solo dopo aver applicato la formula.
:::

## Il valor medio

Nel centro, $z = a$, la parametrizzazione $\zeta = a + re^{it}$ dà $d\zeta = i r e^{it} \, dt = i(\zeta - a) \, dt$. Il fattore $\zeta - a$ si cancella e la formula diventa una media.

::: proposition prop:cif-mean-value (Proprietà del valor medio)
Sia $f$ olomorfa su un insieme aperto che contiene $\bar D(a, r)$. Allora
$$ f(a) = \frac{1}{2\pi} \int_0^{2\pi} f(a + re^{it}) \, dt . $$ {#eq:cif-mean-value}
Lo stesso vale per la parte reale $u$ e la parte immaginaria $v$ di $f$.
:::

::: proof
Poni $z = a$ nell'@eq:cif-formula e usa $d\zeta = i(\zeta - a) \, dt$. La parte reale e la parte immaginaria di un integrale sono gli integrali delle parti reale e immaginaria.
:::

::: lean prop:cif-mean-value
:::

Quindi il valore nel centro di una circonferenza è la media dei valori sulla circonferenza. La @fig:cif-mean-value mostra dodici valori di $e^z$ sulla circonferenza unitaria. La loro media è una somma dei trapezi per l'@eq:cif-mean-value, e coincide con $e^0 = 1$ a otto cifre. La @sec:cif-computing spiega perché bastano così pochi punti per avere così tante cifre.

::: figure fig:cif-mean-value {fig=n5-cif-mean-value width=1}
(a) Dodici punti equidistanti $z_k = e^{2\pi i k/12}$ sulla circonferenza unitaria. (b) L'immagine della circonferenza tramite $e^z$ e i dodici valori $e^{z_k}$. La loro media è $1 + 1/12! + 1/24! + \dots$, che differisce da $e^0 = 1$ di circa $2 \cdot 10^{-9}$.
:::

Per la parte reale, l'@eq:cif-mean-value dice che $u(a)$ è la media di $u$ su ogni circonferenza centrata in $a$ contenuta nel suo dominio. Il Capitolo 8 studia questa proprietà per tutte le funzioni armoniche. Qui ne segue una prima conseguenza. Una parte reale non può avere un massimo stretto in un punto di $U$, perché allora la media su una circonferenza piccola sarebbe minore del valore nel centro.

::: check chk:cif-formula
1. Calcola $\oint_{|\zeta| = 3} \frac{\cos \zeta}{\zeta - \pi} \, d\zeta$ e $\oint_{|\zeta| = 3} \frac{\zeta^2}{\zeta - 4} \, d\zeta$.
2. Sia $f$ intera con $f(e^{it}) = e^{2it}$ per ogni $t$. Trova $f(0)$ e $f(1/2)$.
3. Dimostra che $\frac{1}{2\pi} \int_0^{2\pi} \cos(\cos t) \cosh(\sin t) \, dt = 1$. Usa $f(z) = \cos z$.
:::
