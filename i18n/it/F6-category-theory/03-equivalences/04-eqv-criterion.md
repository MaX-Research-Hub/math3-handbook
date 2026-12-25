---
title: Un criterio
source: content/F6-category-theory/03-equivalences/04-eqv-criterion.md
source_hash: "9258d021"
translator: agent
reviewed_by: ""
---

Per verificare la definizione, si deve costruire l'equivalenza inversa $G$ ed entrambi gli isomorfismi naturali. Questa sezione mostra che due proprietà di $F$ sono sufficienti. Allora $G$, $\eta$ e $\varepsilon$ si ottengono con una scelta.

## Raggiungere ogni oggetto a meno di isomorfismo

::: definition def:eqv-essentially-surjective (Essenzialmente suriettivo)
Un funtore $F \colon \mathcal{C} \to \mathcal{D}$ è **essenzialmente suriettivo** quando ogni oggetto $Y$ di $\mathcal{D}$ è isomorfo a $F(X)$ per qualche oggetto $X$ di $\mathcal{C}$.
:::

::: lean def:eqv-essentially-surjective
:::

Un funtore che è suriettivo sugli oggetti ha questa proprietà, e lo stesso vale per $M \colon \mathrm{Mat}_K \to \mathsf{FinVect}_K$, che non è suriettivo sugli oggetti: ogni $V$ è isomorfo a $K^{\dim V}$. Anche l'inclusione della sottocategoria piena di $\mathsf{FinSet}$ sugli insiemi $\{0, \dots, n - 1\}$ ha questa proprietà. L'inclusione di $\mathsf{Ab}$ in $\mathsf{Grp}$ non ce l'ha, poiché nessun gruppo abeliano è isomorfo a $S_3$.

Un funtore pienamente fedele riflette anche gli isomorfismi.

::: lemma lem:eqv-reflect (I funtori pienamente fedeli riflettono gli isomorfismi)
Sia $F$ pienamente fedele e sia $f \colon X \to X'$ un morfismo tale che $F(f)$ sia un isomorfismo. Allora $f$ è un isomorfismo. Quindi $F(X) \cong F(X')$ implica $X \cong X'$.
:::

::: proof
Poiché $F$ è pieno, $F(f)^{-1} = F(g)$ per un certo $g \colon X' \to X$. Allora $F(g \circ f) = 1_{F(X)} = F(1_X)$, e $F$ è fedele, quindi $g \circ f = 1_X$. Allo stesso modo $f \circ g = 1_{X'}$. Per la seconda affermazione, un isomorfismo $F(X) \to F(X')$ è $F(f)$ per un certo $f$, poiché $F$ è pieno.
:::

::: lean lem:eqv-reflect
:::

## Il criterio

::: theorem thm:eqv-criterion (Criterio per un'equivalenza)
Un funtore $F \colon \mathcal{C} \to \mathcal{D}$ fa parte di un'equivalenza di categorie esattamente quando è pienamente fedele ed essenzialmente suriettivo.
:::

::: proof
Sia anzitutto $(F, G, \eta, \varepsilon)$ un'equivalenza. Ogni $Y$ è isomorfo a $F(G(Y))$ tramite $\varepsilon_Y$, quindi $F$ ha la proprietà della @def:eqv-essentially-surjective. Siano $f, f' \colon X \to X'$ con $F(f) = F(f')$. La naturalità di $\eta$ dà $f = \eta_{X'}^{-1} \circ G(F(f)) \circ \eta_X$, e la stessa formula per $f'$. Quindi $f = f'$, e $F$ è fedele. Per la simmetria della @prop:eqv-inverse, anche $G$ è fedele. Ora sia $g \colon F(X) \to F(X')$ e sia $f = \eta_{X'}^{-1} \circ G(g) \circ \eta_X$. La naturalità dà $G(F(f)) = \eta_{X'} \circ f \circ \eta_X^{-1} = G(g)$. Poiché $G$ è fedele, $F(f) = g$, quindi $F$ è pieno.

Viceversa, sia $F$ pienamente fedele e sia ogni oggetto di $\mathcal{D}$ isomorfo a qualche $F(X)$. Per ogni oggetto $Y$ di $\mathcal{D}$, scegliamo un oggetto $G(Y)$ di $\mathcal{C}$ e un isomorfismo $\varepsilon_Y \colon F(G(Y)) \to Y$. Per $g \colon Y \to Y'$, il morfismo $\varepsilon_{Y'}^{-1} \circ g \circ \varepsilon_Y \colon F(G(Y)) \to F(G(Y'))$ è $F(h)$ per un unico $h \colon G(Y) \to G(Y')$, e poniamo $G(g) = h$. Questa è la @fig:eqv-criterion. Allora
$$ F(G(g') \circ G(g)) = \varepsilon_{Y''}^{-1} \circ g' \circ \varepsilon_{Y'} \circ \varepsilon_{Y'}^{-1} \circ g \circ \varepsilon_Y = F(G(g' \circ g)) , $$
e $F(G(1_Y)) = 1 = F(1_{G(Y)})$. Poiché $F$ è fedele, $G$ è un funtore. Per costruzione $\varepsilon_{Y'} \circ F(G(g)) = g \circ \varepsilon_Y$, quindi $\varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}}$ è un isomorfismo naturale.

Per $X$ in $\mathcal{C}$, sia $\eta_X \colon X \to G(F(X))$ l'unico morfismo tale che $F(\eta_X) = \varepsilon_{F(X)}^{-1}$. È un isomorfismo per il @lem:eqv-reflect. Per $f \colon X \to X'$, la naturalità di $\varepsilon$ in $F(f)$ dà
$$ F(G(F(f)) \circ \eta_X) = F(G(F(f))) \circ \varepsilon_{F(X)}^{-1} = \varepsilon_{F(X')}^{-1} \circ F(f) = F(\eta_{X'} \circ f) . $$
Poiché $F$ è fedele, $G(F(f)) \circ \eta_X = \eta_{X'} \circ f$, e $\eta$ è naturale.
:::

::: lean thm:eqv-criterion
:::

::: figure fig:eqv-criterion {fig=f6-eqv-criterion width=0.7}
Il criterio definisce $G$ su un morfismo $g \colon Y \to Y'$. Gli isomorfismi $\varepsilon_Y$ e $\varepsilon_{Y'}$, nel colore d'accento, sono scelti. La freccia superiore $\varepsilon_{Y'}^{-1} \circ g \circ \varepsilon_Y$ è $F(h)$ per un unico $h$, e $G(g)$ è quell'$h$. Il programma prende l'inclusione di $\mathsf{B}S_2$ nel gruppoide della @fig:eqv-equivalence, costruisce $G$ in questo modo e verifica che ogni $h$ esista, sia unico e che $G$ sia un funtore.
:::

## La scelta

La dimostrazione sceglie un oggetto $G(Y)$ e un isomorfismo $\varepsilon_Y$ per ogni oggetto $Y$ di $\mathcal{D}$. Per una categoria piccola questo è l'assioma della scelta per una famiglia di insiemi non vuoti. Per una categoria grande, come $\mathsf{FinVect}_K$, è una scelta su una classe, che questo libro ammette, come spiegato dopo la dimostrazione del @thm:eqv-mat-vect. Scelte diverse danno funtori $G$ diversi, e l'@exr:eqv-unique-inverse mostra che due qualsiasi di essi sono naturalmente isomorfi. Quindi l'equivalenza inversa è unica a meno di isomorfismo naturale, che è tutto ciò che la definizione può richiedere.

Il teorema dice anche che la matrice di un'applicazione lineare è una nozione canonica a meno di quella scelta. Il funtore $M$ è pienamente fedele per la @prop:fnt-mat-vect, e ogni spazio $V$ è isomorfo a $K^{\dim V}$, quindi il @thm:eqv-criterion dà di nuovo il @thm:eqv-mat-vect, con $G$ costruito dalle basi scelte.

## Verificare il criterio

Per un funtore tra categorie finite, entrambe le proprietà si controllano in un numero finito di passi. La piena fedeltà si verifica come nel Capitolo 2. Per la seconda proprietà, ogni oggetto $y$ di $\mathcal{D}$ richiede un oggetto $x$ e un isomorfismo $F(x) \to y$.

::: algorithm alg:eqv-check (Un funtore è un'equivalenza?)
1. verificare se $F$ è pienamente fedele, come nel Capitolo 2
2. per ogni oggetto $y$ di $\mathcal{D}$
3. | cercare tra gli oggetti $x$ di $\mathcal{C}$ un morfismo $F(x) \to y$ che abbia un inverso
4. | se non ce n'è nessuno, $F$ non è un'equivalenza
5. $F$ è un'equivalenza esattamente quando è pienamente fedele e la ricerca riesce per ogni $y$
:::

::: lean alg:eqv-check
:::

```go file=examples/F6/equiv/equiv.go region=check
faithful, full := functors.FullFaithful(F)
fullyFaithful = faithful && full
essSurj = true
for y := 0; y < F.D.Objects; y++ {
    hit := false
    for x := 0; x < F.C.Objects && !hit; x++ {
        for _, f := range F.D.Hom(F.Ob[x], y) {
            if _, ok := F.D.Inverse(f); ok {
                hit = true // F(x) ≅ y
                break
            }
        }
    }
    if !hit {
        essSurj = false
    }
}
```

Il test `TestTwoIsNotEquivalentToOne` prende il funtore da $\mathsf{2}$ a $\mathsf{1}$. Raggiunge ogni oggetto, ma non è pieno: l'insieme Hom da $1$ a $0$ in $\mathsf{2}$ è vuoto, mentre l'insieme Hom tra le immagini contiene l'identità. Quindi $\mathsf{2}$ e $\mathsf{1}$ non sono equivalenti tramite questo funtore, e l'@exr:eqv-two-one mostra che nessun funtore funziona.

::: check chk:eqv-criterion
1. Ogni insieme è isomorfo all'insieme sottostante di un gruppo? Ogni gruppo è isomorfo a un gruppo libero? Che cosa dicono le risposte sul funtore dimenticante $\mathsf{Grp} \to \mathsf{Set}$ e sul funtore gruppo libero?
2. L'inclusione della sottocategoria piena di $\mathsf{Ab}$ sui gruppi abeliani finiti è un'equivalenza con $\mathsf{Ab}$?
3. Sia $F \colon \mathcal{C} \to \mathcal{D}$ pienamente fedele e sia $\mathcal{D}'$ la sottocategoria piena di $\mathcal{D}$ sugli oggetti isomorfi a qualche $F(X)$. Dimostra che $F$ induce un'equivalenza $\mathcal{C} \simeq \mathcal{D}'$.
:::
