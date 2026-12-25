---
title: Soluzioni
source: content/F2-logic/02-boolean-algebras-sat/solutions.md
source_hash: "dcb9a6b3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bool-normal-forms
1. $p \wedge \neg q$ è in entrambe le forme (una clausola per letterale, oppure una congiunzione). $(p \vee q) \wedge \neg r$ è in CNF. $\neg (p \vee q)$ non è in nessuna delle due forme, poiché $\neg$ sta davanti a una disgiunzione. $(p \wedge q) \vee r$ è in DNF.
2. Le righe con valore 1 danno la DNF $(p \wedge q) \vee (\neg p \wedge \neg q)$. Le righe con valore 0 sono $p = 1, q = 0$ e $p = 0, q = 1$, e danno la CNF $(\neg p \vee q) \wedge (p \vee \neg q)$.
3. $3 \cdot 4 = 12$ clausole.
:::

::: answer chk:bool-complete-sets
1. $p \to q \equiv \neg p \vee q \equiv \neg (p \wedge \neg q) = p \uparrow (q \uparrow q)$.
2. No. Per induzione, ogni formula in $\vee$ e $\bot$ ha valore 0 quando ogni variabile ha valore 0, quindi $\neg p$ non ha una formula di questo tipo.
3. No: $0 \to 0 = 1$ ma $1 \to 0 = 0$, benché $(0, 0) \leq (1, 0)$.
:::

::: answer chk:bool-algebras
1. $\{1, 2\} \cap \{1\} = \{1\}$, e $\{1\} \oplus \{1, 2\} = \{2\}$.
2. $a \wedge (a' \vee b) = (a \wedge a') \vee (a \wedge b) = 0 \vee (a \wedge b) = a \wedge b$.
3. Sì, poiché $p \wedge q \models p \vee q$. No, poiché l'assegnazione $p = 1$, $q = 0$ soddisfa $p$ e non $q$.
:::

::: answer chk:bool-atoms
1. Solo 8 e 16, per il @thm:bool-finite-representation: il numero è una potenza di 2.
2. $\{a, c\} = \{a\} \vee \{c\}$.
3. Sì. Mantiene $\cap$, poiché $a \in A \cap C$ esattamente quando $a \in A$ e $a \in C$, e mantiene i complementi, poiché $a \in A'$ esattamente quando $a \notin A$.
:::

::: answer chk:bool-ultrafilters
1. Tre: gli insiemi che contengono $a$, quelli che contengono $b$, e quelli che contengono $c$.
2. È il filtro principale di $\{a, b\}$, quindi è un filtro. Non è un ultrafiltro: non contiene né $\{a\}$ né $\{b, c\}$.
3. Le classi delle formule soddisfatte dall'assegnazione. Contiene l'atomo $[p \wedge \neg q]$.
:::

::: answer chk:bool-sat
1. $\neg p \vee q$, $\neg p \vee \neg q$ e $r$ sono di Horn. $p \vee q$ ha due letterali positivi.
2. Segna $p$, poi $q$. La regola per $s$ richiede $r$, che non viene mai segnato. L'obiettivo $\neg p \vee \neg q$ ha entrambe le variabili segnate, quindi la risposta è «insoddisfacibile».
3. $\neg x \vee a \vee b$, $x \vee \neg a$ e $x \vee \neg b$.
:::

::: answer chk:bool-dpll
1. $\{r, \ \neg q \vee \neg r\}$.
2. Solo $p$: compare solo positivamente, mentre $q$ e $r$ compaiono con entrambi i segni.
3. Ci sono 3 clausole del primo tipo, una per ogni piccione, e 3 coppie di piccioni per ciascuna delle 2 caselle, quindi $3 + 6 = 9$ clausole.
:::

## Esercizi

::: solution exr:bool-normal-forms
1. La tavola ha valore 0 esattamente quando $p = 1$ e $q \wedge r = 0$. DNF: $\neg p \vee (q \wedge r)$. CNF per riscrittura: $\neg p \vee (q \wedge r)$ distribuita dà $(\neg p \vee q) \wedge (\neg p \vee r)$.
2. $\neg (p \to q)$ si riscrive in $p \wedge \neg q$, quindi una DNF è $(p \wedge \neg q) \vee r$ e una CNF è $(p \vee r) \wedge (\neg q \vee r)$.
3. Una CNF è $(\neg p \vee q) \wedge (p \vee \neg q) \wedge \neg r$, e una DNF è $(p \wedge q \wedge \neg r) \vee (\neg p \wedge \neg q \wedge \neg r)$. Il metodo della tavola dà la stessa DNF; dà la CNF con 6 clausole, una per ogni riga con valore 0, che le leggi riducono a queste 3.
:::

::: solution exr:bool-complete-sets
1. $\{\neg, \to\}$ è completo, poiché $\psi \vee \chi \equiv \neg \psi \to \chi$, e $\{\neg, \vee\}$ è completo. $\{\vee, \to\}$ non lo è, per la @prop:bool-monotone-incomplete. $\{\wedge, \bot, \neg\}$ è completo, poiché contiene $\{\neg, \wedge\}$. $\{\leftrightarrow, \bot\}$ non lo è: le sue formule danno funzioni affini per l'@exr:bool-iff-incomplete.
2. Poiché $f$ non è costante 1 e monotona, $f(0, \dots, 0) = 0$. Per ogni $a$ con $f(a) = 1$, sia $\nu_a$ la congiunzione dei $p_i$ con $a_i = 1$; non è vuota, poiché $a \neq (0, \dots, 0)$. Sia $\delta$ la disgiunzione delle $\nu_a$. Se $f(b) = 1$, allora $b$ soddisfa $\nu_b$. Se $b$ soddisfa $\nu_a$, allora $b \geq a$, quindi $f(b) \geq f(a) = 1$. Quindi $\delta$ ha la funzione $f$.
:::

::: solution exr:bool-small-atoms
1. Gli atomi sono $\{1\}$, $\{2\}$, $\{3\}$, $\{4\}$, e $\{1, 3, 4\} = \{1\} \vee \{3\} \vee \{4\}$.
2. L'ordine è la divisibilità, quindi gli atomi sono i divisori che non hanno divisori diversi da 1 e sé stessi: 2, 3 e 5. L'isomorfismo manda un divisore $d$ nell'insieme dei primi in $\{2, 3, 5\}$ che dividono $d$.
3. L'elemento 2 non ha complemento: $\gcd(2, b) = 1$ e $\operatorname{lcm}(2, b) = 12$ richiederebbero $4 \mid b$ e $b$ dispari. Inoltre 12 ha 6 divisori, che non è una potenza di 2.
:::

::: solution exr:bool-cnf-blowup
1. Per induzione su $n$. Per $n = 1$, `product` non è usato, e $p_1 \wedge q_1$ dà 2 clausole. La CNF di $\varphi_n$ è il prodotto della CNF di $\varphi_{n-1}$, con $2^{n-1}$ clausole, e delle 2 clausole $p_n$ e $q_n$, quindi ha $2^n$ clausole.
2. $\neg \psi_n$ è equivalente a $(\neg p_1 \wedge \neg q_1) \vee \dots \vee (\neg p_n \wedge \neg q_n)$, che è $\varphi_n$ con ogni variabile sostituita dalla sua negazione. Se $\delta$ è una DNF per $\psi_n$ con $k$ congiunzioni, le leggi di De Morgan trasformano $\neg \delta$ in una CNF per $\neg \psi_n$ con $k$ clausole. Sostituire $\neg p_i$ a $p_i$ e $\neg q_i$ a $q_i$ e cancellare le doppie negazioni dà una CNF per $\varphi_n$ con $k$ clausole (@prop:plf-substitution). Quindi $k \geq 2^n$.
:::

::: solution exr:bool-iff-incomplete
1. $\neg a = 1 + a$, $(a \leftrightarrow b) = 1 + a + b$ e $\bot = 0$, modulo 2.
2. Le variabili sono affini. Se $\psi$ e $\chi$ hanno funzioni affini $g$ e $h$, allora $\neg \psi$ ha $1 + g$ e $\psi \leftrightarrow \chi$ ha $1 + g + h$, entrambe affini.
3. Se $ab = c_0 + c_1 a + c_2 b$ modulo 2 per ogni $a, b$, allora $a = b = 0$ dà $c_0 = 0$, poi $a = 1, b = 0$ dà $c_1 = 0$, e $a = 0, b = 1$ dà $c_2 = 0$; ma $a = b = 1$ dà $1 = 0$.
:::

::: solution exr:bool-finite-cofinite
1. Se $A$ e $C$ sono finiti, $A \cup C$ è finito. Se $A$ è cofinito, $A \cup C \supseteq A$ è cofinito. Il complemento scambia finiti e cofiniti. Le intersezioni seguono dalle leggi di De Morgan.
2. Un insieme $\{n\}$ ha solo $\varnothing$ e sé stesso al di sotto. Un $A$ non nullo contiene qualche $n$, e allora $\{n\} \leq A$; quindi ogni elemento non nullo sta sopra un atomo, e un insieme con due elementi non è un atomo.
3. I sottoinsiemi finiti di $\mathbb{N}$ formano un insieme numerabile (F1, Capitolo 10), e lo stesso vale per i loro complementi. $B$ è infinito. Se $X$ è finito, $\mathcal{P}(X)$ è finito. Se $X$ è infinito, contiene un sottoinsieme numerabile infinito $N$, e $\mathcal{P}(X) \supseteq \mathcal{P}(N)$ è più che numerabile per il @thm:cantor-power-set.
:::

::: solution exr:bool-ring
$a \oplus 0 = (a \wedge 1) \vee (a' \wedge 0) = a$, e $a \oplus a = (a \wedge a') \vee (a' \wedge a) = 0$. Inoltre $(a \vee b) \wedge (a \wedge b)' = (a \vee b) \wedge (a' \vee b') = (a \wedge b') \vee (b \wedge a')$ dopo aver distribuito e cancellato $a \wedge a'$ e $b \wedge b'$. La somma è commutativa per la sua forma, $\cdot$ è commutativa e associativa, $1 \cdot a = a$, e $aa = a$ è la @prop:bool-laws. Per l'associatività di $\oplus$ e la legge distributiva $a(b \oplus c) = ab \oplus ac$, calcola in un insieme delle parti. Un elemento appartiene ad $A \oplus (C \oplus D)$ esattamente quando appartiene a un numero dispari dei tre insiemi, e lo stesso vale per $(A \oplus C) \oplus D$. Inoltre $A \cap (C \oplus D)$ e $(A \cap C) \oplus (A \cap D)$ contengono entrambi gli elementi di $A$ che appartengono a esattamente uno tra $C$ e $D$. L'opposto di $a$ è $a$ stesso.

Viceversa, in un anello con $aa = a$, $1 + 1 = (1 + 1)^2 = 1 + 1 + 1 + 1$ dà $1 + 1 = 0$, e $(a + b)^2 = a + b$ dà $ab + ba = 0$, quindi $ab = ba$. Allora ogni assioma è un calcolo; per esempio $a \vee a' = a + (1 + a) + a(1 + a) = 1 + a + a = 1$, e $a \wedge a' = a(1 + a) = a + a = 0$.
:::

::: solution exr:bool-dpll-hand
Nessuna clausola è unitaria e nessun letterale è puro. Ramifica su $p$. Con $p$ vera: le clausole diventano $q$, $\neg q \vee r$ e $\neg q \vee \neg r$; la propagazione unitaria pone $q$, poi $r$ e $\neg r$ sono unitarie, e il ramo si chiude. Con $p$ falsa: le clausole diventano $q \vee r$, $\neg q \vee r$ e $\neg r$; la propagazione unitaria pone $r$ falsa, poi $q$ e $\neg q$ sono unitarie, e il ramo si chiude. L'albero ha una radice e due foglie, entrambe chiuse, quindi le clausole sono insoddisfacibili. Il motivo: le regole $p \to q \to r \to p$ rendono i tre valori uguali, la prima clausola esclude tutti 0 e l'ultima esclude tutti 1.
:::

::: solution exr:bool-ultrafilter-char
1. Supponi 2, e sia $a \vee b \in U$ con $a \notin U$. Allora $a' \in U$, quindi $a' \wedge (a \vee b) = a' \wedge b \in U$, e $b \geq a' \wedge b$ appartiene a $U$. Supponi 3. Poiché $a \vee a' = 1 \in U$, $a \in U$ oppure $a' \in U$.
2. Sia $U$ un ultrafiltro di un $B$ finito e $u$ l'intersezione di tutti gli elementi di $U$. Allora $u \in U$, quindi $u \neq 0$, e $U$ è il filtro principale di $u$. Se $0 \neq b < u$, allora $b \notin U$, quindi $b' \in U$ e $u \leq b'$, quindi $b \leq u \wedge b' = 0$. Quindi $u$ è un atomo.
3. Ogni ultrafiltro che contiene $F$ contiene $F$, quindi $F$ è contenuto nell'intersezione. Se $b \notin F$, il filtro generato da $F$ e $b'$ è proprio: altrimenti $u \wedge b' = 0$ per un certo $u \in F$, quindi $u \leq b$ e $b \in F$. Esso è contenuto in un ultrafiltro $U$, e $b \notin U$ poiché $b' \in U$.
:::

::: solution exr:bool-tseitin
Ogni nodo dà al più 4 clausole con al più 3 letterali, e la radice ne aggiunge una, quindi ci sono al massimo $4m + 1$ clausole. Sia $v$ un'assegnazione su $\operatorname{var}(\varphi)$. Le clausole di un nodo $\psi$ dicono $x_\psi \leftrightarrow \psi$ con le parti sostituite dalle loro variabili. Quindi una $w$ che estende $v$ le soddisfa esattamente quando $w(x_\psi)$ è la funzione di verità del connettivo applicato ai valori delle parti. Per induzione sulle sottoformule, dalle foglie verso l'alto, $w$ soddisfa tutte le clausole dei nodi esattamente quando $w(x_\psi) = \overline{v}(\psi)$ per ogni $\psi$. Quindi esiste esattamente una $w$ così, e soddisfa la clausola unitaria $x_\varphi$ esattamente quando $\overline{v}(\varphi) = 1$. Perciò una $v$ che soddisfa $\varphi$ si estende in un unico modo a un'assegnazione che soddisfa $T(\varphi)$, e un'assegnazione così ha come restrizione una $v$ con $\overline{v}(\varphi) = w(x_\varphi) = 1$.
:::

::: solution exr:bool-atomless
Sia $[\varphi] \neq 0$, quindi qualche $v$ soddisfa $\varphi$, e sia $p$ una variabile non in $\varphi$. Cambia il valore di $v$ in $p$ per ottenere $v_1$ con $v_1(p) = 1$ e $v_0$ con $v_0(p) = 0$; entrambe soddisfano $\varphi$ per la @prop:plf-coincidence. Allora $[\varphi \wedge p] \leq [\varphi]$, non è 0 poiché $v_1$ soddisfa $\varphi \wedge p$, e non è $[\varphi]$ poiché $v_0$ soddisfa $\varphi$ e non $\varphi \wedge p$. Quindi $[\varphi]$ non è un atomo.
:::

::: solution exr:bool-2sat
1. Un arco $\overline{\ell_1} \to \ell_2$ deriva dalla clausola $\ell_1 \vee \ell_2$: un'assegnazione che soddisfa la clausola e rende vero $\overline{\ell_1}$ rende vero $\ell_2$. Segui il cammino arco per arco.
2. Un'assegnazione che soddisfa la 2-CNF rende vero $p$ o $\neg p$, e per il punto 1 allora anche l'altra, il che è impossibile.
3. Il grafo ha una simmetria: un arco $\ell \to m$ è accompagnato dall'arco $\overline{m} \to \overline{\ell}$, quindi un cammino da $\ell$ a $m$ dà un cammino da $\overline{m}$ a $\overline{\ell}$. Se per ogni $p$ almeno uno tra $p \leadsto \neg p$ e $\neg p \leadsto p$ non vale, scegli un letterale $\ell$ senza cammino verso $\overline{\ell}$. L'insieme $R$ dei letterali raggiungibili da $\ell$ non contiene una coppia $m, \overline{m}$: i cammini $\ell \leadsto m$ e $\ell \leadsto \overline{m}$ danno $m \leadsto \overline{\ell}$ per simmetria, quindi $\ell \leadsto \overline{\ell}$. Rendi veri i letterali di $R$. Una clausola $m_1 \vee m_2$ con $m_1$ reso falso ha $\overline{m_1} \in R$ e l'arco $\overline{m_1} \to m_2$, quindi $m_2 \in R$ è vero. Elimina le clausole soddisfatte e le variabili dell'insieme; il grafo rimanente è un sottografo con la stessa proprietà, e si ripete.
4. Gli archi includono $\neg p \to q$, $q \to p$ (da $p \vee \neg q$), $p \to \neg q$ (da $\neg p \vee \neg q$) e $\neg q \to \neg p$ (da $\neg p \vee q$). Quindi $p \to \neg q \to \neg p$ e $\neg p \to q \to p$: insoddisfacibile.
:::

::: solution exr:bool-huntington
1. $x = x \wedge (a \vee a') = (x \wedge a) \vee (x \wedge a') = (y \wedge a) \vee (y \wedge a') = y$.
2. $a \wedge x = a \wedge (a \vee (b \vee c)) = a$ per la legge di assorbimento 3 della @prop:bool-laws. E $a \wedge y = (a \wedge (a \vee b)) \vee (a \wedge c) = a \vee (a \wedge c) = a$.
3. $a' \wedge x = (a' \wedge a) \vee (a' \wedge (b \vee c)) = a' \wedge (b \vee c)$. E $a' \wedge (a \vee b) = (a' \wedge a) \vee (a' \wedge b) = a' \wedge b$, quindi $a' \wedge y = (a' \wedge b) \vee (a' \wedge c) = a' \wedge (b \vee c)$. Per il punto 1, $x = y$. La dimostrazione duale dà $a \wedge (b \wedge c) = (a \wedge b) \wedge c$.
:::

::: solution exr:bool-stone-ideals
1. In un anello con $aa = a$, $a \vee b = a \oplus b \oplus ab$, e $b \leq a$ significa $b = ab$. Quindi un ideale contiene $a \vee b$ per $a, b \in I$, e $b = ba$ per $b \leq a \in I$. Viceversa, un insieme con le tre proprietà contiene $ab \leq a$, e $a \oplus b \leq a \vee b$, e $-a = a$.
2. Il complemento inverte $\leq$ e scambia $\vee$ e $\wedge$ (@prop:bool-laws), quindi le tre proprietà di $I$ diventano le tre proprietà di un filtro per $\{a' : a \in I\}$, e $I \neq B$ esattamente quando il filtro è proprio. L'applicazione mantiene $\subseteq$, quindi gli ideali propri massimali corrispondono ai filtri propri massimali.
3. L'applicazione $a \mapsto$ l'insieme degli ideali massimali che non contengono $a$ è un omomorfismo iniettivo nell'insieme delle parti dell'insieme degli ideali massimali.
:::

::: solution exr:bool-shannon
1. La serie passa quando entrambi gli interruttori sono chiusi: $1$ esattamente quando entrambi sono 1, la tavola di $\wedge$. Il parallelo passa quando uno di essi è chiuso: la tavola di $\vee$.
2. Per $x = 1$ il membro di destra è $f(1, y) \vee 0 = f(1, y)$, e per $x = 0$ è $0 \vee f(0, y)$.
3. $(x \wedge y) \vee (x \wedge y') = x \wedge (y \vee y') = x$, e $x \vee (x' \wedge y) = (x \vee x') \wedge (x \vee y) = x \vee y$: due interruttori in parallelo.
:::

::: solution exr:bool-quine
1. Se una congiunzione $\mu$ in una DNF più breve non è un implicante primo, sostituiscila con un implicante più breve $\nu$ formato da alcuni dei suoi letterali. La nuova disgiunzione implica ancora $f$, ed è implicata dalla precedente poiché $\mu \models \nu$, quindi è una DNF di $f$ con meno letterali, una contraddizione.
2. Gli implicanti primi sono $p \wedge q$, $p \wedge r$ e $q \wedge r$: ciascuno forza due 1, e nessun singolo letterale implica la funzione di maggioranza. Una DNF più breve è $(p \wedge q) \vee (p \wedge r) \vee (q \wedge r)$, e nessuna delle tre può essere omessa.
3. Gli implicanti primi sono $p \wedge q$, $\neg p \wedge r$ e $q \wedge r$. Quest'ultimo implica la funzione, poiché $q = r = 1$ dà $q$ per $p = 1$ e $r$ per $p = 0$, e né $q$ né $r$ da soli lo fanno. Non è necessario: $(p \wedge q) \vee (\neg p \wedge r)$ è già una DNF della funzione.
:::

::: solution exr:bool-davis-putnam
1. Se $w$ soddisfa $S$, soddisfa $R$, e per un risolvente di $C$ e $D$, oppure $w(p) = 1$ e $w$ soddisfa $D \setminus \{\neg p\}$, oppure $w(p) = 0$ e $w$ soddisfa $C \setminus \{p\}$. Viceversa, sia $w$ un'assegnazione che soddisfa $R$ e i risolventi. Se $w$ soddisfa $C \setminus \{p\}$ per ogni $C \in S_p$, poni $p$ falso; allora ogni $D \in S_{\neg p}$ è soddisfatta. Altrimenti qualche $C \setminus \{p\}$ è falsa, e ogni risolvente con essa forza $D \setminus \{\neg p\}$ vera per ogni $D \in S_{\neg p}$; poni $p$ vero.
2. $S_p = \{p \vee q\}$ e $S_{\neg p} = \{\neg p \vee r, \ \neg p \vee \neg r\}$. I risolventi sono $q \vee r$ e $q \vee \neg r$, e con $R$ si ottengono cinque clausole in $q, r, s$. Continua con $q$, e così via; l'insieme resta soddisfacibile.
3. Con $k$ clausole in $S_p$ e $k$ in $S_{\neg p}$, la regola produce $k^2$ risolventi da $2k$ clausole. La ramificazione mantiene solo il ramo corrente: ogni $S|_\ell$ non è più grande di $S$, e la profondità della ricorsione è al massimo il numero delle variabili.
:::

::: solution exr:bool-compute-dpll
1. Il test `TestDPLLAgreesWithTable` di examples/F2/sat lo fa; passa.
2. I conteggi sono 1, 3, 11, 47, 239, 1439, 10079 e 80639, come nella @fig:bool-pigeonhole.
3. Su $P_n$ ogni ordine delle ramificazioni dà tempo esponenziale, per il risultato di Haken citato nella @sec:bool-dpll. Su CNF casuali con 213 clausole in 50 variabili, la scelta del letterale cambia il numero di chiamate. Una regola comune prende un letterale che compare più spesso nelle clausole più brevi. I numeri dipendono dagli ingressi casuali.
:::
