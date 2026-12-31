---
title: Codimensione uno
source: content/G13-schemes/09-line-bundles-and-divisors/03-lbd-height-one.md
source_hash: "ee689821"
translator: agent
reviewed_by: ""
---

## Frazioni senza poli

Nel piano una funzione che è regolare fuori da un punto è regolare nel punto (@prop:aff-punctured). Un polo di una funzione razionale in due variabili riempie una curva. Ora dimostriamo questo fatto per ogni anello noetheriano che è integralmente chiuso. L'enunciato riguarda i primi di altezza $1$, cioè i punti generici dei sottoinsiemi chiusi di codimensione uno.

::: lemma lem:lbd-associated (Primi associati di un ideale principale) {lean="none: the proof is long and is left to a later pass"}
Sia $A$ un dominio noetheriano integralmente chiuso e sia $a \in A$, $a \neq 0$. Ogni primo associato $\mathfrak{p}$ del modulo $A/aA$ ha altezza $1$, e $A_{\mathfrak{p}}$ è un anello di valutazione discreta.
:::

::: proof
Per la parte 3 della @prop:pdec-ass-exact l'ideale massimale $\mathfrak{m}$ di $B = A_{\mathfrak{p}}$ è associato a $B/aB$. Esiste quindi $b \in B$ con $b \notin aB$ e $\mathfrak{m}b \subseteq aB$. Poni $\beta = b/a$ nel campo delle frazioni. Allora $\beta \notin B$ e $\beta\mathfrak{m} \subseteq B$.

Supponi che $\beta\mathfrak{m} \subseteq \mathfrak{m}$. La moltiplicazione per $\beta$ è un endomorfismo del $B$-modulo di tipo finito $\mathfrak{m}$. Per il @lem:intx-determinant-trick un polinomio monico in $\beta$ su $B$ annulla $\mathfrak{m}$. Abbiamo $\mathfrak{m} \neq 0$, poiché $a \neq 0$ e $aB \neq B$. Quindi $\beta$ è radice del polinomio. Ma $B$ è integralmente chiuso, quindi $\beta \in B$: una contraddizione.

Quindi $\beta\mathfrak{m} = B$, e $\mathfrak{m} = \beta^{-1}B$ è principale. Per il @thm:kpit-principal l'altezza di $\mathfrak{p}$ è al più $1$, e non è $0$. Quindi $B$ è un dominio noetheriano locale di dimensione $1$ con ideale massimale principale. Per il @thm:dede-dvr è un anello di valutazione discreta.
:::

::: theorem thm:lbd-intersection (Regolare in codimensione uno) {lean="none: the proof is long and is left to a later pass"}
Sia $A$ un dominio noetheriano integralmente chiuso con campo delle frazioni $K$. Allora
$$ A = \bigcap_{\operatorname{ht}\mathfrak{p} = 1} A_{\mathfrak{p}} $$ {#eq:lbd-intersection}
in $K$. Se $A$ è un campo non ci sono primi di altezza $1$, e l'intersezione vuota è $K$.
:::

::: proof
Sia $b/a \in K$ con $a, b \in A$ e $a \neq 0$, e supponi che $b/a \notin A$. Allora il sottomodulo di $A/aA$ generato da $b$ non è $0$. Ha quindi un primo associato $\mathfrak{p}$ (@prop:pdec-ass-nonempty), l'annullatore della classe di un elemento $cb$. Per il @lem:lbd-associated l'altezza di $\mathfrak{p}$ è $1$. Se $b/a \in A_{\mathfrak{p}}$, allora $sb \in aA$ per qualche $s \notin \mathfrak{p}$. Quindi $s$ annulla la classe di $cb$: una contraddizione. Quindi $b/a \notin A_{\mathfrak{p}}$.
:::

::: example ex:lbd-not-normal (Senza normalità)
Sia $A = k[x^2, x^3, y, xy]$, l'anello dei polinomi in cui il monomio $x$ ha coefficiente $0$. Non è integralmente chiuso, poiché $x = xy/y$ è radice di $T^2 - x^2$. Abbiamo $x = xy/y$ e $x = x^3/x^2$. Quindi $x \in A_{\mathfrak{p}}$ per ogni primo $\mathfrak{p}$ che non contiene insieme $y$ e $x^2$. Un primo che li contiene contiene anche $xy$ e $x^3$. Quindi è l'ideale massimale dell'origine, la cui altezza è $2$. Quindi $x$ sta nell'intersezione dell'@eq:lbd-intersection ma non in $A$.
:::

## La stessa cosa per gli schemi

Sia $X$ uno schema integro. Usiamo il campo delle funzioni $K(X)$ della @prop:schm-function-field. È l'anello locale nel punto generico, e gli anelli delle sezioni e gli anelli locali sono suoi sottoanelli. Diciamo che $f \in K(X)$ è *regolare* in $x$ se $f \in \mathcal{O}_{X, x}$. Per un punto $x$ il numero $\dim\mathcal{O}_{X, x}$ è la codimensione della chiusura di $x$ (@prop:mph-dimension-local). Diciamo che $x$ è un *punto di codimensione uno* se tale dimensione è $1$.

::: corollary cor:lbd-codim-one (Funzioni e sezioni) {lean="none: the proof is long and is left to a later pass"}
Sia $X$ uno schema normale integro noetheriano.

1. Se $f \in K(X)$ è regolare in tutti i punti di codimensione uno, allora $f \in \Gamma(X, \mathcal{O}_X)$. Se $f$ è inoltre un'unità negli anelli locali in questi punti, allora $f \in \Gamma(X, \mathcal{O}_X)^\times$.
2. Sia $Z \subseteq X$ chiuso con $\operatorname{codim}(Z, X) \geq 2$, e sia $\mathcal{E}$ un fascio localmente libero di rango finito su $X$. Allora $\Gamma(X, \mathcal{E}) \to \Gamma(X \setminus Z, \mathcal{E})$ è biiettivo.
3. Nella parte 2 la restrizione $\operatorname{Pic}(X) \to \operatorname{Pic}(X \setminus Z)$ è iniettiva.
:::

::: proof
1. Sia $U = \operatorname{Spec} A$ un aperto affine non vuoto. I punti di codimensione uno in $U$ sono i primi di altezza uno di $A$. Quindi $f \in A$ per il @thm:lbd-intersection. Questi elementi coincidono in $K(X)$, e quindi definiscono un'unica funzione globale. Per la seconda affermazione applica la prima a $f^{-1}$.
2. Se $\mathcal{E} = \mathcal{O}_X^r$, questo segue dalla parte 1, perché tutti i punti di codimensione uno stanno in $X \setminus Z$. Il caso generale segue ricoprendo $X$ con aperti sui quali $\mathcal{E}$ è libero. Le sezioni sui pezzi sono uniche, quindi coincidono sulle intersezioni.
3. Sia $\mathcal{L}$ un fascio invertibile su $X$ e $s$ una sezione di $\mathcal{L}$ su $X \setminus Z$ che lo genera lì. Allora $s^{-1}$ genera $\mathcal{L}^\vee$. Per la parte 2 si estendono tutte e due a $X$. Il loro prodotto è $1$ su $X \setminus Z$, quindi su $X$. Quindi $s$ genera $\mathcal{L}$ su $X$.
:::

Per il piano su un campo e $Z$ l'origine, la parte 2 con $\mathcal{E} = \mathcal{O}$ è di nuovo la @prop:aff-punctured. Ora vale per ogni superficie normale integra su un campo e per ogni punto chiuso di essa.

::: check chk:lbd-height-one
1. Scrivi $\mathbb{Z}$ come intersezione, secondo l'@eq:lbd-intersection. Quale elemento di $\mathbb{Q}$ sta in $\mathbb{Z}_{(p)}$ per ogni primo $p \neq 5$ ma non in $\mathbb{Z}$?
2. Trova $\Gamma(U, \mathcal{O})$ per $U = \operatorname{Spec}\mathbb{Z}[x] \setminus \{(5, x)\}$.
3. Perché la parte 2 del @cor:lbd-codim-one non dice nulla per la retta affine privata di un punto?
4. Sia $A$ come nell'@ex:lbd-not-normal. Trova un primo associato di $A/yA$ la cui altezza sia $2$.
:::
