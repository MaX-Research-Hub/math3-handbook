---
title: Soluzioni
source: content/F5-computability/04-partial-recursive/solutions.md
source_hash: "51162100"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:murec-minimization
1. I valori sono $0$ in $x = 0$, $1$ in $x = 1$, $3$ in $x = 5$ e $3$ in $x = 9$: il più piccolo $y$ con $y^2 \ge x$ è $\lceil \sqrt{x} \rceil$.
2. In nessun punto. In $x = 0$ il primo valore $f(0, 0)$ non è definito. Per $x \ge 1$ i valori $f(x, 0), \dots, f(x, x - 1)$ sono $1$, e poi la ricerca incontra il valore non definito $f(x, x)$.
3. La ricerca si ferma a qualche $y \le x$, poiché $(x + 1)^2 > x$. Quindi la minimizzazione limitata $\mu y \le x \, [\, (y + 1)^2 > x \,]$ del Capitolo 3 dà lo stesso valore, ed è ricorsiva primitiva.
:::

::: answer chk:murec-partial
1. $\operatorname{proj}^2_1(x, f(x))$ non è definito in nessun punto, perché il suo secondo argomento non lo è mai. La ricorsione $h = \operatorname{Rec}(\operatorname{proj}^1_1, f')$ ha $h(x, 0) = x$, e $h(x, 1) \simeq f'(x, 0, x) \simeq f(x)$ non è definito, quindi $h$ è definita esattamente nei punti $(x, 0)$.
2. $f(x) = x^2 + 1$ è strettamente crescente e ricorsiva primitiva. La ricerca $g(50) = \mu x \, [\, x^2 + 1 \ge 50 \,]$ si ferma a $7$, e $f(7) = 50$. Quindi $50$ è un valore.
3. Una valutazione che non è terminata dopo $b$ chiamate può terminare dopo un numero maggiore di chiamate oppure non terminare mai. Un test che distinguesse i due casi per ogni termine deciderebbe se un calcolo termina, e il Capitolo 6 dimostra che nessun programma lo fa.
:::

::: answer chk:murec-compile
1. Con $k = 1$, $y = 2$ e $v = 3$: (1) $R_3 \leftarrow P(R_1, R_2)$, dove $P$ calcola $\operatorname{proj}^2_2$; (2) $\mathrm{dec}(3, 5)$; (3) $\mathrm{inc}(2)$; (4) vai a 1; (5) $\mathrm{copy}(2, 0)$; (6) $\mathrm{halt}$. Il primo valore $\operatorname{proj}^2_2(x, 0) = 0$ è già $0$, quindi calcola la funzione costante $0$, che è totale.
2. $R_c = R_{k + 1}$ è oltre gli argomenti, quindi contiene $0$ all'avvio dell'esecuzione. Una chiamata viene eseguita in registri nuovi e propri, che vengono azzerati prima, quindi la stessa cosa vale quando si chiama il programma.
3. La chiamata pone $R_v$ al valore di $F$, qualunque fosse il contenuto precedente di $R_v$.
:::

::: answer chk:murec-from-machines
1. Costruendo da destra, $\operatorname{code}(0) = 1$, $\operatorname{code}(0, 0) = 3$, $\operatorname{code}(0, 0, 0) = 1 + \pi(0, 3) = 10$, $\operatorname{code}(0, 0, 0, 0) = 1 + \pi(0, 10) = 66$, e $\operatorname{code}(2, 0, 0, 0, 0) = 1 + \pi(2, 66) = 1 + 2\,346 + 66 = 2\,413$, il secondo codice della figura.
2. Da $(3; 1, 0, 0, 0)$ a $(1; 1, 0, 0, 0)$: l'istruzione $3$ di Add è $\mathrm{dec}(3, 1)$, con $R_3 = 0$, quindi salta a $1$. È l'ultimo caso della dimostrazione, $a$ pari e $v = 0$.
3. La funzione nella ricerca, $\overline{\operatorname{sg}}(\chi_{T_k}(e, x, s))$, è ricorsiva primitiva, quindi è definita per ogni $s$.
:::

::: answer chk:murec-equivalence
1. $\zeta(-3) = 5$ e $\zeta(3) = 6$. Il codice $8$ è pari, quindi corrisponde all'intero $4$.
2. La stringa $121$ ha lunghezza $|z| = 3$. $S(z, 1)$ è il codice dell'ultima lettera, $\operatorname{code}(1) = 2$. $S(z, 2) = \operatorname{code}(2, 1) = 13$, e $S(z, 3) = \operatorname{code}(1, 2, 1) = 119$, il codice dell'intera stringa come sequenza di lettere.
3. Due frecce. La funzione di Ackermann-Péter è ricorsiva totale (@sec:murec-minimization), quindi è calcolabile da un programma a registri per il @thm:murec-recursive-computable, e calcolabile da una macchina di Turing per il @thm:turm-simulates-regm.
:::

::: answer chk:murec-church-turing
1. Il verso «calcolabile implica calcolabile da un algoritmo»: un programma a registri è un algoritmo. L'altro verso confronta la definizione con la nozione informale, e quindi non è dimostrabile.
2. La riga diventa $0\,0\,1\,1\,0\,0\,0$: la cella a sinistra dell'$1$ vede $001$ e diventa $1$, e l'$1$ vede $010$ e resta $1$. La cella a destra vede $100$ e resta $0$, e ogni altra cella vede $000$.
3. Scrivi il programma, o un termine, a partire dalla descrizione, con le macro, le codifiche e le ricerche dei Capitoli da 1 a 4.
:::

::: answer chk:murec-mathlib
1. `Code.id = pair left right` restituisce direttamente `Nat.pair 5 2`, che è il numero $5^2 + 5 + 2 = 32$ nell'accoppiamento di Mathlib.
2. La regola `pair`: $g \circ (f_1, f_2)$ è `comp g (pair f1 f2)`, con $g$ che legge i suoi due argomenti come le due metà di una coppia.
3. Il budget di `evaln` limita anche gli argomenti delle chiamate: `evaln (k + 1) c n` è `none` a meno che `n ≤ k`. Ogni chiamata del passo ha un argomento superiore a $19$: la prima è su `Nat.pair 3 (Nat.pair 0 3)` = $84$, e l'ultima su `Nat.pair 3 (Nat.pair 3 6)` = $1\,524$.
:::

## Esercizi

::: solution exr:murec-total
No. Per $x \le 3$ il valore è $3 - x$. Per $x > 3$ ogni test $x + y = 3$ è definito e falso, quindi la ricerca non si ferma mai: è il primo caso della @fig:murec-search. Il dominio è $\{0, 1, 2, 3\}$.
:::

::: solution exr:murec-sqrt-ten
I test $y^2 \ge 10$ falliscono in $y = 0, 1, 2, 3$, con $y^2 = 0, 1, 4, 9$, e sono soddisfatti in $y = 4$. Quindi il valore è $4 = \lceil \sqrt{10} \rceil$, mentre $\lfloor \sqrt{10} \rfloor = 3$. Le due funzioni coincidono esattamente quando $x$ è un quadrato perfetto.
:::

::: solution exr:murec-half
$f^{-1}(y) = \mu x \, [\, 2x = y \,]$, definita sui numeri pari, con valore $y / 2$. La ricerca della parte 2 è $g(y) = \mu x \, [\, 2x \ge y \,]$. Per $y = 13$ dà $7$ e $2 \cdot 7 = 14 \ne 13$, quindi $13$ non è nell'immagine. Per $y = 14$ dà $7$ e $2 \cdot 7 = 14$, quindi $14$ lo è.
:::

::: solution exr:murec-isqrt
1. Sia $r = \lfloor \sqrt{x} \rfloor$. Allora $(r + 1)^2 > x$, e per $y < r$ si ha $(y + 1)^2 \le r^2 \le x$. Quindi $r$ è il più piccolo $y$ tale che $(y + 1)^2 > x$. Poiché $(x + 1)^2 > x$, il più piccolo $y$ con questa proprietà è al massimo $x$.
2. Per la parte 1, $r(x) = \mu y \le x \, [\, (y + 1)^2 > x \,]$, la minimizzazione limitata della @def:prec-bounded-minimization, di un predicato ricorsivo primitivo con limite $x$. Poiché la ricerca si ferma a qualche $y \le x$, la ricerca limitata trova lo stesso $y$, e $r$ è ricorsiva primitiva per la parte 5 del @thm:prec-closure.
3. $r = \operatorname{Mu}(\operatorname{sq})$ con $\operatorname{sq}(x, y) = (x + 1) \mathbin{\dot -} (y + 1)^2$, che vale $0$ esattamente quando $(y + 1)^2 > x$. Per $x = 10$ i valori di $\operatorname{sq}$ sono $10$, $7$, $2$, $0$ per $y = 0, 1, 2, 3$, quindi $r(10) = 3$. Il valutatore richiede $604$ chiamate (@sec:murec-partial).
:::

::: solution exr:murec-finite-domain
1. Per $x \le 2$, $\operatorname{sg}(x \mathbin{\dot -} 2) = 0$, quindi il test vale $0$ in $y = 0$ e $f(x) = 0$. Per $x \ge 3$ vale $1 + y \ne 0$ per ogni $y$, e la ricerca non si ferma mai. La funzione interna alla ricerca è ricorsiva primitiva, quindi $f$ è ricorsiva parziale.
2. Sia il dominio $\{a_1, \dots, a_n\}$, con valori $b_1, \dots, b_n$. La funzione $g(x) = \sum_{i \le n} b_i \cdot \overline{\operatorname{sg}}(|x - a_i|)$ è ricorsiva primitiva e vale $b_i$ in $a_i$. Il predicato $D(x)$: «$x$ è uno tra $a_1, \dots, a_n$» è ricorsivo primitivo, e $d(x) = \mu y \, [\, \overline{\operatorname{sg}}(\chi_D(x)) + y = 0 \,]$ vale $0$ su $D$ e non è definito altrove. Allora $f(x) \simeq g(x) + d(x)$. Per il dominio vuoto prendi $\mu y \, [\, x + 1 = 0 \,]$.
:::

::: solution exr:murec-composition-domain
$h$ è $x / 2$ sui numeri pari e $q$ è $\sqrt{x}$ sui quadrati perfetti. Per la parte 1 della @prop:murec-composition-partial:

- $h \circ q$ è definita dove $x$ è un quadrato con radice pari, cioè $x = 4m^2$, con valore $m$;
- $q \circ h$ è definita dove $x$ è pari e $x / 2$ è un quadrato, cioè $x = 2m^2$, con valore $m$;
- $\operatorname{zero} \circ h$ vale $0$ sui numeri pari e non è definita sui dispari. Quindi non è la funzione $\operatorname{zero}$, che è totale.
:::

::: solution exr:murec-config-code
L'esecuzione è $(1; 0, 0, 1, 0)$, $(4; 0, 0, 1, 0)$, $(5; 0, 0, 0, 0)$, $(6; 1, 0, 0, 0)$, $(4; 1, 0, 0, 0)$, $(7; 1, 0, 0, 0)$, con $5 = 3 \cdot 0 + 3 \cdot 1 + 2$ passi, come afferma la @prop:rgm-add. Il primo codice è $\operatorname{code}(1, 0, 0, 1, 0) = 32\,639$, e quello di arresto è $\operatorname{code}(7, 1, 0, 0, 0) = 3\,648$. $U$ legge $R_0 = 1$ nell'ultima configurazione. Le ultime due configurazioni, con codici $3\,399$ e $3\,648$, sono anche le ultime due dell'esecuzione su $1, 0$.
:::

::: solution exr:murec-goldbach
1. $G(n)$ è $n \ge 2 \wedge \neg \exists p \le 2n \, \exists q \le 2n \, [\, p \text{ primo} \wedge q \text{ primo} \wedge p + q = 2n \,]$. I primi formano un predicato ricorsivo primitivo (@prop:prec-nth-prime) e i quantificatori limitati mantengono la classe (@thm:prec-closure).
2. $\gamma'$ è definito mediante una ricerca $\mu$ su un predicato ricorsivo primitivo, quindi è ricorsiva parziale. $\gamma'(x)$ è definita esattamente quando esiste un controesempio $n \ge x$. Quindi il dominio è vuoto quando non esiste alcun controesempio, è $\{0, 1, \dots, n_{\max}\}$ quando il controesempio più grande è $n_{\max}$, ed è tutto $\mathbb{N}$ quando i controesempi sono infiniti.
3. Eseguire la ricerca trova un controesempio se ce n'è uno, ma nessuna parte finita dell'esecuzione mostra che non ne esiste nessuno: finché la ricerca è in corso, nulla indica se terminerà. Scrivere $\gamma'$ come termine trasforma la domanda in «il dominio di questa funzione è vuoto?» e il Capitolo 7 mostra, per il teorema di Rice, che nessun programma risponde a questa domanda per ogni funzione ricorsiva parziale. Quindi la definizione non fornisce un metodo. (La congettura è una domanda con una risposta fissa, quindi uno dei due programmi che stampano «sì» e «no» ha ragione; il problema è che nessuno sa quale.)
:::

::: solution exr:murec-integers
1. $\zeta(-2) = 3$, $\zeta(3) = 6$ e $\zeta(-6) = 11$. I codici $3$ e $6$ sono gli interi $-2$ e $3$, il cui prodotto è $-6$, con codice $11$.
2. Sia $a(z) = \operatorname{quot}(z + \operatorname{rem}(z, 2), 2)$ il valore assoluto e $n(z) = \operatorname{rem}(z, 2)$ il segno, $1$ per un intero negativo. Il prodotto degli interi con codici $z$ e $w$ ha valore assoluto $p = a(z) \, a(w)$, ed è negativo quando $n(z) \ne n(w)$ e $p > 0$. Quindi il suo codice è $2p \mathbin{\dot -} 1$ in tal caso e $2p$ negli altri, una definizione per casi a partire da funzioni ricorsive primitive.
:::

::: solution exr:murec-rule110
1. Sia $n = \operatorname{lh}(z)$ e $w_i = \operatorname{entry}(z, i)$, che vale $0$ per $i = 0$ e $i = n + 1$, così i bordi sono gestiti. Il nuovo valore della cella $i$ è $\operatorname{new}(z, i) = \rho(w_{i - 1}, w_i, w_{i + 1})$, dove $\rho$ è la tabella della regola 110, una definizione per otto casi. Sia $N(z, 0) = 0$ e $N(z, j + 1) = \operatorname{cons}(\operatorname{new}(z, n \mathbin{\dot -} j), N(z, j))$; allora $N(z, j)$ codifica le ultime $j$ nuove celle, e il passo è $N(z, \operatorname{lh}(z))$, ricorsiva primitiva per la @prop:prec-coding.
2. $R(z, 0) = z$ e $R(z, t + 1) = \operatorname{step}(R(z, t))$, una ricorsione primitiva.
3. La funzione $\operatorname{step}(e, c)$ della parte 2 del @thm:murec-step-primitive. Iterarla, come nella parte 2 qui, è ciò che il predicato $T$ verifica.
:::

::: solution exr:murec-compile-registers
1. Le righe del programma per $\operatorname{Mu}(f)$ scrivono solo su $R_{k + 1}$ e $R_{k + 2}$, per la chiamata e per $\mathrm{dec}$ e $\mathrm{inc}$, e su $R_0$ per la copia finale. Una chiamata modifica solo la sua destinazione, e una copia solo la sua destinazione, poiché ripristina la sua sorgente. Il programma per $\operatorname{Rec}(f, g)$ scrive su $R_{k + 2}$ per le chiamate, su $R_k$ per $\mathrm{dec}(k, 6)$, su $R_{k + 1}$ per $\mathrm{inc}$, e su $R_0$.
2. Con i registri nuovi dopo $R_2$, $z = R_3$ e $t = R_4$, e il terzo argomento $9$ finisce in $z$. Il blocco di copia dell'@alg:rgm-expand azzera $R_0$ e sposta un'unità da $R_2$ in $R_0$ e $t$. Il suo salto indietro, $\mathrm{dec}(z, \cdot)$, dovrebbe sempre saltare, ma $R_3 = 9$, quindi si limita a diminuire $R_3$ e prosegue. Il programma si ferma dopo $8$ passi con $R_0 = 1$ al posto di $7$. Con i registri nuovi dopo $R_3$, $z = R_4$ è vuoto, e il programma restituisce $7$ dopo $52$ passi. Il test `TestExpandK` del pacchetto `mu` esegue entrambi.
:::

::: solution exr:murec-step-clear
Il numero $a$ di un'istruzione viene decodificato per casi: $\mathrm{halt}$ per $a = 0$, $\mathrm{inc}(\operatorname{quot}(a \mathbin{\dot -} 1, 3))$ per $\operatorname{rem}(a, 3) = 1$, $\mathrm{zero}(\operatorname{quot}(a \mathbin{\dot -} 2, 3))$ per $\operatorname{rem}(a, 3) = 2$, e $\mathrm{dec}$ con $(r, j) = \pi^{-1}(\operatorname{quot}(a \mathbin{\dot -} 3, 3))$ per $\operatorname{rem}(a, 3) = 0$ e $a \ge 3$. Ogni numero è il numero di esattamente un'istruzione, quindi i programmi sono ancora numerati dai codici delle liste. Il registro e la destinazione sono funzioni ricorsive primitive di $a$, e $\operatorname{init}_k$, $\operatorname{Halt}$ e i casi di $\operatorname{step}$ sono come nella dimostrazione del @thm:murec-step-primitive, con un caso in più: per $\mathrm{zero}(r)$, $\operatorname{set}(\operatorname{set}(c, r + 2, 0), 1, \ell + 1)$. La dimostrazione del @thm:murec-normal-form usa solo il @thm:murec-step-primitive, quindi vale invariata per la nuova macchina.
:::

::: solution exr:murec-graph
1. Per la definizione di $T$, qualche $s$ soddisfa $T(e, x, s)$ esattamente quando l'esecuzione di $P_e$ su $x$ termina, cioè quando $\varphi_e(x)$ è definita.
2. Se $\varphi_e(x) = y$, il codice $s$ dell'esecuzione soddisfa $T(e, x, s)$, e $U(s)$ è il contenuto di $R_0$ alla fine, che è $y$. Se $T(e, x, s)$ e $U(s) = y$, allora $s$ codifica l'esecuzione che termina, e $\varphi_e(x) = U(s) = y$.
:::

::: solution exr:murec-pair-search
Fissa $e$ con $f = \varphi^{(k)}_e$, e sia
$$ g(x, z) = \overline{\operatorname{sg}}\bigl(\chi\bigl(T_k(e, x, \pi_2(z)) \wedge U(\pi_2(z)) = \pi_1(z)\bigr)\bigr), $$
una funzione ricorsiva primitiva. Se l'esecuzione termina, con codice $s$, allora esattamente un $z$ ha $g(x, z) = 0$, cioè $z = \pi(f(x), s)$, poiché $s$ è unico e $U(s) = f(x)$. La ricerca lo trova, e $\pi_1(z) = f(x)$. Se l'esecuzione non termina, nessun $z$ passa il test, ed entrambi i membri non sono definiti.
:::

::: solution exr:murec-kleene1936
1. Kleene dimostra che ogni funzione ricorsiva generale può essere scritta come $\psi(\varepsilon y \, [\, R(x, y) \,])$, con $\psi$ ricorsiva primitiva e $R$ una relazione ricorsiva primitiva, dove $\varepsilon y$ è il suo simbolo per il più piccolo $y$ [@kleene1936]. La sua relazione è costruita per la funzione data, a partire dal suo sistema di equazioni. Un predicato con l'indice come argomento, uniforme nella funzione come $T_k$, è comparso nei suoi lavori successivi, e la sua forma definitiva è in [@kleene1952]. Il nostro $T_k$ riguarda le esecuzioni di programmi a registri, e il suo indice $e$ è il numero di un programma.
2. Una derivazione di un'equazione $f(\bar{x}) = \bar{y}$ dal sistema di equazioni, mediante le regole di sostituzione e rimpiazzamento di Herbrand e Gödel [@godel1934], codificata da un numero di Gödel. Verificare che un numero codifichi una tale derivazione è una funzione ricorsiva primitiva, come verificare un'esecuzione qui, e il valore si legge dall'ultima equazione, come $U$ legge $R_0$.
:::

::: solution exr:murec-gandy1980
1. In sintesi, uno stato della macchina è una struttura finita costruita con un numero finito di parti etichettate, e le parti sono annidate a una profondità limitata. Uno stato è determinato dalle sue parti di dimensione limitata e dal modo in cui si combinano. Lo stato successivo di ogni regione di dimensione limitata dipende solo da un intorno limitato di essa nello stato attuale [@gandy1980]. Un automa cellulare su righe finite ha queste proprietà. Uno stato è una riga finita di celle etichettate, di profondità uno, ed è determinato dalle sue finestre di tre celle. Il nuovo valore di una cella dipende solo dalle tre celle attorno ad essa.
2. Viola il principio di causalità locale, e con esso il limite sulle parti da cui un passo può dipendere. La dimostrazione di Gandy calcola lo stato successivo a partire da un numero finito di aggiornamenti locali, ciascuno dato da una tabella finita, e quindi è una funzione calcolabile sui codici. Senza il limite, un passo della macchina potrebbe dipendere dall'intero stato non limitato in un modo che nessuna tabella finita descrive, e la dimostrazione non dice nulla. Il teorema non dice allora se la macchina calcoli più di una macchina di Turing.
:::

::: solution exr:murec-compute
1. Il test `TestSizes` stampa la tabella della @sec:murec-to-machines, e `TestCompile` verifica i programmi compilati rispetto a `Eval` per argomenti piccoli.
2. Le chiamate sono $21$, $21$ e $604$ per $\operatorname{mult}$, $\dot -$ e $\lfloor \sqrt{\cdot} \rfloor$. Il rapporto tra passi e chiamate è circa $116$, $76$ e $210$, quindi non è fisso. Ogni chiamata del programma compilato azzera e copia i registri a ogni livello del termine, e più profondo è l'annidamento, più ogni chiamata costa.
3. $1\,490$ chiamate: con $1\,489$ il valutatore riporta «non definito finora». Il test `TestSizes` trova questo numero.
:::

::: solution exr:murec-lean
```lean
example : Computable (fun n : ℕ => n * n + 1) :=
  (Primrec.succ.comp (Primrec.nat_mul.comp Primrec.id Primrec.id)).to_comp
```

`Primrec.nat_mul` è `Primrec₂ (· * ·)`, e la sua `comp` con `Primrec.id` due volte dà `Primrec (fun n => n * n)`. Comporre con `Primrec.succ` dà `n * n + 1`, che Lean legge come `Nat.succ (n * n)`, e `Primrec.to_comp` trasforma una funzione ricorsiva primitiva in una calcolabile. `Nat.rfind_spec` e `Nat.rfind_min` sono le due metà della @def:murec-minimization: il valore supera il test, e nessun numero più piccolo lo supera. `Nat.Partrec.Code.exists_code` afferma che le funzioni ricorsive parziali sono quelle date da un codice, il che corrisponde all'enunciato dopo la @def:murec-partial-recursive secondo cui una funzione è ricorsiva parziale esattamente quando qualche termine la denota.
:::
