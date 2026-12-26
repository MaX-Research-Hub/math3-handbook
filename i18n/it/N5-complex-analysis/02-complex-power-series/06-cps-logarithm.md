---
title: Logaritmi
source: content/N5-complex-analysis/02-complex-power-series/06-cps-logarithm.md
source_hash: "818ced77"
translator: agent
reviewed_by: ""
---

Sull'asse reale l'esponenziale è iniettivo, e la sua inversa è il [[natural-logarithm|logaritmo naturale]] $\ln$ (@def:log). L'esponenziale complesso non è iniettivo, per il @thm:cps-exp-periodic, quindi l'equazione $e^w = z$ ha molte soluzioni. Per $z \ne 0$, scrivi $z = |z| e^{i\theta}$ con un argomento $\theta$ di $z$. Allora
$$ e^w = z \iff w = \ln |z| + i(\theta + 2\pi k) \text{ per un intero } k . $$ {#eq:cps-all-logs}
Infatti, $e^w = z$ significa $e^{\operatorname{Re} w} = |z|$, e $\operatorname{Im} w$ è un argomento di $z$. Questi numeri sono i logaritmi di $z$. Si trovano su una retta verticale, alla distanza $2\pi$ l'uno dall'altro. Il numero $0$ non ha logaritmo. Per ottenere una funzione dobbiamo scegliere un logaritmo per ogni $z$, e vogliamo che la scelta sia continua.

::: definition def:cps-branch-log (Ramo del logaritmo)
Sia $U \subseteq \mathbb{C} \setminus \{0\}$ un insieme aperto. Un **ramo del logaritmo** su $U$ è una funzione continua $L \colon U \to \mathbb{C}$ con $e^{L(z)} = z$ per ogni $z \in U$.
:::

::: lean def:cps-branch-log
:::

## Due fatti sui rami

::: theorem thm:cps-branches (Rami del logaritmo)
Sia $L$ un ramo del logaritmo su un insieme aperto $U$.

1. La funzione $L$ è olomorfa su $U$, con $L'(z) = 1/z$.
2. Se $U$ è una regione e $L_1$ è un altro ramo su $U$, allora $L_1 = L + 2\pi i k$ per un intero $k$.
:::

::: proof
1. Fissa $z \in U$ e sia $h \ne 0$ piccolo, con $z + h \in U$. Poni $w = L(z)$ e $w_h = L(z + h)$. Allora $e^{w_h} - e^{w} = h \ne 0$, quindi $w_h \ne w$, e
$$ \frac{L(z + h) - L(z)}{h} = \frac{w_h - w}{e^{w_h} - e^{w}} . $$
Quando $h \to 0$, $w_h \to w$ per la continuità di $L$. Il rapporto $(e^{w_h} - e^w)/(w_h - w)$ tende alla derivata $e^w = z$ dell'esponenziale in $w$, e $z \ne 0$. Quindi il rapporto incrementale di $L$ tende a $1/z$.
2. La funzione $k(z) = (L_1(z) - L(z))/(2\pi i)$ è continua su $U$. I suoi valori sono interi, poiché $e^{L_1(z)} = e^{L(z)}$ e per il @thm:cps-exp-periodic. Una funzione continua a valori interi su un insieme connesso è costante (@prop:mcon-constant).
:::

::: lean thm:cps-branches
:::

Quindi un ramo su una regione è determinato dal suo valore in un punto.

## Il logaritmo principale

L'argomento principale $\operatorname{Arg} z \in (-\pi, \pi]$ del Capitolo 1 è continuo sul piano tagliato
$$ \mathbb{C}^- = \mathbb{C} \setminus (-\infty, 0] , $$
e salta di $2\pi$ attraverso l'asse reale negativo (@def:hol-argument).

::: definition def:cps-principal-log (Logaritmo principale)
Il **logaritmo principale** è la funzione su $\mathbb{C} \setminus \{0\}$ data da
$$ \operatorname{Log} z = \ln |z| + i \operatorname{Arg} z . $$ {#eq:cps-principal-log}
:::

::: lean def:cps-principal-log
:::

Per l'@eq:cps-all-logs, $e^{\operatorname{Log} z} = z$ per ogni $z \ne 0$. Sul piano tagliato $\operatorname{Log}$ è continua, poiché lo sono $\ln |z|$ e $\operatorname{Arg} z$. Quindi è un ramo del logaritmo su $\mathbb{C}^-$, e per il @thm:cps-branches è olomorfa lì, con derivata $1/z$. Sull'asse reale positivo coincide con il logaritmo naturale. È l'inversa dell'esponenziale sulla striscia della @prop:cps-exp-strip: $\operatorname{Log}(e^w) = w$ esattamente quando $-\pi < \operatorname{Im} w \le \pi$.

Sull'asse reale negativo $\operatorname{Log}$ non è continua: $\operatorname{Log}(-1) = i\pi$, ma i punti sotto $-1$ hanno logaritmi vicini a $-i\pi$.

Altri tagli danno altri rami. Per $\alpha$ reale, sia $\arg_\alpha z$ l'argomento di $z$ in $(\alpha, \alpha + 2\pi]$. Allora $\ln |z| + i \arg_\alpha z$ è un ramo del logaritmo sul piano privato della semiretta da $0$ con angolo $\alpha$. Per $\alpha = -\pi$ si ottiene $\operatorname{Log}$.

## Nessun logaritmo sul piano privato

La @fig:cps-log-branch segue l'argomento di $e^{it}$ in modo continuo al variare di $t$ da $0$ a $2\pi$. Parte da $0$ e arriva a $2\pi$, benché il punto sia tornato in $1$. Un logaritmo continuo dovrebbe tornare al suo primo valore. La dimostrazione trasforma questa figura in un ragionamento.

::: figure fig:cps-log-branch {fig=n5-cps-log-branch width=0.65}
L'argomento del punto $e^{it}$ della circonferenza unitaria, per $0 \le t \le 2\pi$. Seguito in modo continuo, è $t$ e aumenta di $2\pi = 6.283$ dopo un giro completo (tratto pieno). L'argomento principale $\operatorname{Arg} e^{it}$ (tratteggiato) coincide con esso fino a $t = \pi$, poi salta di $2\pi$ verso il basso.
:::

::: proposition prop:cps-no-global-log (Nessun logaritmo sul piano privato di $0$)
Non esiste una funzione continua $L$ sulla circonferenza unitaria $|z| = 1$ con $e^{L(z)} = z$. In particolare non esiste un ramo del logaritmo su $\mathbb{C} \setminus \{0\}$, né su alcun insieme aperto che contenga la circonferenza unitaria.
:::

::: proof
Supponi che $L$ sia una funzione di questo tipo. Per $t$ reale, i numeri $L(e^{it})$ e $it$ sono entrambi logaritmi di $e^{it}$. Per il @thm:cps-exp-periodic,
$$ L(e^{it}) = it + 2\pi i \, k(t) $$
per un intero $k(t)$. La funzione $k(t) = (L(e^{it}) - it)/(2\pi i)$ è continua sull'intervallo $[0, 2\pi]$ e ha valori interi, quindi è costante per la @prop:mcon-constant. Ma $e^{i \cdot 0} = e^{2\pi i}$, quindi $L(e^{i \cdot 0}) = L(e^{2\pi i})$, cioè $2\pi i \, k(0) = 2\pi i + 2\pi i \, k(2\pi)$. Questo dà $k(0) = 1 + k(2\pi)$, una contraddizione.
:::

::: lean prop:cps-no-global-log
:::

Il Capitolo 3 mostra che un ramo esiste su ogni regione senza buchi che non contiene $0$.

## La serie di $\operatorname{Log}(1 + z)$

La serie reale di $\ln(1 + x)$ di N1 si estende al disco unitario.

::: proposition prop:cps-log-series (La serie del logaritmo)
Per $|z| < 1$,
$$ \operatorname{Log}(1 + z) = \sum_{n=1}^{\infty} \frac{(-1)^{n+1} z^n}{n} = z - \frac{z^2}{2} + \frac{z^3}{3} - \cdots . $$ {#eq:cps-log-series}
:::

::: proof
La serie ha raggio $1$. Chiama $g(z)$ la sua somma. Per il @thm:cps-holomorphic,
$$ g'(z) = \sum_{n=1}^{\infty} (-1)^{n+1} z^{n-1} = \frac{1}{1 + z} . $$
Sia $h(z) = (1 + z) e^{-g(z)}$ sul disco. Allora $h'(z) = e^{-g(z)} - (1 + z) g'(z) e^{-g(z)} = 0$. Una funzione con derivata $0$ su una regione è costante (@thm:hol-zero-derivative), quindi $h(z) = h(0) = 1$, e $e^{g(z)} = 1 + z$. Così $g(z)$ è un ramo del logaritmo di $1 + z$ sul disco.

Per $|z| < 1$ il punto $1 + z$ appartiene al piano tagliato, quindi $\operatorname{Log}(1 + z)$ è un secondo ramo di questo tipo. Entrambi si annullano in $z = 0$, quindi coincidono per il @thm:cps-branches.
:::

::: lean prop:cps-log-series
:::

Con $-z$ al posto di $z$, la proposizione dà $-\operatorname{Log}(1 - z) = \sum_{n \ge 1} z^n/n$ per $|z| < 1$.

::: pitfall pit:cps-log-identities
Il numero $\operatorname{Log} z + \operatorname{Log} w$ è un logaritmo di $zw$, ma non necessariamente quello principale. Per $z = w = -1$ è $2\pi i$, mentre $\operatorname{Log}(1) = 0$. Quindi le formule per $\ln$ che si basano su $\ln(xy) = \ln x + \ln y$ in generale non valgono per $\operatorname{Log}$. Lo stesso vale per la formula $\operatorname{Log}(e^w) = w$, che vale solo per $-\pi < \operatorname{Im} w \le \pi$. La regola sicura è che due logaritmi dello stesso numero differiscono di un multiplo intero di $2\pi i$.
:::

::: check chk:cps-logarithm
1. Calcola $\operatorname{Log}(-3i)$ e $\operatorname{Log}(\sqrt3 + i)$.
2. Trova tutti i $w$ con $e^w = 1 + i$.
3. Dai un ramo del logaritmo sul piano privato della semiretta $[0, i\infty)$ dell'asse immaginario positivo, e il suo valore in $-1$.
:::
