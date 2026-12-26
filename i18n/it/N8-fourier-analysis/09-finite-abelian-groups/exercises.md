---
title: Esercizi
source: content/N8-fourier-analysis/09-finite-abelian-groups/exercises.md
source_hash: "7e8e8ccd"
translator: agent
reviewed_by: ""
---

::: exercise exr:fagr-z4 {level=1}
Scrivi la tabella dei caratteri di $\mathbb{Z}/4\mathbb{Z}$ e controlla l'ortogonalità di $\chi_1$ e $\chi_3$ sommando quattro numeri.
:::

::: exercise exr:fagr-indicator {level=1}
Sia $f$ la funzione che vale $1$ nella classe $0$ di $\mathbb{Z}/N\mathbb{Z}$ e $0$ nelle altre. Trova $\hat f$ e controlla che valga l'identità di Plancherel.
:::

::: exercise exr:fagr-count-64 {level=1}
Quante moltiplicazioni complesse richiede la trasformata in base 2 su $64$ punti, secondo la regola della Sezione 9.6? Confronta con la somma diretta.
:::

::: exercise exr:fagr-bits {level=2}
Trova tutti i caratteri di $(\mathbb{Z}/2\mathbb{Z})^3$. Quanti di essi valgono $1$ sia in $(1, 1, 0)$ sia in $(0, 1, 1)$?
:::

::: exercise exr:fagr-mod-eight {level=2}
Dimostra che ogni elemento di $(\mathbb{Z}/8\mathbb{Z})^\times$ ha quadrato uguale a $1$. Trova i caratteri di Dirichlet modulo $8$ e scrivi l'indicatrice della classe $3$ come loro combinazione lineare.
:::

::: exercise exr:fagr-circulant-row {level=2}
Trova gli autovalori della matrice circolante con prima riga $(2, -1, 0, -1)$ e una base ortonormale di autovettori.
:::

::: exercise exr:fagr-walsh-square {level=2}
Dimostra per induzione dall'@eq:fagr-walsh-blocks, senza caratteri, che $W_n$ è simmetrica e $W_n^2 = 2^n I$.
:::

::: exercise exr:fagr-six {level=2}
Calcola le somme senza fattore di $a = (1, 2, 3, 4, 5, 6)$ con l'@eq:fagr-coprime-step per $p = 2$ e $q = 3$. Quante moltiplicazioni conta il metodo e quante la somma diretta?
:::

::: exercise exr:fagr-cube-walk {level=2}
Una persona cammina su $(\mathbb{Z}/2\mathbb{Z})^n$ e parte da $0$. A ogni passo resta ferma con probabilità $\frac12$. Altrimenti cambia uno dei $n$ bit, ciascuno con la stessa probabilità.

1. Dimostra che il passo moltiplica il coefficiente di $\chi_a$ per $1 - \frac{|a|}{n}$, dove $|a|$ è il numero di uni in $a$.
2. Per $n = 3$ trova la probabilità $p_t(0)$ di essere in $0$ dopo $t$ passi. Controlla il caso $t = 2$ elencando i cammini.
:::

::: exercise exr:fagr-poisson {level=3}
Sia $H$ un sottogruppo di $G$. Dimostra la formula di somma di Poisson
$$ \frac{1}{|H|} \sum_{x \in H} f(x) = \sum_{\chi = 1 \text{ su }  H} \hat f(\chi) , $$
e deduci per $G = \mathbb{Z}/N\mathbb{Z}$ con $N = mn$ che
$$ \frac1n \sum_{j=0}^{n-1} f(mj) = \sum_{l=0}^{m-1} \hat f(ln) . $$
Quale formula della Sezione 9.3 corrisponde al caso $H = G$?
:::

::: exercise exr:fagr-orthogonality-again {level=3}
Dimostra il @thm:fagr-orthogonality in un secondo modo. Dimostra che i valori di un carattere $\chi \ne \chi_0$ sono tutte le radici $m$-esime dell'unità per un $m \ge 2$, e che ogni valore è assunto lo stesso numero di volte. Poi usa il @thm:uni-sum-zero.
:::

::: exercise exr:fagr-inversion-again {level=3}
Dimostra il @thm:fagr-inversion senza usare il fatto che i caratteri formano una base. Prima dimostra che $\sum_\chi \chi(x) = 0$ per $x \ne 0$, con un carattere $\psi$ tale che $\psi(x) \ne 1$. Poi sostituisci la definizione di $\hat f(\chi)$ nel secondo membro dell'@eq:fagr-inversion.
:::

::: exercise exr:fagr-radix-three {level=3}
Sia $N = 3m$. Trova tre formule come l'@eq:fagr-step per $A_k$, $A_{k+m}$ e $A_{k+2m}$ con $0 \le k < m$. Dimostra che per $N = 3^n$ il metodo richiede $\frac{2N}{3} \log_3 N$ moltiplicazioni per i fattori $\omega_N^{-sk}$ con $s = 1, 2$, se non si contano i prodotti per le radici cubiche dell'unità fissate.
:::

::: exercise exr:fagr-double-dual-again {level=3}
Dimostra a mano il @thm:fagr-double-dual per $G = \mathbb{Z}/N\mathbb{Z}$: elenca i caratteri di $\hat G$. Poi dimostra che se il teorema vale per $G$ e per $H$, allora vale per $G \times H$.
:::

::: exercise exr:fagr-cooley-tukey {level=4 source=cooley1965}
Cooley e Tukey contano un'operazione per ogni prodotto seguito da un'addizione.

1. Per $N = r_1 r_2$ calcola direttamente le somme nell'@eq:fagr-general-step con $p = r_1$ e $m = r_2$. Dimostra che bastano $N(r_1 + r_2)$ operazioni.
2. Dimostra che bastano $N(r_1 + \dots + r_n)$ operazioni per $N = r_1 \cdots r_n$.
3. Sia ogni $r_i$ uguale a $r$. Dimostra che il numero è $N \log_2 N \cdot \frac{r}{\log_2 r}$ e trova il numero intero $r \ge 2$ per cui è minimo. Di quanto si guadagna rispetto a $r = 2$?
:::

::: exercise exr:fagr-dirichlet-four {level=4 source=dirichlet1837}
Segui la dimostrazione di Dirichlet per $q = 4$. Sia $\chi$ il carattere modulo $4$ con $\chi(3) = -1$.

1. Dimostra che $\frac23 \le L(s, \chi) \le 1$ per $s \ge 1$, e che $L(1, \chi) = \frac{\pi}{4}$.
2. Dimostra che $L(s, \chi) = \prod_p \big( 1 - \chi(p) p^{-s} \big)^{-1}$ per $s > 1$. Deduci che $\sum_p \chi(p) p^{-s}$ resta limitato per $s \to 1$.
3. Concludi che ci sono infiniti primi $p \equiv 1$ e infiniti primi $p \equiv 3 \pmod 4$.
:::

::: exercise exr:fagr-compute {level=2 compute=true}
Scrivi un programma per la trasformata diretta e per la trasformata in base 2. Per $N = 2^4, 2^6, \dots, 2^{16}$ e numeri reali casuali $a_j$ in $[-1, 1]$, stampa i due numeri di moltiplicazioni, i due tempi e la massima differenza tra i due risultati. La somma diretta per $2^{16}$ richiede $4.3 \cdot 10^9$ moltiplicazioni e può durare diversi minuti, quindi parti da $N$ più piccoli. Di quale fattore cresce ogni tempo quando $N$ diventa quattro volte più grande?
:::

::: exercise exr:fagr-lean {level=2 lean=true}
In Mathlib, `ZMod.dft` è la somma senza fattore su `ZMod N`. Enuncia e dimostra in Lean che la trasformata della trasformata di `Φ : ZMod N → ℂ` è $j \mapsto N \, \Phi(-j)$. Perché il fattore qui è $N$, mentre nell'@eq:fagr-twice è $\frac{1}{|G|}$?
:::

## Approfondimenti

- Un'onda su un orologio con otto ore non può ruotare più velocemente di $\chi_4$. Spiega a un compagno perché $\chi_7$ è un'onda lenta e che legame c'è con le ruote che sembrano girare all'indietro in un film.
- La trasformata su $G$ non richiede integrali né limiti. Spiega quali passaggi del Capitolo 3 diventano più brevi per un gruppo finito.
- Progetto: registra un secondo di un suono musicale, calcola la sua trasformata rapida e trova le note dai coefficienti più grandi. Spiega come la durata della registrazione limita la precisione delle frequenze.
