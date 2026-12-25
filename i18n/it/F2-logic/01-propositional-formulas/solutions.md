---
title: Soluzioni
source: content/F2-logic/01-propositional-formulas/solutions.md
source_hash: "217cdf0b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:plf-formulas
1. $p$, $q$, $(p \vee q)$, $\neg (p \vee q)$, $\neg p$, $\neg q$, $(\neg p \wedge \neg q)$, $(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$.
2. $\neg \neg p$ e $(p \to (q \to p))$ sono formule. $(\neg p)$ inizia con una parentesi ma non ha un connettivo binario. $((p \vee q)$ ha due parentesi aperte e una chiusa, e ogni formula ha tante parentesi aperte quante chiuse (@lem:plf-parenthesis-count).
3. È un enunciato del metalinguaggio sulla stringa $(p \to q)$. È vero.
:::

::: answer chk:plf-unique-readability
1. La radice è $\leftrightarrow$, il connettivo principale. Il suo figlio sinistro è $\neg$, sopra $\vee$, sopra le foglie $p$ e $q$. Il figlio destro è $\wedge$, sopra $\neg$ sopra $p$ e sopra $\neg$ sopra $q$.
2. Lungo $(\neg (p \to q) \vee p)$ i conteggi dopo ogni simbolo sono $1, 1, 2, 2, 2, 2, 1, 1, 1, 0$.
3. $\to \wedge p q \neg r$. La stringa $\leftrightarrow \neg p \vee q \neg r$ si legge come $\neg p \leftrightarrow (q \vee \neg r)$.
:::

::: answer chk:plf-induction
1. Le sottoformule sono $((p \to q) \to (\neg p \vee r))$, $(p \to q)$, $(\neg p \vee r)$, $\neg p$, $p$, $q$ e $r$, in tutto sette. La profondità è 3 e la lunghezza è 14.
2. Ci sono $b = 3$ connettivi binari e $m = 3$ negazioni, quindi la lunghezza è $4 \cdot 3 + 3 + 1 = 16$, e ci sono 4 occorrenze di variabili. Contando i simboli si ottiene lo stesso risultato.
3. $n(\alpha) = 0$ per $\alpha$ atomica, $n(\neg \psi) = n(\psi) + 1$, e $n((\psi \circ \chi)) = n(\psi) + n(\chi)$.
:::

::: answer chk:plf-valuations
1. $p \to q$ vale 0, $\neg p$ vale 0, $\neg p \vee r$ vale 0, e la radice vale $0 \to 0 = 1$.
2. Le variabili sono $p_1$, $p_2$ e $p_3$, quindi la tavola ha 8 righe.
3. $\varphi = p$ ha $\overline{v}(\varphi) = 1 \neq 0 = \overline{w}(\varphi)$. La formula $p \vee q$ contiene $p$ e vale 1 in entrambe le assegnazioni.
:::

::: answer chk:plf-consequence
1. Nessuna delle due è soddisfacibile. Nella prima, $\neg p$ e $\neg q$ impongono $p = q = 0$, e allora $p \vee q$ vale 0. Nella seconda, $\neg r$ impone $r = 0$, quindi $p \to r$ e $q \to r$ impongono $p = q = 0$, e $p \vee q$ vale 0.
2. $p \vee q, \neg p \models q$ vale: se $p \vee q$ è 1 e $p$ è 0, allora $q$ è 1. $p \to q \models q \to p$ non vale: $p = 0$, $q = 1$ soddisfa $p \to q$ e dà a $q \to p$ il valore 0.
3. Ogni $v$ dà a $p \vee \neg p$ il valore 1, quindi a $\neg (p \vee \neg p)$ il valore 0. Quindi $\{\neg (p \vee \neg p)\}$ è insoddisfacibile, e la @prop:plf-consequence-unsat con $\Gamma = \varnothing$ dà $\models p \vee \neg p$.
:::

::: answer chk:plf-substitution
1. $((\neg q \to q) \vee \neg \neg q)$, e $((q \to p) \vee \neg q)$.
2. $(p \to (r \wedge s)) \vee ((r \wedge s) \to p)$.
3. $\neg (p \to q) \equiv \neg (\neg p \vee q) \equiv \neg \neg p \wedge \neg q \equiv p \wedge \neg q$, per la @prop:implication-as-or, la legge di De Morgan (@prop:de-morgan-logic) e la doppia negazione (@prop:stmt-laws), ciascuna con la @prop:plf-replacement.
:::

::: answer chk:plf-counting
1. $2^{2^3} = 256$. Una funzione con valore 1 in esattamente una riga è determinata da quella riga, quindi ce ne sono 8.
2. $T_4 = T_0 T_3 + T_1 T_2 + T_2 T_1 + T_3 T_0 = 5 + 2 + 2 + 5 = 14$. Le cinque formule di $T_3$ sono $(((p \wedge p) \wedge p) \wedge p)$, $((p \wedge (p \wedge p)) \wedge p)$, $((p \wedge p) \wedge (p \wedge p))$, $(p \wedge ((p \wedge p) \wedge p))$ e $(p \wedge (p \wedge (p \wedge p)))$.
3. $2^{20} = 1\,048\,576$ righe a un microsecondo ciascuna: circa un secondo.
:::

## Esercizi

::: solution exr:plf-is-formula
1. Una formula: $p, q, r, (q \vee r), (p \wedge (q \vee r))$.
2. Non è una formula. Inizia con $\neg$, quindi sarebbe $\neg \psi$ con $\psi = (p) \to q$. Quella stringa inizia con una parentesi, quindi sarebbe $(\theta \circ \chi)$ e terminerebbe con una parentesi chiusa; invece termina con $q$.
3. Non è una formula. Se fosse $(\psi \circ \chi)$, allora $\psi$ e $(p \to q)$ sarebbero entrambe formule che iniziano con il secondo simbolo, quindi $\psi = (p \to q)$ per il @cor:plf-no-prefix. Il simbolo successivo sarebbe allora una parentesi chiusa, non un connettivo binario.
4. Una formula: $p, \neg p, q, \neg q, \neg \neg q, (\neg p \leftrightarrow \neg \neg q)$.
5. Non è una formula. Se fosse $(\psi \circ \chi)$, allora $\psi$ inizierebbe con la variabile $p$, quindi $\psi = p$ per il @lem:plf-forms; allora $\circ = \wedge$, e $\chi = q \wedge r$, che inizia con una variabile e ha più di un simbolo.
6. Non è una formula: inizia con $\bot$, quindi sarebbe atomica, ma ha due simboli.
:::

::: solution exr:plf-trees
1. Connettivo principale $\wedge$, sopra gli alberi di $p \to q$ e $q \to p$. Profondità 2. Sottoformule: la formula, $(p \to q)$, $(q \to p)$, $p$, $q$; cinque.
2. Connettivo principale $\neg$; poi $\neg$, $\vee$, e le foglie $p$ e $\neg$ sopra $q$. Profondità 4. Sottoformule: $\neg \neg (p \vee \neg q)$, $\neg (p \vee \neg q)$, $(p \vee \neg q)$, $p$, $\neg q$, $q$; sei.
3. Connettivo principale $\vee$. La parte sinistra $((p \wedge q) \wedge r)$ e la parte destra $\neg (p \to \bot)$ hanno profondità 2, quindi la profondità è 3. Sottoformule: la formula, $((p \wedge q) \wedge r)$, $(p \wedge q)$, $\neg (p \to \bot)$, $(p \to \bot)$, $p$, $q$, $r$, $\bot$; nove.
:::

::: solution exr:plf-evaluate
1. $p \to q$ vale 0, $q \to r$ vale 1, quindi il valore è 1.
2. $\neg r$ vale 0, $q \vee \neg r$ vale 0, $p \leftrightarrow 0$ vale 0, e il valore è 1.
3. $p \wedge q$ vale 0, quindi $(p \wedge q) \to r$ vale 1. $q \to r$ vale 1, quindi $p \to (q \to r)$ vale 1. Il valore è $1 \leftrightarrow 1 = 1$. Infatti la formula è una tautologia.
:::

::: solution exr:plf-tautologies
Le formule 1, 2, 3, 5 e 6 sono tautologie. Per la 2, il valore 0 richiede $p = 0$ e $(p \to q) \to p$ uguale a 1; ma $p \to q$ vale 1 quando $p = 0$, quindi $(p \to q) \to p$ vale $1 \to 0 = 0$. La formula 4 non è una tautologia: $p = 1$, $q = 0$ dà $1 \to 0 = 0$.
:::

::: solution exr:plf-smallest-set
1. L'insieme delle formule contiene le formule atomiche, e se $\psi$ e $\chi$ sono formule, anche $\neg \psi$ e $(\psi \circ \chi)$ lo sono: unisci le sequenze di costruzione e aggiungi la nuova stringa. Ora sia $S$ chiuso. Per induzione sulle formule, ogni formula appartiene a $S$: quelle atomiche vi appartengono, e le regole restano in $S$. Quindi l'insieme delle formule è chiuso e è contenuto in ogni insieme chiuso, ed è l'intersezione di tutti gli insiemi chiusi.
2. Sia $L(\sigma)$ il numero di parentesi aperte e $B(\sigma)$ il numero di connettivi binari. Le formule atomiche hanno $L = B = 0$. La stringa $\neg \sigma$ ha gli stessi $L$ e $B$ di $\sigma$. La stringa $(\sigma \circ \tau)$ ha $L = L(\sigma) + L(\tau) + 1$ e $B = B(\sigma) + B(\tau) + 1$. Quindi l'insieme dove $L = B$ è chiuso, e per il punto 1 contiene ogni formula. La stringa $(p)$ ha $L = 1$ e $B = 0$, e $((p \wedge q))$ ha $L = 2$ e $B = 1$.
:::

::: solution exr:plf-recursion-parts
Sia $Y$ l'insieme delle coppie $(\varphi, x)$ con $\varphi$ una formula e $x \in X$. Applica il @thm:plf-recursion-formulas con valori in $Y$: $a'(\alpha) = (\alpha, a(\alpha))$, $g'_\neg((\psi, x)) = (\neg \psi, h_\neg(\psi, x))$ e $g'_\circ((\psi, x), (\chi, y)) = ((\psi \circ \chi), h_\circ(\psi, \chi, x, y))$. Sia $G$ la funzione che ne risulta. Per induzione su $\varphi$, la prima componente di $G(\varphi)$ è $\varphi$. Quindi se $F(\varphi)$ è la seconda componente di $G(\varphi)$, allora $F(\neg \psi) = h_\neg(\psi, F(\psi))$, e analogamente per $\circ$. L'unicità segue per induzione sulle formule, come nel teorema. Per $\operatorname{Sub}$, prendi $h_\neg(\psi, A) = \{\neg \psi\} \cup A$ e $h_\circ(\psi, \chi, A, B) = \{(\psi \circ \chi)\} \cup A \cup B$.
:::

::: solution exr:plf-consequence-both
1. Se $\Gamma$ è insoddisfacibile, entrambe le affermazioni valgono perché non esiste alcuna assegnazione da verificare. Se $v$ soddisfa $\Gamma$, le due affermazioni danno $\overline{v}(\varphi) = 1$ e $\overline{v}(\neg \varphi) = 1$, il che non può valere contemporaneamente.
2. Un'assegnazione che soddisfa $\Delta$ soddisfa $\Gamma$, quindi soddisfa $\varphi$.
3. Sia $v$ un'assegnazione che soddisfa $\Gamma$. Allora $\overline{v}(\varphi) = 1$, quindi $v$ soddisfa $\Gamma \cup \{\varphi\}$, e $\overline{v}(\psi) = 1$.
4. $\overline{v}(\varphi \wedge \psi) = \min(\overline{v}(\varphi), \overline{v}(\psi))$ vale 1 esattamente quando entrambi i valori sono 1. Per l'esempio prendi $\Gamma = \varnothing$, $\varphi = p$ e $\psi = \neg p$: $\models p \vee \neg p$, ma né $p$ né $\neg p$ sono tautologie.
:::

::: solution exr:plf-depth
1. Per induzione su $\varphi$. Per $\varphi$ atomica, $\ell = 1 = 2^{2} - 3$. Per $\neg \psi$, $d(\psi) = d - 1$, quindi $\ell = 1 + \ell(\psi) \leq 1 + 2^{d+1} - 3 \leq 2^{d+2} - 3$. Per $(\psi \circ \chi)$, entrambe le parti hanno profondità al massimo $d - 1$, e il limite cresce con la profondità, quindi $\ell \leq 3 + 2(2^{d+1} - 3) = 2^{d+2} - 3$.
2. Per $\varphi$ atomica, $0 \leq 0$. Per $\neg \psi$, $d = d(\psi) + 1 \leq \ell(\psi) = \ell - 1$. Per $(\psi \circ \chi)$, $d = \max(d(\psi), d(\chi)) + 1 \leq \max(\ell(\psi), \ell(\chi)) \leq \ell - 1$, poiché $\ell = \ell(\psi) + \ell(\chi) + 3$.
3. Uguaglianza nel punto 1: $\varphi_0 = p$ e $\varphi_{d+1} = (\varphi_d \wedge \varphi_d)$, con lunghezza $2^{d+2} - 3$ con lo stesso calcolo. Uguaglianza nel punto 2: $p$ con $d$ simboli $\neg$ davanti.
:::

::: solution exr:plf-equivalences
1. Entrambi i membri valgono 1 esattamente quando $p$ e $q$ hanno lo stesso valore.
2. Entrambi i membri valgono 1 esattamente quando $p$ e $q$ hanno valori diversi.
3. Modulo 2, $a \leftrightarrow b = 1 + a + b$. Quindi entrambi i membri sono $p + q + r \pmod 2$.
4. Con $p = 0$, $r = 0$ il membro di sinistra vale 1, e il membro di destra vale $(0 \to q) \to 0 = 1 \to 0 = 0$.
:::

::: solution exr:plf-count-neg-and
Una formula senza connettivi è $p$ o $q$. Per il @thm:plf-unique-readability, una formula con $k \geq 1$ connettivi è o $\neg \psi$ con $\psi$ di $k - 1$ connettivi, o $(\psi \wedge \chi)$ con $i$ e $k - 1 - i$ connettivi per un unico $i$, e questi casi non si sovrappongono. Questo dà la ricorsione, e $N_1 = 6$, $N_2 = 30$, $N_3 = 186$, $N_4 = 1290$. Il test Go del pacchetto verifica questi numeri elencando le formule.
:::

::: solution exr:plf-readability-by-count
1. La parte prima di $\circ$ è $(\psi$, con conteggio $1 + c(\psi) = 1$. Un connettivo binario dentro $\psi$ segue $(\tau$, dove $\tau$ è un segmento iniziale proprio non vuoto di $\psi$. In una formula, $\neg$ non è mai seguito da un connettivo binario, quindi $\tau$ non è composto solo da $\neg$. Quindi $c(\tau) \geq 1$ per il @lem:plf-parenthesis-count, e il conteggio è almeno 2. Un connettivo binario dentro $\chi$ segue $(\psi \circ \tau'$, con conteggio $1 + c(\tau') \geq 2$ nello stesso modo.
2. Sia $(\psi \circ \chi) = (\psi' \circ' \chi')$. Per il punto 1 applicato alla prima lettura, il connettivo principale è l'unico connettivo binario con conteggio 1. Per il punto 1 applicato alla seconda lettura, $\circ'$ ha conteggio 1. Quindi $\circ'$ è la stessa occorrenza di $\circ$, e allora $\psi = \psi'$ e $\chi = \chi'$.
3. Leggi la formula da sinistra e mantieni il conteggio. Se il primo simbolo è $\neg$, il connettivo principale è quel $\neg$. Altrimenti il connettivo principale è il primo connettivo binario incontrato mentre il conteggio è 1.
:::

::: solution exr:plf-replacement-direct
Fissa $v$ con $\overline{v}(\psi) = \overline{v}(\psi')$, e dimostra $\overline{v}(\chi[\psi/p]) = \overline{v}(\chi[\psi'/p])$ per induzione su $\chi$. Per $\chi = p$ è l'ipotesi. Per un'altra $\chi$ atomica, entrambi i membri sono $\overline{v}(\chi)$. I passi seguono dalla ricorsione per $\overline{v}$. Se $\psi \equiv \psi'$, ogni $v$ ha $\overline{v}(\psi) = \overline{v}(\psi')$, e questo dà la @prop:plf-replacement. Se $\Gamma \models \psi \leftrightarrow \psi'$, ogni $v$ che soddisfa $\Gamma$ ha $\overline{v}(\psi) = \overline{v}(\psi')$, quindi soddisfa $\chi[\psi/p] \leftrightarrow \chi[\psi'/p]$.
:::

::: solution exr:plf-polish
1. Per induzione sulle formule. Una formula atomica ha peso 1 e nessun segmento iniziale proprio non vuoto. Per $\neg \psi$ il peso è $0 + 1$, e un segmento iniziale proprio non vuoto è $\neg$, di peso 0, o $\neg \tau$ con $w(\tau) \leq 0$. Per $\circ \psi \chi$ il peso è $-1 + 1 + 1 = 1$, e i segmenti iniziali propri non vuoti sono $\circ$ (peso $-1$), $\circ \tau$ (peso al massimo $-1$), $\circ \psi$ (peso 0) e $\circ \psi \tau'$ (peso al più 0).
2. Un segmento iniziale proprio di una forma polacca ha peso al più 0, quindi non è una forma polacca, che ha peso 1. Allora la dimostrazione del @thm:plf-unique-readability funziona: il primo simbolo determina la forma, e in $\circ \psi \chi = \circ \psi' \chi'$ una tra $\psi$, $\psi'$ è un segmento iniziale dell'altra, quindi $\psi = \psi'$ e $\chi = \chi'$.
3. Per induzione forte sulla lunghezza di $\sigma$. Una stringa di un simbolo con peso 1 è una variabile o $\bot$. Altrimenti il primo simbolo $s$ ha peso al più 0. Se $s = \neg$, il resto ha peso 1 e la stessa proprietà, quindi è una forma polacca per ipotesi. Se $s$ è un connettivo binario, i pesi dei segmenti iniziali del resto partono da 0, crescono al massimo di 1 a ogni simbolo e terminano a 2. Scrivi il resto come $\tau \rho$, dove $\tau$ è il segmento iniziale più corto di peso 1. Allora $\tau$ e $\rho$ hanno entrambi peso 1 e la proprietà, quindi sono forme polacche, e così pure $s \tau \rho$.
:::

::: solution exr:plf-catalan
1. Per l'@exr:plf-polish, le stringhe con questa proprietà sono le forme polacche, e per l'unicità della lettura ciascuna proviene da esattamente una formula. Una formula in $p$ e $\wedge$ con $n$ connettivi ha $n + 1$ occorrenze di $p$ per l'@ex:plf-length.
2. Inverti le stringhe: una stringa di peso 1 è buona esattamente quando il suo inverso ha tutti i segmenti iniziali non vuoti di peso positivo. Quindi basta mostrare che una sequenza $y_1, \dots, y_N$ di numeri $\pm 1$ con somma 1 ha esattamente una rotazione con tutte le somme parziali positive. Sia $P_k = y_1 + \dots + y_k$, con le $y_k$ ripetute con periodo $N$, in modo che $P_{k+N} = P_k + 1$. La rotazione che inizia dopo la posizione $i$, per $0 \leq i < N$, ha le somme parziali $P_k - P_i$ per $i < k \leq i + N$. Sono tutte positive esattamente quando $P_i < P_k$ per $i < k < N$ e $P_i \leq P_j$ per $0 \leq j \leq i$. Quindi $i$ deve essere l'ultimo indice in $\{0, \dots, N - 1\}$ dove $P$ assume il suo valore minimo, ed esiste esattamente un tale indice.
3. Poiché $n$ e $n + 1$ non hanno fattori comuni, una stringa di $n$ simboli $\wedge$ e $n + 1$ simboli $p$ ha $2n + 1$ rotazioni distinte. Quindi le $\binom{2n+1}{n}$ stringhe si dividono in gruppi di $2n + 1$, ciascuno con una sola stringa buona, e $T_n = \frac{1}{2n+1} \binom{2n+1}{n} = \frac{(2n)!}{n! \, (n+1)!} = \frac{1}{n+1} \binom{2n}{n}$.
:::

::: solution exr:plf-iff-parity
1. Modulo 2, $1 - a \equiv 1 + a$ e $(a \leftrightarrow b) \equiv 1 + a + b$. Per una variabile la formula vale con $c = 0$. Per $\neg \psi$ e $(\psi \leftrightarrow \chi)$, la costante cresce di 1 e i conteggi $n_p$ si sommano, quindi la formula si conserva.
2. Senza $\bot$, l'@ex:plf-length mostra che $\leftrightarrow$ occorre $\sum_p n_p - 1$ volte. Se ogni $n_p$ è pari, il valore è $c$ per ogni $v$, e $c \equiv 1 + (\text{numero di } \neg)$, che è 1 esattamente quando $\neg$ occorre un numero pari di volte. Viceversa, sia $\varphi$ una tautologia. L'assegnazione con tutti i valori 0 dà $c \equiv 1$, e cambiare il valore di una variabile $p$ cambia il valore di $n_p$, quindi ogni $n_p$ è pari. Allora $\neg$ occorre un numero pari di volte, come prima.
3. La prima è una tautologia: $p$ e $q$ occorrono due volte ciascuna, e $\neg$ mai. La seconda non lo è, poiché $q$ occorre una volta.
:::

::: solution exr:plf-post
1. $(p \vee p) \to p$ è $\neg (p \vee p) \vee p$, che vale 1 sia per $p = 1$ sia per $p = 0$. Il secondo, il terzo e il quarto assioma valgono perché una disgiunzione è 1 quando una delle sue parti lo è, in qualunque ordine. Per il quinto, il valore 0 richiede $q \to r = 1$, $p \vee q = 1$ e $p \vee r = 0$. Allora $p = r = 0$, quindi $q = 1$, e $q \to r = 0$, una contraddizione.
2. La sostituzione preserva le tautologie per la @prop:plf-substitution. Se $\varphi$ e $\varphi \to \psi$ sono tautologie, allora ogni $v$ soddisfa $\overline{v}(\varphi) = 1$ e $\overline{v}(\varphi \to \psi) = 1$, quindi $\overline{v}(\psi) = 1$. Per induzione sulla lunghezza di una derivazione, ogni teorema è una tautologia.
3. Se $\varphi$ e $\neg \varphi$ fossero entrambi teoremi, entrambi sarebbero tautologie, ma $\overline{v}(\neg \varphi) = 1 - \overline{v}(\varphi)$. La formula $p$ non è una tautologia, quindi non è un teorema.
:::

::: solution exr:plf-frege
1. Per $a \to (b \to a)$, il valore 0 richiede $a = 1$ e $b \to a = 0$, quindi $a = 0$. Per il secondo, il valore 0 richiede $c = 1$ e $a = 0$ da $c \to a = 0$; allora $c \to b = 1$ dà $b = 1$, quindi $c \to (b \to a) = 1 \to 0 = 0$, contro la prima premessa. Per il terzo, il valore 0 richiede $b = 1$, $d = 1$ e $a = 0$, e allora $d \to (b \to a)$ vale 0. Il quarto è il contronominale (@prop:contrapositive), e gli ultimi due sono la doppia negazione.
2. Ogni condizionale pone il proprio conseguente e il proprio antecedente su due righe unite da un tratto, quindi il disegno è l'albero di formazione, e la posizione sulla pagina svolge il ruolo delle parentesi.
3. $\varphi \wedge \psi \equiv \neg (\varphi \to \neg \psi)$, $\varphi \vee \psi \equiv \neg \varphi \to \psi$, $\varphi \leftrightarrow \psi \equiv \neg ((\varphi \to \psi) \to \neg (\psi \to \varphi))$, e $\bot \equiv \neg (p \to p)$. Per induzione sulle formule, con la @prop:plf-replacement a ogni passo, ogni formula è equivalente a una in $\neg$ e $\to$.
:::

::: solution exr:plf-compute-table
1. Le tavole coincidono con l'@exr:plf-tautologies.
2. Il conteggio è $2^{n-1}$ per ogni $n$. Per l'@exr:plf-iff-parity, $\overline{v}(\varphi_n) \equiv (n - 1) + v(p_1) + \dots + v(p_n) \pmod 2$, ed esattamente metà delle $2^n$ assegnazioni dà ogni parità.
3. Il tempo cresce come $n 2^n$: ogni passo di 2 in $n$ lo moltiplica per circa 4. Da $n = 20$ a $n = 40$ il fattore è circa $2 \cdot 2^{20}$, due milioni. Una tavola che richiede un secondo a $n = 20$ richiede circa 24 giorni a $n = 40$.
:::
