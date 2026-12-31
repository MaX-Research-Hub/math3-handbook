---
title: Soluzioni
source: content/D1-discrete-mathematics/14-ramsey/solutions.md
source_hash: "27e3f408"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ram-party
1. L'arco $\{i, j\}$ è rosso quando $i$ e $j$ hanno la stessa parità. Quindi $\{1, 3, 5\}$ è un triangolo rosso, così come $\{2, 4, 6\}$.
2. Prendi qualsiasi gruppo di sei persone tra le sette. Per il @thm:r33, fra queste sei ce ne sono tre che si conoscono tutte a vicenda o tre che non si conoscono affatto.
3. Due archi rossi e due archi blu.
:::

::: answer chk:ram-numbers
1. $R(3, 5) \le R(2, 5) + R(3, 4) \le 5 + 10 = 15$, e $R(4, 5) \le R(3, 5) + R(4, 4) \le 15 + 20 = 35$.
2. $\binom{8}{4} = 70$. La tabella dà $43 \le R(5, 5) \le 46$.
3. Un grafo $G$ ha una clique di dimensione $s$ o un insieme indipendente di dimensione $t$ esattamente quando il suo complementare ha un insieme indipendente di dimensione $s$ o una clique di dimensione $t$. Il complementare è una biiezione sui grafi con $n$ vertici.
:::

::: answer chk:ram-colors
1. $R(3, 3, 2) = 6$. Se qualche arco ha colore 3, è un $K_2$ di colore 3. Altrimenti la colorazione usa solo i colori 1 e 2, e con $R(3, 3) = 6$ vertici c'è per forza un triangolo. Su $K_5$, la colorazione dell'@ex:ram-k5 non ha nessuno dei due.
2. $R(3, 3, 3) \le R(3, R(3, 3)) = R(3, 6) = 18$, uno in più della @prop:ram-r333.
3. Un vertice di $K_{16}$ ha 15 archi, e per il principio dei cassetti si può garantire solo che $\lceil 15/3 \rceil = 5$ di essi abbiano lo stesso colore. Cinque vertici sono meno di $R(3, 3) = 6$.
:::

::: answer chk:ram-erdos
1. Per $k = 4, 10, 20$ la stima a blocchi è $9, 81, 361$ e la stima per conteggio è $4, 32, 1024$. La stima per conteggio è maggiore da $k = 16$ in poi, dove $2^8 = 256 > 225 = 15^2$.
2. $K_4$ ha 6 archi e $2^6 = 64$ colorazioni. Due di queste rendono monocromatico l'insieme dei quattro vertici: tutti rossi e tutti blu.
3. Il fattore $n^k$ deve essere compensato da $2^{-k^2/2}$. Con $n \le 2^{k/2}$, $n^k \le 2^{k^2/2}$. Con $n = 2^k$, $n^k = 2^{k^2}$ è troppo grande.
:::

::: answer chk:ram-schur
1. Diciamo che 1 sta nella classe $A$. Poiché $1 + 1 = 2$, il numero 2 sta nell'altra classe $B$, e poiché $2 + 2 = 4$, il numero 4 sta in $A$. Se 3 fosse in $A$, allora $1 + 3 = 4$ starebbe in $A$, quindi 3 sta in $B$. Ora $1 + 4 = 5$ esclude $5 \in A$, e $2 + 3 = 5$ esclude $5 \in B$.
2. Vedi l'@ex:ram-schur-check. La funzione `SumFree` dà la stessa risposta.
3. Se $x \equiv y \equiv 1 \pmod 3$, allora $x + y \equiv 2 \pmod 3$.
:::

::: answer chk:ram-infinite
1. La dimostrazione richiede infiniti passi. A ogni passo serve un nuovo vertice e una parte infinita, e il principio dei cassetti infinito si applica solo a un insieme infinito. Un $X_{i-1}$ finito e non vuoto potrebbe avere solo parti vuote dopo qualche passo.
2. I numeri pari formano un insieme rosso infinito. Non esiste un insieme blu infinito: tra tre numeri qualsiasi, due hanno la stessa parità, quindi un insieme blu ha al più 2 elementi.
3. I numeri blu sono $3, 4, 7, 8$. Le loro coppie determinano i terzi termini $5, 11, 13, 10, 12, 9$, e nessuno di questi è blu.
:::

## Esercizi

::: solution exr:ram-small-values
1. Sia $n = R(s', t')$. Ogni colorazione di $K_n$ ha un $K_{s'}$ rosso o un $K_{t'}$ blu, e questi contengono un $K_s$ rosso o un $K_t$ blu. Quindi $R(s, t) \le n$.
2. Colora di rosso gli archi interni a un blocco e di blu gli archi tra i blocchi. Una clique rossa sta in un blocco, quindi ha al più $s - 1$ vertici. Una clique blu ha i suoi vertici in blocchi diversi, quindi ha al più $t - 1$ vertici. Quindi $K_{(s-1)(t-1)}$ ha una colorazione buona.
3. $R(3, 5) \le R(2, 5) + R(3, 4) = 5 + 9 = 14$, e la parte 2 dà $R(3, 5) > 8$. La tabella dà $R(3, 5) = 14$, quindi qui la stima della ricorrenza è esatta.
:::

::: solution exr:ram-petersen
1. Gli archi esterni e quelli interni formano due cicli di lunghezza 5, che non hanno triangoli. Ogni vertice interno ha un vicino esterno, quindi un triangolo non può avere due vertici esterni e uno interno. Lo stesso vale per un vertice esterno e due interni.
2. $\{0, 2, 8, 9\}$.
3. I vertici esterni formano un ciclo $C_5$, e un insieme indipendente in $C_5$ ha al più 2 vertici. Lo stesso vale per i vertici interni.
4. La colorazione non ha triangolo rosso né $K_5$ blu, quindi $R(3, 5) > 10$.
:::

::: solution exr:ram-schur-small
1. $\{1, 4\}$, $\{2, 3\}$ e $\{5, 6, 7, 8\}$.
2. Le potenze di 2 non formano un insieme privo di somme, poiché $1 + 1 = 2$. Le potenze di 3 sì: $3^a + 3^a = 2 \cdot 3^a$ non è una potenza di 3, e per $a < b$, $3^a + 3^b = 3^a (1 + 3^{b-a})$ con $1 + 3^{b-a} > 1$ non divisibile per 3.
3. La somma di due suoi elementi è almeno $2n + 2$.
:::

::: solution exr:ram-infinite-examples
1. I multipli di 3 formano un insieme rosso infinito. Un insieme blu ha i suoi elementi in classi diverse modulo 3, quindi ha al più 3 elementi.
2. I numeri pari formano un insieme blu infinito, poiché una somma di due numeri pari distinti è pari e almeno 6. Un insieme rosso ha al più 2 elementi, poiché due tra tre numeri qualsiasi hanno somma pari e almeno 4.
3. I numeri $1, 10, 100, \dots$ formano un insieme blu infinito. Un insieme rosso sta tra i numeri con un numero fisso di cifre, quindi è finito.
:::

::: solution exr:ram-binomial-bound
1. $R(3, t) \le \binom{t + 1}{2} = t(t + 1)/2$.
2. Le stime sono $10$, $15$ e $21$, contro i valori veri $9$, $14$ e $18$.
3. La riga $2m$ del triangolo di Tartaglia ha $2m + 1$ voci con somma $4^m$, e $\binom{2m}{m}$ è la più grande di esse. Quindi $\binom{2m}{m} \ge 4^m / (2m + 1)$. Con $m = k - 1$, la stima dell'@eq:ram-binomial è almeno $4^{k-1} / (2k - 1)$. Per $c < 4$, il rapporto $4^{k-1} / ((2k - 1) c^k)$ cresce senza limite, quindi la stima binomiale non è al più una costante per $c^k$.
:::

::: solution exr:ram-multicolor-bound
1. Per $r = 1$, $R_1(3) = 3 = 3 \cdot 1!$. Per $r \ge 2$, l'ipotesi induttiva dà $R_r(3) \le r (3 (r - 1)! - 1) + 2 = 3 \cdot r! - r + 2 \le 3 \cdot r!$.
2. $R_4(3) \le 4 \cdot 16 + 2 = 66 < 72 = 3 \cdot 4!$ e $R_5(3) \le 5 \cdot 65 + 2 = 327 < 360 = 3 \cdot 5!$.
3. Per la parte 1, $N = R_r(3) - 1 \le 3 \cdot r! - 1$. Una colorazione di $\{1, \dots, 3 \cdot r! - 1\}$ colora $\{1, \dots, N\}$, e il @thm:schur si applica lì.
:::

::: solution exr:ram-erdos-small
1. $\binom{6}{4} = 15 < 32$ e $\binom{7}{4} = 35 > 32$. Quindi $n = 6$, e la dimostrazione dà $R(4, 4) > 6$. È meglio di $2^2 = 4$, ma lontano da 18.
2. Il fattore è $\binom{n}{5} / 512$. Poiché $\binom{11}{5} = 462$ e $\binom{12}{5} = 792$, il più grande $n$ è 11, e $R(5, 5) > 11$, contro $2^{2.5} \approx 5.7$.
3. Il fattore è al più $\frac{n^k}{k!} 2^{1 - k(k-1)/2} \le 2 \bigl(n e \, 2^{-(k-1)/2} / k\bigr)^k$. Per $n \le k \, 2^{k/2} / (2e)$ la base è al più $\sqrt{2} / 2$, quindi il fattore è al più $2 \cdot 2^{-k/2} < 1$ per $k \ge 3$. Quindi $R(k, k) > \lfloor k \, 2^{k/2} / (2e) \rfloor$, e come nella dimostrazione, $R(k, k) > k \, 2^{k/2} / (2e)$. Questo migliora il @thm:erdos-lower-bound del fattore $k / (2e)$, che cresce con $k$ ma non cambia la base $\sqrt{2}$.
:::

::: solution exr:ram-sum-free-size
1. Se $m - a \in A$, allora $a + (m - a) = m$ con tutti e tre i numeri in $A$.
2. L'insieme $A$ e l'insieme dei numeri $m - a$ con $a < m$ sono sottoinsiemi disgiunti di $\{1, \dots, m\}$, con $|A|$ e $|A| - 1$ elementi rispettivamente. Quindi $2|A| - 1 \le m \le N$.
3. $\{1, 3, 5\}$ e $\{3, 4, 5\}$.
:::

::: solution exr:ram-search
1. `Search(8, 3, 4)` trova una colorazione e `Search(9, 3, 4)` non ne trova nessuna, quindi $R(3, 4) = 9$; le due chiamate richiedono al massimo qualche secondo. `Search(13, 3, 5)` trova una colorazione in meno di un minuto sul nostro server, quindi $R(3, 5) > 13$. Con la stima dell'@exr:ram-small-values, $R(3, 5) = 14$.
2. La regola richiede che $d$ e $-d$ siano entrambi quadrati. Poiché $-1 \equiv 16 = 4^2 \pmod{17}$, il numero $-d = (-1) \cdot d$ è un quadrato quando lo è $d$.
3. `IsGood(Paley(17), 4, 4)` restituisce vero, quindi $R(4, 4) > 17$. Con $R(4, 4) \le R(3, 4) + R(4, 3) = 18$, questo dà $R(4, 4) = 18$.
:::

::: solution exr:ram-lean
1. L'arco $\{i, j\}$ è rosso quando $j - i \equiv \pm 1 \pmod 5$. Un triangolo monocromatico ha tre archi con lo stesso valore, e `decide` controlla tutte le $125$ terne:

```lean
def pent (i j : Fin 5) : Bool :=
  (j.val + 5 - i.val) % 5 == 1 || (i.val + 5 - j.val) % 5 == 1

theorem pent_no_mono : ∀ a b c : Fin 5, a ≠ b → b ≠ c → a ≠ c →
    ¬ (pent a b = pent b c ∧ pent b c = pent a c) := by
  decide
```

2. Le tre classi della @fig:schur-coloring ricevono i colori 0, 1 e 2, e `decide` controlla le coppie $x, y \le 13$:

```lean
def schurColor (n : Nat) : Nat :=
  if n = 1 ∨ n = 4 ∨ n = 10 ∨ n = 13 then 0
  else if n = 2 ∨ n = 3 ∨ n = 11 ∨ n = 12 then 1
  else 2

theorem schur_13 : ∀ x y : Fin 14, 1 ≤ x.val → 1 ≤ y.val → x.val + y.val ≤ 13 →
    ¬ (schurColor x.val = schurColor y.val ∧ schurColor y.val = schurColor (x.val + y.val)) := by
  decide
```

3. Una dimostrazione di $R(4, 5) \le 25$ con `decide` controllerebbe tutte le colorazioni di $K_{25}$. Ce ne sono $2^{300}$, troppe. La dimostrazione al computer di $R(4, 5) = 25$ ha usato la simmetria e una ricerca ben organizzata per ridurre il lavoro.
:::

::: solution exr:ram-infinite-monotone
1. Colora la coppia $\{i, j\}$ con $i < j$ di rosso se $a_i < a_j$ e di blu se $a_i \ge a_j$. Per la @prop:ramsey-infinite-pairs esiste un insieme monocromatico infinito $H$. Elenca $H$ in ordine crescente. Se $H$ è rosso, i termini con indici in $H$ crescono strettamente. Se $H$ è blu, non crescono.
2. Usa tre colori: $a_i < a_j$, $a_i > a_j$ e $a_i = a_j$. Un insieme infinito di un solo colore dà una sottosuccessione che è strettamente crescente, strettamente decrescente o costante.
3. $a_n = -n$.
:::

::: hint exr:ram-r34
1. Se $v$ ha 4 archi rossi, tra i quattro estremi non c'è alcun arco rosso, altrimenti si forma un triangolo rosso con $v$, quindi formano un $K_4$ blu. Se $v$ ha 6 archi blu, i sei estremi contengono un triangolo rosso o un triangolo blu per il @thm:r33, e un triangolo blu con $v$ è un $K_4$ blu.
2. Ogni vertice ha $8 = 3 + 5$ archi, quindi ha esattamente 3 archi rossi. Il grafo rosso avrebbe 9 vertici di grado 3, e la somma $27$ dei gradi è dispari.
3. Gli archi rossi hanno differenze $1$, $4$ e $7$. Un triangolo richiede tre differenze con somma $0$ modulo 8, e nessuna terna scelta fra $1, 4, 7$ la dà. Gli archi blu hanno differenze $2, 3, 5, 6$. Verifica che un $K_4$ blu richiederebbe quattro vertici con differenze a due a due in $\{2, 3, 5, 6\}$, oppure esegui `IsGood(Circulant(8, []int{1, 4, 7}), 3, 4)`.
4. Sia $a = R(s - 1, t)$ e $b = R(s, t - 1)$, e prendi una colorazione buona di $K_{a+b-1}$. Come nella parte 1, ogni vertice ha esattamente $a - 1$ archi rossi. Il numero $a - 1$ e il numero $a + b - 1$ di vertici sono entrambi dispari, quindi i gradi rossi hanno somma dispari.
:::

::: hint exr:ram-goodman
Il prodotto $r(5 - r)$ è al più $2 \cdot 3 = 6$. Ci sono al più $6 \cdot 6 = 36$ angoli misti, e ogni triangolo non monocromatico ne ha due, quindi ci sono al più 18 triangoli di questo tipo. Per la parte 4, colora di rosso gli archi di $K_{3,3}$ e di blu gli altri archi. Il grafo rosso è bipartito e non ha triangoli, e gli archi blu formano due triangoli disgiunti.
:::

::: hint exr:ram-vdw-9
Supponi che una colorazione non abbia alcuna progressione monocromatica, e guarda 4 e 6. Se hanno lo stesso colore, allora $2$, $5$ e $8$ hanno l'altro colore, a causa di $2, 4, 6$, $4, 5, 6$ e $4, 6, 8$; ma $2, 5, 8$ è una progressione. Quindi 4 e 6 sono di colori diversi. L'applicazione $x \mapsto 10 - x$ scambia 4 e 6 e lascia 5 fisso, quindi puoi assumere che 4 e 5 siano rossi e 6 sia blu. Poi segui i colori imposti: 3 è blu, 9 è rosso, 1 è blu, 2 è rosso, 8 è blu, 7 è rosso, e $5, 7, 9$ è una progressione rossa.
:::

::: hint exr:ram-r333
1. In $\mathbb{F}_{16}$, $1 + 1 = 0$, quindi $x - y = y - x$.
2. Un triangolo $x, y, z$ del colore di $g^i C$ dà $a = (x - y)/g^i$ e $b = (y - z)/g^i$ in $C$ con $a + b = (x - z)/g^i \in C$. Viceversa, $a, b, a + b \in C$ dà il triangolo $0, b, a + b$ nel colore di $C$.
3. Scrivi $\mathbb{F}_{16}$ come i polinomi di grado al più 3 su $\mathbb{F}_2$, modulo $\alpha^4 = \alpha + 1$. I cubi sono $1$, $\alpha^3$, $\alpha^3 + \alpha^2$, $\alpha^3 + \alpha$ e $\alpha^3 + \alpha^2 + \alpha + 1$. Somma ciascuna coppia di essi e verifica che nessuna somma sia in questa lista.
:::
