---
title: Esercizi
source: content/D11-olympiad-combinatorics/01-attack/exercises.md
source_hash: "551a3b24"
translator: agent
reviewed_by: ""
---

::: exercise exr:atk-josephus-values {level=1}
Usa la @prop:atk-josephus per calcolare $J(n)$ per $n = 17, 18, \dots, 24$, e $J(100)$ e $J(1000)$. Verifica $J(18)$ e $J(19)$ simulando il gioco.
:::

::: exercise exr:atk-handshake-small {level=1}
Gli Smith invitano tre coppie, e le sette persone diverse dal signor Smith danno sette risposte tutte diverse. Usa la @prop:atk-handshake per scoprire quante mani ha stretto la signora Smith. Poi disegna una festa che soddisfi le condizioni, segnando accanto a ogni persona il numero di mani strette, come nella @fig:atk-handshake. Quante mani ha stretto il signor Smith alla tua festa?
:::

::: exercise exr:atk-complement-digits {level=1}
Un codice è una stringa di 4 cifre decimali, da 0000 a 9999.

1. Quanti codici contengono almeno una cifra 7?
2. Quanti codici contengono almeno due cifre uguali?
3. Quanti codici contengono sia un 3 sia un 7? (Conta i codici senza 3, i codici senza 7 e i codici senza nessuno dei due.)
:::

::: exercise exr:atk-bachet-small {level=1}
Due giocatori partono da 0 e aggiungono a turno 1, 2 o 3 a un totale. Chi dice 30 vince. Ragiona a ritroso, come nell'@ex:atk-bachet, per trovare i totali che dice il vincitore. Chi vince e qual è la prima mossa?
:::

::: exercise exr:atk-josephus-binary {level=2}
Scrivi $n$ in base 2.

1. Dimostra che $J(n)$ si ottiene spostando in fondo la prima cifra binaria di $n$, che è un 1. Per esempio, $n = 10 = (1010)_2$ dà $(0101)_2 = 5$.
2. Dimostra che $J(n) \le n$, e che $J(n) = n$ esattamente quando $n = 2^k - 1$ per qualche $k \ge 1$.
3. Parti da $n = 100$ e applica $J$ più volte. Dove si ferma, e perché si ferma sempre in un intero della forma $2^k - 1$?
:::

::: exercise exr:atk-balance-orders {level=2}
Nel problema della bilancia, fissa l'ordine in cui si pongono i pesi $1, 2, \dots, 2^{n-1}$ e chiama un peso un record se è più pesante di tutti i pesi posti prima di esso. Il primo peso è un record.

1. Dimostra che se l'ordine ha $r$ record, si può completare in esattamente $2^{n - r}$ disposizioni valide.
2. Per $n = 3$, elenca i 6 ordini con i loro record e verifica che i conteggi diano $f(3) = 15$.
:::

::: exercise exr:atk-consecutive-square {level=2}
1. Dimostra che $n(n + 1)(n + 2)(n + 3) + 1 = (n^2 + 3n + 1)^2$ per ogni intero $n$. (Moltiplica prima i due fattori esterni e poi i due interni.)
2. Deduci che il prodotto di quattro interi positivi consecutivi non è mai un quadrato perfetto.
:::

::: exercise exr:atk-bachet-general {level=2}
Due giocatori partono da 0 e aggiungono a turno un numero intero da 1 a $k$ a un totale. Chi dice $N$ vince. Dimostra che il primo giocatore può assicurarsi la vittoria esattamente quando $k + 1$ non divide $N$, e descrivi la strategia del vincitore in ciascun caso.
:::

::: exercise exr:atk-induction-gap {level=2}
Uno studente scrive questa dimostrazione che $2^n > n^2$ per $n \ge 5$.

«Per $n = 5$: $32 > 25$. Supponi $2^n > n^2$. Allora $2^{n+1} = 2 \cdot 2^n > 2n^2 > (n + 1)^2$. Quindi l'enunciato vale per ogni $n$.»

1. Individua il passaggio che non ha alcuna ragione e forniscila, con i valori di $n$ per cui vale.
2. L'ultima frase dice «per ogni $n$». Dimostra che l'enunciato è falso per $n = 3$ e $n = 4$, e spiega perché la stessa dimostrazione, iniziata a $n = 1$, «dimostrerebbe» un enunciato falso.
3. Scrivi una dimostrazione corretta nella forma della Sezione 6.
:::

::: exercise exr:atk-strengthen-product {level=2}
Sia $P_n = \frac{1}{2} \cdot \frac{3}{4} \cdots \frac{2n - 1}{2n}$.

1. Cerca di dimostrare $P_n \le \frac{1}{\sqrt{3n}}$ per induzione su $n$, e mostra che il passo induttivo non funziona.
2. Dimostra la disuguaglianza più forte $P_n \le \frac{1}{\sqrt{3n + 1}}$ per induzione, e deduci la prima.
:::

::: exercise exr:atk-greedy-split {level=2}
Costruisci due insiemi da $\{1, 2, \dots, n\}$ in modo goloso: prendi i numeri nell'ordine $n, n - 1, \dots, 1$ e metti ciascuno nell'insieme con la somma minore finora, o in $A$ se le somme sono uguali. Dimostra che per ogni $n \equiv 0$ o $3 \pmod 4$ le due somme risultano uguali. (Guarda la differenza delle somme dopo ogni blocco di quattro numeri.)
:::

::: exercise exr:atk-balance-code {level=2 compute=true}
Modifica il programma `Balance` della Sezione 3 perché accetti una lista qualsiasi di pesi. Conta le disposizioni valide per i pesi $1, 2, 3$, per $1, 3, 9$, per $1, 2, 3, 4$ e per $1, 3, 9, 27$. Quali di queste liste danno il conteggio $1 \cdot 3 \cdots (2n - 1)$, e che cosa hanno in comune?
:::

::: exercise exr:atk-lean {level=2 lean=true}
In Lean 4 con Mathlib, definisci la funzione $J$ con la ricorrenza del @lem:atk-josephus-rec e enuncia la @prop:atk-josephus come `J (2 ^ m + l) = 2 * l + 1` per `l < 2 ^ m`. Dimostrala per induzione su `m`. Poi verifica i valori $R(n) = 1 + \binom{n}{2} + \binom{n}{4}$ della @prop:atk-circle-regions per $n \le 10$ con `decide`, usando `Nat.choose`, ed enuncia la @prop:atk-balance con il doppio fattoriale `Nat.doubleFactorial`, scritto `(2 * n - 1)‼`.
:::

::: exercise exr:atk-euler-regions {level=3}
Dimostra di nuovo la @prop:atk-circle-regions, con la formula di Eulero $V - E + F = 2$ per i grafi planari connessi (@thm:euler-formula). Prendi come vertici gli $n$ punti sulla circonferenza e i $\binom{n}{4}$ punti d'intersezione, e come archi gli archi di circonferenza tra punti vicini e i pezzi delle corde tra i vertici. Conta $V$ ed $E$, e trova $F$.
:::

::: exercise exr:atk-josephus-three {level=3}
In un nuovo gioco esce una persona ogni tre: si saltano 1 e 2, si elimina 3, si saltano 4 e 5, si elimina 6, e così via intorno alla circonferenza. Sia $J_3(n)$ la persona che resta.

1. Dimostra che $J_3(1) = 1$ e $J_3(n) = \big((J_3(n - 1) + 2) \bmod n\big) + 1$ per $n \ge 2$, dove $a \bmod n$ è il resto della divisione di $a$ per $n$.
2. Calcola $J_3(n)$ per $n \le 12$, e verifica $J_3(7)$ simulando il gioco.
3. Nella tabella, i valori crescono di 3 per un po' e poi calano. Mostra dalla ricorrenza che $J_3(n) = J_3(n - 1) + 3$ quando $J_3(n - 1) \le n - 3$, e trova $J_3(n)$ negli altri casi.
:::

::: exercise exr:atk-three-sets {level=3}
Trova tutti gli interi positivi $n$ tali che $\{1, 2, \dots, n\}$ si possa dividere in tre insiemi con la stessa somma. Scrivi la soluzione nelle tre parti della Sezione 6.
:::

::: exercise exr:atk-balance-superincreasing {level=3}
1. Siano $w_1 < w_2 < \dots < w_n$ pesi tali che ogni peso sia più pesante della somma di tutti quelli più leggeri: $w_k > w_1 + \dots + w_{k-1}$ per $k \ge 2$. Dimostra che i pesi si possono disporre in esattamente $1 \cdot 3 \cdots (2n - 1)$ modi, secondo la regola dell'@ex:atk-balance-problem.
2. Conta a mano le disposizioni valide dei pesi $1, 2, 3$, che non soddisfano questa condizione. Ordina le disposizioni in base al primo peso posto.
:::

::: exercise exr:atk-circle-multiplicity {level=3}
Togli dal @lem:atk-chords la condizione «mai tre corde per uno stesso punto». Traccia $m$ corde di una circonferenza e, per ogni punto $P$ interno al disco in cui si incontrano due o più corde, sia $k_P$ il numero di corde per $P$.

1. Dimostra che le corde dividono il disco in $1 + m + \sum_P (k_P - 1)$ regioni.
2. Applica il risultato all'esagono regolare della @fig:atk-circle-six, e conferma il conteggio di 30.
:::

::: exercise exr:atk-circle-polynomial {level=3}
1. Dimostra che $1 + \binom{n}{2} + \binom{n}{4} = \binom{n-1}{0} + \binom{n-1}{1} + \binom{n-1}{2} + \binom{n-1}{3} + \binom{n-1}{4}$ per $n \ge 1$.
2. Deduci che $R(n) = 2^{n-1}$ per $n \le 5$ e $R(n) < 2^{n-1}$ per $n \ge 6$.
3. Dimostra che $R(n)$ è l'unico polinomio in $n$ di grado al più 4 che assume i valori $1, 2, 4, 8, 16$ per $n = 1, 2, 3, 4, 5$. Quindi, tra le regole semplici che si adattano ai cinque valori, la risposta giusta è naturale quanto quella sbagliata.
:::

::: exercise exr:atk-no-prime-polynomial {level=3}
Sia $p$ un polinomio a coefficienti interi non costante. Dimostra che $p(n)$ non è primo per qualche intero positivo $n$.
:::

::: exercise exr:atk-josephus-general {level=4 source=graham1994}
Sia $f(1) = \alpha$, $f(2n) = 2f(n) + \beta$ e $f(2n + 1) = 2f(n) + \gamma$ per $n \ge 1$. Dimostra che $f(n) = 2^m \alpha + (2^m - 1 - l) \beta + l \gamma$ per $n = 2^m + l$ con $0 \le l < 2^m$, e verifica che questo dà la @prop:atk-josephus. (Trova le tre funzioni di $n$ che moltiplicano $\alpha$, $\beta$ e $\gamma$ provando scelte semplici di $f$, come $f(n) = 1$ e $f(n) = n$.)
:::

## Approfondimento

- Le quattro fasi di Pólya sono disegnate come un ciclo nella @fig:atk-polya-loop. Pensa all'ultimo problema che ti ha impegnato più di un'ora, in matematica o altrove, e discuti con un amico dove sei tornato indietro nel ciclo e dove hai saltato una fase.
- La tabella di $R(n)$ ha ingannato molte persone, mentre quella di $J(n)$ no. Discuti che cosa, prima di qualsiasi dimostrazione, potrebbe farti credere di più a uno schema che a un altro: il numero di voci, una ragione dietro lo schema, o una verifica su una voce nuova.
- La Sezione 6 dice che chi corregge legge solo la pagina. Scambiate una soluzione scritta con un amico, leggetevi la soluzione a vicenda come farebbe un correttore, e segnate ogni passaggio che non ha alcuna ragione.
- Spiega il rompicapo della stretta di mano a qualcuno che non l'ha mai visto. Lascialo provare per dieci minuti. Poi guidalo alla risposta solo con domande, nell'ordine della Sezione 1: che cosa è dato, che forma ha la risposta e che cosa ci dicono le risposte estreme.
- Un piccolo progetto: scrivi un programma che disegna $n$ punti casuali su una circonferenza, conta le regioni con `CircleRegions` in `examples/D11/smallcases` e confronta il conteggio con $1 + \binom{n}{2} + \binom{n}{4}$. Poi poni i punti nei vertici di un $n$-gono regolare e costruisci una tabella di quante regioni si perdono, per $n$ da 6 a 12.
