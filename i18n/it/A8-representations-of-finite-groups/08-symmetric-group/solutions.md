---
title: Soluzioni
source: content/A8-representations-of-finite-groups/08-symmetric-group/solutions.md
source_hash: "b1f6a485"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:symr-opening
1. Le partizioni sono $(6)$, $(5, 1)$, $(4, 2)$, $(4, 1, 1)$, $(3, 3)$, $(3, 2, 1)$, $(3, 1^3)$, $(2, 2, 2)$, $(2, 2, 1, 1)$, $(2, 1^4)$ e $(1^6)$. Le permutazioni di questi tipi sono $(1\ 2\ 3\ 4\ 5\ 6)$, $(1\ 2\ 3\ 4\ 5)$, $(1\ 2\ 3\ 4)(5\ 6)$, $(1\ 2\ 3\ 4)$, $(1\ 2\ 3)(4\ 5\ 6)$, $(1\ 2\ 3)(4\ 5)$, $(1\ 2\ 3)$, $(1\ 2)(3\ 4)(5\ 6)$, $(1\ 2)(3\ 4)$, $(1\ 2)$ e $1$.
2. Qui $m_3 = 1$ e $m_1 = 3$, quindi $z_{(3, 1^3)} = 3 \cdot 1! \cdot 1^3 \cdot 3! = 18$. La classe di $(1\ 2\ 3)$ ha $720/18 = 40$ elementi.
3. Le colonne di $(4, 2, 1)$ hanno lunghezze $3, 2, 1, 1$, quindi $(4, 2, 1)' = (3, 2, 1, 1)$.
:::

::: answer chk:symr-young-modules
1. Un tabloide di forma $(3, 2)$ è determinato dalla sua seconda riga, quindi $\dim M^{(3, 2)} = \binom{5}{2} = 10$. Il tabloide è fissato da $(1\ 2)$ quando la sua seconda riga è $\{1, 2\}$ o una coppia di $\{3, 4, 5\}$. Quindi $\xi^{(3, 2)}((1\ 2)) = 1 + 3 = 4$.
2. Qui $\xi^{(n - 1, 1)} = \pi$, il carattere di permutazione di $S_n$ su $n$ punti. Per $n \ge 2$, $S_n$ manda ogni coppia di punti distinti in un'altra coppia di questo tipo, quindi l'azione è doppiamente transitiva. Per il @thm:indr-doubly-transitive, $\chi = \pi - 1$ è irriducibile.
3. Un tabloide fissato da $\sigma$ ha ogni ciclo di $\sigma$ contenuto in una sola riga. Un ciclo più lungo di $\lambda_1$ non entra in nessuna riga, quindi nessun tabloide è fissato.
:::

::: answer chk:symr-dominance
1. Le colonne di $(4, 1, 1)$ hanno lunghezze $3, 1, 1, 1$, quindi $(4, 1, 1)' = (3, 1, 1, 1)$. Le somme parziali di $(3, 3)$ sono $3, 6$, e quelle di $(3, 1, 1, 1)$ sono $3, 4, 5, 6$. Quindi $(3, 3) \trianglerighteq (4, 1, 1)'$. Per la @prop:symr-dominance-transpose, questo equivale a $(4, 1, 1) \trianglerighteq (3, 3)' = (2, 2, 2)$, con le somme parziali $4, 5, 6$ rispetto a $2, 4, 6$.
2. Non esistono. La prima riga di $t$ ha $3$ numeri, e devono trovarsi in $3$ colonne diverse di $s$. Ma $s$ ha solo $2$ colonne. Questo è coerente con il punto 1 del @lem:symr-row-column, poiché $(2, 2) \not\trianglerighteq (3, 1)$.
3. Sia $\lambda \ne (n)$. Allora $\lambda_1 \le n - 1$, e $\lambda_1 + \dots + \lambda_i \le n$ per ogni $i$. Le somme parziali di $(n - 1, 1)$ sono $n - 1$ e poi $n$. Quindi ogni somma parziale di $(n - 1, 1)$ è almeno la somma parziale di $\lambda$.
:::

::: answer chk:symr-characters
1. Qui $(2, 1, 1) = (3, 1)'$, quindi il punto 3 del @thm:symr-unique-common dà $\langle \xi^{(3, 1)}, \varepsilon\xi^{(2, 1, 1)} \rangle = 1$. Inoltre $(3, 1) = (2, 1, 1)'$, e $(2, 1, 1) \not\trianglerighteq (2, 2)$, quindi il punto 2 dà $\langle \xi^{(2, 2)}, \varepsilon\xi^{(3, 1)} \rangle = 0$.
2. Per la @prop:symr-conjugate, $\chi^\lambda$ si annulla su tutte le permutazioni dispari esattamente quando $\chi^\lambda = \varepsilon\chi^\lambda = \chi^{\lambda'}$, cioè quando $\lambda = \lambda'$. L'unica partizione autoconiugata di $5$ è $(3, 1, 1)$.
3. Le colonne di $(n - 1, 1)$ hanno lunghezze $2, 1, \dots, 1$, quindi $(n - 1, 1)' = (2, 1^{n - 2})$. Per la @prop:symr-conjugate, $\chi^{(2, 1^{n - 2})} = \varepsilon\chi^{(n - 1, 1)} = \varepsilon(\pi - 1)$.
:::

::: answer chk:symr-tables
1. Le matrici hanno righe $(2, 0, 0), (0, 1, 1)$, righe $(1, 1, 0), (1, 0, 1)$, righe $(1, 0, 1), (1, 1, 0)$ e righe $(0, 1, 1), (2, 0, 0)$. Quindi ce ne sono $4$ e $\langle \xi^{(2, 2)}, \xi^{(2, 1, 1)} \rangle = 4$ per la @prop:symr-gram.
2. Solo le classi di $1$, $(1\ 2)$ e $(1\ 2\ 3)$ danno termini non nulli, quindi $\langle \xi^{(3, 1, 1)}, \chi^{(4, 1)} \rangle = \frac{1}{120}(20 \cdot 4 + 10 \cdot 6 \cdot 2 + 20 \cdot 2 \cdot 1) = \frac{240}{120} = 2$.
3. Poiché $(2, 2, 1) = (3, 2)'$, la @prop:symr-conjugate dà $\chi^{(2, 2, 1)}((1\ 2)) = -\chi^{(3, 2)}((1\ 2)) = -1$.
:::

::: answer chk:symr-lattice
1. Gli angoli di $(3, 2, 1)$ danno $f^{(3, 2, 1)} = f^{(3, 2)} + f^{(3, 1, 1)} + f^{(2, 2, 1)} = 5 + 6 + 5 = 16$.
2. Con la prima riga prima della barra, i riempimenti sono $1\,2\,3 \mid 4\,5$, $1\,2\,4 \mid 3\,5$, $1\,2\,5 \mid 3\,4$, $1\,3\,4 \mid 2\,5$ e $1\,3\,5 \mid 2\,4$.
3. Una permutazione con quadrato $1$ è un prodotto di trasposizioni disgiunte. Ce n'è $1$ senza alcuna trasposizione, $\binom{5}{2} = 10$ con una, e $15$ con due, poiché ci sono $5$ scelte per il punto fisso e $3$ modi per accoppiare gli altri quattro. In tutto sono $26$.
:::

::: answer chk:symr-alternating
1. Le partizioni di $8$ in parti dispari distinte sono $(7, 1)$ e $(5, 3)$. L'uncino di lunghezza $7$ ha braccio $3$ e gamba $3$, e l'uncino successivo di lunghezza $1$ è formato da una casella sola. Quindi $(7, 1)$ dà $(4, 2, 1, 1)$. Allo stesso modo $(5, 3)$ dà $(3, 3, 2)$. Entrambe sono autoconiugate.
2. L'unica partizione di $7$ in parti dispari distinte è $(7)$, quindi $(4, 1, 1, 1)$ è l'unica partizione autoconiugata di $7$. Le altre $14$ partizioni di $7$ formano $7$ coppie. Quindi $A_7$ ha $7 + 2 = 9$ caratteri irriducibili.
3. La partizione $(3, 2, 1)$ è autoconiugata, quindi $\chi^{(3, 2, 1)} = \varepsilon\chi^{(3, 2, 1)}$ per la @prop:symr-conjugate. In $(1\ 2)$ ciò dice che $\chi^{(3, 2, 1)}((1\ 2)) = -\chi^{(3, 2, 1)}((1\ 2))$, quindi il valore è $0$.
:::

## Esercizi

::: solution exr:symr-five-classes
Le partizioni di $5$ e le dimensioni delle classi $120/z_\lambda$ sono le seguenti: $(5)$ con $120/5 = 24$; $(4, 1)$ con $120/4 = 30$; $(3, 2)$ con $120/6 = 20$; $(3, 1, 1)$ con $120/6 = 20$; $(2, 2, 1)$ con $120/8 = 15$; $(2, 1, 1, 1)$ con $120/12 = 10$; e $(1^5)$ con $120/120 = 1$. La somma delle dimensioni è $120$. Un ciclo di lunghezza $k$ ha segno $(-1)^{k - 1}$, quindi una permutazione è pari quando ha un numero pari di cicli di lunghezza pari. Le classi in $A_5$ sono $(5)$, $(3, 1, 1)$, $(2, 2, 1)$ e $(1^5)$, con $24 + 20 + 15 + 1 = 60$ elementi.
:::

::: solution exr:symr-z-221
Qui $m_2 = 2$ e $m_1 = 1$, quindi $z_{(2, 2, 1)} = 2^2 \cdot 2! \cdot 1 = 8$. Una permutazione commuta con $\sigma = (1\ 2)(3\ 4)$ esattamente quando manda ogni ciclo di $\sigma$ in un ciclo di $\sigma$ della stessa lunghezza. Dunque fissa $5$ e permuta i due insiemi $\{1, 2\}$ e $\{3, 4\}$. Il centralizzatore è
$$ \{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3), (1\ 3\ 2\ 4), (1\ 4\ 2\ 3)\}, $$
con $8$ elementi. La classe di $\sigma$ ha $120/8 = 15$ elementi.
:::

::: solution exr:symr-dim-m32
Un tabloide di forma $(3, 2)$ è determinato dalla sua seconda riga, un insieme di $2$ numeri tra i $5$. Quindi $\dim M^{(3, 2)} = \binom{5}{2} = 10$. Un tabloide è fissato da $\sigma$ esattamente quando la sua seconda riga è unione di cicli di $\sigma$. Contiamo queste unioni di lunghezza totale $2$ per gli elementi $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3)(4\ 5)$, $(1\ 2\ 3\ 4)$, $(1\ 2\ 3\ 4\ 5)$.

- Per $1$, tutte le $10$ coppie.
- Per $(1\ 2)$, la coppia $\{1, 2\}$ e le $3$ coppie da $\{3, 4, 5\}$, quindi $4$.
- Per $(1\ 2)(3\ 4)$, le coppie $\{1, 2\}$ e $\{3, 4\}$, quindi $2$.
- Per $(1\ 2\ 3)$ e per $(1\ 2\ 3)(4\ 5)$, la coppia $\{4, 5\}$, quindi $1$.
- Per $(1\ 2\ 3\ 4)$ e $(1\ 2\ 3\ 4\ 5)$, nessuna coppia.

Quindi $\xi^{(3, 2)} = 10, 4, 2, 1, 1, 0, 0$, come nella @sec:symr-tables.
:::

::: solution exr:symr-incomparable
Nell'ordine lessicografico decrescente, le partizioni di $5$ sono $(5)$, $(4, 1)$, $(3, 2)$, $(3, 1, 1)$, $(2, 2, 1)$, $(2, 1, 1, 1)$ e $(1^5)$. Ciascuna domina la successiva: confrontiamo le somme parziali, per esempio $3, 5$ contro $3, 4, 5$, e $3, 4, 5$ contro $2, 4, 5$. La dominanza è transitiva, quindi questo elenco è una catena, e due partizioni qualsiasi di $5$ sono confrontabili.

Per $6$, confrontiamo le somme parziali di ciascuna coppia. Ci sono due coppie non confrontabili. La prima è $(4, 1, 1)$ e $(3, 3)$, con le somme parziali $4, 5, 6$ e $3, 6$. La seconda è $(3, 1, 1, 1)$ e $(2, 2, 2)$, con le somme parziali $3, 4, 5, 6$ e $2, 4, 6$. Queste sono le coniugate della prima coppia, come prevede la @prop:symr-dominance-transpose. Tutte le altre coppie sono confrontabili.
:::

::: solution exr:symr-centralizer-count
Un riempimento delle parentesi fornisce una permutazione di tipo $\lambda$, e ogni permutazione di tipo $\lambda$ deriva da almeno un riempimento. Due riempimenti danno luogo alla stessa permutazione quando uno si ottiene dall'altro con queste modifiche:

- una rotazione dei numeri all'interno di una parentesi di lunghezza $i$, con $i$ scelte per ogni parentesi;
- una permutazione delle $m_i$ parentesi di lunghezza $i$ tra loro, con $m_i!$ scelte.

Queste modifiche agiscono liberamente sui riempimenti, e danno tutti i riempimenti di una permutazione, poiché una permutazione fissa il suo insieme di cicli e ogni ciclo ha esattamente $i$ modi per essere scritto. Quindi ogni permutazione di tipo $\lambda$ deriva da esattamente $\prod_i i^{m_i}m_i! = z_\lambda$ riempimenti. Ci sono $n!$ riempimenti, quindi la classe ha $n!/z_\lambda$ elementi, e il centralizzatore ha ordine $z_\lambda$ per il teorema orbita-stabilizzatore.
:::

::: solution exr:symr-transpose-min
Il numero $\lambda'_1 + \dots + \lambda'_j$ conta le caselle nelle prime $j$ colonne di $\lambda$. La riga $i$ ne ha $\min(\lambda_i, j)$, quindi
$$ \lambda'_1 + \dots + \lambda'_j = \sum_i \min(\lambda_i, j). $$
Per ogni $r \ge 0$, si ha $\min(\lambda_i, j) \le j$ per $i \le r$ e $\min(\lambda_i, j) \le \lambda_i$ per $i > r$. Dunque la somma è al più $rj + \sum_{i > r}\lambda_i$. L'uguaglianza vale quando $r$ è il numero delle parti $\lambda_i \ge j$. Questo dimostra la formula.

Ora sia $\mu \trianglerighteq \lambda$. Allora $\sum_{i > r}\mu_i = n - (\mu_1 + \dots + \mu_r) \le n - (\lambda_1 + \dots + \lambda_r) = \sum_{i > r}\lambda_i$ per ogni $r$. Quindi $rj + \sum_{i > r}\mu_i \le rj + \sum_{i > r}\lambda_i$, e i minimi rispetto a $r$ soddisfano $\mu'_1 + \dots + \mu'_j \le \lambda'_1 + \dots + \lambda'_j$. Ciò vale per ogni $j$, quindi $\lambda' \trianglerighteq \mu'$. Il viceversa segue da questa implicazione applicata a $\lambda'$ e $\mu'$, poiché $\lambda'' = \lambda$.
:::

::: solution exr:symr-hook-character
Le colonne di $(n - 1, 1)$ hanno lunghezze $2, 1, \dots, 1$, quindi $(2, 1^{n - 2}) = (n - 1, 1)'$. Per la @prop:symr-conjugate, $\chi^{(2, 1^{n - 2})} = \varepsilon\chi^{(n - 1, 1)} = \varepsilon(\pi - 1)$.

Una trasposizione fissa $n - 2$ punti e ha segno $-1$, quindi il valore è $-(n - 3) = 3 - n$. Un $n$-ciclo non fissa alcun punto e ha segno $(-1)^{n - 1}$, quindi il valore è $(-1)^{n - 1}(0 - 1) = (-1)^n$. Per $n = 5$ questi sono $-2$ e $-1$, come nella riga $\chi^{(2, 1^3)}$ della @fig:symr-s5-table.
:::

::: solution exr:symr-rational-powers
Sia $c$ un ciclo di $\sigma$ di lunghezza $l$. Allora $l$ divide $m$, quindi $k$ è primo rispetto a $l$, e $c^k$ è di nuovo un ciclo di lunghezza $l$ sugli stessi punti. Dunque $\sigma^k$ ha lo stesso tipo di ciclo di $\sigma$, ed è coniugato a $\sigma$ per il @thm:alt-conjugacy.

Sia $\chi$ il carattere di una rappresentazione $\rho$. Poiché $\rho(\sigma)^m = I$, la matrice $\rho(\sigma)$ è diagonalizzabile con autovalori $\eta_1, \dots, \eta_d$ che sono radici $m$-esime dell'unità. Allora $\chi(\sigma^k) = \sum_i \eta_i^k$, e $\chi(\sigma^k) = \chi(\sigma)$ per $k$ primo con $m$. Sia $\varphi(m)$ il numero di $k \in \{0, \dots, m - 1\}$ primi con $m$. Quindi
$$ \varphi(m)\chi(\sigma) = \sum_{i = 1}^{d} \; \sum_{\gcd(k, m) = 1} \eta_i^k . $$
È sufficiente dimostrare che $S(\eta) = \sum_{\gcd(k, m) = 1}\eta^k$ è un intero per ogni radice $m$-esima dell'unità $\eta$. Per un divisore $e$ di $m$, sia $A(e) = \sum_{0 \le k < m,\ e \mid k}\eta^k$. Questa è una somma geometrica in $\eta^e$ con $m/e$ termini, quindi $A(e) = m/e$ se $\eta^e = 1$ e $A(e) = 0$ altrimenti. Siano $p_1, \dots, p_r$ i primi che dividono $m$. Per inclusione ed esclusione rispetto a questi primi,
$$ S(\eta) = \sum_{I \subseteq \{1, \dots, r\}} (-1)^{|I|}A\Bigl(\prod_{i \in I}p_i\Bigr), $$
che è un intero. Quindi $\chi(\sigma)$ è un intero diviso per $\varphi(m)$, ed è razionale. Per la @prop:bpq-character-values, $\chi(\sigma)$ è anche un intero algebrico, quindi la @prop:bpq-rational dà di nuovo i valori interi del @cor:symr-rational.
:::

::: solution exr:symr-sum-z
La classe di tipo $\lambda$ ha $n!/z_\lambda$ elementi, e le classi riempiono $S_n$. Quindi $\sum_\lambda n!/z_\lambda = n!$, che dà la prima somma. Per la seconda, $\sum_\lambda \varepsilon(\lambda)\,n!/z_\lambda = \sum_{\sigma \in S_n}\varepsilon(\sigma)$. Per $n \ge 2$, la moltiplicazione per $(1\ 2)$ è una biiezione dalle permutazioni pari a quelle dispari, quindi la somma è $0$. Nel linguaggio dei caratteri, le due somme sono $\langle 1, 1 \rangle = 1$ e $\langle \varepsilon, 1 \rangle = 0$.
:::

::: solution exr:symr-s4-matrices
Ordiniamo le partizioni come $(4), (3, 1), (2, 2), (2, 1, 1), (1^4)$. Contando le matrici si ottiene la tabella simmetrica dei $\langle \xi^\lambda, \xi^\mu \rangle$ con le righe
$$ (1, 1, 1, 1, 1), \quad (1, 2, 2, 3, 4), \quad (1, 2, 3, 4, 6), \quad (1, 3, 4, 7, 12), \quad (1, 4, 6, 12, 24) . $$
Ad esempio, le matrici con le somme di riga $(3, 1)$ e le somme di colonna $(2, 1, 1)$ hanno la seconda riga $(1, 0, 0)$, $(0, 1, 0)$ oppure $(0, 0, 1)$, quindi ce ne sono $3$. L'ultima riga è $\xi^\mu(1) = 24/|S_\mu|$.

Scriviamo $\xi^\lambda = \sum_\mu m_{\lambda\mu}\chi^\mu$, con $m_{\lambda\lambda} = 1$ e $m_{\lambda\mu} = 0$ a meno che $\mu \trianglerighteq \lambda$ (per la @prop:symr-triangular). Allora $\langle \xi^\lambda, \xi^\mu \rangle = \sum_\nu m_{\lambda\nu}m_{\mu\nu}$, e le righe di $m$ seguono l'ordine lessicografico una dopo l'altra.

- $\xi^{(4)} = \chi^{(4)}$.
- $\langle \xi^{(3, 1)}, \xi^{(4)} \rangle = 1$ e la norma è $2$, quindi $\xi^{(3, 1)} = \chi^{(4)} + \chi^{(3, 1)}$.
- I prodotti scalari di $\xi^{(2, 2)}$ con le due righe finora sono $1$ e $2$, quindi i suoi coefficienti in $\chi^{(4)}$ e $\chi^{(3, 1)}$ sono $1$ e $1$. La norma $3 = 1 + 1 + 1$ lascia $\chi^{(2, 2)}$ una volta.
- Per $\xi^{(2, 1, 1)}$ i prodotti scalari $1, 3, 4$ danno i coefficienti $1, 2, 1$, e la norma $7 = 1 + 4 + 1 + 1$ lascia $\chi^{(2, 1, 1)}$ una volta.
- Per $\xi^{(1^4)}$ i prodotti scalari $1, 4, 6, 12$ danno i coefficienti $1, 3, 2, 3$, e la norma $24 = 1 + 9 + 4 + 9 + 1$ lascia $\chi^{(1^4)}$ una volta.

Quindi $\xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)}$, e $\xi^{(1^4)} = \chi^{(4)} + 3\chi^{(3, 1)} + 2\chi^{(2, 2)} + 3\chi^{(2, 1, 1)} + \chi^{(1^4)}$. L'ultima è il carattere regolare, in cui ogni $\chi^\mu$ compare tante volte quanto il suo grado.
:::

::: solution exr:symr-lean-inverse
```lean
import Mathlib.GroupTheory.Perm.Cycle.Type

example {n : ℕ} (σ : Equiv.Perm (Fin n)) : IsConj σ σ⁻¹ :=
  Equiv.Perm.isConj_iff_cycleType_eq.mpr (Equiv.Perm.cycleType_inv σ).symm
```
Il lemma `Equiv.Perm.cycleType_inv` afferma che `σ⁻¹.cycleType = σ.cycleType`, poiché l'inverso di un ciclo è un ciclo sugli stessi punti. Quindi `isConj_iff_cycleType_eq` trasforma le uguaglianze tra tipi di ciclo in un coniugio. Per un carattere $\chi$ di $S_n$, si ha $\chi(\sigma^{-1}) = \overline{\chi(\sigma)}$, e $\chi(\sigma^{-1}) = \chi(\sigma)$ poiché $\sigma^{-1}$ è coniugato a $\sigma$. Dunque $\chi(\sigma)$ è reale.
:::

::: solution exr:symr-s6-table
Il test `TestS6` in `examples/A8/symmetric/symmetric_test.go` chiama `Table(6)` e controlla i gradi e che $(3, 2, 1)$ sia l'unica partizione autoconiugata di $6$. Con il controllo $\chi^{\lambda'} = \varepsilon\chi^\lambda$ di `TestTables`, questo fornisce le righe che si annullano sulle permutazioni dispari. `TestTables` controlla che le righe siano ortonormali. Prendiamo le classi di $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2)(3\ 4)(5\ 6)$, $(1\ 2\ 3)$, $(1\ 2\ 3)(4\ 5)$, $(1\ 2\ 3)(4\ 5\ 6)$, $(1\ 2\ 3\ 4)$, $(1\ 2\ 3\ 4)(5\ 6)$, $(1\ 2\ 3\ 4\ 5)$ e $(1\ 2\ 3\ 4\ 5\ 6)$. La tabella è la seguente.

| | $1$ | $2$ | $2^2$ | $2^3$ | $3$ | $3\,2$ | $3^2$ | $4$ | $4\,2$ | $5$ | $6$ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| dimensione | $1$ | $15$ | $45$ | $15$ | $40$ | $120$ | $40$ | $90$ | $90$ | $144$ | $120$ |
| $(6)$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $(5, 1)$ | $5$ | $3$ | $1$ | $-1$ | $2$ | $0$ | $-1$ | $1$ | $-1$ | $0$ | $-1$ |
| $(4, 2)$ | $9$ | $3$ | $1$ | $3$ | $0$ | $0$ | $0$ | $-1$ | $1$ | $-1$ | $0$ |
| $(4, 1, 1)$ | $10$ | $2$ | $-2$ | $-2$ | $1$ | $-1$ | $1$ | $0$ | $0$ | $0$ | $1$ |
| $(3, 3)$ | $5$ | $1$ | $1$ | $-3$ | $-1$ | $1$ | $2$ | $-1$ | $-1$ | $0$ | $0$ |
| $(3, 2, 1)$ | $16$ | $0$ | $0$ | $0$ | $-2$ | $0$ | $-2$ | $0$ | $0$ | $1$ | $0$ |
| $(3, 1^3)$ | $10$ | $-2$ | $-2$ | $2$ | $1$ | $1$ | $1$ | $0$ | $0$ | $0$ | $-1$ |
| $(2, 2, 2)$ | $5$ | $-1$ | $1$ | $3$ | $-1$ | $-1$ | $2$ | $1$ | $-1$ | $0$ | $0$ |
| $(2, 2, 1, 1)$ | $9$ | $-3$ | $1$ | $-3$ | $0$ | $0$ | $0$ | $1$ | $1$ | $-1$ | $0$ |
| $(2, 1^4)$ | $5$ | $-3$ | $1$ | $1$ | $2$ | $0$ | $-1$ | $-1$ | $-1$ | $0$ | $1$ |
| $(1^6)$ | $1$ | $-1$ | $1$ | $-1$ | $1$ | $-1$ | $1$ | $-1$ | $1$ | $1$ | $-1$ |

Le classi dispari sono le colonne $2$, $2^3$, $3\,2$, $4$ e $6$. Soltanto la riga di $(3, 2, 1)$ è $0$ in tutte queste, e $(3, 2, 1)$ è l'unica partizione autoconiugata di $6$. I quadrati dei gradi danno $1 + 25 + 81 + 100 + 25 + 256 + 100 + 25 + 81 + 25 + 1 = 720$.
:::

::: solution exr:symr-row-column-sort
Diciamo che un numero ha livello $j$ quando si trova nella riga $j$ di $t$. Per ipotesi, ogni colonna di $s$ contiene al più un numero di ciascun livello. Modifichiamo $s$ all'interno di ogni colonna, passo per passo per $i = 1, 2, \dots$. Al passo $i$ spostiamo il numero di livello $i$ in ogni colonna, se esiste, alla posizione più alta sotto i numeri dei livelli $1, \dots, i - 1$. Così l'insieme dei numeri in ogni colonna non cambia, quindi l'ipotesi continua a valere.

Dopo il passo $i$, la colonna contiene i numeri dei livelli $1, \dots, i$ nelle sue prime posizioni, e ce ne sono al più $i$. Quindi si trovano nelle prime $i$ righe del nuovo riempimento. Tutti i $\lambda_1 + \dots + \lambda_i$ numeri delle prime $i$ righe di $t$ ora si trovano nelle prime $i$ righe di un riempimento di $\mu$, che ha $\mu_1 + \dots + \mu_i$ posizioni. Quindi $\mu_1 + \dots + \mu_i \ge \lambda_1 + \dots + \lambda_i$ per ogni $i$, e $\mu \trianglerighteq \lambda$.
:::

::: solution exr:symr-unique-orbits
Poiché $\varepsilon\operatorname{Ind}_{S_{\lambda'}}1 = \operatorname{Ind}_{S_{\lambda'}}\operatorname{Res}\varepsilon$, la reciprocità dà $\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = \langle \operatorname{Res}_{S_{\lambda'}}\xi^\lambda, \varepsilon \rangle$. Il carattere $\operatorname{Res}_{S_{\lambda'}}\xi^\lambda$ è il carattere di permutazione di $S_{\lambda'}$ sui tabloidi di forma $\lambda$. È la somma di $\operatorname{Ind}_K^{S_{\lambda'}}1$ sulle orbite, dove $K$ è lo stabilizzatore di un tabloide nell'orbita. Per reciprocità, $\langle \operatorname{Ind}_K 1, \varepsilon \rangle = \langle 1, \operatorname{Res}_K\varepsilon \rangle_K$, che vale $1$ quando $\varepsilon$ è banale su $K$ e $0$ altrimenti.

Sia $s$ un riempimento di $\lambda$ e sia $S_{\lambda'}$ il gruppo delle permutazioni che mandano ogni colonna di $s$ in sé stessa. Le lunghezze delle colonne sono $\lambda'_1, \lambda'_2, \dots$, quindi questo gruppo è coniugato al sottogruppo di Young $S_{\lambda'}$, e indurre da uno o dall'altro dà lo stesso carattere. Lo stabilizzatore di un tabloide $\{t\}$ in esso è il gruppo delle permutazioni che mandano ogni insieme (riga $i$ di $t$) $\cap$ (colonna $j$ di $s$) in sé stesso. Se uno di questi insiemi contiene due numeri, $K$ contiene la loro trasposizione e $\varepsilon$ non è banale su $K$. Altrimenti $K = 1$. Dunque il prodotto scalare è il numero di orbite dei tabloidi $\{t\}$ senza due numeri della stessa riga di $t$ in una stessa colonna di $s$.

Per il punto 2 del @lem:symr-row-column, la riga $i$ di un $t$ di questo tipo ha un numero in ciascuna delle colonne $1, \dots, \lambda_i$ di $s$. Quindi $\{t\}$ fornisce, per ogni colonna $j$, una biiezione tra i numeri della colonna $j$ e le righe $i$ con $\lambda_i \ge j$. Il gruppo delle colonne agisce su queste biiezioni liberamente e con un'unica orbita. Un elemento di questa orbita è il tabloide di $s$ stesso. Quindi esiste esattamente un'orbita, e $\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = 1$.
:::

::: solution exr:symr-split-direct
Sia $\chi = \chi^\lambda$. La funzione $\frac{1}{2}(1 + \varepsilon)$ vale $1$ su $A_n$ e $0$ all'esterno, quindi
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_{A_n} = \frac{2}{n!}\sum_{\sigma \in S_n}\frac{1 + \varepsilon(\sigma)}{2}|\chi(\sigma)|^2 = \langle \chi, \chi \rangle + \langle \chi, \varepsilon\chi \rangle = 1 + \langle \chi, \varepsilon\chi \rangle . $$
Qui $\varepsilon\chi = \chi^{\lambda'}$ è irriducibile per la @prop:symr-conjugate. Se $\lambda' \ne \lambda$, allora $\langle \chi, \varepsilon\chi \rangle = 0$, quindi $\operatorname{Res}\chi$ ha norma $1$ ed è irriducibile. Coincide con $\operatorname{Res}\chi^{\lambda'}$, poiché $\varepsilon = 1$ su $A_n$. Questo è il punto 1.

Se $\lambda' = \lambda$, allora $\operatorname{Res}\chi$ ha norma $2$, quindi $\operatorname{Res}\chi = \theta_1 + \theta_2$ con caratteri irriducibili distinti $\theta_1, \theta_2$ di $A_n$. Sia $\tau = (1\ 2)$ e ${}^\tau\theta(a) = \theta(\tau^{-1}a\tau)$. Per $a \in A_n$, la formula del carattere indotto dà $(\operatorname{Ind}\theta_1)(a) = \theta_1(a) + {}^\tau\theta_1(a)$, e $\operatorname{Ind}\theta_1 = 0$ fuori da $A_n$. Per reciprocità, $\langle \operatorname{Ind}\theta_1, \chi \rangle = \langle \theta_1, \operatorname{Res}\chi \rangle = 1$. Quindi $\operatorname{Ind}\theta_1 = \chi + \psi$ per un carattere $\psi$ oppure $\psi = 0$.

Il carattere $\chi$ è una funzione di classe su $S_n$, quindi ${}^\tau\theta_1 + {}^\tau\theta_2 = \operatorname{Res}\chi = \theta_1 + \theta_2$, e ${}^\tau\theta_1$ è $\theta_1$ oppure $\theta_2$. Supponiamo ${}^\tau\theta_1 = \theta_1$. Allora ${}^\tau\theta_2 = \theta_2$, e la restrizione di $\operatorname{Ind}\theta_1$ è $2\theta_1$. Ma essa contiene anche $\operatorname{Res}\chi = \theta_1 + \theta_2$, il che non è possibile. Quindi ${}^\tau\theta_1 = \theta_2$. Allora $\theta_1(1) = \theta_2(1) = \chi(1)/2$, e $\theta_1$ e $\theta_2$ sono coniugati in $S_n$. Questo è il punto 2.
:::

::: solution exr:symr-s5-gram-schmidt
Usiamo l'ordine delle classi della @sec:symr-tables. Contando i modi di distribuire i cicli nelle righe si ottiene
$$ \xi^{(2, 2, 1)} = 30, 6, 2, 0, 0, 0, 0, \qquad \xi^{(2, 1^3)} = 60, 6, 0, 0, 0, 0, 0, \qquad \xi^{(1^5)} = 120, 0, 0, 0, 0, 0, 0 . $$
Con le dimensioni delle classi $1, 10, 15, 20, 20, 30, 24$, i prodotti scalari di $\xi^{(2, 2, 1)}$ con $\chi^{(5)}, \chi^{(4, 1)}, \chi^{(3, 2)}, \chi^{(3, 1, 1)}$ sono $1, 2, 2, 1$. Per esempio, $\langle \xi^{(2, 2, 1)}, \chi^{(4, 1)} \rangle = \frac{1}{120}(30 \cdot 4 + 10 \cdot 6 \cdot 2) = 2$. Quindi
$$ \chi^{(2, 2, 1)} = \xi^{(2, 2, 1)} - 1 - 2\chi^{(4, 1)} - 2\chi^{(3, 2)} - \chi^{(3, 1, 1)} = 5, -1, 1, -1, -1, 1, 0 . $$
Poi $\langle \xi^{(2, 1^3)}, \chi \rangle = \frac{1}{2}(\chi(1) + \chi((1\ 2)))$, il che dà $1, 3, 3, 3, 2$ per le cinque righe finora. Quindi
$$ \chi^{(2, 1^3)} = \xi^{(2, 1^3)} - 1 - 3\chi^{(4, 1)} - 3\chi^{(3, 2)} - 3\chi^{(3, 1, 1)} - 2\chi^{(2, 2, 1)} = 4, -2, 0, 1, 1, 0, -1 . $$
Infine, $\langle \xi^{(1^5)}, \chi \rangle = \chi(1)$, il che dà $1, 4, 5, 6, 5, 4$, e
$$ \chi^{(1^5)} = \xi^{(1^5)} - \sum_{\mu \ne (1^5)}\chi^\mu(1)\chi^\mu = 1, -1, 1, 1, -1, -1, 1 . $$
Il segno $\varepsilon$ è $1, -1, 1, 1, -1, -1, 1$. Quindi le tre righe sono $\varepsilon\chi^{(3, 2)}$, $\varepsilon\chi^{(4, 1)}$ ed $\varepsilon$, come afferma la @prop:symr-conjugate, poiché $(2, 2, 1) = (3, 2)'$, $(2, 1^3) = (4, 1)'$ e $(1^5) = (5)'$.
:::

::: solution exr:symr-frobenius-formula
1. Sia $\alpha_i \ge 0$. I tabloidi con le dimensioni delle righe $\alpha_1, \dots, \alpha_k$ formano una base di un modulo di permutazione isomorfo a $M^\mu$: basta rinumerare le righe secondo l'ordine delle dimensioni. Un tabloide di questo tipo è fissato da $\sigma$ esattamente quando ogni ciclo di $\sigma$ è contenuto in una sola riga. Quindi $\xi^\alpha(\sigma)$ è il numero di modi per assegnare ogni ciclo a una riga $i$, con le lunghezze nella riga $i$ la cui somma è $\alpha_i$. Quando si sviluppa il prodotto $\prod_j (x_1^{\rho_j} + \dots + x_k^{\rho_j})$, una scelta del termine $x_i^{\rho_j}$ nel fattore $j$ assegna il ciclo $j$ alla riga $i$. Quindi il coefficiente di $x_1^{\alpha_1} \cdots x_k^{\alpha_k}$ conta le stesse assegnazioni. Quando almeno un $\alpha_i$ è negativo, entrambi i membri valgono $0$.
2. Sia $w \ne 1$, e sia $\alpha = \lambda + \delta - w(\delta)$ con tutti $\alpha_i \ge 0$. Per ogni $r$,
$$ \alpha_1 + \dots + \alpha_r = \lambda_1 + \dots + \lambda_r + (\delta_1 + \dots + \delta_r) - (\delta_{w(1)} + \dots + \delta_{w(r)}) \ge \lambda_1 + \dots + \lambda_r , $$
poiché $\delta_1, \dots, \delta_r$ sono i $r$ elementi più grandi di $\delta$. La disuguaglianza è stretta per un certo $r$, poiché $w$ non manda $\{1, \dots, r\}$ su sé stesso per ogni $r$. Sia $\mu$ l'ordinamento di $\alpha$. L'ordinamento può solo aumentare la somma dei primi $r$ elementi, quindi $\mu \trianglerighteq \lambda$ e $\mu \ne \lambda$. Quindi $\omega_\lambda = \xi^\lambda + \sum_{\mu \triangleright \lambda} b_\mu\xi^\mu$ con interi $b_\mu$. Per la @prop:symr-triangular, $\xi^\lambda = \chi^\lambda$ più caratteri $\chi^\nu$ con $\nu \triangleright \lambda$, e ogni $\xi^\mu$ con $\mu \triangleright \lambda$ è una somma di caratteri $\chi^\nu$ con $\nu \trianglerighteq \mu \triangleright \lambda$. Questo dà la forma di $\omega_\lambda$.
3. Usiamo le scomposizioni della @prop:symr-triangular per $S_4$ e dell'@exr:symr-s4-matrices. Per $\lambda = (4)$, $\omega = \xi^{(4)} = \chi^{(4)}$. Per $(3, 1)$ e $(2, 2)$, con $\delta = (1, 0)$, $\omega_{(3, 1)} = \xi^{(3, 1)} - \xi^{(4)} = \chi^{(3, 1)}$ e $\omega_{(2, 2)} = \xi^{(2, 2)} - \xi^{(3, 1)} = \chi^{(2, 2)}$. Per $(2, 1, 1)$, con $\delta = (2, 1, 0)$, i quattro termini non nulli danno $\omega = \xi^{(2, 1, 1)} - \xi^{(2, 2)} - \xi^{(3, 1)} + \xi^{(4)} = \chi^{(2, 1, 1)}$. Per $(1^4)$, con $\delta = (3, 2, 1, 0)$, otto dei $24$ termini sono non nulli, e danno
$$ \omega_{(1^4)} = \xi^{(1^4)} - 3\xi^{(2, 1, 1)} + \xi^{(2, 2)} + 2\xi^{(3, 1)} - \xi^{(4)} . $$
Il coefficiente di $\chi^{(4)}$ è $1 - 3 + 1 + 2 - 1 = 0$, di $\chi^{(3, 1)}$ è $3 - 6 + 1 + 2 = 0$, di $\chi^{(2, 2)}$ è $2 - 3 + 1 = 0$, e di $\chi^{(2, 1, 1)}$ è $3 - 3 = 0$. Quindi $\omega_{(1^4)} = \chi^{(1^4)}$.
:::

::: solution exr:symr-column-sums
1. Una permutazione $q$ manda ogni colonna di $t$ in sé esattamente quando $\sigma q\sigma^{-1}$ manda ogni colonna di $\sigma t$ in sé. Poiché $\varepsilon(\sigma q\sigma^{-1}) = \varepsilon(q)$ e $\sigma\{qt\} = \{(\sigma q\sigma^{-1})\sigma t\}$, la somma per $\sigma e_t$ è la somma per $e_{\sigma t}$.
2. Scriviamo un tabloide con le sue due righe, separate da una barra. Le colonne di $t_1$ sono $\{1, 3\}$ e $\{2, 4\}$, e quelle di $t_2$ sono $\{1, 2\}$ e $\{3, 4\}$. Quindi
$$ e_1 = e_{t_1} = \{12|34\} - \{14|23\} - \{23|14\} + \{34|12\}, \qquad e_2 = e_{t_2} = \{13|24\} - \{14|23\} - \{23|14\} + \{24|13\} . $$
Sono indipendenti, poiché solo $e_1$ contiene il tabloide $\{12|34\}$. Se $q$ manda ogni colonna di $t$ in sé, allora $e_{qt} = \varepsilon(q)e_t$. Per il punto 1, $(1\ 2)e_2 = e_{(1\ 2)t_2} = -e_2$, e nello stesso modo $(3\ 4)e_2 = -e_2$. Il riempimento $(1\ 2)t_1$ ha le colonne $\{2, 3\}$ e $\{1, 4\}$, e $e_{(1\ 2)t_1} = \{12|34\} - \{13|24\} - \{24|13\} + \{34|12\} = e_1 - e_2$. Lo stesso vale per $(3\ 4)t_1$. Infine, $(2\ 3)t_1 = t_2$ e $(2\ 3)t_2 = t_1$. Quindi le matrici sono
$$ (1\ 2), (3\ 4) \mapsto \begin{pmatrix} 1 & 0 \\ -1 & -1 \end{pmatrix}, \qquad (2\ 3) \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$
Queste tre trasposizioni generano $S_4$, quindi il sottospazio generato da $e_1$ ed $e_2$ è un sottomodulo.
3. Siano $A$ e $B$ le matrici di $(1\ 2)$ e $(2\ 3)$. Le tracce in $1$ e $(1\ 2)$ sono $2$ e $0$. La matrice di $(3\ 4)$ è anch'essa $A$, e $A^2 = I$, quindi $(1\ 2)(3\ 4)$ ha traccia $2$. I prodotti $AB$ e $ABA$ sono le matrici di $(1\ 2)(2\ 3)$ e $(1\ 2)(2\ 3)(3\ 4)$, un $3$-ciclo e un $4$-ciclo. Le loro tracce sono $-1$ e $0$. Quindi il carattere è $2, 0, 2, -1, 0$ sulle classi di $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3\ 4)$. Questo è $\chi^{(2, 2)}$, il carattere di grado $2$ della @sec:ctab-opening.
:::
