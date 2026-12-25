---
title: La monade degli ultrafiltri
source: content/F6-category-theory/08-monads/06-mnd-ultrafilter.md
source_hash: "fe846e28"
translator: agent
reviewed_by: ""
---

Una lista è un prodotto formale e un sottoinsieme è un'unione formale. Un ultrafiltro è un limite formale. Questa sezione costruisce la monade degli ultrafiltri su $\mathsf{Set}$ ed enuncia il teorema di Manes: le sue algebre sono gli spazi compatti di Hausdorff.

## Il funtore e l'unità

Ricorda che un ultrafiltro su un insieme $X$ è un [[set-filter|filtro]] $\mathcal{U}$ su $X$ che contiene $A$ oppure $X \setminus A$ per ogni $A \subseteq X$ (@def:club-ultrafilter). Sia $\beta X$ l'insieme degli ultrafiltri su $X$. Per un'applicazione $f \colon X \to Y$, sia $\beta f(\mathcal{U}) = f(\mathcal{U}) = \{B \subseteq Y : f^{-1}(B) \in \mathcal{U}\}$, che è un ultrafiltro per la @prop:fil-image-ultrafilter. L'unità $\eta_X(x) = \{A \subseteq X : x \in A\}$ manda $x$ nel suo ultrafiltro principale.

Su un insieme finito ogni ultrafiltro è principale (@prop:club-finite-principal). Quindi $\eta_X \colon X \to \beta X$ è una biiezione quando $X$ è finito. La @fig:mnd-ultrafilter mostra i $3$ ultrafiltri su $3$ punti.

::: figure fig:mnd-ultrafilter {fig=f6-mnd-ultrafilter width=0.95}
Gli ultrafiltri di un insieme $X$ con $3$ punti sono i suoi ultrafiltri principali, quindi $\beta X = X$. Ogni pannello mostra gli $8$ sottoinsiemi di $X = \{a, b, c\}$ nel diagramma di Hasse, con i $4$ membri di un ultrafiltro in colore. A sinistra: l'ultrafiltro degli insiemi che contengono $a$. Al centro: quello di $b$. A destra: quello di $c$. Delle $256$ famiglie di sottoinsiemi di $X$, esattamente $3$ sono ultrafiltri, e sono gli ultrafiltri principali di $a$, $b$ e $c$. Il programma elenca le famiglie chiuse per intersezioni finite e per sovrainsiemi, che non contengono $\varnothing$ e che contengono $A$ o il suo complementare per ogni $A$.
:::

Su un insieme infinito, gli insiemi con complementare finito formano un filtro. Per il lemma sugli ultrafiltri (@thm:club-ultrafilter-exists) è contenuto in un ultrafiltro, e questo ultrafiltro non contiene alcun insieme finito, quindi non è principale. Quindi $\beta \mathbb{N}$ è più grande di $\mathbb{N}$. Il pacchetto `monad` elenca gli ultrafiltri su $\{0, \dots, n - 1\}$ tramite l'@alg:mnd-ultrafilter.

::: algorithm alg:mnd-ultrafilter (Ultrafiltri su un insieme finito)
1. per ogni famiglia $\mathcal{F}$ di sottoinsiemi di $X$
2. | scarta $\mathcal{F}$ se $\varnothing \in \mathcal{F}$ oppure $X \notin \mathcal{F}$
3. | per ogni $A \subseteq X$: scarta $\mathcal{F}$ a meno che esattamente uno tra $A$ e $X \setminus A$ sia in $\mathcal{F}$
4. | per ogni $A, B \subseteq X$: scarta $\mathcal{F}$ se $A \in \mathcal{F}$, $A \subseteq B$ e $B \notin \mathcal{F}$, oppure se $A, B \in \mathcal{F}$ e $A \cap B \notin \mathcal{F}$
5. | registra $\mathcal{F}$
:::

::: lean alg:mnd-ultrafilter
:::

Ci sono $2^{2^n}$ famiglie e ogni test costa $O(4^n)$ passi, quindi il programma si ferma a $n = 4$. Trova esattamente $n$ ultrafiltri, tutti principali. Ecco il criterio di una famiglia, con i sottoinsiemi come maschere di bit.

```go file=examples/F6/monad/monad.go region=ultrafilter
ok := !in(0) && in(full)
for a := 0; a <= full && ok; a++ {
    if in(a) == in(full&^a) { // exactly one of A and X \ A
        ok = false
    }
    for b := 0; b <= full && ok; b++ {
        if in(a) && a&b == a && !in(b) { // upward closed
            ok = false
        }
        if in(a) && in(b) && !in(a&b) { // closed under ∩
            ok = false
        }
    }
}
```

## La moltiplicazione

Per $A \subseteq X$, sia $\widehat{A} = \{\mathcal{U} \in \beta X : A \in \mathcal{U}\}$. Allora $\widehat{A \cap B} = \widehat{A} \cap \widehat{B}$, $\widehat{X \setminus A} = \beta X \setminus \widehat{A}$ e $\widehat{\varnothing} = \varnothing$. Per un ultrafiltro $\mathfrak{U}$ su $\beta X$, poni
$$ \mu_X(\mathfrak{U}) = \{A \subseteq X : \widehat{A} \in \mathfrak{U}\} . $$
Le tre regole per $\widehat{A}$ mostrano che $\mu_X(\mathfrak{U})$ è un ultrafiltro su $X$. Le leggi di una monade sono calcoli con questi insiemi.

1. $\mu_X(\eta_{\beta X}(\mathcal{U})) = \{A : \mathcal{U} \in \widehat{A}\} = \mathcal{U}$.
2. $\eta_X^{-1}(\widehat{A}) = A$, quindi $\mu_X(\beta \eta_X(\mathcal{U})) = \{A : \eta_X^{-1}(\widehat{A}) \in \mathcal{U}\} = \mathcal{U}$.
3. $\mu_X^{-1}(\widehat{A})$ è l'insieme dei $\mathfrak{U}$ con $\widehat{A} \in \mathfrak{U}$, che è l'insieme $\widehat{\widehat{A}}$ di $\beta \beta X$. Quindi sia $\mu_X(\beta \mu_X(\mathfrak{W}))$ sia $\mu_X(\mu_{\beta X}(\mathfrak{W}))$ valgono $\{A : \widehat{\widehat{A}} \in \mathfrak{W}\}$.

La naturalità segue da $(\beta f)^{-1}(\widehat{B}) = \widehat{f^{-1}(B)}$ nello stesso modo. Questa è la monade degli ultrafiltri.

## Teorema di Manes

In uno spazio [[top-compact-space|compatto]] [[hausdorff-space|di Hausdorff]] $X$, ogni ultrafiltro $\mathcal{U}$ converge (@thm:fil-compact-ultrafilters), e ha al massimo un limite (@thm:fil-closure-filters). Scrivi $\lim \mathcal{U}$ per il limite.

::: theorem thm:mnd-manes (Manes)
Sia $X$ uno spazio compatto di Hausdorff. Allora $(X, \lim)$ è un'algebra per la monade degli ultrafiltri, e ogni applicazione continua tra spazi compatti di Hausdorff è un morfismo di algebre. Viceversa, ogni algebra $(X, a)$ deriva in questo modo da esattamente una topologia compatta di Hausdorff su $X$, e ogni morfismo di algebre è continuo. Quindi la categoria di Eilenberg-Moore della monade degli ultrafiltri è isomorfa a $\mathsf{CHaus}$.
:::

::: proof
Dimostriamo i primi due enunciati, e @exr:mnd-manes dimostra il viceversa. Sia $a = \lim$. L'ultrafiltro principale di $x$ contiene ogni intorno di $x$, quindi converge a $x$, e $a \circ \eta_X = 1$.

Sia $\mathfrak{U}$ un ultrafiltro su $\beta X$ e sia $y = a(\beta a(\mathfrak{U}))$. Sia $V$ un insieme aperto con $y \in V$. Poiché $\beta a(\mathfrak{U})$ converge a $y$, l'insieme $a^{-1}(V) = \{\mathcal{F} : \lim \mathcal{F} \in V\}$ sta in $\mathfrak{U}$. Se $\lim \mathcal{F} \in V$, allora $V \in \mathcal{F}$, poiché $V$ è aperto. Quindi $a^{-1}(V) \subseteq \widehat{V}$, e $\widehat{V} \in \mathfrak{U}$. Ciò dice che $V \in \mu_X(\mathfrak{U})$. Quindi $\mu_X(\mathfrak{U})$ converge a $y$, e $a(\mu_X(\mathfrak{U})) = y$ per l'unicità del limite. Questa è la legge associativa.

Sia $f \colon X \to Y$ continua. Se $\mathcal{U}$ converge a $x$, allora $f(\mathcal{U})$ converge a $f(x)$ (@thm:fil-closure-filters). Quindi $f(\lim \mathcal{U}) = \lim \beta f(\mathcal{U})$, il che dice che $f$ è un morfismo di algebre.
:::

::: lean thm:mnd-manes
:::

Seguono tre casi.

1. Uno spazio finito discreto è compatto di Hausdorff. Qui $\beta X = X$ e l'applicazione di struttura è l'inversa di $\eta_X$.
2. In $[0, 1]$, un ultrafiltro che contiene gli insiemi $[0, 1/n)$ per ogni $n$ tende a $0$. L'applicazione di struttura seleziona il limite, come una successione seleziona il proprio limite.
3. L'algebra libera $(\beta X, \mu_X)$ è la compattificazione di Stone-Čech dello spazio discreto $X$, con gli insiemi $\widehat{A}$ come base di aperti. Per $X$ finito è $X$.

Il funtore dimenticante $\mathsf{CHaus} \to \mathsf{Set}$ è l'inclusione in $\mathsf{Top}$ seguita da $U$. Entrambi hanno aggiunti sinistri (@prop:aft-stone-cech, @prop:adj-discrete-indiscrete), quindi questo ha un aggiunto sinistro (@prop:adj-compose). La sua monade è la monade degli ultrafiltri (@exr:mnd-chaus), quindi per il teorema di Manes il funtore è monadico. Quindi uno spazio compatto di Hausdorff è un insieme con un'operazione di arità infinita, il limite di un ultrafiltro, soggetta a due leggi.

::: check chk:mnd-ultrafilter
1. Per $X = \{a, b\}$ e $A = \{a\}$, cos'è $\widehat{A} \subseteq \beta X$?
2. Perché nessun ultrafiltro su $\mathbb{N}$ che contiene tutti gli insiemi con complementare finito sta nell'immagine di $\eta_{\mathbb{N}}$?
3. Lo spazio $(0, 1]$ è di Hausdorff. Trova un ultrafiltro su di esso senza limite.
:::
