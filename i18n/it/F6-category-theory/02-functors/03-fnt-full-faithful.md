---
title: Funtori pienamente fedeli
source: content/F6-category-theory/02-functors/03-fnt-full-faithful.md
source_hash: "767ef4c7"
translator: agent
reviewed_by: ""
---

Un funtore $F \colon \mathcal{C} \to \mathcal{D}$ assegna, per ogni coppia di oggetti $X$ e $Y$, un'applicazione tra insiemi Hom
$$ \mathcal{C}(X, Y) \to \mathcal{D}(F(X), F(Y)) , \qquad f \mapsto F(f) . $$
Un funtore può perdere morfismi, mandandone due nello stesso, e può non raggiungerli tutti, arrivando solo ad alcuni di quelli tra le immagini. Queste applicazioni tra insiemi Hom, una per ogni coppia di oggetti, misurano entrambi gli aspetti.

## Le definizioni

::: definition def:fnt-full-faithful (Fedele, pieno e pienamente fedele)
Un funtore $F \colon \mathcal{C} \to \mathcal{D}$ è

1. un **funtore fedele** quando ogni applicazione $\mathcal{C}(X, Y) \to \mathcal{D}(F(X), F(Y))$ è iniettiva;
2. un **funtore pieno** quando ognuna di queste applicazioni è suriettiva;
3. un **funtore pienamente fedele** quando ognuna di queste applicazioni è biiettiva.
:::

::: lean def:fnt-full-faithful
:::

Le condizioni riguardano le applicazioni tra insiemi Hom, una coppia di oggetti alla volta. Un funtore fedele può mandare due oggetti diversi nello stesso oggetto, e un funtore pieno può lasciare fuori oggetti. Quindi un funtore fedele non è necessariamente iniettivo sull'insieme di tutti i morfismi di $\mathcal{C}$.

::: example ex:fnt-full-faithful (Fedele e pieno)
1. I funtori dimenticanti $\mathsf{Grp} \to \mathsf{Set}$, $\mathsf{Ring} \to \mathsf{Set}$ e $\mathsf{Top} \to \mathsf{Set}$ sono fedeli: due omomorfismi o due applicazioni continue con gli stessi estremi e la stessa applicazione sottostante sono uguali. Non sono pieni. L'applicazione $\mathbb{Z}/2 \to \mathbb{Z}/2$ che scambia $0$ e $1$ non è un omomorfismo. L'applicazione identità da $\{0, 1\}$ con la topologia indiscreta a $\{0, 1\}$ con la topologia discreta non è continua.
2. L'inclusione $\mathsf{Ab} \to \mathsf{Grp}$ è pienamente fedele. Un omomorfismo tra gruppi abeliani è un morfismo di $\mathsf{Ab}$, poiché $\mathsf{Ab}$ è una sottocategoria piena. L'inclusione di qualsiasi sottocategoria piena è pienamente fedele.
3. $\pi_0 \colon \mathsf{Top} \to \mathsf{Set}$ non è fedele. L'identità di $[0, 1]$ e l'applicazione costante di valore $0$ sono due applicazioni diverse $[0, 1] \to [0, 1]$. L'intervallo ha una sola componente connessa per cammini, quindi entrambe vanno nell'identità di un insieme con un punto.
4. Il funtore libero $\mathsf{Set} \to \mathsf{Vect}_K$ è fedele ma non pieno. Basi diverse danno applicazioni lineari diverse. Ma per un insieme non vuoto $S$ l'applicazione nulla $K^{(S)} \to K^{(S)}$ non è immagine di nessuna applicazione, poiché l'immagine di un'applicazione tra insiemi manda ogni vettore della base in un vettore della base.
:::

La prima parte dell'esempio ha un nome, perché molte categorie sono munite di un tale funtore.

::: definition def:fnt-concrete (Categoria concreta)
Una **categoria concreta** è una categoria $\mathcal{C}$ insieme a un funtore fedele $U \colon \mathcal{C} \to \mathsf{Set}$.
:::

::: lean def:fnt-concrete
:::

In una categoria concreta i morfismi da $X$ a $Y$ sono, attraverso $U$, alcune delle applicazioni da $U(X)$ a $U(Y)$. Questo rende precisa l'espressione «insiemi con struttura» del Capitolo 1 (@ex:cat-concrete). Ogni categoria piccola è concreta, per la costruzione del punto 2 dell'@exr:cat-freyd-outline. Freyd ha dimostrato che la categoria omotopica degli spazi puntati non è concreta [@freyd1970].

## Matrici e spazi vettoriali

La categoria $\mathrm{Mat}_K$ del Capitolo 1 ha come oggetti i numeri $n \ge 0$, e come morfismi da $n$ a $m$ le matrici $m \times n$ su $K$ (@def:cat-matrices). Una matrice agisce su vettori colonna, e questa azione è un funtore in $\mathsf{Vect}_K$.

::: proposition prop:fnt-mat-vect (Le matrici sono applicazioni lineari)
La regola che manda $n$ in $K^n$ e una matrice $A$ di tipo $m \times n$ nell'applicazione lineare $x \mapsto Ax$ da $K^n$ a $K^m$ è un funtore pienamente fedele $\mathrm{Mat}_K \to \mathsf{Vect}_K$.
:::

::: proof
La matrice identità dà l'applicazione identità, e $(BA)x = B(Ax)$, quindi la regola è un funtore. Un'applicazione lineare $T \colon K^n \to K^m$ è $x \mapsto Ax$ per esattamente una matrice $A$: la matrice le cui colonne sono $T(e_1), \dots, T(e_n)$ (@thm:matrix-of-map, la cui dimostrazione vale su qualsiasi campo $K$). Quindi ogni applicazione tra insiemi Hom è una biiezione.
:::

::: lean prop:fnt-mat-vect
:::

Il funtore non è un isomorfismo di categorie. Uno spazio di dimensione $n$ che non è $K^n$, come i polinomi di grado minore di $n$, non è immagine di alcun oggetto. Ma ogni spazio di dimensione finita è isomorfo a un'immagine, e il Capitolo 3 mostra che questo basta per rendere $\mathrm{Mat}_K$ e gli spazi di dimensione finita equivalenti.

## Contare gli insiemi Hom

Per le categorie finite, la definizione si controlla su ogni coppia di oggetti: si raccolgono le immagini dei morfismi $x \to y$ e se ne confronta il numero con il numero dei morfismi $x \to y$ e con quello dei morfismi $F(x) \to F(y)$.

::: algorithm alg:fnt-full-faithful (Un funtore è fedele? È pieno?)
1. per ogni coppia di oggetti $x, y$ di $\mathcal{C}$
2. | sia $I$ l'insieme dei $F(f)$ per $f \colon x \to y$
3. | se due morfismi $x \to y$ hanno la stessa immagine, $F$ non è fedele
4. | se $I$ ha meno elementi di $\mathcal{D}(F(x), F(y))$, $F$ non è pieno
:::

::: lean alg:fnt-full-faithful
:::

```go file=examples/F6/functors/functors.go region=faithful
for x := 0; x < C.Objects; x++ {
    for y := 0; y < C.Objects; y++ {
        image := map[int]bool{}
        for _, f := range C.Hom(x, y) {
            if image[F.Mor[f]] {
                faithful = false // two morphisms x → y with the same image
            }
            image[F.Mor[f]] = true
        }
        if len(image) < len(D.Hom(F.Ob[x], F.Ob[y])) {
            full = false // a morphism F(x) → F(y) that is not an image
        }
    }
}
```

Il test `TestFullFaithful` verifica due piccoli casi. Il funtore dalla coppia parallela a $\mathsf{2}$, che manda entrambi gli archi paralleli sull'unico arco $0 \to 1$, è pieno ma non fedele. Il funtore da $\mathsf{2}$ alla coppia parallela, che manda l'arco su uno dei due archi paralleli, è fedele ma non pieno.

::: check chk:fnt-full-faithful
1. Il funtore dimenticante $\mathsf{Ring} \to \mathsf{Ab}$ è fedele? È pieno?
2. Un funtore tra le categorie di due preordini è sempre fedele. Perché?
3. Il funtore di abelianizzazione $\mathsf{Grp} \to \mathsf{Ab}$ è fedele?
:::
