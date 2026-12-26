---
title: Esercizi
source: content/A7-commutative-algebra/05-integral-extensions/exercises.md
source_hash: "4e2d8fae"
translator: agent
reviewed_by: ""
---

::: exercise exr:intx-sqrt2-sqrt3 {level=1}
Dimostra che $\sqrt 2 + \sqrt 3$ è radice di $x^4 - 10x^2 + 1$, e che questo polinomio è irriducibile su $\mathbb{Q}$. Quindi è il polinomio minimo, e $\sqrt 2 + \sqrt 3$ è intero su $\mathbb{Z}$.
:::

::: exercise exr:intx-half {level=1}
Dimostra direttamente dalla @def:intx-integral che $\tfrac12$ non è intero su $\mathbb{Z}$. Moltiplica un'equazione per $2^n$, e considerala modulo $2$.
:::

::: exercise exr:intx-sqrt5 {level=1}
Dimostra che $(1 + \sqrt 5)/2$ è radice di $x^2 - x - 1$ e non appartiene a $\mathbb{Z}[\sqrt 5]$. Deduci che $\mathbb{Z}[\sqrt 5]$ non è integralmente chiuso.
:::

::: exercise exr:intx-tower {level=2}
Completa i passaggi della dimostrazione della @prop:intx-tower.

1. Siano $A \subseteq A' \subseteq A''$, con $A'$ generato come $A$-modulo da $x_1, \dots, x_r$ e $A''$ generato come $A'$-modulo da $y_1, \dots, y_s$. Dimostra che i prodotti $x_i y_j$ generano $A''$ come $A$-modulo.
2. Dimostra che un elemento intero su $A$ è intero su ogni anello intermedio tra $A$ e $B$.
3. Usa i punti 1 e 2 per dimostrare i punti 2 e 4 della proposizione, e trova i generatori di $\mathbb{Z}[\sqrt 2, \sqrt 3]$ come $\mathbb{Z}$-modulo.
:::

::: exercise exr:intx-ufd-normal {level=2}
Dimostra la @prop:intx-ufd-normal per passaggi.

1. In un dominio a fattorizzazione unica, dimostra che ogni frazione si può scrivere come $a/b$ senza nessun elemento primo che divida sia $a$ sia $b$.
2. Dimostra la proposizione, e deduci che $k[x, y]$ è integralmente chiuso.
3. Dimostra che $\mathbb{Z}[\sqrt{-3}]$ non è un dominio a fattorizzazione unica, usando l'@eq:intx-four oppure la proposizione.
:::

::: exercise exr:intx-quadratic {level=2}
Dimostra la @prop:intx-quadratic per $d = -3$ e $d = -5$ senza il ragionamento generale.

1. Sia $x = r + s\sqrt{-3}$ con $t = 2r$ e $n = r^2 + 3s^2$ interi. Dimostra che $2r$ e $2s$ sono interi della stessa parità, e deduci che $x \in \mathbb{Z}[\omega]$.
2. Fai lo stesso per $d = -5$, e dimostra che $2r$ e $2s$ sono entrambi pari.
3. Trova tutti gli elementi di norma $1$ e $3$ in $\mathbb{Z}[\omega]$.
:::

::: exercise exr:intx-field {level=2}
Dimostra la @prop:intx-field per passaggi.

1. In un dominio, dimostra che un'equazione di dipendenza integrale di grado minimo ha termine noto non nullo.
2. Dimostra il punto 1 della proposizione, e mostra con $k \subseteq k[x]/(x^2)$ che non vale quando $B$ non è un dominio.
3. Dimostra il punto 2, e mostra che $(2) = \mathfrak{q} \cap \mathbb{Z}$ per l'ideale massimale $\mathfrak{q} = (1 + i)$ di $\mathbb{Z}[i]$.
:::

::: exercise exr:intx-cusp {level=2}
Sia $A = k[x^2, x^3] \subseteq k[x]$, l'anello dei polinomi senza termine in $x$.

1. Dimostra che $A$ e $k[x]$ hanno lo stesso campo delle frazioni $k(x)$.
2. Dimostra che $k[x]$ è intero su $A$, e che è integralmente chiuso.
3. Deduci che la chiusura integrale di $A$ in $k(x)$ è $k[x]$, e che $A$ non è integralmente chiuso.
:::

::: exercise exr:intx-discriminant {level=2}
1. Trova la base duale di $1, \sqrt{-5}$ rispetto alla forma traccia di $\mathbb{Q}(\sqrt{-5})$, e verifica che $\mathbb{Z}[\sqrt{-5}]$ ha indice $20$ nel reticolo generato dalla base duale.
2. Dimostra che la base $1, \sqrt 2, \sqrt 3, \sqrt 6$ di $\mathbb{Q}(\sqrt 2, \sqrt 3)$ ha discriminante $9216 = 2^{10} \cdot 3^2$.
3. Dimostra che $(\sqrt 2 + \sqrt 6)/2$ è intero su $\mathbb{Z}$. Quindi $\mathbb{Z}[\sqrt 2, \sqrt 3]$ non è integralmente chiuso, anche se nell'@exr:intx-sqrt2-sqrt3 abbiamo trovato un elemento intero che genera il campo.
:::

::: exercise exr:intx-integral-criteria {level=3}
Dimostra il @thm:intx-integral-criteria con tutti i dettagli.

1. Dimostra il @lem:intx-determinant-trick per $n = 2$ a mano, scrivendo per esteso l'aggiunta.
2. Usa il punto 3 per mostrare che $\sqrt[3]{2} + \sqrt 2$ è intero su $\mathbb{Z}$ senza trovare la sua equazione. Indica un sottoanello $C$ di $\mathbb{R}$ che sia un $\mathbb{Z}$-modulo finitamente generato.
3. Dimostra che il punto 4 richiede che il modulo sia fedele. Trova un $A[b]$-modulo $M \neq 0$, finitamente generato su $A$, con $b$ non intero su $A$.
:::

::: exercise exr:intx-lying-over {level=3}
Dimostra il @thm:intx-lying-over per passaggi, con la @prop:intx-field e la localizzazione.

1. Dimostra che $S^{-1}B$ è intero su $S^{-1}A$ per ogni insieme moltiplicativo $S \subseteq A$.
2. Dimostra che un anello non nullo ha un ideale massimale, e che $B_{\mathfrak{p}} \ne 0$.
3. Completa la dimostrazione. Per $k[x] \subseteq k[x, y]/(y^2 - x)$ con $k$ di caratteristica diversa da $2$, trova tutti i primi sopra $(x - 4)$ e sopra $(x)$.
:::

::: exercise exr:intx-normal-local {level=3}
Dimostra la @prop:intx-normal-local per passaggi.

1. Dimostra che $c/s$ è intero su $S^{-1}A$ quando $c \in B$ è intero su $A$.
2. Dimostra l'altra inclusione, facendo attenzione all'elemento $u$.
3. Sia $A = k[x^2, x^3]$. Dimostra che $A_{x^2} = k[x, 1/x]$, e che ogni ideale massimale di $A$ diverso da $(x^2, x^3)$ non contiene $x^2$. Deduci che $A_{\mathfrak{m}}$ è integralmente chiuso per ogni $\mathfrak{m}$ di questo tipo.
:::

::: exercise exr:intx-going-down {level=3}
Completa i passaggi della dimostrazione del @thm:intx-going-down.

1. Mostra che $U$ è un insieme moltiplicativo di $B$, e che $0 \notin U$.
2. Sia $y = as$ con $a \in K$ non nullo. Mostra che $a^{-r} m_y(ax)$ è il polinomio minimo di $s = y/a$ su $K$.
3. Mostra che un primo di $B$ che non incontra $U$ e contiene $\mathfrak{p}'B$ è contenuto in $\mathfrak{q}$ e sta sopra $\mathfrak{p}'$. Trova un tale primo per $\mathfrak{q} = (x, 2 + i)$ e $\mathfrak{p}' = (5)$ in $\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$.
:::

::: exercise exr:intx-cusp-curve {level=3}
Sia $R = k[x, y]/(y^2 - x^3)$, l'anello della cuspide.

1. Dimostra che $\varphi : k[x, y] \to k[t]$ con $x \mapsto t^2$ e $y \mapsto t^3$ ha nucleo $(y^2 - x^3)$. Scrivi $f = f_0(x) + y f_1(x)$ modulo $y^2 - x^3$, e separa $\varphi(f)$ in parti di grado pari e dispari.
2. Deduci che $R \cong k[t^2, t^3]$ è un dominio, e che il suo campo delle frazioni è $k(t)$, con $t = y/x$.
3. Dimostra che la chiusura integrale di $R$ in $k(t)$ è $k[t]$.
:::

::: exercise exr:intx-going-down-fails {level=4 source=eisenbud1995}
Sia $B = k[x, y]$ e sia $A$ l'anello degli $f \in B$ tali che $f(0, y) = f(1, y)$, come nella @fig:intx-counterexample.

1. Dimostra che $B = A[x]$ è intero su $A$. Sia $\mathfrak{q} = (x, y)$ e $\mathfrak{p} = \mathfrak{q} \cap A$. Sia $\mathfrak{p}' = (x + y - 1)B \cap A$. Dimostra che $\mathfrak{p}' \subsetneq \mathfrak{p}$, usando $x^2 - x$.
2. Supponi che $\mathfrak{q}' \subseteq \mathfrak{q}$ sia un primo di $B$ sopra $\mathfrak{p}'$. Dimostra che $(x + y - 1)(y - x) \in A$, e deduci che $y - x \in \mathfrak{q}'$.
3. Dimostra che $f = x(x - 1)(y - x) \in A$ appartiene a $\mathfrak{q}'$ ma non a $(x + y - 1)B$. Deduci che il going down non vale per $A \subseteq B$.

I libri di algebra commutativa, come [@eisenbud1995], danno esempi di questo tipo, costruiti incollando punti o rette.
:::

::: exercise exr:intx-cohen-seidenberg {level=4 source=cohenseidenberg1946}
Cohen e Seidenberg dimostrarono il lying over, il going up e il going down nel 1946. Questo esercizio dimostra le versioni per catene, e il fatto sugli ideali estesi che sta alla base del lying over.

1. Dimostra che salendo un passo alla volta si ottiene un sollevamento di ogni catena finita $\mathfrak{p}_0 \subseteq \dots \subseteq \mathfrak{p}_n$, partendo da un qualsiasi $\mathfrak{q}_0$ sopra $\mathfrak{p}_0$. Enuncia e dimostra lo stesso per il going down.
2. Sia $A \subseteq B$ un'estensione intera e sia $\mathfrak{p}$ un primo di $A$. Dimostra che $\mathfrak{p}B \cap A = \mathfrak{p}$, usando il @lem:intx-ideal-integral.
3. Sia $\mathfrak{q}$ massimale tra gli ideali di $B$ che contengono $\mathfrak{p}B$ e che non incontrano $A \setminus \mathfrak{p}$. Dimostra che $\mathfrak{q}$ esiste, che è primo e che sta sopra $\mathfrak{p}$. Questo dimostra il lying over senza la localizzazione.
:::

::: exercise exr:intx-compute {level=2 compute=true}
Esegui l'@alg:intx-fibre sui primi minori di $30$. Classificali in primi che si ramificano, si spezzano o sono inerti, e verifica che quelli che si spezzano sono i primi $\equiv 1 \pmod 4$. Per ogni primo $p$ che si spezza, trova $a + bi$ con $(p, i - r) = (a + bi)$ per la radice minore $r$.
:::

::: exercise exr:intx-lean {level=2 lean=true}
In Mathlib un dominio integralmente chiuso è `IsIntegrallyClosed`. Dimostra che un dominio a fattorizzazione unica è integralmente chiuso.

```lean
import Mathlib

example (R : Type*) [CommRing R] [IsDomain R] [UniqueFactorizationMonoid R] :
    IsIntegrallyClosed R := by
  sorry
```
:::
