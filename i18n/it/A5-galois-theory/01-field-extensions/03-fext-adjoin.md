---
title: Aggiunta di elementi
source: content/A5-galois-theory/01-field-extensions/03-fext-adjoin.md
source_hash: "85a910e1"
translator: agent
reviewed_by: ""
---

La notazione $\mathbb{Q}(\sqrt 2, \sqrt 3)$ della @sec:fext-examples nomina un campo tramite gli elementi che lo generano. Il campo $\mathbb{Q}(\sqrt 2 + \sqrt 3)$ è più piccolo? Contiene $\sqrt 2 + \sqrt 3$, ma a prima vista non contiene né $\sqrt 2$ né $\sqrt 3$. Questa sezione definisce il campo generato da un insieme di elementi e mostra che i due campi sono uguali.

## Il campo generato da un insieme

::: definition def:fext-adjoin (Aggiunta di elementi)
Sia $L/K$ un'estensione e sia $S \subseteq L$. Il campo $K(S)$ è l'intersezione di tutti i sottocampi di $L$ che contengono $K$ e $S$. Per $S = \{\alpha_1, \dots, \alpha_n\}$ scriviamo $K(\alpha_1, \dots, \alpha_n)$ e diciamo che $K(S)$ si ottiene aggiungendo $S$ a $K$. Un'estensione $L/K$ è un'**estensione semplice** quando $L = K(\alpha)$ per un elemento $\alpha$.
:::

::: lean def:fext-adjoin
:::

Per la @sec:fext-extensions un'intersezione di sottocampi è un sottocampo. Quindi $K(S)$ è il più piccolo sottocampo di $L$ che contiene $K$ e $S$: è uno dei campi nell'intersezione e sta in ciascuno di essi. Il campo dipende da $L$ solo attraverso gli elementi di $S$: se $L \subseteq L'$, allora $K(S)$ è lo stesso in $L$ e in $L'$, per la @prop:fext-adjoin-quotients qui sotto.

Accanto a $K(S)$ c'è l'anello $K[S]$, il più piccolo sottoanello di $L$ che contiene $K$ e $S$. Per un elemento, $K[\alpha]$ è l'insieme dei valori $f(\alpha)$ dei polinomi $f \in K[x]$. La proposizione seguente descrive $K(S)$ nello stesso modo.

::: proposition prop:fext-adjoin-quotients (Gli elementi di K(S))
Sia $L/K$ un'estensione e siano $\alpha_1, \dots, \alpha_n \in L$.

1. $K(\alpha_1, \dots, \alpha_n)$ è l'insieme dei quozienti $f(\alpha_1, \dots, \alpha_n)/g(\alpha_1, \dots, \alpha_n)$ con $f, g \in K[x_1, \dots, x_n]$ e $g(\alpha_1, \dots, \alpha_n) \neq 0$.
2. $K(\alpha_1, \dots, \alpha_n) = K(\alpha_1, \dots, \alpha_{n-1})(\alpha_n)$.
3. Per ogni $S \subseteq L$, $K(S)$ è l'unione dei campi $K(T)$ per i sottoinsiemi finiti $T$ di $S$.
:::

::: proof
1. Sia $Q$ l'insieme dei quozienti. Ogni sottocampo che contiene $K$ e gli $\alpha_i$ contiene i valori $f(\alpha_1, \dots, \alpha_n)$ e i loro quozienti, quindi contiene $Q$. Inoltre $Q$ è un sottocampo: le regole $f/g + f'/g' = (fg' + f'g)/(gg')$ e $(f/g)(f'/g') = (ff')/(gg')$ conservano la forma, e $(f/g)^{-1} = g/f$ quando $f(\alpha_1, \dots, \alpha_n) \neq 0$. Contiene $K$ e ogni $\alpha_i$. Quindi $Q$ è il più piccolo sottocampo di questo tipo, cioè $K(\alpha_1, \dots, \alpha_n)$.
2. Entrambi i membri sono sottocampi che contengono $K$ e $\alpha_1, \dots, \alpha_n$, e quello di sinistra è il più piccolo, quindi è contenuto in quello di destra. Il membro di destra è il più piccolo sottocampo che contiene $K(\alpha_1, \dots, \alpha_{n-1})$ e $\alpha_n$. Quello di sinistra li contiene entrambi, quindi contiene quello di destra.
3. Ogni $K(T)$ sta in $K(S)$. L'unione $U$ dei $K(T)$ è un sottocampo, poiché due elementi qualsiasi di $U$ stanno in un comune $K(T \cup T')$. Contiene $K$ e $S$, quindi $U = K(S)$.
:::

::: lean prop:fext-adjoin-quotients
:::

Il punto 2 dice che si possono aggiungere elementi uno alla volta, in qualsiasi ordine. Quindi $\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2)(\sqrt 3)$ è il campo della @sec:fext-examples: un campo formato dai numeri $u + v\sqrt 3$ con $u, v \in \mathbb{Q}(\sqrt 2)$, che contiene $\mathbb{Q}(\sqrt 2)$ e $\sqrt 3$ e sta in ogni sottocampo che li contiene. Allo stesso modo $\mathbb{Q}(\sqrt[3]{2})$ è il campo dei numeri $a + b\sqrt[3]{2} + c\sqrt[3]{4}$, e $\mathbb{F}_2(\alpha) = \mathbb{F}_4$.

## Un campo con due generatori o con uno solo

::: proposition prop:fext-sqrt2-sqrt3 (Un generatore per due radici quadrate)
$\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2 + \sqrt 3)$. In particolare $\mathbb{Q}(\sqrt 2, \sqrt 3)/\mathbb{Q}$ è un'estensione semplice.
:::

::: proof
Sia $\theta = \sqrt 2 + \sqrt 3$. Poiché $\theta \in \mathbb{Q}(\sqrt 2, \sqrt 3)$, il campo $\mathbb{Q}(\theta)$ sta in $\mathbb{Q}(\sqrt 2, \sqrt 3)$. Per l'altra inclusione scriviamo $\sqrt 2$ e $\sqrt 3$ come polinomi in $\theta$. Espandiamo il cubo:
$$ \theta^3 = 2\sqrt 2 + 3 \cdot 2 \cdot \sqrt 3 + 3 \cdot \sqrt 2 \cdot 3 + 3\sqrt 3 = 11\sqrt 2 + 9\sqrt 3 . $$
Quindi $\theta^3 - 9\theta = 2\sqrt 2$ e $11\theta - \theta^3 = 2\sqrt 3$, cioè
$$ \sqrt 2 = \frac{\theta^3 - 9\theta}{2}, \qquad \sqrt 3 = \frac{11\theta - \theta^3}{2} . $$ {#eq:fext-sqrt2-from-theta}
Entrambi stanno in $\mathbb{Q}(\theta)$, quindi $\mathbb{Q}(\sqrt 2, \sqrt 3) \subseteq \mathbb{Q}(\theta)$.
:::

::: lean prop:fext-sqrt2-sqrt3
:::

L'idea della dimostrazione funziona in molti casi. Le potenze di $\theta$ sono vettori nello spazio $\mathbb{Q}(\sqrt 2, \sqrt 3)$ di dimensione 4. Quando $1, \theta, \theta^2, \theta^3$ sono linearmente indipendenti, generano lo spazio e ogni elemento è un polinomio in $\theta$. La @sec:fext-finite-algebraic trasforma quest'idea in un programma. Il Capitolo 4 dimostra il teorema dell'elemento primitivo: in caratteristica 0 ogni estensione finita è semplice. Per esempio il programma della @sec:fext-finite-algebraic mostra che $\mathbb{Q}(\sqrt[3]{2}, \omega) = \mathbb{Q}(\sqrt[3]{2} + \omega)$.

::: example ex:fext-not-generator (Un elemento che non genera)
In $\mathbb{Q}(\sqrt 2, \sqrt 3)$, l'elemento $\sqrt 6$ non genera il campo: $\mathbb{Q}(\sqrt 6)$ è l'insieme dei $a + b\sqrt 6$ e non contiene $\sqrt 2$ (@exr:fext-sqrt6-sqrt3). Lo stesso vale per l'elemento $\sqrt 2 \cdot \sqrt 3 + 1$. Un elemento genera il campo esattamente quando le sue potenze $1, \theta, \theta^2, \theta^3$ sono linearmente indipendenti su $\mathbb{Q}$. Per $\theta = \sqrt 6$ non lo sono, poiché $\theta^2 = 6$.
:::

## Aggiunta di un elemento trascendente

Alcuni elementi generano un campo che non è uno spazio vettoriale di dimensione finita. In $\mathbb{R}$, il campo $\mathbb{Q}(\pi)$ è l'insieme dei quozienti $f(\pi)/g(\pi)$ di polinomi a coefficienti razionali. Nel 1882 Lindemann dimostrò che $\pi$ non è radice di un polinomio non nullo a coefficienti razionali [@lindemann1882]. Quindi le potenze $1, \pi, \pi^2, \dots$ sono linearmente indipendenti su $\mathbb{Q}$ e $[\mathbb{Q}(\pi) : \mathbb{Q}] = \infty$. L'anello $\mathbb{Q}[\pi]$ dei polinomi in $\pi$ non è un campo, poiché $1/\pi$ non è un polinomio in $\pi$ (@exr:fext-pi-ring). La @sec:fext-algebraic mostra che $\mathbb{Q}(\pi)$ è una copia del campo $\mathbb{Q}(x)$ delle funzioni razionali.

::: pitfall pit:fext-two-generators (Due generatori non raddoppiano necessariamente il grado)
A volte un secondo elemento non aggiunge nulla. $\mathbb{Q}(\sqrt 2, \sqrt 8) = \mathbb{Q}(\sqrt 2)$, poiché $\sqrt 8 = 2\sqrt 2$, e ha grado 2, non 4. Allo stesso modo $\mathbb{Q}(\sqrt[3]{2}, \sqrt[3]{4}) = \mathbb{Q}(\sqrt[3]{2})$. Controlla sempre se un nuovo generatore sta già nel campo.
:::

::: check chk:fext-adjoin
1. Dimostra che $\mathbb{Q}(\sqrt 2, \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 6)$.
2. Il campo $\mathbb{Q}(\sqrt 2 - \sqrt 3)$ è uguale a $\mathbb{Q}(\sqrt 2, \sqrt 3)$?
3. Che cos'è $\mathbb{R}(i)$ dentro $\mathbb{C}$?
:::
