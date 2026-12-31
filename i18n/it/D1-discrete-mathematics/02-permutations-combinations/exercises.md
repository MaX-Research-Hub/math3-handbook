---
title: Esercizi
source: content/D1-discrete-mathematics/02-permutations-combinations/exercises.md
source_hash: "e28abe5d"
translator: agent
reviewed_by: ""
---

::: exercise exr:sel-club {level=1}
Un club ha 12 soci.

1. In quanti modi può scegliere un presidente, un segretario e un tesoriere, tre persone diverse?
2. In quanti modi può scegliere una commissione di 3 persone?
3. In quanti modi può scegliere una commissione di 3 persone con uno di esse come presidente?
:::

::: exercise exr:sel-seatings {level=1}
Sei amici vanno al cinema.

1. In quanti modi possono sedersi in una fila di 6 posti?
2. In quanti modi, se Ana e Ben devono sedersi uno accanto all'altro?
3. In quanti modi possono sedersi attorno a un tavolo rotondo, contando come uguali le rotazioni?
:::

::: exercise exr:sel-anagrams {level=1}
1. Quanti anagrammi ha BANANA?
2. Quanti anagrammi ha LETTER?
3. Quanti anagrammi di BANANA iniziano con B?
:::

::: exercise exr:sel-poker {level=2}
Una mano di poker è un insieme di 5 carte tra le 52, che hanno 13 valori in 4 semi.

1. Un poker ha 4 carte dello stesso valore e un'altra carta. Quante mani sono un poker?
2. Un full ha 3 carte dello stesso valore e 2 di un altro valore. Quante mani sono un full?
3. Quale delle due è più probabile quando tutte le mani sono ugualmente probabili?
:::

::: exercise exr:sel-paths-through {level=2}
Considera i cammini reticolari da $(0, 0)$ a $(6, 4)$.

1. Quanti ce ne sono?
2. Quanti passano per il punto $(3, 2)$?
3. Quanti non passano per $(3, 2)$?
:::

::: exercise exr:sel-nonneg-solutions {level=2}
Considera l'equazione $x_1 + x_2 + x_3 + x_4 = 10$.

1. Quante soluzioni ha in interi non negativi?
2. Quante ne ha in interi positivi?
3. Quante ne ha in interi non negativi con $x_1 \le 2$? (Suggerimento: conta le soluzioni con $x_1 \ge 3$ e usa il complementare.)
:::

::: exercise exr:sel-dice {level=2}
Tre dadi identici danno 56 risultati (@ex:sel-dice), mentre tre dadi di colori diversi ne danno 216.

1. Ordina i 56 risultati secondo il numero di facce diverse che mostrano: 1, 2 o 3. Quanti risultati ci sono in ciascun gruppo?
2. Per un risultato in ciascun gruppo, quanti lanci colorati lo producono?
3. Verifica che i tre gruppi insieme diano $216$ lanci colorati.
:::

::: exercise exr:sel-couples {level=2}
Quattro coppie si siedono attorno a un tavolo rotondo, contando come uguali le rotazioni. In quanti modi possono sedersi in modo che uomini e donne si alternino? (Suggerimento: sistema prima gli uomini, poi inserisci le donne negli spazi.)
:::

::: exercise exr:sel-chair-identity {level=2}
Dimostra che $k \binom{n}{k} = n \binom{n-1}{k-1}$ per $1 \le k \le n$ contando in due modi i comitati di $k$ persone con un presidente, scelte tra $n$ persone.
:::

::: exercise exr:sel-no-consecutive {level=3}
Un sottoinsieme di $[n]$ non ha due elementi consecutivi se non contiene sia $i$ sia $i + 1$ per nessun $i$.

1. Elenca i sottoinsiemi di 3 elementi di $[7]$ senza due elementi consecutivi.
2. Per un sottoinsieme di $k$ elementi $\{a_1 < a_2 < \dots < a_k\}$ di $[n]$ senza due elementi consecutivi, poni $b_i = a_i - (i - 1)$. Dimostra che $\{b_1, \dots, b_k\}$ è un sottoinsieme di $k$ elementi di $[n - k + 1]$, e che questa applicazione è una biiezione.
3. Concludi che questi sottoinsiemi sono $\binom{n - k + 1}{k}$.
:::

::: exercise exr:sel-multiset-shift {level=3}
Dai una seconda dimostrazione del @thm:stars-and-bars. Scrivi un $k$-multinsieme su $[n]$ come $a_1 \le a_2 \le \dots \le a_k$, e mandalo in $\{a_1, a_2 + 1, a_3 + 2, \dots, a_k + k - 1\}$. Dimostra che questa è una biiezione dai $k$-multinsiemi su $[n]$ ai sottoinsiemi di $k$ elementi di $[n + k - 1]$.
:::

::: exercise exr:sel-multinomial-recurrence {level=3}
1. Siano $k_1, \dots, k_m \ge 1$ con somma $n$. Dimostra contando le parole per la loro prima lettera che
$$ \binom{n}{k_1, \dots, k_m} = \sum_{i = 1}^{m} \binom{n - 1}{k_1, \dots, k_i - 1, \dots, k_m} . $$
2. Spiega cosa cambia quando alcuni $k_i$ sono 0.
3. Dimostra il teorema multinomiale (@thm:sel-multinomial-theorem) per induzione su $n$, scrivendo $(x_1 + \cdots + x_m)^n = (x_1 + \cdots + x_m)^{n-1} (x_1 + \cdots + x_m)$ e usando la parte 1.
:::

::: exercise exr:sel-rooks {level=3}
Una torre attacca lungo la sua riga e la sua colonna. Due torri su una scacchiera non si attaccano se non hanno in comune né la riga né la colonna.

1. In quanti modi 8 torri che non si attaccano possono stare su una scacchiera $8 \times 8$?
2. Dimostra in due modi che $k$ torri che non si attaccano su una scacchiera $n \times n$ possono stare in $\binom{n}{k}^2 k!$ modi e in $\binom{n}{k} n^{\underline{k}}$ modi, e verifica che le due risposte coincidono.
:::

::: exercise exr:sel-lex-rank {level=2 compute=true}
Usa `NextPermutation` da `examples/D1/permutations` per elencare le permutazioni di $[n]$ in ordine lessicografico, numerate da 1.

1. Trova la posizione di 3142 nella lista per $n = 4$.
2. Trova la permutazione in posizione 100 nella lista per $n = 5$.
3. Spiega perché la permutazione in posizione $r$ inizia con la lettera $1 + \lfloor (r - 1) / (n - 1)! \rfloor$, e usa questo per trovare la risposta della parte 2 a mano.
:::

::: exercise exr:sel-injections-lean {level=2 lean=true}
In Lean con Mathlib, `α ↪ β` è il tipo delle funzioni iniettive da `α` a `β`, e `Nat.descFactorial n k` è $n^{\underline{k}}$. Il teorema `Fintype.card_embedding_eq` dice che `Fintype.card (α ↪ β) = (Fintype.card β).descFactorial (Fintype.card α)`.

1. Dimostra che il numero di iniezioni da `Fin 3` a `Fin 8` è 336.
2. Enuncia il @thm:count-injections per `Fin k ↪ Fin n` e dimostralo.
:::

::: lean exr:sel-injections-lean
:::

::: exercise exr:sel-burnside {level=4 source=burnside1897}
Fissa $n \ge 1$ e $k \ge 1$, e sia $X$ l'insieme delle parole di lunghezza $n$ su $k$ colori, con posizioni numerate $0, \dots, n - 1$. Per $0 \le r < n$, la rotazione $t_r$ manda la parola $w$ nella parola la cui lettera in posizione $i + r$ (mod $n$) è $w_i$. Una collana è una classe di parole sotto rotazioni, come nella Sezione 5. Sia $\operatorname{fix}(r)$ il numero di parole con $t_r(w) = w$, e $\operatorname{st}(w)$ il numero di $r$ con $t_r(w) = w$.

1. Siano $w$ e $v$ parole della stessa collana, e sia $t_{r_0}(w) = v$. Dimostra che $t_r(w) = v$ esattamente quando $t_{r - r_0}(w) = w$, con $r - r_0$ preso mod $n$. Deduci che $\operatorname{st}(w) \cdot \lvert C \rvert = n$, dove $C$ è la collana di $w$.
2. Conta le coppie $(r, w)$ con $t_r(w) = w$ in due modi, e dimostra il lemma di Burnside: il numero di collane è
$$ \frac{1}{n} \sum_{r = 0}^{n - 1} \operatorname{fix}(r) . $$
3. Dimostra che $\operatorname{fix}(r) = k^{\gcd(r, n)}$, con $\gcd(0, n) = n$. (Suggerimento: $t_r(w) = w$ significa $w_i = w_{i + r}$ per ogni $i$, mod $n$; le posizioni $i$ e $j$ sono allora costrette a contenere la stessa lettera esattamente quando $i \equiv j$ mod $\gcd(r, n)$.)
4. Conta le collane con 4 perline e con 6 perline in 2 colori, e confronta con la @fig:necklace-rotations.
5. Sia $p$ un primo. Dimostra che esistono $(k^p - k)/p + k$ collane con $p$ perline in $k$ colori, e deduci che $p$ divide $k^p - k$.
:::

## Parliamone

- Spiega a un amico la differenza tra $26^3$ e $26 \cdot 25 \cdot 24$, usando come esempi il codice di un lucchetto e un podio.
- La dimostrazione del @thm:count-combinations divide per $k!$, e i dadi della Sezione 3 mostrano che la divisione può fallire. Discuti cosa hanno in comune i due casi e in cosa differiscono.
- Scegli una cella della @fig:twelvefold-way e inventa un problema della vita quotidiana che vi rientri. Chiedi a un compagno di trovare la cella.
- La formula $\binom{n}{k} = n! / (k! \, (n-k)!)$ o la regola di Tartaglia è una migliore definizione di $\binom{n}{k}$? Discuti cosa rende facile ciascuna.
- Discuti perché un programma che elenca tutte le permutazioni è utile anche quando una formula dà il loro numero.
