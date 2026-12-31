---
title: Aperti principali
source: content/G7-algebraic-varieties/01-affine-varieties/07-avar-principal.md
source_hash: "211fdb09"
translator: agent
reviewed_by: ""
---

La retta privata dell'origine non è chiusa in $\mathbb{A}^1$. Eppure l'iperbole $xy = 1$ si proietta su di essa in modo biiettivo. Quindi questo insieme aperto è una varietà affine, se lo mettiamo nel piano. Lo stesso vale per ogni insieme aperto definito da una condizione $f \neq 0$.

::: definition def:avar-principal (Aperto principale)
Sia $X$ una varietà affine e $f \in k[X]$. L'insieme $D(f) = \{ p \in X : f(p) \neq 0 \} = X \setminus V(f)$ è l'**aperto principale** di $f$.
:::

::: lean def:avar-principal
:::

In A7 si usano le stesse lettere per l'insieme corrispondente di ideali primi, e i punti del nostro $D(f)$ sono i suoi punti chiusi. Vale $D(f) \cap D(g) = D(fg)$. Ogni insieme aperto $X \setminus V(f_1, \dots, f_r)$ è l'unione degli insiemi $D(f_1), \dots, D(f_r)$. Quindi gli aperti principali formano una base della topologia, e per ogni insieme aperto ne basta un numero finito.

Ogni elemento della localizzazione $k[X]_f$ è una frazione $g/f^n$ (A7, @def:lclz-away), e definisce la funzione $p \mapsto g(p)/f(p)^n$ su $D(f)$. Cerchiamo una varietà con queste funzioni. La nuova funzione $1/f$ diventa una nuova coordinata $s$ (@fig:avar-hyperbola). Per $X \subseteq \mathbb{A}^n$ poni
$$ X_f = \{ (p, s) \in X \times \mathbb{A}^1 : s\,f(p) = 1 \} \subseteq \mathbb{A}^{n + 1} . $$ {#eq:avar-xf}

::: figure fig:avar-hyperbola {fig=g7-avar-hyperbola width=0.6}
I punti reali dell'iperbole $xs = 1$ sopra la retta. Ogni punto $x \neq 0$ della retta ha esattamente un punto della curva sopra o sotto di esso, all'altezza $s = 1/x$. Nessun punto della curva sta sopra $0$.
:::

::: proposition prop:avar-principal (Un aperto principale è una varietà affine) {lean="none: Mathlib has no affine variety X_f in k^(n + 1) for a principal open set, nor the isomorphism of its coordinate ring with the localization"}
Sia $X$ una varietà affine e $f \in k[X]$. L'insieme $X_f$ è una varietà affine, e la proiezione $\pi : X_f \to X$, $(p, s) \mapsto p$, è un omeomorfismo da $X_f$ su $D(f)$. L'anello delle coordinate $k[X_f]$ è isomorfo alla localizzazione $k[X]_f$.
:::

::: proof
*L'insieme.* $X_f$ è l'insieme degli zeri di $sf - 1$ nella varietà $X \times \mathbb{A}^1$, quindi è chiuso. L'applicazione $\pi$ è una biiezione su $D(f)$ con inversa $p \mapsto (p, 1/f(p))$.

*La topologia.* L'applicazione $\pi$ è un'applicazione polinomiale, quindi è continua. Mostriamo che trasforma gli insiemi chiusi in sottoinsiemi chiusi di $D(f)$. Ogni sottoinsieme chiuso di $X_f$ è un'intersezione di insiemi $V(h)$ con $h \in k[X_f]$, e $\pi$ è iniettiva, quindi basta considerare un solo $V(h)$. Scrivi $h = \sum_{i=0}^{N} g_i s^i$ con $g_i \in k[X]$. Poiché $sf = 1$ su $X_f$, si ha $f^N h = \sum_i g_i f^{N - i}$, e questa è una funzione $g$ in $k[X]$. Il fattore $f^N$ non ha zeri su $X_f$. Quindi $\pi(V(h)) = V(g) \cap D(f)$, un sottoinsieme chiuso di $D(f)$.

*L'anello.* Il pullback $\pi^* : k[X] \to k[X_f]$ manda $f$ in un'unità di inversa $s$. Per A7, @thm:lclz-universal, esiste un omomorfismo $\alpha : k[X]_f \to k[X_f]$ con $\alpha(g/f^n) = \pi^*(g)\,s^n$. È suriettivo, poiché $k[X_f]$ è generato da $\pi^*(k[X])$ e $s = \alpha(1/f)$. Per il nucleo, sia $\alpha(g/f^n) = 0$. Allora $g(p)/f(p)^n = 0$ per ogni $p \in D(f)$, quindi $g$ si annulla su $D(f)$, e $fg$ si annulla su $X$. Perciò $fg = 0$ in $k[X]$, e $g/f^n = fg/f^{n+1} = 0$ in $k[X]_f$.
:::

D'ora in poi consideriamo $D(f)$ come una varietà affine, con la biiezione $\pi$, con anello delle coordinate $k[X]_f$.

::: example ex:avar-principal-plane (Pezzi del piano)
In $\mathbb{A}^2$ l'insieme $D(x)$ è il piano privato della retta $x = 0$, e il suo anello delle coordinate è $k[x, x^{-1}, y]$. L'insieme $D(xy) = D(x) \cap D(y)$ è il piano privato degli assi. Il suo anello è $k[x, x^{-1}, y, y^{-1}]$.

L'unione $U = D(x) \cup D(y) = \mathbb{A}^2 \setminus \{(0, 0)\}$ è aperta e non è della forma $D(f)$. Se $U = D(f)$, allora $V(f)$ è l'origine, quindi $f$ non è costante. Per la @prop:avar-hypersurface l'ideale $(x, y)$ dell'origine avrebbe un generatore. Ma $x$ e $y$ non hanno fattore comune a parte le costanti. Il Capitolo 3 mostra di più: con una definizione naturale delle sue funzioni, $U$ non è una varietà affine.
:::

## Gruppi di matrici

Le matrici $n \times n$ a coefficienti in $k$ sono i punti di $\mathbb{A}^{n^2}$, con coordinate $x_{ij}$. Il determinante è un polinomio nelle $x_{ij}$. Quindi il gruppo lineare speciale e il gruppo lineare generale sono
$$ \mathrm{SL}_n(k) = V(\det - 1) , \qquad \mathrm{GL}_n(k) = D(\det) . $$ {#eq:avar-groups}
Il primo è un'ipersuperficie in $\mathbb{A}^{n^2}$. Il secondo è un aperto principale, quindi è una varietà affine con anello delle coordinate $k[x_{ij}]$ con $\det$ invertito. Per $n = 1$ è l'iperbole. Come sottoinsieme aperto non vuoto di uno spazio irriducibile, $\mathrm{GL}_n(k)$ è irriducibile. Lo stesso vale per $\mathrm{SL}_n(k)$, per l'@exr:avar-sl2.

La struttura di gruppo è data da applicazioni polinomiali. Gli elementi di un prodotto $AB$ sono polinomi negli elementi di $A$ e $B$. Gli elementi di $A^{-1}$ sono gli elementi della matrice aggiunta divisi per $\det A$. Sono polinomi nelle $x_{ij}$ e in $1/\det$, quindi appartengono all'anello delle coordinate di $\mathrm{GL}_n(k)$. Su $\mathrm{SL}_n(k)$ l'inversa è la matrice aggiunta.

::: check chk:avar-principal
1. Sia $X = V(xy) \subseteq \mathbb{A}^2$. Trova l'insieme $D(x)$, la sua chiusura in $X$ e l'anello $k[X]_x$.
2. Dimostra che $D(f) = X$ esattamente quando $f$ è un'unità di $k[X]$.
3. L'applicazione $A \mapsto A^{-1}$ su $\mathrm{SL}_2(k)$ ha coordinate che sono polinomi di grado $1$ negli elementi. Scrivile.
:::
