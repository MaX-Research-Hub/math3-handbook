---
title: Aggiunzioni
source: content/F6-category-theory/06-adjunctions/02-adj-definition.md
source_hash: "07df01ee"
translator: agent
reviewed_by: ""
---

Questa sezione definisce un'aggiunzione in tre modi: mediante una biiezione naturale di insiemi Hom, mediante un'unità e una counità, e mediante frecce universali. Le tre definizioni danno la stessa nozione, e ciascuna è più facile da usare in certi esempi.

## Biiezioni naturali di insiemi Hom

La biiezione della @prop:adj-free-group ha due funtori, uno in ciascuna direzione, e una biiezione di insiemi Hom che è naturale da entrambi i lati. Ecco la forma generale.

::: definition def:adj-adjunction (Aggiunzione)
Siano $\mathcal{C}$ e $\mathcal{D}$ categorie localmente piccole, e siano $F \colon \mathcal{C} \to \mathcal{D}$ e $G \colon \mathcal{D} \to \mathcal{C}$ funtori. Un'**aggiunzione** tra $F$ e $G$ è una famiglia di biiezioni
$$ \varphi_{X, Y} \colon \mathcal{D}(F(X), Y) \to \mathcal{C}(X, G(Y)) , $$
una per ogni oggetto $X$ di $\mathcal{C}$ e ogni oggetto $Y$ di $\mathcal{D}$, che è naturale in $X$ e $Y$: per tutti i morfismi $u \colon X' \to X$ in $\mathcal{C}$, $h \colon F(X) \to Y$ e $k \colon Y \to Y'$ in $\mathcal{D}$,
$$ \varphi_{X', Y'}(k \circ h \circ F(u)) = G(k) \circ \varphi_{X, Y}(h) \circ u . $$ {#eq:adj-natural}
Allora $F$ è un **aggiunto sinistro** di $G$, e $G$ è un **aggiunto destro** di $F$. Scriviamo $F \dashv G$.
:::

::: lean def:adj-adjunction
:::

Il morfismo $\varphi(h) \colon X \to G(Y)$ è la trasposta di $h \colon F(X) \to Y$, e $\varphi^{-1}(f)$ è la trasposta di $f$. Spesso omettiamo gli indici di $\varphi$. L'aggiunto sinistro $F$ è quello che appare a sinistra di un insieme Hom, al primo posto, e l'aggiunto destro $G$ appare al secondo posto.

L'equazione @eq:adj-natural vale in particolare con $u = 1_X$ e con $k = 1_Y$, e questi due casi implicano il caso generale. Quindi $\varphi$ è naturale in $X$ e in $Y$ separatamente nel senso del Capitolo 2: i due funtori $\mathcal{D}(F(-), -)$ e $\mathcal{C}(-, G(-))$ da $\mathcal{C}^{\mathrm{op}} \times \mathcal{D}$ a $\mathsf{Set}$ sono naturalmente isomorfi. Anche la biiezione inversa è naturale: applicando $\varphi^{-1}$ a entrambi i membri dell'@eq:adj-natural si ottiene
$$ \varphi^{-1}(G(k) \circ f \circ u) = k \circ \varphi^{-1}(f) \circ F(u) $$ {#eq:adj-natural-inverse}
per ogni $f \colon X \to G(Y)$.

Abbiamo già tre esempi.

1. Il funtore del gruppo libero è aggiunto sinistro del funtore dimenticante $U \colon \mathsf{Grp} \to \mathsf{Set}$, per la @prop:adj-free-group.
2. Il funtore del modulo libero $S \mapsto R^{(S)}$ è aggiunto sinistro di $U \colon \mathsf{Mod}_R \to \mathsf{Set}$, e $S \mapsto \mathbb{Z}[S]$ è aggiunto sinistro di $U \colon \mathsf{CRing} \to \mathsf{Set}$, per l'@ex:adj-free-three.
3. Il funtore del monoide libero $S \mapsto S^\ast$ è aggiunto sinistro di $U \colon \mathsf{Mon} \to \mathsf{Set}$.

La @fig:adj-hom-sets mostra la biiezione del terzo esempio per $S = \{a, b\}$ e il monoide $\mathbb{Z}/2$ con l'addizione. Un omomorfismo è determinato dai suoi valori su $a$ e $b$. Le quattro coppie di valori danno i quattro omomorfismi: l'applicazione nulla, il numero di lettere $a$ modulo $2$, il numero di lettere $b$ modulo $2$, e la lunghezza modulo $2$.

::: figure fig:adj-hom-sets {fig=f6-adj-hom-sets width=0.85}
La biiezione naturale di insiemi Hom dell'aggiunzione del monoide libero, come due colonne di frecce. A sinistra: i quattro omomorfismi di monoide dal monoide libero su $S = \{a, b\}$ al monoide $\mathbb{Z}/2$ con l'addizione, dove $|w|_a$ è il numero di lettere $a$ nella parola $w$. A destra: le quattro applicazioni da $S$ a $U(\mathbb{Z}/2)$. La biiezione manda un omomorfismo $h$ nella sua restrizione alle lettere, l'applicazione $U(h) \circ \eta_S$. Il programma elenca tutte le applicazioni dalle parole di lunghezza al massimo $3$ a $\mathbb{Z}/2$, e conserva quelle che mandano la parola vuota in $0$ e una concatenazione $uv$ in $h(u) + h(v)$. Verifica che ne restano esattamente quattro, che sono le quattro applicazioni della colonna sinistra, e che la restrizione è una biiezione sulle applicazioni $S \to \mathbb{Z}/2$.
:::

## Unità e counità

La biiezione $\varphi$ manda le identità in due famiglie speciali di morfismi. Per ogni $X$, l'identità di $F(X)$ è un morfismo $F(X) \to F(X)$, e la sua trasposta è un morfismo $X \to G(F(X))$. Per ogni $Y$, l'identità di $G(Y)$ è un morfismo $G(Y) \to G(Y)$, e la sua trasposta è un morfismo $F(G(Y)) \to Y$.

::: definition def:adj-unit-counit (Unità e counità)
Sia $\varphi$ un'aggiunzione $F \dashv G$. L'**unità dell'aggiunzione** è la famiglia
$$ \eta_X = \varphi_{X, F(X)}(1_{F(X)}) \colon X \to G(F(X)) , $$
e la **counità dell'aggiunzione** è la famiglia
$$ \varepsilon_Y = \varphi^{-1}_{G(Y), Y}(1_{G(Y)}) \colon F(G(Y)) \to Y . $$
Le **identità triangolari** sono le due equazioni
$$ \varepsilon_{F(X)} \circ F(\eta_X) = 1_{F(X)} , \qquad G(\varepsilon_Y) \circ \eta_{G(Y)} = 1_{G(Y)} , $$
per tutti gli oggetti $X$ di $\mathcal{C}$ e $Y$ di $\mathcal{D}$.
:::

::: lean def:adj-unit-counit
:::

Per il gruppo libero, $\eta_S \colon S \to U(F(S))$ è l'inclusione delle lettere, come nella @sec:adj-free. La counità $\varepsilon_G \colon F(U(G)) \to G$ è l'omomorfismo la cui restrizione alle lettere è l'identità di $U(G)$. Le lettere di $F(U(G))$ sono gli elementi di $G$, quindi $\varepsilon_G$ manda una parola $g_1^{\pm 1} \cdots g_n^{\pm 1}$ nel prodotto $g_1^{\pm 1} \cdots g_n^{\pm 1}$ calcolato in $G$: valuta le parole. Per il modulo libero, $\varepsilon_N \colon R^{(N)} \to N$ manda una combinazione formale $\sum r_n e_n$ nell'elemento $\sum r_n n$ di $N$. Per il monoide libero, $\varepsilon_M$ moltiplica una parola di elementi di $M$.

Il teorema seguente è lo strumento principale del capitolo. Dimostra che l'unità e la counità determinano l'aggiunzione, e che due trasformazioni naturali qualsiasi con le identità triangolari provengono da un'aggiunzione.

::: theorem thm:adj-unit-counit (Aggiunzioni mediante unità e counità)
Siano $F \colon \mathcal{C} \to \mathcal{D}$ e $G \colon \mathcal{D} \to \mathcal{C}$ funtori.

1. Sia $\varphi$ un'aggiunzione $F \dashv G$, con unità $\eta$ e counità $\varepsilon$. Allora $\eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F$ e $\varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}}$ sono trasformazioni naturali, le identità triangolari valgono, e
$$ \varphi(h) = G(h) \circ \eta_X , \qquad \varphi^{-1}(f) = \varepsilon_Y \circ F(f) $$ {#eq:adj-transpose}
per tutti $h \colon F(X) \to Y$ e $f \colon X \to G(Y)$.
2. Viceversa, siano $\eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F$ e $\varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}}$ trasformazioni naturali che soddisfano le identità triangolari. Allora le applicazioni $\varphi(h) = G(h) \circ \eta_X$ formano un'aggiunzione $F \dashv G$, con unità $\eta$ e counità $\varepsilon$.
:::

::: proof
1. Poniamo $u = 1_X$ e $h = 1_{F(X)}$ nell'@eq:adj-natural, e rinominiamo $k$ in $h$: si ottiene $\varphi(h) = G(h) \circ \varphi(1_{F(X)}) = G(h) \circ \eta_X$. Allo stesso modo, l'@eq:adj-natural-inverse con $k = 1_Y$, con $1_{G(Y)}$ al posto di $f$ e con $f \colon X \to G(Y)$ al posto di $u$, dà $\varphi^{-1}(f) = \varepsilon_Y \circ F(f)$.

Per la naturalità di $\eta$, sia $u \colon X \to X'$. Per l'@eq:adj-transpose con $h = F(u)$, si ha $\varphi(F(u)) = G(F(u)) \circ \eta_X$. Per l'@eq:adj-natural con $h = 1_{F(X')}$, si ha $\varphi(1_{F(X')} \circ F(u)) = \eta_{X'} \circ u$. Quindi $G(F(u)) \circ \eta_X = \eta_{X'} \circ u$. La naturalità di $\varepsilon$ segue nello stesso modo dalla seconda formula: sia $k \circ \varepsilon_Y$ sia $\varepsilon_{Y'} \circ F(G(k))$ sono uguali a $\varphi^{-1}(G(k))$ per $k \colon Y \to Y'$.

Per le identità triangolari, applichiamo le formule alle identità:
$$ 1_{F(X)} = \varphi^{-1}(\eta_X) = \varepsilon_{F(X)} \circ F(\eta_X) , \qquad 1_{G(Y)} = \varphi(\varepsilon_Y) = G(\varepsilon_Y) \circ \eta_{G(Y)} . $$

2. Sia $\psi(f) = \varepsilon_Y \circ F(f)$ per $f \colon X \to G(Y)$. Per $h \colon F(X) \to Y$, la naturalità di $\varepsilon$ e la prima identità triangolare danno
$$ \psi(\varphi(h)) = \varepsilon_Y \circ F(G(h)) \circ F(\eta_X) = h \circ \varepsilon_{F(X)} \circ F(\eta_X) = h . $$
Per $f \colon X \to G(Y)$, la naturalità di $\eta$ e la seconda identità triangolare danno
$$ \varphi(\psi(f)) = G(\varepsilon_Y) \circ G(F(f)) \circ \eta_X = G(\varepsilon_Y) \circ \eta_{G(Y)} \circ f = f . $$
Quindi $\varphi$ e $\psi$ sono biiezioni inverse. Per l'@eq:adj-natural, siano $u \colon X' \to X$ e $k \colon Y \to Y'$. Per la naturalità di $\eta$,
$$ \varphi(k \circ h \circ F(u)) = G(k) \circ G(h) \circ G(F(u)) \circ \eta_{X'} = G(k) \circ G(h) \circ \eta_X \circ u = G(k) \circ \varphi(h) \circ u . $$
Infine $\varphi(1_{F(X)}) = \eta_X$ e $\psi(1_{G(Y)}) = \varepsilon_Y$, quindi l'unità e la counità di $\varphi$ sono $\eta$ e $\varepsilon$.
:::

::: lean thm:adj-unit-counit
:::

Quindi un'aggiunzione è una quadrupla $(F, G, \eta, \varepsilon)$ con le identità triangolari, e si può verificare un'aggiunzione senza scrivere nessuna biiezione. La @fig:adj-triangles disegna le due identità. Per il monoide libero su un insieme $X$, il morfismo $F(\eta_X)$ trasforma una parola $x_1 \cdots x_n$ nella parola $(x_1) \cdots (x_n)$ di parole di una lettera, e $\varepsilon_{F(X)}$ le ricongiunge in $x_1 \cdots x_n$. Per un monoide $M$, l'applicazione $\eta_{U(M)}$ trasforma $m$ nella parola di una lettera $(m)$, e $U(\varepsilon_M)$ la moltiplica in $m$.

::: figure fig:adj-triangles {fig=f6-adj-triangles width=0.9}
Le due identità triangolari, verificate per l'aggiunzione del monoide libero. A sinistra: $F(\eta_X)$ seguito da $\varepsilon_{F(X)}$ è l'identità di $F(X)$. A destra: $\eta_{G(Y)}$ seguito da $G(\varepsilon_Y)$ è l'identità di $G(Y)$. Qui $F$ manda un insieme nel suo monoide libero di parole, $G$ dimentica, $\eta_X$ manda una lettera nella parola di lunghezza uno, e $\varepsilon_M$ moltiplica una parola di elementi di un monoide $M$. Il programma verifica l'identità sinistra su tutte le parole di lunghezza al massimo $3$ su $X = \{a, b\}$: $F(\eta_X)$ trasforma una parola nella parola delle sue lettere, e $\varepsilon_{F(X)}$ le ricongiunge. Verifica l'identità destra per il monoide $\mathbb{Z}/3$ con l'addizione e per $\{0, 1\}$ con la moltiplicazione: un elemento $m$ diventa la parola $(m)$, che moltiplicata dà $m$.
:::

## Verifica delle identità triangolari con il calcolatore

Per categorie finite, il @thm:adj-unit-counit trasforma la domanda «questa è un'aggiunzione?» in una verifica finita. Il pacchetto `galois` memorizza una categoria finita mediante le tabelle della @sec:cat-definition, un funtore mediante le sue due tabelle, e una trasformazione naturale mediante l'elenco delle sue componenti. Il metodo `Check` del tipo `Adjunction` verifica prima che $F$ e $G$ siano funtori. Poi verifica che ogni $\eta_x$ vada da $x$ a $G(F(x))$ e ogni $\varepsilon_y$ da $F(G(y))$ a $y$, che $\eta$ e $\varepsilon$ siano naturali, e che le due identità triangolari valgano.

::: algorithm alg:adj-triangles (Identità triangolari di un'aggiunzione tra categorie finite)
1. verifica che $F$ e $G$ siano funtori, e che le componenti di $\eta$ e $\varepsilon$ abbiano gli estremi giusti
2. per ogni morfismo $f \colon x \to x'$ di $\mathcal{C}$, verifica che $G(F(f)) \circ \eta_x = \eta_{x'} \circ f$
3. per ogni morfismo $g \colon y \to y'$ di $\mathcal{D}$, verifica che $g \circ \varepsilon_y = \varepsilon_{y'} \circ F(G(g))$
4. per ogni oggetto $x$ di $\mathcal{C}$
5. | verifica che $\varepsilon_{F(x)} \circ F(\eta_x) = 1_{F(x)}$
6. per ogni oggetto $y$ di $\mathcal{D}$
7. | verifica che $G(\varepsilon_y) \circ \eta_{G(y)} = 1_{G(y)}$
:::

::: lean alg:adj-triangles
:::

Gli ultimi due cicli sono queste righe del pacchetto.

```go file=examples/F6/galois/galois.go region=triangles
for x := 0; x < C.Objects; x++ {
    if D.Comp[a.Counit[F.Ob[x]]][F.Mor[a.Unit[x]]] != D.Id[F.Ob[x]] {
        return fmt.Errorf("galois: the left triangle fails at %d", x)
    }
}
for y := 0; y < D.Objects; y++ {
    if C.Comp[G.Mor[a.Counit[y]]][a.Unit[G.Ob[y]]] != C.Id[G.Ob[y]] {
        return fmt.Errorf("galois: the right triangle fails at %d", y)
    }
}
```

Il test `TestTriangles` prende una categoria $\mathcal{C}$ con oggetti $0$, $1$ e $2$, e morfismi $u \colon 0 \to 1$, $v \colon 0 \to 2$ e $p, q \colon 1 \to 2$ con $p \circ u = q \circ u = v$. L'oggetto $0$ è iniziale. Sia $\mathsf{1}$ la categoria con un oggetto e un morfismo, sia $F \colon \mathsf{1} \to \mathcal{C}$ il funtore che sceglie l'oggetto $0$, e sia $G \colon \mathcal{C} \to \mathsf{1}$ l'unico funtore. La counità in $y$ è il morfismo $0 \to y$, e `Check` accetta l'aggiunzione $F \dashv G$. Quando invece $F$ sceglie l'oggetto $1$, non esiste un morfismo $1 \to 0$ da usare come counità, quindi nessuna scelta può passare, e `Check` rifiuta la scelta che il criterio prova. In generale, un funtore $\mathsf{1} \to \mathcal{C}$ che sceglie un oggetto $X$ è aggiunto sinistro di $\mathcal{C} \to \mathsf{1}$ esattamente quando $X$ è iniziale. Infatti, la biiezione $\mathcal{C}(X, Y) \cong \mathsf{1}(\ast, \ast)$ dice che esiste esattamente un morfismo $X \to Y$ per ogni $Y$.

## Frecce universali

Il gruppo libero $F(S)$ con l'applicazione $\eta_S$ è una freccia universale: ogni applicazione da $S$ a un gruppo si fattorizza attraverso di essa in un unico modo. Un aggiunto sinistro è una scelta di una freccia universale per ogni oggetto.

::: definition def:adj-universal-arrow (Freccia universale)
Sia $G \colon \mathcal{D} \to \mathcal{C}$ un funtore, e sia $X$ un oggetto di $\mathcal{C}$. Una **freccia universale** da $X$ a $G$ è una coppia $(A, \eta)$ formata da un oggetto $A$ di $\mathcal{D}$ e un morfismo $\eta \colon X \to G(A)$ con la seguente proprietà. Per ogni oggetto $Y$ di $\mathcal{D}$ e ogni $f \colon X \to G(Y)$ esiste esattamente un $h \colon A \to Y$ tale che $G(h) \circ \eta = f$. Dualmente, una freccia universale da un funtore $F \colon \mathcal{C} \to \mathcal{D}$ a un oggetto $Y$ di $\mathcal{D}$ è una coppia $(B, \varepsilon)$ con $\varepsilon \colon F(B) \to Y$, tale che ogni $f \colon F(X) \to Y$ sia $\varepsilon \circ F(h)$ per esattamente un $h \colon X \to B$.
:::

::: lean def:adj-universal-arrow
:::

Una freccia universale da $X$ a $G$ è un elemento universale del funtore $\mathcal{C}(X, G(-)) \colon \mathcal{D} \to \mathsf{Set}$, come nella @def:yon-universal-element: l'elemento è $\eta \in \mathcal{C}(X, G(A))$, e il funtore manda $h$ in $f \mapsto G(h) \circ f$. Quindi per il @thm:yon-unique, due frecce universali $(A, \eta)$ e $(A', \eta')$ da $X$ a $G$ sono collegate da esattamente un $h \colon A \to A'$ con $G(h) \circ \eta = \eta'$, e $h$ è un isomorfismo. Tre esempi:

1. $(F(S), \eta_S)$ è una freccia universale dall'insieme $S$ a $U \colon \mathsf{Grp} \to \mathsf{Set}$, per il @thm:pres-universal.
2. Per un gruppo $G$, l'applicazione quoziente $\pi \colon G \to G/G'$ è una freccia universale da $G$ all'inclusione $\mathsf{Ab} \to \mathsf{Grp}$, per A3, la @prop:hom-abelianization.
3. Per uno spazio completamente regolare $X$, l'immersione $\iota \colon X \to \beta X$ è una freccia universale da $X$ all'inclusione degli spazi compatti di Hausdorff in $\mathsf{Top}$, per G1, la @def:tych-stone-cech.

::: theorem thm:adj-universal-arrows (Aggiunti sinistri da frecce universali)
Sia $G \colon \mathcal{D} \to \mathcal{C}$ un funtore. Allora $G$ ha un aggiunto sinistro esattamente quando ogni oggetto $X$ di $\mathcal{C}$ ha una freccia universale $(A_X, \eta_X)$ verso $G$. In questo caso esiste esattamente un modo di fare di $X \mapsto A_X$ un funtore $F$ con $\eta \colon 1_{\mathcal{C}} \Rightarrow G \circ F$ naturale, e allora $F \dashv G$ con unità $\eta$.
:::

::: proof
Sia $\varphi$ un'aggiunzione $F \dashv G$ con unità $\eta$. Per il @thm:adj-unit-counit, $\varphi(h) = G(h) \circ \eta_X$. Poiché $\varphi$ è una biiezione, ogni $f \colon X \to G(Y)$ è uguale a $G(h) \circ \eta_X$ per esattamente un $h$. Quindi $(F(X), \eta_X)$ è una freccia universale.

Viceversa, scegliamo una freccia universale $(A_X, \eta_X)$ per ogni $X$, e poniamo $F(X) = A_X$. Per $u \colon X \to X'$, il morfismo $\eta_{X'} \circ u \colon X \to G(F(X'))$ si fattorizza come $G(h) \circ \eta_X$ per esattamente un $h \colon F(X) \to F(X')$, e poniamo $F(u) = h$. Quindi $G(F(u)) \circ \eta_X = \eta_{X'} \circ u$, che è la naturalità di $\eta$, e l'unicità mostra che nessun'altra scelta di $F(u)$ rende $\eta$ naturale. $F$ è un funtore: $1_{F(X)}$ fattorizza $\eta_X$, e $F(u') \circ F(u)$ fattorizza $\eta_{X''} \circ u' \circ u$, quindi per unicità sono $F(1_X)$ e $F(u' \circ u)$.

Sia $\varphi(h) = G(h) \circ \eta_X$ per $h \colon F(X) \to Y$. È una biiezione per la proprietà universale. È naturale in $Y$, poiché $\varphi(k \circ h) = G(k) \circ \varphi(h)$. È naturale in $X$: per $u \colon X' \to X$,
$$ \varphi(h \circ F(u)) = G(h) \circ G(F(u)) \circ \eta_{X'} = G(h) \circ \eta_X \circ u = \varphi(h) \circ u . $$
Quindi $\varphi$ è un'aggiunzione, e $\varphi(1_{F(X)}) = \eta_X$ è la sua unità.
:::

::: lean thm:adj-universal-arrows
:::

La dimostrazione sceglie una freccia universale per ogni oggetto. Quando gli oggetti formano una classe propria, come in $\mathsf{Set}$, questo usa una forma dell'assioma della scelta per classi, e i libri sui fondamenti trattano questo punto. Negli esempi di questo capitolo esiste una scelta naturale, come il gruppo delle parole ridotte. Per dualità, $F \colon \mathcal{C} \to \mathcal{D}$ ha un aggiunto destro esattamente quando ogni $Y$ ha una freccia universale $(B_Y, \varepsilon_Y)$ da $F$.

::: check chk:adj-definition
1. Per l'aggiunzione del gruppo abeliano libero $\mathbb{Z}^{(-)} \dashv U$, descrivi la counità $\varepsilon_A \colon \mathbb{Z}^{(U(A))} \to A$, e calcola $\varepsilon_A(3 e_1 - 2 e_5)$ per $A = \mathbb{Z}/7$.
2. Verifica la prima identità triangolare dell'aggiunzione del gruppo libero sulla lettera $s$: calcola $F(\eta_S)(s)$ e poi $\varepsilon_{F(S)}$ di questa.
3. Nell'aggiunzione del gruppo libero, sia $f \colon S \to U(G)$ un'applicazione. Dimostra che $\varepsilon_G \circ F(f)$ è l'omomorfismo $\bar f$ del @thm:pres-universal, come predice @eq:adj-transpose.
:::
