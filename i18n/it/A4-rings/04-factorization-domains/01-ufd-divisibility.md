---
title: Divisibilità in un dominio
source: content/A4-rings/04-factorization-domains/01-ufd-divisibility.md
source_hash: "bc09a948"
translator: agent
reviewed_by: ""
---

In questo capitolo $R$ è sempre un [[integral-domain|dominio d'integrità]]: un anello commutativo con $1 \neq 0$ e senza divisori dello zero. Vale la legge di cancellazione della @prop:idom-cancellation: se $ab = ac$ e $a \neq 0$, allora $b = c$. La usiamo continuamente.

## Divisori e ideali

Per $a$ e $b$ in $R$, diciamo che $b$ [[divides|divide]] $a$, e scriviamo $b \mid a$, quando $a = bc$ per un certo $c$ in $R$. È la definizione di F1 per gli interi, con $R$ al posto di $\mathbb{Z}$. Ogni elemento invertibile divide ogni elemento, poiché $a = u(u^{-1}a)$. Gli elementi che dividono $1$ sono esattamente gli elementi invertibili.

La divisibilità si può leggere come un enunciato sugli [[principal-ideal|ideali principali]]. Ricorda che $(a) = \{ra : r \in R\}$ è l'insieme dei multipli di $a$.

::: proposition prop:ufd-divides-ideal (Divisibilità come inclusione di ideali)
Per $a$ e $b$ in $R$, $b \mid a$ esattamente quando $(a) \subseteq (b)$.
:::

::: proof
Se $a = bc$, allora ogni multiplo $ra = (rc)b$ di $a$ è un multiplo di $b$, quindi $(a) \subseteq (b)$. Viceversa, se $(a) \subseteq (b)$, allora $a \in (b)$, quindi $a = cb$ per un certo $c$.
:::

::: lean prop:ufd-divides-ideal
:::

Quindi un divisore dà un ideale più grande. In $\mathbb{Z}$, $2 \mid 6$ e $(6) \subseteq (2)$: i multipli di 6 sono tra i multipli di 2. A prima vista l'inclusione sembra invertita, quindi leggila come «$(6)$ è un insieme più piccolo».

## Elementi associati

::: definition def:ufd-associates (Elementi associati)
Due elementi $a$ e $b$ di $R$ sono **associati**, si scrive $a \sim b$, quando $a = ub$ per un elemento invertibile $u$ di $R$.
:::

::: lean def:ufd-associates
:::

La relazione $\sim$ è una relazione di equivalenza, poiché gli elementi invertibili formano un gruppo. Gli elementi associati si dividono a vicenda: $a = ub$ e $b = u^{-1}a$.

::: proposition prop:ufd-associates-ideal (Elementi associati e ideali)
Per $a$ e $b$ in un dominio $R$, le seguenti condizioni sono equivalenti: $a \sim b$; $a \mid b$ e $b \mid a$; $(a) = (b)$.
:::

::: proof
Abbiamo mostrato che gli elementi associati si dividono uno dopo l'altro, e per la @prop:ufd-divides-ideal la seconda e la terza condizione sono la stessa cosa. Supponiamo che $a = bc$ e $b = ad$. Allora $a = adc$. Se $a = 0$, allora $b = ad = 0$ e $a = 1 \cdot b$. Se $a \neq 0$, la cancellazione dà $dc = 1$, quindi $c$ è un elemento invertibile e $a \sim b$.
:::

::: lean prop:ufd-associates-ideal
:::

La dimostrazione usa la cancellazione. In un anello con divisori dello zero due generatori di uno stesso ideale non sono necessariamente associati, ma anelli di questo tipo non compaiono in questo capitolo.

::: example ex:ufd-associates (Elementi associati in tre anelli)
1. In $\mathbb{Z}$ gli elementi invertibili sono $\pm 1$, quindi gli associati di $n$ sono $n$ e $-n$. Ogni classe non nulla ha esattamente un elemento positivo.
2. In $F[x]$ su un campo $F$ gli elementi invertibili sono le costanti non nulle (A2, Capitolo 5). Quindi gli associati di $f$ sono i prodotti $cf$ con $c \neq 0$. Ogni classe non nulla ha esattamente un elemento monico.
3. In $\mathbb{Z}[i]$ gli elementi invertibili sono $1$, $i$, $-1$ e $-i$ (@prop:idom-units-norm). Quindi $z$ ha i quattro associati $z$, $iz$, $-z$ e $-iz$. La moltiplicazione per $i$ ruota il piano di un quarto di giro, quindi i quattro associati formano un quadrato attorno a $0$ (@fig:ufd-associates). Esattamente uno di essi sta nel quadrante $\operatorname{Re} z > 0$, $\operatorname{Im} z \geq 0$.
:::

::: figure fig:ufd-associates {fig=a4-ufd-associates width=0.75}
I quattro associati di $3 + 2i$ in $\mathbb{Z}[i]$: $3 + 2i$, $i(3 + 2i) = -2 + 3i$, $-3 - 2i$ e $2 - 3i$. Sono i vertici di un quadrato con centro $0$. il quadrante ombreggiato contiene esattamente un associato di ogni intero gaussiano non nullo.
:::

In ciascuno di questi anelli scegliamo una forma normale per ogni classe di associati: l'intero positivo, il polinomio monico, l'intero gaussiano nel quadrante ombreggiato. Allora un enunciato come «la scomposizione è unica a meno di associati» diventa «la scomposizione in forme normali è unica, con un elemento invertibile davanti».

## Massimo comune divisore

::: definition def:ufd-gcd (Massimo comune divisore)
Siano $a$ e $b$ elementi di $R$. Un elemento $d$ di $R$ è un **massimo comune divisore** di $a$ e $b$ quando $d \mid a$ e $d \mid b$, e ogni divisore comune $c$ di $a$ e $b$ divide $d$.
:::

::: lean def:ufd-gcd
:::

«Massimo» qui significa «massimo rispetto alla divisibilità», non «massimo in grandezza». Se $d$ e $d'$ sono entrambi massimi comuni divisori, allora $d \mid d'$ e $d' \mid d$, quindi $d \sim d'$ per la @prop:ufd-associates-ideal. Quindi un massimo comune divisore è unico a meno di associati, e scriviamo $\gcd(a, b)$ per uno qualsiasi di essi. In $\mathbb{Z}$, $\gcd(12, 18)$ è $6$ oppure $-6$, e F1 sceglie quello positivo.

La definizione non afferma che un massimo comune divisore esista, e in alcuni domini non esiste.

::: example ex:ufd-no-gcd (Due elementi senza massimo comune divisore)
In $\mathbb{Z}[\sqrt{-5}]$ siano $a = 6$ e $b = 2(1 + \sqrt{-5})$. Sia $2$ sia $1 + \sqrt{-5}$ dividono $a$ e $b$, poiché $6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$. Supponiamo che $d$ sia un massimo comune divisore di $a$ e $b$. Usiamo la norma $N(x + y\sqrt{-5}) = x^2 + 5y^2$, che è moltiplicativa (@prop:idom-norm-multiplicative).

- $d$ divide $6$ e $2 + 2\sqrt{-5}$, quindi $N(d)$ divide $N(6) = 36$ e $N(2 + 2\sqrt{-5}) = 24$. Quindi $N(d)$ divide 12.
- $2 \mid d$ e $(1 + \sqrt{-5}) \mid d$, quindi $4 \mid N(d)$ e $6 \mid N(d)$. Quindi 12 divide $N(d)$.

Dunque $N(d) = 12$. Ma $x^2 + 5y^2 = 12$ non ha soluzioni intere: $y = 0$ dà $x^2 = 12$, $y = \pm 1$ dà $x^2 = 7$, e $\lvert y \rvert \geq 2$ dà una norma maggiore o uguale a 20. Quindi $6$ e $2 + 2\sqrt{-5}$ non hanno massimo comune divisore.
:::

Nelle sezioni successive vedremo che i massimi comuni divisori esistono negli anelli buoni di questo capitolo, e che in un dominio a ideali principali soddisfano l'identità di Bézout.

::: check chk:ufd-divisibility
1. Elenca gli associati di $2 - i$ in $\mathbb{Z}[i]$ e trova quello nel quadrante $\operatorname{Re} z > 0$, $\operatorname{Im} z \geq 0$.
2. $1 + i$ divide $3 + 5i$ in $\mathbb{Z}[i]$? $2 + i$ lo divide?
3. In $\mathbb{Q}[x]$, quali elementi sono associati a $2x^2 - 4$? Qual è monico?
4. Dimostra che $(1 + i) = (1 - i)$ come ideali di $\mathbb{Z}[i]$.
:::
