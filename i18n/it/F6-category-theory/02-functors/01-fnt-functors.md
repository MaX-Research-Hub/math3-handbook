---
title: Funtori
source: content/F6-category-theory/02-functors/01-fnt-functors.md
source_hash: "e83a5285"
translator: agent
reviewed_by: ""
---

Un omomorfismo di gruppi rispetta il prodotto e l'unità. Un funtore è la stessa idea un livello più in alto: un'applicazione tra categorie che rispetta la composizione e le identità.

## La definizione

::: definition def:fnt-functor (Funtore)
Siano $\mathcal{C}$ e $\mathcal{D}$ categorie. Un **funtore** $F \colon \mathcal{C} \to \mathcal{D}$ assegna

1. a ogni oggetto $X$ di $\mathcal{C}$ un oggetto $F(X)$ di $\mathcal{D}$, e
2. a ogni morfismo $f \colon X \to Y$ di $\mathcal{C}$ un morfismo $F(f) \colon F(X) \to F(Y)$ di $\mathcal{D}$,

tali che $F(1_X) = 1_{F(X)}$ per ogni oggetto $X$, e $F(g \circ f) = F(g) \circ F(f)$ ogniqualvolta $g \circ f$ sia definito.
:::

::: lean def:fnt-functor
:::

Spesso scriviamo $FX$ e $Ff$ per $F(X)$ e $F(f)$. Le due leggi dicono che $F$ manda ogni diagramma commutativo di $\mathcal{C}$ in un diagramma commutativo di $\mathcal{D}$. Un triangolo $h = g \circ f$ viene mandato al triangolo $F(h) = F(g) \circ F(f)$.

Due funtori esistono sempre. Il funtore identità $1_{\mathcal{C}}$ manda ogni oggetto e ogni morfismo in sé stesso. Per un oggetto $D$ di $\mathcal{D}$, il funtore costante di valore $D$ manda ogni oggetto in $D$ e ogni morfismo in $1_D$. Due funtori $F \colon \mathcal{C} \to \mathcal{D}$ e $G \colon \mathcal{D} \to \mathcal{E}$ hanno un composto $G \circ F$, con $(G \circ F)(X) = G(F(X))$ e $(G \circ F)(f) = G(F(f))$. È un funtore, poiché $G(F(g \circ f)) = G(F(g) \circ F(f)) = G(F(g)) \circ G(F(f))$, e lo stesso vale per le identità.

## Funtori dimenticanti e liberi

::: example ex:fnt-forgetful (Funtori dimenticanti)
Un **funtore dimenticante** conserva una parte della struttura di un oggetto e dimentica il resto.

1. $U \colon \mathsf{Grp} \to \mathsf{Set}$ manda un gruppo nel suo insieme degli elementi e un omomorfismo nella sua applicazione. Le identità vanno nelle applicazioni identità, e il composto degli omomorfismi è il composto delle loro applicazioni.
2. $\mathsf{Ring} \to \mathsf{Ab}$ manda un anello $R$ nel gruppo abeliano $(R, +)$ e dimentica il prodotto. Un omomorfismo di anelli rispetta le somme, quindi è un omomorfismo dei gruppi additivi.
3. $\mathsf{Top} \to \mathsf{Set}$ dimentica la topologia, e $\mathsf{Vect}_K \to \mathsf{Ab}$ dimentica gli scalari.
4. $\mathsf{Ab} \to \mathsf{Grp}$ dimentica che il prodotto è commutativo. Questo funtore manda ogni oggetto e ogni morfismo in sé stesso, come fa l'inclusione di una sottocategoria.
:::

L'altra direzione è più difficile, perché la struttura deve essere costruita. Un **funtore libero** costruisce l'oggetto libero su un insieme.

::: example ex:fnt-free (Funtori liberi)
1. Il gruppo libero dà un funtore $F \colon \mathsf{Set} \to \mathsf{Grp}$. Un insieme $S$ va nel gruppo $F(S)$ delle parole ridotte in $S$ (A3, Capitolo 11). Un'applicazione $f \colon S \to T$ va nell'omomorfismo $F(f) \colon F(S) \to F(T)$ che sostituisce ogni lettera $s$ con $f(s)$ e riduce. Per la proprietà universale, $F(f)$ è l'unico omomorfismo che coincide con $f$ sulle lettere. Le leggi del funtore seguono da questa unicità: sia $F(g) \circ F(f)$ sia $F(g \circ f)$ coincidono con $g \circ f$ sulle lettere.
2. Lo spazio vettoriale libero dà $\mathsf{Set} \to \mathsf{Vect}_K$. Un insieme $S$ va nello spazio $K^{(S)}$ delle funzioni $S \to K$ che sono nulle fuori da un insieme finito, con base $e_s$, $s \in S$. Un'applicazione $f$ va nell'applicazione lineare con $e_s \mapsto e_{f(s)}$.
3. Allo stesso modo il gruppo abeliano libero $\mathbb{Z}^{(S)}$ dà $\mathsf{Set} \to \mathsf{Ab}$.
:::

Il gruppo libero nella parte (a) della @fig:cat-opening aveva due tipi di freccia, applicazioni di insiemi e omomorfismi. I funtori $F$ e $U$ collegano i due tipi. Il Capitolo 6 mostra che formano una coppia di funtori aggiunti.

## Funtori dai libri precedenti

::: example ex:fnt-functors (Altri funtori)
1. *Abelianizzazione.* Manda un gruppo $G$ in $G/G'$, il suo più grande quoziente abeliano (@prop:hom-abelianization). Un omomorfismo $f \colon G \to H$ manda i commutatori in commutatori, quindi $f(G') \subseteq H'$, e $f$ induce $\bar f \colon G/G' \to H/H'$, $gG' \mapsto f(g)H'$. Le leggi valgono perché $\bar f$ è calcolata sui rappresentanti. Questo è un funtore $\mathsf{Grp} \to \mathsf{Ab}$.
2. *Componenti connesse per cammini.* Manda uno spazio $X$ nell'insieme $\pi_0(X)$ delle sue componenti connesse per cammini (@def:tcon-path-component). Un'applicazione continua $f \colon X \to Y$ manda un cammino da $x$ a $x'$ in un cammino da $f(x)$ a $f(x')$. Quindi manda ogni componente connessa per cammini in una componente connessa per cammini, e dà un'applicazione $\pi_0(f) \colon \pi_0(X) \to \pi_0(Y)$. Questo è un funtore $\pi_0 \colon \mathsf{Top} \to \mathsf{Set}$.
3. *Insieme delle parti.* Manda un insieme $X$ nel suo insieme delle parti $\mathcal{P}(X)$, e un'applicazione $f \colon X \to Y$ nell'immagine diretta $\mathcal{P}(f) \colon S \mapsto f(S)$. Allora $\mathcal{P}(g \circ f)(S) = g(f(S))$ e $\mathcal{P}(1_X)(S) = S$. Questo è il funtore covariante delle parti $\mathsf{Set} \to \mathsf{Set}$.
4. *Monoidi e preordini.* Siano $M$ e $N$ monoidi. Un funtore $\mathsf{B}M \to \mathsf{B}N$ manda l'unico oggetto nell'unico oggetto, e i morfismi, gli elementi di $M$, negli elementi di $N$. Le leggi dicono $F(1) = 1$ e $F(ab) = F(a) F(b)$. Quindi un funtore $\mathsf{B}M \to \mathsf{B}N$ è un omomorfismo di monoidi. Allo stesso modo, un funtore tra le categorie di due preordini è un'applicazione monotona, come nella @fig:fnt-functor: se $x \le y$ c'è una freccia $x \to y$, quindi c'è una freccia $F(x) \to F(y)$.
:::

## Ciò che un funtore conserva

Un funtore conserva ogni equazione tra composti. Ogni nozione del Capitolo 1 definita mediante una tale equazione si conserva anch'essa.

::: proposition prop:fnt-preserves-iso (I funtori conservano gli isomorfismi)
Sia $F \colon \mathcal{C} \to \mathcal{D}$ un funtore. Se $f \colon X \to Y$ è un isomorfismo di $\mathcal{C}$, allora $F(f)$ è un isomorfismo di $\mathcal{D}$, e $F(f)^{-1} = F(f^{-1})$. Quindi $X \cong Y$ implica $F(X) \cong F(Y)$.
:::

::: proof
$F(f^{-1}) \circ F(f) = F(f^{-1} \circ f) = F(1_X) = 1_{F(X)}$, e allo stesso modo $F(f) \circ F(f^{-1}) = 1_{F(Y)}$.
:::

::: lean prop:fnt-preserves-iso
:::

La proposizione è un modo rapido per mostrare che due oggetti non sono isomorfi. Gli spazi $\mathbb{R}$ e $\mathbb{R} \setminus \{0\}$ non sono omeomorfi, poiché $\pi_0$ li manda in insiemi con $1$ e $2$ elementi. I gruppi $S_3$ e $\mathbb{Z}/6$ non sono isomorfi, poiché l'abelianizzazione li manda in $\mathbb{Z}/2$ e $\mathbb{Z}/6$. L'esercizio in Lean alla fine del capitolo dimostra la proposizione in Mathlib.

La stessa dimostrazione mostra che un funtore conserva i monomorfismi scissi e gli epimorfismi scissi. Non conserva tutti i monomorfismi. Nella categoria $\mathsf{2}$ la freccia $u \colon 0 \to 1$ è un monomorfismo, come ogni freccia di un preordine. Sia $F \colon \mathsf{2} \to \mathsf{Set}$ che manda $0$ in $\{a, b\}$, $1$ in $\{c\}$ e $u$ nell'applicazione costante. Questo è un funtore, e $F(u)$ non è iniettiva, quindi non è un monomorfismo di $\mathsf{Set}$.

## Verificare un funtore

Per categorie finite le leggi sono un controllo finito. Il pacchetto `functors` memorizza un funtore come due liste: l'immagine di ogni oggetto e l'immagine di ogni morfismo, come numeri nelle tabelle di `fincat`.

::: algorithm alg:fnt-check (Un'applicazione di categorie finite è un funtore?)
1. per ogni morfismo $f \colon x \to y$ di $\mathcal{C}$
2. | se $F(f)$ non va da $F(x)$ a $F(y)$, restituisci «no»
3. per ogni oggetto $x$ di $\mathcal{C}$
4. | se $F(1_x) \neq 1_{F(x)}$, restituisci «no»
5. per ogni coppia $g, f$ con $g \circ f$ definito
6. | se $F(g \circ f) \neq F(g) \circ F(f)$, restituisci «no»
7. restituisci «un funtore»
:::

::: lean alg:fnt-check
:::

```go file=examples/F6/functors/functors.go region=fcheck
for f := range C.Src {
    if D.Src[F.Mor[f]] != F.Ob[C.Src[f]] || D.Tgt[F.Mor[f]] != F.Ob[C.Tgt[f]] {
        return fmt.Errorf("F(%s) does not go from F(source) to F(target)", C.Name(f))
    }
}
for x := 0; x < C.Objects; x++ {
    if F.Mor[C.Id[x]] != D.Id[F.Ob[x]] {
        return fmt.Errorf("F does not send the identity of %d to an identity", x)
    }
}
for g := range C.Src {
    for f := range C.Src {
        if gf := C.Comp[g][f]; gf != fincat.None && F.Mor[gf] != D.Comp[F.Mor[g]][F.Mor[f]] {
            return fmt.Errorf("F(%s ∘ %s) is not F(%s) ∘ F(%s)", C.Name(g), C.Name(f), C.Name(g), C.Name(f))
        }
    }
}
```

Il test `TestMonotoneMapIsAFunctor` costruisce il funtore della @fig:fnt-functor e lo verifica. Il test `TestBrokenFunctor` manda la coppia parallela in sé stessa, manda l'identità dell'oggetto $1$ nell'identità di $0$, e vede fallire il controllo. Quel morfismo non va da $F(1)$ a $F(1)$. Per categorie con $m$ morfismi il controllo esegue circa $m^2$ passi.

::: check chk:fnt-functors
1. Che cosa fa il funtore di abelianizzazione sull'omomorfismo $S_3 \to \{\pm 1\}$ che manda una permutazione nel suo segno?
2. Sia $F \colon \mathsf{B}(\mathbb{Z}, +) \to \mathsf{B}(\mathbb{Z}, +)$ che manda $n$ in $3n$. $F$ è un funtore? E $n \mapsto n + 1$?
3. Usa $\pi_0$ per mostrare che la circonferenza e la figura a otto non sono omeomorfe allo spazio di due circonferenze disgiunte.
:::
