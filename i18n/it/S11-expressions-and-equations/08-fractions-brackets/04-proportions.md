---
title: Proporzioni
source: content/S11-expressions-and-equations/08-fractions-brackets/04-proportions.md
source_hash: "1104c11a"
translator: agent
reviewed_by: ""
---

Una foto è larga 3 cm e alta 2 cm. La ingrandisci conservando la forma, e la nuova foto è larga 9 cm. Quanto è alta? La @fig:fra-ratios mostra rettangoli della stessa forma. In ognuno di essi l'altezza divisa per la larghezza dà lo stesso numero, $\frac{2}{3}$. I loro vertici opposti all'origine stanno su una retta che passa per l'origine.

::: figure fig:fra-ratios {fig=s11-fra-ratios width=0.55}
I rettangoli $3$ per $2$, $6$ per $4$ e $9$ per $6$ hanno la stessa forma. Per ognuno, l'altezza divisa per la larghezza è $\frac{2}{3} = \frac{4}{6} = \frac{6}{9}$, e il vertice opposto sta sulla retta tratteggiata.
:::

Se $x$ è la nuova altezza, la stessa forma dà l'equazione $\frac{x}{9} = \frac{2}{3}$. Un'equazione che dice che due frazioni sono uguali è una [proporzione]{.idx}. Moltiplica entrambi i membri per 9: $x = \frac{18}{3} = 6$. La nuova foto è alta 6 cm.

## Moltiplicazione in croce

Nella proporzione $\frac{4}{6} = \frac{10}{15}$, moltiplica ogni numeratore per il denominatore dell'altra frazione: $4 \cdot 15 = 60$ e $6 \cdot 10 = 60$. I due prodotti sono uguali. La @fig:fra-cross mostra i due prodotti come due frecce che si incrociano.

::: figure fig:fra-cross {fig=s11-fra-cross width=0.8}
(a) In $\frac{4}{6} = \frac{10}{15}$, moltiplica lungo ogni freccia: $4 \cdot 15 = 60$ e $6 \cdot 10 = 60$. (b) La stessa regola con le lettere: $\frac{a}{b} = \frac{c}{d}$ dà $ad = bc$.
:::

::: definition def:fra-cross (Moltiplicazione in croce) {lean="none: a name for a step; the fact behind it is the proposition below"}
In una proporzione $\frac{a}{b} = \frac{c}{d}$, **moltiplicare in croce** significa sostituire la proporzione con l'equazione $ad = bc$. Questo passo è la **moltiplicazione in croce**.
:::

Il passo è lecito grazie alla proposizione che segue.

::: proposition prop:fra-cross (Moltiplicazione in croce)
Siano $a$, $b$, $c$ e $d$ numeri con $b \ne 0$ e $d \ne 0$. Allora $\frac{a}{b} = \frac{c}{d}$ è vero esattamente quando $ad = bc$ è vero.
:::

::: proof
Supponiamo che $\frac{a}{b} = \frac{c}{d}$. Moltiplichiamo entrambi i membri per $bd$. A sinistra, $\frac{a}{b} \cdot bd = ad$, perché $b$ si semplifica. A destra, $\frac{c}{d} \cdot bd = bc$, perché $d$ si semplifica. Quindi $ad = bc$. Ora supponiamo che $ad = bc$. Il numero $bd$ non è 0, perché $b \ne 0$ e $d \ne 0$. Dividiamo entrambi i membri per $bd$. A sinistra otteniamo $\frac{ad}{bd} = \frac{a}{b}$, e a destra $\frac{bc}{bd} = \frac{c}{d}$. Quindi $\frac{a}{b} = \frac{c}{d}$.
:::

::: lean prop:fra-cross
:::

Così la moltiplicazione in croce dà un'[[equivalent-equations|equazione equivalente]]. Equivale a eliminare i denominatori con il multiplo comune $bd$.

::: example ex:fra-syrup (Una ricetta)
Per una bevanda si usano 2 tazze di sciroppo ogni 5 tazze d'acqua. Quanto sciroppo serve per 20 tazze d'acqua? Il rapporto tra sciroppo e acqua resta lo stesso, quindi $\frac{x}{20} = \frac{2}{5}$.

$$
\begin{aligned} \frac{x}{20} &= \frac{2}{5} && \text{la proporzione} \\ 5x &= 40 && \text{moltiplicazione in croce: } x \cdot 5 = 20 \cdot 2 \\ x &= 8 && \text{dividi per } 5 \end{aligned}
$$

Verifica: $\frac{8}{20} = \frac{2}{5}$, perché entrambi valgono $0.4$. Quindi servono 8 tazze di sciroppo.
:::

La lettera può anche stare al denominatore. Allora alcuni numeri non sono ammessi, perché un denominatore non deve essere 0.

::: example ex:fra-letter-below (La lettera al denominatore)
Risolvi $\frac{3}{x + 1} = \frac{2}{x}$. I denominatori $x + 1$ e $x$ non devono essere 0, quindi $x \ne -1$ e $x \ne 0$.

$$
\begin{aligned} \frac{3}{x + 1} &= \frac{2}{x} && \text{la proporzione} \\ 3x &= 2(x + 1) && \text{moltiplicazione in croce} \\ 3x &= 2x + 2 && \text{sviluppa} \\ x &= 2 && \text{togli } 2x \end{aligned}
$$

Il numero 2 è ammesso. Verifica: $\frac{3}{2 + 1} = 1$ e $\frac{2}{2} = 1$.
:::

::: pitfall pit:fra-not-proportion (Si moltiplica in croce solo se una frazione è uguale a un'altra frazione)
L'equazione $\frac{x}{2} + 1 = \frac{x}{3}$ non è una proporzione: il primo membro è una somma. Se moltiplichi in croce le parti che vedi, ottieni $3(x + 1) = 2x$, quindi $x = -3$. Verifica: $\frac{-3}{2} + 1 = -\frac{1}{2}$, ma $\frac{-3}{3} = -1$. La risposta è sbagliata. Elimina i denominatori con 6: $3x + 6 = 2x$, quindi $x = -6$. Verifica: $-3 + 1 = -2$ e $\frac{-6}{3} = -2$.
:::

Prima di moltiplicare in croce, guarda ogni membro. Ogni membro deve essere una sola frazione. Se un membro è una somma, scrivilo prima come un'unica frazione, oppure elimina i denominatori dell'intera equazione.

::: check chk:fra-prop
1. Risolvi $\frac{x}{15} = \frac{4}{6}$.
2. Risolvi $\frac{4}{x - 2} = \frac{6}{x}$. Quali valori non può avere $x$?
3. Puoi moltiplicare in croce in $\frac{x}{4} = \frac{3}{2} + 1$? Risolvi l'equazione.
:::
