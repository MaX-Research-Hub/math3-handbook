---
title: Soluzioni
source: content/F1-proofs/02-quantifiers/solutions.md
source_hash: "d77828d2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:quant-predicates
1. Su $\mathbb{N}$: 0, 1, 2, 3. Su $\mathbb{Z}$: $-3, -2, -1, 0, 1, 2, 3$.
2. $P(x) \wedge Q(x)$: 6, 8, 10. L'implicazione $P(x) \Rightarrow Q(x)$ è falsa solo quando $x$ è pari e $x \le 4$, cioè per 2 e 4. Quindi il suo insieme di verità è 1, 3, 5, 6, 7, 8, 9, 10.
3. Sì. Dà un enunciato per ogni coppia di numeri reali, e ogni tale enunciato è vero. Quindi l'insieme di verità è formato da tutte le coppie.
:::

::: answer chk:quant-for-all-exists
1. (a) Vero: $n + 1 > n$ per ogni $n$. (b) Falso: $1^2 = 1$ e $2^2 = 4$, e i quadrati degli altri interi sono 0 o almeno 4. (c) Falso: per $x = \tfrac12$ si ottiene $x^3 = \tfrac18 < \tfrac12$. (d) Vero, con testimone $x = \tfrac23$.
2. $P(1) \vee P(2) \vee P(3) \vee P(4)$, dove $P(x)$ è «$x^2 = x + 2$». Gli enunciati sono $1 = 3$, $4 = 4$, $9 = 5$ e $16 = 6$. Il secondo è vero, quindi l'«o» è vero, con il testimone 2.
3. $\forall n \in \mathbb{Z}, \; n \text{ dispari} \Rightarrow n^2 \text{ dispari}$.
4. La lettera $y$ è legata, mentre $x$ non lo è. La frase dice $x + y > y$ per ogni numero reale $y$, cioè $x > 0$. Quindi è vera esattamente per i numeri reali $x > 0$.
:::

::: answer chk:quant-negation
1. (a) $\exists x \in \mathbb{R}, \; x^2 \le 0$. (b) $\forall n \in \mathbb{N}, \; n^2 \ne 2n$. (c) $\exists x > 0, \; \forall y > 0, \; y \ge x$.
2. (a) La negazione è vera, con testimone $x = 0$. (b) L'enunciato è vero, con testimone $n = 2$ (oppure $n = 0$). (c) L'enunciato è vero: per $x > 0$ il Sostenitore risponde $y = \tfrac{x}{2}$.
3. «Qualche studente della classe non ha letto nessun libro di Tolstoj.»
:::

::: answer chk:quant-nested
1. (a) Vero, con testimone $x = 0$. (b) Falso: per $y = 0$ non esiste alcun numero naturale $x < 0$. (c) Vero: il Sostenitore risponde $y = x^2$. (d) Falso: un unico $y$ non può essere uguale sia a $0^2$ sia a $1^2$.
2. Serve $\tfrac1n < 0.003$, cioè $n > 333.3\ldots$ Quindi vince $N = 334$.
3. $\exists x \in \mathbb{R}, \; \forall y \in \mathbb{R}, \; y^2 \ne x$. La negazione è vera: $x = -1$ è un testimone, perché nessun quadrato di un numero reale è negativo.
:::

::: answer chk:quant-unique
1. Esistenza: $5 \cdot 3 - 2 = 13$. Unicità: se $5b - 2 = 13$ e $5c - 2 = 13$, allora $5b = 5c$, quindi $b = c$.
2. Il primo è vero: 0 è l'unico intero con $x^2 < 1$. Il secondo è falso: $-1$, 0 e 1 hanno tutti $x^2 < 2$.
3. O nessun numero naturale $n$ rende vero $P(n)$, oppure ci sono due numeri naturali diversi che hanno entrambi la proprietà $P$.
:::

::: answer chk:quant-lean
1. $\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; y > x$. È vero: il Sostenitore risponde $y = x + 1$.
2. Il testimone è 4.
3. `∀ n, ∃ m, n < m`.
:::

## Esercizi

::: solution exr:quant-truth-values
1. Vero: un quadrato non è mai negativo.
2. Falso: $n + 5 \ge 5 > 2$ per ogni numero naturale $n$.
3. Vero, con testimone $x = -3$.
4. Vero: $x^2 \ge 0$, quindi $x^2 + 1 \ge 1 > 0$.
5. Vero: $n^2 + n = n(n + 1)$, e uno tra due numeri consecutivi è pari.
6. Vero, con testimone $x = \tfrac32$.
7. Falso, con il controesempio $x = -1$: $|-1| = 1 \ne -1$.
:::

::: solution exr:quant-truth-sets
1. 1, 2, 3, 4, 6, 12.
2. 8, 9, 10, 11, 12, poiché $7^2 = 49$ e $8^2 = 64$.
3. 2, 4, 6, 12.
4. 1, 3, 5, 7, 9, 10, 11, 12.
5. 3, 4, poiché $x^2 - 7x + 12 = (x - 3)(x - 4)$.
6. L'implicazione è falsa solo per i numeri pari $x \le 6$, cioè 2, 4 e 6. Quindi l'insieme di verità è 1, 3, 5, 7, 8, 9, 10, 11, 12.
:::

::: solution exr:quant-symbols
1. $\forall n \in \mathbb{Z}, \; n \text{ pari} \vee n \text{ dispari}$.
2. $\exists x \in \mathbb{R}, \; x^2 = x$.
3. $\neg \exists n \in \mathbb{N}, \; n < 0$, oppure con lo stesso significato $\forall n \in \mathbb{N}, \; n \ge 0$.
4. $\forall x \in \mathbb{R}, \; x > 0 \Rightarrow \exists y \in \mathbb{R}, \; y^2 = x$.
5. $\exists m \in \mathbb{N}, \; \forall n \in \mathbb{N}, \; m \le n$.
6. $\neg \forall p \in \mathbb{N}, \; p \text{ primo} \Rightarrow p \text{ dispari}$.
:::

::: solution exr:quant-negate-words
1. Qualche studente nella stanza non ha un telefono.
2. Ogni treno parte alle 7 o più tardi.
3. Esiste un intero $n$ con $n^2 < n$. (Questa negazione è falsa: l'enunciato è vero.)
4. Per ogni numero reale $x$, $x^2 \ne -1$.
5. Qualche numero pari maggiore di 2 non è somma di due primi.
6. C'è un giorno in cui non piove da nessuna parte nel paese.
:::

::: solution exr:quant-lean-read
1. I quattro enunciati sono $\exists n \in \mathbb{N}, \; n + n = 10$; $\forall n \in \mathbb{N}, \; 0 + n = n$; l'enunciato $7 \cdot 0 = 0$ in $\mathbb{Z}$, sotto l'ipotesi $\forall x \in \mathbb{Z}, \; x \cdot 0 = 0$; e $\exists n \in \mathbb{N}, \; n \cdot n = 10$.
2. Il testimone della prima riga è 5. Nella terza riga, `h` viene applicata all'intero 7. Il testimone dell'ultima riga è 3.
3. Lean rifiuta l'ultima riga, perché $3 \cdot 3 = 9 \ne 10$. Nessuna altro testimone funziona: $3^2 = 9 < 10 < 16 = 4^2$, quindi nessun numero naturale ha quadrato 10, e l'enunciato è falso.
:::

::: solution exr:quant-nested-truth
1. Vero. Il Sostenitore risponde $y = x + 1$.
2. Vero, con testimone $x = 0$: ogni numero naturale è almeno 0.
3. Falso. Per ogni $x$ lo Scettico risponde $y = x - 1$, e $x - 1 \ge x$ è falso.
4. Vero. Per $x < y$ il Sostenitore risponde $z = \frac{x + y}{2}$, che è razionale e si trova tra $x$ e $y$.
5. Vero. Se $x$ è pari, $x = 2y$ per un intero $y$. Se $x$ è dispari, $x - 1$ è pari, quindi $x = 2y + 1$ per un intero $y$.
6. Vero. Per $x \ne 0$ il Sostenitore risponde $y = \frac1x$, che è razionale.
7. Falso. Lo Scettico sceglie $x = 2$. Allora $xy = 2y$ è pari per ogni intero $y$, quindi $xy \ne 1$.
8. Vero, con testimone $x = 1$: $1 \cdot y = y$ per ogni $y$.
:::

::: solution exr:quant-negate-nested
1. $\exists x \in \mathbb{R}, \; \forall y \in \mathbb{R}, \; x + y \ne 1$. L'enunciato è vero: il Sostenitore risponde $y = 1 - x$.
2. $\forall M \in \mathbb{R}, \; \exists n \in \mathbb{N}, \; n > M$. La negazione è vera: per ogni $M$ esiste un numero naturale maggiore di $M$. Quindi i numeri naturali non hanno limite superiore.
3. $\exists \varepsilon > 0, \; \forall \delta > 0, \; \delta \ge \varepsilon$. L'enunciato è vero: il Sostenitore risponde $\delta = \frac{\varepsilon}{2}$.
4. $\exists x \in \mathbb{Z}, \; x \text{ pari} \wedge \forall y \in \mathbb{Z}, \; x \ne 4y$. La negazione è vera, con testimone $x = 2$: è pari e $4y = 2$ non ha soluzione intera.
:::

::: solution exr:quant-condition
1. $\forall x, \; x > 0 \Rightarrow x^2 > x$. Falso, con il controesempio $x = 1$: $1 > 0$, ma $1^2 = 1$ non è maggiore di 1.
2. $\exists x, \; x < 0 \wedge x^2 = 4$. Vero, con testimone $x = -2$.
3. Prendi $x = 0$. L'ipotesi $0 > 100$ è falsa, quindi l'implicazione è vera, e 0 è un testimone. L'enunciato usa il connettivo sbagliato per «qualche $x > 100$ ha $x^2 < 0$», che è $\exists x, \; x > 100 \wedge x^2 < 0$ ed è falso.
4. Per $x = 0$ la parte $x > 0$ è falsa, quindi la «e» è falsa, e 0 è un controesempio. L'enunciato dice che ogni intero è positivo. L'enunciato voluto è $\forall x, \; x > 0 \Rightarrow x^2 > 0$, che è vero.
:::

::: solution exr:quant-finite-domain
1. $\bigl(P(1,1) \vee P(1,2) \vee P(1,3)\bigr) \wedge \bigl(P(2,1) \vee P(2,2) \vee P(2,3)\bigr) \wedge \bigl(P(3,1) \vee P(3,2) \vee P(3,3)\bigr)$. La terza parte è falsa, poiché nessun $y$ del dominio è maggiore di 3. Quindi l'enunciato è falso.
2. $\bigl(P(1,1) \wedge P(2,1) \wedge P(3,1)\bigr) \vee \bigl(P(1,2) \wedge P(2,2) \wedge P(3,2)\bigr) \vee \bigl(P(1,3) \wedge P(2,3) \wedge P(3,3)\bigr)$. Ogni parte contiene un enunciato falso, $P(1,1)$, $P(2,2)$ e $P(3,3)$, quindi l'enunciato è falso.
3. Per «$x \le y$» entrambi gli enunciati sono veri. Nella domanda 2 l'ultima parte è vera, poiché $1 \le 3$, $2 \le 3$ e $3 \le 3$. Per la @prop:exists-forall-implies-forall-exists, l'enunciato della domanda 1 è allora vero anch'esso, e qui $y = 3$ serve per ogni $x$.
:::

::: solution exr:quant-unique-proofs
1. Vero. Esistenza: $3 \cdot 3 - 7 = 2$. Unicità: se $3b - 7 = 2$ e $3c - 7 = 2$, allora $3b = 3c$, quindi $b = c$.
2. Vero. Esistenza: $1 - 2 + 1 = 0$. Unicità: $x^2 - 2x + 1 = (x - 1)^2$, e un quadrato è 0 solo quando il numero è 0. Quindi ogni soluzione ha $x - 1 = 0$, cioè $x = 1$.
3. Falso: 0 e 1 sono due soluzioni diverse.
4. Vero. Esistenza: $0 + 0 = 0$. Unicità: $n + n = n$ dà $n = 0$ sottraendo $n$ da entrambi i lati. Quindi ogni soluzione è 0.
:::

::: solution exr:quant-limit-game
1. Serve $\frac{1}{n + 1} < 0.01$, cioè $n + 1 > 100$. Quindi vince $N = 100$.
2. Serve $\frac3n < 0.01$, cioè $n > 300$. Quindi vince $N = 301$.
3. Regola: scegli un numero naturale $N > \frac{3}{\varepsilon}$. Allora per ogni $n \ge N$ si ha $n > \frac3\varepsilon$, quindi $\frac3n < \varepsilon$, e $|a_n - 0| < \varepsilon$.
4. Lo Scettico sceglie $\varepsilon = 1$. Per ogni indice $N$, lo Scettico risponde $n = N$ (oppure $n = 1$ quando $N = 0$). Allora $|b_n| = 1 + \frac1n > 1$, quindi $|b_n| < 1$ non vale. Quindi l'enunciato «$b_n$ tende a 0» è falso.
:::

::: solution exr:quant-lean-push-neg
Dopo `push Not` il primo obiettivo è `∃ n, n * n = 16`. Una dimostrazione è la coppia `⟨4, rfl⟩`. Il secondo obiettivo è `∀ n, n + 1 ≠ 0`, e le righe `intro n` e `omega` lo dimostrano.

```lean
example : ¬ ∀ n : ℕ, n * n ≠ 16 := by
  push Not
  exact ⟨4, rfl⟩

example : ¬ ∃ n : ℕ, n + 1 = 0 := by
  push Not
  intro n
  omega
```
:::

::: hint exr:quant-distribute
Per i punti 1 e 2, mostra che ogni membro è falso esattamente quando l'altro è falso. Per il punto 3, prendi gli interi, $P(x)$ «$x$ è pari» e $Q(x)$ «$x$ è dispari». Per il punto 4, usa gli stessi predicati. In ogni coppia l'enunciato su $\forall P \vee \forall Q$, oppure su $\exists (P \wedge Q)$, implica l'altro.
:::

::: hint exr:quant-unique-forms
Dalla prima forma alla seconda: il testimone $x$ dà l'esistenza, e due oggetti $b$ e $c$ con la proprietà sono entrambi uguali a $x$. Dalla seconda alla prima: prendi il testimone $x$ della prima parte, e applica la seconda parte a $b = y$ e $c = x$.
:::

::: hint exr:quant-bounded
1. Per ogni $x$ il Sostenitore può scegliere $M = |f(x)|$, che dipende da $x$. In «$f$ è limitata», un unico $M$ deve servire per tutti gli $x$. Confronta il direttore e l'addetto alle pulizie.
2. $\forall M, \; \exists x, \; |f(x)| > M$: nessun numero limita tutti i valori.
3. Per un dato $M$, prova $x = |M| + 1$.
4. $1 + x^2 \ge 1$.
:::

::: hint exr:quant-unique-numbers
1. Esistenza: $e = 1$. Unicità: se $e$ ed $e'$ vanno entrambi bene, poni $x = 1$ nella proprietà di $e$ e confronta $e \cdot 1$ con la proprietà di $e'$. Oppure poni $x = e'$ in una e $x = e$ nell'altra.
2. Esistenza: $b = -a$. Unicità: se $a + b = 0$ e $a + b' = 0$, sottrai.
3. Esistenza: $x = \frac{c - b}{a}$. Unicità: come nell'@ex:quant-unique-linear.
4. $\forall a \in \mathbb{R}, \; \exists! \, b \in \mathbb{R}, \; a + b = 0$. Cambiando l'ordine, un singolo $b$ dovrebbe funzionare per ogni $a$.
:::

::: hint exr:quant-prenex
1. Se $S$ è vera, entrambi i membri dicono $\forall x \, P(x)$. Se $S$ è falsa, il membro di sinistra è falso. Il membro di destra è falso anch'esso, perché $D$ ha un oggetto $a$, e $P(a) \wedge S$ è falso. Il fatto che il dominio non sia vuoto è importante per $\forall$ con $\wedge$ e per $\exists$ con $\vee$.
2. Usa $A \Rightarrow S \equiv \neg A \vee S$ e la regola di scambio. Sul dominio vuoto, il membro di sinistra è $S$ e quello destro è falso.
3. $\exists x \, \exists y \, (P(x) \Rightarrow Q(y))$, con un dominio non vuoto.
4. Costruisci la formula passo per passo. A ogni passo, rinomina le lettere legate in modo che due quantificatori non abbiano la stessa lettera, ed estrai i quantificatori con le regole dei punti 1 e 2 e la regola di scambio.
:::
