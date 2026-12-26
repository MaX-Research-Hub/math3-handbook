---
title: Insiemi irriducibili e punti generici
source: content/A7-commutative-algebra/01-prime-spectrum/05-prsp-irreducible.md
source_hash: "937a69d0"
translator: agent
reviewed_by: ""
---

Sia $A = k[x, y]/(xy)$, l'anello dei due assi. Il suo spettro è l'unione dei due insiemi chiusi $V(\bar{x})$ e $V(\bar{y})$, l'asse $y$ e l'asse $x$. Una retta non si spezza in questo modo, e questa sezione legge la differenza nei primi.

::: definition def:prsp-irreducible (Spazio irriducibile e componente irriducibile)
Uno spazio topologico $X$ è uno **spazio topologico irriducibile** se $X$ non è vuoto e $X$ non è l'unione di due sottoinsiemi chiusi entrambi diversi da $X$. Un sottoinsieme di $X$ è irriducibile quando lo è con la topologia indotta. Una **componente irriducibile** di $X$ è un sottoinsieme irriducibile che non è contenuto in nessun sottoinsieme irriducibile più grande.
:::

::: lean def:prsp-irreducible
:::

Passando ai complementari, $X$ è irriducibile esattamente quando $X \ne \emptyset$ e due aperti non vuoti qualsiasi di $X$ si intersecano. Allora ogni aperto non vuoto è denso. Un punto è irriducibile. Il piano $\mathbb{R}^2$ con la sua topologia usuale non è irriducibile, perché due dischi piccoli possono non incontrarsi.

Tutta la sezione si basa su due fatti.

1. Se $Y$ è irriducibile, anche la sua chiusura $\overline{Y}$ lo è. Infatti, sia $\overline{Y} = F_1 \cup F_2$ con $F_1$ e $F_2$ chiusi. Allora $Y = (Y \cap F_1) \cup (Y \cap F_2)$, quindi $Y$ sta, diciamo, in $F_1$, e allora $\overline{Y} \subseteq F_1$.
2. L'unione di una catena non vuota $(Y_j)$ di sottoinsiemi irriducibili è irriducibile. Sia $\bigcup_j Y_j \subseteq F_1 \cup F_2$ con $F_1$ e $F_2$ chiusi. Ciascun $Y_j$ sta in $F_1$ oppure in $F_2$. Se qualche $Y_k \not\subseteq F_1$, allora ogni $Y_j \supseteq Y_k$ sta in $F_2$, e anche ogni $Y_j \subseteq Y_k$. Quindi l'unione sta in $F_1$ oppure in $F_2$.

Per il fatto 2 e il lemma di Zorn, ogni sottoinsieme irriducibile sta in una componente irriducibile, quindi $X$ è l'unione delle sue componenti. Per il fatto 1 ogni componente è chiusa.

::: definition def:prsp-generic-point (Punto generico)
Sia $Z$ un sottoinsieme chiuso di uno spazio topologico. Un punto $z \in Z$ è un **punto generico** di $Z$ se la chiusura di $\{z\}$ è $Z$.
:::

::: lean def:prsp-generic-point
:::

Un insieme con un punto generico è irriducibile, per il fatto 1. In $\mathbb{R}^2$, tra gli insiemi chiusi, solo i singoli punti hanno un punto generico. In uno spettro ogni insieme chiuso irriducibile ne ha uno, e uno solo.

::: theorem thm:prsp-irreducible (Primi e insiemi chiusi irriducibili)
Sia $A$ un anello. Un sottoinsieme chiuso $Z$ di $\operatorname{Spec} A$ è irriducibile esattamente quando $Z = V(\mathfrak{p})$ per un ideale primo $\mathfrak{p}$. Allora $\mathfrak{p} = I(Z)$, e $\mathfrak{p}$ è l'unico punto generico di $Z$. Quindi $\mathfrak{p} \mapsto V(\mathfrak{p})$ è una biiezione da $\operatorname{Spec} A$ all'insieme dei sottoinsiemi chiusi irriducibili di $\operatorname{Spec} A$.
:::

::: proof
Per l'@eq:prsp-closure-point, $V(\mathfrak{p})$ è la chiusura del punto $\mathfrak{p}$, quindi è irriducibile per il fatto 1, e $\mathfrak{p}$ è un suo punto generico.

Viceversa, sia $Z$ un insieme chiuso irriducibile, e poniamo $P = I(Z)$. Allora $P \neq A$, poiché $Z \neq \emptyset$. Sia $fg \in P$. Ogni punto di $Z$ contiene $fg$, quindi $Z \subseteq V(fg) = V(f) \cup V(g)$ per la @prop:prsp-closed-sets. Quindi $Z$ è l'unione degli insiemi chiusi $Z \cap V(f)$ e $Z \cap V(g)$. Poiché $Z$ è irriducibile, uno di essi è $Z$, diciamo $Z \subseteq V(f)$. Allora $f$ si annulla su $Z$, quindi $f \in P$. Dunque $P$ è primo. Poiché $Z$ è chiuso, $Z = V(I(Z)) = V(P)$ per il @thm:prsp-correspondence.

Se $\mathfrak{q}$ è un punto generico di $Z = V(\mathfrak{p})$, allora $V(\mathfrak{q}) = V(\mathfrak{p})$. I due primi sono ideali radicali, quindi $\mathfrak{q} = \mathfrak{p}$ per il @thm:prsp-correspondence. Questo dimostra l'unicità e $\mathfrak{p} = I(Z)$, e la biiezione segue.
:::

::: lean thm:prsp-irreducible
:::

Quindi un punto di $\operatorname{Spec} A$ è la stessa cosa di un insieme chiuso irriducibile. Il punto $(p)$ di $\operatorname{Spec}\mathbb{Z}[x]$ rappresenta la fibra sopra $p$, il punto $(x^2 + 1)$ la curva, e $(0)$ tutta la superficie.

## Primi minimali

Un ideale primo $\mathfrak{p}$ di $A$ è un **ideale primo minimale** se nessun ideale primo di $A$ è strettamente contenuto in $\mathfrak{p}$. Più in generale, un primo è minimale sopra un ideale $I$ se contiene $I$ e nessun primo più piccolo contiene $I$. I primi minimali sopra $I$ sono i primi minimali di $A/I$, riportati in $A$.

::: proposition prop:prsp-minimal-exist (Ogni primo contiene un primo minimale)
Sia $I$ un ideale di $A$ e $\mathfrak{p}$ un primo che contiene $I$. Allora $\mathfrak{p}$ contiene un primo che è minimale sopra $I$. In particolare, ogni primo di $A$ contiene un primo minimale di $A$.
:::

::: proof
Sia $\Sigma$ l'insieme dei primi $\mathfrak{q}$ con $I \subseteq \mathfrak{q} \subseteq \mathfrak{p}$, ordinato per inclusione inversa. Contiene $\mathfrak{p}$. Sia $(\mathfrak{q}_j)$ una catena non vuota in $\Sigma$, e sia $\mathfrak{q} = \bigcap_j \mathfrak{q}_j$. Contiene $I$ e non contiene $1$. Sia $ab \in \mathfrak{q}$ con $a \notin \mathfrak{q}$, diciamo $a \notin \mathfrak{q}_k$. Allora $b \in \mathfrak{q}_k$, quindi $b$ sta in ogni $\mathfrak{q}_j \supseteq \mathfrak{q}_k$. Ciascun $\mathfrak{q}_j \subseteq \mathfrak{q}_k$ non contiene $a$, quindi contiene $b$. Dunque $b \in \mathfrak{q}$, e $\mathfrak{q}$ è primo. È un maggiorante della catena in $\Sigma$. Per il lemma di Zorn, $\Sigma$ ha un elemento massimale rispetto all'ordine inverso, un primo minimale sopra $I$ contenuto in $\mathfrak{p}$.
:::

::: lean prop:prsp-minimal-exist
:::

::: corollary cor:prsp-minimal-components (Primi minimali e componenti irriducibili)
Le componenti irriducibili di $\operatorname{Spec} A$ sono gli insiemi $V(\mathfrak{p})$ per i primi minimali $\mathfrak{p}$ di $A$, e i loro punti generici sono i primi minimali. Allo stesso modo, le componenti irriducibili di $V(I)$ sono gli insiemi $V(\mathfrak{p})$ per i primi $\mathfrak{p}$ minimali sopra $I$.
:::

::: proof
Le componenti sono chiuse e irriducibili, quindi ciascuna è $V(\mathfrak{p})$ per un primo $\mathfrak{p}$ per il @thm:prsp-irreducible. Poiché $V(\mathfrak{p}) \subseteq V(\mathfrak{q})$ esattamente quando $\mathfrak{q} \subseteq \mathfrak{p}$, l'insieme $V(\mathfrak{p})$ è massimale tra gli insiemi chiusi irriducibili esattamente quando $\mathfrak{p}$ è minimale. Ogni insieme irriducibile sta nella sua chiusura, che è irriducibile. Quindi gli insiemi irriducibili massimali sono gli insiemi chiusi irriducibili massimali. Per $V(I)$, applica questo ad $A/I$ con la @prop:prsp-functorial.
:::

::: lean cor:prsp-minimal-components
:::

Poiché ogni primo contiene un primo minimale, il @cor:prsp-radical-primes dà $\operatorname{nil}(A) = \bigcap \mathfrak{p}$ , dove $\mathfrak{p}$ percorre i primi minimali.

::: example ex:prsp-axes (I due assi)
Sia $A = k[x, y]/(xy)$. I suoi primi sono le immagini dei primi di $k[x, y]$ che contengono $xy$, cioè i primi che contengono $x$ oppure $y$. Ognuno di questi primi contiene $(x)$ oppure $(y)$, ed entrambi sono primi. Quindi i primi minimali di $A$ sono $(\bar{x})$ e $(\bar{y})$. Le componenti di $\operatorname{Spec} A$ sono $V(\bar{x})$, l'asse $y$, e $V(\bar{y})$, l'asse $x$, con i punti generici $(\bar{x})$ e $(\bar{y})$ (@fig:prsp-axes). Il nilradicale è $(x) \cap (y) = (xy)$ modulo $(xy)$, che è $0$, quindi $A$ è ridotto.
:::

::: figure fig:prsp-axes {fig=a7-prsp-axes width=0.85}
$\operatorname{Spec} k[x, y]/(xy)$, disegnato tramite i suoi punti reali. Ha due componenti irriducibili: $V(\bar{x})$, l'asse $y$, e $V(\bar{y})$, l'asse $x$, con i punti generici $(\bar{x})$ e $(\bar{y})$, disegnati come nuvole lungo le rette. Si incontrano nel punto chiuso $(\bar{x}, \bar{y})$.
:::

Lo stesso metodo funziona per ogni ideale generato da monomi. Sia $I = (xy, xz)$ in $k[x, y, z]$. Un primo contiene $xy$ e $xz$ esattamente quando contiene $x$, oppure contiene $y$ e $z$. Quindi i primi minimali sopra $I$ sono $(x)$ e $(y, z)$, un piano e una retta, e $\operatorname{rad}(I) = (x) \cap (y, z) = (xy, xz)$.

## Primi minimali di un ideale monomiale

Sia $I$ generato da monomi $m_1, \dots, m_r$ in $k[x_1, \dots, x_n]$, nessuno dei quali è $1$. Il supporto di $m_j$ è l'insieme delle variabili che compaiono in $m_j$. Per un insieme $T$ di variabili, l'ideale $(x_i : i \in T)$ è primo, poiché il quoziente per esso è un anello di polinomi nelle altre variabili, un dominio d'integrità.

Un primo $\mathfrak{p}$ contiene $m_j$ esattamente quando contiene una variabile del supporto di $m_j$. Dunque se $\mathfrak{p} \supseteq I$, l'insieme $T$ delle variabili in $\mathfrak{p}$ interseca ogni supporto, e $(x_i : i \in T) \subseteq \mathfrak{p}$. Perciò i primi minimali sopra $I$ sono gli ideali $(x_i : i \in T)$ per gli insiemi $T$ che intersecano ogni supporto e sono minimali con questa proprietà. Questi insiemi sono le coperture minimali dei vertici dell'ipergrafo i cui spigoli sono i supporti.

::: algorithm alg:prsp-components (I primi minimali di un ideale monomiale)
Ingressi: i vettori esponenti dei monomi $m_1, \dots, m_r$ in $n$ variabili. Uscita: i primi minimali sopra $I = (m_1, \dots, m_r)$, come insiemi $T$ di variabili.

1. Se qualche $m_j$ è $1$, non restituire nessun primo, poiché $I = (1)$.
2. Calcola il supporto di ogni $m_j$.
3. Scorri i sottoinsiemi $T$ di $\{1, \dots, n\}$ in ordine di grandezza. Conserva $T$ quando interseca ogni supporto e non contiene nessun insieme già conservato.
4. Restituisci gli insiemi conservati.
:::

Una copertura più piccola dentro $T$ arriverebbe prima, quindi gli insiemi conservati sono le coperture minimali. La ricerca esamina $2^n$ sottoinsiemi, e va bene per $n$ piccolo. Il programma memorizza insiemi di variabili come maschere di bit.

```go file=examples/A7/spec/spec.go region=components
var supports []uint
for _, m := range gens {
    var s uint // the variables that occur in the generator m
    for i, e := range m {
        if e > 0 {
            s |= 1 << i
        }
    }
    if s == 0 {
        return nil // a generator 1: the ideal is the whole ring
    }
    supports = append(supports, s)
}
var kept []uint
for size := 0; size <= n; size++ {
    for S := uint(0); S < 1<<n; S++ {
        if bits.OnesCount(S) != size {
            continue
        }
        covers := true // (x_i : i in S) contains every generator
        for _, s := range supports {
            if s&S == 0 {
                covers = false
                break
            }
        }
        smaller := false // S contains a cover found before, so its prime is not minimal
        for _, T := range kept {
            if T&S == T {
                smaller = true
                break
            }
        }
        if covers && !smaller {
            kept = append(kept, S)
        }
    }
}
```

I test verificano $(xy, xz)$, $(xy)$, $(x^2, xy)$ e $(xy, yz, xz)$. Quest'ultimo ha i tre primi minimali $(x, y)$, $(x, z)$ e $(y, z)$, i tre assi dello spazio.

La @fig:prsp-spec-plane raccoglie i punti di $\operatorname{Spec} k[x, y]$ per un campo algebricamente chiuso $k$: i punti chiusi, i punti generici delle curve irriducibili, e il punto generico $(0)$ del piano. Il Capitolo 6 dimostra che non ci sono altri punti.

::: figure fig:prsp-spec-plane {fig=a7-prsp-spec-plane width=0.85}
$\operatorname{Spec} k[x, y]$ per un campo algebricamente chiuso $k$. I punti chiusi $(x - a, y - b)$ sono i punti del piano. Ogni curva irriducibile $f = 0$ ha un punto generico $(f)$, disegnato come una nube lungo la curva. Il punto generico $(0)$ del piano non sta in nessun insieme chiuso proprio.
:::

::: pitfall
Le immagini reali possono ingannare. In $\mathbb{R}[x, y]$ l'insieme $V(x^2 + y^2)$ è irriducibile, con punto generico $(x^2 + y^2)$, ma il suo unico punto reale è l'origine. Contiene anche punti chiusi come $(x - 1, y^2 + 1)$. E $V(x^2 + y^2 + 1)$ non ha punti reali, eppure non è vuoto.
:::

::: check chk:prsp-irreducible
1. $\operatorname{Spec}\mathbb{Z}/12$ è irriducibile? Trova le sue componenti.
2. Trova i primi minimali sopra $(x^2 y, x y^3)$ in $k[x, y]$.
3. Trova il punto generico di $V(y - x^2)$ in $\operatorname{Spec}\mathbb{C}[x, y]$, e un suo punto chiuso.
:::
