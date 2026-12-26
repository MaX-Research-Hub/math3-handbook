---
title: Soluzioni
source: content/N8-fourier-analysis/09-finite-abelian-groups/solutions.md
source_hash: "1f847003"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:fagr-examples
1. Le somme senza fattore sono $\sqrt4 \, X_k$, cioè $10, -2 + 2i, -2, -2 - 2i$. Le medie sono $\frac52, \frac{-1 + i}{2}, -\frac12, \frac{-1 - i}{2}$.
2. Hanno modulo $1$, e trasformano una somma in un prodotto.
3. $1024^2 = 1048576$.
:::

::: answer chk:fagr-characters
1. $\chi(x)\chi(-x) = \chi(0) = 1$, quindi $\chi(-x) = \chi(x)^{-1}$. Per un numero complesso di modulo $1$ l'inverso è il coniugato.
2. Nove, per la @prop:fagr-product. Ogni valore è un prodotto di due radici cubiche dell'unità, quindi è una radice cubica dell'unità.
3. $\overline{\chi_2}\chi_5 = \chi_3$ non è banale, quindi la media è $0$.
:::

::: answer chk:fagr-fourier
1. Sono le estensioni del carattere banale di $H$, quindi ce ne sono $\frac{24}{4} = 6$.
2. $\hat\chi(\psi) = \langle \psi, \chi \rangle$ vale $1$ per $\psi = \chi$ e $0$ per tutti gli altri $\psi$.
3. Serve $\hat f \hat g = \hat f$ per ogni $f$, quindi $\hat g = 1$ ovunque, e $g = |G| \, \delta_0$.
:::

::: answer chk:fagr-dirichlet
1. $\varphi(12) = 4$.
2. Per $n \equiv 4 \pmod 5$.
3. Allora $\chi(a) = 0$ per ogni $\chi$, quindi il primo membro è $0$, benché $n \equiv a$.
:::

::: answer chk:fagr-uses
1. Qui $c(1) = 1$ e $c(0) = c(2) = 0$, quindi $\lambda_k = e^{-2\pi i k/3}$: i numeri $1$, $e^{-2\pi i/3}$ ed $e^{2\pi i/3}$.
2. $2^n \delta_0$, per l'@eq:fagr-sum-rule.
3. $k = 1$ e $k = N - 1$, dove $\cos^2 \frac{\pi k}{N}$ è più vicino a $1$.
:::

::: answer chk:fagr-fft
1. $\frac{16}{2} \cdot 4 = 32$.
2. $3$ in binario è $011$, e $110$ è $6$. Quindi $a_3$ si trova nella posizione $6$.
3. Altrimenti $q$ non ha inverso modulo $p$. Allora coppie diverse $(u, v)$ danno lo stesso $j = qu + pv$, e alcuni $j$ non compaiono.
:::

::: answer chk:fagr-multiplication
1. Il prodotto ha $201$ coefficienti, quindi $N = 256$.
2. Il coefficiente $-1$ di $x^2$ viene sommato al termine costante, quindi il risultato è $(0, 0)$.
3. I coefficienti calcolati hanno piccoli errori, e le cifre e i riporti sono definiti solo per interi.
:::

## Soluzioni

::: solution exr:fagr-z4
$\chi_k(j) = i^{jk}$, quindi per $j = 0, 1, 2, 3$ le righe sono $\chi_0 = (1, 1, 1, 1)$, $\chi_1 = (1, i, -1, -i)$, $\chi_2 = (1, -1, 1, -1)$ e $\chi_3 = (1, -i, -1, i)$. Allora $4 \langle \chi_1, \chi_3 \rangle = 1 \cdot 1 + (-i)(-i) + (-1)(-1) + i \cdot i = 1 - 1 + 1 - 1 = 0$.
:::

::: solution exr:fagr-indicator
Solo $j = 0$ contribuisce, quindi $\hat f(k) = \frac1N$ per ogni $k$. La media di $|f|^2$ è $\frac1N$, e $\sum_k |\hat f(k)|^2 = N \cdot \frac{1}{N^2} = \frac1N$.
:::

::: solution exr:fagr-count-64
$\frac{64}{2} \log_2 64 = 32 \cdot 6 = 192$. La somma diretta richiede $64^2 = 4096$ moltiplicazioni, circa $21$ volte di più.
:::

::: solution exr:fagr-bits
Per l'@eq:fagr-walsh-character sono le otto funzioni $(-1)^{a_1 x_1 + a_2 x_2 + a_3 x_3}$ con $a \in (\mathbb{Z}/2\mathbb{Z})^3$. Il valore in $(1, 1, 0)$ è $1$ quando $a_1 = a_2$, e in $(0, 1, 1)$ quando $a_2 = a_3$. Quindi ce ne sono due, per $a = (0, 0, 0)$ e $a = (1, 1, 1)$. È d'accordo con il @thm:fagr-dual-size: i due elementi generano un sottogruppo con $4$ elementi, e $\frac84 = 2$.
:::

::: solution exr:fagr-mod-eight
Gli invertibili sono $1, 3, 5, 7$, e $9$, $25$ e $49$ sono $1$ modulo $8$. Quindi $\chi(n)^2 = 1$ e tutti i valori sono $1$ o $-1$. Poiché $7 \equiv 3 \cdot 5$, un carattere è determinato da $\chi(3)$ e $\chi(5)$. Ci sono $\varphi(8) = 4$ caratteri, quindi tutte e quattro le scelte compaiono. I valori in $1, 3, 5, 7$ sono
$$ \chi_0 = (1, 1, 1, 1) , \quad \chi_1 = (1, 1, -1, -1) , \quad \chi_2 = (1, -1, 1, -1) , \quad \chi_3 = (1, -1, -1, 1) , $$
e tutti sono $0$ per $n$ pari. Per l'@eq:fagr-progression con $a = 3$, l'indicatrice della classe $3$ è $\frac14 (\chi_0 + \chi_1 - \chi_2 - \chi_3)$.
:::

::: solution exr:fagr-circulant-row
La matrice è simmetrica, quindi la prima riga è anche la prima colonna, e $c = (2, -1, 0, -1)$. Per l'@eq:fagr-eigenvalue $\lambda_k = 2 - e^{-2\pi i k/4} - e^{2\pi i k/4} = 2 - 2\cos \frac{\pi k}{2}$. Per $k = 0, 1, 2, 3$ ottieni $0, 2, 4, 2$. I vettori $\frac12 (\chi_k(0), \chi_k(1), \chi_k(2), \chi_k(3))$ formano una base ortonormale di $\mathbb{C}^4$.
:::

::: solution exr:fagr-walsh-square
Per $n = 0$ entrambe le affermazioni valgono per la matrice $(1)$. Supponile valide per $V = W_{n-1}$. La trasposta di una matrice a blocchi scambia i due blocchi fuori dalla diagonale e li traspone. Qui questi due blocchi sono uguali e tutti i blocchi sono simmetrici, quindi $W_n$ è simmetrica. Il prodotto dei blocchi è
$$ W_n^2 = \begin{pmatrix} V^2 + V^2 & V^2 - V^2 \\ V^2 - V^2 & V^2 + V^2 \end{pmatrix} = \begin{pmatrix} 2V^2 & 0 \\ 0 & 2V^2 \end{pmatrix} = 2 \cdot 2^{n-1} I = 2^n I . $$
:::

::: solution exr:fagr-six
Qui $j = 3u + 2v$. Per $u = 0$ le somme interne sono la trasformata di $(a_0, a_2, a_4) = (1, 3, 5)$, che è $(9, -3 + \sqrt3 \, i, -3 - \sqrt3 \, i)$. Per $u = 1$ sono la trasformata di $(a_3, a_5, a_1) = (4, 6, 2)$, che è $(12, -2\sqrt3 \, i, 2\sqrt3 \, i)$. Ora $A_k$ è l'elemento $k \bmod 3$ del primo elenco più $(-1)^k$ per lo stesso elemento del secondo. Quindi
$$ A = \big( 21, \; -3 + 3\sqrt3 \, i, \; -3 + \sqrt3 \, i, \; -3, \; -3 - \sqrt3 \, i, \; -3 - 3\sqrt3 \, i \big) . $$
Il metodo conta $6 \cdot (2 + 3) = 30$ moltiplicazioni, mentre la somma diretta ne conta $36$.
:::

::: solution exr:fagr-cube-walk
1. Un passo ha $\mu(0) = \frac12$ e $\mu(e) = \frac{1}{2n}$ per ciascuna delle $n$ sequenze $e$ con un solo uno. Per l'@eq:fagr-eigenvalue $\lambda_a = \frac12 + \frac{1}{2n} \sum_{i=1}^n (-1)^{a_i}$. La somma ha $|a|$ termini uguali a $-1$ e $n - |a|$ termini uguali a $1$, quindi $\lambda_a = \frac12 + \frac{n - 2|a|}{2n} = 1 - \frac{|a|}{n}$.
2. Per $n = 3$ ci sono $1, 3, 3, 1$ sequenze con $|a| = 0, 1, 2, 3$. Poiché $\hat p_0 = \frac18$ ovunque, l'inversione in $x = 0$ dà, per $t \ge 1$,
$$ p_t(0) = \frac18 \Big( 1 + 3 \Big( \frac23 \Big)^t + 3 \Big( \frac13 \Big)^t \Big) . $$
Per $t = 2$ ottieni $\frac18 \big( 1 + \frac43 + \frac13 \big) = \frac13$. I cammini sono: restare fermi due volte, con probabilità $\frac14$, oppure cambiare un bit e rimetterlo com'era, con probabilità $\frac12 \cdot \frac16 = \frac{1}{12}$. La somma è $\frac13$.
:::

::: hint exr:fagr-poisson
Sostituisci l'@eq:fagr-inversion nel primo membro. La restrizione di $\chi$ a $H$ è un carattere di $H$, quindi la sua media su $H$ è $1$ oppure $0$. In $\mathbb{Z}/N\mathbb{Z}$ sia $H$ il sottogruppo dei $n$ multipli di $m$. Allora $\chi_k(mj) = e^{2\pi i jk/n}$, e questo vale $1$ per ogni $j$ esattamente quando $n$ divide $k$. Per $H = \{0\}$ la formula è l'inversione in $0$. Per $H = G$ è la definizione di $\hat f(\chi_0)$.
:::

::: hint exr:fagr-orthogonality-again
I valori formano un insieme finito chiuso per prodotto. Se ha $m$ elementi, la moltiplicazione per un valore li permuta, quindi $z^m = 1$ per ogni valore $z$, e i $m$ valori sono tutte le $m$-esime radici dell'unità. Se $\chi(a) = z$, allora l'applicazione $x \mapsto x + a$ manda le soluzioni di $\chi(x) = 1$ sulle soluzioni di $\chi(x) = z$.
:::

::: hint exr:fagr-inversion-again
La moltiplicazione per $\psi$ permuta $\hat G$, quindi $S = \sum_\chi \chi(x)$ soddisfa $\psi(x) S = S$. Il secondo membro dell'@eq:fagr-inversion è $\sum_y f(y) \, \frac{1}{|G|} \sum_\chi \chi(x - y)$, e resta solo $y = x$. Qui serve $|\hat G| = |G|$.
:::

::: hint exr:fagr-radix-three
Prendi $p = 3$ nell'@eq:fagr-general-step, e siano $E_k, O_k, Q_k$ le somme interne per $s = 0, 1, 2$. In $k + lm$ le somme interne sono le stesse e $\omega_N^{-s(k + lm)} = \omega_N^{-sk} \omega_3^{-sl}$. Il conteggio soddisfa $M(3m) = 3M(m) + 2m$ con $M(1) = 0$.
:::

::: hint exr:fagr-double-dual-again
L'applicazione $k \mapsto \chi_k$ porta i caratteri di $\hat G$ in quelli di $\mathbb{Z}/N\mathbb{Z}$, che sono $k \mapsto e^{2\pi i jk/N} = \chi_k(j)$. Per il prodotto, un carattere del duale di $G \times H$ è una funzione della coppia $(\chi, \psi)$ per la @prop:fagr-product. Usa di nuovo la stessa proposizione per $\hat G \times \hat H$.
:::

::: hint exr:fagr-cooley-tukey
1. Le somme interne sono $r_1$ trasformate di lunghezza $r_2$, con $r_1 r_2^2 = N r_2$ operazioni. La somma esterna ha $r_1$ termini per ciascuno dei $N$ valori di $k$.
2. Usa la prima parte con $r_2 \cdots r_n$ al posto di $r_2$, e procedi per induzione su $n$.
3. $\frac{r}{\log_2 r}$ vale $2$, $1.893$ e $2$ per $r = 2, 3, 4$. La funzione $\frac{x}{\log x}$ decresce fino a $x = e$ e cresce dopo. Il guadagno è tra il $5$ e il $6$ percento.
:::

::: hint exr:fagr-dirichlet-four
1. La serie è $1 - 3^{-s} + 5^{-s} - \cdots$, con termini il cui valore assoluto decresce a $0$. Per $s = 1$ integra $\frac{1}{1 + x^2} = 1 - x^2 + \dots \pm x^{2n} + r_n(x)$ su $[0, 1]$, con $|r_n(x)| \le x^{2n+2}$.
2. Sviluppa il prodotto finito su $p \le P$ in serie geometriche, e usa la fattorizzazione unica di $n$. Il logaritmo del prodotto differisce da $\sum_p \chi(p) p^{-s}$ al più di $\sum_p p^{-2s}$, poiché $|\log(1 - u) + u| \le u^2$ per $|u| \le \frac12$.
3. Usa l'@eq:fagr-prime-sum per $a = 1$ e $a = 3$. Il termine con $\chi_0$ tende a infinito.
:::

::: solution exr:fagr-compute
I programmi sono `DFT` e `InPlace` in `examples/N8/fft/fft.go`. La tabella riporta un'esecuzione in Go 1.26 su un server virtuale condiviso con processore da 2.0 GHz. I tempi sono in millisecondi e variano da esecuzione a esecuzione e da macchina a macchina.

| $N$ | $N^2$ | $\frac N2 \log_2 N$ | diretta | rapida | differenza massima |
| --- | --- | --- | --- | --- | --- |
| $2^4$ | $256$ | $32$ | $0.0036$ | $0.0004$ | $1.1 \cdot 10^{-15}$ |
| $2^6$ | $4096$ | $192$ | $0.021$ | $0.0018$ | $4 \cdot 10^{-15}$ |
| $2^8$ | $65536$ | $1024$ | $0.34$ | $0.0083$ | $2.2 \cdot 10^{-14}$ |
| $2^{10}$ | $1048576$ | $5120$ | $8.6$ | $0.046$ | $8 \cdot 10^{-14}$ |
| $2^{12}$ | $16777216$ | $24576$ | $485$ | $0.215$ | $3.6 \cdot 10^{-13}$ |
| $2^{14}$ | $268435456$ | $114688$ | $9800$ | $0.98$ | $1.9 \cdot 10^{-12}$ |
| $2^{16}$ | $4294967296$ | $524288$ | $220000$ | $5.8$ | $8.2 \cdot 10^{-12}$ |

Quando $N$ diventa quattro volte più grande, le moltiplicazioni della somma diretta diventano $16$ volte di più. In questa esecuzione, da $2^6$ in poi, il tempo della somma diretta cresce di un fattore tra $16$ e $56$, per $N$ grande più delle moltiplicazioni. La ragione più probabile è che le potenze $w_r$ vengono lette da posizioni di memoria distanti. Le moltiplicazioni della trasformata rapida crescono di un fattore $4 \cdot \frac{n + 2}{n}$ da $N = 2^n$ a $2^{n+2}$, e il suo tempo di un fattore tra $4$ e $6$. Una trasformata e la sua inversa con il metodo rapido per $N = 2^{16}$ restituiscono i dati iniziali con un errore di $1.2 \cdot 10^{-15}$. Questo suggerisce che le differenze nella tabella vengono soprattutto dalla somma diretta, che somma $N$ termini arrotondati.
:::

::: solution exr:fagr-lean
Mathlib contiene l'enunciato come lemma `ZMod.dft_dft`.

```lean
import Mathlib

example (N : ℕ) [NeZero N] (Φ : ZMod N → ℂ) :
    ZMod.dft (ZMod.dft Φ) = fun j ↦ (N : ℂ) • Φ (-j) :=
  ZMod.dft_dft Φ
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.

La somma senza fattore è $N$ volte la nostra trasformata su $\mathbb{Z}/N\mathbb{Z}$. Due trasformate danno il fattore $N^2$, e $N^2 \cdot \frac1N = N$.
:::
