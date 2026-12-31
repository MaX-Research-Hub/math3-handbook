---
title: Soluzioni
source: content/D1-discrete-mathematics/04-pigeonhole/solutions.md
source_hash: "0412b41c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pig-principle
1. Sei calzini. Le scatole sono i 5 colori, e 6 calzini in 5 scatole ne mettono due in una scatola. Cinque calzini di cinque colori mostrano che 5 non bastano.
2. Le scatole sono le cinque coppie $\{1, 10\}, \{2, 9\}, \{3, 8\}, \{4, 7\}, \{5, 6\}$, ciascuna con somma 11. Sei numeri in cinque coppie mettono due numeri in una coppia.
3. I numeri $1, 3, 5, 7, 9$. L'@ex:pig-consecutive con $n = 5$ richiede $n + 1 = 6$ numeri, e questi sono solo 5.
:::

::: answer chk:pig-general
1. $\lceil 7/3 \rceil = 3$, $\lceil 12/4 \rceil = 3$, $\lceil 0.01 \rceil = 1$ e $\lceil -2.7 \rceil = -2$.
2. Un anno ha al massimo 366 giorni e $400 > 366$, quindi due studenti compiono gli anni nello stesso giorno. I compleanni di quest'anno cadono su 7 giorni della settimana, quindi un giorno della settimana ne contiene almeno $\lceil 400/7 \rceil = 58$, poiché $57 \cdot 7 = 399 < 400$.
3. Diciassette carte. Le scatole sono i 4 semi, e $\lceil 17/4 \rceil = 5$. Sedici carte, quattro di ogni seme, mostrano che 16 non bastano.
:::

::: answer chk:pig-classic
1. In $1, 1, 1, 1$ la successione intera ha somma 4. In $2, 3, 2, 3$ le somme parziali sono $0, 2, 5, 7, 10$, con resti $0, 2, 1, 3, 2$ nella divisione per 4. I resti uguali di $s_1$ e $s_4$ danno il blocco $3, 2, 3$ con somma 8.
2. Per esempio $9, 11, 12, 13, 14, 15, 16, 17, 19, 20$: sostituisci 18 con 9. Il numero 9 divide, tra i numeri fino a 20 diversi da sé stesso, solo 18, e nessun numero della lista divide 9.
3. Serve $\sqrt{2}/n \le 0.15$, cioè $n \ge \sqrt{2}/0.15 \approx 9.43$. Quindi $n = 10$ e $10^2 + 1 = 101$ punti.
:::

::: answer chk:pig-dirichlet
1. $\sqrt{2} \approx 1.41421$, e $f_1, \dots, f_5 \approx 0.41, 0.83, 0.24, 0.66, 0.07$. Le sei scatole hanno lunghezza $1/6 \approx 0.167$. La prima scatola contiene $f_0 = 0$ e $f_5 \approx 0.07$, e nessuna altra scatola contiene due numeri. Quindi $q = 5$, $p = \lfloor 5\sqrt{2} \rfloor = 7$, e $\lvert 5\sqrt{2} - 7 \rvert \approx 0.071 \le 1/6$.
2. $\lvert \sqrt{2} - 7/5 \rvert \approx 0.0142 < 0.04$ e $\lvert \sqrt{2} - 17/12 \rvert \approx 0.00245 < 1/144 \approx 0.00694$.
3. I numeri $f_0, \dots, f_n$ sono solo $n + 1$ oggetti per $n + 1$ scatole, e possono trovarsi tutti in scatole diverse. Il numero 1 è l'oggetto in più. Serve anche nel caso in cui qualche $f_k$ è vicino a 1, come $f_7$ per $\pi$: allora $k\alpha$ è vicino all'intero superiore.
:::

::: answer chk:pig-monotone
1. Le etichette sono $(1, 1), (1, 2), (2, 1), (3, 1), (4, 1), (2, 2), (4, 2)$. Il valore massimo di $u$ è 4, nei termini 9 e 6. Tornando indietro da 9 attraverso le etichette $u = 3, 2, 1$ ottieni $3, 4, 5, 9$.
2. Le pile, dal fondo in su, sono $3, 1$, poi $4, 2$, poi $5$, poi $9, 6$. Ci sono 4 pile, e i collegamenti a ritroso da 6 danno $1, 4, 5, 6$.
3. Per esempio $3, 2, 1, 6, 5, 4, 9, 8, 7$, i blocchi per $r = s = 3$.
:::

::: answer chk:pig-infinite
1. Le scatole sono i 7 resti $0, 1, \dots, 6$. Per il @thm:pigeonhole-infinite un resto appartiene a infiniti tra gli interi.
2. No. L'applicazione $f(n) = n$ dagli interi positivi a se stessa ha tutte le fibre di cardinalità 1.
3. $a_1 = -1$ e tutti i termini successivi sono maggiori, quindi $c_1$ è *in crescita* e $S_1 = \{2, 3, \dots\}$. Poi $i_2 = 2$, $a_2 = 1/2$, e tutti i termini successivi sono al massimo $1/4$, quindi $c_2$ è *in calo* e $S_2 = \{3, 4, \dots\}$. Poi $i_3 = 3$, $a_3 = -1/3$, e tutti i termini successivi sono maggiori, quindi $c_3$ è *in crescita*. I colori si alternano con $i_k = k$. Entrambi i colori compaiono infinite volte. Il colore *in crescita* dà la sottosuccessione crescente $-1, -1/3, -1/5, \dots$, e il colore *in calo* dà $1/2, 1/4, 1/6, \dots$.
:::

## Esercizi

::: solution exr:pig-direct
1. Quattro calzini: 3 colori sono le scatole. Per essere certo di avere due calzini neri ne servono 22, poiché i primi 20 calzini potrebbero essere tutti quelli bianchi e rossi.
2. Gli studenti sono gli oggetti e gli 11 punteggi sono le scatole. Poiché $\lceil 30/11 \rceil = 3$, un punteggio appartiene ad almeno 3 studenti.
3. Le scatole sono i 4 resti della divisione per 4, come nell'@ex:pig-remainders.
4. Le scatole sono pari e dispari. Due dei 3 interi hanno la stessa parità, e la somma di due numeri della stessa parità è pari.
:::

::: solution exr:pig-ceiling
1. $1$, $6$, $0$ e $4$.
2. Sia $k = \lfloor -x \rfloor$, quindi $k \le -x < k + 1$. Allora $-k - 1 < x \le -k$. Quindi $-k$ è un intero almeno $x$, e l'intero subito inferiore $-k - 1$ è minore di $x$. Così $-k$ è il più piccolo intero almeno $x$, cioè $\lceil x \rceil = -k$.
3. Scrivi $m = qn + r$ con $0 \le r < n$. Se $r = 0$, allora $\lceil m/n \rceil = q$ e $(m + n - 1)/n = q + (n - 1)/n$ ha parte intera $q$. Se $r \ge 1$, allora $\lceil m/n \rceil = q + 1$ e $(m + n - 1)/n = q + 1 + (r - 1)/n$ con $0 \le (r - 1)/n < 1$, quindi la parte intera è $q + 1$.
4. Per un intero $k$, $kn \ge m$ vale se e solo se $k \ge m/n$, e il più piccolo intero con questa proprietà è $\lceil m/n \rceil$ per la @def:pig-ceiling. Quindi «una scatola contiene almeno $k$ oggetti» segue dal @thm:pigeonhole-general appena $(k - 1)n < m$. In pratica si verifica questa disuguaglianza: se ogni scatola contenesse al massimo $k - 1$ oggetti, ci sarebbero al massimo $(k - 1)n$ oggetti.
:::

::: solution exr:pig-patience-hand
1. Le pile, dal fondo in su, sono $5, 2, 1$, poi $8, 6, 3$, poi $6, 4$, poi $9, 7$. Il termine 7 finì sulla quarta pila quando la cima della terza pila era il secondo 6. Quel 6 finì sulla terza pila quando la cima della seconda pila era 3, e 3 finì sulla seconda pila quando la cima della prima pila era 2. Quindi i collegamenti a ritroso danno $2, 3, 6, 7$, di lunghezza 4.
2. La successione con i segni cambiati dà anch'essa 4 pile: $-5, -8, -9$, poi $-2, -6, -6, -7$, poi $-3, -4$, poi $-1$. Una sottosuccessione crescente della successione con i segni cambiati è una sottosuccessione decrescente della prima, quindi la sottosuccessione decrescente più lunga della prima sequenza ha lunghezza 4, per esempio $8, 6, 3, 1$.
3. Una pila significa che la sottosuccessione crescente più lunga ha lunghezza 1, quindi ogni termine è minore di tutti i precedenti: solo $N, N - 1, \dots, 1$. $N$ pile significano una sottosuccessione crescente di lunghezza $N$: solo $1, 2, \dots, N$.
:::

::: solution exr:pig-party
Ogni persona ha tra $0$ e $n - 1$ amici alla festa. Se qualcuno ha $n - 1$ amici, quella persona è amica di tutti, quindi nessuno ha 0 amici. Quindi i numeri di amici appartengono a $\{0, \dots, n - 2\}$ oppure a $\{1, \dots, n - 1\}$, un insieme di $n - 1$ valori. Ci sono $n$ persone, quindi due di esse hanno lo stesso numero.
:::

::: solution exr:pig-sum-pairs
1. Le scatole sono le $n$ coppie $\{1, 2n\}, \{2, 2n - 1\}, \dots, \{n, n + 1\}$, ciascuna con somma $2n + 1$. Due degli $n + 1$ numeri cadono in una coppia. Tra gli $n$ numeri $1, \dots, n$ non ce ne sono due con somma maggiore di $2n - 1$.
2. Le scatole sono le $n - 1$ coppie $\{k, 2n - k\}$ per $1 \le k \le n - 1$, con somma $2n$, e i due insiemi $\{n\}$ e $\{2n\}$. Sono $n + 1$ scatole. Due degli $n + 2$ numeri cadono in una scatola, e poiché sono diversi, la scatola è una coppia. Gli $n + 1$ numeri $n, n + 1, \dots, 2n$ non ne contengono due con somma $2n$, poiché due numeri diversi hanno somma almeno $2n + 1$.
3. Le scatole sono i resti della divisione per 10, raggruppati come $\{0\}, \{5\}, \{1, 9\}, \{2, 8\}, \{3, 7\}, \{4, 6\}$. Sono 6 scatole, quindi due dei 7 interi hanno resti in una scatola. Se i resti sono uguali, la differenza è divisibile per 10. Se sono $r$ e $10 - r$, la somma è divisibile per 10.
:::

::: solution exr:pig-triangle-points
1. I segmenti che uniscono i punti medi dei lati dividono il triangolo in 4 triangoli equilateri di lato $1/2$. Un punto su un taglio appartiene a due triangoli piccoli; mettilo in uno di essi. Due dei 5 punti appartengono a un triangolo piccolo. Per due punti di un triangolo la distanza è al massimo il lato più lungo, poiché il punto di un triangolo più lontano da un dato punto è un vertice. Quindi la distanza è al massimo $1/2$.
2. Dividi ogni lato in $n$ parti uguali e traccia le rette parallele ai lati per i punti di divisione. Le righe di divisione contengono $1, 3, 5, \dots, 2n - 1$ triangoli di lato $1/n$, quindi ce ne sono $n^2$. Come nella parte 1, due dei $n^2 + 1$ punti appartengono a un triangolo piccolo.
3. Sì. I tre vertici e il centro sono 4 punti. Due vertici sono a distanza 1, e il centro è a distanza $1/\sqrt{3} \approx 0.577$ da ogni vertice, quindi tutte le distanze sono maggiori di $1/2$.
:::

::: solution exr:pig-lattice-midpoint
1. Il punto medio di $(x_1, y_1)$ e $(x_2, y_2)$ è un punto a coordinate intere se e solo se $x_1 + x_2$ e $y_1 + y_2$ sono pari, cioè $x_1$ e $x_2$ hanno la stessa parità e anche $y_1$ e $y_2$. Le scatole sono i 4 schemi di parità (pari, pari), (pari, dispari), (dispari, pari), (dispari, dispari). Due dei 5 punti hanno lo stesso schema.
2. $(0, 0), (1, 0), (0, 1), (1, 1)$: hanno 4 schemi diversi.
3. Nove. Ci sono 8 schemi di parità nello spazio, e gli 8 vertici del cubo unitario mostrano che 8 punti non bastano.
:::

::: solution exr:pig-decimal-period
1. Se nessun resto è 0, i resti appartengono a $\{1, \dots, b - 1\}$. I $b$ resti $r_0, \dots, r_{b-1}$ appartengono a $b - 1$ scatole, quindi due di essi sono uguali.
2. Se qualche $r_k = 0$, tutti i resti e le cifre successivi sono 0, e lo sviluppo termina. Altrimenti prendi $r_i = r_j$ con $i < j \le b - 1$. Poiché $r_{k+1}$ e $d_{k+1}$ dipendono solo da $r_k$, si ha $r_{i+t} = r_{j+t}$ e $d_{i+1+t} = d_{j+1+t}$ per ogni $t \ge 0$. Quindi dalla posizione $i + 1$ in poi, le cifre ripetono il blocco $d_{i+1} \cdots d_j$ di lunghezza $j - i \le b - 1$.
3. $1/7 = 0.142857\,142857\ldots$ ripete $142857$, un blocco di $6 = 7 - 1$ cifre; i resti $1, 3, 2, 6, 4, 5$ sono tutti i resti non nulli. $1/13 = 0.076923\,076923\ldots$ ripete un blocco di 6 cifre, meno di 12.
:::

::: solution exr:pig-rational-dirichlet
1. $\lvert a/b - p/q \rvert = \lvert aq - bp \rvert/(bq)$, e $aq - bp$ è un intero non nullo, quindi il suo valore assoluto è almeno 1.
2. Sia $p/q \ne a/b$ in forma irriducibile che soddisfa la disuguaglianza. Per la parte 1, $1/(bq) \le \lvert \alpha - p/q \rvert < 1/q^2$, quindi $q < b$. Per ogni $q$ di questo tipo $p$ soddisfa $\lvert q\alpha - p \rvert < 1/q \le 1$, quindi ci sono al massimo due valori di $p$. Insieme ad $a/b$ stesso questo dà un numero finito di numeri razionali.
3. Se $\alpha$ è irrazionale, il @cor:pig-dirichlet-infinite ne dà infiniti. Se $\alpha$ è razionale, la parte 2 dà solo un numero finito.
:::

::: solution exr:pig-patience-code
1. La funzione `Patience` in `examples/D1/lis` è un programma di questo tipo. Il suo test la confronta con `LongestBrute`, la regola $O(N^2)$, su tutte le permutazioni di al massimo 8 numeri e su successioni casuali con termini ripetuti.
2. Metti $x$ sulla pila più a sinistra la cui cima è maggiore di $x$, e non solo maggiore o uguale a $x$: nel programma, cerca `a[tops[j]] > x`. Allora i termini uguali vanno su nuove pile a destra, ogni pila decresce strettamente dal fondo in su, e i collegamenti a ritroso puntano a un termine minore o uguale a $x$. La dimostrazione della @prop:patience-sorting funziona con «crescente» sostituito da «non decrescente».
3. Il tempo è $O(N \log N)$; in Go è ben sotto un secondo per $N = 10^6$. La lunghezza è circa 1980, un po' sotto 2000, poiché la media di $L_N$ si avvicina a $2\sqrt{N}$ dal basso.
:::

::: solution exr:pig-lean
```lean
import Mathlib

theorem two_same_month (f : Fin 13 → Fin 12) : ∃ a b, a ≠ b ∧ f a = f b :=
  Fintype.exists_ne_map_eq_of_card_lt f (by simp)

theorem not_injective_succ (n : ℕ) (f : Fin (n + 1) → Fin n) :
    ¬ Function.Injective f := by
  intro hf
  have h := Fintype.card_le_of_injective f hf
  simp at h

theorem infinite_digit (f : ℕ → Fin 10) : ∃ d : Fin 10, (f ⁻¹' {d}).Infinite := by
  obtain ⟨d, hd⟩ := Finite.exists_infinite_fiber f
  exact ⟨d, Set.infinite_coe_iff.mp hd⟩
```
Nella seconda dimostrazione, `h` dice $n + 1 \le n$ dopo che `simp` riscrive le due cardinalità, e `simp` lo trasforma in una contraddizione. Nella terza, `Finite.exists_infinite_fiber` dà un tipo infinito, e `Set.infinite_coe_iff` lo trasforma in un insieme infinito.
:::

::: solution exr:pig-erdos-szekeres-full
1. Sia $u_i$ la lunghezza massima di una sottosuccessione non decrescente che termina in $a_i$, e $d_i$ quella di una sottosuccessione strettamente decrescente che termina in $a_i$. Per $i < j$, oppure $a_i \le a_j$, e allora $u_j > u_i$, oppure $a_i > a_j$, e allora $d_j > d_i$. Quindi le etichette sono diverse, e la dimostrazione del @thm:erdos-szekeres funziona.
2. La dimostrazione mostra che le $rs$ etichette sono diverse e appartengono all'insieme $\{1, \dots, r\} \times \{1, \dots, s\}$ di $rs$ coppie. Un'applicazione iniettiva tra due insiemi finiti della stessa cardinalità è una biiezione (F1 Capitolo 10), quindi ogni coppia è l'etichetta di esattamente una posizione.
3. $101 = 10 \cdot 10 + 1$, quindi il @thm:erdos-szekeres con $r = s = 10$ dà una sottosuccessione monotona di lunghezza 11. La successione $10, 9, \dots, 1, \ 20, 19, \dots, 11, \ \dots, \ 100, 99, \dots, 91$ di dieci blocchi decrescenti non ne ha nessuna.
4. Ordina i punti per ascissa, $x_1 < x_2 < \dots < x_N$, e applica il teorema ai numeri distinti $y_1, \dots, y_N$. Una sottosuccessione crescente $y_{i_1} < \dots < y_{i_{r+1}}$ dà punti che salgono da sinistra a destra, e la spezzata per essi, prolungata a entrambi gli estremi con rette di pendenza 1, è il grafico di una funzione crescente. Il caso decrescente è analogo.
:::

::: solution exr:pig-dirichlet-full
1. Due numeri in una scatola $[j/(n+1), (j+1)/(n+1))$ sono a distanza minore di $1/(n + 1)$. L'uguaglianza è possibile solo nell'ultima scatola, che è chiusa, per la coppia $f_k$ e 1 con $f_k = n/(n + 1)$. Qui $k \ge 1$, poiché $f_0 = 0$. Allora $k\alpha = \lfloor k\alpha \rfloor + n/(n + 1)$ è razionale, e così anche $\alpha$.
2. Per $1 \le q \le n$ il numero $q\alpha = q/(n + 1)$ è compreso tra $1/(n + 1)$ e $n/(n + 1)$. La sua distanza da 0 è $q/(n + 1) \ge 1/(n + 1)$, la sua distanza da 1 è $(n + 1 - q)/(n + 1) \ge 1/(n + 1)$, e tutti gli altri interi sono più lontani.
3. Sia $P_k$ il punto $(k\alpha - \lfloor k\alpha \rfloor, \ k\beta - \lfloor k\beta \rfloor)$ per $k = 0, 1, \dots, n^2$. Questi $n^2 + 1$ punti appartengono a $[0, 1)^2$, che è l'unione degli $n^2$ quadrati $[i/n, (i+1)/n) \times [j/n, (j+1)/n)$. Due punti $P_k$ e $P_l$ con $k > l$ appartengono a un quadrato. Poni $q = k - l$, $p = \lfloor k\alpha \rfloor - \lfloor l\alpha \rfloor$ e $p' = \lfloor k\beta \rfloor - \lfloor l\beta \rfloor$. Allora $1 \le q \le n^2$, e le due coordinate di $P_k - P_l$ sono $q\alpha - p$ e $q\beta - p'$, ciascuna di valore assoluto minore di $1/n$.
:::

::: solution exr:pig-random-lis
1. Per un insieme $I$ di $k$ posizioni, i valori di $\pi$ su $I$ compaiono in ciascuna delle loro $k!$ disposizioni con la stessa frequenza. Il motivo è che permutare questi $k$ valori tra le posizioni di $I$ è una biiezione dell'insieme delle permutazioni in sé. Quindi i valori crescono con probabilità $1/k!$. Ci sono $\binom{n}{k}$ insiemi $I$, e la media della somma dei conteggi è $\binom{n}{k}/k!$.
2. Se $L_n \ge k$, allora $X_k \ge 1$. Poiché $X_k \ge 0$, $\Pr(X_k \ge 1) \le \mathbb{E} X_k$. Inoltre $\binom{n}{k}/k! \le n^k/(k!)^2 \le n^k e^{2k}/k^{2k} = (e^2 n/k^2)^k$. Fissa $\varepsilon > 0$, poni $k = \lceil (1 + \varepsilon/2) e\sqrt{n} \rceil$ e poni $\theta = (1 + \varepsilon/2)^{-2} < 1$. Allora $e^2 n/k^2 \le \theta$, quindi $\Pr(L_n \ge k) \le \theta^k \le \theta^{e\sqrt{n}}$. Poiché $L_n \le n$, si ha $L_n \le (k - 1) + n$ quando $L_n \ge k$, e $L_n \le k - 1$ altrimenti. Quindi
$$ \mathbb{E} L_n \le (k - 1) + n\theta^{e\sqrt{n}} \le (1 + \varepsilon/2) e\sqrt{n} + n\theta^{e\sqrt{n}} . $$
L'ultimo termine tende a 0, poiché $\theta^{e\sqrt{n}}$ decresce più in fretta di qualsiasi potenza di $n$. Quindi $\mathbb{E} L_n \le (1 + \varepsilon) e\sqrt{n}$ per ogni $n$ sufficientemente grande.
3. Sia $\pi'(i) = \pi(n + 1 - i)$. L'applicazione $\pi \mapsto \pi'$ è una biiezione dell'insieme delle permutazioni in sé, quindi $\pi'$ è anch'essa una permutazione casuale. Le sottosuccessioni crescenti di $\pi'$ sono le sottosuccessioni decrescenti di $\pi$, lette a ritroso, quindi $D_n(\pi) = L_n(\pi')$, e $D_n$ ha la distribuzione di $L_n$. Se $n \ge L_n D_n + 1$, il @thm:erdos-szekeres con $r = L_n$ e $s = D_n$ darebbe una sottosuccessione monotona troppo lunga, quindi $L_n D_n \ge n$. Allora $L_n + D_n \ge 2\sqrt{L_n D_n} \ge 2\sqrt{n}$, e $\mathbb{E} L_n = \mathbb{E}(L_n + D_n)/2 \ge \sqrt{n}$.
4. Con 200 permutazioni per ogni $n$ fino a $10^4$, 50 per $10^5$, e il seme 7, `MeanLongest` dà le medie $16.8$, $58.2$, $192.4$ e $620.2$, e i rapporti $1.68$, $1.84$, $1.92$ e $1.96$. Il rapporto cresce lentamente verso 2, tra i valori 1 ed $e \approx 2.72$ delle parti 2 e 3. Nel 1999 J. Baik, P. Deift e K. Johansson hanno dimostrato che $\mathbb{E} L_n$ è circa $2\sqrt{n} - 1.77\, n^{1/6}$, il che spiega l'avvicinamento lento [@aldous1999].
:::
