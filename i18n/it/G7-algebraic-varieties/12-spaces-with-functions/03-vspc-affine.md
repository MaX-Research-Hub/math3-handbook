---
title: Varietà affine senza equazioni
source: content/G7-algebraic-varieties/12-spaces-with-functions/03-vspc-affine.md
source_hash: "b1ef0033"
translator: agent
reviewed_by: ""
---

Un sottoinsieme chiuso di $\mathbb{A}^n$ e la sua immagine con un cambio di coordinate sono insiemi diversi, ma sono lo stesso spazio con funzioni. D'ora in poi una *varietà affine* è uno spazio con funzioni isomorfo a un sottoinsieme chiuso di un $\mathbb{A}^n$ con le sue funzioni regolari. Il suo anello è $k[X] = \mathcal{O}_X(X)$. Ora possiamo cominciare dall'anello.

::: theorem thm:vspc-affine (Varietà affini e i loro anelli) {lean="none: Mathlib has no affine variety of a reduced affine algebra as a set of points with its coordinate ring, so this theorem has no statement there"}
Sia $A$ un'[[affine-algebra|algebra affine]] su $k$ senza elementi nilpotenti diversi da $0$.

1. Esiste una varietà affine $X$ con un isomorfismo $\alpha : A \to k[X]$ di $k$-algebre.
2. Sia $\alpha' : A \to k[X']$ un altro isomorfismo di questo tipo. Allora esiste esattamente un isomorfismo $\theta : X' \to X$ tale che $\theta^* \circ \alpha = \alpha'$.
3. La varietà $X$ si ritrova dal suo anello $A = k[X]$. L'applicazione $p \mapsto \mathfrak{m}_p = \{ f \in A : f(p) = 0 \}$ è una biiezione da $X$ all'insieme degli ideali massimali di $A$. Gli insiemi chiusi corrispondono agli insiemi $\{ \mathfrak{m} : \mathfrak{m} \supseteq J \}$ per ideali $J$ di $A$. Il valore $f(p)$ è l'unico $c \in k$ tale che $f - c \in \mathfrak{m}_p$. Una funzione su un aperto $U$ è regolare esattamente quando è, vicino a ogni punto di $U$, un quoziente $a/h$ con $a, h \in A$ e $h$ senza zeri in quel punto.
:::

::: proof
1. Scegli generatori $a_1, \dots, a_n$ di $A$ e sia $I$ il nucleo dell'omomorfismo $k[x_1, \dots, x_n] \to A$, $x_i \mapsto a_i$. Allora $k[x_1, \dots, x_n]/I \cong A$. Poiché $A$ non ha elementi nilpotenti diversi da $0$, l'ideale $I$ è un ideale radicale. Sia $X = V(I) \subseteq \mathbb{A}^n$. Per il Nullstellensatz i polinomi che si annullano su $X$ sono gli elementi di $I$, quindi $k[X] = k[x_1, \dots, x_n]/I \cong A$.
2. Possiamo considerare $X$ e $X'$ come sottoinsiemi chiusi di spazi affini. Per la @prop:vspc-to-affine esiste esattamente un morfismo $\theta : X' \to X$ con $\theta^* = \alpha' \circ \alpha^{-1}$, ed esattamente un morfismo $\eta : X \to X'$ con $\eta^* = \alpha \circ \alpha'^{-1}$. Allora $(\theta \circ \eta)^* = \eta^* \circ \theta^*$ è l'identità di $k[X]$. Per l'unicità $\theta \circ \eta$ è l'identità di $X$, e nello stesso modo $\eta \circ \theta$ è l'identità di $X'$.
3. La biiezione è la parte 3 del @thm:avar-dictionary. Un insieme chiuso è $V(J)$ per un ideale $J$ di $A$, e $p \in V(J)$ significa $J \subseteq \mathfrak{m}_p$. La funzione $f - f(p)$ si annulla in $p$. Se anche $f - c$ si annulla in $p$, allora $c = f(p)$. L'ultimo enunciato è il @thm:mrat-affine-regular sugli aperti principali.
:::

Possiamo quindi dire «la varietà affine con anello $A$». I suoi punti sono gli ideali massimali di $A$, e non bisogna scegliere generatori. Un omomorfismo $A \to B$ dà un morfismo dalla varietà di $B$ alla varietà di $A$, e le composizioni si conservano.

## Quando un aperto è affine?

Un sottoinsieme aperto di una varietà affine è uno spazio con funzioni, e può essere di nuovo affine. Per $f \in k[X]$ l'insieme $D(f)$ è affine con anello $k[X]_f$ (@prop:mrat-affine-basis). Esiste un criterio per uno spazio qualsiasi.

::: proposition prop:vspc-affine-test (Un criterio per gli spazi affini) {lean="none: the Lean files define spaces with functions, but Mathlib has no affine variety of an affine algebra with its morphism epsilon, so this test has no statement there"}
Sia $U$ uno spazio con funzioni tale che $A = \mathcal{O}_U(U)$ è un'algebra affine. Sia $Y$ la varietà affine con anello $A$ e sia $\varepsilon : U \to Y$ il morfismo che corrisponde all'identità $A \to \mathcal{O}_U(U)$ per la @prop:vspc-to-affine. Allora $U$ è affine se e solo se $\varepsilon$ è un isomorfismo.
:::

::: proof
Un anello di funzioni a valori in un campo non ha elementi nilpotenti diversi da $0$, quindi $Y$ esiste. Se $\varepsilon$ è un isomorfismo, allora $U$ è affine. Se $U$ è affine, allora $U$ e $Y$ sono varietà affini e $\varepsilon^*$ è un isomorfismo dei loro anelli. Quindi $\varepsilon$ è un isomorfismo per la parte 2 del @thm:vspc-affine.
:::

Per il piano senza l'origine, $\mathcal{O}_U(U) = k[x, y]$ per la @prop:mrat-punctured. Quindi $Y = \mathbb{A}^2$ e $\varepsilon$ è l'inclusione, che manca l'origine. Per $\mathbb{P}^1$ l'anello è $k$ e $Y$ è un punto. Uno spazio con troppo poche funzioni non è affine, e dobbiamo descriverlo su pagine più piccole.

::: check chk:vspc-affine
1. Qual è la varietà affine con anello $k \times k$? Quali sono i suoi ideali massimali?
2. Quale varietà affine ha anello $k[x, y]/(xy - 1)$, e a quale sottoinsieme aperto di $\mathbb{A}^1$ è isomorfa?
3. Perché non esiste una varietà affine con anello $k[x]/(x^2)$?
:::
