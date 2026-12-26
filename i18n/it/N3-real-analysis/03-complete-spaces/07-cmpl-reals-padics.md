---
title: I numeri reali e i numeri p-adici
source: content/N3-real-analysis/03-complete-spaces/07-cmpl-reals-padics.md
source_hash: "ba00e565"
translator: agent
reviewed_by: ""
---

I numeri razionali hanno due tipi di metrica: la distanza abituale $|x - y|$ e, per ogni primo $p$, la distanza $p$-adica $|x - y|_p$ del Capitolo 1. Ognuna di esse dà un completamento di $\mathbb{Q}$. La distanza abituale dà $\mathbb{R}$, e la distanza $p$-adica dà un campo di un nuovo tipo.

## I numeri reali come completamento

Poiché $\mathbb{Q}$ è denso nello spazio completo $\mathbb{R}$ (@thm:reals-rationals-dense), la retta $\mathbb{R}$ è un completamento di $\mathbb{Q}$. Per il @thm:cmpl-completion-exists è l'unico a meno di un'isometria che fissa i numeri razionali. Questo usa i numeri reali, che N1 prende da un assioma e costruisce con i tagli di Dedekind (@def:reals-dedekind-cut).

La costruzione del completamento offre un secondo modo di costruire $\mathbb{R}$ da $\mathbb{Q}$, e Cantor e Méray lo usarono. C'è una difficoltà. Una metrica prende valori reali, quindi non possiamo usare la metrica $\widehat{d}$ dell'@eq:cmpl-completion-metric prima di avere i numeri reali. La costruzione evita la difficoltà lavorando solo con numeri razionali. Una successione di razionali è una successione di Cauchy quando per ogni razionale $\varepsilon > 0$ esiste un $N$ tale che $|x_m - x_n| < \varepsilon$ per $m, n \ge N$. Due successioni di questo tipo sono equivalenti quando $|x_n - y_n|$ tende a $0$ nello stesso senso. Un numero reale è una classe di successioni di Cauchy di razionali equivalenti. La somma e il prodotto di due classi sono le classi delle somme $x_n + y_n$ e dei prodotti $x_n y_n$. Una classe è positiva quando le sue successioni soddisfano $x_n > c$ per un razionale $c > 0$ e ogni $n$ abbastanza grandi.

Si verifica che queste operazioni sono ben definite, che fanno delle classi un campo ordinato e che ogni successione di Cauchy di classi converge. Un campo ordinato completo è unico a meno di un isomorfismo (@prop:reals-unique-field), quindi le classi e i tagli di Dedekind danno gli stessi numeri reali. I tagli rendono facile trovare l'estremo superiore, e le successioni di Cauchy rendono facile l'aritmetica. Le successioni mostrano anche che lo stesso metodo costruisce altri campi da $\mathbb{Q}$, con un'altra distanza al posto di quella abituale.

## I numeri p-adici

Fissiamo un primo $p$. Per il Capitolo 1, la distanza $p$-adica $|x - y|_p$ è una metrica su $\mathbb{Q}$, e anzi un'ultrametrica.

::: definition def:cmpl-p-adic-numbers (Numeri p-adici)
Il completamento di $\mathbb{Q}$ rispetto alla distanza $p$-adica è lo spazio $\mathbb{Q}_p$ dei **numeri p-adici**. La palla unitaria chiusa $\mathbb{Z}_p = \{ \xi \in \mathbb{Q}_p : |\xi|_p \le 1 \}$ è l'insieme dei **numeri interi p-adici**. Qui $|\xi|_p$ è la distanza da $\xi$ a $0$ in $\mathbb{Q}_p$.
:::

::: lean def:cmpl-p-adic-numbers
:::

La somma e il prodotto dei numeri razionali si estendono a $\mathbb{Q}_p$ come per i numeri reali. La somma delle classi di $(x_n)$ e $(y_n)$ è la classe di $(x_n + y_n)$, e il prodotto è la classe di $(x_n y_n)$. Con queste operazioni $\mathbb{Q}_p$ è un campo, e valgono le regole $|\xi \eta|_p = |\xi|_p |\eta|_p$ e $|\xi + \eta|_p \le \max(|\xi|_p, |\eta|_p)$ (@exr:cmpl-qp-field). In particolare $\mathbb{Q}_p$ è uno spazio ultrametrico. Il campo $\mathbb{Q}_p$ differisce da $\mathbb{R}$ in molti modi. L'ultima parte di questa sezione ne mostra uno: in $\mathbb{Q}_5$ il numero $-1$ ha una radice quadrata, quindi $\mathbb{Q}_5$ non è un campo ordinato.

Un intero $p$-adico ha cifre in base $p$, come un numero reale ha cifre decimali, con una differenza: le cifre procedono verso sinistra. Per cifre $c_k \in \{0, 1, \dots, p - 1\}$, le somme parziali $s_n = c_0 + c_1 p + \dots + c_{n-1} p^{n-1}$ sono interi con $|s_{n+1} - s_n|_p = |c_n p^n|_p \le p^{-n}$. Per la @prop:cmpl-geometric-steps formano una successione di Cauchy, quindi la serie
$$ c_0 + c_1 p + c_2 p^2 + \cdots $$
converge in $\mathbb{Q}_p$, e il suo limite appartiene a $\mathbb{Z}_p$. Per esempio, le cifre $p - 1, p - 1, \dots$ danno $s_n = p^n - 1$, e il limite è $-1$, come nell'@ex:ms-2-adic-series per $p = 2$. Ogni elemento di $\mathbb{Z}_p$ è la somma di una serie di questo tipo, con cifre determinate in modo unico (@exr:cmpl-completion-examples per $p = 2$). Due interi $p$-adici sono vicini quando concordano in molte cifre da destra: $|\xi - \eta|_p \le p^{-k}$ esattamente quando le loro prime $k$ cifre coincidono.

## Una radice quadrata di $-1$ nei numeri 5-adici

Nessun numero reale ha quadrato $-1$. In $\mathbb{Q}_5$ ce n'è uno, e lo troviamo cifra per cifra. La prima cifra deve risolvere $x^2 + 1 \equiv 0 \pmod 5$, e $x = 2$ lo fa, poiché $2^2 + 1 = 5$. Il passo successivo trova una soluzione modulo $25$ che coincide con $2$ modulo $5$, e così via. Questo metodo per sollevare una soluzione da $p^k$ a $p^{k+1}$ è il lemma di Hensel.

::: proposition prop:cmpl-hensel-five (Una radice quadrata di $-1$ in $\mathbb{Q}_5$)
Esistono interi $x_1 = 2$, $x_2 = 7$, $x_3 = 57$, $x_4 = 182$, $\dots$ tali che
$$ x_k^2 + 1 \equiv 0 \pmod{5^k} \quad \text{e} \quad x_{k+1} \equiv x_k \pmod{5^k} $$
per ogni $k$. Formano una successione di Cauchy rispetto alla distanza 5-adica, e il suo limite $\xi \in \mathbb{Z}_5$ soddisfa $\xi^2 = -1$.
:::

::: proof
Costruiamo gli $x_k$ per induzione. Poniamo $x_k^2 + 1 = 5^k c$ con $c$ intero, e sia $x_k \equiv 2 \pmod 5$. Cerchiamo $x_{k+1} = x_k + t\, 5^k$ con $t \in \{0, 1, 2, 3, 4\}$. Allora
$$ x_{k+1}^2 + 1 = 5^k (c + 2 x_k t) + t^2 5^{2k} . $$
L'ultimo termine è divisibile per $5^{k+1}$, quindi serve che $c + 2 x_k t \equiv 0 \pmod 5$. Poiché $2 x_k \equiv 4 \equiv -1 \pmod 5$, la condizione diventa $c - t \equiv 0$, e $t$ è il resto di $c$ modulo $5$. Così si ottiene $x_{k+1}$, e $x_{k+1} \equiv x_k \equiv 2 \pmod 5$. Per $x_1 = 2$ si ha $c = 1$, quindi $t = 1$ e $x_2 = 7$. Poi $50 = 25 \cdot 2$ dà $t = 2$ e $x_3 = 57$, e $3250 = 125 \cdot 26$ dà $t = 1$ e $x_4 = 182$.

Per costruzione $|x_{k+1} - x_k|_5 \le 5^{-k}$, quindi $(x_k)$ è una successione di Cauchy per la @prop:cmpl-geometric-steps, con un limite $\xi$ in $\mathbb{Q}_5$. Ciascuno $x_k$ è un intero, quindi $|x_k|_5 \le 1$ e $|\xi|_5 \le 1$. Il prodotto in $\mathbb{Q}_5$ è la classe dei prodotti, quindi $\xi^2 + 1$ è il limite di $x_k^2 + 1$. Poiché $|x_k^2 + 1|_5 \le 5^{-k} \to 0$, questo limite è $0$, e $\xi^2 = -1$.
:::

::: lean prop:cmpl-hensel-five
:::

Le cifre di $\xi$ in base 5 sono i numeri $t$ della dimostrazione, come nella @fig:cmpl-five-adic-digits:
$$ \xi = 2 + 1 \cdot 5 + 2 \cdot 5^2 + 1 \cdot 5^3 + 3 \cdot 5^4 + 4 \cdot 5^5 + 2 \cdot 5^6 + 3 \cdot 5^7 + \cdots . $$
L'altra radice quadrata è $-\xi$, con prima cifra $3$. In $\mathbb{Q}_3$ non esiste una radice quadrata di $-1$, poiché già $x^2 + 1 \equiv 0 \pmod 3$ non ha soluzione (@exr:cmpl-squares-qp). Quindi i campi $\mathbb{Q}_3$, $\mathbb{Q}_5$ e $\mathbb{R}$ sono tutti completamenti diversi dello stesso campo $\mathbb{Q}$.

::: figure fig:cmpl-five-adic-digits {fig=n3-cmpl-five-adic-digits width=0.75}
La radice quadrata 5-adica di $-1$ che inizia con la cifra $2$. La riga $k$ mostra $x_k$, la radice di $x^2 + 1$ modulo $5^k$, in base 5 con la cifra meno significativa a destra. Ogni riga conserva le cifre della riga superiore e aggiunge a sinistra una nuova cifra, colorata.
:::

## Calcolo delle cifre

La dimostrazione è un algoritmo. Per un primo dispari $p$ e un intero $a$, solleva una radice di $x^2 \equiv a$ modulo $p$ a radici modulo ogni potenza di $p$, purché $p$ non divida la prima radice.

::: algorithm alg:cmpl-hensel (Sollevamento di Hensel di una radice quadrata)
1. dato un primo dispari $p$, un intero $a$, un intero $x$ con $x^2 \equiv a \pmod p$ e $p \nmid x$, e un numero $k \ge 1$
2. per $j = 1, 2, \dots, k - 1$
3. | poni $c = (x^2 - a)/p^j$, un intero
4. | poni $t = -c\,(2x)^{-1}$ modulo $p$, con l'inverso di $2x$ modulo $p$
5. | poni $x = x + t\, p^j$
6. restituisci $x$, una radice di $x^2 \equiv a \pmod{p^k}$
:::

Il passo 4 richiede che $2x$ abbia un inverso modulo $p$, e questo vale poiché $p$ è dispari e non divide $x$. Ogni passo costa poche operazioni su numeri di circa $k$ cifre in base $p$. Il pacchetto Go usa gli interi di qualsiasi dimensione di `math/big`, così le radici sono esatte. Il corpo del ciclo è:

```go file=examples/N3/padic/hensel.go region=lift
// x^2 - a = p^j c; find t with x + t p^j a root modulo p^(j+1).
c.Mul(x, x).Sub(c, a).Quo(c, pj)
inv.ModInverse(t.Lsh(x, 1), P) // the inverse of 2x modulo p
t.Mul(c, inv).Neg(t).Mod(t, P) // t = -c / (2x) modulo p
x.Add(x, t.Mul(t, pj))
pj.Mul(pj, P)
```

I test calcolano le prime venti cifre di entrambe le radici quadrate 5-adiche di $-1$. La radice che inizia con $2$ ha le cifre $2, 1, 2, 1, 3, 4, 2, 3, 0, 3, 2, 2, 0, 4, 1, 3, 2, 4, 0, 4$, a partire dalla meno significativa. I test verificano anche che $x_k$ e il numero con le prime $k$ cifre della radice che inizia con $3$ sommino a $5^k$. Sollevano inoltre radici quadrate di $2$ modulo potenze di $7$ e di $-1$ modulo potenze di $13$.

::: check chk:cmpl-reals-padics
1. Calcola la distanza 5-adica tra $x_3 = 57$ e $x_4 = 182$, e tra $57$ e la radice $\xi$.
2. Quale numero razionale ha le cifre 3-adiche $2, 2, 2, \dots$? Quale ha le cifre $1, 0, 1, 0, \dots$?
3. Inizia il sollevamento con $x_1 = 3$ per $p = 5$ e $a = -1$, e calcola $x_2$ e $x_3$.
:::
