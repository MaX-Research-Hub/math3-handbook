---
title: Scheletri
source: content/F6-category-theory/03-equivalences/05-eqv-skeleton.md
source_hash: "c667066d"
translator: agent
reviewed_by: ""
---

Gli esempi della sezione precedente hanno sostituito una categoria con una più piccola, con un solo oggetto per ogni classe di oggetti isomorfi. Questo funziona per ogni categoria.

## Categorie scheletriche e scheletri

::: definition def:eqv-skeleton (Categoria scheletrica, scheletro)
Una categoria è una **categoria scheletrica** quando due oggetti isomorfi qualsiasi al suo interno sono uguali. Uno **scheletro** di una categoria $\mathcal{C}$ è una sottocategoria piena $\mathcal{S}$ di $\mathcal{C}$ che è scheletrica e contiene un oggetto isomorfo a ogni oggetto di $\mathcal{C}$.
:::

::: lean def:eqv-skeleton
:::

Quindi uno scheletro ha esattamente un oggetto per ogni classe di oggetti isomorfi di $\mathcal{C}$, e tutti i morfismi di $\mathcal{C}$ fra questi oggetti.

::: example ex:eqv-skeletons (Scheletri)
1. *Insiemi.* La sottocategoria piena di $\mathsf{FinSet}$ formata dagli insiemi $\{0, 1, \dots, n - 1\}$, per $n \ge 0$, è uno scheletro. Due insiemi finiti sono isomorfi esattamente quando hanno lo stesso numero di elementi.
2. *Spazi.* La sottocategoria piena di $\mathsf{FinVect}_K$ formata dagli spazi $K^n$ è uno scheletro, per la dimensione. Il funtore $M$ del @thm:eqv-mat-vect è una biiezione dagli oggetti di $\mathrm{Mat}_K$ a questa categoria ed è pienamente fedele. Quindi questo scheletro è isomorfo a $\mathrm{Mat}_K$ per la @prop:eqv-iso-bijective.
3. *Ordini.* Un ordine parziale è scheletrico per la @prop:cat-poset-iso. Per un preordine $P$, un insieme di rappresentanti delle classi, con l'ordine di $P$, è uno scheletro, ed è isomorfo all'insieme parzialmente ordinato $P/{\sim}$ dell'@ex:eqv-preorder.
4. *Gruppoidi.* La sottocategoria piena di $\mathcal{B}_n$ formata dall'unico insieme $[n]$ è uno scheletro di $\mathcal{B}_n$. È la categoria $\mathsf{B}S_n$.
:::

## Ogni categoria è equivalente a uno scheletro

::: theorem thm:eqv-skeleton (Teorema dello scheletro)
Ogni categoria $\mathcal{C}$ ha uno scheletro, e l'inclusione di uno scheletro $\mathcal{S}$ in $\mathcal{C}$ è un'equivalenza di categorie. Due scheletri qualsiasi di $\mathcal{C}$ sono isomorfi.
:::

::: proof
L'isomorfismo fra oggetti è una relazione di equivalenza, per la @prop:cat-iso-compose. Scegliamo un oggetto in ogni classe, una scelta su una classe per un $\mathcal{C}$ grande (@sec:eqv-equivalence), e sia $\mathcal{S}$ la sottocategoria piena formata dagli oggetti scelti. Due oggetti scelti diversi appartengono a classi diverse, quindi $\mathcal{S}$ è scheletrica, e ogni oggetto di $\mathcal{C}$ è isomorfo all'oggetto scelto della sua classe. Quindi $\mathcal{S}$ è uno scheletro.

Sia $\mathcal{S}$ uno scheletro qualsiasi. Il suo funtore di inclusione $I$ è pienamente fedele, poiché $\mathcal{S}$ è una sottocategoria piena, e ogni oggetto di $\mathcal{C}$ è isomorfo a un oggetto di $\mathcal{S}$. Per il @thm:eqv-criterion, $I$ è un'equivalenza.

Sia $\mathcal{S}'$ un secondo scheletro, con inclusione $I'$. Per la @prop:eqv-inverse e la @prop:eqv-compose, esiste un'equivalenza $F \colon \mathcal{S} \to \mathcal{S}'$, composto di $I$ con un'equivalenza inversa di $I'$. Per il @thm:eqv-criterion, $F$ è pienamente fedele e ogni oggetto di $\mathcal{S}'$ è isomorfo a qualche $F(X)$, quindi vi è uguale, poiché $\mathcal{S}'$ è scheletrica. Quindi $F$ è suriettivo sugli oggetti. Se $F(X) = F(X')$, allora $X \cong X'$ per il @lem:eqv-reflect, quindi $X = X'$, poiché $\mathcal{S}$ è scheletrica. Quindi $F$ è una biiezione sugli oggetti, ed è un isomorfismo per la @prop:eqv-iso-bijective.
:::

::: lean thm:eqv-skeleton
:::

Lo stesso ragionamento dimostra un fatto generale: un'equivalenza fra due categorie scheletriche è un isomorfismo. Quindi l'@exr:eqv-skeletons-iso mostra che due categorie sono equivalenti esattamente quando i loro scheletri sono isomorfi. A meno di equivalenza, una categoria è determinata da un suo scheletro, e lo scheletro è determinato a meno di isomorfismo. La @fig:eqv-skeleton mostra uno scheletro degli insiemi finiti.

::: figure fig:eqv-skeleton {fig=f6-eqv-skeleton width=0.85}
Uno scheletro degli insiemi finiti, disegnato per gli insiemi con al massimo tre elementi. A sinistra: alcuni insiemi finiti, raggruppati per numero di elementi. A destra: lo scheletro, con un insieme $\{0, \dots, n - 1\}$ per ogni $n$, etichettato con il numero di applicazioni da $m$ a $n$, che è $n^m$. Il programma costruisce tutte le applicazioni fra gli insiemi $\{0, \dots, n - 1\}$ con $n \le 4$, verifica che ce ne siano $n^m$ da $m$ a $n$ e $499$ in totale, e verifica che due qualsiasi di questi insiemi non sono isomorfi.
:::

Uno scheletro è più piccolo della categoria, spesso molto più piccolo. $\mathsf{FinSet}$ ha una classe propria di oggetti, e il suo scheletro ha un oggetto per ogni numero naturale. Uno scheletro rende anche possibile il conteggio. Nello scheletro di $\mathsf{FinSet}$ ci sono $n^m$ morfismi da $m$ a $n$, con $0^0 = 1$ per l'applicazione vuota.

Uno scheletro ha un prezzo. Richiede una scelta in ogni classe, e la scelta non è naturale. Per una categoria piccola questo è l'assioma della scelta. In Mathlib gli oggetti di `Skeleton` sono le classi di oggetti isomorfi, e `Quotient.out` sceglie un elemento di ogni classe per i morfismi. Per un preordine, `ThinSkeleton` è l'insieme parzialmente ordinato delle classi, e non richiede alcuna scelta.

## Calcolare uno scheletro

Per una categoria finita, il @thm:eqv-skeleton è un algoritmo. La funzione `Classes` ordina gli oggetti in classi di oggetti isomorfi, cercando un morfismo con un inverso. Poi `Skeleton` conserva il primo oggetto di ogni classe e tutti i morfismi fra gli oggetti conservati, e li rinumera.

::: algorithm alg:eqv-skeleton (Scheletro di una categoria finita)
1. ordina gli oggetti in classi di oggetti isomorfi, e conserva il primo oggetto di ogni classe
2. per ogni morfismo $f$ di $\mathcal{C}$
3. | se la sua sorgente e la sua destinazione sono conservate, conserva $f$ e assegnagli un nuovo numero
4. le identità degli oggetti conservati sono morfismi conservati
5. il composto di due morfismi conservati è il nuovo numero del loro composto in $\mathcal{C}$
:::

::: lean alg:eqv-skeleton
:::

```go file=examples/F6/equiv/equiv.go region=skeleton
var reps []int // the chosen object of each class
for _, cl := range Classes(c) {
    reps = append(reps, cl[0])
}
where := map[int]int{} // object of c -> object of the skeleton
for i, x := range reps {
    where[x] = i
}
s := &fincat.Cat{Objects: len(reps), Id: make([]int, len(reps))}
var keep []int         // morphism of the skeleton -> morphism of c
index := map[int]int{} // morphism of c -> morphism of the skeleton
for f := 0; f < c.Morphisms(); f++ {
    x, okx := where[c.Src[f]]
    y, oky := where[c.Tgt[f]]
    if okx && oky { // full: every morphism between chosen objects
        index[f] = len(keep)
        keep = append(keep, f)
        s.Src = append(s.Src, x)
        s.Tgt = append(s.Tgt, y)
        s.Names = append(s.Names, c.Name(f))
    }
}
for i, x := range reps {
    s.Id[i] = index[c.Id[x]]
}
s.Comp = make([][]int, len(keep))
for g := range keep {
    s.Comp[g] = make([]int, len(keep))
    for f := range keep {
        s.Comp[g][f] = fincat.None
        if s.Tgt[f] == s.Src[g] {
            s.Comp[g][f] = index[c.Comp[keep[g]][keep[f]]]
        }
    }
}
```

Il composto di due morfismi conservati ha sorgente e destinazione conservati, quindi è conservato, e la sottocategoria è chiusa per composizione. Il test `TestGroupoidWithTwoClasses` prende il preordine su sei oggetti con $x \le y$ quando $x$ e $y$ sono entrambi minori di $3$ o entrambi almeno $3$. Ha due classi. Lo scheletro ha due oggetti e due morfismi, le identità, e `IsEquivalence` conferma che l'inclusione è un'equivalenza. Il test `TestDivisorsOfTwelveAreSkeletal` verifica che l'insieme parzialmente ordinato dei divisori di $12$ sia il proprio scheletro.

::: check chk:eqv-skeleton
1. Descrivi uno scheletro della categoria dei gruppi finiti di ordine al massimo $4$ e tutti gli omomorfismi. Quanti oggetti ha?
2. La categoria $\mathsf{B}M$ di un monoide $M$ è scheletrica?
3. Sia $\mathcal{C}$ la categoria con due oggetti $a$, $b$ ed esattamente un morfismo fra due oggetti qualsiasi. Che cos'è uno scheletro di $\mathcal{C}$?
:::
