---
title: Esercizi
source: content/G13-schemes/12-functor-of-points/exercises.md
source_hash: "59b3027a"
translator: agent
reviewed_by: ""
---

::: exercise exr:fop-integer-circle {level=1}
Trova tutti i punti della circonferenza $x^2 + y^2 = 1$ su $\mathbb{Z}$. Quale gruppo formano?
:::

::: exercise exr:fop-gl2-six {level=1}
Quanti elementi ha $\operatorname{GL}_2(\mathbb{Z}/6)$? Usa i punti su $\mathbb{Z}/2$ e $\mathbb{Z}/3$.
:::

::: exercise exr:fop-mu4 {level=1}
Descrivi i punti e i gradi dei punti dello schema $\mu_4$ su $\mathbb{F}_5$, $\mathbb{F}_7$ e $\mathbb{F}_2$. Trova il gruppo $\mu_4(k)$ in ogni caso.
:::

::: exercise exr:fop-cross {level=1}
Trova lo spazio tangente di $xy = 0$ nell'origine con i numeri duali. Fai lo stesso nel punto $(1, 0)$.
:::

::: exercise exr:fop-idempotents {level=2}
Dimostra che il funtore $F(A) = \{ e \in A : e^2 = e \}$ è rappresentato da uno schema affine. Che cosa significa $F(T)$ per uno schema $T$?
:::

::: exercise exr:fop-squares {level=2}
Sia $F(A) = \{ a^2 : a \in A \}$. Dimostra che nessuno schema rappresenta $F$. Confronta gli elementi di $F(\mathbb{Q})$ e $F(\mathbb{Q}(\sqrt{2}))$.
:::

::: exercise exr:fop-circle-gm {level=2}
Sia $R$ un anello che contiene $1/2$ e un elemento $i$ con $i^2 = -1$. Dimostra che la circonferenza su $R$ e $\mathbb{G}_m$ sono schemi in gruppi isomorfi su $R$. Verifica il numero di punti per $R = \mathbb{F}_{13}$.
:::

::: exercise exr:fop-characters {level=2}
Sia $k$ un campo. Trova tutti gli omomorfismi di schemi in gruppi $\mathbb{G}_m \to \mathbb{G}_m$ su $k$.
:::

::: exercise exr:fop-count-subspaces {level=2}
Sia $q$ il numero di elementi di un campo finito. Dimostra che $\mathbb{F}_q^n$ ha $\prod_{i = 0}^{r - 1}(q^n - q^i)/(q^r - q^i)$ sottospazi di dimensione $r$. Verifica per $r = 2$, $n = 4$ e $q = 2, 3$.
:::

::: exercise exr:fop-sequences {level=3}
Sia $k = \mathbb{F}_2$ e sia $F(A)$ l'insieme di tutte le successioni $(a_1, a_2, \dots)$ in una $k$-algebra $A$ con un numero finito di termini non nulli.

1. Dimostra che $F$ è un fascio di Zariski sulle $k$-algebre e trova $T_0F$.
2. Dimostra che nessuno schema su $k$ rappresenta $F$. Confronta la dimensione di $T_0F$ con la dimensione del duale di $\mathfrak{m}/\mathfrak{m}^2$.
:::

::: exercise exr:fop-separated {level=3}
Sia $G$ uno schema in gruppi su un campo $k$.

1. Dimostra che un morfismo $\operatorname{Spec} k \to X$ di schemi su $k$ è un'immersione chiusa.
2. Dimostra che $G$ è separato su $k$. Descrivi la diagonale come controimmagine dell'elemento neutro.
:::

::: exercise exr:fop-orthogonal {level=3}
Sia $k$ un campo e $\operatorname{O}_n$ lo schema in gruppi con $\operatorname{O}_n(A) = \{ M : M^{\mathsf{T}}M = 1 \}$. Trova il suo spazio tangente in $1$ e la dimensione di questo spazio. Tratta anche il caso $\operatorname{char} k = 2$. Lo schema $\operatorname{O}_1$ è liscio?
:::

::: exercise exr:fop-alpha-mu {level=3}
1. Dimostra che $\alpha_p$ e $\mu_p$ sono isomorfi come schemi su $\mathbb{F}_p$.
2. Dimostra che ogni omomorfismo $\alpha_p \to \mathbb{G}_m$ di schemi in gruppi su $\mathbb{F}_p$ è banale. Quindi $\alpha_p$ e $\mu_p$ non sono isomorfi come schemi in gruppi.
:::

::: exercise exr:fop-distinct-points {level=3}
Sia $\Delta \in \mathbb{Z}[c_1, \dots, c_n]$ il discriminante del polinomio nell'@eq:fop-monic e sia $T$ uno schema localmente noetheriano. Dimostra che $Z \in F_n(T)$ è étale su $T$ esattamente quando il morfismo $T \to \mathbb{A}^n$ di $Z$ ha immagine nell'aperto dove $\Delta \neq 0$.
:::

::: exercise exr:fop-frobenius {level=3}
Sia $k$ un campo di caratteristica $p$ e sia $G$ uguale a $\mathbb{G}_a$ o $\mathbb{G}_m$ su $k$, con l'omomorfismo $\varphi : G \to G$, $a \mapsto a^p$.

1. Trova il nucleo $K$ di $\varphi$ e dimostra che $\varphi$ è una biiezione sui punti dello spazio $G$.
2. Dimostra che $K$ non è banale e che $\varphi$ è suriettiva come applicazione $G(A) \to G(A)$ se $A$ è un campo algebricamente chiuso, ma non per ogni $k$-algebra $A$.
:::

::: exercise exr:fop-hilbert-tangent {level=4 source=grothendieck1961b}
Sia $k$ un campo, $B$ una $k$-algebra e $I \subseteq B$ un ideale. Una *deformazione* di $I$ è un ideale $J \subseteq B[\varepsilon] = B \otimes_k k[\varepsilon]$ con immagine $I$ in $B$ tale che $B[\varepsilon]/J$ sia piatto su $k[\varepsilon]$.

1. Dimostra che un modulo $M$ su $k[\varepsilon]$ è piatto esattamente quando ogni $m \in M$ con $\varepsilon m = 0$ appartiene a $\varepsilon M$.
2. Costruisci una biiezione da $\operatorname{Hom}_B(I, B/I)$ all'insieme delle deformazioni di $I$.
3. Trova la dimensione dello spazio tangente dello schema di Hilbert nell'ideale $I = (x, y)^2$ di $k[x, y]$.
:::

::: exercise exr:fop-count-mod-m {level=2 compute=true}
1. Conta con un calcolatore gli addendi diretti di rango $r$ di $(\mathbb{Z}/m)^n$, per piccoli $r$, $n$ e $m$. Usa matrici i cui minori generano l'ideale unità.
2. Trova una formula prodotto e confronta. Per quali $m$ i numeri di $\operatorname{Gr}(1, 2)(\mathbb{Z}/m)$ e $m + 1$ coincidono?
:::

::: exercise exr:fop-lean {level=2 lean=true}
Dimostra in Lean che i polinomi di Laurent rappresentano il funtore delle unità: ogni unità $u$ di un anello $A$ è l'immagine di $T$ con esattamente un omomorfismo $\mathbb{Z}[T, T^{-1}] \to A$.

```lean
import Mathlib

open LaurentPolynomial

example (A : Type*) [CommRing A] (u : Aˣ) :
    ∃! f : ℤ[T;T⁻¹] →+* A, f (T 1) = u := by
  sorry
```
:::

::: lean exr:fop-lean
:::

## Approfondimento

1. «Uno schema è quello che fa agli anelli.» Che cosa guadagni con questa frase, e che cosa vedi meglio nello spazio con il suo fascio?
2. Un punto di uno spazio dei moduli è un oggetto. Spiega a un amico perché un oggetto con una simmetria crea un problema per lo spazio di tutti questi oggetti.
3. Il lemma di Yoneda dice che un oggetto è noto se conosci le applicazioni verso di esso. Trova esempi fuori dalla matematica in cui conosci una cosa per le sue relazioni, e di' dove il confronto non regge più.

Progetto: scegli quattro rette nello spazio in posizione generale. Quali rette le incontrano tutte e quattro? Descrivi le rette che incontrano una retta data mediante un'equazione nelle coordinate di Plücker e conta le soluzioni su alcuni campi finiti con il programma della @sec:fop-computing. Quante volte ci sono $0$, $1$ o $2$ soluzioni su $\mathbb{F}_p$?
