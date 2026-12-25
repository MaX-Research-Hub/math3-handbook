---
title: Trasformazioni naturali
source: content/F6-category-theory/02-functors/05-fnt-natural.md
source_hash: "0acad644"
translator: agent
reviewed_by: ""
---

Due funtori con la stessa sorgente e la stessa destinazione possono essere confrontati oggetto per oggetto. Una trasformazione naturale è un tale confronto che commuta con ogni morfismo. Rende precisa la parola «naturale» che A2 usava per l'applicazione da uno spazio al suo biduale.

## La definizione

::: definition def:fnt-natural (Trasformazione naturale)
Siano $F, G \colon \mathcal{C} \to \mathcal{D}$ funtori. Una **trasformazione naturale** $\alpha \colon F \Rightarrow G$ assegna a ogni oggetto $X$ di $\mathcal{C}$ un morfismo $\alpha_X \colon F(X) \to G(X)$ di $\mathcal{D}$, tale che per ogni morfismo $f \colon X \to Y$ di $\mathcal{C}$
$$ G(f) \circ \alpha_X = \alpha_Y \circ F(f) . $$
Il morfismo $\alpha_X$ è la componente di $\alpha$ in $X$. L'equazione è il quadrato di naturalità di $f$.
:::

::: lean def:fnt-natural
:::

La metà sinistra della @fig:fnt-naturality disegna il quadrato. Andando a destra e poi in basso, oppure in basso e poi a destra, si ottiene lo stesso morfismo $F(X) \to G(Y)$. Le componenti sono scelte una alla volta, e i quadrati legano tra loro le scelte.

::: figure fig:fnt-naturality {fig=f6-fnt-naturality width=0.9}
A sinistra: il quadrato di naturalità di un morfismo $f \colon X \to Y$ per $\alpha \colon F \Rightarrow G$. A destra: il quadrato per l'applicazione singoletto $\eta_X \colon X \to \mathcal{P}(X)$, $x \mapsto \{x\}$, dal funtore identità di $\mathsf{Set}$ al funtore delle parti. Entrambi i cammini mandano $x$ in $\{f(x)\}$. Il programma verifica il quadrato per ogni applicazione tra insiemi con al massimo tre elementi.
:::

La metà destra della figura è il primo esempio. Le applicazioni singoletto $\eta_X \colon X \to \mathcal{P}(X)$ formano una trasformazione naturale $\eta \colon 1_{\mathsf{Set}} \Rightarrow \mathcal{P}$, poiché $\mathcal{P}(f)(\{x\}) = \{f(x)\} = \eta_Y(f(x))$. Il secondo esempio viene dalla teoria dei gruppi.

::: proposition prop:fnt-abelianization-natural (L'applicazione quoziente è naturale)
Le applicazioni quoziente $q_G \colon G \to G/G'$ formano una trasformazione naturale dal funtore identità di $\mathsf{Grp}$ al funtore $G \mapsto G/G'$ dell'@ex:fnt-functors, visto come funtore verso $\mathsf{Grp}$.
:::

::: proof
Sia $f \colon G \to H$ un omomorfismo, e $\bar f$ l'applicazione indotta $gG' \mapsto f(g)H'$. Allora $\bar f(q_G(g)) = f(g) H' = q_H(f(g))$ per ogni $g \in G$.
:::

::: lean prop:fnt-abelianization-natural
:::

La naturalità è una condizione forte. Le trasformazioni naturali dal funtore identità di $\mathsf{B}G$ a sé stesso sono gli elementi $a \in G$ con $g a = a g$ per ogni $g$, quindi formano il centro di $G$. Per $S_3$ ce n'è uno, l'unità. La maggior parte delle famiglie di applicazioni non è naturale.

## Il biduale

A2 ha definito l'applicazione di valutazione $E_V \colon V \to V^{**}$, $E_V(v)(\varphi) = \varphi(v)$, e ha dimostrato che è un isomorfismo quando $V$ ha dimensione finita (@thm:dual-double-dual). Il biduale è un funtore covariante $\mathsf{Vect}_K \to \mathsf{Vect}_K$: è il funtore duale applicato due volte, e manda $T$ in $T'' = (T')'$.

::: theorem thm:fnt-double-dual (Il biduale è naturale)
Le applicazioni $E_V$ formano una trasformazione naturale $E$ dal funtore identità di $\mathsf{Vect}_K$ al funtore biduale. Sugli spazi di dimensione finita ogni $E_V$ è un isomorfismo.
:::

::: proof
Sia $T \colon V \to W$ lineare, $v \in V$ e $\varphi \in W^{*}$. Allora
$$ T''(E_V(v))(\varphi) = E_V(v)(T'(\varphi)) = (\varphi \circ T)(v) = \varphi(T v) = E_W(T v)(\varphi) . $$
Quindi $T'' \circ E_V = E_W \circ T$. La seconda affermazione è il teorema di A2.
:::

::: lean thm:fnt-double-dual
:::

La @fig:fnt-double-dual disegna il quadrato per un'applicazione $\mathbb{Q}^2 \to \mathbb{Q}^3$, e il programma lo verifica su vettori e funzionali.

::: figure fig:fnt-double-dual {fig=f6-fnt-double-dual width=0.6}
Il quadrato $A'' \circ E_V = E_W \circ A$ per un'applicazione lineare $A \colon \mathbb{Q}^2 \to \mathbb{Q}^3$. Il programma verifica, per vettori di prova $v$ e una griglia di funzionali $\varphi$ su $\mathbb{Q}^3$, che entrambi i cammini danno lo stesso numero $\varphi(Av)$.
:::

Uno spazio di dimensione finita è isomorfo anche al suo duale, ma nessuna scelta di isomorfismi è naturale. Per confrontare $V$ con $V^{*}$ serve un funtore per ciascuno, e $V \mapsto V^{*}$ è contravariante. Sugli isomorfismi esiste una forma covariante: manda $T \colon V \to W$ in $(T')^{-1} \colon V^{*} \to W^{*}$. Allora una famiglia naturale $\theta_V \colon V \to V^{*}$ deve soddisfare $\theta_W \circ T = (T')^{-1} \circ \theta_V$, cioè $T' \circ \theta_W \circ T = \theta_V$, per ogni isomorfismo $T \colon V \to W$.

::: theorem thm:fnt-no-natural-dual (Nessun isomorfismo naturale con il duale)
Sia $\mathcal{V}$ la categoria degli spazi vettoriali di dimensione finita su $\mathbb{Q}$ e dei loro isomorfismi. Non esiste una famiglia di isomorfismi $\theta_V \colon V \to V^{*}$ con $T' \circ \theta_W \circ T = \theta_V$ per ogni isomorfismo $T \colon V \to W$ di $\mathcal{V}$.
:::

::: proof
Supponiamo che una tale famiglia esista. Prendiamo $V = W = \mathbb{Q}$ e $T(x) = 2x$. Per $\psi \in V^{*}$, $T'(\psi) = \psi \circ T = 2\psi$. Quindi per $v \in V$,
$$ T'(\theta_V(T v)) = 2\, \theta_V(2v) = 4\, \theta_V(v) . $$
La naturalità dà $4\, \theta_V(v) = \theta_V(v)$, quindi $\theta_V(v) = 0$ per ogni $v$. Allora $\theta_V$ non è un isomorfismo, contro l'ipotesi.
:::

::: lean thm:fnt-no-natural-dual
:::

La dimostrazione usa uno spazio e uno scalare. In termini di una forma bilineare $B(v, w) = \theta_V(v)(w)$, la naturalità afferma che $B(Tv, Tw) = B(v, w)$ per ogni isomorfismo $T$, e lo scalare $2$ moltiplica $B$ per $4$. Questa è la forma precisa dell'osservazione di A2 che l'applicazione $V \to V^{*}$ «dipende dalla base».

## Il determinante

Sia $n \ge 1$. Il gruppo lineare generale dà un funtore $\mathrm{GL}_n \colon \mathsf{CRing} \to \mathsf{Grp}$. Manda $R$ nel gruppo $\mathrm{GL}_n(R)$ delle matrici $n \times n$ su $R$ con inversa, e un omomorfismo di anelli $f$ nell'applicazione che applica $f$ a ogni elemento. Il gruppo delle unità dà un funtore $\mathsf{CRing} \to \mathsf{Grp}$, $R \mapsto R^{\times}$, con $f$ che va alla sua restrizione alle unità.

::: proposition prop:fnt-determinant (Il determinante è naturale)
Le applicazioni $\det_R \colon \mathrm{GL}_n(R) \to R^{\times}$ formano una trasformazione naturale da $\mathrm{GL}_n$ al funtore delle unità.
:::

::: proof
Ogni $\det_R$ è un omomorfismo di gruppi, per $\det(AB) = \det A \det B$, e assume valori in $R^{\times}$, poiché $\det A \det A^{-1} = 1$. Il determinante è un polinomio negli elementi con coefficienti interi, la somma sulle permutazioni di A1. Un omomorfismo di anelli $f$ rispetta somme, prodotti e gli interi. Quindi $f(\det A) = \det f(A)$, dove $f(A)$ applica $f$ agli elementi.
:::

::: lean prop:fnt-determinant
:::

La @fig:fnt-determinant disegna il quadrato per $f \colon \mathbb{Z} \to \mathbb{Z}/5$.

::: figure fig:fnt-determinant {fig=f6-fnt-determinant width=0.6}
Il quadrato del determinante $\det \circ \mathrm{GL}_2(f) = f^{\times} \circ \det$ per la riduzione $f \colon \mathbb{Z} \to \mathbb{Z}/5$. Ridurre gli elementi e poi calcolare il determinante dà la stessa unità di $\mathbb{Z}/5$ che calcolare il determinante e poi ridurlo. Il programma lo verifica per ogni matrice di $\mathrm{GL}_2(\mathbb{Z})$ con elementi tra $-3$ e $3$.
:::

## Isomorfismi naturali

::: definition def:fnt-natural-iso (Isomorfismo naturale)
Una trasformazione naturale $\alpha \colon F \Rightarrow G$ è un **isomorfismo naturale** quando ogni componente $\alpha_X$ è un isomorfismo. Allora scriviamo $F \cong G$.
:::

::: lean def:fnt-natural-iso
:::

L'applicazione del biduale è un isomorfismo naturale sugli spazi di dimensione finita. Che sia un isomorfismo si verifica oggetto per oggetto, e gli inversi sono naturali senza lavoro aggiuntivo.

::: theorem thm:fnt-componentwise-iso (Inversi delle trasformazioni naturali)
Sia $\alpha \colon F \Rightarrow G$ una trasformazione naturale. Allora $\alpha$ è un isomorfismo naturale esattamente quando esiste una trasformazione naturale $\beta \colon G \Rightarrow F$ con $\beta_X \circ \alpha_X = 1_{F(X)}$ e $\alpha_X \circ \beta_X = 1_{G(X)}$ per ogni $X$.
:::

::: proof
Se esiste un tale $\beta$, ogni $\alpha_X$ ha l'inverso $\beta_X$. Viceversa, supponiamo che ogni $\alpha_X$ sia un isomorfismo, e poniamo $\beta_X = \alpha_X^{-1}$. Per $f \colon X \to Y$, componi il quadrato $G(f) \circ \alpha_X = \alpha_Y \circ F(f)$ con $\alpha_Y^{-1}$ a sinistra e $\alpha_X^{-1}$ a destra. Si ottiene $\alpha_Y^{-1} \circ G(f) = F(f) \circ \alpha_X^{-1}$, che è il quadrato di naturalità di $\beta$.
:::

::: lean thm:fnt-componentwise-iso
:::

## Elencare le trasformazioni naturali

Tra funtori di categorie finite, le trasformazioni naturali si possono elencare. Scegli una componente per ogni oggetto, dall'insieme Hom finito $\mathcal{D}(F(x), G(x))$, e conserva le scelte per cui ogni quadrato commuta.

::: algorithm alg:fnt-natural (Elencare le trasformazioni naturali da F a G)
1. per ogni scelta di $a_x \in \mathcal{D}(F(x), G(x))$, una per ogni oggetto $x$
2. | se $G(f) \circ a_x = a_y \circ F(f)$ per ogni $f \colon x \to y$, restituisci $(a_x)$
:::

::: lean alg:fnt-natural
:::

```go file=examples/F6/functors/functors.go region=natural
var out [][]int
a := make([]int, C.Objects)
var choose func(x int)
choose = func(x int) {
    if x == C.Objects {
        for f := range C.Src {
            s, t := C.Src[f], C.Tgt[f]
            if D.Comp[G.Mor[f]][a[s]] != D.Comp[a[t]][F.Mor[f]] {
                return // the naturality square of f does not commute
            }
        }
        out = append(out, append([]int{}, a...))
        return
    }
    for _, m := range D.Hom(F.Ob[x], G.Ob[x]) {
        a[x] = m
        choose(x + 1)
    }
}
choose(0)
```

La ricerca prova ogni scelta, quindi il suo tempo è il prodotto delle grandezze degli insiemi Hom. Il test `TestCenterAsNaturalTransformations` elenca le trasformazioni naturali dal funtore identità di $\mathsf{B}G$ a sé stesso: ce n'è $1$ per $S_3$ e ce ne sono $4$ per $\mathbb{Z}/4$, gli ordini dei centri. La funzione `SetNats` conta le trasformazioni naturali tra due funtori in insiemi finiti, dove una componente è un'applicazione tra insiemi finiti.

::: check chk:fnt-natural
1. Scrivi il quadrato di naturalità di $\eta \colon 1_{\mathsf{Set}} \Rightarrow \mathcal{P}$ per l'applicazione $f \colon \{1, 2\} \to \{a\}$ e l'elemento $1$.
2. La famiglia delle applicazioni identità $X \to X$ è una trasformazione naturale da $1_{\mathsf{Set}}$ a sé stessa? La famiglia delle applicazioni $X \to \{\ast\}$ è una trasformazione naturale da $1_{\mathsf{Set}}$ al funtore costante di valore $\{\ast\}$?
3. Calcola entrambi i cammini del quadrato del determinante per la matrice con righe $(2, 1)$ e $(1, 1)$ e $f \colon \mathbb{Z} \to \mathbb{Z}/5$.
:::
