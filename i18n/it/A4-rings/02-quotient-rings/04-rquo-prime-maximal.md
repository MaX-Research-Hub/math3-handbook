---
title: Ideali primi e ideali massimali
source: content/A4-rings/02-quotient-rings/04-rquo-prime-maximal.md
source_hash: "f063a3a5"
translator: agent
reviewed_by: ""
---

Da qui fino alla fine del capitolo, tutti gli anelli sono [[commutative-ring|commutativi]]. Ci chiediamo che tipo di anello sia un quoziente. Due risposte sono più importanti delle altre: un quoziente senza divisori dello zero, e un quoziente che è un campo. In entrambi i casi è una proprietà dell'ideale a decidere la risposta.

Un anello commutativo $R$ è un dominio d'integrità se $1 \neq 0$ in $R$ e $ab = 0$ implica $a = 0$ oppure $b = 0$. Quindi un dominio d'integrità è un anello commutativo con $1 \neq 0$ e senza [[zero-divisor|divisori dello zero]]. Gli anelli $\mathbb{Z}$, $\mathbb{Z}[i]$ e $F[x]$ su un campo $F$ sono domini d'integrità, e ogni campo è un dominio d'integrità: se $ab = 0$ e $a \neq 0$, allora $b = a^{-1}ab = 0$. Il Capitolo 3 studia i domini d'integrità in dettaglio.

## Due tipi di ideali

::: definition def:rquo-prime-ideal (Ideale primo)
Un ideale $P$ di un anello commutativo $R$ è un **ideale primo** se $P \neq R$, e $ab \in P$ implica $a \in P$ oppure $b \in P$ per tutti gli $a$, $b$ in $R$.
:::

::: lean def:rquo-prime-ideal
:::

::: definition def:rquo-maximal-ideal (Ideale massimale)
Un ideale $M$ di un anello commutativo $R$ è un **ideale massimale** se $M \neq R$ e gli unici ideali $J$ con $M \subseteq J \subseteq R$ sono $J = M$ e $J = R$.
:::

::: lean def:rquo-maximal-ideal
:::

::: theorem thm:rquo-prime-maximal (Ideali primi e massimali tramite i loro quozienti)
Sia $I$ un ideale di un anello commutativo $R$.

1. $I$ è primo esattamente quando $R/I$ è un dominio d'integrità.
2. $I$ è massimale esattamente quando $R/I$ è un campo.
:::

::: proof
1. In $R/I$ si ha $\bar 1 \neq \bar 0$ esattamente quando $1 \notin I$, cioè quando $I \neq R$. Una classe $\bar a$ è zero esattamente quando $a \in I$, e $\bar a \bar b = \overline{ab}$. Quindi la condizione «$\bar a \bar b = \bar 0$ implica $\bar a = \bar 0$ oppure $\bar b = \bar 0$» è la condizione «$ab \in I$ implica $a \in I$ oppure $b \in I$».
2. Per il @thm:rquo-correspondence gli ideali di $R/I$ corrispondono agli ideali di $R$ che contengono $I$. L'ideale $I$ stesso corrisponde all'ideale nullo, e $R$ corrisponde a tutto $R/I$. Quindi $I$ è massimale esattamente quando $R/I \neq \{\bar 0\}$ e $R/I$ non ha ideali diversi da $\{\bar 0\}$ e $R/I$. Per il @thm:rng-field-ideals questo accade esattamente quando $R/I$ è un campo.
:::

::: lean thm:rquo-prime-maximal
:::

L'@exr:rquo-prime-maximal-proof chiede una seconda dimostrazione del punto 2 con gli elementi al posto del teorema di corrispondenza.

::: proposition prop:rquo-maximal-is-prime (Gli ideali massimali sono primi)
In un anello commutativo ogni ideale massimale è primo.
:::

::: proof
Se $M$ è massimale, allora $R/M$ è un campo, quindi è un dominio d'integrità, e $M$ è primo per il @thm:rquo-prime-maximal.
:::

::: lean prop:rquo-maximal-is-prime
:::

::: corollary cor:rquo-zn-field (Quando gli interi modulo n formano un campo)
Sia $n \geq 2$. L'anello $\mathbb{Z}/n$ è un campo esattamente quando è un dominio d'integrità, esattamente quando $n$ è primo.
:::

::: proof
Per $n$ primo, $n\mathbb{Z}$ è massimale, quindi $\mathbb{Z}/n$ è un campo. Per $n = ab$ con $1 < a, b < n$, le classi $\bar a$ e $\bar b$ non sono zero ma $\bar a \bar b = \bar 0$, quindi $\mathbb{Z}/n$ non è un dominio d'integrità.
:::

::: lean cor:rquo-zn-field
:::

## Gli ideali primi degli interi

Gli ideali di $\mathbb{Z}$ sono gli insiemi $n\mathbb{Z}$ con $n \geq 0$. L'ideale $\{0\}$ è primo, poiché $\mathbb{Z}/\{0\} \cong \mathbb{Z}$ è un dominio d'integrità, ma non è massimale, poiché $\{0\} \subsetneq 2\mathbb{Z} \subsetneq \mathbb{Z}$. L'ideale $\mathbb{Z}$ non è nessuno dei due. Per $n \geq 2$ l'ideale $n\mathbb{Z}$ è primo esattamente quando è massimale, esattamente quando $n$ è primo. Quindi gli ideali primi di $\mathbb{Z}$ sono $(0)$ e gli ideali $(p)$, e gli ideali massimali sono gli ideali $(p)$ (@fig:rquo-spec-z).

::: figure fig:rquo-spec-z {fig=a4-rquo-spec-z width=0.9}
Gli ideali primi di $\mathbb{Z}$. L'ideale $(0)$ è in alto, e gli ideali massimali $(2), (3), (5), \dots, (19)$ sono nella riga in basso. Una linea unisce $(0)$ a ogni $(p)$, poiché $(0) \subseteq (p)$. Nessuna linea unisce due ideali $(p)$ e $(q)$.
:::

## Primi ma non massimali

In $\mathbb{Z}$ l'unico ideale primo che non è massimale è $(0)$. In anelli più grandi ce ne sono di più.

::: example ex:rquo-zx-chain (Una catena di ideali primi in $\mathbb{Z}[x]$)
La valutazione in $0$ manda $\mathbb{Z}[x]$ su $\mathbb{Z}$, e il suo nucleo è $(x)$: un polinomio con termine noto $0$ è $x$ moltiplicato per un polinomio. Quindi $\mathbb{Z}[x]/(x) \cong \mathbb{Z}$. Questo è un dominio d'integrità ma non un campo, quindi $(x)$ è primo ma non massimale.

Sia ora $\varphi : \mathbb{Z}[x] \to \mathbb{F}_2$ definita da $\varphi(f) = \overline{f(0)}$, la valutazione in $0$ seguita dalla riduzione modulo 2. È suriettiva, e il suo nucleo è l'insieme dei $f$ con termine noto pari. Ognuno di questi $f$ è $f(0) + xg$ con $f(0) = 2k$, quindi appartiene all'ideale $(2, x)$. Viceversa, $2$ e $x$ appartengono al nucleo. Quindi $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$, e $(2, x)$ è massimale.

L'anello $\mathbb{Z}[x]$ è un dominio d'integrità, quindi anche $(0)$ è primo. Questo dà una catena di tre ideali primi,
$$ (0) \subsetneq (x) \subsetneq (2, x), $$
con i quozienti $\mathbb{Z}[x]$, $\mathbb{Z}$ e $\mathbb{F}_2$ (@fig:rquo-prime-chain). L'@exr:rquo-2x-not-principal mostra che $(2, x)$ non è un [[principal-ideal|ideale principale]].
:::

::: figure fig:rquo-prime-chain {fig=a4-rquo-prime-chain width=0.9}
A sinistra: la catena di ideali primi $(0) \subset (x) \subset (2, x)$ di $\mathbb{Z}[x]$. A destra: il quoziente per ciascun ideale, che è $\mathbb{Z}[x]$, $\mathbb{Z}$ e $\mathbb{F}_2$. Solo l'ultimo quoziente è un campo, quindi solo $(2, x)$ è massimale.
:::

Su un campo $F$, l'ideale $(x - a)$ di $F[x]$ è massimale per l'@ex:rquo-evaluation, e la @sec:rquo-adjoin trova tutti gli ideali massimali di $F[x]$.

## Controimmagini

Per la @prop:rquo-image-preimage la controimmagine di un ideale è un ideale. La controimmagine di un ideale primo è un ideale primo (@exr:rquo-preimage-prime). La controimmagine di un ideale massimale non è necessariamente massimale: l'inclusione $\mathbb{Z} \to \mathbb{Q}$ riporta l'ideale massimale $(0)$ del campo $\mathbb{Q}$ in $(0)$, che non è massimale in $\mathbb{Z}$.

::: pitfall pit:rquo-whole-ring (L'anello intero non è primo)
Le definizioni richiedono $P \neq R$ e $M \neq R$. Senza questa regola l'anello nullo $R/R$ varrebbe come dominio d'integrità e come campo, e i teoremi non varrebbero. La regola è coerente con la convenzione che 1 non è un numero primo. Allo stesso modo, $(0)$ è primo solo in un dominio d'integrità: in $\mathbb{Z}/6$ si ha $\bar 2 \cdot \bar 3 = \bar 0$, quindi $(\bar 0)$ non è primo.
:::

::: check chk:rquo-prime-maximal
1. Quali degli ideali $(4)$, $(7)$ e $(0)$ di $\mathbb{Z}$ sono primi? Quali sono massimali?
2. $(x)$ è massimale in $\mathbb{Q}[x]$? È massimale in $\mathbb{Z}[x]$?
3. Trova gli ideali primi di $\mathbb{Z}/12$.
4. $(3, x)$ è massimale in $\mathbb{Z}[x]$?
:::
