---
title: Soluzioni
source: content/F5-computability/09-incompleteness-theorems/solutions.md
source_hash: "808570e1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ginc-sigma-one
1. No, inizia con un $\forall$ limitato. Ma è equivalente alla formula limitata $\forall x < \bar{5} \, \exists y < \bar{6} \, (x + y = \bar{5})$, poiché $y \leq 5$.
2. Sì. È un vero enunciato $\Sigma_1$ con testimone $\bar{2}$, e $S(\bar{2})$ è il numerale $\bar{3}$.
3. No. È falso in $\mathfrak{N}$, e $\mathfrak{N} \models \mathsf{Q}$. Q1 anzi lo confuta.
:::

::: answer chk:ginc-definable
1. $5$: uno per l'etichetta $\ell(0)$ e uno per ciascuno dei $4$ registri.
2. Un arresto non ha configurazione successiva. Un termine della disgiunzione per l'arresto permetterebbe a un'esecuzione già ferma di continuare con qualsiasi configurazione, e allora $\mathrm{Fin}$ potrebbe leggere un'uscita sbagliata.
3. No. Un insieme $\Sigma_1$ è ricorsivamente enumerabile per il @thm:ginc-ce-sigma-one, e $\overline{K}$ non è r.e. (@prop:cenum-k-ce).
:::

::: answer chk:ginc-representability
1. Per Q5 due volte e Q4: $a + S(S(0)) = S(a + S(0)) = S(S(a + 0)) = S(S(a))$. Per $\bar{2} + a$ la ricorsione di Q5 dovrebbe essere applicata a $a$, il che richiede l'induzione.
2. Fa sì che $\theta(\bar{n}, u, \bar{j})$ costringa $u$ a essere uno tra $\bar{0}, \dots, \bar{j}$. Allora $\mathsf{Q}$ verifica un numero finito di casi, invece di dover affrontare un $u$ non standard.
3. La parte 2 con $n = 3$ dà $x \preceq \bar{3}$ oppure $\bar{3} \preceq x$. Nel primo caso $x$ è uno tra $\bar{0}, \dots, \bar{3}$ per la parte 1. Per $x = \bar{3}$, $\bar{0} + x = \bar{3}$; per $x = \bar{k}$ con $k \leq 2$, $\overline{2 - k} + \bar{k} = \bar{2}$ per la @prop:pa-numerals.
:::

::: answer chk:ginc-halting
1. La $\omega$-coerenza, che la parte 2 del @thm:inc-first richiede per escludere $T \vdash \neg G_T$. Permette anche assiomi r.e. invece di decidibili.
2. No, quando $T$ è coerente. La regola per i pareggi serve solo perché l'algoritmo sia definito per ogni $T$.
3. Sì. Il programma $P_{22}$ non si ferma mai, quindi $22 \notin K$.
:::

::: answer chk:ginc-undecidable
1. No. È indecidibile per la @prop:ginc-q-essentially, ma ammette estensioni coerenti decidibili, come la teoria di una struttura con un solo elemento.
2. Non ce n'è alcuna: $\mathsf{Q}$ è essenzialmente indecidibile (@prop:ginc-q-essentially).
3. La formula che individua $\mathbb{N}$ dentro $\mathbb{Z}$ usa i quadrati, e il prodotto di $\mathfrak{N}$ deve essere la restrizione di un'operazione definibile di $\mathbb{Z}$.
:::

::: answer chk:ginc-second
1. Nessuna delle due, così com'è scritto. È $\neg \Box \bot$, e $\mathsf{PA}$ dimostra che $\Box \bot$ è equivalente a un enunciato $\Sigma_1$ (@sec:ginc-second). Quindi $\mathrm{Con}_T$ è equivalente in $\mathsf{PA}$ a un enunciato $\Pi_1$.
2. Sì. $T \vdash \Box H \to H$, quindi $T \vdash H$ per il @thm:ginc-lob.
3. D1 e D2, due volte ciascuno. D3 è usata una volta.
:::

::: answer chk:ginc-tennenbaum
1. Per avere $\bar{n} < N$ e $\bar{w} < N$ per ogni $n, w \in \mathbb{N}$, così che ogni testimone standard rientri sotto $N$.
2. $\bar{0}^{\mathfrak{M}}$ e $\bar{1}^{\mathfrak{M}}$ sono numeri fissi, e $\overline{n + 1}^{\mathfrak{M}} = \bar{n}^{\mathfrak{M}} +^{\mathfrak{M}} \bar{1}^{\mathfrak{M}}$ per Q4 e Q5.
3. Sì: $S^{\mathfrak{M}}(x) = x +^{\mathfrak{M}} \bar{1}^{\mathfrak{M}}$.
:::

## Esercizi

::: solution exr:ginc-is-sigma-one
1. $\Sigma_1$.
2. Non $\Sigma_1$, poiché il $\forall$ limitato viene per primo. È equivalente alla formula limitata $\forall z < y \, \exists u < S(y) \, (u + z = y)$, quindi a una formula $\Sigma_1$.
3. Non $\Sigma_1$; è equivalente alla formula $\Pi_1$ $\forall u \, \neg (u \cdot u = x)$. Poiché $u \leq u \cdot u$ per $u \geq 1$, è anche equivalente alla formula limitata $\forall u < S(x) \, \neg (u \cdot u = x)$.
4. Vale per ogni $x$ in $\mathfrak{N}$, quindi è equivalente a $x = x$, benché non sia $\Sigma_1$ così com'è scritta.
:::

::: solution exr:ginc-composite
Sia $\gamma(x)$ la formula $\exists y < x \, \exists z < x \, (\bar{1} < y \wedge \bar{1} < z \wedge x = y \cdot z)$; una scomposizione $x = yz$ con $y, z > 1$ ha $y, z < x$. È limitata, quindi $\Sigma_1$. Entrambi gli enunciati sono limitati e decisi dalla @prop:pa-delta-zero-absolute: $\gamma(\overline{91})$ è vero, con $91 = 7 \cdot 13$, e $\gamma(\overline{13})$ è falso, poiché $13$ è primo.
:::

::: solution exr:ginc-two-plus-two
$\bar{2} + \bar{2} = \bar{2} + S(\bar{1}) = S(\bar{2} + \bar{1})$ per Q5, $= S(S(\bar{2} + 0))$ per Q5, $= S(S(\bar{2}))$ per Q4. L'ultimo termine è il numerale $\bar{4}$.
:::

::: solution exr:ginc-search
$\pi(x, y) = T(x + y) + y$, quindi i codici da $0$ a $5$ sono le coppie con $x + y \leq 2$, e $6$ è $(3, 0)$, con prodotto $0$. Il codice $7$ è $(2, 1)$, che funziona. Quindi `Search` trova $(2, 1)$ per $z = 7$, come verifica il test `TestSearch`. L'altra soluzione $(1, 2)$ ha codice $8$.
:::

::: solution exr:ginc-factorial
Sia $\mathrm{Fact}(x, y)$ la formula
$$ \exists c \, \exists d \, \bigl( B(c, d, 0, \bar{1}) \wedge \forall i < x \, \exists u < S(c) \, \exists v < S(c) \, (B(c, d, i, u) \wedge B(c, d, S(i), v) \wedge v = u \cdot S(i)) \wedge B(c, d, x, y) \bigr) . $$
Essa afferma che $c$ e $d$ codificano una sequenza che inizia con $1$, moltiplica per $i + 1$ a ogni passo e termina con $y$ alla posizione $x$; questa sequenza è $0!, 1!, \dots, x!$. Per il @thm:inc-beta la sequenza ha un codice. I limiti $S(c)$ sono corretti perché $\beta(c, d, i) \leq c$.
:::

::: solution exr:ginc-q-theorems-ce
$\mathsf{Q}$ ha otto assiomi, quindi i suoi teoremi sono r.e. per il @thm:cenum-theories. Non sono decidibili per la parte 1 del @thm:ginc-undecidable, poiché $\mathfrak{N} \models \mathsf{Q}$. Gli enunciati confutati formano l'immagine inversa dei teoremi tramite $\sigma \mapsto \neg \sigma$, quindi sono r.e. Non sono decidibili, poiché $\mathsf{Q} \vdash \sigma$ esattamente quando $\mathsf{Q}$ confuta $\neg \sigma$.
:::

::: solution exr:ginc-pi-one
Sia $S(a) = a$ e $S(b) = b$. Per $y \in \mathbb{N}$ sia $a + y = a$ e $b + y = b$, e per ogni $x$ sia $x + a = b$ e $x + b = a$. Sia $x \cdot 0 = 0$, $a \cdot y = b$ e $b \cdot y = a$ per $y \neq 0$, $0 \cdot a = 0 \cdot b = 0$, e $n \cdot a = a$, $n \cdot b = b$ per $n \geq 1$. Definisci $<$ tramite Q8. Su $\mathbb{N}$ le operazioni sono quelle abituali.

Q1, Q2 e Q3 valgono poiché $a$ e $b$ sono fissi da $S$. Per Q5 con $y = a$, entrambi i membri sono $b$, poiché $S(b) = b$; con $y = b$ entrambi sono $a$. Per Q7 con $y = a$: se $x = n \geq 1$, allora $n \cdot a + n = a + n = a$; se $x = a$, allora $a \cdot a + a = b + a = b = a \cdot a$; se $x = b$, allora $b \cdot a + b = a + b = a = b \cdot a$. I casi $y = b$ e $y \in \mathbb{N}$ sono analoghi. Quindi questo è un modello di $\mathsf{Q}$, e in esso $\bar{0} + a = b \neq a$.
:::

::: solution exr:ginc-presburger-fails
Fallisce per la @prop:ginc-graph. Senza moltiplicazione non c'è funzione $\beta$, quindi nessuna formula dell'addizione parla di un'intera esecuzione. Allora il @thm:ginc-ce-sigma-one e la @prop:ginc-rosser non hanno punto di partenza. Infatti ogni insieme definibile in $(\mathbb{N}, +)$ è definitivamente periodico (@prop:dfn-presburger-periodic). Quindi $K$, gli insiemi $A$ e $B$, e i quadrati non sono definibili in essa.
:::

::: solution exr:ginc-self-inconsistent
Se $T$ fosse incoerente, allora $\mathsf{PA} \vdash \mathrm{Con}_{\mathsf{PA}}$, contro il @thm:inc-second, poiché $\mathfrak{N} \models \mathsf{PA}$. Ogni derivazione da $\mathsf{PA}$ è una derivazione da $T$, e $\mathsf{PA}$ lo dimostra sui codici, quindi $\mathsf{PA} \vdash \neg \mathrm{Con}_{\mathsf{PA}} \to \neg \mathrm{Con}_T$. Quindi $T \vdash \neg \mathrm{Con}_T$. Infine $\mathrm{Con}_{\mathsf{PA}}$ è vero, quindi $\mathfrak{N} \not\models T$.
:::

::: solution exr:ginc-lob-cases
Per $\bar{0} = \bar{0}$, sì, poiché $T$ lo dimostra. Per $\bot$, $\Box \bot \to \bot$ è $\mathrm{Con}_T$, e il @thm:ginc-lob darebbe $T \vdash \bot$. Per $\mathrm{Con}_T$, il teorema darebbe $T \vdash \mathrm{Con}_T$, contro il @thm:inc-second. Quindi solo il primo caso.
:::

::: solution exr:ginc-graph-sigma-one
Se $f$ è calcolata da $P$, allora $\mathrm{Graph}_P$ definisce il suo grafo (@prop:ginc-graph). Viceversa, un grafo $\Sigma_1$ è r.e. per il @thm:ginc-ce-sigma-one. Allora $f$ è calcolabile: su ingressi $x$, elenca il grafo e restituisci il primo $y$ con $(x, y)$ elencato. Per una $f$ calcolabile totale, il grafo è decidibile: calcola $f(x)$ e confrontalo con $y$. Un grafo decidibile è r.e., quindi $f$ è calcolabile.
:::

::: solution exr:ginc-represented-computable
Sia $\psi$ una formula che rappresenta $f$. Sull'ingresso $n$, elenca i teoremi di $\mathsf{Q}$ (@thm:cenum-theories) finché non appare un enunciato $\psi(\bar{n}, \bar{m})$, e restituisci $m$. Un tale enunciato appare per $m = f(n)$. Se apparisse per un certo $m \neq f(n)$, allora $\mathsf{Q} \vdash \bar{m} = \overline{f(n)}$, mentre $\mathsf{Q} \vdash \bar{m} \neq \overline{f(n)}$ per la @prop:pa-numerals. Ciò è impossibile, poiché $\mathfrak{N} \models \mathsf{Q}$.
:::

::: solution exr:ginc-productive
L'insieme è r.e. per il @thm:cenum-theories, quindi ha un indice $i$. La teoria $T$ dimostra $\kappa(\bar{e})$ per ogni $e \in K$ e dimostra solo enunciati veri, quindi $W_i \subseteq \overline{K}$. Se $i \in W_i$, allora $\varphi_i(i)$ è definito, quindi $i \in K$, una contraddizione. Quindi $i \notin W_i$, cioè $i \notin K$. Perciò $\neg \kappa(\bar{i})$ è vero, e $T$ non lo dimostra.
:::

::: solution exr:ginc-lob-from-second
Sia $T' = T + \neg \varphi$. È coerente, poiché $T \nvdash \varphi$, e ha assiomi decidibili. Dall'ipotesi, $T' \vdash \neg \Box \varphi$, poiché $T' \vdash \neg \varphi$. Per il teorema di deduzione reso formale, $T' \vdash \mathrm{Con}_{T'}$. Ciò contraddice il @thm:inc-second per $T'$.
:::

::: solution exr:ginc-godel1931
Prendi $\mathrm{Prf}_T$ come nella @prop:ginc-derivability, e sia $\theta(x, y, w)$ la formula limitata che la dimostrazione del @thm:ginc-representability costruisce per essa, con uscita $\bar{1}$. Allora $\Box G$ implica l'enunciato $\Sigma_1$ $\sigma = \exists x \, \exists w \, \theta(x, \overline{\ulcorner G \urcorner}, w)$, il primo membro della congiunzione di $\psi$. Se $\sigma$ è vero, qualche $x$ codifica una derivazione di $G$. Ora supponiamo $T \vdash \neg G$. Allora $T \vdash \Box G$, quindi $T \vdash \sigma$, e $\sigma$ è vero per ipotesi. Quindi $T \vdash G$, e $T$ è incoerente, quindi dimostra il falso enunciato $\Sigma_1$ $\bar{0} = \bar{1}$.

L'ipotesi è più debole, per gli enunciati che questa dimostrazione usa. Sia $T$ $\omega$-coerente, e supponiamo che $T$ dimostri un enunciato falso $\exists x \, \exists w \, \theta(x, w)$ con $\theta$ limitata. Scrivi $x \sqsubseteq v$ per $\exists u \, (x + u = v)$, e sia $\varphi(v) = \exists x \, \exists w \, (x \sqsubseteq v \wedge w \preceq v \wedge \theta(x, w))$. Allora $T \vdash \exists v \, \varphi(v)$, con $v = x + w$. Come nel @lem:ginc-order, $\mathsf{Q}$ dimostra che $x \sqsubseteq \bar{n}$ e $w \preceq \bar{n}$ rendono $x$ e $w$ numerali $\bar{j}, \bar{k}$ con $j, k \leq n$. Ciascun $\theta(\bar{j}, \bar{k})$ è falso e limitato, quindi $\mathsf{Q} \vdash \neg \varphi(\bar{n})$ per ogni $n$, e $T$ non è $\omega$-coerente.

Per $T = \mathsf{PA} + \neg \mathrm{Con}_{\mathsf{PA}}$, coerente per l'@exr:ginc-self-inconsistent, sia $\theta(w)$ la formula che afferma che $w$ codifica una derivazione di $\bot$ da $\mathsf{PA}$. Allora $T \vdash \exists w \, \theta(w)$. Poiché $\mathsf{PA}$ è coerente, ogni $\theta(\bar{n})$ è falso, e $T \vdash \neg \theta(\bar{n})$.
:::

::: solution exr:ginc-tennenbaum1959
Siano $q_0, q_1, \dots$ un elenco di $\mathbb{Q}$ senza ripetizioni, calcolabile, e sia $\zeta(z)$ uguale a $2z$ per $z \geq 0$ e $-2z - 1$ per $z < 0$. Il numero $2n$ rappresenta l'elemento standard $n$, e $2 \pi(i, \zeta(z)) + 1$ rappresenta l'elemento $z$ della copia di $\mathbb{Z}$ in $q_i$. Ordina i numeri pari secondo $n$ e collocali sotto quelli dispari. Metti $(i, z)$ sotto $(i', z')$ quando $q_i < q_{i'}$, oppure $i = i'$ e $z < z'$. Ciascun confronto decodifica due numeri e confronta razionali, quindi l'ordine è calcolabile. Il suo tipo è $\mathbb{N}$ seguito da $\mathbb{Q}$ copie di $\mathbb{Z}$.
:::

::: solution exr:ginc-compute
1. Le formule hanno $76$, $115$ e $78$ atomi $B$, e tutte e tre sono $\Sigma_1$.
2. Su $(2, 1)$ le esecuzioni richiedono $t = 11$, $21$ e $8$ passi. I numeri $d$ hanno $81$, $222$ e $55$ cifre, e i numeri $c$ hanno $4891$, $29518$ e $2505$ cifre.
3. Tutti i controlli passano, come conferma `TestFormula`.
:::

::: solution exr:ginc-lean-beta
```lean
example : Nat.beta (Nat.unbeta [2, 7, 1]) 1 = 7 := by
  have := Nat.beta_unbeta_coe [2, 7, 1] ⟨1, by decide⟩
  simpa using this
```

`Nat.unbeta` esegue il passo 2 dell'@alg:ginc-witness: trova il codice di una lista. Mathlib racchiude la coppia $(c, d)$ in un unico numero.
:::
