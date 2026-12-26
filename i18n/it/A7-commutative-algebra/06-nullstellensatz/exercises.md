---
title: Esercizi
source: content/A7-commutative-algebra/06-nullstellensatz/exercises.md
source_hash: "74948962"
translator: agent
reviewed_by: ""
---

::: exercise exr:nlst-real-curve {level=1}
Dimostra che $(x^2 + y^2 + 1)$ è un ideale proprio di $\mathbb{R}[x, y]$ senza zeri reali. Dimostra che è addirittura un ideale primo, considerando $x^2 + y^2 + 1$ come un polinomio in $y$ a coefficienti in $\mathbb{R}[x]$.
:::

::: exercise exr:nlst-real-line {level=1}
Trova tutti gli ideali massimali di $\mathbb{R}[x]$ che non sono della forma $(x - a)$ con $a \in \mathbb{R}$. Quale coppia di numeri complessi corrisponde a ciascuno di essi?
:::

::: exercise exr:nlst-parabola {level=1}
Sia $k$ un campo infinito e $X \subseteq k^2$ la parabola $y = x^2$. Dimostra che $I(X) = (y - x^2)$ e che $k[X] \cong k[x]$. Quale passaggio non funziona per $k = \mathbb{F}_2$?
:::

::: exercise exr:nlst-residue-fields {level=2}
Dimostra la @prop:nlst-residue-fields in più passaggi.

1. Sia $B$ un'algebra affine su $k$ e $\mathfrak{n}$ massimale. Mostra che $B/\mathfrak{n}$ è un'algebra affine e deduci che è un'estensione finita di $k$.
2. Sia $\varphi : A \to B$ un omomorfismo di $k$-algebre. Mostra che $A/\varphi^{-1}(\mathfrak{n})$ è un dominio d'integrità e uno spazio vettoriale di dimensione finita su $k$. Mostra direttamente che un tale dominio è un campo, moltiplicando per un elemento non nullo.
3. Trova $\varphi^{-1}(\mathfrak{n})$ per l'inclusione $\mathbb{R}[x] \to \mathbb{R}[x, y]$ e $\mathfrak{n} = (x^2 + 1, y)$, e confronta i campi residui.
:::

::: exercise exr:nlst-varieties {level=2}
Dimostra la @prop:nlst-varieties in più passaggi, per un campo algebricamente chiuso $k$.

1. Mostra che $V(J) = V(\operatorname{rad}(J))$ per ogni ideale $J$, e che $I(X)$ è un ideale radicale per ogni $X \subseteq k^n$.
2. Dimostra che, sugli ideali radicali e sulle varietà, $V$ e $I$ sono una l'inversa dell'altra.
3. Per le varietà $X$ e $Y$ mostra che $I(X \cup Y) = I(X) \cap I(Y)$ e $I(X \cap Y) = \operatorname{rad}(I(X) + I(Y))$. Mostra con la parabola $y = x^2$ e la retta $y = 0$ che il radicale è necessario.
4. Mostra che le applicazioni invertono le inclusioni, che $X$ è irriducibile esattamente quando $I(X)$ è primo, e che i punti corrispondono agli ideali massimali.
:::

::: exercise exr:nlst-radical {level=2}
Sia $k$ un campo e $J = (x^2, y)$ in $k[x, y]$. Dimostra che $\operatorname{rad}(J) = (x, y)$ e che $V(J)$ è l'origine. Dimostra che $k[x, y]/J$ ha dimensione $2$ su $k$, benché $V(J)$ sia un solo punto.
:::

::: exercise exr:nlst-hyperbola {level=2}
Sia $k$ un campo e $A = k[x, y]/(xy - 1)$.

1. Poni $u = x + y$. Mostra che $A$ è un'algebra finita su $k[u]$, e che $u$ è trascendente su $k$.
2. Mostra che $A$ non è finita su $k[x]$.
3. Sia $k = \mathbb{R}$. Per quali valori reali di $u$ nessun punto reale dell'iperbole sta sopra $u$? Perché ciò non contraddice la @prop:nlst-projection?
:::

::: exercise exr:nlst-rationals {level=2}
Dimostra che $\mathbb{Q}$ non è generato come anello da un numero finito di elementi. Dai una dimostrazione usando i denominatori dei generatori e una usando la @prop:nlst-z-residue.
:::

::: exercise exr:nlst-plane-line {level=2}
Sia $A = k[x, y, z]/(xy, xz)$, l'anello del piano $x = 0$ e della retta $y = z = 0$.

1. Mostra che ogni catena massimale di primi di $A$ inizia con la classe di $(x)$ o di $(y, z)$.
2. Mostra che le catene che iniziano con $(x)$ hanno lunghezza $2$, e quelle che iniziano con $(y, z)$ hanno lunghezza $1$.
3. Trova l'altezza degli ideali massimali $(x, y - 1, z)$, $(x - 1, y, z)$ e $(x, y, z)$ di $A$.
:::

::: exercise exr:nlst-zariski {level=3}
Questa è una seconda dimostrazione del @thm:nlst-zariski, per induzione sul numero $n$ di generatori di $K = k[a_1, \dots, a_n]$.

1. Dimostra il caso $n = 1$.
2. Sia $n \geq 2$. Dimostra che $K$ è un'estensione finita di $k(a_1)$. Quindi il teorema segue se $a_1$ è algebrico su $k$.
3. Supponi che $a_1$ sia trascendente su $k$. Dimostra che esiste un $f \in k[a_1]$ non nullo tale che per ogni $z \in K$ qualche $f^N z$ sia intero su $k[a_1]$.
4. Applica il punto 3 a $z = 1/g$ con un $g \in k[a_1]$ irriducibile che non divide $f$. Usa il fatto che $k[a_1]$ è integralmente chiuso per arrivare a una contraddizione.
:::

::: exercise exr:nlst-strong {level=3}
Dimostra il @thm:nlst-strong a partire dal @thm:nlst-weak senza guardare il testo.

1. Sia $J = (f_1, \dots, f_m)$, e sia $f \neq 0$ un polinomio che si annulla su $V(J)$. Mostra che $f_1, \dots, f_m, 1 - tf$ non hanno zeri comuni in $k^{n+1}$.
2. Deduci $f^N \in J$ da un certificato, e spiega perché la sostituzione $t = 1/f$ è lecita.
3. Svolgi i calcoli per $J = (x^2 + y^2, xy)$ e $f = x + y$ in $\mathbb{C}[x, y]$.
:::

::: exercise exr:nlst-normalization {level=3}
Dimostra il @thm:nlst-noether-normalization su un campo infinito e usalo.

1. Sia $g \in k[x_1, \dots, x_n]$ non nullo con $k$ infinito. Mostra per induzione su $n$ che $g(c) \neq 0$ per un certo $c \in k^n$. Dai un polinomio non nullo su $\mathbb{F}_q$ che si annulla in ogni punto di $\mathbb{F}_q$.
2. Scrivi il passo induttivo del teorema per $A = k[a_1, a_2]$ con una sola relazione $f(a_1, a_2) = 0$.
3. Trova una normalizzazione di $A = \mathbb{Q}[x, y, z]/(xyz - 1)$, e una base di $A$ come modulo sull'anello dei polinomi.
:::

::: exercise exr:nlst-z-residue {level=3}
Dimostra la @prop:nlst-z-residue dal lemma di Zariski, senza anelli di Jacobson. Sia $L = \mathbb{Z}[a_1, \dots, a_n]$ un campo.

1. Supponi che $L$ abbia caratteristica $p > 0$. Mostra che $L$ è finito.
2. Supponi che $L$ abbia caratteristica $0$. Mostra che $L$ è un'estensione finita di $\mathbb{Q}$, e che esiste un intero $c \neq 0$ tale che $L$ è intero su $\mathbb{Z}[1/c]$.
3. Deduci una contraddizione dalla @prop:intx-field.
:::

::: exercise exr:nlst-degree-three {level=3}
Sia $d \geq 2$ e siano $f_1 = x^d$, $f_2 = x z^{d-1} - y^d$, $f_3 = 1 - y z^{d-1}$ in $k[x, y, z]$.

1. Mostra che $f_1, f_2, f_3$ non hanno zeri comuni, su nessun campo.
2. Trova una curva $(t^a, t^b, 1/t)$ su cui $f_2$ e $f_3$ si annullano.
3. Mostra che $\deg g_1 \geq d^3 - d$ per ogni certificato $1 = g_1 f_1 + g_2 f_2 + g_3 f_3$. Confronta $\deg(g_1 f_1)$ con l'@eq:nlst-kollar.
:::

::: exercise exr:nlst-hilbert {level=4 source=hilbert1893}
Hilbert dimostrò il suo teorema eliminando una variabile dopo l'altra, con i risultanti. Questo esercizio dimostra il punto 2 del @thm:nlst-weak in questo modo. Non usa né il lemma di Zariski né le estensioni intere. Sia $k$ algebricamente chiuso, $P = k[x_1, \dots, x_n]$ e $P' = k[x_1, \dots, x_{n-1}]$. Sia $J \neq (0)$ un ideale proprio di $P$ e supponi che l'enunciato valga per $P'$.

1. Mostra che possiamo supporre che $J$ contenga un polinomio $g$ monico in $x_n$, di grado $e \geq 1$ in $x_n$. Mostra che $J' = J \cap P'$ ha uno zero $a' \in k^{n-1}$.
2. Sia $f \in J$, scritto come $f = f_0 + f_1 x_n + \dots + f_s x_n^s$ con $f_i \in P'$ e $s \geq 1$, dove $f_s = 0$ è ammesso. Sia $R \in P'$ il determinante della matrice di Sylvester di $f$ e $g$ come polinomi in $x_n$ di gradi $s$ ed $e$ (@sec:splf-symmetric). Mostra che $R \in J'$, aggiungendo multipli delle altre colonne all'ultima.
3. Supponi che $f(a', x_n) = 1$ come polinomio in $x_n$. Mostra che $R(a') = \pm 1$, una contraddizione.
4. Deduci che i polinomi $f(a', x_n)$ con $f \in J$ formano un ideale proprio di $k[x_n]$, e che $J$ ha uno zero.
:::

::: exercise exr:nlst-uncountable {level=4 source=goelpatilverma2018}
Esiste una dimostrazione breve del Nullstellensatz su un campo non numerabile come $\mathbb{C}$, che conta dimensioni. Sia $k$ un campo algebricamente chiuso non numerabile e sia $K = k[x_1, \dots, x_n]/\mathfrak{m}$ per un ideale massimale $\mathfrak{m}$.

1. Mostra che $K$ è uno spazio vettoriale su $k$ generato da un insieme numerabile.
2. Supponi che $t \in K$ non appartenga a $k$. Mostra che gli elementi $1/(t - c)$ per $c \in k$ sono linearmente indipendenti su $k$.
3. Deduci che $K = k$, e dimostra il punto 1 del @thm:nlst-weak.
4. In quale punto il ragionamento viene meno per la chiusura algebrica di $\mathbb{Q}$?
:::

::: exercise exr:nlst-compute {level=2 compute=true}
Sia $f = x^2 + y^2 - 1$ e $g = x - 1$ in $\mathbb{Q}[x, y]$. Usa l'@alg:nlst-certificate per dimostrare che $y^2$ appartiene a $(f, g)$ e stampa i coefficienti. Cerca $y = uf + vg$ con $N = 0, 1, \dots, 4$. Poi dimostra che $y \notin (f, g)$, così che non esiste un certificato per nessun $N$, e trova $V(f, g)$ e $\operatorname{rad}(f, g)$.
:::

::: exercise exr:nlst-lean (In Mathlib l'insieme degli zeri di un ideale di polinomi è `MvPolynomial.zeroLocus`) {level=2 lean=true}
In Mathlib l'insieme degli zeri di un ideale di polinomi è `MvPolynomial.zeroLocus`. Dimostra il Nullstellensatz forte nella forma con una potenza di $f$, da `MvPolynomial.vanishingIdeal_zeroLocus_eq_radical`.

```lean
import Mathlib

open MvPolynomial

example {k : Type*} [Field k] [IsAlgClosed k] {n : ℕ}
    (J : Ideal (MvPolynomial (Fin n) k)) (f : MvPolynomial (Fin n) k)
    (hf : ∀ a ∈ zeroLocus k J, aeval a f = 0) : ∃ m : ℕ, f ^ m ∈ J := by
  sorry
```
:::
