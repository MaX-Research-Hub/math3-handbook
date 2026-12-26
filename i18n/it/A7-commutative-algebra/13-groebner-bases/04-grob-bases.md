---
title: Le basi di Gröbner
source: content/A7-commutative-algebra/13-groebner-bases/04-grob-bases.md
source_hash: "c61fe8ec"
translator: agent
reviewed_by: ""
---

La divisione per $xy - 1$ e $y^2 - 1$ non produce $x - y$, perché $x$ non è un multiplo di $xy$ né di $y^2$. Cerchiamo generatori a cui non sfugga nessun monomio direttore.

::: definition def:grob-basis (Base di Gröbner)
Fissiamo un ordine monomiale e sia $I$ un ideale di $P$. Una **base di Gröbner** di $I$ è un insieme finito $G$ di elementi non nulli di $I$ i cui monomi direttori generano $\operatorname{in}(I)$.
:::

::: lean def:grob-basis
:::

Per il @lem:noeth-monomial-membership, la condizione dice che per ogni $f \in I$ non nullo un certo $\mathrm{LM}(g)$ con $g \in G$ divide $\mathrm{LM}(f)$. L'insieme vuoto è la base di Gröbner di $(0)$, e $\{1\}$ è una base di $P$. Un ideale principale non nullo $(g)$ ha base di Gröbner $\{g\}$, poiché $\mathrm{LM}(hg) = \mathrm{LM}(h)\,\mathrm{LM}(g)$. L'insieme $\{xy - 1, y^2 - 1\}$ non è una base di Gröbner dell'ideale che genera. La definizione dipende dall'ordine.

::: proposition prop:grob-exists (Ogni ideale ha una base di Gröbner)
Fissiamo un ordine monomiale e sia $I$ un ideale di $P$.

1. $I$ ha una base di Gröbner.
2. Ogni base di Gröbner di $I$ genera $I$.
:::

::: proof
*Punto 1.* Se $I = (0)$, prendiamo l'insieme vuoto. Altrimenti applichiamo il lemma di Dickson (@thm:noeth-dickson) all'insieme dei monomi $\mathrm{LM}(f)$ con $f \in I$ non nullo. Un numero finito di essi, $\mathrm{LM}(g_1), \dots, \mathrm{LM}(g_s)$ con $g_i \in I$, genera $\operatorname{in}(I)$.

*Punto 2.* Sia $f \in I$ e dividiamo $f$ per gli elementi della base di Gröbner $G$, con resto $r$. Allora $r = f - \sum_i q_i g_i$ appartiene a $I$. Se $r \ne 0$, allora $\mathrm{LM}(r) \in \operatorname{in}(I)$ è divisibile per un certo $\mathrm{LM}(g_i)$, in contraddizione con la proprietà 1 del @thm:grob-division. Quindi $r = 0$ e $f$ appartiene all'ideale generato da $G$.
:::

::: lean prop:grob-exists
:::

In A4 abbiamo usato questo ragionamento in ordine lessicografico per dimostrare il teorema della base di Hilbert (@prop:noeth-leading-terms). Non dà un metodo per trovare $G$, poiché $\operatorname{in}(I)$ dipende da tutti gli elementi di $I$.

::: proposition prop:grob-unique-remainder (Il resto è unico)
Fissiamo un ordine monomiale. Sia $G$ una base di Gröbner di un ideale $I$ e sia $f \in P$.

1. Esiste un unico $r \in P$ tale che $f - r \in I$ e nessun termine di $r$ appartiene a $\operatorname{in}(I)$.
2. Questo $r$ è il resto di $f$ nella divisione per $G$, con gli elementi di $G$ in qualsiasi ordine.
:::

::: proof
Dividiamo $f$ per $G$, con resto $r$. Allora $f - r \in I$ per l'@eq:grob-division. Nessun termine di $r$ è divisibile per un $\mathrm{LM}(g)$ con $g \in G$. Questi monomi generano $\operatorname{in}(I)$, quindi nessun termine di $r$ appartiene a $\operatorname{in}(I)$. Questo dimostra l'esistenza.

Sia $r'$ un polinomio con le stesse due proprietà. Allora $r - r' = (f - r') - (f - r)$ appartiene a $I$. Se non è $0$, il suo monomio direttore appartiene a $\operatorname{in}(I)$. Ma questo monomio compare in $r$ o in $r'$, una contraddizione. Quindi $r = r'$. Questo dimostra il punto 1. Il resto ha le due proprietà per ogni ordine di $G$, il che dimostra il punto 2.
:::

::: lean prop:grob-unique-remainder
:::

Nel punto 1 non compare $G$. Quindi $r$ dipende solo da $f$, $I$ e dall'ordine monomiale, e lo chiamiamo *resto di $f$ modulo $I$*.

::: corollary cor:grob-membership (Appartenenza)
Sia $G$ una base di Gröbner di $I$ e siano $f, f' \in P$. Allora $f \in I$ esattamente quando il suo resto nella divisione per $G$ è $0$. Più in generale, $f - f' \in I$ esattamente quando $f$ e $f'$ hanno lo stesso resto.
:::

::: proof
Siano $r, r'$ i due resti. Se $r = r'$, allora $f - f' = (f - r) - (f' - r')$ appartiene a $I$. Se $f - f' \in I$, allora $f - r'$ appartiene anch'esso a $I$, e quindi $r'$ ha entrambe le proprietà del resto di $f$, e $r' = r$. Per $f' = 0$ si ha $r' = 0$, che è la prima affermazione.
:::

::: lean cor:grob-membership
:::

## Una scalinata

Sia $I = (x^3 - y^2,\ xy^2 - x)$ in $k[x, y]$ con grlex. L'equazione
$$ x^2(xy^2 - x) - (y^2 - 1)(x^3 - y^2) = y^4 - y^2 $$ {#eq:grob-staircase}
dà un elemento il cui monomio direttore $y^4$ non è multiplo di $x^3$ né di $xy^2$. Nella @sec:grob-buchberger vedremo che $x^3 - y^2$, $xy^2 - x$, $y^4 - y^2$ formano una base di Gröbner. Quindi $\operatorname{in}(I) = (x^3, xy^2, y^4)$. Nella @fig:grob-staircase i monomi di $\operatorname{in}(I)$ formano una regione delimitata da una scalinata. Un resto modulo $I$ è una combinazione degli otto monomi sotto la scalinata, cioè $1, y, y^2, y^3, x, xy, x^2, x^2y$.

::: figure fig:grob-staircase {fig=a7-grob-staircase width=0.6}
Il punto $(a, b)$ rappresenta $x^a y^b$. La regione ombreggiata contiene i monomi di $\operatorname{in}(I) = (x^3, xy^2, y^4)$. I punti pieni agli angoli sono i monomi direttori dei tre elementi. Gli otto punti vuoti sono i monomi esterni a $\operatorname{in}(I)$.
:::

Per esempio, la divisione trasforma $x^4$ in $xy^2$ e poi in $x$, e trasforma $y^5$ in $y^3$. Quindi il resto di $x^4 + y^5$ è $x + y^3$, e $x^4 + y^5$ non appartiene a $I$.

::: check chk:grob-bases
1. $\{x - y,\ x - z\}$ è una base di Gröbner dell'ideale che genera, in ordine lessicografico?
2. Sia $G$ una base di Gröbner di $I$ e sia $g \in I$ non nullo. $G \cup \{g\}$ è una base di Gröbner di $I$?
3. Usa la scalinata per stabilire se $x^3y^2 - y^2$ appartiene a $I = (x^3 - y^2, xy^2 - x)$.
:::
