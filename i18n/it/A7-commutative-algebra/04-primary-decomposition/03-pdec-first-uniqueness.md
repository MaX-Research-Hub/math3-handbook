---
title: Il primo teorema di unicità
source: content/A7-commutative-algebra/04-primary-decomposition/03-pdec-first-uniqueness.md
source_hash: "fc78355e"
translator: agent
reviewed_by: ""
---

Una decomposizione può contenere pezzi superflui. L'ideale $(x^2, xy)$ è anche $(x) \cap (x^2, y) \cap (x, y)^2$, e la terza componente non aggiunge nulla. Rimuoviamo prima il superfluo e poi mostriamo che ciò che resta ha radicali determinati univocamente dall'ideale.

## Decomposizioni minimali

::: definition def:pdec-minimal-decomposition (Decomposizione primaria minima)
Sia $I$ un ideale di un anello $A$. Una decomposizione primaria di $I$ è un'espressione $I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ con ogni $\mathfrak{q}_i$ primario. È una **decomposizione primaria minimale** se

1. i radicali $\operatorname{rad}(\mathfrak{q}_1), \dots, \operatorname{rad}(\mathfrak{q}_r)$ sono distinti, e
2. nessun $\mathfrak{q}_i$ contiene l'intersezione $\bigcap_{j \neq i} \mathfrak{q}_j$ degli altri, che è $A$ per $r = 1$.
:::

::: lean def:pdec-minimal-decomposition
:::

Ogni decomposizione primaria può essere resa minimale. Per il @lem:pdec-intersection, le componenti con lo stesso radicale si intersecano in un ideale primario con lo stesso radicale, quindi li sostituiamo con la loro intersezione. Poi eliminiamo una componente che contiene l'intersezione delle altre, finché ce n'è una. L'intersezione resta $I$ a ogni passaggio, e i radicali restano distinti. Con il @thm:noeth-lasker-noether otteniamo:

::: proposition prop:pdec-minimal-exists (Esistenza delle decomposizioni minimali)
In un anello noetheriano ogni ideale $I \neq A$ ammette una decomposizione primaria minimale.
:::

::: lean prop:pdec-minimal-exists
:::

Quindi $(x^2, xy) = (x) \cap (x^2, y)$ è minimale: i radicali $(x)$ e $(x, y)$ sono diversi, $x \notin (x^2, y)$ e $y \notin (x)$. In $\mathbb{Z}$, la decomposizione $(360) = (8) \cap (9) \cap (5)$ della @sec:noeth-primary è minimale. In generale, per la @prop:noeth-primary-z, gli ideali primari non nulli di $\mathbb{Z}$ sono gli $(p^e)$ con $p$ primo e $e \ge 1$. Un'intersezione finita di tali ideali con $p$ distinti è generata dal prodotto delle potenze $p^e$. Quindi la decomposizione minimale di $(n)$ per $n \ge 2$ è la scomposizione $n = p_1^{e_1} \cdots p_r^{e_r}$ travestita. L'@exr:pdec-integers prende $n = 12$.

## I radicali sono determinati

I quozienti $(I : x)$ dell'@eq:pdec-colon individuano i radicali. Data una decomposizione, il radicale del quoziente per $x$ è l'intersezione dei $\mathfrak{p}_i$ con $x \notin \mathfrak{q}_i$.

::: theorem thm:pdec-first-uniqueness (Primo teorema di unicità)
Sia $I = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ una decomposizione primaria minimale, con $\mathfrak{p}_i = \operatorname{rad}(\mathfrak{q}_i)$. Allora $\mathfrak{p}_1, \dots, \mathfrak{p}_r$ sono esattamente gli ideali primi tra gli ideali $\operatorname{rad}(I : x)$ per $x \in A$. Quindi l'insieme $\{\mathfrak{p}_1, \dots, \mathfrak{p}_r\}$, e il numero $r$, dipendono solo da $I$.
:::

::: proof
Un elemento $a$ soddisfa $ax \in I$ esattamente quando $ax \in \mathfrak{q}_i$ per ogni $i$. Quindi $(I : x) = \bigcap_i (\mathfrak{q}_i : x)$. Il radicale di un'intersezione finita è l'intersezione dei radicali, e il @lem:pdec-colon-primary dà il radicale di ogni $(\mathfrak{q}_i : x)$. Perciò
$$ \operatorname{rad}(I : x) = \bigcap_{i \,:\, x \notin \mathfrak{q}_i} \mathfrak{p}_i . $$ {#eq:pdec-radical-colon}
Qui un'intersezione vuota significa $A$.

Supponiamo che $\operatorname{rad}(I : x) = \mathfrak{p}$ sia primo. Allora $\mathfrak{p} \neq A$, quindi l'intersezione nell'@eq:pdec-radical-colon è su un insieme $T \neq \emptyset$. Se $\mathfrak{p}$ non contenesse nessun $\mathfrak{p}_i$ con $i \in T$, potremmo scegliere $a_i \in \mathfrak{p}_i \setminus \mathfrak{p}$ per ogni $i \in T$. Il loro prodotto appartiene a ogni $\mathfrak{p}_i$ con $i \in T$, quindi a $\mathfrak{p}$, e ciò contraddice la primalità di $\mathfrak{p}$. Quindi $\mathfrak{p} \supseteq \mathfrak{p}_i$ per un certo $i \in T$. Inoltre $\mathfrak{p} \subseteq \mathfrak{p}_i$, quindi $\mathfrak{p} = \mathfrak{p}_i$.

Viceversa, fissiamo $i$. Per il punto 2 della @def:pdec-minimal-decomposition esiste un $x_i \in \bigcap_{j \neq i} \mathfrak{q}_j$ con $x_i \notin \mathfrak{q}_i$. Nell'@eq:pdec-radical-colon sopravvive solo l'indice $i$, quindi $\operatorname{rad}(I : x_i) = \mathfrak{p}_i$.
:::

::: lean thm:pdec-first-uniqueness
:::

L'@exr:pdec-first-uniqueness espone i passaggi. La dimostrazione non usa nessuna condizione della catena. La minimalità è essenziale: nella decomposizione superflua qui sopra, il radicale $(x, y)$ compare due volte.

Così manteniamo la promessa della @sec:noeth-primary. Le componenti, invece, possono non essere determinate, come mostra l'@eq:pdec-opening-a. I primi $\mathfrak{p}_i$ sono detti primi *associati a* $I$. Su un anello noetheriano la @sec:pdec-associated li trova come primi associati del modulo $A/I$.

::: example ex:pdec-colon-xy (I quozienti di $(x^2, xy)$)
Sia $I = (x^2, xy)$ in $k[x, y]$. Per un monomio $m = x^a y^b$ il quoziente è
$$ (I : m) = \begin{cases} I & \text{se } a = b = 0, \\ (x) & \text{se } a = 0, \ b \ge 1, \\ (x, y) & \text{se } a = 1, \ b = 0, \\ A & \text{se } a \ge 2 \text{ o } a, b \ge 1 . \end{cases} $$
I radicali sono $(x)$, $(x)$, $(x, y)$ e $A$. I primi tra essi sono $(x)$ e $(x, y)$, i radicali dell'@eq:pdec-opening. La @fig:pdec-colon mostra i quozienti per i monomi di grado al più $3$.
:::

::: figure fig:pdec-colon {fig=a7-pdec-colon width=0.7}
Il monomio $x^a y^b$ sta in $(a, b)$, colorato secondo il radicale di $(I : x^a y^b)$ per $I = (x^2, xy)$. Il radicale $(x)$ compare sull'asse verticale, e $(x, y)$ nel punto $x$, che è l'elemento $x_i$ della dimostrazione per la componente $(x^2, y)$. Ogni altro monomio appartiene a $I$ e dà $A$.
:::

In $\mathbb{Z}$, prendiamo $I = (12) = (4) \cap (3)$. Allora $\operatorname{rad}(12 : 3) = \operatorname{rad}(4) = (2)$ e $\operatorname{rad}(12 : 4) = (3)$, mentre $\operatorname{rad}(12 : 1) = (6)$ non è primo.

## Quozienti per monomi

Per un ideale monomiale, i quozienti per monomi sono ideali monomiali e sono facili da calcolare. Sia $I = (g_1, \dots, g_s)$ un ideale monomiale di $k[x_1, \dots, x_n]$ (@def:noeth-monomial-ideal) e $m$ un monomio. Un monomio $u$ soddisfa $um \in I$ esattamente quando un $g_j$ divide $um$, per il @lem:noeth-monomial-membership. Ciò vale quando $g_j / \gcd(g_j, m)$ divide $u$. Per il punto 2 dello stesso lemma, un polinomio $f$ appartiene a $(I : m)$ esattamente quando ogni suo termine vi appartiene. Quindi
$$ (I : m) = \left( \frac{g_1}{\gcd(g_1, m)}, \dots, \frac{g_s}{\gcd(g_s, m)} \right) . $$ {#eq:pdec-monomial-colon}

::: algorithm alg:pdec-colon (Il quoziente per un monomio)
Ingressi: i vettori degli esponenti dei generatori $g_1, \dots, g_s$ di un ideale monomiale $I$, e di un monomio $m$. Uscita: i generatori minimali di $(I : m)$.

1. Per ogni $j$, forma $h_j = g_j / \gcd(g_j, m)$: l'esponente di $x_i$ in $h_j$ è il massimo tra $0$ e la differenza tra l'esponente di $x_i$ in $g_j$ e quello in $m$.
2. Elimina ogni $h_j$ divisibile per un altro $h_l$, tenendo una sola copia di quelli uguali, come nell'@alg:noeth-minimal-generators.
3. Restituisci il resto. Se resta solo il generatore $1$, vuol dire che $m \in I$ e $(I : m) = A$.
:::

```go file=examples/A7/primdec/primdec.go region=colon
q := make([]Mono, len(I))
for j, g := range I {
    h := make(Mono, len(g))
    for i := range g {
        h[i] = max(g[i]-m[i], 0) // the exponent of x_i in g / gcd(g, m)
    }
    q[j] = h
}
return Minimalize(q) // a generator 1 means that m lies in I and (I : m) = (1)
```

Il test del pacchetto usa il @thm:pdec-first-uniqueness come verifica. Conserva i primi tra i $\operatorname{rad}(I : m)$ per i monomi $m$ che dividono il minimo comune multiplo dei generatori. Questi sono i primi della decomposizione della @sec:pdec-computing, e l'@exr:pdec-monomial-witness mostra che tali $m$ bastano.

::: check chk:pdec-first-uniqueness
1. L'uguaglianza $(12) = (4) \cap (6)$ è una decomposizione primaria in $\mathbb{Z}$?
2. Calcola $((x^3, y) : x^2)$ e il suo radicale.
3. Rendi minimale $(x) \cap (x^2, y) \cap (x^2, y + x)$.
:::
