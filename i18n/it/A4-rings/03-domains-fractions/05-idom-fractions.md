---
title: Campi delle frazioni
source: content/A4-rings/03-domains-fractions/05-idom-fractions.md
source_hash: "6c43ad8e"
translator: agent
reviewed_by: ""
---

F1 ha costruito i razionali a partire dagli interi. Un numero razionale è una classe di coppie $(a, b)$ di interi con $b \neq 0$, e due coppie $(a, b)$ e $(c, d)$ danno lo stesso razionale quando $ad = bc$ (@def:rat-pair). La costruzione usa solo le regole di un anello commutativo e la possibilità di cancellare. Quindi funziona per ogni dominio d'integrità, e dà un campo che contiene il dominio.

## La relazione sulle coppie

Sia $R$ un dominio d'integrità e sia $R^{*} = R \setminus \{0\}$. Sull'insieme $R \times R^{*}$ delle coppie $(a, b)$ con $b \neq 0$, poniamo
$$ (a, b) \sim (c, d) \quad \text{quando} \quad ad = bc . $$

::: proposition prop:idom-pairs-relation (La relazione è un'equivalenza)
La relazione $\sim$ è una [[equivalence-relation|relazione di equivalenza]] su $R \times R^{*}$.
:::

::: proof
È riflessiva, poiché $ab = ba$, e simmetrica, poiché $ad = bc$ dà $cb = da$. Per la transitività, siano $ad = bc$ e $cf = de$. Moltiplichiamo la prima equazione per $f$ e usiamo la seconda: $adf = bcf = bde$. Quindi $d(af - be) = 0$. Poiché $d \neq 0$ e $R$ è un dominio, $af = be$, e dunque $(a, b) \sim (e, f)$.
:::

::: lean prop:idom-pairs-relation
:::

Questa è la dimostrazione di F1, parola per parola. L'unico passo che va oltre le regole dell'anello è la cancellazione di $d$. Senza di essa la relazione non è transitiva. In $\mathbb{Z}/6$, prendiamo tutte le coppie con il secondo elemento non nullo. Allora $(1, 1) \sim (3, 3)$, poiché $1 \cdot 3 = 1 \cdot 3$, e $(3, 3) \sim (3, 1)$, poiché $3 \cdot 1 = 3 \cdot 3 = 3$. Ma $(1, 1) \not\sim (3, 1)$, poiché $1 \cdot 1 \neq 1 \cdot 3$. La @fig:idom-pairs mostra le coppie in entrambi i casi.

::: figure fig:idom-pairs {fig=a4-idom-pairs width=0.95}
A sinistra: le coppie $(a, b)$ di interi con $b \neq 0$, disegnate con $b$ in orizzontale e $a$ in verticale. La classe di $\tfrac12$ è l'insieme dei punti segnati $(1, 2)$, $(2, 4)$, $(3, 6)$ e dei loro opposti, su una retta passante per $0$. A destra: le coppie $(a, b)$ di $\mathbb{Z}/6$ con $b \neq 0$. Le caselle ombreggiate sono le coppie in relazione con $(3, 3)$. Due di esse, $(1, 1)$ e $(3, 1)$, sono cerchiate: non sono in relazione tra loro.
:::

Scriviamo $\frac{a}{b}$, oppure $a/b$, per la [[equivalence-class|classe di equivalenza]] di $(a, b)$. Quindi $a/b = c/d$ esattamente quando $ad = bc$. In particolare, $a/b = ac/bc$ per ogni $c \neq 0$.

## Le operazioni

Sulle classi definiamo la somma e il prodotto come a scuola:
$$ \frac{a}{b} + \frac{c}{d} = \frac{ad + bc}{bd}, \qquad \frac{a}{b} \cdot \frac{c}{d} = \frac{ac}{bd} . $$ {#eq:idom-frac-ops}
Qui $bd \neq 0$ poiché $R$ è un dominio, quindi i membri destri sono classi di coppie in $R \times R^{*}$. Questo è il secondo punto in cui ci serve il dominio.

Le operazioni sono ben definite: il risultato non dipende dalle coppie che scegliamo. Sia $a/b = a'/b'$, così che $ab' = a'b$. Per il prodotto, $ac \cdot b'd = a'c \cdot bd$, poiché entrambi i membri sono uguali ad $ab'cd$. Per la somma,
$$ (ad + bc)b'd = ab'd^2 + bb'cd = a'bd^2 + bb'cd = (a'd + b'c)bd . $$
Quindi i risultati per $(a, b)$ e per $(a', b')$ coincidono. Lo stesso ragionamento vale per la seconda coppia.

::: definition def:idom-field-of-fractions (Campo delle frazioni)
Sia $R$ un dominio d'integrità. Il **campo delle frazioni** di $R$ è l'insieme $\operatorname{Frac} R$ delle classi $a/b$ con $a, b \in R$ e $b \neq 0$, munito delle operazioni dell'@eq:idom-frac-ops.
:::

::: lean def:idom-field-of-fractions
:::

::: theorem thm:idom-fraction-field (Il campo delle frazioni è un campo)
Sia $R$ un dominio d'integrità.

1. $\operatorname{Frac} R$ è un campo, con zero $0/1$ e identità $1/1$.
2. L'applicazione $\iota : R \to \operatorname{Frac} R$, $\iota(a) = a/1$, è un omomorfismo di anelli iniettivo.
3. Ogni elemento di $\operatorname{Frac} R$ è $\iota(a)\iota(b)^{-1}$ per un certo $a$ e un certo $b \neq 0$ in $R$.
:::

::: proof
1. Le regole di un anello commutativo valgono per le classi, perché ciascuna è un'identità tra espressioni in $a, b, c, d, e, f$. Per esempio, entrambi i membri della proprietà distributiva si riducono a $(acf + ade)/(bdf)$, dopo che il fattore $b$ viene cancellato con $a/b = ac/bc$. Le verifiche sono quelle della @prop:rat-pair-field-ops, con $R$ al posto di $\mathbb{Z}$. Inoltre, $1/1 \neq 0/1$, poiché $1 \cdot 1 \neq 0 \cdot 1$. Sia $a/b \neq 0/1$. Allora $a \neq 0$, quindi $b/a$ è una classe, e $(a/b)(b/a) = ab/ba = 1/1$. Quindi $\operatorname{Frac} R$ è un campo.
2. Per l'@eq:idom-frac-ops, $a/1 + c/1 = (a + c)/1$ e $(a/1)(c/1) = ac/1$, e $\iota(1) = 1/1$. Se $a/1 = 0/1$, allora $a \cdot 1 = 0 \cdot 1$, quindi $a = 0$. Quindi il nucleo di $\iota$ è $0$.
3. $a/b = (a/1)(1/b)$, e $1/b$ è l'inverso di $b/1$.
:::

::: lean thm:idom-fraction-field
:::

Come per i razionali, identifichiamo $a$ con $a/1$. Allora $R$ è un sottoanello di $\operatorname{Frac} R$, e $a/b = ab^{-1}$ è un quoziente in questo campo.

## Esempi

::: example ex:idom-fraction-fields (Campi delle frazioni)
1. $\operatorname{Frac} \mathbb{Z} = \mathbb{Q}$. Questa è la costruzione di F1.
2. Se $F$ è un campo, allora $\operatorname{Frac} F = F$. Infatti ogni classe $a/b$ coincide con $(ab^{-1})/1$, poiché $a \cdot 1 = b \cdot ab^{-1}$.
3. Per un campo $F$, $\operatorname{Frac} F[x]$ è il campo $F(x)$ dei quozienti $f/g$ di polinomi con $g \neq 0$. Per $F = \mathbb{R}$, sono le funzioni razionali che conosci da scuola, come quozienti formali. A2 ha già incontrato $\mathbb{Q}(x)$ e $\mathbb{F}_p(x)$.
4. Anche $\operatorname{Frac} \mathbb{Z}[x] = \mathbb{Q}(x)$, poiché $f/g = (mf)/(mg)$, e un denominatore comune $m$ elimina tutte le frazioni nei coefficienti.
:::

Per un anello di interi quadratici il campo delle frazioni ha una forma concreta. Siano $x$ e $y \neq 0$ elementi di $\mathbb{Z}[\sqrt d]$. Allora $x/y = x\bar y/N(y)$, come nella @sec:idom-quadratic, e $N(y)$ è un intero non nullo. Quindi ogni quoziente ha la forma $r + s\sqrt d$ con $r$ e $s$ razionali.

::: example ex:idom-gaussian-fractions (Il campo Q(i))
Sia $\mathbb{Q}(i)$ l'insieme dei numeri complessi $r + si$ con $r, s \in \mathbb{Q}$. È un sottocampo di $\mathbb{C}$: è chiuso per prodotto, e $(r + si)^{-1} = (r - si)/(r^2 + s^2)$. Ogni quoziente di due interi gaussiani vi appartiene. Per esempio,
$$ \frac{1 + 2i}{3 - i} = \frac{(1 + 2i)(3 + i)}{(3 - i)(3 + i)} = \frac{1 + 7i}{10} = \frac{1}{10} + \frac{7}{10}i . $$
Viceversa, $r + si = (a + bi)/m$ per un denominatore comune $m$ di $r$ e $s$. Quindi $\mathbb{Q}(i)$ è l'insieme dei quozienti $x/y$ con $x$, $y$ in $\mathbb{Z}[i]$, e $\operatorname{Frac} \mathbb{Z}[i]$ è una copia di $\mathbb{Q}(i)$. La @sec:idom-universal lo rende preciso, e l'@exr:idom-frac-gaussian lo dimostra. Allo stesso modo, $\operatorname{Frac} \mathbb{Z}[\sqrt 2]$ è una copia del campo $\mathbb{Q}(\sqrt 2)$ dei numeri reali $r + s\sqrt 2$ con $r$ e $s$ razionali.
:::

La @fig:idom-tower della @sec:idom-localization disegna tre di queste coppie di anelli: $\mathbb{Z}$ in $\mathbb{Q}$, $\mathbb{Z}[i]$ in $\mathbb{Q}(i)$ e $F[x]$ in $F(x)$.

::: pitfall pit:idom-frac-needs-domain (Solo i domini ammettono un campo delle frazioni)
Un anello con divisori dello zero non può stare in un campo, poiché un sottoanello di un campo è un dominio. Quindi la costruzione deve fallire per $\mathbb{Z}/6$, e fallisce in due punti: la relazione non è transitiva, e il prodotto $bd$ di due denominatori può essere $0$. La @sec:idom-localization tiene solo alcuni denominatori, e così evita entrambi i problemi.
:::

::: check chk:idom-fractions
1. In $\operatorname{Frac} \mathbb{Z}$, quali tra le coppie $(2, 6)$, $(-1, -3)$, $(5, 15)$ e $(3, 1)$ sono in relazione con $(1, 3)$?
2. In $\mathbb{Q}(x)$, calcola $\dfrac{1}{x} + \dfrac{1}{x + 1}$ e $\dfrac{x}{x + 1} \cdot \dfrac{x + 1}{x^2}$.
3. Scrivi $\dfrac{2 + i}{1 + i}$ e $\dfrac{1}{1 + \sqrt 2}$ nelle forme $r + si$ e $r + s\sqrt 2$.
:::
