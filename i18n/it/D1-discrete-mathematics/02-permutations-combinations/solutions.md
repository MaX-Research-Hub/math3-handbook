---
title: Soluzioni
source: content/D1-discrete-mathematics/02-permutations-combinations/solutions.md
source_hash: "95fb053a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sel-arrangements
1. Un'iniezione da {presidente, segretario} ai 10 membri: $10^{\underline{2}} = 10 \cdot 9 = 90$ modi.
2. $6^{\underline{3}} = 6 \cdot 5 \cdot 4 = 120$, le disposizioni di 3 fra 6. Inoltre $7!/4! = 7 \cdot 6 \cdot 5 = 210 = 7^{\underline{3}}$, le disposizioni di 3 fra 7.
3. L'ultima ascesa è $1 < 4$ in posizione 1. L'ultima voce maggiore di 1 è il 2 in posizione 4. Lo scambio dà 2431, e l'inversione della coda dà 2134.
:::

::: answer chk:sel-selections
1. $\binom{8}{3} = \frac{8 \cdot 7 \cdot 6}{6} = 56$, e anche $\binom{8}{5} = 56$: la complementazione è una biiezione dai sottoinsiemi di cardinalità 3 a quelli di cardinalità 5 di $[8]$.
2. Una pizza è un sottoinsieme di cardinalità 3 dei 9 condimenti, quindi ci sono $\binom{9}{3} = 84$ pizze.
3. $\binom{6}{3} = 20$.
:::

::: answer chk:sel-repetition
1. Un 5-multinsieme su 4 tipi di monete: $\binom{4 + 5 - 1}{5} = \binom{8}{3} = 56$ modi.
2. Per il @cor:sel-positive, $\binom{6}{2} = 15$.
3. Nessuna stella per il tipo 1, due per il tipo 2, quattro per il tipo 3, nessuna per il tipo 4: $\mid \star \star \mid \star \star \star \star \mid$.
:::

::: answer chk:sel-multinomial
1. LEVEL ha due L, due E e una V, quindi $\frac{5!}{2! \, 2! \, 1!} = 30$ anagrammi.
2. $\binom{6}{2, 3, 1} = \frac{720}{2 \cdot 6 \cdot 1} = 60$.
3. Un collocamento di 9 oggetti distinti in 3 scatole etichettate con 3 in ciascuna: $\binom{9}{3, 3, 3} = \frac{9!}{3! \, 3! \, 3!} = 1680$.
:::

::: answer chk:sel-circular
1. $7! = 5040$.
2. La dimostrazione richiede che le $n$ rotazioni di ogni oggetto siano diverse. Per una disposizione a tavola questo vale poiché una persona fissa occupa $n$ posti diversi. Per la parola 0000 tutte le rotazioni danno la stessa parola, e per 0101 appaiono solo due parole diverse.
3. 000, 001, 011 e 111, quindi 4 collane. Le classi hanno dimensioni 1, 3, 3 e 1.
:::

::: answer chk:sel-twelvefold
1. Palline distinte (lettere), scatole distinte (cassette), almeno una per scatola: $3! \, S(4, 3)$. Una partizione di 4 lettere in 3 blocchi non vuoti ha un blocco di 2, quindi $S(4, 3) = \binom{4}{2} = 6$, e il conteggio è 36.
2. Palline identiche (monete), scatole distinte (persone), qualsiasi collocamento: $\binom{3 + 8 - 1}{8} = \binom{10}{2} = 45$.
3. Palline e scatole identiche, al più una per scatola: $[4 \le 4] = 1$.
:::

## Esercizi

::: solution exr:sel-club
1. $12^{\underline{3}} = 12 \cdot 11 \cdot 10 = 1320$.
2. $\binom{12}{3} = 1320 / 6 = 220$.
3. Scegli il comitato, poi il suo presidente: $220 \cdot 3 = 660$. Oppure scegli il presidente, poi 2 fra gli altri 11: $12 \cdot \binom{11}{2} = 12 \cdot 55 = 660$.
:::

::: solution exr:sel-seatings
1. $6! = 720$.
2. Incolla Ana e Ben in un unico blocco. I 5 blocchi si dispongono in fila in $5! = 120$ modi, e i due nel blocco in 2 ordini, per 240 modi.
3. $5! = 120$ per la @prop:sel-round-table.
:::

::: solution exr:sel-anagrams
1. BANANA ha una B, tre A e due N: $\frac{6!}{1! \, 3! \, 2!} = 60$.
2. LETTER ha una L, due E, due T e una R: $\frac{6!}{2! \, 2!} = 180$.
3. Dopo la B vengono gli anagrammi di ANANA: $\frac{5!}{3! \, 2!} = 10$.
:::

::: solution exr:sel-poker
1. Scegli il valore delle quattro carte in 13 modi e la quinta carta fra le altre 48: $13 \cdot 48 = 624$.
2. Scegli il valore del tris (13 modi) e 3 dei suoi 4 semi ($\binom{4}{3} = 4$), poi il valore della coppia (12 modi) e 2 dei suoi semi ($\binom{4}{2} = 6$): $13 \cdot 4 \cdot 12 \cdot 6 = 3744$.
3. Un full, poiché $3744 > 624$. I valori del tris e della coppia svolgono ruoli diversi: tre re e due cinque non è tre cinque e due re. Quindi moltiplichiamo per 13 e per 12 e non usiamo $\binom{13}{2}$.
:::

::: solution exr:sel-paths-through
1. $\binom{10}{4} = 210$ per la @prop:sel-lattice-paths.
2. Un cammino attraverso $(3, 2)$ è un cammino verso $(3, 2)$, con 3 passi E e 2 passi N, seguito da un cammino da $(3, 2)$ a $(6, 4)$, con 3 passi E e 2 passi N. La regola del prodotto dà $\binom{5}{2} \binom{5}{2} = 100$.
3. $210 - 100 = 110$.
:::

::: solution exr:sel-nonneg-solutions
1. $\binom{4 + 10 - 1}{3} = \binom{13}{3} = 286$.
2. $\binom{9}{3} = 84$ per il @cor:sel-positive.
3. Le soluzioni con $x_1 \ge 3$ corrispondono, ponendo $y_1 = x_1 - 3$, alle soluzioni non negative di $y_1 + x_2 + x_3 + x_4 = 7$, che sono $\binom{10}{3} = 120$. Quindi $286 - 120 = 166$ soluzioni hanno $x_1 \le 2$.
:::

::: solution exr:sel-dice
1. Una faccia: 6 risultati. Due facce: scegli la faccia che appare due volte (6 modi) e l'altra faccia (5 modi), per 30 risultati. Tre facce: $\binom{6}{3} = 20$ risultati. Infatti $6 + 30 + 20 = 56$.
2. Un risultato con una faccia deriva da 1 lancio colorato. Un risultato come 1, 1, 2 deriva da 3, uno per ogni colore del dado che mostra 2. Un risultato con tre facce deriva da $3! = 6$.
3. $6 \cdot 1 + 30 \cdot 3 + 20 \cdot 6 = 6 + 90 + 120 = 216$.
:::

::: solution exr:sel-couples
Sistema prima i quattro uomini, contando le rotazioni come equivalenti: $3! = 6$ modi per la @prop:sel-round-table. Questo fissa il tavolo, quindi i quattro spazi fra gli uomini sono ora posti distinti, e le quattro donne li riempiono in $4! = 24$ modi. La risposta è $6 \cdot 24 = 144$.
:::

::: solution exr:sel-chair-identity
Sia $X$ l'insieme delle coppie (comitato, presidente) con un comitato di $k$ persone fra $n$ e un presidente fra i suoi membri. Scegli prima il comitato e poi il presidente: $\lvert X \rvert = \binom{n}{k} \cdot k$. Scegli prima il presidente, fra $n$ persone, e poi le altre $k - 1$ persone fra le $n - 1$ rimanenti: $\lvert X \rvert = n \binom{n - 1}{k - 1}$. I due conteggi sono uguali.
:::

::: solution exr:sel-no-consecutive
1. 135, 136, 137, 146, 147, 157, 246, 247, 257, 357, dieci sottoinsiemi.
2. Poiché $a_{i+1} \ge a_i + 2$, si ha $b_{i+1} = a_{i+1} - i \ge a_i + 2 - i = b_i + 1$, quindi i $b_i$ crescono. Inoltre $b_1 = a_1 \ge 1$ e $b_k = a_k - k + 1 \le n - k + 1$. Quindi $\{b_1, \dots, b_k\}$ è un sottoinsieme di cardinalità $k$ di $[n - k + 1]$. L'inversa manda un sottoinsieme $\{b_1 < \dots < b_k\}$ di $[n - k + 1]$ in $\{b_i + i - 1\}$. I suoi elementi soddisfano $a_{i+1} - a_i = b_{i+1} - b_i + 1 \ge 2$ e $a_k \le n$, quindi non ha due elementi consecutivi, e le due applicazioni si annullano a vicenda.
3. Per la parte 2 e il @thm:count-combinations, $\binom{n - k + 1}{k}$. Per $n = 7$ e $k = 3$ ottieni $\binom{5}{3} = 10$, come nella parte 1.
:::

::: solution exr:sel-multiset-shift
Sia $c_i = a_i + i - 1$. Poiché $a_{i+1} \ge a_i$, si ha $c_{i+1} = a_{i+1} + i \ge a_i + i = c_i + 1$, quindi i $c_i$ sono distinti e crescenti. Inoltre $1 \le c_1$ e $c_k \le n + k - 1$. Quindi l'immagine è un sottoinsieme di cardinalità $k$ di $[n + k - 1]$. Viceversa, per un sottoinsieme $\{c_1 < \dots < c_k\}$ di $[n + k - 1]$, poni $a_i = c_i - i + 1$. Allora $a_{i+1} - a_i = c_{i+1} - c_i - 1 \ge 0$, $a_1 \ge 1$ e $a_k \le n$, quindi $a_1 \le \dots \le a_k$ è un $k$-multinsieme su $[n]$. Le due applicazioni si annullano a vicenda, quindi il numero di $k$-multinsiemi è $\binom{n + k - 1}{k}$.
:::

::: solution exr:sel-multinomial-recurrence
1. Sia $W$ l'insieme delle parole con $k_i$ copie di $a_i$ per ogni $i$. Dividi $W$ per la prima lettera. Le parole che iniziano con $a_i$ sono $a_i$ seguita da una parola di lunghezza $n - 1$ con $k_i - 1$ copie di $a_i$ e $k_j$ copie di $a_j$ per $j \ne i$. Per il @thm:multinomial-count ce ne sono $\binom{n - 1}{k_1, \dots, k_i - 1, \dots, k_m}$. La regola della somma dà l'identità.
2. Se $k_i = 0$, nessuna parola inizia con $a_i$, quindi il termine relativo a $i$ va eliminato. Con la convenzione che un coefficiente multinomiale con una voce negativa sia 0, l'identità vale per tutti i $k_i \ge 0$ con somma $n \ge 1$.
3. Qui $k = (k_1, \dots, k_m)$ è una lista di esponenti, e $x^k = x_1^{k_1} \cdots x_m^{k_m}$. Per $n = 0$ entrambi i membri valgono 1. Sia $n \ge 1$ e sia $s = x_1 + \cdots + x_m$. Per induzione, $s^{n-1}$ è la somma di $\binom{n-1}{j_1, \dots, j_m} x^{j}$ sulle liste $j$ di somma $n - 1$, dove $x^{j} = x_1^{j_1} \cdots x_m^{j_m}$. Moltiplica per $s$. Il termine $x^k$, con $k$ una lista di somma $n$, deriva da $x^{j} x_i$ esattamente quando $j$ è $k$ con $k_i$ diminuito di 1. Quindi il coefficiente di $x^k$ in $s^n$ è la somma su $i$ con $k_i \ge 1$ di $\binom{n - 1}{k_1, \dots, k_i - 1, \dots, k_m}$, che è $\binom{n}{k_1, \dots, k_m}$ per le parti 1 e 2.
:::

::: solution exr:sel-rooks
1. Ogni riga contiene esattamente una torre, e la torre della riga $i$ si trova nella colonna $\sigma(i)$, dove $\sigma$ è una permutazione di $[8]$. Quindi ci sono $8! = 40\,320$ modi.
2. Primo metodo: scegli le $k$ righe in $\binom{n}{k}$ modi e le $k$ colonne in $\binom{n}{k}$ modi, poi una biiezione dalle righe scelte alle colonne scelte in $k!$ modi. Secondo metodo: scegli le $k$ righe, e poi, dalla riga in alto verso il basso, un'iniezione dalle righe scelte alle $n$ colonne, in $n^{\underline{k}}$ modi. I due coincidono, poiché $\binom{n}{k} k! = n^{\underline{k}}$ per il @thm:count-combinations. Per esempio, 3 torri su una scacchiera $4 \times 4$ si dispongono in $16 \cdot 6 = 4 \cdot 24 = 96$ modi.
:::

::: solution exr:sel-lex-rank
1. Le permutazioni che iniziano con 1 o 2 occupano le posizioni da 1 a 12. Fra quelle che iniziano con 3, le code in ordine sono 124, 142, 214, e così via, quindi 3142 è in posizione $12 + 2 = 14$.
2. Il programma stampa 51342.
3. Ogni prima lettera avvia un blocco di $(n - 1)!$ permutazioni consecutive, poiché le code sono le permutazioni delle altre $n - 1$ lettere. Quindi la posizione $r$ si trova nel blocco $\lfloor (r - 1)/(n - 1)! \rfloor$, numerato da 0. Per $n = 5$ e $r = 100$: $99 = 4 \cdot 24 + 3$, quindi la prima lettera è 5, e la coda è in posizione $3 + 1 = 4$ nell'elenco delle permutazioni di $\{1, 2, 3, 4\}$. Poi $3 = 0 \cdot 6 + 3$ dà 1, $3 = 1 \cdot 2 + 1$ dà la seconda lettera 3 di $\{2, 3, 4\}$, $1 = 1 \cdot 1 + 0$ dà la seconda lettera 4 di $\{2, 4\}$, e 2 resta. Quindi la permutazione è 51342.
:::

::: solution exr:sel-injections-lean
```lean
import Mathlib

example : Fintype.card (Fin 3 ↪ Fin 8) = 336 := by
  rw [Fintype.card_embedding_eq, Fintype.card_fin, Fintype.card_fin]
  rfl

theorem card_injections (k n : ℕ) :
    Fintype.card (Fin k ↪ Fin n) = n.descFactorial k := by
  simp [Fintype.card_embedding_eq]
```
Nella prima dimostrazione, le riscritture trasformano l'obiettivo in `Nat.descFactorial 8 3 = 336`, che Lean verifica calcolando.
:::

::: solution exr:sel-burnside
1. Se $t_r(w) = v$, allora $t_{r - r_0}(w) = t_{-r_0}(t_r(w)) = t_{-r_0}(v) = w$, poiché $t_{-r_0}$ annulla $t_{r_0}$. Il viceversa procede allo stesso modo. Quindi le rotazioni che mandano $w$ in $v$ sono le $r_0 + s$ con $t_s(w) = w$, e ce ne sono $\operatorname{st}(w)$. Le $n$ rotazioni si dividono secondo la parola $t_r(w)$ che producono, che varia sulle $\lvert C \rvert$ parole di $C$, e ogni parola riceve $\operatorname{st}(w)$ rotazioni. Quindi $n = \lvert C \rvert \operatorname{st}(w)$.
2. Sia $P$ l'insieme delle coppie $(r, w)$ con $t_r(w) = w$. Contando per $r$ ottieni $\lvert P \rvert = \sum_r \operatorname{fix}(r)$. Contando per $w$ ottieni $\lvert P \rvert = \sum_w \operatorname{st}(w) = \sum_w n / \lvert C_w \rvert$, dove $C_w$ è la collana di $w$. Raggruppa le parole per collana: una collana $C$ aggiunge $\lvert C \rvert \cdot n / \lvert C \rvert = n$. Quindi $\lvert P \rvert = n N$, dove $N$ è il numero di collane, e $N = \frac1n \sum_r \operatorname{fix}(r)$.
3. Sia $g = \gcd(r, n)$. La condizione $w_{i+r} = w_i$ per ogni $i$ impone $w_i = w_j$ ogni volta che $j - i$ è un multiplo di $r$ modulo $n$. I multipli di $r$ modulo $n$ sono esattamente i multipli di $g$ modulo $n$, per l'identità di Bézout (F1, Capitolo 8). Quindi la parola deve essere costante su ciascuna delle $g$ classi di posizioni modulo $g$, e può assumere qualsiasi colore lì. Così $\operatorname{fix}(r) = k^g$.
4. Per $n = 4$: $\frac14 (2^4 + 2^1 + 2^2 + 2^1) = \frac{24}{4} = 6$, come nella @fig:necklace-rotations. Per $n = 6$: $\frac16 (2^6 + 2 + 2^2 + 2^3 + 2^2 + 2) = \frac{84}{6} = 14$.
5. Per $r = 0$, $\operatorname{fix}(0) = k^p$. Per $1 \le r < p$, $\gcd(r, p) = 1$ e $\operatorname{fix}(r) = k$. Quindi ci sono $\frac1p \bigl(k^p + (p - 1) k\bigr) = \frac{k^p - k}{p} + k$ collane. Questo numero è intero, quindi $p$ divide $k^p - k$. Questo è il piccolo teorema di Fermat, dimostrato per conteggio.
:::
