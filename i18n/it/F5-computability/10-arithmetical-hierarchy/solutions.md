---
title: Soluzioni
source: content/F5-computability/10-arithmetical-hierarchy/solutions.md
source_hash: "6aabc7ef"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ahier-classes
1. $\Pi_2$, con blocchi $\forall \forall$ e $\exists \exists$.
2. Sì: $W_e \ne \emptyset \iff \exists x \, \exists s \, T(e, x, s)$, e la contrazione produce un solo $\exists$.
3. Il testimone $v$ dipende da $y$, e un solo numero deve contenere tutti i testimoni $v_0, \dots, v_{z - 1}$.
:::

::: answer chk:ahier-index-sets
1. $e \in E \iff \forall x \, \forall s \, \neg T(e, x, s)$, quindi $\Pi_1$.
2. $W_{g(x)} = \mathbb{N}$: ogni ricerca termina in $z = 0$.
3. Ciò richiederebbe che $\mathrm{Tot}$ sia $\Sigma_2$, e la @sec:ahier-post mostra che non lo è.
:::

::: answer chk:ahier-oracles
1. Chiede di $14$, $15$, $16$ e $17$, quattro domande, e restituisce $17$.
2. Con l'oracolo $\emptyset$ il programma è ordinario, e $K$ non è decidibile (@thm:halt-halting).
3. Sì, per la @prop:ahier-preorder. Non sempre $\le_m$: $K \le_m \overline{K}$ renderebbe $K$ co-r.e., quindi decidibile (@thm:cenum-complement).
:::

::: answer chk:ahier-jump
1. $\emptyset'$ è r.e. per il @thm:ahier-jump. $\emptyset''$ non è $\Pi_2$ (@thm:ahier-proper), quindi non è $\Sigma_1$.
2. $A \equiv_T \emptyset$, quindi $A' \equiv_T \emptyset' \equiv_T K$ per la @prop:ahier-jump-monotone.
3. Sì: $A \le_m B$ dà $A \le_T B$, e poi $A' \le_1 B'$.
:::

::: answer chk:ahier-post
1. $\mathrm{Tot}$ è $\Pi_2$, quindi $\Delta_3$, dunque $\mathrm{Tot} \le_T \emptyset''$. $\mathrm{Tot} \le_T \emptyset'$ lo renderebbe $\Delta_2$, quindi $\Sigma_2$, e non lo è.
2. Altrimenti $D$ potrebbe verificare un'esecuzione in cui $\sigma$ risponde «no» per un elemento di $C$.
3. Sono gli insiemi $\Delta_3$, tra cui $\mathrm{Fin}$ e $\mathrm{Tot}$.
:::

::: answer chk:ahier-limit
1. $1 - g(e, s)$, con $g$ la congettura per $K$. Cambia al massimo una volta.
2. $0$ per ogni $s$: $P_{22}$ non si ferma su nessun ingresso.
3. $g(x, s)$ esegue solo $s$ passi.
:::

::: answer chk:ahier-truth
1. È $\Sigma_1$, quindi r.e. Il suo complementare non lo è: $K \le_m \mathrm{Tr}_{\Sigma_1}$ per la parte 1 della @prop:ahier-truth, quindi $\overline{K}$ sarebbe r.e.
2. $x$ diversi producono numerali $\bar{x}$ diversi.
3. Sì. Portando $\neg$ all'interno di un enunciato $\Pi_2$ $\psi$ si ottiene, in modo calcolabile, un enunciato $\Sigma_2$ $\psi^*$ logicamente equivalente a $\neg \psi$. Allora $\psi$ è vero esattamente quando $\ulcorner \psi^* \urcorner \notin \mathrm{Tr}_{\Sigma_2}$, una condizione $\Pi_2$.
:::

::: answer chk:ahier-link-ordinals
1. No. $\emptyset^{(n + 1)} \le_m \emptyset^{(\omega)}$, quindi ciò darebbe $\emptyset^{(n + 1)} \le_T \emptyset^{(n)}$, in contraddizione con il @thm:ahier-jump.
2. La coppia $(1, 0)$.
3. $x \prec y$ se $x \ne 0$ e ($y = 0$ oppure $x < y$): $0$ viene per ultimo.
:::

## Esercizi

::: solution exr:ahier-place
1. Limitato, quindi $\Delta_1$: $\bar{1} < x \wedge \forall y < x \, \forall z < x \, \neg (y \cdot z = x)$.
2. $\forall n \, \exists x \, \exists s \, (n < x \wedge T(e, x, s))$, quindi $\Pi_2$. Questo è $\overline{\mathrm{Fin}}$, che è $\Pi_2$-completo per la @prop:ahier-fin, quindi non è $\Sigma_2$.
3. $\exists s \, (T(e, 0, s) \wedge U(s) = 7)$, quindi $\Sigma_1$. Non $\Pi_1$: il programma $h(e)$ che ignora il proprio ingresso, esegue $P_e$ su $e$ e restituisce $7$ riduce $K$ a esso (s-m-n).
:::

::: solution exr:ahier-one-quantifier
$\forall w \, R(\pi_1(w), \pi_2(w), z)$. Il secondo diventa $\exists x \, \forall v \, \exists w \, R(x, \pi_1(v), \pi_2(v), w)$, una forma $\Sigma_3$. In generale non esiste una forma più breve: $\mathrm{Cof}$ ha questa forma ed è $\Sigma_3$-completo.
:::

::: solution exr:ahier-sigma-two
Sì: aggiungi un $\forall$ su una nuova variabile alla fine. No: $\mathrm{Fin}$ è $\Sigma_2$ e non $\Pi_2$ (@sec:ahier-post), e ogni insieme $\Sigma_1$ è $\Pi_2$.
:::

::: solution exr:ahier-both
$\mathrm{ask}(1, 6), \mathrm{inc}(1), \mathrm{ask}(1, 6), \mathrm{inc}(0), \mathrm{halt}, \mathrm{halt}$. Un «no» salta all'istruzione $6$ con $R_0 = 0$. Il test `TestBoth` lo verifica con i primi per $x < 40$.
:::

::: solution exr:ahier-rec
$W_e$ è decidibile esattamente quando $\exists d \, \forall x \, \big( (x \in W_e \vee x \in W_d) \wedge \neg (x \in W_e \wedge x \in W_d) \big)$. La parentesi è $\Sigma_1 \wedge \Pi_1$, quindi $\Delta_2$, dunque il suo $\forall x$ è $\Pi_2$ per il @thm:ahier-closure, e il tutto è $\Sigma_3$.
:::

::: solution exr:ahier-eq
$\pi(a, b) \in \mathrm{Eq}$ esattamente quando per tutti gli $x$ e $s$, $T(a, x, s)$ implica $\exists t \, (T(b, x, t) \wedge U(t) = U(s))$, e lo stesso con $a$ e $b$ scambiati. Questo è $\Pi_2$. Per il teorema s-m-n sia $h(e)$ un programma che su $x$ esegue $P_e$ e restituisce $0$, e sia $z$ un programma che calcola la costante $0$. Allora $e \in \mathrm{Tot} \iff \pi(h(e), z) \in \mathrm{Eq}$. Poi usa il @thm:ahier-tot e la @prop:rice-transitive.
:::

::: solution exr:ahier-empty
$E$ è $\Pi_1$ per il @chk:ahier-index-sets. Se $\overline{A} = W_a$, sia $f(x)$ un programma che ignora il proprio ingresso ed esegue $P_a$ su $x$. Allora $W_{f(x)} = \emptyset \iff x \in A$.
:::

::: solution exr:ahier-delta-two
Con l'oracolo $K$, chiedi di $\lfloor x / 2 \rfloor$ e scambia la risposta per $x$ dispari. Quindi $A \le_T K \le_T \emptyset'$ (@prop:ahier-empty-jump), e $A$ è $\Delta_2$ per il @thm:ahier-limit. L'applicazione $x \mapsto 2x + 1$ riduce $\overline{K}$ ad $A$, e $x \mapsto 2x$ riduce $\overline{K}$ ad $\overline{A}$, quindi né $A$ né $\overline{A}$ sono r.e.
:::

::: solution exr:ahier-once
Se $A = W_e$, sia $g(x, 0) = 0$ e, per $s \ge 1$, $g(x, s) = 1$ quando $P_e$ si ferma su $x$ entro $s - 1$ passi. Viceversa, una tale congettura non torna mai da $1$ a $0$, quindi $x \in A \iff \exists s \, g(x, s) = 1$, e $A$ è r.e. per la @prop:cenum-projection.
:::

::: solution exr:ahier-pairs-jump
$e \mapsto \pi(e, e)$ riduce $A'$ ad $A'_0$. Per il teorema s-m-n e il lemma di riempimento, sia $f$ calcolabile e iniettiva, tale che il programma con oracolo $f(z)$ ignori il proprio ingresso e calcoli $\varphi^A_{\pi_1(z)}(\pi_2(z))$. Allora $f(z) \in A' \iff z \in A'_0$.
:::

::: solution exr:ahier-tot-jump
$\mathrm{Tot}$ è $\Delta_3$, quindi $\mathrm{Tot} \le_T \emptyset''$ per il @thm:ahier-post. Inoltre $\overline{\emptyset''}$ è $\Pi_2$, quindi $\overline{\emptyset''} \le_m \mathrm{Tot}$ per il @thm:ahier-tot, e $\emptyset'' \le_T \mathrm{Tot}$ per la @prop:ahier-preorder.
:::

::: solution exr:ahier-two-changes
Gli $x$ la cui congettura cambia almeno una volta formano un insieme r.e. $C$, quelli con due cambiamenti formano un insieme r.e. $D$, e $A = C \setminus D$. Viceversa, siano $C_s$ e $D_s$ i numeri su cui i programmi per $C$ e $D$ si fermano entro $s$ passi. Poniamo $g(x, 0) = 0$ e, per $s \ge 1$, $g(x, s) = 1$ esattamente quando $x \in C_{s - 1} \setminus D_{s - 1}$. La congettura cambia al massimo due volte, con limite $\chi_{C \setminus D}(x)$. Quindi $A$ è $\Delta_2$ per il @thm:ahier-limit.
:::

::: solution exr:ahier-low
Se $A$ è decidibile, $A' \equiv_T \emptyset'$ per la @prop:ahier-jump-monotone. Se $A$ è basso, $A \le_T A' \le_T \emptyset'$, quindi $A$ è $\Delta_2$. Se $\emptyset'$ fosse basso, $\emptyset'' \le_T \emptyset'$ contraddirebbe il @thm:ahier-jump.
:::

::: solution exr:ahier-limit-direct
La relazione $Q(x, s) \iff \exists t \ge s \, g(x, t) \ne g(x, s)$ è $\Sigma_1$, quindi per l'@exr:rice-k-complete, tramite la funzione coppia, $Q(x, s) \iff f(x, s) \in K$ per una $f$ calcolabile. Chiedi se $f(x, s) \in K$ per $s = 0, 1, 2, \dots$, e al primo «no» restituisci $g(x, s)$. Un tale $s$ esiste, e $g(x, s)$ è allora il limite $\chi_A(x)$.
:::

::: solution exr:ahier-kleene1943
Sia $U_1(e, x) \iff x \in W_e$ e $U_{n + 1}(e, x) \iff \exists y \, \neg U_n(e, \pi(x, y))$. Per induzione $U_n$ è $\Sigma_n$ ed elenca gli insiemi $\Sigma_n$. Se $x \in B \iff \exists y \, P(x, y)$ con $P$ in $\Pi_n$, il complementare di $\{ \pi(x, y) : P(x, y) \}$ è $\{ z : U_n(e, z) \}$ per un certo $e$, e allora $x \in B \iff U_{n + 1}(e, x)$. Se $\{ x : \neg U_n(x, x) \} = \{ x : U_n(e, x) \}$, allora $U_n(e, e) \iff \neg U_n(e, e)$.
:::

::: solution exr:ahier-shoenfield1959
La dimostrazione del @thm:ahier-limit si relativizza: se $A \le_T B'$, approssima $B'$ con $\{ d < s : \varphi^B_d(d) \text{ si ferma entro } s \text{ passi} \}$. Viceversa, le domande dell'@exr:ahier-limit-direct sono r.e. in $B$, quindi $B'$ le risponde per il @thm:ahier-jump. Per l'ultima affermazione prendi $B = \emptyset'$ e scrivi una funzione totale $g \le_T \emptyset'$ come $\lim_t h(x, s, t)$ con la stessa dimostrazione per le funzioni.
:::

::: solution exr:ahier-compute
1. $450$ delle $500$ congetture raggiungono $1$ entro la fase $100000$: $418$ cambiano una volta e $32$ sono $1$ fin dalla fase $0$. L'ultimo cambiamento è nella fase $749$.
2. $P_{374} = \mathrm{dec}(1, 0), \mathrm{dec}(0, 1)$. Ogni giro di due passi abbassa $R_1$ di $1$. Dopo $374$ giri $\mathrm{dec}(1, 0)$ salta a $0$ e si ferma: $2 \cdot 374 + 1 = 749$ passi.
3. Per $P_{1298}$ la congettura è $1$ nelle $30$ fasi dispari fino a $60$, con $60$ cambiamenti. Per `Three` è $1$ nelle fasi $1$, $2$ e $3$, con $2$ cambiamenti fino alla fase $20$.
:::

::: solution exr:ahier-lean
```lean
open Nat.Partrec in
example : REPred (fun c : Code => (c.eval 0).Dom) ∧
    ¬ComputablePred (fun c : Code => (c.eval 0).Dom) :=
  ⟨ComputablePred.halting_problem_re 0, ComputablePred.halting_problem 0⟩
```
Questo è l'analogo, per i codici di Mathlib, di $\{ e : \varphi_e(0) \downarrow \}$, che è $\Sigma_1$-completo per la riduzione $h$ dell'@exr:ahier-place senza l'uscita $7$.
:::
