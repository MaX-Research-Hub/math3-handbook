---
title: Soluzioni
source: content/D1-discrete-mathematics/05-inclusion-exclusion/solutions.md
source_hash: "adbda2a5"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ie-two-three
1. Per la @prop:ie-two-sets, $25 + 20 - 10 = 35$ persone amano il tè o il caffè, quindi $40 - 35 = 5$ non amano nessuno dei due.
2. Ci sono 15 multipli di 4 e 10 multipli di 6. I multipli comuni sono i multipli di 12 e ce ne sono 5. Quindi $15 + 10 - 5 = 20$.
3. Per l'@eq:ie-three, $\lvert A \cup B \cup C \rvert = 30 - 12 + 2 = 20$.
:::

::: answer chk:ie-general
1. Per $n = 4$, l'@eq:ie-general diventa $\lvert U \rvert - \sum_i \lvert A_i \rvert + \sum_{i < j} \lvert A_i \cap A_j \rvert - \sum_{i < j < k} \lvert A_i \cap A_j \cap A_k \rvert + \lvert A_1 \cap A_2 \cap A_3 \cap A_4 \rvert$. Ha $1 + 4 + 6 + 4 + 1 = 16 = 2^4$ termini.
2. Sia $A_i$ l'insieme delle parole senza la lettera $i$. Allora $\lvert A_J \rvert = (3 - \lvert J \rvert)^4$ e il @cor:ie-symmetric dà $3^4 - 3 \cdot 2^4 + 3 \cdot 1^4 - 0 = 81 - 48 + 3 = 36$.
3. Un elemento appartiene a $A_J$ per ciascuno dei $2^5 = 32$ sottoinsiemi $J$ delle sue 5 proprietà. I suoi contributi sommano a $(1 - 1)^5 = 0$.
:::

::: answer chk:ie-derangements
1. 231 e 312.
2. $D_7 = 7 \cdot D_6 - 1 = 7 \cdot 265 - 1 = 1854$, come nella tabella.
3. Per l'@ex:ie-fixed-points, $\binom{5}{2} D_3 = 10 \cdot 2 = 20$.
:::

::: answer chk:ie-surjections
1. $\operatorname{Sur}(4, 2) = 2^4 - 2 \cdot 1^4 + 0 = 14$. Direttamente: delle $2^4 = 16$ funzioni da $[4]$ a $[2]$, solo le due funzioni costanti non sono suriettive.
2. $\operatorname{Sur}(5, 3) = 3^5 - 3 \cdot 2^5 + 3 \cdot 1^5 - 0 = 243 - 96 + 3 = 150$, e $S(5, 3) = 150 / 3! = 25$.
3. Una ripartizione in squadre con nomi è una suriezione dalle 5 persone sui 3 nomi, quindi ci sono $\operatorname{Sur}(5, 3) = 150$ modi.
:::

::: answer chk:ie-totient
1. $\varphi(36) = 36 \cdot \frac12 \cdot \frac23 = 12$, $\varphi(49) = 49 \cdot \frac67 = 42$ e $\varphi(210) = 210 \cdot \frac12 \cdot \frac23 \cdot \frac45 \cdot \frac67 = 48$.
2. Un tale $n$ ha un divisore $d$ con $1 < d < n$. Allora $d$ e $n$ sono due numeri in $[n]$ che non sono coprimi con $n$, quindi $\varphi(n) \le n - 2$. Per $n = 4$ vale l'uguaglianza.
3. La frazione $m/60$ è ridotta ai minimi termini esattamente quando $\gcd(m, 60) = 1$, quindi ce ne sono $\varphi(60) = 60 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 16$.
:::

::: answer chk:ie-bonferroni
1. Nell'@ex:ie-none-of-three, $S_0 = 100$, $S_1 = 103$, $S_2 = 32$ e $S_3 = 3$. Per $t = 1$ la stima è $100 - 103 = -3 \le 26$, e per $t = 2$ è $-3 + 32 = 29 \ge 26$.
2. Per le dismutazioni $S_j = \binom{5}{j} (5 - j)! = 5!/j!$, quindi le somme parziali divise per $5!$ sono $\sum_{j \le t} (-1)^j / j!$. Per $t = 2$ si ha $1 - 1 + \frac12 = \frac12$, una stima dall'alto, e per $t = 3$ si ha $\frac12 - \frac16 = \frac13$, una stima dal basso. Infatti $\frac13 < \frac{44}{120} < \frac12$.
3. Per ogni $t \ge 2$. L'errore nella dimostrazione del @thm:bonferroni è una somma dei numeri $\binom{m(x) - 1}{t}$ con $1 \le m(x) \le 2$, e questi sono 0 per $t \ge 2$.
:::

## Esercizi

::: solution exr:ie-survey
1. Per la @prop:ie-two-sets, $28 + 20 - 12 = 36$ persone bevono caffè o tè, quindi $50 - 36 = 14$ non bevono nessuno dei due.
2. $28 - 12 = 16$.
3. Caffè ma non tè, 16, più tè ma non caffè, $20 - 12 = 8$, dà 24.
:::

::: solution exr:ie-divisible-120
1. Ci sono 60, 40 e 24 multipli di 2, 3 e 5; 20, 12 e 8 multipli di 6, 10 e 15; e 4 multipli di 30. Per l'@eq:ie-three, $(60 + 40 + 24) - (20 + 12 + 8) + 4 = 88$.
2. Ci sono 30 multipli di 4 e 20 di 6. I multipli comuni sono i multipli di 12 e ce ne sono 10. Quindi $30 + 20 - 10 = 40$.
3. Ci sono 20, 12 e 8 multipli di 6, 10 e 15. Il minimo comune multiplo di due qualsiasi tra 6, 10 e 15 è 30, e lo è anche quello di tutti e tre. Quindi ogni intersezione è l'insieme dei 4 multipli di 30, e il conteggio è $(20 + 12 + 8) - (4 + 4 + 4) + 4 = 32$.
:::

::: solution exr:ie-small-derangements
1. Si sceglie il punto fisso, poi si fa una dismutazione degli altri tre: 1342, 1423, 3241, 4213, 2431, 4132, 2314 e 3124. Ce ne sono $8 = 4 \cdot D_3$, come nell'@ex:ie-fixed-points.
2. $D_9 = 9 \cdot 14833 - 1 = 133496$ e $D_{10} = 10 \cdot 133496 + 1 = 1334961$, come nell'uscita del programma.
3. $D_5 = 120 - 120 + 60 - 20 + 5 - 1 = 44$.
:::

::: solution exr:ie-totient-values
- $45 = 3^2 \cdot 5$, quindi $\varphi(45) = 45 \cdot \frac23 \cdot \frac45 = 24$.
- 97 è primo, quindi $\varphi(97) = 96$.
- $360 = 2^3 \cdot 3^2 \cdot 5$, quindi $\varphi(360) = 360 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 96$.
- $\varphi(1001) = 1001 \cdot \frac67 \cdot \frac{10}{11} \cdot \frac{12}{13} = 6 \cdot 10 \cdot 12 = 720$.
- $1024 = 2^{10}$, quindi $\varphi(1024) = 512$.
:::

::: solution exr:ie-none-of-235
Siano $A$, $B$, $C$ i multipli di 2, 3 e 5 in $[1000]$. Allora $\lvert A \rvert = 500$, $\lvert B \rvert = 333$, $\lvert C \rvert = 200$, $\lvert A \cap B \rvert = 166$, $\lvert A \cap C \rvert = 100$, $\lvert B \cap C \rvert = 66$ e $\lvert A \cap B \cap C \rvert = 33$.

1. $\lvert A \cup B \cup C \rvert = 1033 - 332 + 33 = 734$, quindi $1000 - 734 = 266$. Questo è il conteggio del programma nella Sezione 2.
2. $\lvert A \cup B \rvert = 500 + 333 - 166 = 667$. I numeri di $A \cup B$ divisibili per 5 formano $(A \cap C) \cup (B \cap C)$, con $100 + 66 - 33 = 133$ elementi. Quindi la risposta è $667 - 133 = 534$.
3. I numeri che stanno solo in $A$ sono $500 - 166 - 100 + 33 = 267$. Allo stesso modo quelli che stanno solo in $B$ sono $333 - 166 - 66 + 33 = 134$, e quelli che stanno solo in $C$ sono $200 - 100 - 66 + 33 = 67$. Il totale è $267 + 134 + 67 = 468$.
:::

::: solution exr:ie-derangement-recurrence
Sia $\sigma$ una dismutazione di $[n]$ e $i = \sigma(n)$. Allora $i \ne n$, quindi ci sono $n - 1$ scelte per $i$. Fissa $i$.

Se $\sigma(i) = n$, allora $\sigma$ scambia $i$ e $n$, ed è una dismutazione degli altri $n - 2$ elementi. Ogni dismutazione di quegli elementi dà una tale $\sigma$, quindi questo caso ha $D_{n-2}$ elementi.

Se $\sigma(i) \ne n$, sia $k = \sigma^{-1}(n)$, quindi $k \ne i$ e $k \ne n$. Definisci $\tau$ su $[n-1]$ ponendo $\tau(k) = i$ e $\tau(j) = \sigma(j)$ per $j \ne k$. Allora $\tau$ è una biiezione di $[n-1]$: il valore $n$ che $\sigma$ assume su $[n-1]$ è sostituito dal valore $i$, che $\sigma$ assume solo in $n$. Non ha punti fissi, poiché $\tau(k) = i \ne k$. Viceversa, da una dismutazione $\tau$ di $[n-1]$ si risale a $\sigma$: sia $k = \tau^{-1}(i)$ e poni $\sigma(k) = n$, $\sigma(n) = i$ e $\sigma(j) = \tau(j)$ altrimenti. Allora $\sigma(i) = \tau(i) \ne n$. Quindi questo caso ha $D_{n-1}$ elementi.

La somma sulle $n - 1$ scelte di $i$ dà $D_n = (n - 1)(D_{n-1} + D_{n-2})$. Per esempio $D_5 = 4 (9 + 2) = 44$.
:::

::: solution exr:ie-secret-santa
1. Le estrazioni sono le $6! = 720$ permutazioni e in una dismutazione nessuno estrae il proprio nome. La probabilità è $D_6 / 6! = 265/720 \approx 0.368$.
2. Per l'@ex:ie-fixed-points, $6 D_5 = 264$ permutazioni hanno esattamente un punto fisso. La probabilità è $264/720 \approx 0.367$.
3. Le probabilità sono $D_n / n!$ e $n D_{n-1} / n!$. Per la @prop:ie-derangement-step, $D_n - n D_{n-1} = (-1)^n$, quindi le probabilità differiscono di $1/n!$. La prima è la maggiore quando $n$ è pari.
:::

::: solution exr:ie-digit-strings
1. Come nell'@ex:ie-digits, con $A_i$ le stringhe senza la cifra $i$: $10^6 - 3 \cdot 9^6 + 3 \cdot 8^6 - 7^6 = 1\,000\,000 - 1\,594\,323 + 786\,432 - 117\,649 = 74\,460$.
2. Le stringhe che non usano nessuna delle tre cifre usano le altre 7, quindi $10^6 - 7^6 = 882\,351$ ne contengono almeno una.
:::

::: solution exr:ie-surjection-small
1. $\operatorname{Sur}(7, 3) = 3^7 - 3 \cdot 2^7 + 3 \cdot 1^7 - 0 = 2187 - 384 + 3 = 1806$.
2. Dimensioni 5, 1, 1: si sceglie il blocco di 5, in $\binom{7}{5} = 21$ modi. Dimensioni 4, 2, 1: $\frac{7!}{4! \, 2! \, 1!} = 105$, poiché i blocchi hanno dimensioni diverse. Dimensioni 3, 3, 1: $\frac{7!}{3! \, 3! \, 1!} = 140$ scelte ordinate, e i due blocchi di dimensione 3 possono essere scambiati, quindi 70. Dimensioni 3, 2, 2: $\frac{7!}{3! \, 2! \, 2!} / 2 = 105$. La somma è $21 + 105 + 70 + 105 = 301$, e $1806 / 6 = 301$.
3. Un'assegnazione è una suriezione dai 7 lavori ai 4 lavoratori, quindi ci sono $\operatorname{Sur}(7, 4) = 4^7 - 4 \cdot 3^7 + 6 \cdot 2^7 - 4 = 16384 - 8748 + 768 - 4 = 8400$ modi.
:::

::: solution exr:ie-derangements-compute
I test di `examples/D1/sieve` svolgono la parte 1 in Go: elencano tutte le permutazioni di $[n]$ per $n \le 9$, contano quelle senza punti fissi e confrontano con `Derangements`. Per contare per numero $k$ di punti fissi, si mantiene un array di $n + 1$ contatori e si aggiunge 1 al contatore di $k$ per ogni permutazione. Per $n = 5$ i conteggi per $k = 0, \dots, 5$ sono 44, 45, 20, 10, 0 e 1, che sono i numeri $\binom{5}{k} D_{5-k}$ dell'@ex:ie-fixed-points.

Il programma esegue un numero costante di operazioni per permutazione in media, quindi il suo tempo cresce come $n!$. Passare da $n = 9$ a $n = 11$ moltiplica il tempo per $10 \cdot 11 = 110$. La formula richiede solo $n$ passi.
:::

::: solution exr:ie-totient-lean
Una dimostrazione è la seguente.

```lean
import Mathlib

example : Nat.totient 8 = 4 := by
  simpa using Nat.totient_prime_pow Nat.prime_two (show 0 < 3 by norm_num)

example (p a : ℕ) (hp : p.Prime) (ha : 1 ≤ a) :
    Nat.totient (p ^ a) = p ^ a - p ^ (a - 1) := by
  rw [Nat.totient_prime_pow hp ha, Nat.mul_sub_one, pow_sub_one_mul (by omega : a ≠ 0)]
```

Nella prima dimostrazione il lemma dà `φ (2 ^ 3) = 2 ^ (3 - 1) * (2 - 1)`, e `simpa` calcola entrambi i membri come `φ 8 = 4`. Nella seconda, le riscritture trasformano `p ^ (a - 1) * (p - 1)` in `p ^ (a - 1) * p - p ^ (a - 1)` e poi in `p ^ a - p ^ (a - 1)`.
:::

::: solution exr:ie-exactly-k
1. Suggerimento: un elemento con $m$ proprietà appartiene a $\binom{m}{j}$ insiemi $A_J$ con $\lvert J \rvert = j$. Quindi aggiunge $\sum_j (-1)^{j-k} \binom{j}{k} \binom{m}{j} = \binom{m}{k} \sum_{i} (-1)^i \binom{m-k}{i}$ al secondo membro, con $i = j - k$. Questo è $\binom{m}{k} (1 - 1)^{m-k}$, che vale 1 quando $m = k$ e 0 altrimenti.
2. Qui $S_j = \binom{n}{j} (n - j)! = n!/j!$. Allora $N_k = \sum_{j \ge k} (-1)^{j-k} \frac{j!}{k! \, (j-k)!} \cdot \frac{n!}{j!} = \frac{n!}{k!} \sum_{i=0}^{n-k} \frac{(-1)^i}{i!}$, e per l'@eq:ie-derangements questo è $\frac{n!}{k! \, (n-k)!} D_{n-k} = \binom{n}{k} D_{n-k}$.
:::

::: solution exr:ie-surjection-formula
1. Suggerimento: una funzione con immagine di dimensione $j$ è una scelta dell'immagine, in $\binom{k}{j}$ modi, e una suriezione su di essa.
2. $\operatorname{Sur}(n, 0) = 0$ per $n \ge 1$ e $\operatorname{Sur}(n, 1) = 1$. Quindi $2^n = 2 + \operatorname{Sur}(n, 2)$ dà $\operatorname{Sur}(n, 2) = 2^n - 2$, e $3^n = 3 + 3 (2^n - 2) + \operatorname{Sur}(n, 3)$ dà $\operatorname{Sur}(n, 3) = 3^n - 3 \cdot 2^n + 3$.
3. Suggerimento: $n$ elementi in $n - 1$ blocchi non vuoti lasciano spazio per un solo blocco di due elementi, e quella coppia determina la partizione. Per $n = 4$, $\operatorname{Sur}(4, 3) / 3! = 36/6 = 6 = \binom{4}{2}$.
:::

::: solution exr:ie-totient-product
1. Suggerimento: quando $\gcd(m, n) = 1$, i primi di $mn$ sono quelli di $m$ e quelli di $n$, e nessun primo compare in entrambe le liste. Quindi il prodotto nell'@eq:ie-totient si spezza in un prodotto per $m$ e uno per $n$. Se un primo $p$ divide sia $m$ che $n$, il fattore $1 - 1/p$ compare una volta in $\varphi(mn)$ ma due volte in $\varphi(m) \varphi(n)$.
2. Suggerimento: i numeri $m \in [n]$ con $\gcd(m, n) = d$ sono gli $m = d m'$ con $m' \in [n/d]$ e $\gcd(m', n/d) = 1$. Quindi ce ne sono $\varphi(n/d)$, e al variare di $d$ tra i divisori di $n$, lo stesso vale per $n/d$.
3. I divisori di 30 sono 1, 2, 3, 5, 6, 10, 15 e 30, e $1 + 1 + 2 + 4 + 2 + 4 + 8 + 8 = 30$.
:::

::: solution exr:ie-no-successions
1. Suggerimento: in una permutazione di $A_J$, ogni $i \in J$ è incollato a $i + 1$. Le sequenze di numeri incollati formano $n - \lvert J \rvert$ blocchi, e le permutazioni di $A_J$ sono gli ordini di questi blocchi.
2. Per il @cor:ie-symmetric la risposta è $\sum_j (-1)^j \binom{n-1}{j} (n - j)!$. Per $n = 4$: $24 - 3 \cdot 6 + 3 \cdot 2 - 1 = 11$. Per $n = 5$: $120 - 4 \cdot 24 + 6 \cdot 6 - 4 \cdot 2 + 1 = 53$.
:::

::: solution exr:ie-union-bounds
1. Suggerimento: $\lvert B \cup A_{n+1} \rvert \le \lvert B \rvert + \lvert A_{n+1} \rvert$ con $B = A_1 \cup \dots \cup A_n$.
2. Suggerimento: scrivi $\lvert B \cup A_{n+1} \rvert = \lvert B \rvert + \lvert A_{n+1} \rvert - \lvert B \cap A_{n+1} \rvert$. Usa l'ipotesi induttiva per $\lvert B \rvert$, e la parte 1 per $B \cap A_{n+1} = \bigcup_{i \le n} (A_i \cap A_{n+1})$.
3. Suggerimento: un elemento che appartiene a $m$ degli insiemi aggiunge $m - \binom{m}{2}$ al secondo membro, e questo vale 1 per $m = 1, 2$ e 0 per $m = 3$. Quattro copie dell'insieme $\{1\}$ danno $4 - 6 = -2$.
:::

::: solution exr:ie-menage
1. Suggerimento: una volta che le donne sono sedute, le $n$ sedie libere sono fissate. Numera le donne $1, \dots, n$ attorno al tavolo in modo che le sedie libere ai due lati della donna $i$ siano le sedie $i$ e $i + 1$ per gli uomini. Il marito della donna $i$ non può sedersi su nessuna delle due.
2. Suggerimento: su una fila di $r$ punti, $k$ coppie di vicini disgiunte si possono scegliere in $\binom{r - k}{k}$ modi: si riduce ogni coppia a un punto. Sulla circonferenza, si distingue se la coppia $\{2n, 1\}$ è usata, e si aggiunge $\binom{2n - k}{k} + \binom{2n - k - 1}{k - 1} = \frac{2n}{2n - k} \binom{2n - k}{k}$.
3. Suggerimento: ci sono $2n$ condizioni vietate $\sigma(i) = i$ e $\sigma(i) = i + 1$. Si dispongono su una circonferenza nell'ordine $\sigma(1) = 1$, $\sigma(1) = 2$, $\sigma(2) = 2$, $\sigma(2) = 3$, e così via. Due condizioni vicine su questa circonferenza non possono coesistere, e un insieme di $k$ condizioni senza due vicine vale per $(n - k)!$ permutazioni. Questi insiemi corrispondono agli insiemi di $k$ coppie disgiunte di vicini della parte 2, unendo ogni punto scelto con il successivo. Poi si usa il @thm:inclusion-exclusion. I valori sono $U_3 = 1$, $U_4 = 2$, $U_5 = 13$, e $M_4 = 2 \cdot 4! \cdot 2 = 96$.
:::
