---
title: Soluzioni
source: content/F5-computability/11-turing-degrees/solutions.md
source_hash: "2e5e0d88"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:tdeg-m-degrees
1. Sì. Entrambi gli insiemi sono decidibili e nessuno dei due è $\emptyset$ o $\mathbb{N}$, quindi la parte 3 della @prop:tdeg-m-order dà una riduzione in ciascun verso.
2. No. $\overline{K} \le_m K \oplus \overline{K}$ per $x \mapsto 2x + 1$, quindi $\overline{K}$ sarebbe r.e. per la @prop:cenum-union.
3. La riduzione richiede un elemento $b$ e un numero $c$ fuori da $B$. Per $B = \emptyset$ non esiste $b$, e per $B = \mathbb{N}$ non esiste $c$.
:::

::: answer chk:tdeg-creative
1. Nessuno dei due. Un insieme produttivo non è r.e., ed entrambi gli insiemi sono r.e.
2. Nel caso $p(e) \in \mathrm{Thm}_T$: allora $d \in B$, quindi $T$ dimostra $\neg \alpha(\bar{d})$ oltre che $\alpha(\bar{d})$.
3. Ciascun $W_{g^k(e)}$ è contenuto in $Y$, quindi $p(g^k(e))$ sta fuori da $W_{g^k(e)}$, e questo insieme contiene $p(g^j(e))$ per ogni $j < k$.
:::

::: answer chk:tdeg-myhill
1. $h(2n) = 2n + 1$ e $h(2n + 1) = 2n$.
2. La dimostrazione che la catena $x_0, x_1, \dots$ non ha ripetizioni la usa. Senza di essa la catena potrebbe girare in un ciclo nell'immagine di $h$ e il passo non terminerebbe mai.
3. No, perché un isomorfismo calcolabile è una biiezione che manda $\{ 0 \}$ su $\{ 0, 1 \}$, e un insieme con un elemento non ha una biiezione con un insieme con due elementi.
:::

::: answer chk:tdeg-simple
1. No: il suo complementare è finito.
2. La barra è in $2e = 4$, e $e = 2$ può cedere solo un numero maggiore di $4$. Il più piccolo numero pari maggiore di $4$ è $6$.
3. Sì. $S \cup F$ è r.e., il suo complementare $\overline{S} \setminus F$ è infinito, e ogni $W_e$ infinito interseca $S$, quindi interseca $S \cup F$.
:::

::: answer chk:tdeg-degrees
1. Sì: un programma con oracolo $K$ pone la stessa domanda a $\overline{K}$ e scambia la risposta, e viceversa. No: $K$ e $\overline{K}$ sono m-incomparabili per la @sec:tdeg-m-degrees.
2. Il valore $1 - y$ è un bit solo per $y \le 1$. La regola del passo 2 fornisce un bit che differisce da $y$ per ogni $y$.
3. La dimostrazione non lo mostra. Ogni bit è fissato con una risposta di $\emptyset'$, e una costruzione r.e. non può interrogare $\emptyset'$. La @sec:tdeg-friedberg-muchnik risolve questo problema.
:::

::: answer chk:tdeg-friedberg-muchnik
1. Il passo 3 dell'@alg:tdeg-friedberg-muchnik non osserva le esecuzioni dei requisiti di priorità inferiore. $R_0$ ha messo $1$ sotto la restrizione $4$ di $R_1$, quindi l'esecuzione di $R_1$ potrebbe essere cambiata, e la regola inizializza $R_1$ in ogni caso.
2. Un testimone sotto la restrizione $r_j$ di qualche $R_j$ che legge l'insieme proprio di $R_i$ potrebbe cambiare l'esecuzione di $R_j$ quando entra. Un testimone nuovo sta sopra ogni restrizione, e nessun altro requisito lo contiene.
3. $R_0$. Nessun requisito ha priorità più alta, quindi nulla lo inizializza.
:::

::: answer chk:tdeg-structure
1. Sì, per il @thm:tdeg-sacks con $\mathbf{0} < \mathbf{a}$.
2. No. Se $\mathbf{a} = \mathbf{0}'$, allora il grado r.e. $\mathbf{b} \le \mathbf{0}'$ sta sotto entrambi, e $\mathbf{b} > \mathbf{0}$.
3. Sì, per il teorema di spezzamento con $\mathbf{b} = \mathbf{0}'$. Entrambe le parti stanno strettamente sotto $\mathbf{0}'$: se una parte fosse $\mathbf{0}'$, l'altra starebbe sotto di essa, e sarebbero confrontabili.
:::

## Esercizi

::: solution exr:tdeg-antisymmetric
No. Sia $f(0) = 1$, $f(1) = 0$ e $f(x) = x$ per $x \ge 2$. Allora $f$ è iniettiva, e riduce $\{ 0 \}$ in $\{ 1 \}$ e $\{ 1 \}$ in $\{ 0 \}$. Gli insiemi sono diversi. Quindi $\le_m$ è solo un preordine, e gli m-gradi sono classi.
:::

::: solution exr:tdeg-k-join
$x \mapsto 2x$ riduce $K$ in $K \oplus K$. La parte 2 della @prop:tdeg-m-order con $f = g$ l'identità dà $h(2x) = h(2x + 1) = x$, una riduzione di $K \oplus K$ in $K$. Inoltre $x \mapsto 2x + 1$ riduce $\overline{K}$ in $K \oplus \overline{K}$, quindi quest'ultimo insieme non è r.e., per la @prop:cenum-union e la @prop:cenum-k-ce. E $x \mapsto 2x$ riduce $\overline{K}$ nel complementare di $K \oplus \overline{K}$, quindi anche il complementare non è r.e.
:::

::: solution exr:tdeg-finite-simple
No in entrambi i casi. Se $S$ è decidibile, allora $\overline{S}$ è r.e. (@thm:cenum-complement). Se $\overline{S}$ è anche infinito, è un insieme r.e. infinito contenuto in $\overline{S}$. Un insieme finito è decidibile.
:::

::: solution exr:tdeg-zero-degree
Un programma con oracolo per un insieme decidibile può ignorare il suo oracolo, quindi un insieme decidibile è $\le_T$ di ogni insieme. I tre insiemi sono decidibili, quindi ciascuno è $\equiv_T \emptyset$ e sta in $\mathbf{0}$. I loro m-gradi sono $\{ \emptyset \}$, $\{ \mathbb{N} \}$ e un terzo, per la parte 3 della @prop:tdeg-m-order.
:::

::: solution exr:tdeg-m-not-one
$f(0) = 0$ e $f(x) = 2$ per $x \ne 0$ riducono $\{ 0 \}$ in $\{ 0, 1 \}$. $g(0) = g(1) = 0$ e $g(x) = 1$ per $x \ge 2$ riducono $\{ 0, 1 \}$ in $\{ 0 \}$. Una riduzione iniettiva di $\{ 0, 1 \}$ in $\{ 0 \}$ manderebbe $0$ e $1$ in due elementi distinti di $\{ 0 \}$.
:::

::: solution exr:tdeg-diagonal-creative
Sia $D = \{ e : \varphi_e(e) = 0 \}$. È r.e.: esegui $P_e$ su $e$ e attendi l'uscita $0$. Per il teorema s-m-n esiste una funzione calcolabile totale $g$ tale che $P_{g(e)}$, su qualsiasi ingresso, esegue $P_e$ su $e$ e poi restituisce $0$. Allora $\varphi_{g(e)}(g(e)) = 0 \iff e \in K$, quindi $K \le_m D$. La parte 2 della @prop:tdeg-k-creative rende $D$ creativo.
:::

::: solution exr:tdeg-productive
$\overline{K}$ è produttivo per la parte 1 della @prop:tdeg-k-creative. Per il teorema s-m-n prendi $g$ tale che $P_{g(e)}$, su qualsiasi ingresso, esegua $P_e$ su $e$. Allora $W_{g(e)} = \mathbb{N}$ se $e \in K$ e $W_{g(e)} = \emptyset$ altrimenti, quindi $g$ riduce $\overline{K}$ in $E$. Prendi $h$ tale che $P_{h(e)}$ su $x$ esegua $P_e$ su $e$ per $x$ passi, entri in ciclo se l'esecuzione è terminata, e si fermi altrimenti. Se $e \notin K$, allora $\varphi_{h(e)}$ è totale. Se $P_e$ si ferma su $e$ dopo $t$ passi, allora $\varphi_{h(e)}(x)$ è indefinito per $x \ge t$. Quindi $h$ riduce $\overline{K}$ in $\mathrm{Tot}$. La parte 2 della @prop:tdeg-k-creative completa la dimostrazione.
:::

::: solution exr:tdeg-join-lub
$A \le_T A \oplus B$: per decidere $x \in A$, chiedi di $2x$. Allo stesso modo $B \le_T A \oplus B$ con $2x + 1$. Siano $A, B \le_T C$. Per decidere $z \in A \oplus B$ con l'oracolo $C$, scrivi $z = 2x$ oppure $z = 2x + 1$, ed esegui il programma con oracolo per $A$ o per $B$ su $x$. Quindi $A \oplus B \le_T C$. Questo mostra anche che $\deg(A) \vee \deg(B)$ non dipende dalla scelta di $A$ e $B$ nei loro gradi.
:::

::: solution exr:tdeg-simple-intersection
$S_1 \cap S_2$ è r.e.: elenca entrambi gli insiemi e prendi ogni numero quando è apparso in entrambi gli elenchi. Il suo complementare contiene $\overline{S_1}$, quindi è infinito. Sia $W_e$ infinito. Se $W_e \cap S_1$ fosse un insieme finito $F$, allora $W_e \setminus F$ sarebbe un insieme r.e. infinito contenuto in $\overline{S_1}$. Quindi $W_e \cap S_1$ è un insieme r.e. infinito, e interseca $S_2$. Quindi $W_e$ interseca $S_1 \cap S_2$.
:::

::: solution exr:tdeg-above-uncountable
Sia $\mathbf{a} = \deg(A)$. Per ogni $X \subseteq \mathbb{N}$, $A \le_T A \oplus X$, quindi $\deg(A \oplus X) \ge \mathbf{a}$. Inoltre $X \le_T A \oplus X$. Quindi per la @prop:tdeg-uncountable, ogni grado $\mathbf{d}$ è $\deg(A \oplus X)$ solo per una quantità numerabile di $X$. Se sopra $\mathbf{a}$ ci fosse solo una quantità numerabile di gradi, allora l'insieme di tutti gli $X$ sarebbe un'unione numerabile di insiemi numerabili, contro il @thm:cantor-power-set e la @prop:card-countable-union.
:::

::: solution exr:tdeg-injury-bound
$R_i$ agisce al massimo una volta con ogni testimone. Ottiene un nuovo testimone solo dopo un'inizializzazione, e ciò avviene solo quando qualche $R_j$ con $j < i$ agisce. Dimostriamo per induzione che per ogni $i$, $R_i$ agisce al massimo $2^i$ volte. Sia $i \ge 0$ e supponiamo che ciò valga per tutti i $j < i$. Allora $R_i$ ha al massimo $1 + \sum_{j < i} 2^j = 2^i$ testimoni, quindi agisce al massimo $2^i$ volte. Per $i = 0$ la somma è vuota, e $R_0$ agisce al massimo una volta. Nell'esecuzione della @sec:tdeg-friedberg-muchnik, $R_0, \dots, R_3$ agiscono $1$, $2$, $3$ e $2$ volte.
:::

::: solution exr:tdeg-independent
Usa i requisiti $R_n$: $\chi_{A_i} \ne \varphi^{A_j}_e$, dove $n$ codifica la terna $(i, j, e)$ con $i \ne j$ tramite la funzione coppia (@alg:rgm-pair). Mantieni una stringa $\sigma_k$ per ogni $k$; tutte iniziano vuote, e a ogni passo solo un numero finito di esse non è vuoto. Al passo $n$, sia $x = |\sigma_i|$ e chiedi a $\emptyset'$ se qualche $\tau'$ che estende $\sigma_j$ ha $\varphi^{\tau'}_e(x)$ definito. Poi agisci come nell'@alg:tdeg-kleene-post, con $\sigma_i$ come stringa propria e $\sigma_j$ come quella dell'avversario. Ciascun $i$ è l'indice proprio di infiniti requisiti, quindi $\sigma_i$ cresce senza fine. La dimostrazione del @thm:tdeg-kleene-post mostra che $R_n$ è soddisfatto e che ogni $A_i \le_T \emptyset'$.
:::

::: solution exr:tdeg-relative
Costruisci $A_0$ e $B_0$ come nell'@alg:tdeg-kleene-post, ma lascia che gli avversari siano $\varphi^{C \oplus \tau}_e$. In una tale esecuzione una domanda su $2z$ ottiene la risposta di $C$, e una domanda su $2z + 1$ ottiene $\tau(z)$. La domanda del passo 1 ha ora la forma $\exists \tau' \, \exists t \, D$ con $D$ decidibile in $C$. Quindi l'insieme di queste domande è r.e. in $C$, e $C'$ risponde a esse per la parte 3 del @thm:ahier-jump. Siano $A = C \oplus A_0$ e $B = C \oplus B_0$. Allora $C \le_T A \le_T C'$ e $C \le_T B \le_T C'$. Se $A \le_T B$, allora $\chi_{A_0} = \varphi^{C \oplus B_0}_e$ per un certo $e$, contro il requisito per $e$. Il caso $B \le_T A$ è analogo.
:::

::: solution exr:tdeg-effective-inseparable
Per il teorema s-m-n esiste una funzione calcolabile totale $q$ tale che $P_{q(a, b)}$ su $x$ elenchi $W_a$ e $W_b$ a turno e attenda $x$. Se $x$ appare prima in $W_a$, restituisce $1$; se appare prima in $W_b$, restituisce $0$. Sia $d = q(a, b)$. Se $d$ appare prima in $W_a$, allora $\varphi_d(d) = 1$, quindi $d \in B \subseteq W_b$, contro $W_a \cap W_b = \emptyset$. Se $d$ appare prima in $W_b$, allora $\varphi_d(d) = 0$, quindi $d \in A \subseteq W_a$, di nuovo una contraddizione. Quindi $d \notin W_a \cup W_b$. Se un insieme decidibile $D$ avesse $A \subseteq D$ e $B \cap D = \emptyset$, prendi $W_a = D$ e $W_b = \overline{D}$ (@thm:cenum-complement). Allora $q(a, b) \notin D \cup \overline{D} = \mathbb{N}$, il che è falso.
:::

::: solution exr:tdeg-post1944
Sia $S$ ipersemplice. Supponiamo che un insieme r.e. infinito $W_e$ sia contenuto in $\overline{S}$. Sia $D_n$ l'insieme formato dal solo $n$-esimo numero nell'elenco di $W_e$. Questi insiemi sono disgiunti, calcolabili da $n$, e tutti intersecano $\overline{S}$, il che è impossibile. Quindi $S$ è semplice. Post ha dimostrato che $K$ non è riducibile per tavola di verità a un insieme ipersemplice, quindi un insieme ipersemplice non è tt-completo. Le riduzioni di Turing sono rimaste aperte.
:::

::: solution exr:tdeg-friedberg1957
Friedberg assegna a ciascun requisito un testimone alla volta e ordina i requisiti per indice. Quando un'esecuzione con l'oracolo di quel momento restituisce $0$, il testimone entra nell'insieme. I requisiti di priorità inferiore prendono poi nuovi testimoni sopra i numeri su cui l'esecuzione ha chiesto, quindi l'esecuzione si conserva. Questa costruzione è l'@alg:tdeg-friedberg-muchnik, che segue la forma moderna di [@soare1987].
:::

::: solution exr:tdeg-compute
1. Ci sono $74$ azioni, e l'ultima è nella fase $100$ per $R_{99}$, con il testimone $107$ e l'uso $108$. Nessun requisito viene danneggiato. Ciascuna azione di $R_i$ avviene nella fase $i + 1$, la prima in cui $R_i$ ha un testimone, e il test Go lo verifica. Quindi le azioni seguono l'ordine di priorità, e nessun requisito agisce dopo che uno di priorità inferiore ha agito.
2. Ci sono $78$ azioni. `Wait` restituisce $0$ solo dopo che il suo oracolo riceve un elemento $y \ge x$, quindi $R_0$ e $R_1$ agiscono in ritardo. $R_1$ è danneggiato una volta, $R_2$ due volte e $R_3$ una volta, come nella @sec:tdeg-friedberg-muchnik.
:::

::: solution exr:tdeg-lean
```lean
open Computability in
example (f g : ℕ →. ℕ) (hf : Partrec f) (hg : Partrec g) : f ≡ᵀ g :=
  ⟨partrec_iff_forall_turingReducible.mp hf g, partrec_iff_forall_turingReducible.mp hg f⟩
```

`partrec_iff_forall_turingReducible` afferma che $f$ è ricorsiva parziale se e solo se $f \le_T g$ per ogni $g$. `TuringEquivalent` è la relazione $f \le_T g$ e $g \le_T f$, quindi la coppia delle due riduzioni la dimostra. Quindi tutte le funzioni ricorsive parziali hanno un unico `TuringDegree`, quello minimo, che è $\mathbf{0}$.
:::
