---
title: Esercizi
source: content/A5-galois-theory/11-algebraic-closure/exercises.md
source_hash: "17d38c81"
translator: agent
reviewed_by: ""
---

::: exercise exr:aclo-real-algebraic {level=1}
Sia $A = \overline{\mathbb{Q}} \cap \mathbb{R}$ il campo dei numeri algebrici reali. Dimostra che $A$ non è algebricamente chiuso e che $A(i) = \overline{\mathbb{Q}}$. (Per $\alpha \in \overline{\mathbb{Q}}$, considera la parte reale e la parte immaginaria $(\alpha + \bar\alpha)/2$ e $(\alpha - \bar\alpha)/2i$.)
:::

::: exercise exr:aclo-qpi {level=1}
L'estensione $\mathbb{Q}(\pi)/\mathbb{Q}$ è algebrica? Trova $\operatorname{trdeg}_{\mathbb{Q}} \mathbb{Q}(\pi)$ e il grado $[\mathbb{Q}(\pi) : \mathbb{Q}(\pi^2)]$. Il campo $\mathbb{Q}(\pi)$ è isomorfo a $\mathbb{Q}(\pi^2)$?
:::

::: exercise exr:aclo-basis-examples {level=1}
Trova una base di trascendenza e il grado di trascendenza su $\mathbb{Q}$ di ciascun campo, dove $x$, $y$, $z$ sono variabili indipendenti:

1. $\mathbb{Q}(x, y, z, \sqrt{xy}, (x + y)/z)$;
2. $\mathbb{Q}(x, \sqrt x, \sqrt[3]{x})$;
3. $\mathbb{Q}(x + y, x - y, xy)$.
:::

::: exercise exr:aclo-sin-one {level=1}
Usa la @prop:aclo-hermite-lindemann per dimostrare che $\sin 1$, $\cos 1$ e $\ln 3$ sono trascendenti. (Se $\sin 1$ fosse algebrico, che cosa sarebbe $e^i$?)
:::

::: exercise exr:aclo-fp-count {level=1}
Usa la @prop:aclo-fpbar per contare gli elementi di $\overline{\mathbb{F}}_2$ di grado esattamente 4 su $\mathbb{F}_2$ e quelli di grado esattamente 12. Quanti sono i polinomi irriducibili monici di grado 12 su $\mathbb{F}_2$?
:::

::: exercise exr:aclo-two-factorial {level=2}
Dimostra che $\sum_{k=1}^{\infty} 2^{-k!}$ è un numero di Liouville. Più in generale, dimostra che $\sum_{k=1}^\infty b^{-k!}$ è un numero di Liouville per ogni intero $b \geq 2$.
:::

::: exercise exr:aclo-symmetric-independent {level=2}
Dimostra che $x + y$ e $xy$ sono algebricamente indipendenti su $\mathbb{Q}$ in $\mathbb{Q}(x, y)$. (Il campo $\mathbb{Q}(x, y)$ è algebrico su $\mathbb{Q}(x + y, xy)$, poiché $x$ e $y$ sono le radici di $T^2 - (x + y)T + xy$. Confronta i gradi di trascendenza.) Fai lo stesso per $e_1, e_2, e_3$ in tre variabili.
:::

::: exercise exr:aclo-cone {level=2}
Il polinomio $x^2 + y^2 - z^2$ è irriducibile in $\mathbb{Q}[x, y, z]$. Sia $F$ il campo delle frazioni di $\mathbb{Q}[x, y, z]/(x^2 + y^2 - z^2)$. Dimostra che $\operatorname{trdeg}_{\mathbb{Q}} F = 2$. Poi dimostra che $F = \mathbb{Q}(z, t)$ con $t = y/(z + x)$, quindi che $F$ è puramente trascendente. (Applica la @prop:aclo-circle a $x/z$ e $y/z$.)
:::

::: exercise exr:aclo-t-squared {level=2}
Dimostra che $[\mathbb{Q}(t) : \mathbb{Q}(t^2)] = 2$ e $[\mathbb{Q}(t) : \mathbb{Q}(t^3/(t + 1))] = 3$, e trova il polinomio minimo di $t$ in ciascun caso. Per quali $u$ della forma $(at + b)/(ct + d)$ si ha $\mathbb{Q}(u) = \mathbb{Q}(t)$?
:::

::: exercise exr:aclo-countable-closure {level=2}
Dimostra che un'estensione algebrica di un campo numerabile è numerabile. Deduci che $\overline{\mathbb{F}}_p$, $\overline{\mathbb{Q}}$ e una chiusura algebrica di $\mathbb{Q}(t)$ sono numerabili e che nessuno di essi è isomorfo a $\mathbb{C}$.
:::

::: exercise exr:aclo-compute {level=2 compute=true}
Usa il pacchetto `examples/A5/transcend`.

1. Stampa `Digits(30)` e `LiouvillePartial(n)` per $n = 1, \dots, 4$.
2. Costruisci una tabella di `LogScaledError(n, d)` per $n = 1, \dots, 4$ e $d = 2, 3, 4$. Per quali coppie $q_n^d\,|L - p_n/q_n|$ è minore di $10^{-20}$?
3. Confronta `SqrtTwoMin(1000)` con la limitazione $1/(2\sqrt 2 + 1)$ dell'@ex:aclo-sqrt2.
4. Usa `TrDeg` per trovare il grado di trascendenza di $\mathbb{Q}(x + y + z, xy + yz + zx, xyz, x^2 + y^2 + z^2)$ e del campo generato dal singolo elemento $x^2 + y^2 + z^2$.
:::

::: exercise exr:aclo-lean {level=2 lean=true}
In Mathlib, `liouvilleNumber m` è $\sum_{i \geq 0} m^{-i!}$, che conta la posizione 1 due volte, poiché $0! = 1! = 1$. Quindi `liouvilleNumber 10` è $L + 1/10 = 0.210001\dots$. Dimostra in Lean che è trascendente su $\mathbb{Z}$. Il lemma `liouville_liouvilleNumber` afferma che è un numero di Liouville per $m \geq 2$, e `Liouville.transcendental` è il @cor:aclo-liouville-transcendental.

```lean
example : Transcendental ℤ (liouvilleNumber 10) := by
  sorry
```
:::

::: lean exr:aclo-lean
:::

::: exercise exr:aclo-countable-construction {level=3}
Sia $K$ un campo numerabile. Elenca i polinomi monici di grado almeno 1 su $K$ come $f_1, f_2, \dots$. Sia $E_0 = K$ e sia $E_n$ un campo di spezzamento di $f_n$ su $E_{n-1}$. Dimostra che l'unione degli $E_n$ è una chiusura algebrica di $K$. Questo dimostra il @thm:aclo-existence per campi numerabili senza il lemma di Zorn. (Un polinomio sull'unione ha i suoi coefficienti in qualche $E_n$. Dimostra che ciascuna delle sue radici è algebrico su $K$ e che il polinomio minimo su $K$ di tale radice è qualche $f_N$.)
:::

::: exercise exr:aclo-cbrt2 {level=3}
Sia $\alpha = \sqrt[3]{2}$. Usa $p^3 - 2q^3 = (p - \alpha q)(p^2 + \alpha pq + \alpha^2q^2)$ per dimostrare che
$$ \Big|\alpha - \frac pq\Big| \geq \frac{1}{(3\alpha^2 + 3\alpha + 1)\,q^3} \approx \frac{0.105}{q^3} $$
per tutti gli interi $p$ e $q \geq 1$. Confronta con la costante che dà la dimostrazione del @thm:aclo-liouville.
:::

::: exercise exr:aclo-tower-additive {level=3}
Siano $K \subseteq L \subseteq M$ campi. Sia $B$ una base di trascendenza di $L/K$ e $C$ una di $M/L$. Dimostra che $B \cup C$ è una base di trascendenza di $M/K$ e che
$$ \operatorname{trdeg}_K M = \operatorname{trdeg}_K L + \operatorname{trdeg}_L M . $$
:::

::: exercise exr:aclo-c-subfield {level=3}
Dimostra che $\mathbb{C}$ è isomorfo a un sottocampo proprio di sé stesso. (Rimuovi un elemento $b$ da una base di trascendenza $B$ di $\mathbb{C}/\mathbb{Q}$ e prendi gli elementi algebrici su $\mathbb{Q}(B \setminus \{b\})$.)
:::

::: exercise exr:aclo-galois-qbar {level=3}
Siano $p_1, p_2, \dots$ i numeri primi e sia $F = \mathbb{Q}(\sqrt{p_1}, \sqrt{p_2}, \dots) \subseteq \overline{\mathbb{Q}}$. Supponi che $\sqrt{p_{n+1}} \notin \mathbb{Q}(\sqrt{p_1}, \dots, \sqrt{p_n})$ per ogni $n$. Dimostra che per ogni successione di segni $\varepsilon_1, \varepsilon_2, \dots$ esiste un automorfismo di $F$ tale che $\sqrt{p_k} \mapsto \varepsilon_k\sqrt{p_k}$. Poi usa il @thm:aclo-uniqueness per dimostrare che gli automorfismi di $\overline{\mathbb{Q}}$ sono una quantità non numerabile.
:::

::: exercise exr:aclo-luroth-subfield {level=3}
Sia $M = \mathbb{Q}(t^2 + t^{-2}, t^3 + t^{-3}) \subseteq \mathbb{Q}(t)$. Trova $u$ tale che $M = \mathbb{Q}(u)$ e calcola $[\mathbb{Q}(t) : M]$. (Scrivi entrambi i generatori in termini di $w = t + 1/t$.) Poi dimostra che ogni campo $M$ con $\mathbb{Q} \subsetneq M \subseteq \mathbb{Q}(t)$ è isomorfo a $\mathbb{Q}(t)$.
:::

::: exercise exr:aclo-liouville-1844 {level=4 source=liouville1844}
Liouville costruì numeri trascendenti mediante serie a convergenza rapida. Dimostra che per ogni successione $(a_k)$ con $a_k \in \{1, 2\}$, il numero $\sum_k a_k 10^{-k!}$ è un numero di Liouville. Deduci che i numeri di Liouville sono una quantità non numerabile e che l'insieme dei numeri di Liouville è denso in $\mathbb{R}$.
:::

::: exercise exr:aclo-cantor-1874 {level=4 source=cantor1874}
Cantor diede al polinomio irriducibile $a_nx^n + \dots + a_0$ a coefficienti interi, con $\gcd(a_0, \dots, a_n) = 1$ e $a_n > 0$, l'altezza $N = n - 1 + |a_0| + \dots + |a_n|$. Questa differisce dall'altezza dell'@alg:aclo-enumerate, che è il massimo dei $|a_i|$. Dimostra che solo un numero finito di polinomi ha un'altezza data, così che i numeri algebrici reali possono essere elencati per altezza. Elenca i numeri algebrici reali di altezza 1, 2 e 3, e conta quelli di altezza 4.
:::
