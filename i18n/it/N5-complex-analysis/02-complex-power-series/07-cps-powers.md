---
title: Potenze e radici
source: content/N5-complex-analysis/02-complex-power-series/07-cps-powers.md
source_hash: "a274cef3"
translator: agent
reviewed_by: ""
---

Per $x > 0$ e $a$ reale, N1 ha definito la [[real-power|potenza reale]] $x^a = e^{a \ln x}$ (@def:real-power). Con un ramo del logaritmo la stessa formula funziona per i numeri complessi, e la scelta del ramo diventa una scelta della potenza.

::: definition def:cps-power (Potenze complesse)
Sia $L$ un ramo del logaritmo su un insieme aperto $U$, e sia $a \in \mathbb{C}$. La funzione $z \mapsto e^{a L(z)}$ su $U$ è un ramo della **potenza complessa** $z^a$. Per $z \ne 0$, la **potenza principale** è
$$ z^a = e^{a \operatorname{Log} z} . $$ {#eq:cps-principal-power}
La **radice quadrata principale** è $\sqrt{z} = z^{1/2} = e^{\frac12 \operatorname{Log} z} = \sqrt{|z|} \, e^{i \operatorname{Arg}(z)/2}$, con $\sqrt{0} = 0$.
:::

::: lean def:cps-power
:::

Un ramo $e^{aL(z)}$ della potenza è olomorfo su $U$, come composizione di funzioni olomorfe, e la regola della catena dà
$$ \frac{d}{dz} e^{a L(z)} = \frac{a}{z} \, e^{a L(z)} = a \, e^{(a - 1) L(z)} . $$
Quindi la derivata di $z^a$ è $a z^{a-1}$, dove entrambe le potenze usano lo stesso ramo. La potenza principale è olomorfa sul piano tagliato $\mathbb{C}^-$.

## Tutti i valori

Per l'@eq:cps-all-logs, i logaritmi di $z \ne 0$ sono $\operatorname{Log} z + 2\pi i k$, quindi i valori che i rami di $z^a$ possono assumere in $z$ sono
$$ e^{a(\operatorname{Log} z + 2\pi i k)} = z^a \, e^{2\pi i k a} , \qquad k \in \mathbb{Z} , $$ {#eq:cps-all-powers}
con la potenza principale $z^a$. Due di essi coincidono quando $(k - k') a$ è un intero (@thm:cps-exp-periodic). Se $a$ è un intero, tutti i valori coincidono con la potenza abituale $z^a$. Se $a = p/q$ ridotta ai minimi termini, ci sono esattamente $q$ valori, il valore principale moltiplicato per le radici $q$-esime dell'unità. Altrimenti ci sono infiniti valori.

::: example ex:cps-i-to-i (Il numero $i^i$)
Il logaritmo principale di $i$ è $i\pi/2$, quindi il valore principale è $i^i = e^{i \cdot i\pi/2} = e^{-\pi/2} = 0.2079$, un numero reale. Per l'@eq:cps-all-powers tutti i valori sono $e^{-\pi/2 - 2\pi k}$ per $k$ intero, e tutti sono reali. Il valore per $k = -1$ è $e^{3\pi/2} = 111.3$.
:::

## La radice quadrata principale

La radice quadrata principale dimezza l'argomento principale. Poiché $\operatorname{Arg} z \in (-\pi, \pi)$ sul piano tagliato, la radice $\sqrt{z}$ ha argomento in $(-\pi/2, \pi/2)$, quindi appartiene al semipiano destro $\operatorname{Re} w > 0$.

::: proposition prop:cps-sqrt (La radice quadrata manda il piano tagliato su un semipiano)
La radice quadrata principale manda il piano tagliato $\mathbb{C}^-$ in modo biunivoco sul semipiano $H = \{ w : \operatorname{Re} w > 0 \}$, e la sua inversa è $w \mapsto w^2$. La sua derivata è $1/(2\sqrt{z})$.
:::

::: proof
Abbiamo visto che $\sqrt{z} \in H$, e $(\sqrt z)^2 = z$. Sia $w \in H$, e scrivi $w = |w| e^{i\varphi}$ con $\varphi \in (-\pi/2, \pi/2)$. Allora $w^2 = |w|^2 e^{2i\varphi}$ con $2\varphi \in (-\pi, \pi)$, quindi $w^2 \in \mathbb{C}^-$, $\operatorname{Arg}(w^2) = 2\varphi$, e $\sqrt{w^2} = |w| e^{i\varphi} = w$. Dunque le due applicazioni sono inverse l'una dell'altra. La derivata è $\frac12 z^{-1/2} = 1/(2\sqrt z)$ dalla regola precedente.
:::

::: lean prop:cps-sqrt
:::

La @fig:cps-sqrt mostra una griglia polare del piano tagliato e della sua immagine.

::: figure fig:cps-sqrt {fig=n5-cps-sqrt width=0.75}
(a) Il piano tagliato $\mathbb{C} \setminus (-\infty, 0]$, con le circonferenze $|z| = 1, 2, 3, 4$ e le semirette con angoli $k\pi/4$ per $k = -3, \dots, 3$. (b) Le loro immagini tramite $\sqrt{z}$: semicirconferenze di raggi $1$, $1.414$, $1.732$ e $2$, e semirette con angoli $k\pi/8$ nel semipiano destro. I due lati del taglio vanno alle due metà dell'asse immaginario.
:::

La radice quadrata principale non è continua sull'asse negativo, e l'@exr:cps-no-sqrt mostra che nessuna radice quadrata è continua su un intero intorno di $0$.

::: pitfall pit:cps-power-rules
Le regole $(zw)^a = z^a w^a$ e $(z^a)^b = z^{ab}$ non valgono per le potenze principali: $\sqrt{-1} \cdot \sqrt{-1} = -1$, mentre $\sqrt{(-1)(-1)} = 1$. La regola $z^a z^b = z^{a+b}$ vale invece per un ramo, poiché $e^{aL} e^{bL} = e^{(a+b)L}$.
:::

## La serie binomiale

N1 ha dimostrato la serie binomiale di Newton $(1 + x)^a = \sum_n \binom{a}{n} x^n$ per $a$ reale e $|x| < 1$ (@thm:binomial-series). Il coefficiente binomiale
$$ \binom{a}{n} = \frac{a(a - 1) \cdots (a - n + 1)}{n!} $$
ha senso anche per $a$ complesso, e così pure la [[binomial-series|serie binomiale]].

::: proposition prop:cps-binomial (La serie binomiale)
Per $a \in \mathbb{C}$ e $|z| < 1$, con la potenza principale,
$$ (1 + z)^a = \sum_{n=0}^{\infty} \binom{a}{n} z^n . $$ {#eq:cps-binomial}
:::

::: proof
Se $a$ è un intero non negativo, la somma è finita, e l'@eq:cps-binomial è la formula binomiale. Altrimenti $\binom{a}{n} \ne 0$ per ogni $n$, e
$$ \left| \binom{a}{n} \Big/ \binom{a}{n+1} \right| = \frac{n + 1}{|a - n|} \to 1 , $$
quindi la serie ha raggio $1$. Chiama $B(z)$ la sua somma. Poiché $(n + 1) \binom{a}{n+1} = (a - n) \binom{a}{n}$, il coefficiente di $z^n$ in $(1 + z) B'(z)$ è
$$ (n + 1) \binom{a}{n+1} + n \binom{a}{n} = a \binom{a}{n} , $$
e $(1 + z) B' = a B$ sul disco. La potenza principale $P(z) = (1 + z)^a$ è olomorfa e non nulla sul disco, con $(1 + z) P' = a P$. Allora
$$ \left( \frac{B}{P} \right)' = \frac{B' P - B P'}{P^2} = \frac{1}{P} \left( B' - \frac{a B}{1 + z} \right) = 0 , $$
quindi $B/P$ è costante sul disco (@thm:hol-zero-derivative). In $z = 0$ sia $B$ sia $P$ valgono $1$, quindi $B = P$.
:::

::: lean prop:cps-binomial
:::

Per $a = 1/2$ la proposizione dà la serie della radice quadrata principale,
$$ \sqrt{1 + z} = 1 + \frac{z}{2} - \frac{z^2}{8} + \frac{z^3}{16} - \frac{5 z^4}{128} + \cdots , \qquad |z| < 1 . $$

::: check chk:cps-powers
1. Calcola il valore principale di $2^i$, e tutti i valori di $1^{1/4}$.
2. Dimostra che $|z^a| = |z|^{\operatorname{Re} a} e^{-\operatorname{Im} a \operatorname{Arg} z}$ per la potenza principale.
3. Trova i primi tre termini della serie di $(1 + z)^i$.
:::
