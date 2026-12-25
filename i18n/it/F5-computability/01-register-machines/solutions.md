---
title: Soluzioni
source: content/F5-computability/01-register-machines/solutions.md
source_hash: "e5d5def5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rgm-algorithms
1. Le coppie sono $(105, 45)$, $(45, 15)$ e $(15, 0)$, quindi $\gcd(105, 45) = 15$.
2. Una formula della logica del primo ordine ha infinite interpretazioni e la maggior parte di esse ha domini infiniti. Perciò la regola non agisce su dati finiti e non ha un numero finito di passi.
3. La ricerca trova una derivazione quando la formula è valida. Quando non lo è, la ricerca prosegue all'infinito e a nessun passo si apprende che si può terminare con la risposta no.
:::

::: answer chk:rgm-machines
1. La traccia è $(1; 0, 1, 1)$, $(2; 0, 0, 1)$, $(3; 1, 0, 1)$, $(1; 1, 0, 1)$, $(4; 1, 0, 1)$, $(5; 1, 0, 0)$, $(6; 2, 0, 0)$, $(4; 2, 0, 0)$, $(7; 2, 0, 0)$. Servono $8 = 3 + 3 + 2$ passi.
2. Il primo programma va $(1; 0, 0)$, $(2; 0, 1)$, $(3; 0, 0)$ e si ferma dopo $2$ passi con $0$ in $R_0$. Il secondo va $(1; 0, 0)$, $(2; 1, 0)$, $(3; 0, 0)$; il numero $3$ non è il numero di un'istruzione, quindi si ferma dopo $2$ passi con $0$.
3. $c_0 = (1; 0, 5)$ e $c_1 = (1; 0, 5)$, quindi $c_0$ ritorna dopo un passo.
:::

::: answer chk:rgm-computable
1. Con un argomento calcola la funzione che vale $0$ in $0$ e non è definita altrove: per $x > 0$ l'esecuzione raggiunge l'istruzione 2 con $R_2 = 0$ e $\mathrm{dec}(2, 2)$ salta a sé stessa. Con due argomenti vale $0$ in ogni $(0, y)$ e in ogni $(x, y)$ con $x > 0$ e $y > 0$, e non è definito in ogni $(x, 0)$ con $x > 0$. Quando $y > 0$, l'istruzione 2 diminuisce $R_2$ e passa all'istruzione 3, che non esiste, quindi l'esecuzione si ferma dopo $2$ passi con $0$. Quando $y = 0$, l'istruzione 2 salta a sé stessa.
2. In $(0, y)$ serve $1$ passo. In $(x, 0)$ ne servono $3x + 1$ passi.
3. $x \mapsto x \mathbin{\dot -} 1$ è totale. $(x, y) \mapsto \lfloor x / y \rfloor$ non è definito in $(x, 0)$, quindi non è totale su $\mathbb{N}^2$, ed è totale su $\mathbb{N} \times \{ 1, 2, 3, \dots \}$.
:::

::: answer chk:rgm-macros
1. Il programma nomina $R_1$, quindi $z = R_2$ e lo sviluppo è $1\ \mathrm{dec}(1, 3)$, $2\ \mathrm{dec}(2, 1)$, $3\ \mathrm{inc}(1)$, $4\ \mathrm{halt}$. Usa $R_1$ e $R_2$; il registro di lavoro $t$ non serve.
2. Spostare $R_r$ in $R_s$ svuota $R_r$, e la copia deve conservarlo. Con $t$, ogni unità va sia in $R_s$ sia in $R_t$, e poi $R_t$ viene spostata di nuovo in $R_r$. Senza una seconda copia, il programma non può ripristinare $R_r$ e nello stesso tempo conservare $R_s$.
3. Una riga di chiamata può essere eseguita più volte, come la riga 3 del programma per $\pi$ nel @thm:rgm-pairing-computable. Ogni esecuzione della sottoprogrammi lascia numeri in $u_0, \dots, u_q$, e l'esecuzione successiva si aspetta $0$ in ogni registro tranne che nell'ingresso.
:::

::: answer chk:rgm-coding
1. $\pi(4, 0) = T(4) = 10$ e $\pi(0, 4) = T(4) + 4 = 14$. Poiché $T(5) = 15 \le 20 < 21 = T(6)$, la diagonale è $5$, $n = 5$ e $m = 0$, quindi $20 = \pi(0, 5)$.
2. $3 - 1 = 2 = \pi(0, 1)$ e $1 - 1 = 0$ è il codice della sequenza vuota, quindi $3$ è il codice di $(0, 0)$. $5 - 1 = 4 = \pi(1, 1)$, quindi $5$ è il codice di $(1, 0)$.
3. I codici sono $1, 2, 3, 4, 5, 6, 7$. L'ultima cifra di $13$ è $((13 - 1) \bmod 2) + 1 = 1$ e il resto ha codice $6$, che è $22$. Quindi $13$ è il codice di $221$ e infatti $2 \cdot 4 + 2 \cdot 2 + 1 = 13$.
:::

::: answer chk:rgm-decidable
1. Entrambi sono decidibili. Il programma vuoto calcola la costante $0$, l'indicatrice dell'insieme vuoto, e $\mathrm{inc}(0)$ calcola la costante $1$, l'indicatrice di $\mathbb{N}$.
2. L'insieme $\{ 1, 2, 3, \dots \}$ è infinito, con complementare finito $\{ 0 \}$. I numeri pari sono infiniti, con complementare infinito dato dai numeri dispari.
3. No: i suoi valori sono $5$ e $0$, non $1$ e $0$, quindi non calcola $\chi$ dei primi. Ma i primi sono decidibili: il programma con macro $R_1 \leftarrow P(R_1)$ seguito dal programma $P_{24}$ della @sec:rgm-counting, che manda $5$ in $1$ e $0$ in $0$, calcola la loro indicatrice.
:::

::: answer chk:rgm-counting
1. $3 = 2 \cdot 1 + 1$ è $\mathrm{inc}(1)$. $4 = 2 \cdot 1 + 2$ e $1 = \pi(1, 0)$, quindi $4$ è $\mathrm{dec}(1, 0)$. $8 = 2 \cdot 3 + 2$ e $3 = \pi(2, 0)$, quindi $8$ è $\mathrm{dec}(2, 0)$.
2. $3 - 1 = 2 = \pi(0, 1)$, quindi $P_3$ è $\mathrm{halt}, \mathrm{halt}$. $4 - 1 = 3 = \pi(2, 0)$ e $\#2$ è $\mathrm{dec}(0, 0)$, quindi $P_4$ è $\mathrm{dec}(0, 0)$, che salta subito a $0$. Entrambi calcolano la costante $0$.
3. Sia $f(e) \simeq \varphi_e(e) + 1$. Dove $\varphi_e(e)$ è definito, $f(e) \neq \varphi_e(e)$. Dove non è definito, anche $f(e)$ non è definito, quindi $f$ e $\varphi_e$ coincidono in $e$ e l'argomento non produce differenza. Quindi $f$ non è definito esattamente negli $e$ con $\varphi_e(e) \uparrow$. Il Capitolo 6 mostra che $f$ è calcolabile.
:::

## Esercizi

::: solution exr:rgm-add-trace
L'esecuzione richiede $20 = 3 \cdot 2 + 3 \cdot 4 + 2$ passi e si ferma con $6$ in $R_0$.

| $t$ | $\ell$ | $R_0$ | $R_1$ | $R_2$ | $t$ | $\ell$ | $R_0$ | $R_1$ | $R_2$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 1 | 0 | 2 | 4 | 11 | 5 | 3 | 0 | 2 |
| 1 | 2 | 0 | 1 | 4 | 12 | 6 | 4 | 0 | 2 |
| 2 | 3 | 1 | 1 | 4 | 13 | 4 | 4 | 0 | 2 |
| 3 | 1 | 1 | 1 | 4 | 14 | 5 | 4 | 0 | 1 |
| 4 | 2 | 1 | 0 | 4 | 15 | 6 | 5 | 0 | 1 |
| 5 | 3 | 2 | 0 | 4 | 16 | 4 | 5 | 0 | 1 |
| 6 | 1 | 2 | 0 | 4 | 17 | 5 | 5 | 0 | 0 |
| 7 | 4 | 2 | 0 | 4 | 18 | 6 | 6 | 0 | 0 |
| 8 | 5 | 2 | 0 | 3 | 19 | 4 | 6 | 0 | 0 |
| 9 | 6 | 3 | 0 | 3 | 20 | 7 | 6 | 0 | 0 |
| 10 | 4 | 3 | 0 | 3 | | | | | |

$R_3$ resta $0$ per tutto il tempo.
:::

::: solution exr:rgm-double
Il programma
$$ 1\ \mathrm{dec}(1, 5), \quad 2\ \mathrm{inc}(0), \quad 3\ \mathrm{inc}(0), \quad 4\ \mathrm{dec}(2, 1), \quad 5\ \mathrm{halt} $$
aggiunge $2$ a $R_0$ per ogni unità di $R_1$. Da $(1; a, b, 0)$ con $b > 0$, quattro passi portano a $(1; a + 2, b - 1, 0)$. Per induzione su $j$, dopo $4j$ passi la configurazione è $(1; 2j, x - j, 0)$ per $j \le x$. Dopo $4x$ passi è $(1; 2x, 0, 0)$ e un passo supplementare salta a $5$. Quindi l'esecuzione richiede $4x + 1$ passi; su $3$ richiede $13$.
:::

::: solution exr:rgm-empty-program
Sì: la @def:rgm-program consente $n = 0$. La prima configurazione $(1; 0, x)$ ha $\ell = 1$, che non è uno dei numeri $1, \dots, n$ di una lista vuota. Quindi è in arresto, e l'esecuzione si ferma dopo $0$ passi con $0$ in $R_0$. Il programma vuoto calcola la funzione costante $0$. Lo fanno anche $\mathrm{halt}$ e $\mathrm{dec}(0, 0)$, che sono $P_1$ e $P_4$.
:::

::: solution exr:rgm-monus-max-even
1. Il programma Monus è
$$ 1\ \mathrm{dec}(2, 4), \quad 2\ \mathrm{dec}(1, 7), \quad 3\ \mathrm{dec}(3, 1), \quad 4\ \mathrm{dec}(1, 7), \quad 5\ \mathrm{inc}(0), \quad 6\ \mathrm{dec}(3, 4), \quad 7\ \mathrm{halt}. $$
Le istruzioni da 1 a 3 sottraggono un'unità da $R_1$ per ogni unità di $R_2$ e si fermano con $0$ quando $R_1$ si esaurisce per prima, cioè quando $x \le y$. Poi le istruzioni da 4 a 6 spostano il resto $x - y$ di $R_1$ in $R_0$.
2. Il programma Max è
$$ \begin{array}{llcllcll} 1 & \mathrm{dec}(1, 5) & \quad & 5 & \mathrm{dec}(2, 11) & \quad & 9 & \mathrm{inc}(0) \\ 2 & \mathrm{inc}(0) & & 6 & \mathrm{inc}(0) & & 10 & \mathrm{dec}(3, 8) \\ 3 & \mathrm{dec}(2, 8) & & 7 & \mathrm{dec}(3, 5) & & 11 & \mathrm{halt} \\ 4 & \mathrm{dec}(3, 1) & & & & & & \end{array} $$
Le istruzioni da 1 a 4 sottraggono un'unità sia da $R_1$ sia da $R_2$ e aggiungono uno a $R_0$, fintanto che entrambi contengono unità. Se $R_1$ si esaurisce per prima, le istruzioni da 5 a 7 spostano il resto di $R_2$ in $R_0$, che termina con $y$. Se $R_2$ si esaurisce per prima, all'istruzione 3, l'unità già sottratta da $R_1$ è già stata contata, e le istruzioni da 8 a 10 spostano il resto di $R_1$ in $R_0$, che termina con $x$. Con $2, 5$ si ferma dopo $19$ passi con $5$.
3. Il programma IsEven è
$$ 1\ \mathrm{inc}(0), \quad 2\ \mathrm{dec}(1, 7), \quad 3\ \mathrm{dec}(0, 5), \quad 4\ \mathrm{dec}(2, 2), \quad 5\ \mathrm{inc}(0), \quad 6\ \mathrm{dec}(2, 2), \quad 7\ \mathrm{halt}. $$
$R_0$ parte da $1$. Per ogni unità di $R_1$, l'istruzione 3 abbassa $R_0$ da $1$ a $0$, oppure trova $0$ e salta a 5, che lo riporta a $1$. Quindi $R_0$ termina con $1$ quando $x$ è pari e con $0$ quando $x$ è dispari.
:::

::: solution exr:rgm-codes
1. Per potenze di primi, $2^{2} \cdot 3^{1} \cdot 5^{3} = 1500$. Per accoppiamento, $\operatorname{code}(2) = 1 + \pi(2, 0) = 4$, $\operatorname{code}(0, 2) = 1 + \pi(0, 4) = 15$ e $\operatorname{code}(1, 0, 2) = 1 + \pi(1, 15) = 1 + T(16) + 15 = 152$.
2. $3$ è il codice di $(0, 0)$ e $5$ quello di $(1, 0)$, come nel @chk:rgm-coding. Per $20$: $19 = T(5) + 4 = \pi(1, 4)$, e $4$ è il codice di $(2)$, quindi $20$ è il codice di $(1, 2)$.
3. Il codice di una successione di lunghezza $k$ è divisibile per $p_1, \dots, p_k$ e per nessun altro primo. Il numero $10 = 2 \cdot 5$ è divisibile per $p_3 = 5$ ma non per $p_2 = 3$.
:::

::: solution exr:rgm-squares
Il numero $x$ è un quadrato esattamente quando $y \cdot y = x$ per un certo $y \le x$, poiché $y \le y^2$ per ogni $y$. Un programma con macro mette $y = 0$ in un registro e ripete: calcola $w = y \cdot y$ con una chiamata di Mult; se $w = x$, si ferma con $1$; se $y = x$, si ferma con $0$; altrimenti aggiunge $1$ a $y$. Il test $w = x$ vale esattamente quando $(w \mathbin{\dot -} x) + (x \mathbin{\dot -} w) = 0$, calcolato con chiamate di Monus e Add e verificato con $\mathrm{dec}$. Il ciclo viene eseguito al massimo $x + 1$ volte e ogni chiamata si ferma poiché Mult, Monus e Add sono totali, quindi il programma si ferma su ogni ingresso con $\chi(x)$, dove $\chi$ è l'indicatore dei quadrati.
:::

::: solution exr:rgm-halts-even
Il programma HaltsIfEven della @sec:rgm-decidable sottrae $2$ da $R_1$ a ogni giro, si ferma quando $R_1$ vale $0$ all'istruzione 1 e salta al ciclo $5\ \mathrm{dec}(2, 5)$ quando $R_1$ si esaurisce all'istruzione 2. Per i multipli di $3$:
$$ 1\ \mathrm{dec}(1, 5), \quad 2\ \mathrm{dec}(1, 6), \quad 3\ \mathrm{dec}(1, 6), \quad 4\ \mathrm{dec}(2, 1), \quad 5\ \mathrm{halt}, \quad 6\ \mathrm{dec}(2, 6). $$
Ogni giro sottrae $3$ da $R_1$. L'esecuzione si ferma quando $R_1$ vale $0$ all'inizio di un giro, e fa un ciclo al punto 6 quando $R_1$ si esaurisce durante un giro, cioè quando $x$ non è un multiplo di $3$.
:::

::: solution exr:rgm-bounded
1. Una configurazione dell'esecuzione che non è in arresto ha $\ell \in \{ 1, \dots, n \}$ e registri in $\{ 0, \dots, B \}$, quindi ce ne sono al massimo $N = n(B + 1)^{m + 1}$. Se nessuna di $c_0, \dots, c_N$ è in arresto, queste $N + 1$ configurazioni assumono al massimo $N$ valori, quindi due di esse sono uguali.
2. Senza $\mathrm{inc}$, nessun registro supera mai il suo valore iniziale, quindi la parte 1 si applica con $B$ pari all'ingresso massimo.
3. Il programma $1\ \mathrm{inc}(0)$, $2\ \mathrm{dec}(1, 1)$ sull'ingresso $0$: l'istruzione 2 salta sempre a 1, e $R_0$ cresce di $1$ ogni due passi. Quindi l'esecuzione non si ferma mai, e due diverse configurazioni sono uguali. Div su $x, 0$ è un altro esempio.
:::

::: solution exr:rgm-padding
Sia $P = P_e$ un programma con $n$ istruzioni. Trasforma ogni salto $\mathrm{dec}(r, k)$ con $k \notin \{ 1, \dots, n \}$ in $\mathrm{dec}(r, n + 1)$ e aggiungi in fondo $j + 1$ istruzioni $\mathrm{halt}$, per $j = 0, 1, 2, \dots$. Ciascun nuovo programma ha le stesse esecuzioni di $P$ sui registri, passo dopo passo, con una sola differenza. Dove $P$ si ferma per un salto fuori intervallo o per esecuzione oltre l'istruzione $n$, il nuovo programma raggiunge l'istruzione $n + 1$, che è $\mathrm{halt}$. Quindi calcola $\varphi_e$. I programmi relativi a valori diversi di $j$ hanno lunghezze diverse, quindi per la @prop:rgm-numbering hanno numeri diversi.
:::

::: solution exr:rgm-pairing-proof
Per il programma per $\pi$: le righe 1 e 2 danno $R_0 = n$ e $R_3 = d = m + n$. Affermazione: ogni volta che l'esecuzione raggiunge la riga 3 con $R_3 = j$, si ha $R_0 = n + T(d) - T(j)$. Questo vale per $j = d$. La riga 3 aggiunge $j$, ottenendo $n + T(d) - T(j - 1)$ quando $j \ge 1$. Se $j \ge 1$, la riga 4 abbassa $R_3$ a $j - 1$ e la riga 5 torna alla riga 3, e l'affermazione vale per $j - 1$. Se $j = 0$, la riga 3 aggiunge $0$ e la riga 4 salta alla riga 6. Allora $R_0 = n + T(d) - T(0) = \pi(m, n)$. L'esecuzione raggiunge $j = 0$ dopo $d$ cicli, quindi si ferma.

Per UnpairFst, affermiamo: dopo $i \le z$ cicli di istruzioni da 1 a 8, l'esecuzione si trova all'istruzione 1 con $R_1 = z - i$, $(R_0, R_2) = (\pi_1(i), \pi_2(i))$ e $R_3 = 0$. Ciò vale per $i = 0$, poiché $\pi(0, 0) = 0$. Nel ciclo $i + 1$, l'istruzione 1 diminuisce $R_1$. Se $R_0 = m > 0$, le istruzioni da 2 a 4 producono $(m - 1, n + 1)$. Se $R_0 = 0$, l'istruzione 2 salta a 5, che produce $R_2 = n + 1$, e le istruzioni da 6 a 8 spostano $R_2$ in $R_0$ e saltano a 1 quando $R_2 = 0$, producendo $(n + 1, 0)$. In entrambi i casi la nuova coppia è $\operatorname{next}(\pi_1(i), \pi_2(i))$, che è la coppia con numero $i + 1$. Dopo $z$ cicli, l'istruzione 1 trova $R_1 = 0$ e salta a 9.
:::

::: solution exr:rgm-sequence-proof
Le parti 1 e 2 sono dimostrate nel testo. Per la parte 3 il programma per $\operatorname{entry}$, con $z$ in $R_1$ e $i$ in $R_2$, è
$$ \begin{array}{llcll} 1 & \mathrm{dec}(1, 8) & \quad & 5 & R_1 \leftarrow \mathrm{UnpairSnd}(R_1) \\ 2 & \mathrm{dec}(2, 8) & & 6 & \mathrm{goto}\ 1 \\ 3 & \mathrm{dec}(2, 7) & & 7 & R_0 \leftarrow \mathrm{UnpairFst}(R_1) \\ 4 & \mathrm{inc}(2) & & 8 & \mathrm{halt} \end{array} $$
Affermazione: ogni volta che l'esecuzione raggiunge la riga 1, per un certo $j \ge 1$ il registro $R_1$ contiene il codice di $(a_j, \dots, a_k)$, $R_2 = i - j + 1$ e $R_0 = 0$. Se $R_1 = 0$, la sequenza si è esaurita prima dell'ingresso $i$, e la riga 1 si ferma con $0$. Altrimenti la riga 1 lascia $\pi(a_j, \operatorname{code}(a_{j + 1}, \dots))$ in $R_1$. Se $R_2 = 0$, il che accade solo quando $i = 0$, la riga 2 si ferma con $0$. Se $R_2 = 1$, quindi $j = i$, la riga 3 salta a 7, che mette $a_j = a_i$ in $R_0$. Se $R_2 \ge 2$, le righe da 2 a 4 decrementano $R_2$ di uno, e la riga 5 sostituisce $R_1$ con il codice di $(a_{j + 1}, \dots, a_k)$, quindi l'affermazione vale per $j + 1$. Ogni ciclo decrementa $R_1$, poiché $\pi_2(z - 1) < z$, quindi l'esecuzione si ferma.
:::

::: solution exr:rgm-closure-proof
Per il complementare, il programma con macro
$$ 1\ R_{k + 1} \leftarrow P_A(R_1, \dots, R_k), \quad 2\ \mathrm{dec}(k + 1, 4), \quad 3\ \mathrm{halt}, \quad 4\ \mathrm{inc}(0), \quad 5\ \mathrm{halt} $$
si ferma con $0$ quando $\chi_A(x) = 1$ e con $1$ quando $\chi_A(x) = 0$. Per l'intersezione, chiama $P_A$ e salta a un $\mathrm{halt}$ finale con $R_0 = 0$ quando il valore è $0$; poi fa lo stesso con $P_B$; poi $\mathrm{inc}(0)$ e arresto. Per l'unione, si ferma con $1$ appena una delle due chiamate restituisce $1$, e con $0$ quando nessuna delle due lo fa.

Per la ricerca limitata, con $x$ in $R_1$, poni $y = 0$ in $R_2$ e ripeti quanto segue. Chiama $P_A$ su $R_1, R_2$. Se il valore è $1$, arrestati con $1$; se $R_2 = R_1$, arrestati con $0$; altrimenti aggiungi $1$ a $R_2$. Il test $R_2 = R_1$ si esegue come nell'@exr:rgm-squares. Il ciclo viene eseguito al massimo $x + 1$ volte e ogni chiamata si ferma.
:::

::: solution exr:rgm-nth-prime
Il programma con macro NthPrime del pacchetto è
$$ 1\ \mathrm{dec}(1, 6), \quad 2\ \mathrm{inc}(2), \quad 3\ R_3 \leftarrow \mathrm{IsPrime}(R_2), \quad 4\ \mathrm{dec}(3, 2), \quad 5\ \mathrm{goto}\ 1, \quad 6\ \mathrm{copy}(2, 0), \quad 7\ \mathrm{halt}. $$
$R_2$ percorre i candidati $1, 2, 3, \dots$ e $R_1$ conta alla rovescia i primi ancora da trovare. Le righe da 2 a 4 passano al candidato successivo finché uno non è primo; poi la riga 5 torna alla riga 1, che lo conta. Quando $R_1$ vale $0$, l'ultimo primo trovato è in $R_2$ e la riga 6 lo copia in $R_0$. Per $n = 0$, la riga 1 salta subito a 6 e restituisce $0$. La ricerca tra due primi termina, poiché i primi sono infiniti (teorema di Euclide), quindi l'esecuzione termina su ogni ingresso. L'espansione ha $131$ istruzioni e su $5$ termina con $11$ dopo $6283$ passi.
:::

::: solution exr:rgm-search
Sia $F$ che calcola $f$. Il programma con macro
$$ 1\ R_3 \leftarrow F(R_1, R_2), \quad 2\ \mathrm{dec}(3, 5), \quad 3\ \mathrm{inc}(2), \quad 4\ \mathrm{goto}\ 1, \quad 5\ \mathrm{copy}(2, 0), \quad 6\ \mathrm{halt} $$
prova $y = 0, 1, 2, \dots$ in $R_2$. Ogni chiamata termina, poiché $f$ è totale. Se $f(x, y) = 0$ per un certo $y$, l'esecuzione termina per il più piccolo di tali $y$ con $y$ in $R_0$. Se non ce n'è nessuno, il programma gira all'infinito e $g(x)$ non è definito. Quindi il programma calcola $g$.

Per $f(x, y) = 1$, $g$ è la funzione vuota. Per $f(x, y) = (x + 1) \mathbin{\dot -} (y + 1)^2$, che è calcolabile, $f(x, y) = 0$ esattamente quando $(y + 1)^2 > x$, e il più piccolo $y$ con questa proprietà è $\lfloor \sqrt{x} \rfloor$.
:::

::: solution exr:rgm-lambek
1. L'abaco di Lambek ha posizioni che contengono contatori, senza limite. Le sue due operazioni sono aggiungere un contatore a una posizione e togliere un contatore da una posizione, con una seconda uscita quando la posizione è vuota. Sono $\mathrm{inc}$ e $\mathrm{dec}$; l'uscita del diagramma svolge il ruolo di $\mathrm{halt}$.
2. Il diagramma di Mult è la @fig:rgm-flowchart, con un nodo per ogni $\mathrm{inc}$ e $\mathrm{dec}$ e nessun nodo per il «vai a»: in un diagramma una freccia può andare ovunque, quindi non serve alcun registro $z$.
3. Lambek costruisce i diagrammi per le funzioni composte unendo diagrammi con posizioni nuove, e copia prima gli argomenti, come fa la chiamata della @prop:rgm-macro. Ricorsione e ricerca sono cicli nel diagramma, come negli @exr:rgm-nth-prime e @exr:rgm-search.
:::

::: solution exr:rgm-shepherdson
1. Le istruzioni più vicine alle nostre aggiungono $1$ a un registro, sottraggono $1$ da un registro e saltano quando un registro è vuoto. Le nostre sono macro delle loro e le loro sono macro delle nostre. Un salto su un registro vuoto senza alcuna modifica è $\mathrm{dec}(r, k)$ seguito da $\mathrm{inc}(r)$ nel ramo che ha sottratto. E $\mathrm{dec}(r, k)$ è un test seguito da una sottrazione.
2. I loro insiemi più ampi hanno istruzioni per cancellare e copiare, e mostrano che ciascuna di queste è un blocco dell'insieme piccolo, come fa l'@alg:rgm-expand per clear e copy. I loro sottoprogrammi sono le chiamate della @prop:rgm-macro.
3. Essi dimostrano che le loro macchine calcolano esattamente le funzioni ricorsive parziali: ogni funzione ricorsiva parziale costruendo programmi per composizione, ricorsione e ricerca, e solo quelle codificando le esecuzioni. Il Capitolo 4 dimostra entrambe le direzioni per le macchine a registri.
:::

::: solution exr:rgm-compute
1. Il test `TestStatedRuns` controlla ogni numero di passi e ogni valore indicato dal testo. Tra questi ci sono Add su $3, 2$ in $17$ passi, Mult su $3, 4$ in $94$, Monus su $5, 2$ in $17$, Div su $17, 5$ in $124$, Rem su $17, 5$ in $138$, e gli altri.
2. Il test `TestPrograms` controlla $x(7y + 3) + 1$ per $x, y \le 12$; con il limite $20$ al posto di $12$ il controllo passa lo stesso.
3. Sono $P_2 = \mathrm{inc}(0)$, $P_5 = \mathrm{inc}(0), \mathrm{halt}$, $P_{14} = \mathrm{inc}(0), \mathrm{halt}, \mathrm{halt}$ e $P_{18} = \mathrm{inc}(1), \mathrm{inc}(0)$.
:::

::: solution exr:rgm-lean
L'accoppiamento di Mathlib è quello di Szudzik: $\mathtt{pair}(a, b) = b^2 + a$ quando $a < b$, e $a^2 + a + b$ altrimenti, quindi `Nat.pair 3 5 = 25 + 3 = 28`, e `decide` lo valuta. `Nat.unpair_pair` dice che disaccoppiare annulla l'accoppiamento, il che dà l'iniettività, e `Nat.pair_unpair` dice che ogni numero è una coppia, il che dà la suriettività. Il file è stato verificato rispetto a Mathlib.

```lean
import Mathlib

example : Nat.pair 3 5 = 28 := by decide

example : Nat.unpair (Nat.pair 3 5) = (3, 5) := Nat.unpair_pair 3 5

theorem pair_bijective : Function.Bijective (fun p : ℕ × ℕ => Nat.pair p.1 p.2) := by
  constructor
  · rintro ⟨a, b⟩ ⟨c, d⟩ h
    have := congrArg Nat.unpair h
    simpa [Nat.unpair_pair] using this
  · intro z
    exact ⟨Nat.unpair z, Nat.pair_unpair z⟩
```
:::
