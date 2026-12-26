---
title: Anelli quoziente
source: content/A4-rings/02-quotient-rings/01-rquo-quotients.md
source_hash: "14ba4b43"
translator: agent
reviewed_by: ""
---

In questo capitolo un anello ha un $1$, come nel Capitolo 1, ma può non essere commutativo fino alla @sec:rquo-prime-maximal. Sia $I$ un [[ideal|ideale]] di un [[ring|anello]] $R$. Allora $I$ è un sottogruppo del gruppo abeliano $(R, +)$, e ogni sottogruppo di un gruppo abeliano è normale. Quindi A3 dà il [[quotient-group|gruppo quoziente]] $R/I$. I suoi elementi sono le classi laterali
$$ a + I = \{a + x : x \in I\}, $$
e la sua somma è $(a + I) + (b + I) = (a + b) + I$. Due classi laterali $a + I$ e $b + I$ sono uguali esattamente quando $a - b \in I$. Scriviamo anche $\bar a$ per $a + I$ quando l'ideale è chiaro, e chiamiamo $a$ un rappresentante della classe $\bar a$.

## Il prodotto di due classi

L'anello $R$ ha una seconda operazione, e vogliamo che le classi la ereditino. La regola naturale è
$$ (a + I)(b + I) = ab + I . $$ {#eq:rquo-product}
La regola non deve dipendere dai rappresentanti. È qui che entra in gioco l'ideale.

::: proposition prop:rquo-well-defined (Il prodotto è ben definito)
Sia $I$ un sottogruppo di $(R, +)$. La regola data dall'@eq:rquo-product è ben definita per tutti gli $a$ e $b$ in $R$ esattamente quando $I$ è un ideale bilatero di $R$.
:::

::: proof
Supponiamo che $I$ sia un ideale, e siano $a' = a + x$ e $b' = b + y$ con $x$, $y$ in $I$. Allora
$$ a'b' = ab + ay + xb + xy . $$
I termini $ay$, $xb$ e $xy$ appartengono a $I$, poiché $I$ assorbe i prodotti da entrambi i lati. Quindi $a'b' - ab \in I$, e $a'b' + I = ab + I$.

Viceversa, supponiamo che la regola sia ben definita, e siano $x \in I$ e $r \in R$. Allora $x + I = 0 + I$. La regola dà $(x + I)(r + I) = xr + I$ e anche $(0 + I)(r + I) = 0 + I$, quindi $xr \in I$. Allo stesso modo $(r + I)(x + I) = (r + I)(0 + I)$ dà $rx \in I$. Quindi $I$ è un ideale.
:::

::: lean prop:rquo-well-defined
:::

La dimostrazione è quella della @prop:hom-quotient-group in A3, con un prodotto al posto della legge di gruppo. Lì la normalità rendeva ben definito il prodotto delle classi laterali. Qui lo stesso lavoro lo fa la proprietà di assorbimento della @def:rng-ideal.

::: definition def:rquo-quotient-ring (Anello quoziente)
Sia $I$ un ideale di $R$. L'insieme $R/I$ delle classi laterali $a + I$, con la somma $(a + I) + (b + I) = (a + b) + I$ e il prodotto dell'@eq:rquo-product, è l'**anello quoziente** di $R$ per $I$, che si legge «$R$ modulo $I$». L'applicazione $\pi : R \to R/I$, $\pi(a) = a + I$, è l'applicazione quoziente.
:::

::: lean def:rquo-quotient-ring
:::

Gli assiomi dell'anello valgono in $R/I$ perché valgono per i rappresentanti: per esempio, $(\bar a \bar b)\bar c = \overline{(ab)c} = \overline{a(bc)} = \bar a(\bar b \bar c)$. Lo zero di $R/I$ è $\bar 0 = I$ e l'uno è $\bar 1$. Se $R$ è commutativo, lo è anche $R/I$. L'applicazione quoziente $\pi$ è un omomorfismo di anelli, per definizione delle operazioni, ed è suriettiva. Il suo nucleo è l'insieme degli $a$ con $a + I = I$, cioè $I$. Quindi ogni ideale è il nucleo di un omomorfismo di anelli. Insieme al @thm:rng-kernel-ideal questo dà il fatto seguente.

::: proposition prop:rquo-ideals-kernels (Gli ideali sono nuclei)
Un sottoinsieme di $R$ è un ideale esattamente quando è il [[ring-kernel|nucleo]] di un [[ring-homomorphism|omomorfismo di anelli]] da $R$.
:::

::: lean prop:rquo-ideals-kernels
:::

Il quoziente $R/R$ è l'anello nullo, e $R/\{0\}$ è una copia di $R$.

## Gli interi modulo n

Per $R = \mathbb{Z}$ e $I = n\mathbb{Z}$ con $n \geq 1$, le classi sono le [[residue-class|classi di resto]] modulo $n$ di F1. Ce ne sono $n$, con rappresentanti $0, 1, \dots, n - 1$, e le operazioni di $\mathbb{Z}/n\mathbb{Z}$ sono le operazioni di $\mathbb{Z}/n$ in A3 e nel Capitolo 1. Quindi l'anello $\mathbb{Z}/n$ è un anello quoziente. La @fig:rquo-cosets-z disegna le cinque classi per $n = 5$.

::: figure fig:rquo-cosets-z {fig=a4-rquo-cosets-z width=0.95}
Gli interi da $-7$ a $12$, ciascuno contrassegnato dalla sua classe modulo 5. Ogni riga inferiore contiene una classe $r + 5\mathbb{Z}$. Le cinque righe coprono la riga superiore, e nessun intero si trova su due righe.
:::

## Calcolare con i rappresentanti

Per calcolare in un quoziente serve un insieme di rappresentanti, uno per ogni classe, e un modo per trovare il rappresentante di un elemento qualsiasi. Per $\mathbb{Z}/n$ il resto della divisione per $n$ fa entrambe le cose. Per i polinomi, la divisione con resto fa lo stesso.

::: example ex:rquo-reals-mod-x2 (Polinomi a coefficienti reali modulo $x^2 + 1$)
Sia $R = \mathbb{R}[x]$ e $I = (x^2 + 1)$, i multipli di $x^2 + 1$. Per la divisione con resto (@prop:minp-division), ogni $f$ in $\mathbb{R}[x]$ è $q(x^2 + 1) + a + bx$ per un'unica coppia di reali $a$, $b$. Quindi ogni classe ha esattamente un rappresentante $a + bx$ di grado minore di 2. Scriviamo $\alpha$ per la classe di $x$. Allora $\alpha^2 + 1 = \bar 0$, cioè $\alpha^2 = -1$, e il prodotto di due classi è
$$ (a + b\alpha)(c + d\alpha) = ac + (ad + bc)\alpha + bd\alpha^2 = (ac - bd) + (ad + bc)\alpha . $$
Questo è il prodotto dei numeri complessi $a + bi$ e $c + di$. La @sec:rquo-first lo rende preciso.
:::

Lo stesso metodo funziona per qualsiasi polinomio $f$ di grado $n \geq 1$ su un campo $F$. Le classi di $F[x]/(f)$ hanno esattamente un rappresentante di grado minore di $n$, il resto della divisione per $f$. A2 lo ha dimostrato nella @prop:quo-polys-mod-p, dove $F[x]/(f)$ era uno spazio quoziente: le classi di $1, x, \dots, x^{n - 1}$ formano una base. Ora il quoziente ha anche un prodotto.

::: example ex:rquo-gaussian-mod-3 (Interi gaussiani modulo 3)
Sia $R = \mathbb{Z}[i]$ e $I = (3)$, i multipli $3(c + di) = 3c + 3di$. Quindi $a + bi$ e $a' + b'i$ stanno nella stessa classe esattamente quando $3$ divide sia $a - a'$ sia $b - b'$. Ogni classe ha un rappresentante $a + bi$ con $a$ e $b$ in $\{0, 1, 2\}$, e $\mathbb{Z}[i]/(3)$ ha nove elementi (@fig:rquo-gaussian-classes). Per esempio, il prodotto $(1 + i)(1 + 2i) = -1 + 3i$ ha il rappresentante $2$. La @sec:rquo-adjoin mostra che questo anello è un campo.
:::

::: figure fig:rquo-gaussian-classes {fig=a4-rquo-gaussian-classes width=0.85}
Le nove classi di $\mathbb{Z}[i]$ modulo 3. La tessera ombreggiata contiene i nove rappresentanti $a + bi$ con $0 \le a, b \le 2$. Le frecce $3$ e $3i$ spostano la tessera sulle vicine, e ogni tessera contiene un punto di ogni classe.
:::

## Gli ideali su un solo lato non bastano

La dimostrazione della @prop:rquo-well-defined usa entrambi i lati dell'ideale. Un ideale sinistro che non è un ideale destro non dà un anello.

::: pitfall pit:rquo-one-sided (Un ideale sinistro non dà un anello quoziente)
In $M_2(\mathbb{R})$ sia $L$ l'insieme delle matrici la cui seconda colonna è nulla. Allora $L$ è un ideale sinistro: $AX$ ha seconda colonna nulla quando $X$ ce l'ha. Non è un ideale destro, e il prodotto delle classi non è ben definito. Prendiamo $E = \begin{pmatrix} 1 & 0 \\ 0 & 0 \end{pmatrix}$ in $L$, così che $E + L = 0 + L$. Con $B = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ si ottiene $EB = B$, che non sta in $L$, mentre $0 \cdot B = 0$. Quindi $(E + L)(B + L)$ sarebbe sia $B + L$ sia $0 + L$, che sono classi diverse.
:::

Per un anello commutativo non c'è differenza tra ideali sinistri, destri e bilateri, e questo errore non può capitare. Per la @prop:rng-matrix-ideals l'anello $M_n(F)$ ha solo gli ideali bilateri $\{0\}$ e $M_n(F)$, quindi i suoi unici quozienti sono esso stesso e l'anello nullo.

::: check chk:rquo-quotients
1. In $\mathbb{Z}/7$, calcola $\overline{100} \cdot \overline{45}$ riducendo prima.
2. In $\mathbb{R}[x]/(x^2 + 1)$, scrivi la classe di $x^3 + 2x^2 + 3$ come $a + b\alpha$.
3. In $\mathbb{Z}[i]/(3)$, trova il rappresentante di $(2 + i)^2$.
4. In $\mathbb{Q}$ l'insieme $2\mathbb{Z}$ è un sottogruppo ma non un ideale. Mostra con due rappresentanti della stessa classe che la regola $(a + 2\mathbb{Z})(b + 2\mathbb{Z}) = ab + 2\mathbb{Z}$ non è ben definita.
:::
