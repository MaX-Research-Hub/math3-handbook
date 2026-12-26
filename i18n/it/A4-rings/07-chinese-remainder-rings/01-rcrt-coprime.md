---
title: Ideali coprimi
source: content/A4-rings/07-chinese-remainder-rings/01-rcrt-coprime.md
source_hash: "496ddb78"
translator: agent
reviewed_by: ""
---

In F1 due interi $m$ e $n$ sono coprimi quando $\gcd(m, n) = 1$. L'identità di Bézout fornisce allora interi $u$ e $v$ tali che $um + vn = 1$. Nel linguaggio degli ideali, $um$ appartiene a $m\mathbb{Z}$, $vn$ appartiene a $n\mathbb{Z}$, e la loro somma è $1$. Quindi $m\mathbb{Z} + n\mathbb{Z}$ contiene $1$, ed è tutto $\mathbb{Z}$. Questa formulazione della condizione ha senso in ogni anello.

## La definizione

::: definition def:rcrt-coprime (Ideali coprimi)
Sia $R$ un anello commutativo. Due ideali $I$ e $J$ di $R$ sono **ideali coprimi** quando $I + J = R$. Gli ideali $I_1, \dots, I_k$ sono a due a due coprimi quando $I_i + I_j = R$ per ogni $i \neq j$.
:::

::: lean def:rcrt-coprime
:::

La somma $I + J$ è un ideale (@prop:rng-ideal-operations), e un ideale che contiene $1$ è l'intero anello. Quindi $I$ e $J$ sono coprimi esattamente quando esistono elementi $a \in I$ e $b \in J$ tali che
$$ a + b = 1 . $$ {#eq:rcrt-one}
Gli elementi $a$ e $b$ sono gli strumenti chiave dell'intero capitolo. Modulo $I$, l'elemento $b = 1 - a$ è $1$, e modulo $J$ è $0$. Allo stesso modo, $a$ è $0$ modulo $I$ e $1$ modulo $J$.

::: example ex:rcrt-coprime-z (Ideali coprimi degli interi)
In $\mathbb{Z}$ la somma $m\mathbb{Z} + n\mathbb{Z}$ è $d\mathbb{Z}$ con $d = \gcd(m, n)$ (@prop:rng-ideal-operations). Quindi $m\mathbb{Z}$ e $n\mathbb{Z}$ sono coprimi esattamente quando $\gcd(m, n) = 1$, e la definizione è coerente con F1. Per $m = 6$ e $n = 35$ possiamo prendere $a = 36$ e $b = -35$, poiché $36 - 35 = 1$.
:::

La @fig:rcrt-coprime mostra i due ideali dell'esempio e la loro somma sulla retta dei numeri.

::: figure fig:rcrt-coprime {fig=a4-rcrt-coprime width=0.95}
Gli ideali $6\mathbb{Z}$ e $35\mathbb{Z}$ nelle due linee superiori, e la loro somma nella linea inferiore, tra $-6$ e $42$. Le linee tratteggiate partono da $36$ in $6\mathbb{Z}$ e da $35$ in $35\mathbb{Z}$, e si incontrano in $36 - 35 = 1$. Poiché la somma contiene $1$, essa contiene ogni intero.
:::

::: example ex:rcrt-coprime-poly (Ideali coprimi di anelli di polinomi)
1. Sia $F$ un campo, e siano $a \neq b$ in $F$. Gli ideali $(x - a)$ e $(x - b)$ di $F[x]$ sono coprimi, poiché $(x - a) - (x - b) = b - a$ è un elemento invertibile di $F$. Dividendo per $b - a$ si ottiene la forma @eq:rcrt-one.
2. Più in generale, $F[x]$ è un dominio a ideali principali, e $(f) + (g) = (\gcd(f, g))$ per la @prop:ufd-pid-bezout. Quindi $(f)$ e $(g)$ sono coprimi esattamente quando $f$ e $g$ non hanno un fattore comune di grado positivo.
3. In $\mathbb{Z}[x]$ gli ideali $(x)$ e $(x - 1)$ sono coprimi, poiché $x - (x - 1) = 1$. Gli ideali $(x)$ e $(x - 2)$ non sono coprimi. La loro somma è $(x, 2)$, e ogni elemento di $(x, 2)$ ha un termine noto pari.
:::

Il punto 3 mostra una differenza tra gli anelli. I polinomi $x$ e $x - 2$ non hanno un fattore comune in $\mathbb{Z}[x]$ oltre a $\pm 1$, ma gli ideali da essi generati non sono coprimi.

::: pitfall pit:rcrt-gcd (Un MCD pari a 1 non basta)
In un dominio a ideali principali, $(a) + (b) = (\gcd(a, b))$, quindi gli ideali coprimi corrispondono a elementi con MCD pari a $1$. In altri anelli questo non vale. In $\mathbb{Z}[x]$ gli elementi $2$ e $x$ hanno MCD pari a $1$, poiché $\mathbb{Z}[x]$ è un dominio a fattorizzazione unica e i due elementi non hanno alcun fattore in comune irriducibile. Tuttavia $(2) + (x) = (2, x)$ non è tutto $\mathbb{Z}[x]$. Nessuna coppia di polinomi $u$ e $v$ dà $2u + xv = 1$, poiché il termine noto del membro di sinistra è pari.
:::

## Coprimi rispetto a un prodotto

Gli ideali massimali forniscono molte coppie di ideali coprimi. Un prodotto di ideali, ciascuno coprimo con $I$, è a sua volta coprimo con $I$.

::: lemma lem:rcrt-coprime-product (Somme e prodotti di ideali coprimi)
Siano $I$, $J$, $J_1, \dots, J_k$ ideali di un anello commutativo $R$.

1. Due ideali massimali distinti sono coprimi.
2. Se $I$ è coprimo con ciascuno di $J_1, \dots, J_k$, allora $I$ è coprimo sia con il prodotto $J_1 J_2 \cdots J_k$ sia con l'intersezione $J_1 \cap \dots \cap J_k$.
3. Se $I$ e $J$ sono coprimi, allora $I^m$ e $J^n$ sono coprimi per ogni $m, n \geq 1$.
:::

::: proof
1. Siano $M \neq N$ ideali massimali. Allora $M \subseteq M + N$. Se $M + N = M$, allora $N \subseteq M$, e $N = M$ poiché $N$ è massimale. Quindi $M + N$ è un ideale che contiene $M$ ed è più grande di $M$, e $M + N = R$ per la definizione di ideale massimale (@def:rquo-maximal-ideal).
2. Per ogni $i$ scriviamo $1 = a_i + b_i$ con $a_i \in I$ e $b_i \in J_i$. Moltiplichiamo le $k$ equazioni:
   $$ 1 = (a_1 + b_1)(a_2 + b_2) \cdots (a_k + b_k) . $$
   Sviluppiamo il prodotto. Ogni termine, tranne $b_1 b_2 \cdots b_k$, ha un fattore $a_i$, quindi appartiene a $I$. Il termine $b_1 \cdots b_k$ appartiene a $J_1 \cdots J_k$. Quindi $1 \in I + J_1 \cdots J_k$. Il prodotto appartiene all'intersezione (@prop:rng-ideal-operations), quindi $1 \in I + (J_1 \cap \dots \cap J_k)$ allo stesso modo.
3. Applichiamo il punto 2 a $I$ e a $n$ copie di $J$: allora $I$ e $J^n$ sono coprimi. Applichiamo di nuovo il punto 2 a $J^n$ e a $m$ copie di $I$.
:::

::: lean lem:rcrt-coprime-product
:::

## Prodotti e intersezioni

Per ideali qualsiasi, $IJ \subseteq I \cap J$ (@prop:rng-ideal-operations). L'inclusione può essere stretta. In $\mathbb{Z}$, $4\mathbb{Z} \cdot 6\mathbb{Z} = 24\mathbb{Z}$, mentre $4\mathbb{Z} \cap 6\mathbb{Z} = 12\mathbb{Z}$, i multipli del minimo comune multiplo. Per ideali coprimi, prodotto e intersezione sono uguali.

::: proposition prop:rcrt-product-inter (Prodotto e intersezione di ideali coprimi)
Siano $I$ e $J$ ideali coprimi di un anello commutativo $R$. Allora $IJ = I \cap J$. Più in generale, se $I_1, \dots, I_k$ sono a due a due coprimi, allora
$$ I_1 I_2 \cdots I_k = I_1 \cap I_2 \cap \dots \cap I_k . $$
:::

::: proof
Sappiamo che $IJ \subseteq I \cap J$. Sia $c \in I \cap J$, e scriviamo $1 = a + b$ con $a \in I$ e $b \in J$. Allora
$$ c = c \cdot 1 = ca + cb . $$
Il termine $ca = ac$ appartiene a $IJ$, poiché $a \in I$ e $c \in J$. Il termine $cb$ appartiene a $IJ$, poiché $c \in I$ e $b \in J$. Quindi $c \in IJ$.

Per $k$ ideali procediamo per induzione su $k$. Il caso $k = 2$ è appena stato dimostrato. Sia $k \geq 3$ e supponiamo che $I_1 \cdots I_{k-1} = I_1 \cap \dots \cap I_{k-1}$. Per il @lem:rcrt-coprime-product, $I_k$ è coprimo con il prodotto $I_1 \cdots I_{k-1}$. Il caso $k = 2$ dà
$$ I_1 \cdots I_{k-1} I_k = (I_1 \cdots I_{k-1}) \cap I_k = I_1 \cap \dots \cap I_k . $$
:::

::: lean prop:rcrt-product-inter
:::

In $\mathbb{Z}$ la proposizione afferma che $\operatorname{lcm}(m, n) = mn$ quando $\gcd(m, n) = 1$. In $F[x]$ afferma che se $f$ e $g$ non hanno un fattore comune, allora ogni multiplo comune di $f$ e $g$ è un multiplo di $fg$.

::: check chk:rcrt-coprime
1. Trova $a \in 15\mathbb{Z}$ e $b \in 22\mathbb{Z}$ tali che $a + b = 1$.
2. Gli ideali $(x^2 + 1)$ e $(x + 1)$ di $\mathbb{Q}[x]$ sono coprimi? Gli ideali $(x^2 - 1)$ e $(x + 1)$ sono coprimi?
3. In $\mathbb{Z}$, calcola $IJ$ e $I \cap J$ per $I = 10\mathbb{Z}$ e $J = 15\mathbb{Z}$, e per $I = 10\mathbb{Z}$ e $J = 21\mathbb{Z}$.
:::
