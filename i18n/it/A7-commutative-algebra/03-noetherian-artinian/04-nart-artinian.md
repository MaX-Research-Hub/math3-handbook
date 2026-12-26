---
title: Anelli artiniani
source: content/A7-commutative-algebra/03-noetherian-artinian/04-nart-artinian.md
source_hash: "feb980d3"
translator: agent
reviewed_by: ""
---

A4 trovò i primi anelli artiniani: gli anelli finiti e le algebre di dimensione finita su un campo, come $k[x]/(f)$ (@prop:noeth-artinian-examples). Dimostrò anche che un dominio artiniano è un campo (@prop:noeth-artinian-domain). Questa sezione mostra che lo spettro di un anello artiniano è un insieme finito di punti chiusi.

::: proposition prop:nart-primes-maximal (I primi sono massimali)
In un anello artiniano ogni ideale primo è massimale. Quindi un anello artiniano non nullo ha dimensione $0$.
:::

::: proof
Sia $\mathfrak{p}$ un primo dell'anello artiniano $A$. Gli ideali di $A/\mathfrak{p}$ corrispondono agli ideali di $A$ che contengono $\mathfrak{p}$, quindi le catene decrescenti in $A/\mathfrak{p}$ si arrestano. Dunque $A/\mathfrak{p}$ è un dominio artiniano, quindi un campo per la @prop:noeth-artinian-domain, e $\mathfrak{p}$ è massimale. Una catena di primi $\mathfrak{p}_0 \subsetneq \mathfrak{p}_1$ farebbe di $\mathfrak{p}_0$ un ideale massimale dentro un ideale proprio, il che è impossibile. Quindi $\dim A = 0$ per la @def:prsp-krull-dimension.
:::

::: lean prop:nart-primes-maximal
:::

L'@exr:nart-primes-maximal dà una dimostrazione diretta, dalla catena $(x) \supseteq (x^2) \supseteq \cdots$ in $A/\mathfrak{p}$.

::: proposition prop:nart-finite-maximal (Gli ideali massimali sono in numero finito)
Un anello artiniano ha solo un numero finito di ideali massimali.
:::

::: proof
Consideriamo l'insieme di tutte le intersezioni finite $\mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$ di ideali massimali di $A$. Per la condizione di minimalità ha un elemento minimale $\mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$. Per ogni ideale massimale $\mathfrak{m}$, l'intersezione $\mathfrak{m} \cap \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$ sta nell'insieme e non è più piccola, quindi coincide con $\mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n$. Allora $\mathfrak{m} \supseteq \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_n \supseteq \mathfrak{m}_1 \mathfrak{m}_2 \cdots \mathfrak{m}_n$. Poiché $\mathfrak{m}$ è primo, contiene qualche $\mathfrak{m}_i$, e allora $\mathfrak{m} = \mathfrak{m}_i$.
:::

::: lean prop:nart-finite-maximal
:::

Poiché ogni primo è massimale, il radicale di Jacobson di un anello artiniano, cioè l'intersezione degli ideali massimali, coincide con l'intersezione di tutti i primi. Per il @thm:prsp-nilradical è il nilradicale. A6 dimostrò che è nilpotente (@thm:jrad-artinian-nilpotent). Registriamo i tre fatti.

::: corollary cor:nart-artinian-radical (Il radicale di un anello artiniano)
Sia $A$ un anello artiniano con ideali massimali $\mathfrak{m}_1, \dots, \mathfrak{m}_r$. Allora
$$ \operatorname{nil}(A) = \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_r , $$ {#eq:nart-radical}
questo ideale è nilpotente e $(\mathfrak{m}_1 \mathfrak{m}_2 \cdots \mathfrak{m}_r)^N = 0$ per un certo $N \ge 1$.
:::

::: proof
I primi due enunciati sono stati dimostrati sopra. Per il terzo, prendiamo $N$ con $\operatorname{nil}(A)^N = 0$ e usa $\mathfrak{m}_1 \cdots \mathfrak{m}_r \subseteq \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_r$.
:::

::: lean cor:nart-artinian-radical
:::

Quindi $\operatorname{Spec} A$ è un insieme finito $\{\mathfrak{m}_1, \dots, \mathfrak{m}_r\}$. Ogni punto è chiuso, poiché $V(\mathfrak{m}_i) = \{\mathfrak{m}_i\}$ per l'@eq:prsp-closure-point. In uno spazio finito i cui punti sono chiusi ogni sottoinsieme è chiuso, quindi la topologia è discreta.

::: example ex:nart-spec-eight (Un anello di dimensione $8$ su $\mathbb{Q}$)
Sia $A = \mathbb{Q}[x]/(f)$ con $f = x^3 (x - 1) (x^2 + 1)^2$, uno spazio vettoriale su $\mathbb{Q}$ di dimensione $8$. I primi di $A$ corrispondono ai primi di $\mathbb{Q}[x]$ che contengono $f$. Sono $(x)$, $(x - 1)$ e $(x^2 + 1)$, generati dai fattori irriducibili di $f$. I campi residui sono $\mathbb{Q}$, $\mathbb{Q}$ e $\mathbb{Q}(i)$. Il nilradicale è $(x (x - 1)(x^2 + 1))/(f)$, e il suo cubo è $0$, poiché $3$ è l'esponente più grande in $f$.
:::

La @fig:nart-spec-artinian disegna questo spettro. Sopra ogni punto c'è un numero, la lunghezza dell'anello locale in quel punto, che la @sec:nart-structure e la @sec:nart-local spiegano. Gli esponenti $3$, $1$, $2$ di $f$ riappaiono come queste lunghezze. Lo spettro da solo non le vede: è lo stesso per $\mathbb{Q}[x]/(x (x - 1)(x^2 + 1))$, un prodotto di tre campi.

::: figure fig:nart-spec-artinian {fig=a7-nart-spec-artinian width=0.9}
Lo spettro di $\mathbb{Q}[x]/(x^3 (x - 1)(x^2 + 1)^2)$: tre punti chiusi. La pila sopra un punto ha tanti pallini quant'è la lunghezza dell'anello locale in quel punto. Il punto più grande in $(x^2 + 1)$ indica il campo residuo $\mathbb{Q}(i)$ di grado $2$.
:::

La dimensione $0$ da sola non rende un anello artiniano. L'anello $A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ della @sec:nart-opening ha l'unico primo $(x_1, x_2, \dots)$, quindi la sua dimensione è $0$. Il suo nilradicale non è nilpotente (@sec:nart-noetherian), e il @cor:nart-artinian-radical mostra di nuovo che non è artiniano. Quello che gli manca è la condizione noetheriana.

::: check chk:nart-artinian
1. Trova gli ideali massimali e il nilradicale di $\mathbb{Z}/360$, e il più piccolo $N$ con $\operatorname{nil}^N = 0$.
2. Perché $\mathbb{Z}$ non è artiniano, per la @prop:nart-primes-maximal?
3. Trova lo spettro di $\mathbb{F}_2[x]/(x^4 - 1)$.
:::
