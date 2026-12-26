---
title: La costruzione di Kronecker
source: content/A5-galois-theory/02-splitting-fields/02-splf-kronecker.md
source_hash: "10edc073"
translator: agent
reviewed_by: ""
---

Su $\mathbb{Q}$ le radici di un polinomio vivono già in $\mathbb{C}$, e basta scegliere un sottocampo. Su $\mathbb{F}_2$, o su un campo astratto $K$, non c'è un $\mathbb{C}$ in cui cercare. La costruzione di Kronecker produce una radice quando nessuna è a portata di mano. L'abbiamo dimostrato in A4 (@cor:rquo-root-exists). Sia $f \in K[x]$ di grado almeno 1, e sia $p$ un fattore irriducibile di $f$. Allora $K[x]/(p)$ è un campo che contiene $K$, e la classe di $x$ è una radice di $f$ in esso. Il suo grado su $K$ è $\deg p \le \deg f$.

Per ottenere tutte le radici, ripeti la costruzione. Aggiungi una radice $\alpha_1$. Su $K(\alpha_1)$, per il teorema del fattore $f$ è divisibile per $x - \alpha_1$, e il quoziente ha un grado in meno. Aggiungi una radice del quoziente, e continua. La @fig:splf-kronecker mostra la catena di campi.

::: figure fig:splf-kronecker (La costruzione di Kronecker per un polinomio $f$ di grado $n$) {fig=a5-splf-kronecker width=0.95}
Ogni passo aggiunge una radice di ciò che resta di $f$. Al passo da $K_{i-1}$ a $K_i = K_{i-1}(\alpha_i)$ il polinomio rimasto ha grado $n - i + 1$, quindi il passo ha grado al più $n - i + 1$. Il prodotto dei gradi è al più $n!$.
:::

::: theorem thm:splf-existence (Esistenza di un campo con tutte le radici)
Sia $f \in K[x]$ di grado $n \geq 1$. Esiste un'estensione $L/K$ tale che $f$ si spezza su $L$ come $f = c(x - \alpha_1) \cdots (x - \alpha_n)$ e $L = K(\alpha_1, \dots, \alpha_n)$. Per ogni $L$ di questo tipo, $[L : K] \le n!$.
:::

::: proof
Per induzione su $n$. Per $n = 1$, $f = c(x - \alpha_1)$ con $\alpha_1 \in K$, e $L = K$ funziona. Sia $n \geq 2$. Per il @cor:rquo-root-exists, esiste un'estensione $K_1 = K(\alpha_1)$ in cui $f$ ha una radice $\alpha_1$, con $[K_1 : K] \le n$. Per il teorema del fattore, $f = (x - \alpha_1)g$ con $g \in K_1[x]$ di grado $n - 1$. Per induzione, applicata a $g$ su $K_1$, esiste un'estensione $L = K_1(\alpha_2, \dots, \alpha_n)$ su cui $g$ si spezza come $c(x - \alpha_2) \cdots (x - \alpha_n)$. Allora $f$ si spezza su $L$, e $L = K(\alpha_1, \dots, \alpha_n)$.

Per la limitazione, sia $L = K(\alpha_1, \dots, \alpha_n)$ un campo qualsiasi di questo tipo, e sia $K_i = K(\alpha_1, \dots, \alpha_i)$. Su $K_{i-1}$, il polinomio $f_i = f/(c(x - \alpha_1) \cdots (x - \alpha_{i-1}))$ ha grado $n - i + 1$ e la radice $\alpha_i$. Quindi $[K_i : K_{i-1}] = \deg m_{\alpha_i, K_{i-1}} \le n - i + 1$. Per la legge della torre (@thm:fld-tower),
$$ [L : K] = \prod_{i=1}^{n} [K_i : K_{i-1}] \le n(n-1)\cdots 1 = n! . $$
:::

::: lean thm:splf-existence
:::

La dimostrazione non richiede un campo in cui le radici esistano già. Ciascun $K_i$ è un anello quoziente di un anello di polinomi su $K_{i-1}$, quindi la costruzione funziona sia su $\mathbb{Q}$, sia su $\mathbb{F}_p$, sia su $\mathbb{F}_p(t)$.

::: example ex:splf-kronecker-cbrt2 (La costruzione di Kronecker per x³ − 2)
Su $\mathbb{Q}$, il polinomio $x^3 - 2$ è irriducibile, quindi il primo passo è $K_1 = \mathbb{Q}[x]/(x^3 - 2)$, di grado 3. Chiama $t$ la classe di $x$ in esso. Su $K_1$,
$$ x^3 - 2 = (x - t)(x^2 + tx + t^2) . $$
Il campo $K_1$ è isomorfo a $\mathbb{Q}(\sqrt[3]{2}) \subset \mathbb{R}$ tramite $t \mapsto \sqrt[3]{2}$, e nella @sec:splf-roots abbiamo visto che lì il fattore di secondo grado non ha radici. Quindi è irriducibile su $K_1$, e $K_2 = K_1[x]/(x^2 + tx + t^2)$ ha grado 2 su $K_1$. In $K_2$ il polinomio di secondo grado si spezza, quindi $K_3 = K_2$. I gradi sono $3 \cdot 2 \cdot 1 = 6 = 3!$, e la limitazione del teorema è raggiunta.
:::

::: example ex:splf-kronecker-f2 (La costruzione di Kronecker su F₂)
Su $\mathbb{F}_2$, il polinomio $x^2 + x + 1$ è irriducibile. Il primo passo dà $\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$, con la classe $\alpha$ di $x$. Allora $x^2 + x + 1 = (x - \alpha)(x - \alpha - 1)$, quindi il secondo passo ha grado 1, e $[L : \mathbb{F}_2] = 2 = 2!$. Per $x^3 + x + 1$ su $\mathbb{F}_2$ il primo passo ha grado 3 e il secondo ha grado 1: se $\beta$ è una radice, lo sono anche $\beta^2$ e $\beta^4 = \beta^2 + \beta$. Quindi la limitazione $3! = 6$ è lontana dall'essere raggiunta. Il Capitolo 5 spiega perché: su un campo finito una radice ne dà sempre tutte le altre.
:::

::: pitfall pit:splf-factor-first (Aggiungi una radice di un fattore irriducibile)
L'anello $K[x]/(f)$ è un campo solo quando $f$ è irriducibile. Per $f = (x^2 - 2)(x^2 - 3)$, l'anello $\mathbb{Q}[x]/(f)$ ha divisori dello zero: le classi di $x^2 - 2$ e $x^2 - 3$ sono non nulle e il loro prodotto è zero. La costruzione di Kronecker sceglie prima un fattore irriducibile $p$ di $f$, e poi forma $K[x]/(p)$.
:::

::: check chk:splf-kronecker
1. Verifica che $\beta^2$ sia una radice di $x^3 + x + 1$ su $\mathbb{F}_2$ ogni volta che lo è $\beta$, usando $(a + b)^2 = a^2 + b^2$.
2. Quali sono i gradi possibili $[K_1 : K]$ del primo passo della costruzione di Kronecker per $f = (x^2 - 2)(x^3 - 2)$ su $\mathbb{Q}$?
3. Dai un polinomio di grado 4 su $\mathbb{Q}$ la cui costruzione abbia tutti i passi di grado 1.
:::
