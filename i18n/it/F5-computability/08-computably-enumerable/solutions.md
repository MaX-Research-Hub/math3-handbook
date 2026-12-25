---
title: Soluzioni
source: content/F5-computability/08-computably-enumerable/solutions.md
source_hash: "8900c964"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cenum-sets
1. Sì. È decidibile: decodifica $e$ e cerca un elemento $0$.
2. $f(z) = \pi_1(z)$ se $P_{\pi_1(z)}$ si ferma su $\pi_1(z)$ entro $\pi_2(z)$ passi, e $f(z) = 0$ altrimenti. Il programma vuoto $P_0$ si ferma subito, quindi $0 \in K$.
3. $f$ deve essere totale, quindi anche per un $z$ che non è una coppia con un testimone deve comunque avere un valore in $A$.
:::

::: answer chk:cenum-complement
1. Sì. È decidibile, e gli insiemi decidibili sono r.e.
2. Se l'esecuzione su $x$ che si ferma richiede $t$ passi, l'algoritmo restituisce il risultato nella fase $s = t$, cioè dopo $t + 1$ fasi.
3. No. È $\overline{K}$ (@prop:cenum-k-ce).
:::

::: answer chk:cenum-theories
1. No per il linguaggio del @thm:rice-church. Gli enunciati formano un insieme decidibile, quindi il @thm:cenum-complement renderebbe la validità decidibile.
2. L'elenco aggiunge solo parole. Le regole 3 e 4 accorciano le parole, quindi una derivazione più lunga potrebbe comunque raggiungere $\mathrm{MU}$, e nessun passo finito lo esclude.
3. Per $\sigma$ e per $\neg \sigma$.
:::

::: answer chk:cenum-rice-shapiro
1. Le funzioni finite il cui dominio contiene $5$, come $\{ (5, 0) \}$.
2. La costante $0$ è totale, e nessuna funzione finita contenuta in essa è la costante $0$.
3. No. Il suo complementare $\{ e : W_e \text{ è infinito} \}$ contiene l'identità, le cui parti finite hanno domini finiti.
:::

::: answer chk:cenum-recursion
1. Ogni $e$, poiché $\varphi_{\operatorname{pad}(e)} = \varphi_e$.
2. Restituisce il proprio numero $e$ per ogni ingresso.
3. Il teorema confronta funzioni, non numeri; $f(e) = e + 1$ non ha un numero fisso.
:::

::: answer chk:cenum-quines
1. L'istruzione contiene il testo, quindi il testo sarebbe più lungo di sé stesso.
2. Ignora il proprio ingresso e restituisce $z$.
3. Il modello $s$ svolge il ruolo di $P_v$, e `Sprintf(s, s)`, che fornisce a $s$ la propria citazione, quello di $d$.
:::

::: answer chk:cenum-inseparable
1. Sì a entrambi: $\varphi_e(e)$ ha un solo valore, e l'insieme è r.e. come $A$.
2. I numeri pari.
3. Con $g$ della @sec:rice-programs, $\varphi_{g(e)}$ è la costante $0$ se $e \in K$ e vuota altrimenti. Quindi $g(e) \in A \cup B \iff e \in K$.
:::

## Esercizi

::: solution exr:cenum-evens
1. Il dominio di HaltsIfEven. 2 e 3. L'immagine di $x \mapsto 2x$, che è totale. 4. $\{ x : \exists y \, x = 2y \}$.
:::

::: solution exr:cenum-squares
$x \mapsto x^2$ è totale e calcolabile, quindi si applica la forma 3. Se $f$ è strettamente crescente, allora $f(n) \ge n$ per induzione. Quindi $x$ appartiene all'immagine esattamente quando $x$ è uno tra $f(0), \dots, f(x)$, cosa che un programma calcola. Una lista di $K$ in ordine crescente sarebbe una tale $f$, poiché $K$ è infinito, e allora $K$ sarebbe decidibile.
:::

::: solution exr:cenum-injective
Sia $A$ l'immagine di una funzione calcolabile totale $f$. Sia $h(n) = f(m)$ per il minimo $m$ tale che $f(m)$ non sia tra $h(0), \dots, h(n - 1)$. Un tale $m$ esiste poiché $A$ è infinito, quindi $h$ è totale, iniettiva e suriettiva su $A$. Gli insiemi finiti r.e. non sono di questa forma, poiché una funzione iniettiva su $\mathbb{N}$ ha immagine infinita.
:::

::: solution exr:cenum-dlo
$\mathrm{DLO}$ ha sei assiomi nel linguaggio finito $\{ < \}$ ed è completa per la @prop:dfn-dlo-complete. Si applica la @prop:cenum-complete-decidable.
:::

::: solution exr:cenum-uniform
Sia $P_c$ il programma che su $(a, b, x)$ esegue $P_a$ e $P_b$ su $x$ a turno, un passo ciascuno, e si ferma quando uno di essi si ferma. Sia $u(a, b) = s^2_1(c, a, b)$. Per $i$, usa il programma che esegue $P_a$ su $x$ e poi $P_b$ su $x$.
:::

::: solution exr:cenum-decidable-subset
Sia $A$ l'immagine di una funzione calcolabile totale $f$. Sia $g(0) = f(0)$ e $g(n + 1) = f(m)$ per il minimo $m$ con $f(m) > g(n)$. Poiché $A$ è infinito, $m$ esiste, e $g$ è totale, calcolabile e strettamente crescente. La sua immagine è un sottoinsieme infinito di $A$, decidibile per l'@exr:cenum-squares.
:::

::: solution exr:cenum-tot-diagonal
$\mathrm{Tot} \ne \emptyset$, quindi se è r.e. è l'immagine di una funzione calcolabile totale $h$. Ogni $\varphi_{h(x)}$ è totale, quindi $g(x) = \Phi(h(x), x) + 1$ è totale e calcolabile. Un indice di $g$ appartiene a $\mathrm{Tot}$, quindi è uguale a $h(x_0)$ per un certo $x_0$. Allora $g(x_0) = \varphi_{h(x_0)}(x_0) + 1 = g(x_0) + 1$.
:::

::: solution exr:cenum-graph
Se $f = \varphi_e$, il suo grafico è $\{ (x, y) : \exists s \, [T(e, x, s) \wedge U(s) = y] \}$ per l'@exr:murec-graph, che è la forma 4. Viceversa, sia il grafo $\{ (x, y) : \exists s \, Q(x, y, s) \}$ con $Q$ decidibile. Su $x$, cerca $z = 0, 1, \dots$ finché $Q(x, \pi_1(z), \pi_2(z))$ e restituisci $\pi_1(z)$. La ricerca termina esattamente quando $f(x)$ è definita, e allora dà $f(x)$, poiché il grafo ha un solo $y$ per ogni $x$.
:::

::: solution exr:cenum-cofinite
L'identità appartiene alla classe, e nessuna funzione finita vi appartiene, poiché un dominio finito ha un complementare infinito. Per il @thm:cenum-rice-shapiro l'insieme degli indici non è r.e. La classe del suo complementare contiene la funzione vuota ma non l'identità, quindi nemmeno essa è r.e.
:::

::: solution exr:cenum-self-domain
Sia $P_b$ il programma che su $(z, x)$ si ferma se $x = z$ e va in ciclo altrimenti, e $f(z) = s^1_1(b, z)$. Allora $W_{f(z)} = \{ z \}$, e un punto fisso $e$ di $f$ soddisfa $W_e = \{ e \}$. Un punto fisso di $f(x) = x + 1$ dà il secondo $e$.
:::

::: solution exr:cenum-finite-codes
Sia $P_b$ il programma che su $(u, x)$ decodifica $u$, restituisce $\theta_u(x)$ se $x$ è nel suo dominio, e va in ciclo altrimenti, e sia $t(u) = s^1_1(b, u)$. L'insieme richiesto è $\{ u : u \text{ codifica una funzione finita} \} \cap t^{-1}(A)$, con $A$ l'insieme degli indici di $\mathcal{C}$. Il primo insieme è decidibile, e il secondo è r.e. per la @prop:cenum-union.
:::

::: solution exr:cenum-converse
Se $\psi(x)$ è definita per un certo $x \in \overline{K}$, la restrizione di $\psi$ a $\{ x \}$ è una parte finita in $\mathcal{C}$. Viceversa, una funzione che estende un elemento di $\mathcal{C}$ appartiene a $\mathcal{C}$. Ora sia $t(x)$ un indice della funzione definita solo in $x$, per il teorema s-m-n. Allora $x \in \overline{K} \iff t(x) \in \{ e : \varphi_e \in \mathcal{C} \}$, quindi questo insieme non è r.e.
:::

::: solution exr:cenum-index-inseparable
Supponiamo che $C$ sia decidibile e separi i due insiemi, e siano $z_0$ e $z_1$ indici delle costanti $0$ e $1$. Sia $f(x) = z_1$ per $x \in C$ e $f(x) = z_0$ altrimenti, con un punto fisso $e$. Se $e \in C$, allora $\varphi_e(0) = 1$, quindi $e$ appartiene al secondo insieme, che evita $C$. Se $e \notin C$, allora $\varphi_e(0) = 0$, quindi $e$ appartiene al primo insieme, che è contenuto in $C$.
:::

::: solution exr:cenum-simple
$S$ è r.e., poiché il programma lo elenca. Ogni $e$ aggiunge al massimo un numero, maggiore di $2e$. Quindi al massimo $n$ elementi di $S$ sono minori di $2n + 1$, e $\overline{S}$ contiene almeno $n + 1$ di questi numeri. Se $W_e$ è infinito, contiene un elemento maggiore di $2e$, quindi $S$ interseca $W_e$ e $W_e \not\subseteq \overline{S}$. Se $S$ fosse decidibile, $\overline{S}$ sarebbe un insieme r.e. infinito contenuto in $\overline{S}$.
:::

::: solution exr:cenum-kleene1938
Data $\psi$, sia $P_b$ il programma che su $(z, x)$ calcola $\psi(z, x)$ e $f(z) = s^1_1(b, z)$. Un punto fisso $e$ di $f$ soddisfa $\varphi_e(x) \simeq \varphi_{f(e)}(x) \simeq \psi(e, x)$. Viceversa, data $f$, si applica la forma di Kleene a $\psi(z, x) \simeq \Phi(f(z), x)$.
:::

::: solution exr:cenum-thompson1984
Sia $\psi(z, x)$ uguale a $L'$ se $x = L$, $z$ se $x = s$, e $h(x)$ altrimenti. È calcolabile, quindi l'@exr:cenum-kleene1938 fornisce $e$ con $\varphi_e(x) = \psi(e, x)$. Compilato da $e$, il sorgente pulito $s$ diventa $e$ stesso, che a sua volta trasforma $L$ in $L'$. Nel sorgente non serve più nessuna porta sul retro.
:::

::: solution exr:cenum-compute
1. $56$ membri. I numeri mancanti sono $22$, $30$, $39$, $49$ e $60$, i cui programmi iniziano con il ciclo $\mathrm{dec}(0, 1)$.
2. Restituisce $6765$, come verifica il test `TestComputeExercise`. Con $1000$ unità di carburante fallisce, poiché il punto fisso ricalcola più volte i valori più piccoli.
3. Una risposta che mantiene il modello al primo livello, in modo che nessuna riga abbia una tabulazione:

```text
package main

import "fmt"

var s = "package main\n\nimport \"fmt\"\n\nvar s = %q\n\nfunc main() { fmt.Printf(s, s) }\n"

func main() { fmt.Printf(s, s) }
```

L'uscita di `go run main.go` è il file, byte per byte, e `gofmt` lo lascia così com'è. Un test può eseguire il programma e confrontarne l'uscita con `os.ReadFile("main.go")`.
:::

::: solution exr:cenum-lean
```lean
theorem ce_and_co_ce {p : ℕ → Prop} [DecidablePred p] (h1 : REPred p)
    (h2 : REPred fun n => ¬p n) : ComputablePred p :=
  ComputablePred.computable_iff_re_compl_re.2 ⟨h1, h2⟩
```

Questa è una direzione del @thm:cenum-complement.
:::
