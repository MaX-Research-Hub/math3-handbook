---
title: Il teorema di ricorsione
source: content/F5-computability/08-computably-enumerable/05-cenum-recursion.md
source_hash: "1c1c05a8"
translator: agent
reviewed_by: ""
---

Un compilatore, un ottimizzatore e un programma che inserisce un contatore in un programma sono funzioni calcolabili totali $f$ da programmi a programmi. Ognuna di esse può cambiare la funzione calcolata da un programma. Il **teorema di ricorsione di Kleene** afferma che ciascuna di esse lascia invariata la funzione di qualche programma [@kleene1938].

::: theorem thm:cenum-recursion (Teorema di ricorsione di Kleene)
Per ogni $f \colon \mathbb{N} \to \mathbb{N}$ calcolabile totale esiste un $e$ tale che $\varphi_{f(e)} = \varphi_e$.
:::

::: lean thm:cenum-recursion
:::

Un tale $e$ è un *punto fisso* di $f$. È un punto fisso di funzioni, non di numeri: $f(e) = e + 1$ non ha un punto fisso numerico, ma ciascuno dei suoi punti fissi $e$ ha $P_e$ e $P_{e + 1}$ con la stessa funzione.

::: proof
Sia $P_c$ il programma a due ingressi che, su $(x, y)$, esegue $P_x$ su $x$ e, se quest'ultimo termina con un'uscita $z$, esegue $P_z$ su $y$. Sia $d(x) = s^1_1(c, x)$, che è totale e calcolabile per il @thm:halt-smn. Allora
$$ \varphi_{d(x)} = \varphi_{\varphi_x(x)} \quad \text{ogni volta che } \varphi_x(x) \downarrow . $$ {#eq:cenum-d}
La composizione $f \circ d$ è totale e calcolabile. Sia $v$ un indice di essa. Allora $\varphi_v(v) = f(d(v))$ è definito, e l'@eq:cenum-d dà $\varphi_{d(v)} = \varphi_{f(d(v))}$. Quindi $e = d(v)$ è un punto fisso.
:::

La @fig:cenum-recursion rappresenta i tre programmi. Il programma $P_{d(x)}$ usa $x$ due volte, come codice e come dato, come il termine $x \, x$ dentro il combinatore $\mathsf{Y}$ del Capitolo 5 (@thm:lcalc-fixed-point). La funzione $f$ gioca il ruolo di $F$, e $v$ quello di $\lambda x.\, F (x x)$. Allora $e = d(v)$ è l'analogo di $\mathsf{Y} F$.

::: figure fig:cenum-recursion {fig=f5-cenum-recursion width=1.0}
I tre programmi della dimostrazione. $P_{d(x)}$ su $y$ esegue $P_x$ su $x$ e poi il programma $P_z$ che ne risulta. $P_v$ su $x$ restituisce $f(d(x))$. Il punto fisso $e = d(v)$ su $y$ esegue $P_v$ su $v$, che restituisce $f(e)$, e poi esegue $P_{f(e)}$ su $y$.
:::

Il punto fisso non è unico. Ciascun $\operatorname{pad}^k(v)$ è anche un indice di $f \circ d$ (@prop:halt-padding), quindi ciascun $d(\operatorname{pad}^k(v))$ è un punto fisso. La funzione $d$ è iniettiva (@exr:halt-smn-length), e $v < \operatorname{pad}(v) < \cdots$, dunque $f$ ha infiniti punti fissi.

La dimostrazione è un algoritmo che calcola un punto fisso a partire da un indice di $f$.

::: algorithm alg:cenum-fixed-point (Punto fisso di una trasformazione)
1. ingressi: un indice $a$ di una funzione $f$ calcolabile totale
2. sia $c$ il programma che su $(x, y)$ esegue $P_x$ su $x$ e, su un'uscita $z$, esegue $P_z$ su $y$
3. sia $v$ un indice di $x \mapsto f(s^1_1(c, x))$, calcolato da $a$ tramite il @thm:halt-smn
4. restituisci $e = s^1_1(c, v)$
:::

La funzione Go `FixedPoint` realizza l'@alg:cenum-fixed-point in un modello in cui i programmi sono valori Go e il teorema s-m-n costruisce una chiusura.

```go file=examples/F5/ce/fixed.go region=fixed
v := &Prog{Name: "v", Run: func(x Val, fuel *int) (Val, bool) {
    xp, isProg := x.(*Prog)
    if !isProg {
        return nil, false
    }
    return f(Diag(xp)), true
}}
return Diag(v)
```

Qui `Diag` costruisce $d(x)$. Sia $f$ la trasformazione che manda un programma $p$ nel programma che manda $0$ in $1$ e $n > 0$ in $n \cdot p(n - 1)$. Allora il punto fisso $e$ calcola il fattoriale, e i test verificano $e(5) = 120 = f(e)(5)$. Nessun programma nel modello chiama sé stesso per nome, eppure la ricorsione appare. Per la funzione $f$ che manda $p$ nel programma $x \mapsto p(x) + 1$, il punto fisso deve soddisfare $\varphi_e = \varphi_e + 1$, quindi non è definita in nessun punto, e la sua esecuzione consuma tutto il carburante che riceve.

Il teorema fornisce una seconda dimostrazione del teorema di Rice, come annunciato nel Capitolo 7.

::: proof (del @thm:rice-rice, con il teorema di ricorsione)
Sia $A$ un insieme di indici con $a \in A$ e $b \notin A$, e supponiamo che $A$ sia decidibile. Sia $f(x) = b$ per $x \in A$ e $f(x) = a$ per $x \notin A$. Allora $f$ è totale e calcolabile, quindi ha un punto fisso $e$. Se $e \in A$, allora $\varphi_b = \varphi_e$ e $b \notin A$, il che è impossibile per un insieme di indici. Se $e \notin A$, allora $\varphi_a = \varphi_e$ e $a \in A$, di nuovo impossibile.
:::

Mathlib enuncia il teorema per i suoi codici come `Nat.Partrec.Code.fixed_point`: per ogni `f` calcolabile, qualche codice `c` soddisfa `(f c).eval = c.eval`.

Il punto fisso può anche essere scelto uniformemente in un parametro.

::: proposition prop:cenum-parameters (Teorema di ricorsione con parametri)
Per ogni $f \colon \mathbb{N}^2 \to \mathbb{N}$ calcolabile totale esiste una funzione calcolabile totale $n$ tale che $\varphi_{n(y)} = \varphi_{f(n(y), y)}$ per ogni $y$.
:::

::: proof
Sia $P_b$ il programma che su $(y, x)$ restituisce $f(d(x), y)$, e sia $v(y) = s^1_1(b, y)$. Allora $v(y)$ è un indice di $x \mapsto f(d(x), y)$. Sia $n(y) = d(v(y))$. Per l'@eq:cenum-d, $\varphi_{n(y)} = \varphi_{\varphi_{v(y)}(v(y))} = \varphi_{f(n(y), y)}$.
:::

::: lean prop:cenum-parameters
:::

L'articolo di Kleene ne ha un'altra forma: per ogni funzione calcolabile parziale $\psi(z, x)$ esiste un $e$ tale che $\varphi_e(x) \simeq \psi(e, x)$ (@exr:cenum-kleene1938). Mathlib lo ha come `Nat.Partrec.Code.fixed_point₂`. Il teorema permette a un programma di fare riferimento al proprio indice. Per definire un programma si può scrivere «su $x$, sia $e$ il mio numero, e poi ...», e il teorema fornisce l'$e$.

::: check chk:cenum-recursion
1. Trova, senza il teorema, un punto fisso di $f = \operatorname{pad}$.
2. Che cosa fa un punto fisso $e$ di $f$ se $\varphi_{f(x)}$ è la costante $x$ per ogni $x$?
3. Perché il teorema non fornisce un $e$ con $f(e) = e$?
:::
