---
title: Famiglie che non saltano
source: content/A7-commutative-algebra/12-flatness/01-flt-opening.md
source_hash: "47d6cd3b"
translator: agent
reviewed_by: ""
---

In tutto il capitolo gli anelli sono commutativi con $1$, e $k$ è un campo. Ammettiamo anche l'anello nullo. Un $A$-modulo $M$ è piatto quando ogni applicazione iniettiva $N' \to N$ di $A$-moduli induce un'applicazione iniettiva $N' \otimes_A M \to N \otimes_A M$ (@def:injf-flat). Poiché il prodotto tensoriale è esatto a destra, $- \otimes_A M$ conserva allora ogni successione esatta.

::: definition def:flt-flat-hom (Omomorfismo di anelli piatto)
Un omomorfismo di anelli $\varphi : A \to B$ è un **omomorfismo di anelli piatto** quando $B$, con $ab = \varphi(a)b$, è un $A$-modulo piatto. Diciamo anche che $B$ è piatto su $A$.
:::

::: lean def:flt-flat-hom
:::

Le localizzazioni $A \to S^{-1}A$ sono piatte (@prop:injf-localization-exact). Lo è anche $A \to A[x_1, \dots, x_n]$, poiché i monomi formano una base e i moduli liberi sono piatti (@prop:injf-projective-flat).

## Una famiglia piatta

Sia $A = k[t]$ e $B = k[x, y, t]/(xy - t)$. La fibra sopra il punto $(t - c)$, con $c \in k$, è l'anello $B \otimes_A A/(t - c) = k[x, y]/(xy - c)$ della curva $xy = c$. In $B$ possiamo scrivere $t$ come $xy$, quindi $B = k[x, y]$, e $k[t]$ vi entra tramite $t \mapsto xy$. Ogni monomio $x^a y^b$ si scrive in un solo modo come $t^b x^{a - b}$ oppure come $t^a y^{b - a}$, il primo quando $a \ge b$ e il secondo quando $a < b$. Quindi
$$ B = \bigoplus_{i \ge 0} k[t]\, x^i \oplus \bigoplus_{j \ge 1} k[t]\, y^j , $$ {#eq:flt-xy-basis}
un $k[t]$-modulo libero. Perciò $k[t] \to B$ è piatto, per ogni campo $k$ di qualsiasi caratteristica. Gli elementi $x^i$ e $y^j$ danno una base di tutte le fibre insieme. Per $c = 0$ questa è la base abituale di $k[x, y]/(xy)$.

## Una famiglia che salta

Lo scoppiamento del piano ha una carta con l'omomorfismo di anelli
$$ \varphi : A = k[x, y] \to B = k[x, u], \qquad x \mapsto x, \quad y \mapsto xu . $$ {#eq:flt-blow-up}
Sopra un punto $(a, b)$ con $a \ne 0$ l'anello della fibra è $B/(x - a, xu - b) \cong k$, un punto. Sopra l'origine è $B/(x) = k[u]$, una retta (@fig:kpit-fibre).

L'applicazione non è piatta. In $A$ la successione
$$ 0 \longrightarrow A \xrightarrow{\ h \mapsto (yh, -xh)\ } A^2 \xrightarrow{\ (f, g) \mapsto xf + yg\ } A $$ {#eq:flt-koszul}
è esatta: se $xf = -yg$, allora $y$ divide $f$ per la fattorizzazione unica. Se $B$ fosse piatto, la stessa successione su $B$, con $y$ sostituito da $xu$, sarebbe esatta. Ma $(u, -1)$ soddisfa $x \cdot u + xu \cdot (-1) = 0$, e non è un multiplo di $(xu, -x)$. Le immagini $x$ e $xu$ di $x$ e $y$ soddisfano una relazione in $B$ che non proviene da $A$. La @sec:flt-equational trasforma questo controllo in un teorema, e la @sec:flt-going-down dà una seconda dimostrazione con le dimensioni.

La @fig:flt-map mostra come sono legate le nozioni del capitolo.

::: figure fig:flt-map {fig=a7-flt-map width=0.95}
Le implicazioni dimostrate in questo capitolo. Riga superiore: per un modulo finitamente presentato, essere proiettivo, localmente libero o piatto è la stessa cosa. Riga inferiore: un omomorfismo di anelli fedelmente piatto è piatto, e un'applicazione piatta ha la proprietà del going down. Per anelli locali noetheriani il going down dà la formula della dimensione. Un omomorfismo locale piatto è fedelmente piatto.
:::

::: check chk:flt-opening
1. L'omomorfismo $\mathbb{Z} \to \mathbb{Z}/n$ è piatto per $n \ge 2$? E per $n = 1$?
2. Scrivi $x^2y^5 + 3x^4y$ nella base dell'@eq:flt-xy-basis.
3. Trova l'anello della fibra dell'@eq:flt-blow-up sopra il punto $(0, 1)$.
:::
