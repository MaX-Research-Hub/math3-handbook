---
title: Campi algebricamente chiusi
source: content/A5-galois-theory/11-algebraic-closure/01-aclo-closed.md
source_hash: "1bc99373"
translator: agent
reviewed_by: ""
---

Su $\mathbb{C}$ ogni polinomio ha una radice, per il teorema fondamentale dell'algebra. Questa sezione dà un nome a questa proprietà, ne presenta quattro forme e dimostra che ce l'hanno anche i numeri algebrici.

## Quattro condizioni equivalenti

::: definition def:aclo-closed (Campo algebricamente chiuso)
Un campo $F$ è un **campo algebricamente chiuso** quando ogni polinomio in $F[x]$ di grado almeno 1 ha una radice in $F$.
:::

::: lean def:aclo-closed
:::

::: theorem thm:aclo-closed-equiv (Quattro forme di chiusura algebrica)
Per un campo $F$ le seguenti condizioni sono equivalenti.

1. Ogni polinomio in $F[x]$ di grado almeno 1 ha una radice in $F$.
2. Ogni polinomio in $F[x]$ di grado almeno 1 è una costante per un prodotto di fattori lineari in $F[x]$.
3. I polinomi irriducibili in $F[x]$ sono esattamente i polinomi di grado 1.
4. Se $E/F$ è un'estensione algebrica, allora $E = F$.
:::

::: proof
(1) implica (2). Procediamo per induzione sul grado $n$ di $f$. Per $n = 1$ il polinomio $f$ è lineare. Per $n \geq 2$, $f$ ha una radice $a \in F$ per (1), quindi $f = (x - a)g$ con $\deg g = n - 1$. Per induzione $g$ è un prodotto di fattori lineari, e lo è anche $f$.

(2) implica (3). Un polinomio di grado 1 è irriducibile. Un polinomio di grado almeno 2 è una costante per almeno due fattori lineari, quindi non è irriducibile.

(3) implica (4). Sia $\alpha \in E$ e sia $m$ il suo polinomio minimo su $F$. Allora $m$ è irriducibile, quindi ha grado 1 per (3). Dunque $m = x - \alpha$ e $\alpha \in F$.

(4) implica (1). Sia $f$ di grado almeno 1 e sia $p$ un fattore irriducibile di $f$. Allora $E = F[x]/(p)$ è un campo, ed è un'estensione finita di $F$ di grado $\deg p$, per il @thm:rquo-adjoin-root. Un'estensione finita è algebrica (@thm:fext-finite-algebraic), quindi $E = F$ per (4) e $\deg p = 1$. La radice di $p$ è una radice di $f$ in $F$.
:::

::: lean thm:aclo-closed-equiv
:::

La condizione (2) afferma che ogni polinomio si spezza su $F$ (@def:splf-splits). La condizione (4) afferma che ogni estensione finita di $F$ ha grado 1.

::: example ex:aclo-closed-examples (Quali campi sono algebricamente chiusi)
1. $\mathbb{C}$ è algebricamente chiuso. Questo è il teorema fondamentale dell'algebra (@thm:fta-fundamental), dimostrato nel Capitolo 6 come il @thm:ftgt-fta.
2. $\mathbb{R}$ non lo è, poiché $x^2 + 1$ non ha radici reali. Per la condizione (4) questo equivale a dire che $\mathbb{C}$ è un'estensione algebrica propria di $\mathbb{R}$.
3. $\mathbb{Q}$ non lo è, poiché $x^2 - 2$ non ha radici razionali.
4. $\mathbb{F}_p$ non lo è. Ogni $a \in \mathbb{F}_p$ soddisfa $a^p = a$, quindi $x^p - x + 1$ assume il valore 1 per ogni elemento di $\mathbb{F}_p$. Per $p = 3$ si ha $x^3 - x + 1$, con valori $1, 1, 1$ in $0, 1, 2$.
:::

Il punto 4 dell'esempio si estende a ogni campo finito $K$ (@exr:ffld-closure): il polinomio $1 + \prod_{a \in K}(x - a)$ assume il valore 1 in ogni elemento. Dunque un campo algebricamente chiuso è infinito.

## I numeri algebrici

Il campo $\overline{\mathbb{Q}}$ dei numeri algebrici è l'insieme dei numeri complessi che sono algebrici su $\mathbb{Q}$ (@ex:fext-algebraic-numbers). È molto più piccolo di $\mathbb{C}$ eppure è algebricamente chiuso, e la dimostrazione funziona all'interno di qualsiasi campo algebricamente chiuso.

::: proposition prop:aclo-qbar-closed (Gli elementi algebrici di un campo algebricamente chiuso)
Sia $L/K$ un'estensione con $L$ algebricamente chiuso e sia $K'$ l'insieme degli elementi di $L$ che sono algebrici su $K$. Allora $K'$ è un campo ed è algebricamente chiuso. In particolare $\overline{\mathbb{Q}}$ è algebricamente chiuso.
:::

::: proof
$K'$ è un campo intermedio di $L/K$ per il @thm:fext-algebraic-subfield. Sia $f \in K'[x]$ di grado almeno 1. Poiché $L$ è algebricamente chiuso, $f$ ha una radice $\alpha \in L$. L'elemento $\alpha$ è algebrico su $K'$, poiché $f(\alpha) = 0$, e ogni elemento di $K'$ è algebrico su $K$. Dunque $\alpha$ è algebrico su $K$ per il @thm:fext-algebraic-tower, e $\alpha \in K'$. Per l'ultima affermazione si prenda $K = \mathbb{Q}$ e $L = \mathbb{C}$.
:::

::: lean prop:aclo-qbar-closed
:::

La dimostrazione non indica come trovare un polinomio a coefficienti interi per la radice. Per la radice $\sqrt[4]{2}$ di $x^2 - \sqrt 2$ il polinomio è $x^4 - 2$, e in generale si moltiplica $f$ per i suoi coniugati su $\mathbb{Q}$, come nel Capitolo 1.

::: pitfall pit:aclo-real-algebraic (I numeri algebrici reali non bastano)
L'insieme $\overline{\mathbb{Q}} \cap \mathbb{R}$ dei numeri algebrici reali è un campo, ma non è algebricamente chiuso: $x^2 + 1$ non vi ha radici. La @prop:aclo-qbar-closed richiede un campo $L$ algebricamente chiuso, e $\mathbb{R}$ non lo è.
:::

I numeri algebrici non esauriscono $\mathbb{C}$. La @sec:aclo-countable mostra che $e$ e $\pi$ stanno fuori da $\overline{\mathbb{Q}}$ e che lo stesso vale, in un senso preciso, per quasi tutti i numeri complessi.

::: check chk:aclo-closed
1. Trova un polinomio di grado 2 su $\mathbb{F}_2$ senza radici in $\mathbb{F}_2$, e uno di grado 4 su $\mathbb{F}_5$ senza radici in $\mathbb{F}_5$.
2. Usa la condizione (3) del @thm:aclo-closed-equiv per dimostrare che gli unici polinomi irriducibili in $\mathbb{C}[x]$ sono quelli lineari, e trova un polinomio di secondo grado irriducibile in $\mathbb{R}[x]$.
3. Il numero $\alpha = \sqrt{1 + \sqrt[3]{2}}$ è una radice di $x^2 - (1 + \sqrt[3]{2})$. Trova un polinomio non nullo a coefficienti razionali che abbia $\alpha$ come radice.
:::
