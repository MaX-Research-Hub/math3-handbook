---
title: Programmi che stampano sé stessi
source: content/F5-computability/08-computably-enumerable/06-cenum-quines.md
source_hash: "45f26dca"
translator: agent
reviewed_by: ""
---

Un programma può stampare il proprio testo? Un primo tentativo scrive il testo dentro un'istruzione di stampa, ma il testo contiene a sua volta l'istruzione di stampa, che contiene di nuovo il testo. Il teorema di ricorsione spezza questo regresso.

::: proposition prop:cenum-quine (Un programma che restituisce il proprio numero)
Esiste un $e$ tale che $\varphi_e(x) = e$ per ogni $x$.
:::

::: proof
Sia $P_b$ il programma che su $(z, x)$ restituisce $z$, e sia $f(z) = s^1_1(b, z)$. Allora $\varphi_{f(z)}$ è la costante $z$, e $f$ è totale e calcolabile. Per il @thm:cenum-recursion, $f$ ha un punto fisso $e$, e $\varphi_e = \varphi_{f(e)}$ è la costante $e$.
:::

::: lean prop:cenum-quine
:::

Un programma che stampa sé stesso senza alcun ingresso è un **quine**, nome coniato da Hofstadter in onore del filosofo W. V. O. Quine [@hofstadter1979]. Il programma $P_e$ della @prop:cenum-quine è un quine per i programmi a registri, con il testo sostituito dal numero. Non lo stampiamo. Il programma Add del Capitolo 1 ha già un numero con $99$ cifre, e $P_e$ deve scrivere $e$ in unario in $R_0$, il che richiede almeno $e$ passi.

In un linguaggio con stringhe la costruzione è breve. Il file `quine.go` del pacchetto `examples/F5/ce` è illustrato nella @fig:cenum-quine. La sua funzione `Quine` segue l'@alg:cenum-quine. Contiene il testo del file come modello $s$, con un buco `%q` al posto del modello stesso. Restituisce `fmt.Sprintf(s, s)`, che riempie il buco con $s$ tra virgolette, con gli a capo, le tabulazioni e le virgolette scritti come sequenze di escape. Il risultato è il file. Il test `TestQuine` legge `quine.go` dal disco e lo confronta con l'uscita di `Quine`, byte per byte.

::: algorithm alg:cenum-quine (Quine da un modello)
1. scrivi il testo del programma con un buco al posto della stringa che contiene $s$, e chiama questo testo $s$
2. nel programma, assegna questo testo alla stringa $s$
3. restituisci $s$ con il buco riempito da $s$ tra virgolette, con gli a capo, le tabulazioni e le virgolette scritti come sequenze di escape
:::

::: figure fig:cenum-quine {fig=f5-cenum-quine width=1.0}
Un quine in Go. A sinistra, il modello $s$ così come viene stampato, con il buco `%q`. A destra, l'uscita di `Quine()`, in cui il buco contiene $s$ tra virgolette, spezzato qui su tre righe. L'uscita è il file `quine.go`.
:::

Il quine segue la dimostrazione del teorema di ricorsione. Il modello $s$ è il programma $P_v$, che descrive cosa fare con un testo. La chiamata `Sprintf(s, s)`, che dà al modello la propria citazione, è la funzione $d(x)$, che dà a $x$ sé stesso. Il lemma diagonale di F2 (@thm:inc-diagonal) costruisce un enunciato $\sigma$ che dice $\psi(\ulcorner \sigma \urcorner)$ nello stesso modo, a partire da una formula con un buco e la funzione $\mathrm{diag}$ che vi sostituisce dentro. Le tre costruzioni sono un'unica idea: per l'autoriferimento bastano una citazione e una sostituzione.

L'idea ha applicazioni fuori dalla logica. Un virus informatico è un programma che copia sé stesso in altri file, e il teorema di ricorsione garantisce che un programma può usare il proprio testo come dati. Il compilatore di Thompson è l'esempio classico [@thompson1984]. Riconosce il programma di login e vi inserisce una porta sul retro. Riconosce anche il sorgente di un compilatore e compila sé stesso, porta sul retro inclusa, nel nuovo binario. Dopo un ciclo, il sorgente del compilatore è pulito, e ogni compilatore costruito a partire da esso porta ancora con sé l'inganno. Il passo «compila sé stesso» è un quine (@exr:cenum-thompson1984).

::: check chk:cenum-quines
1. Perché un programma non può stampare sé stesso con un'istruzione di stampa che contiene l'intero suo testo?
2. Nella dimostrazione della @prop:cenum-quine, cosa fa $P_{f(z)}$ con il suo ingresso?
3. Quale parte del quine Go svolge il ruolo di $P_v$, e quale quello di $d$?
:::
