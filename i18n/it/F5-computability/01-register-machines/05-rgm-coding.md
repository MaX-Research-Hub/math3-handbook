---
title: Codifica
source: content/F5-computability/01-register-machines/05-rgm-coding.md
source_hash: "4cfa18a0"
translator: agent
reviewed_by: ""
---

Un registro contiene un numero naturale. Gli algoritmi lavorano su coppie, liste, stringhe e formule. Questa sezione codifica tutto ciò con numeri singoli, in modo che un programma possa costruire il codice e leggerne le parti. Dopo, una funzione su liste o stringhe è calcolabile quando lo è la funzione corrispondente sui codici, e il volume lavora solo con numeri.

## Coppie

F1 contò $\mathbb{N}^2$ con l'accoppiamento
$$ \pi(m, n) = T(m + n) + n, \qquad T(d) = \frac{d(d + 1)}{2}, $$ {#eq:rgm-pairing}
e dimostrò che $\pi \colon \mathbb{N}^2 \to \mathbb{N}$ è una biiezione (@prop:card-pairing). Le coppie con $m + n = d$ formano la $d$-esima diagonale della griglia. Esse ricevono i $d + 1$ numeri da $T(d)$ a $T(d) + d = T(d + 1) - 1$, nell'ordine $(d, 0), (d - 1, 1), \dots, (0, d)$. Quindi le coppie nell'ordine dei loro numeri formano il cammino della @fig:rgm-pairing: da $(m, n)$, la coppia successiva è
$$ \operatorname{next}(m, n) = \begin{cases} (m - 1, n + 1) & \text{se } m > 0, \\ (n + 1, 0) & \text{se } m = 0, \end{cases} $$
e $\pi(\operatorname{next}(m, n)) = \pi(m, n) + 1$. Per esempio $\pi(2, 1) = T(3) + 1 = 7$ e $\pi(3, 5) = T(8) + 5 = 41$.

L'inversa ha due componenti, le funzioni $\pi_1$ e $\pi_2$ con $z = \pi(\pi_1(z), \pi_2(z))$ per ogni $z$. Per calcolarle, trova la diagonale $d$ di $z$, il più grande $d$ con $T(d) \le z$. Allora $n = z - T(d)$ e $m = d - n$.

::: algorithm alg:rgm-pair (Accoppiamento e disaccoppiamento)
1. pair: ingressi $m, n$; restituisci $T(m + n) + n$
2. unpair: ingresso $z$; $d \leftarrow 0$; finché $T(d + 1) \le z$, $d \leftarrow d + 1$
3. $n \leftarrow z - T(d)$, $m \leftarrow d - n$; restituisci $(m, n)$
:::

```go file=examples/F5/regm/code.go region=unpair
d := 0
for T(d+1) <= z {
    d++
}
n = z - T(d)
return d - n, n
```

::: figure fig:rgm-pairing {fig=f5-rgm-pairing width=1.0}
A sinistra: il punto $(m, n)$ porta il suo numero $\pi(m, n) = T(m + n) + n$. Il cammino sale ogni diagonale $m + n = d$ da $(d, 0)$ a $(0, d)$ e poi salta a $(d + 1, 0)$; il punto $z$-esimo del cammino è la coppia con numero $z$. A destra: il programma UnpairFst contiene il punto in $R_0$ e $R_2$ ed esegue $z$ passi del cammino, uno per ogni unità di $R_1$.
:::

::: theorem thm:rgm-pairing-computable (L'accoppiamento è calcolabile) {lean="none: the proof needs programs for multiplication and division, which this library has not stated yet"}
L'accoppiamento $\pi \colon \mathbb{N}^2 \to \mathbb{N}$ e le sue componenti $\pi_1, \pi_2 \colon \mathbb{N} \to \mathbb{N}$ sono funzioni calcolabili.
:::

::: proof
Per $\pi$, il programma con macro
$$ \begin{array}{ll} 1 & \mathrm{copy}(2, 0) \\ 2 & R_3 \leftarrow \mathrm{Add}(R_1, R_2) \\ 3 & R_0 \leftarrow \mathrm{Add}(R_0, R_3) \\ 4 & \mathrm{dec}(3, 6) \\ 5 & \mathrm{goto}\ 3 \\ 6 & \mathrm{halt} \end{array} $$
mette $n$ in $R_0$ e $d = m + n$ in $R_3$. Le righe da 3 a 5 aggiungono poi $d$, $d - 1$, ..., $1$ a $R_0$ e si fermano quando $R_3$ è $0$. Quindi $R_0$ termina con $n + T(d) = \pi(m, n)$. Per la @prop:rgm-macro, $\pi$ è calcolabile.

Per $\pi_1$, il programma UnpairFst della @fig:rgm-pairing parte dalla coppia $(R_0, R_2) = (0, 0)$, la coppia con numero $0$, ed esegue un passo del cammino per ogni unità di $R_1$:
$$ \begin{array}{llcll} 1 & \mathrm{dec}(1, 9) & \quad & 6 & \mathrm{dec}(2, 1) \\ 2 & \mathrm{dec}(0, 5) & & 7 & \mathrm{inc}(0) \\ 3 & \mathrm{inc}(2) & & 8 & \mathrm{dec}(3, 6) \\ 4 & \mathrm{dec}(3, 1) & & 9 & \mathrm{halt} \\ 5 & \mathrm{inc}(2) & & & \end{array} $$
Se $R_0 > 0$, le istruzioni da 2 a 4 passano da $(m, n)$ a $(m - 1, n + 1)$. Se $R_0 = 0$, l'istruzione 2 salta a 5, e le istruzioni da 5 a 8 aggiungono $1$ a $R_2$ e poi spostano $R_2$ in $R_0$, passando da $(0, n)$ a $(n + 1, 0)$. Dopo $z$ passi del cammino la coppia è quella con numero $z$, per $\pi(\operatorname{next}(m, n)) = \pi(m, n) + 1$ e per induzione, e $R_1 = 0$. Quindi l'esecuzione termina con $\pi_1(z)$ in $R_0$ e $\pi_2(z)$ in $R_2$. Il programma UnpairSnd termina con $\mathrm{clear}(0)$ e uno spostamento di $R_2$ in $R_0$, quindi calcola $\pi_2$.
:::

L'espansione del programma con macro per $\pi$ ha $96$ istruzioni e sull'ingresso $3, 4$ termina dopo $4389$ passi con $\pi(3, 4) = 32$. UnpairFst su $7$ termina dopo $47$ passi con $2$, e UnpairSnd dopo $56$ passi con $1$, poiché $7 = \pi(2, 1)$.

Mathlib ha un accoppiamento diverso, `Nat.pair`, con `Nat.pair 3 5 = 28` mentre $\pi(3, 5) = 41$. Ogni biiezione $\mathbb{N}^2 \to \mathbb{N}$ che un programma calcola, con un'inversa che un programma calcola, va bene altrettanto. L'esercizio Lean di questo capitolo usa quello di Mathlib.

## Sequenze finite

F2 codificò la sequenza $(a_1, \dots, a_k)$ con il numero $p_1^{a_1 + 1} \cdots p_k^{a_k + 1}$, con $p_i$ l'$i$-esimo primo (@def:inc-godel-number). Quel codice è iniettivo, ma la maggior parte dei numeri non è il codice di nessuna sequenza: solo $27$ dei numeri da $0$ a $200$ lo sono. Questo capitolo codifica le sequenze con l'accoppiamento, e ogni numero diventa il codice di esattamente una sequenza.

::: theorem thm:rgm-sequence-coding (Codifica delle sequenze) {lean="none: the proof needs the computable pairing, which this library has not stated yet"}
Definisci il codice di una sequenza finita di numeri naturali come
$$ \operatorname{code}() = 0, \qquad \operatorname{code}(a_1, a_2, \dots, a_k) = 1 + \pi(a_1, \operatorname{code}(a_2, \dots, a_k)) \quad (k \ge 1). $$
1. L'applicazione $\operatorname{code}$ è una biiezione dall'insieme delle sequenze finite di numeri naturali su $\mathbb{N}$.
2. Per ogni $k$, la funzione $(a_1, \dots, a_k) \mapsto \operatorname{code}(a_1, \dots, a_k)$ è calcolabile.
3. La lunghezza $\operatorname{lh}(z)$ della sequenza con codice $z$ è una funzione calcolabile di $z$, così come il suo $i$-esimo elemento $\operatorname{entry}(z, i)$, assunto uguale a $0$ quando $i = 0$ o $i > \operatorname{lh}(z)$.
:::

::: proof
1. Dimostriamo per induzione forte su $z$ che $z$ è il codice di esattamente una sequenza. La sequenza vuota è l'unica con codice $0$, poiché ogni altro codice è almeno $1$. Sia $z \ge 1$ e sia $(h, w) = (\pi_1(z - 1), \pi_2(z - 1))$, l'unica coppia con $\pi(h, w) = z - 1$. Una sequenza $(a_1, \dots, a_k)$ ha codice $z$ esattamente quando $k \ge 1$, $a_1 = h$ e $\operatorname{code}(a_2, \dots, a_k) = w$. Poiché $w \le \pi(h, w) = z - 1 < z$, l'induzione dà esattamente una sequenza con codice $w$, e quindi esattamente una con codice $z$.
2. Per $k$ fissato, il codice è $k$ accoppiamenti nidificati, ciascuno seguito da $\mathrm{inc}$. Un programma con macro lo calcola con chiamate al programma per $\pi$ del @thm:rgm-pairing-computable, e la @prop:rgm-macro si applica.
3. La lunghezza conta quante volte si può passare da $z$ a $\pi_2(z - 1)$ prima di raggiungere $0$. Il programma con macro
$$ 1\ \mathrm{dec}(1, 5),\quad 2\ \mathrm{inc}(0),\quad 3\ R_1 \leftarrow \mathrm{UnpairSnd}(R_1),\quad 4\ \mathrm{goto}\ 1,\quad 5\ \mathrm{halt} $$
lo fa con $R_0$ come contatore, e termina poiché $\pi_2(z - 1) < z$. Per l'elemento, un programma con macro con $z$ in $R_1$ e $i$ in $R_2$ sottrae $1$ da $R_1$. Finché $i > 1$, sostituisce $R_1$ con $\pi_2(R_1)$ e sottrae $1$ da esso e da $R_2$. Poi mette $\pi_1(R_1)$ in $R_0$. Quando $R_1$ raggiunge $0$ prima di $i$, oppure $i = 0$, termina con $0$. Il programma EntryMacro del pacchetto è questo programma.
:::

La @fig:rgm-prime-powers confronta i due codici della sequenza $(1, 0, 2)$. L'accoppiamento iterato funziona dalla fine: $1 + \pi(2, 0) = 4$, poi $1 + \pi(0, 4) = 15$, poi $1 + \pi(1, 15) = 152$.

::: figure fig:rgm-prime-powers {fig=f5-rgm-prime-powers width=1.0}
Due codici della sequenza $(1, 0, 2)$. In alto: il codice di F2 con potenze di primi, $2^{1 + 1} \cdot 3^{0 + 1} \cdot 5^{2 + 1} = 1500$. In basso: il codice di questo capitolo, con accoppiamento iterato dalla fine, $4$, poi $15$, poi $152$. Ogni numero è il codice di esattamente una sequenza con l'accoppiamento, mentre solo $27$ dei numeri da $0$ a $200$ sono codici con potenze di primi.
:::

## Stringhe

Una stringa sull'alfabeto $\{ 1, 2, \dots, b \}$ è una sequenza finita di lettere, quindi ha un codice per il @thm:rgm-sequence-coding. Un codice più breve scrive la stringa come un numerale in base $b$, con le cifre $1, \dots, b$ al posto di $0, \dots, b - 1$. Questa è la *base biiettiva $b$*:
$$ \operatorname{str}_b(c_1 c_2 \cdots c_k) = c_1 b^{k - 1} + c_2 b^{k - 2} + \dots + c_k, $$
e la stringa vuota ha codice $0$. Per esempio $\operatorname{str}_2(121) = 4 + 4 + 1 = 9$ e $\operatorname{str}_3(31) = 9 + 1 = 10$. Ammettendo la cifra $0$, come nella base $b$ ordinaria, le stringhe $1$ e $01$ avrebbero lo stesso codice. Senza di essa il codice è una biiezione.

::: proposition prop:rgm-strings (Stringhe come numeri)
Sia $b \ge 1$.
1. L'applicazione $\operatorname{str}_b$ è una biiezione dalle stringhe su $\{ 1, \dots, b \}$ su $\mathbb{N}$.
2. L'ultima lettera della stringa con codice $z > 0$ è $c = ((z - 1) \bmod b) + 1$, e il resto della stringa ha codice $(z - c)/b$. Aggiungere la lettera $c$ in fondo trasforma il codice $z$ in $bz + c$.
3. Queste funzioni di $z$, la lunghezza della stringa e il codice della concatenazione di due stringhe sono funzioni calcolabili dei codici.
:::

::: proof
1 e 2. Per $z > 0$, l'ultima lettera $c$ di una stringa con codice $z$ soddisfa $c \equiv z \pmod b$ e $1 \le c \le b$, e solo $c = ((z - 1) \bmod b) + 1$ lo soddisfa. Il resto ha codice $(z - c)/b < z$. L'induzione forte su $z$, come nel @thm:rgm-sequence-coding, dà esattamente una stringa per ogni codice. Aggiungere $c$ in fondo moltiplica il valore delle cifre precedenti per $b$ e aggiunge $c$.
3. Le funzioni della parte 2 usano $\bmod$, divisione, sottrazione, moltiplicazione e addizione, che sono calcolabili per la @prop:rgm-div e i programmi precedenti, e la @prop:rgm-macro le compone. La lunghezza conta quante volte si può rimuovere l'ultima lettera prima di raggiungere $0$. La concatenazione di $u$ e $v$ ha codice $\operatorname{str}_b(u) \cdot b^{|v|} + \operatorname{str}_b(v)$, un prodotto, una potenza e una somma.
:::

::: lean prop:rgm-strings
:::

Quindi una funzione da stringhe a stringhe è calcolabile, per definizione, quando lo è la funzione corrispondente sui codici. La scelta del codice non conta, per la parte 3: un passo tra due codici di questo tipo è esso stesso calcolabile. Per $b = 1$ il codice di una stringa è la sua lunghezza, e la stringa $1^x$ è il numerale unario di $x$, l'ingresso delle macchine di Turing del Capitolo 2.

::: check chk:rgm-coding
1. Calcola $\pi(4, 0)$, $\pi(0, 4)$ e la coppia con numero $20$.
2. Quale sequenza ha codice $3$, e quale ha codice $5$?
3. Scrivi $\operatorname{str}_2$ delle stringhe $1$, $2$, $11$, $12$, $21$, $22$, $111$. Quale stringa su $\{ 1, 2 \}$ ha codice $13$?
:::
