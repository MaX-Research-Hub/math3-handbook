---
title: Soluzioni
source: content/F5-computability/06-halting-problem/solutions.md
source_hash: "63c7a03b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:halt-indices
1. Tutti i venti programmi si fermano su ogni ingresso. $P_2$, $P_5$, $P_{14}$ e $P_{18}$ calcolano la costante $1$, $P_9$ calcola la costante $2$, e gli altri quindici calcolano la costante $0$.
2. $P_{11} = \mathrm{dec}(1, 0)$ lascia il programma dopo un passo, qualunque cosa contenga $R_1$, quindi $W_{11} = \mathbb{N}$. $P_2 = \mathrm{inc}(0)$, e $\operatorname{pad}(2) = 1 + \pi(1, \operatorname{code}(0)) = 1 + \pi(1, 1) = 5$, il programma $\mathrm{inc}(0), \mathrm{halt}$.
3. Il nuovo programma si ferma subito su ogni ingresso e calcola la costante $0$, che in generale non è $\varphi_e$.
:::

::: answer chk:halt-universal
1. $G = 2^2 \cdot 3^0 \cdot 5^1 = 20$. $90 = 2 \cdot 3^2 \cdot 5$ codifica $R_0 = 1$, $R_1 = 2$, $R_2 = 1$.
2. $24 = 2 \cdot 11 + 2$ e $11 = \pi(3, 1)$, quindi $c$ è $\mathrm{dec}(3, 1)$. $R_3$ è associato a $p_4 = 7$, che non divide $10$, quindi $R_3 = 0$ e l'interprete salta a $1$ con $G = 10$.
3. $t + 1$: un giro per ogni passo, e un ultimo giro che legge un $\mathrm{halt}$ o trova l'etichetta fuori dal programma.
:::

::: answer chk:halt-smn
1. Add usa $R_0, \dots, R_3$, quindi $z = 4$, e $h = 3$: $\mathrm{dec}(1, 4)$, $\mathrm{inc}(2)$, $\mathrm{dec}(4, 1)$, poi Add con i suoi salti spostati di $3$: $\mathrm{dec}(1, 7)$, $\mathrm{inc}(0)$, $\mathrm{dec}(3, 4)$, $\mathrm{dec}(2, 10)$, $\mathrm{inc}(0)$, $\mathrm{dec}(3, 7)$, $\mathrm{halt}$. Sono $3 + 0 + 7 = 10$ istruzioni.
2. Il blocco per $i$ aggiunge $R_i$ a $R_{i + m}$, quindi $R_{i + m}$ deve essere vuoto. Scorrendo da $i = n$ verso il basso, $R_{i + m}$ è già stato spostato o si trova sopra gli ingressi. Con l'ordine $1, 2$ per $m = 1$, $n = 2$ e ingressi $y_1, y_2$, il primo blocco aggiunge $y_1$ a $R_2 = y_2$ e il secondo sposta $y_1 + y_2$ in $R_3$. Ogni ingresso con $y_1 > 0$ dà un risultato sbagliato.
3. $y \mapsto 3y$, per l'@eq:halt-smn.
:::

::: answer chk:halt-halting
1. $P_0$ è il programma vuoto e si ferma subito, quindi $0 \in K$. $22 \notin K$, poiché $P_{22}$ va in ciclo su ogni ingresso. $P_{56}$ va in ciclo su $0$, quindi $\pi(56, 0) \notin K_0$.
2. Allora $D$ si ferma su ogni ingresso e $d \in K$. La sua uscita $1 - \chi_K(d) = 0$ non contraddice nulla: la dimostrazione richiede che $D$ si fermi esattamente quando $e \notin K$.
3. $e \mapsto \pi(e, 0)$ è calcolabile, e $P_e$ si ferma su $0$ esattamente quando $\pi(e, 0) \in K_0$. Quindi $\chi(e) = \chi_{K_0}(\pi(e, 0))$.
:::

::: answer chk:halt-consequences
1. $A_1, \sqcup \mapsto 1, \mathrm{L}, A_2$; $A_2, \sqcup \mapsto 1, \mathrm{L}, B$; $B, \sqcup \mapsto \sqcup, \mathrm{R}, h$. L'esecuzione scrive $1$ nelle celle $0$ e $-1$, si sposta in $-2$, torna indietro in $-1$ ed entra in $h$ dopo $3$ passi, con la testina sul primo $1$ di $11$.
2. $\psi = \varphi_i$ per un certo $i$. Allora $\psi(i) \simeq \varphi_i(i) + 1 = \psi(i) + 1$ vale quando entrambi i membri sono indefiniti, e mostra solo che $i \notin K$.
3. $f$ può essere piccola o non crescente. Per $f = 0$ il limite dice $\Sigma(x + 1 + 2C) \ge 0$. $F$ è almeno $x^2$ e crescente, il che fa sì che $F(F(x))$ superi $f$ calcolata nel numero di stati usati.
:::

::: answer chk:halt-dovetail
1. L'esecuzione su $6 = 2 \cdot 3$ richiede $10$ passi, quindi $6$ viene elencato nella fase $16$. Nella fase $3$ l'ingresso $0$ è già elencato, e i budget $2, 1, 0$ di $x = 1, 2, 3$ sono troppo piccoli: nulla viene elencato.
2. $P_{56}$ si ferma su $x \ge 1$ dopo $1$ passo e va in ciclo su $0$. Quindi $1, 2, 3, \dots$ vengono elencati nelle fasi $2, 3, 4, \dots$.
3. I programmi fatti solo di istruzioni $\mathrm{halt}$, $P_1, P_3, P_{10}, \dots$, si fermano su ogni ingresso, e quindi anche sul proprio numero.
:::

::: answer chk:halt-practice
1. $6, 3, 10, 5, 16, 8, 4, 2, 1$: $8$ passi.
2. Sì. La misura è $n$, che diminuisce di $1$ a ogni ciclo e resta almeno $0$ finché il ciclo è in esecuzione.
3. Una definizione $f(n) = f(n) + 1$, accettata sulla parola dell'utente, dimostrerebbe $0 = 1$. E per il @thm:halt-halting nessun verificatore può confermare ogni affermazione di terminazione vera.
:::

## Esercizi

::: solution exr:halt-index-short
$\#\mathrm{dec}(1, 3) = 2\pi(1, 3) + 2 = 2 \cdot 13 + 2 = 28$ e $\operatorname{code}(1) = 1 + \pi(1, 0) = 2$, quindi il numero è $1 + \pi(28, 2) = 1 + 465 + 2 = 468$. Su $x > 0$ il programma prende un'unità e aggiunge $1$ a $R_0$; su $x = 0$ salta a $3$ e si ferma. Calcola $1$ per $x > 0$ e $0$ per $x = 0$.

$99 = \pi(5, 8)$, quindi la prima istruzione è $5 = \#\mathrm{inc}(2)$ e il resto ha numero $8$. Poi $7 = \pi(2, 1)$ dà $2 = \#\mathrm{dec}(0, 0)$, e $1 = \operatorname{code}(0)$ dà $\mathrm{halt}$. $P_{100} = \mathrm{inc}(2), \mathrm{dec}(0, 0), \mathrm{halt}$ salta a $0$ al suo secondo passo e calcola la costante $0$.
:::

::: solution exr:halt-first-partial
Ogni $P_e$ con $e < 20$ consiste di $\mathrm{halt}$, $\mathrm{inc}$, $\mathrm{dec}(0, 0)$ e $\mathrm{dec}(1, 0)$. Le due istruzioni $\mathrm{dec}$ lasciano il programma o passano alla riga successiva, quindi ogni esecuzione avanza e termina. $P_{20}$ e $P_{21}$ si fermano anch'essi su ogni ingresso, e $P_{22} = \mathrm{dec}(0, 1)$ va in ciclo su ogni ingresso. Quindi $22$ è il più piccolo, con $W_{22} = \emptyset$.
:::

::: solution exr:halt-universal-loop
$\#\mathrm{dec}(0, 1) = 2\pi(0, 1) + 2 = 6$, e tutti i registri sono $0$, quindi $G = 1$. Ogni ciclo legge $\ell = 1$, $c = 6$, trova che $p_1 = 2$ non divide $G = 1$, e salta a $1$. Le righe sono $(1, 6, 1)$, $(1, 6, 1)$, $(1, 6, 1)$, e così via. Lo stato dell'interprete torna identico dopo ogni ciclo, quindi non si ferma mai.
:::

::: solution exr:halt-zero-input
Per il @thm:halt-universal, $(e, y) \mapsto \Phi(e, e)$ è calcolabile; sia $q$ un indice. Poniamo $g(e) = s^1_1(q, e)$. Allora $\varphi_{g(e)}(y) \simeq \Phi(e, e)$ per ogni $y$, quindi $\varphi_{g(e)}(0) \downarrow$ esattamente quando $e \in K$. Se l'insieme fosse decidibile, $\chi_K(e)$ sarebbe la sua funzione caratteristica in $g(e)$, e $K$ sarebbe decidibile.
:::

::: solution exr:halt-total-set
$P_{g(a)}$ esegue $P_a$ su $a$ e ignora il proprio ingresso, quindi $\varphi_{g(a)}$ è totale quando $a \in K$ e non è definito da nessuna parte quando $a \notin K$. Quindi $a \in K$ esattamente quando $g(a)$ appartiene all'insieme, e $g$ è ricorsiva primitiva. Una procedura di decisione per l'insieme deciderebbe $K$.
:::

::: solution exr:halt-k-range
$K$ è infinito per il @chk:halt-dovetail. Sia $f(n)$ l'$(n + 1)$-esimo numero che l'@alg:halt-dovetail elenca per $K$: esegui le fasi finché non sono elencati $n + 1$ numeri. Poiché $K$ è infinito, questo termina per ogni $n$, quindi $f$ è totale e calcolabile, e i suoi valori sono esattamente i membri di $K$, per la dimostrazione della @prop:halt-dovetail eseguita con $P_x$ su $x$.
:::

::: solution exr:halt-s-blank
1. Data una macchina con $n$ stati, eseguila sul nastro vuoto per $S(n)$ passi. Se si ferma, si ferma entro $S(n)$ passi, per la definizione di $S$. Quindi si ferma esattamente quando si è già fermata entro quel numero di passi.
2. Sia $g$ come nell'@exr:halt-zero-input, in modo che $P_{g(e)}$ si fermi su $0$ esattamente quando $e \in K$. Le dimostrazioni del @thm:turm-equivalence e del @thm:halt-busy-beaver trasformano $P_{g(e)}$, mediante un algoritmo, in una macchina nella forma della @def:turm-busy-beaver la cui esecuzione sul nastro vuoto, l'ingresso $0$, si ferma esattamente quando $e \in K$. Una procedura di decisione per il nastro vuoto deciderebbe $K$.
:::

::: solution exr:halt-two-values
$\psi$ è calcolata valutando $\Phi(e, e)$ e restituendo $1$ se il valore è $0$ e $0$ altrimenti. Sia $g$ un'estensione calcolabile totale con indice $d$. Allora $\varphi_d(d) = g(d)$ è definito, quindi $\psi(d)$ è definito. Se $g(d) = 0$, allora $\psi(d) = 1 \ne g(d)$. Se $g(d) \ne 0$, allora $\psi(d) = 0 \ne g(d)$. Entrambi contraddicono $g(d) = \psi(d)$.
:::

::: solution exr:halt-smn-length
Il programma di $s^m_n(e, a)$ ha $3n$ istruzioni di spostamento, poi $a_j$ copie di $\mathrm{inc}(j)$ per $j = 1, \dots, m$, poi $P_e$ traslato. Valori diversi di $a$ danno programmi diversi, o di lunghezze diverse o con una prima differenza nel blocco del primo $j$ con $a_j \ne a'_j$, e quindi numeri diversi (@prop:rgm-numbering). Quando le lunghezze sono uguali e $a_j < a'_j$, allora $\sum_{i > j} a_i > 0$, quindi in quella posizione il primo programma ha $\mathrm{inc}(j')$ con $j' > j$ e il secondo ha $\mathrm{inc}(j)$.

Spostare le destinazioni dei salti non abbassa alcun $\#\mathrm{dec}(r, k)$, poiché $\pi$ cresce in ogni argomento, e ogni istruzione messa davanti aumenta il numero, poiché $1 + \pi(b, c) > c$. Quindi $s^m_n(e, a) > e$. Se $f$ ha indice $e$ ed $e'$ è un indice di $(a, y) \mapsto f(y)$, i numeri $s^1_1(e', a)$ sono indici distinti di $f$.
:::

::: solution exr:halt-turing1937
Le macchine di Turing calcolano numeri reali stampando cifre all'infinito, quindi le macchine utili sono quelle libere da cerchi; una macchina che si ferma ha fallito. Egli suppone l'esistenza di una macchina $\mathcal{D}$ che decide se una macchina è libera da cerchi e costruisce $\mathcal{H}$, che esamina $N = 1, 2, \dots$ e stampa la $R(N)$-esima cifra della $R(N)$-esima macchina libera da cerchi. Arrivata al proprio numero, $\mathcal{H}$ dovrebbe calcolare la propria cifra prima di stamparla, e non la trova mai. Come $D$, $\mathcal{H}$ interroga su sé stessa la macchina che decide, con fermarsi e funzionare all'infinito scambiati.
:::

::: solution exr:halt-rado1962
Supponiamo che $\Sigma$ sia calcolabile. Allora lo è anche $g(x) = \Sigma(2x) + 1$. Come nella dimostrazione del @thm:halt-busy-beaver, qualche macchina con $C$ stati calcola $g$, e $\mathrm{Wr}_x$ seguita da essa è una macchina con $x + 1 + C$ stati che lascia $\Sigma(2x) + 1$ simboli $1$. Prendi $x = C + 1$. Allora $x + 1 + C = 2x$, e $\Sigma(2x) \ge \Sigma(2x) + 1$, che è falso.
:::

::: solution exr:halt-compute
1. Le uscite sono $x y$ in ogni caso. Il numero di cicli è uno in più del numero di passi dell'esecuzione diretta, $3x + 1 + 7xy$: per $x = y = 3$, $73$ passi e $74$ cicli.
2. Gli ingressi $1, 2, \dots, 19$, ciascuno dopo $1$ passo, nelle fasi $2, 3, \dots, 20$. L'ingresso $0$ non viene mai elencato.
3. I valori sono $0, 3, 6, \dots, 30$.
:::

::: solution exr:halt-lean
```lean
example : ¬ComputablePred fun c => (Nat.Partrec.Code.eval c 0).Dom :=
  ComputablePred.halting_problem 0
```

`ComputablePred.halting_problem_re n` afferma che lo stesso predicato è ricorsivamente enumerabile. Questo è ciò che mostra l'esecuzione intrecciata: esegui il codice $c$ su $n$ al posto di $P$ su $x$, e la dimostrazione della @prop:halt-dovetail elenca i codici che si fermano su $n$. `Nat.Partrec.Code.eval_part` afferma che la valutazione di un codice su un ingresso è una funzione calcolabile parziale di entrambi. Questo è il @thm:halt-universal.
:::
