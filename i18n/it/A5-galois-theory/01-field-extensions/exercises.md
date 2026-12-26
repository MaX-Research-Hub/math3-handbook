---
title: Esercizi
source: content/A5-galois-theory/01-field-extensions/exercises.md
source_hash: "3b26cbe4"
translator: agent
reviewed_by: ""
---

::: exercise exr:fext-sqrt5-i {level=1}
Calcola $[\mathbb{Q}(\sqrt 5, i) : \mathbb{Q}]$ e una base di $\mathbb{Q}(\sqrt 5, i)$ su $\mathbb{Q}$. Elenca tre campi intermedi di grado 2.
:::

::: exercise exr:fext-minpoly-1-sqrt3 {level=1}
Calcola il polinomio minimo su $\mathbb{Q}$ di $1 + \sqrt 3$ e di $(1 + \sqrt 3)/2$. Qual è il polinomio minimo di $1 + \sqrt 3$ su $\mathbb{Q}(\sqrt 3)$?
:::

::: exercise exr:fext-inverse-2-sqrt3 {level=1}
Scrivi $1/(2 + \sqrt 3)$ e $1/(1 - 2\sqrt 3)$ nella forma $a + b\sqrt 3$ con $a$ e $b$ razionali. Verifica entrambe le risposte con la norma dell'@ex:fext-norms.
:::

::: exercise exr:fext-sqrt6-sqrt3 {level=1}
Dimostra che $\sqrt 2 \notin \mathbb{Q}(\sqrt 6)$ e $\sqrt 2 \notin \mathbb{Q}(\sqrt 3)$. Deduci che i tre campi $\mathbb{Q}(\sqrt 2)$, $\mathbb{Q}(\sqrt 3)$ e $\mathbb{Q}(\sqrt 6)$ della @fig:fext-sqrt2-sqrt3-lattice sono distinti.
:::

::: exercise exr:fext-pi-ring {level=1}
Sia $\pi$ trascendente su $\mathbb{Q}$, come dimostrò Lindemann. Dimostra che $1/\pi$ non è della forma $f(\pi)$ con $f \in \mathbb{Q}[x]$. Deduci che $\mathbb{Q}[\pi] \neq \mathbb{Q}(\pi)$.
:::

::: exercise exr:fext-sqrt23-minpoly {level=2}
Dimostra in due modi che $x^4 - 10x^2 + 1$ è il polinomio minimo di $\sqrt 2 + \sqrt 3$ su $\mathbb{Q}$.

1. Usa la @prop:fext-sqrt2-sqrt3 e il @thm:fext-degree-minpoly.
2. Dimostra direttamente che il polinomio non ha radici razionali e non è il prodotto di due polinomi di secondo grado a coefficienti razionali. (Suggerimento: per il lemma di Gauss puoi supporre che i due fattori stiano in $\mathbb{Z}[x]$.)

Poi dimostra che si scompone su $\mathbb{Q}(\sqrt 2)$ e dai i fattori.
:::

::: exercise exr:fext-sqrt2-sqrt3-not-iso {level=2}
Dimostra che non esiste un omomorfismo di anelli $\mathbb{Q}(\sqrt 2) \to \mathbb{Q}(\sqrt 3)$. (Suggerimento: dove può andare $\sqrt 2$?) Quindi i due campi non sono isomorfi, benché entrambi abbiano grado 2 su $\mathbb{Q}$.
:::

::: exercise exr:fext-cbrt2-sqrt2 {level=2}
Dimostra che $[\mathbb{Q}(\sqrt[3]{2}, \sqrt 2) : \mathbb{Q}] = 6$, e che $\mathbb{Q}(\sqrt[3]{2}, \sqrt 2) = \mathbb{Q}(\sqrt[6]{2})$. Qual è il polinomio minimo di $\sqrt[6]{2}$?
:::

::: exercise exr:fext-norm-cubic {level=2}
Sia $\theta = \sqrt[3]{2}$. Scrivi la matrice della moltiplicazione per $\beta = a + b\theta + c\theta^2$ nella base $1, \theta, \theta^2$, e mostra che
$$ N(\beta) = a^3 + 2b^3 + 4c^3 - 6abc , \qquad \operatorname{Tr}(\beta) = 3a . $$
Usa la formula per verificare che $N(1 + \theta) = 3$ e $N(1 + \theta + \theta^2) = 1$, e spiega il secondo valore con l'@eq:fext-cbrt-inverse e la @prop:fext-norm-multiplicative.
:::

::: exercise exr:fext-norm-conjugates {level=2}
1. Dimostra che $x^4 - 10x^2 + 1 = \prod (x - (\pm\sqrt 2 \pm \sqrt 3))$, il prodotto sulle quattro scelte dei segni.
2. Sia $L = K(\alpha)$ di grado $n$ su $K \subseteq \mathbb{C}$, e siano $\alpha_1, \dots, \alpha_n$ le radici complesse di $m_\alpha$, con le loro molteplicità. Dimostra che $N(\alpha) = \alpha_1 \cdots \alpha_n$ e $\operatorname{Tr}(\alpha) = \alpha_1 + \dots + \alpha_n$.
3. Deduci che la norma di $1 + \sqrt 2 + \sqrt 3$ da $\mathbb{Q}(\sqrt 2, \sqrt 3)$ a $\mathbb{Q}$ è il prodotto dei quattro numeri $1 \pm \sqrt 2 \pm \sqrt 3$, e che vale $-8$.
:::

::: exercise exr:fext-sqrt2-cbrt3-minpoly {level=2 compute=true}
Sia $\gamma = \sqrt 2 + \sqrt[3]{3}$. Scrivi le potenze $\gamma^0, \dots, \gamma^6$ nella base $\sqrt 2^{\,i}\sqrt[3]{3}^{\,j}$ ($0 \le i \le 1$, $0 \le j \le 2$) di $\mathbb{Q}(\sqrt 2, \sqrt[3]{3})$, a mano o con il pacchetto `examples/A5/numfield`. Trova la dipendenza lineare, e verifica che
$$ m_\gamma = x^6 - 6x^4 - 6x^3 + 12x^2 - 36x + 1 . $$
Poi calcola $N(\gamma)$ e $\operatorname{Tr}(\gamma)$ da $m_\gamma$, e verificali con `Norm` e `Trace`.
:::

::: exercise exr:fext-lean-tower {level=2 lean=true}
In Mathlib un'estensione $L/K$ è una coppia di campi con un'istanza `Algebra K L`, e il grado $[L : K]$ è `Module.finrank K L`. Una torre $F \subseteq K \subseteq L$ è formata da tre istanze di questo tipo con `IsScalarTower F K L`, e la legge della torre è il teorema `Module.finrank_mul_finrank`. Completa la dimostrazione.

```lean
example (F K L : Type*) [Field F] [Field K] [Field L] [Algebra F K] [Algebra K L] [Algebra F L]
    [IsScalarTower F K L] (h1 : Module.finrank F K = 2) (h2 : Module.finrank K L = 3) :
    Module.finrank F L = 6 := by
  sorry
```

Quale esempio del capitolo copre questo enunciato?
:::

::: lean exr:fext-lean-tower
:::

::: exercise exr:fext-simple-structure-direct {level=3}
Dimostra parti del @thm:fext-simple-structure senza anelli quoziente. Sia $\alpha$ algebrico su $K$ con polinomio minimo $m$ di grado $n$, e sia $K[\alpha]$ l'insieme degli $f(\alpha)$ con $f \in K[x]$.

1. Usa la divisione per $m$ per mostrare che $1, \alpha, \dots, \alpha^{n-1}$ generano $K[\alpha]$, e la minimalità di $m$ per mostrare che sono linearmente indipendenti.
2. Usa l'algoritmo di Euclide esteso per mostrare che ogni elemento non nullo di $K[\alpha]$ ha un inverso in $K[\alpha]$.
3. Deduci che $K[\alpha] = K(\alpha)$ e $[K(\alpha) : K] = n$.
:::

::: exercise exr:fext-sum-module {level=3}
Questo esercizio dà una seconda dimostrazione, dovuta a Dedekind, del fatto che una somma di elementi algebrici è algebrica. Siano $\alpha$ e $\beta$ algebrici su $K$ di gradi $d$ ed $e$, e sia $V$ il sottospazio su $K$ generato dai $de$ prodotti $\alpha^i\beta^j$ con $0 \le i < d$ e $0 \le j < e$.

1. Dimostra che $\alpha V \subseteq V$ e $\beta V \subseteq V$.
2. Deduci che la moltiplicazione per $\gamma = \alpha + \beta$ è un'applicazione lineare di $V$, e che il suo polinomio caratteristico $\chi$ ha grado al più $de$.
3. Usa il teorema di Cayley-Hamilton e il fatto che $1 \in V$ per mostrare che $\chi(\gamma) = 0$.
4. Ripeti l'argomento con $\alpha = \sqrt 2$ e $\beta = \sqrt 3$, e confronta $\chi$ con l'@exr:fext-sqrt23-minpoly.
:::

::: exercise exr:fext-prime-degree {level=3}
Sia $L/K$ un'estensione di grado primo $p$.

1. Dimostra che gli unici campi intermedi sono $K$ e $L$.
2. Dimostra che $L = K(\alpha)$ per ogni $\alpha \in L \setminus K$.
3. Dimostra che $x^3 - 2$ non ha radici in alcun campo $E \subseteq \mathbb{C}$ di grado 2 su $\mathbb{Q}$.
:::

::: exercise exr:fext-norm-tower {level=3}
Siano $K \subseteq E \subseteq L$ estensioni finite, con $r = [L : E]$, e sia $\beta \in E$.

1. Prendi una base $e_1, \dots, e_s$ di $E$ su $K$ e una base $\ell_1, \dots, \ell_r$ di $L$ su $E$. Dimostra che nella base dei prodotti $e_i\ell_j$ la matrice della moltiplicazione per $\beta$ su $L$ è a blocchi diagonali, con $r$ copie della matrice di $\beta$ su $E$.
2. Deduci che $N_{L/K}(\beta) = N_{E/K}(\beta)^r$ e $\operatorname{Tr}_{L/K}(\beta) = r\operatorname{Tr}_{E/K}(\beta)$.
3. Verifica i tre valori del @pit:fext-norm-depends.
:::

::: exercise exr:fext-quadratic {level=3}
Sia $K$ un campo con $1 + 1 \neq 0$, e sia $L/K$ un'estensione di grado 2.

1. Dimostra che $L = K(\alpha)$ per qualche $\alpha$ con $\alpha^2 = d \in K$, dove $d$ non è un quadrato in $K$. (Suggerimento: completa il quadrato in $m_\beta$ per qualche $\beta \notin K$.)
2. Dimostra che $K(\sqrt d) = K(\sqrt{d'})$ per $d$ e $d'$ non quadrati esattamente quando $d/d'$ è un quadrato in $K$.
3. Su $\mathbb{F}_2$, dimostra che $\mathbb{F}_4 = \mathbb{F}_2(\alpha)$ con $\alpha^2 + \alpha + 1 = 0$ non è della forma $\mathbb{F}_2(\sqrt d)$.
:::

::: exercise exr:fext-kronecker {level=4 source=kronecker1887}
Per calcolare con una radice di un polinomio irriducibile $m$, Kronecker usava la classe di $x$ in $K[x]/(m)$, senza mai scegliere quale numero complesso fosse la radice. Sia $L_0 = \mathbb{Q}[x]/(x^3 - 2)$, e sia $t$ la classe di $x$.

1. Dimostra che $t \mapsto \sqrt[3]{2}$, $t \mapsto \omega\sqrt[3]{2}$ e $t \mapsto \omega^2\sqrt[3]{2}$ definiscono tre omomorfismi iniettivi $L_0 \to \mathbb{C}$, e che sono gli unici.
2. Deduci che i tre campi $\mathbb{Q}(\omega^k\sqrt[3]{2})$ sono isomorfi, benché solo uno di essi sia contenuto in $\mathbb{R}$.
3. Dimostra che $x^2 + x + 1$ non ha radici in $L_0$, usando solo i gradi. Il metodo di Kronecker per ottenere un campo in cui $x^3 - 2$ ha tutte le sue radici è aggiungere a $L_0$ una radice di $x^2 + x + 1$ nello stesso modo. Dimostra che il risultato ha grado 6 su $\mathbb{Q}$.
:::

::: exercise exr:fext-steinitz {level=4 source=steinitz1910}
Steinitz dimostrò che un'estensione finita è semplice esattamente quando ha solo un numero finito di campi intermedi. Questo esercizio dimostra una direzione per un campo infinito $K$.

1. Sia $L = K(\alpha, \beta)$ con un numero finito di campi intermedi. Considera i campi $K(\alpha + c\beta)$ per $c \in K$. Dimostra che esistono due valori $c \neq c'$ che danno lo stesso campo, e deduci che $\beta$ e $\alpha$ vi appartengono. Quindi $L = K(\alpha + c\beta)$.
2. Deduci per induzione che $L = K(\theta)$ ogni volta che $L/K$ è finita con un numero finito di campi intermedi.
3. Trova un $c \in \mathbb{Q}$ per cui $\mathbb{Q}(\sqrt[3]{2}, \omega) = \mathbb{Q}(\sqrt[3]{2} + c\,\omega)$, e verifica con `MinPoly`.
:::
