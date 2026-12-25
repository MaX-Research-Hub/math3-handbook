---
title: Monomorfismi ed epimorfismi
source: content/F6-category-theory/01-categories/05-cat-mono-epi.md
source_hash: "13c62590"
translator: agent
reviewed_by: ""
---

Una funzione è iniettiva quando manda punti diversi in punti diversi. Questa definizione usa i punti, mentre un oggetto di una categoria non ha necessariamente punti. Questa sezione sostituisce «iniettiva» e «suriettiva» con le leggi di cancellazione, che usano solo frecce. In $\mathsf{Set}$ le nuove nozioni coincidono con quelle vecchie. In altre categorie possono differire, e le differenze mostrano ciò che ciascuna categoria vede.

## Cancellazione

::: definition def:cat-mono-epi (Monomorfismo ed epimorfismo)
Sia $\mathcal{C}$ una categoria.

1. Un morfismo $m \colon X \to Y$ è un **monomorfismo** quando $m \circ g = m \circ h$ implica $g = h$, per ogni oggetto $W$ e per tutti i $g, h \colon W \to X$.
2. Un morfismo $e \colon X \to Y$ è un **epimorfismo** quando $g \circ e = h \circ e$ implica $g = h$, per ogni oggetto $Z$ e per tutti i $g, h \colon Y \to Z$.
:::

::: lean def:cat-mono-epi
:::

Diciamo anche che $m$ è *mono* e che $e$ è *epi*. Un monomorfismo si cancella a sinistra, e un epimorfismo si cancella a destra (@fig:cat-mono-epi).

::: figure fig:cat-mono-epi {fig=f6-cat-mono-epi width=0.9}
Le due leggi di cancellazione. A sinistra: $m$ è un monomorfismo quando $m \circ g = m \circ h$ impone $g = h$. A destra: $e$ è un epimorfismo quando $g \circ e = h \circ e$ impone $g = h$. Il programma verifica entrambe le leggi fra tutte le applicazioni fra insiemi di due e tre elementi, e mostra che un'applicazione non iniettiva non si cancella.
:::

Ogni isomorfismo è entrambi: se $m \circ g = m \circ h$, componi con $m^{-1}$ a sinistra. L'esercizio in Lean alla fine del capitolo dimostra questo fatto in Mathlib. Le composizioni di monomorfismi sono monomorfismi, poiché da $(m' \circ m) \circ g = (m' \circ m) \circ h$ segue $m \circ g = m \circ h$ e poi $g = h$. Se $m' \circ m$ è un monomorfismo, allora $m$ lo è.

In una categoria finita la definizione è un test finito, e `fincat` la esegue.

::: algorithm alg:cat-mono-epi (Un morfismo è un monomorfismo?)
1. per ogni coppia $g \neq h$ di morfismi con la stessa sorgente e con destinazione la sorgente di $m$
2. | se $m \circ g = m \circ h$, restituisci «non è un monomorfismo»
3. restituisci «è un monomorfismo»
:::

::: lean alg:cat-mono-epi
:::

```go file=examples/F6/fincat/fincat.go region=mono
for g := range c.Src {
    for h := range c.Src {
        if g != h && c.Tgt[g] == c.Src[m] && c.Tgt[h] == c.Src[m] && c.Src[g] == c.Src[h] &&
            c.Comp[m][g] == c.Comp[m][h] {
            return false
        }
    }
}
```

Il criterio per un epimorfismo è lo stesso, con le composizioni dall'altra parte. In una categoria sottile ogni morfismo è sia mono sia epi, poiché c'è al massimo un $g$ con assegnati gli estremi. Nella coppia parallela dell'@ex:cat-finite, il morfismo $u$ è mono ed epi e non ha inverso. Nel monoide $\{1, a, 0\}$ con $a^2 = 0$, l'elemento $a$ non è né l'uno né l'altro, poiché $a \circ a = a \circ 0$ e $a \circ a = 0 \circ a$. Il test `TestMonoEpiInAMonoid` lo conferma.

## Nelle categorie di insiemi con struttura

Un punto di un insieme $X$ è un'applicazione da un insieme con un punto a $X$. In altre categorie un qualche oggetto svolge lo stesso ruolo, e allora i monomorfismi sono iniettivi.

::: theorem thm:cat-mono-concrete (I monomorfismi sono applicazioni iniettive)
In $\mathsf{Set}$, $\mathsf{Grp}$, $\mathsf{Ab}$, $\mathsf{Ring}$, $\mathsf{Vect}_K$, $\mathsf{Mod}_R$ e $\mathsf{Top}$, un morfismo è un monomorfismo esattamente quando è iniettivo.
:::

::: proof
Sia $m \colon X \to Y$ iniettiva e sia $m \circ g = m \circ h$. Allora $m(g(w)) = m(h(w))$ per ogni $w$, quindi $g(w) = h(w)$, e $g = h$ come applicazioni. In ciascuna di queste categorie un morfismo è determinato dalla sua applicazione, quindi $g = h$ come morfismi.

Per il viceversa, sia $m$ un monomorfismo e siano $x \neq x'$ in $X$. Scegliamo un oggetto test $T$ e i morfismi $g, h \colon T \to X$ che selezionano $x$ e $x'$:

1. in $\mathsf{Set}$ e $\mathsf{Top}$, $T$ è un insieme o uno spazio con un punto e $g$, $h$ sono le applicazioni costanti di valori $x$, $x'$;
2. in $\mathsf{Grp}$ e $\mathsf{Ab}$, $T = \mathbb{Z}$, con $g(n) = x^n$ e $h(n) = x'^n$, scritti $nx$ e $nx'$ in notazione additiva;
3. in $\mathsf{Ring}$, $T = \mathbb{Z}[t]$, con $g$ e $h$ le valutazioni in $x$ e in $x'$ (@prop:pring-universal; la dimostrazione funziona anche quando la destinazione non è commutativa, poiché l'immagine di $\mathbb{Z}$ commuta con ogni elemento);
4. in $\mathsf{Vect}_K$ e $\mathsf{Mod}_R$, $T$ è $K$ o $R$, con $g(\lambda) = \lambda x$ e $h(\lambda) = \lambda x'$.

Allora $g \neq h$, quindi $m \circ g \neq m \circ h$. Queste due applicazioni mandano il generatore di $T$ in $m(x)$ e $m(x')$, e sono determinate da quel valore. Perciò $m(x) \neq m(x')$.
:::

::: lean thm:cat-mono-concrete
:::

Per gli epimorfismi non esiste una dimostrazione così uniforme, e le risposte differiscono. In $\mathsf{Set}$ un epimorfismo è suriettivo: se $e \colon X \to Y$ non colpisce $y$, allora l'applicazione $g \colon Y \to \{0, 1\}$ che vale $1$ in $y$ e $0$ altrove, insieme all'applicazione costante $h = 0$, soddisfa $g \circ e = h \circ e$ ma $g \neq h$. La stessa idea funziona in $\mathsf{Vect}_K$, con l'applicazione quoziente $Y \to Y / e(X)$ e l'applicazione nulla, e in $\mathsf{Ab}$, con $Y \to Y/e(X)$. In $\mathsf{Top}$ funziona con la destinazione $\{0, 1\}$ munita della topologia indiscreta, poiché ogni applicazione in uno spazio indiscreto è continua. In $\mathsf{Ring}$ non funziona.

::: theorem thm:cat-epi-ring (L'inclusione di Z in Q è un epimorfismo)
In $\mathsf{Ring}$ l'inclusione $i \colon \mathbb{Z} \to \mathbb{Q}$ è un monomorfismo e un epimorfismo, ma non è un isomorfismo.
:::

::: proof
È iniettiva, quindi è un monomorfismo per il @thm:cat-mono-concrete. Non è suriettiva, quindi non ha funzione inversa e non è un isomorfismo.

Siano $f, g \colon \mathbb{Q} \to R$ omomorfismi di anelli con $f \circ i = g \circ i$, così $f$ e $g$ coincidono su $\mathbb{Z}$. Sia $n \neq 0$ un intero. Allora $f(n) f(1/n) = f(n \cdot 1/n) = f(1) = 1$, e $f(1/n) f(n) = 1$ nello stesso modo, poiché $n$ e $1/n$ commutano in $\mathbb{Q}$. Perciò $f(n)$ è invertibile in $R$ con inverso $f(1/n)$, anche quando $R$ non è commutativo. Lo stesso vale per $g$, e $f(n) = g(n)$. Un elemento ha un solo inverso, quindi $f(1/n) = g(1/n)$. Allora
$$ f(m/n) = f(m) f(n)^{-1} = g(m) g(n)^{-1} = g(m/n) $$
per ogni $m$ e ogni $n \neq 0$. Perciò $f = g$. La @fig:cat-z-to-q disegna le due metà di questa argomentazione.
:::

::: lean thm:cat-epi-ring
:::

::: figure fig:cat-z-to-q {fig=f6-cat-z-to-q width=0.9}
Perché $\mathbb{Z} \to \mathbb{Q}$ è un epimorfismo di anelli. A sinistra: $f$ e $g$ da $\mathbb{Q}$ coincidono dopo l'inclusione $i$. A destra: il valore in $3/4$ è determinato dai valori in $3$ e in $4$, come $f(3/4) = f(3) f(4)^{-1}$. Il programma verifica questa formula per l'omomorfismo $q \mapsto (q, q)$ in $\mathbb{Q} \times \mathbb{Q}$ su piccole frazioni.
:::

La stessa dimostrazione mostra che ogni anello delle frazioni $S^{-1}R$ di un dominio $R$ riceve un epimorfismo da $R$ (@def:idom-ring-of-fractions). In topologia, un sottoinsieme denso svolge il ruolo di $\mathbb{Z}$ in $\mathbb{Q}$. Scrivi $\mathsf{Haus}$ per la categoria degli spazi di Hausdorff e delle applicazioni continue.

::: proposition prop:cat-epi-hausdorff (Un'immagine densa dà un epimorfismo)
In $\mathsf{Haus}$, un'applicazione continua $e \colon X \to Y$ la cui immagine è densa in $Y$ è un epimorfismo. Perciò l'inclusione $\mathbb{Q} \to \mathbb{R}$ è un epimorfismo di $\mathsf{Haus}$, ma non è suriettiva.
:::

::: proof
Siano $g, h \colon Y \to Z$ con $Z$ di Hausdorff e $g \circ e = h \circ e$. Sia $E = \{y : g(y) = h(y)\}$. Se $y \notin E$, allora $g(y) \neq h(y)$ hanno intorni aperti disgiunti $U$ e $V$. L'insieme $W = g^{-1}(U) \cap h^{-1}(V)$ è aperto, contiene $y$ e non incontra $E$. Quindi $E$ è chiuso. Contiene $e(X)$, che è denso, dunque $E = Y$ e $g = h$.
:::

::: lean prop:cat-epi-hausdorff
:::

In $\mathsf{Top}$ la stessa inclusione $\mathbb{Q} \to \mathbb{R}$ non è un epimorfismo, per lo spazio indiscreto $\{0, 1\}$ di sopra. Se un morfismo è epi dipende dalla categoria. Una categoria più piccola ha meno frecce test $g$, $h$, quindi la cancellazione è più facile.

Per i gruppi la risposta è di nuovo «suriettivo», ma la dimostrazione richiede un'idea nuova, poiché un sottogruppo non è necessariamente normale e $H/K$ non è necessariamente un gruppo.

::: theorem thm:cat-epi-grp (Gli epimorfismi di gruppi sono suriettivi)
In $\mathsf{Grp}$ un morfismo è un epimorfismo esattamente quando è suriettivo.
:::

::: proof
Un omomorfismo suriettivo si cancella a destra, come in $\mathsf{Set}$. Per il viceversa, sia $f \colon G \to H$ un omomorfismo la cui immagine $K = f(G)$ non è tutto $H$. Costruiamo due omomorfismi $g_1, g_2$ da $H$ che coincidono su $K$ e sono diversi [@linderholm1970].

Sia $X$ l'insieme delle classi laterali $yK$ di $K$ in $H$, insieme a un nuovo punto $\infty$. Sia $\operatorname{Sym}(X)$ il gruppo delle biiezioni di $X$. Definiamo $g_1 \colon H \to \operatorname{Sym}(X)$ ponendo $g_1(h)(yK) = hyK$ e $g_1(h)(\infty) = \infty$. Questa è l'azione di $H$ sulle sue classi laterali, quindi $g_1$ è un omomorfismo. Sia $\sigma \in \operatorname{Sym}(X)$ che scambia la classe laterale $K$ con il punto $\infty$ e fissa gli altri punti. Poniamo $g_2(h) = \sigma \, g_1(h) \, \sigma^{-1}$. Un coniugato di un omomorfismo è un omomorfismo.

Per $k \in K$, la biiezione $g_1(k)$ fissa $K$ e $\infty$, e manda le altre classi laterali fra loro. Perciò commuta con $\sigma$, e $g_2(k) = g_1(k)$. Quindi $g_1 \circ f = g_2 \circ f$.

Prendiamo $h \in H$ con $h \notin K$. Allora $hK \neq K$, quindi $\sigma$ fissa $hK$, e
$$ g_2(h)(\infty) = \sigma(g_1(h)(K)) = \sigma(hK) = hK \neq \infty = g_1(h)(\infty) . $$
Perciò $g_1 \neq g_2$, e $f$ non è un epimorfismo.
:::

::: lean thm:cat-epi-grp
:::

## Monomorfismi scissi ed epimorfismi scissi

Una funzione con un inverso a sinistra è iniettiva, e una funzione con un inverso a destra è suriettiva. Le forme a frecce di questi fatti sono più forti di mono ed epi.

::: definition def:cat-split (Monomorfismo scisso ed epimorfismo scisso)
Un morfismo $m \colon X \to Y$ è un **monomorfismo scisso** quando esiste $r \colon Y \to X$ con $r \circ m = 1_X$. Allora $r$ è un *retrazione* di $m$. Un morfismo $e \colon X \to Y$ è un **epimorfismo scisso** quando esiste $s \colon Y \to X$ con $e \circ s = 1_Y$. Allora $s$ è una *sezione* di $e$.
:::

::: lean def:cat-split
:::

Un monomorfismo scisso è un monomorfismo: da $m \circ g = m \circ h$, componi con $r$ per ottenere $g = h$. Allo stesso modo un epimorfismo scisso è un epimorfismo. Nella definizione, $r$ è un epimorfismo scisso con sezione $m$. Le funzioni `Retraction` e `Section` di `fincat` cercano nell'insieme Hom un $r$ o uno $s$.

::: example ex:cat-split (Scissi e non scissi)
1. In $\mathsf{Vect}_K$ ogni monomorfismo e ogni epimorfismo è scisso. Un'applicazione lineare iniettiva $m \colon V \to W$ ha una retrazione: estendi una base di $m(V)$ a una base di $W$, e manda i nuovi vettori di base in $0$.
2. In $\mathsf{Ab}$ l'applicazione $\mathbb{Z} \to \mathbb{Z}$, $n \mapsto 2n$, è un monomorfismo che non è scisso. Una retrazione $r$ darebbe $1 = r(2) = 2r(1)$, e $1$ non è pari.
3. In $\mathsf{Ab}$ il quoziente $\mathbb{Z} \to \mathbb{Z}/2$ è un epimorfismo che non è scisso. Una sezione sarebbe un omomorfismo $\mathbb{Z}/2 \to \mathbb{Z}$, e l'unico è $0$.
4. In $\mathsf{Top}$ l'inclusione della circonferenza $S^1$ nel disco chiuso $D^2$ è un monomorfismo. Non è scisso: una retrazione $D^2 \to S^1$ non esiste. Questo è il teorema alla base del teorema del punto fisso di Brouwer, e la sua dimostrazione richiede la topologia algebrica.
:::

In $\mathsf{Set}$ la scissione è un enunciato sulla scelta.

::: proposition prop:cat-split-choice (Scissione in Set)
In $\mathsf{Set}$, ogni funzione iniettiva con sorgente non vuota è un monomorfismo scisso. L'enunciato «ogni funzione suriettiva è un epimorfismo scisso» è equivalente all'assioma della scelta.
:::

::: proof
Sia $m \colon X \to Y$ iniettiva e fissa $x_0 \in X$. Definiamo $r(y)$ come l'unico $x$ con $m(x) = y$ quando $y$ è nell'immagine, e come $x_0$ altrimenti. Allora $r \circ m = 1_X$.

Supponiamo l'assioma della scelta (@def:zfc-choice) e sia $e \colon X \to Y$ suriettiva. Le fibre $e^{-1}(y)$ formano un insieme di insiemi non vuoti. Una funzione di scelta sceglie $s(y) \in e^{-1}(y)$, e allora $e \circ s = 1_Y$. Viceversa, sia $\mathcal{F}$ un insieme di insiemi non vuoti. Sia $X = \{(A, a) : A \in \mathcal{F}, a \in A\}$ e sia $e(A, a) = A$. Allora $e \colon X \to \mathcal{F}$ è suriettiva. Una sezione $s$ ha $s(A) = (A, a)$ con $a \in A$, e $A \mapsto a$ è una funzione di scelta.
:::

::: lean prop:cat-split-choice
:::

L'insieme vuoto è l'eccezione per i monomorfismi: l'applicazione $\varnothing \to \{0\}$ è iniettiva, ma non esiste un'applicazione $\{0\} \to \varnothing$.

## Mono ed epi scisso insieme

Il @thm:cat-epi-ring mostra che mono ed epi insieme non danno un isomorfismo. Basta che uno dei due sia scisso.

::: theorem thm:cat-split-iso (Un epimorfismo scisso che è mono è un isomorfismo)
Sia $f \colon X \to Y$ un monomorfismo e un epimorfismo scisso. Allora $f$ è un isomorfismo. Allo stesso modo, un epimorfismo che è un monomorfismo scisso è un isomorfismo.
:::

::: proof
Sia $s$ una sezione, quindi $f \circ s = 1_Y$. Allora
$$ f \circ (s \circ f) = (f \circ s) \circ f = f = f \circ 1_X . $$
Poiché $f$ è un monomorfismo, $s \circ f = 1_X$. Quindi $s$ è un inverso di $f$. Il secondo enunciato ha la stessa dimostrazione con ogni composizione invertita.
:::

::: lean thm:cat-split-iso
:::

L'ultima frase della dimostrazione è un primo caso di dualità, l'oggetto della @sec:cat-constructions.

::: pitfall pit:cat-epi-not-surjective (Epi non significa suriettiva)
«Epimorfismo» e «suriettiva» coincidono in $\mathsf{Set}$, $\mathsf{Grp}$, $\mathsf{Ab}$, $\mathsf{Vect}_K$ e $\mathsf{Top}$, e differiscono in $\mathsf{Ring}$ e $\mathsf{Haus}$. Non supporre che un epimorfismo sia suriettivo, e non supporre che un morfismo che è mono ed epi abbia un inverso. Controlla la categoria.
:::

::: check chk:cat-mono-epi
1. Nella categoria dei divisori di $12$, il morfismo $2 \to 4$ è un monomorfismo? Un epimorfismo? È scisso?
2. L'inclusione $\mathbb{Z} \to \mathbb{Z}[\tfrac12]$ è un epimorfismo di $\mathsf{Ring}$?
3. In $\mathsf{Set}$, trova un monomorfismo che non è scisso.
:::
