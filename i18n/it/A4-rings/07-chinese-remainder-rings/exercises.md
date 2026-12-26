---
title: Esercizi
source: content/A4-rings/07-chinese-remainder-rings/exercises.md
source_hash: "9f5eb349"
translator: agent
reviewed_by: ""
---

::: exercise exr:rcrt-system {level=1}
1. Usa l'@alg:rcrt-integers per risolvere $x \equiv 1 \pmod 4$, $x \equiv 2 \pmod 9$ e $x \equiv 3 \pmod 5$. Dai gli elementi $e_1$, $e_2$, $e_3$ e la soluzione compresa tra $0$ e $179$.
2. I moduli del sistema $x \equiv 3 \pmod 4$, $x \equiv 5 \pmod 6$ non sono coprimi. Dimostra che ammette soluzioni e trovale tutte.
3. Dimostra che $x \equiv 1 \pmod 4$, $x \equiv 2 \pmod 6$ non ha soluzione.
:::

::: exercise exr:rcrt-idempotents-z12 {level=1}
1. Trova tutti gli idempotenti di $\mathbb{Z}/12$ elevando al quadrato le dodici classi.
2. Confronta il tuo elenco con la @prop:rcrt-idempotents-zn.
3. Prendi $e = 4$. Trova gli anelli $4 \cdot \mathbb{Z}/12$ e $9 \cdot \mathbb{Z}/12$, le loro identità e gli anelli $\mathbb{Z}/n$ ai quali sono isomorfi.
:::

::: exercise exr:rcrt-three-values {level=1}
1. Trova il polinomio $f$ in $\mathbb{Q}[x]$ di grado al più $2$ tale che $f(-1) = 2$, $f(1) = 0$ e $f(2) = 5$, usando la base di Lagrange.
2. Trova il polinomio $f$ in $\mathbb{F}_7[x]$ di grado al più $2$ tale che $f(0) = 1$, $f(1) = 2$ e $f(2) = 4$.
:::

::: exercise exr:rcrt-x-and-x-minus-1 {level=2}
1. Dimostra che gli ideali $(x)$ e $(x - 1)$ di $\mathbb{Z}[x]$ sono coprimi e che il loro prodotto è $(x^2 - x)$.
2. Dimostra che $\mathbb{Z}[x]/(x^2 - x) \cong \mathbb{Z} \times \mathbb{Z}$ tramite $f \mapsto (f(0), f(1))$.
3. Trova gli elementi $e_1$ ed $e_2$ della dimostrazione del @thm:rcrt-crt e verifica che le loro classi siano idempotenti.
4. Dimostra che $\mathbb{Z}[x]/(x^2 - 2x)$ non è isomorfo a $\mathbb{Z} \times \mathbb{Z}$ tramite l'applicazione stessa. Trova una coppia di interi che non è una coppia di valori $(f(0), f(2))$.
:::

::: exercise exr:rcrt-product-intersection {level=2}
1. Dimostra che $(I \cap J)(I + J) \subseteq IJ$ per tutti gli ideali $I$ e $J$ di un anello commutativo.
2. Deduci la @prop:rcrt-product-inter per due ideali.
3. Trova $IJ$ e $I \cap J$ per gli ideali $I = (x)$ e $J = (x, y)$ di $\mathbb{Q}[x, y]$ e mostra che sono diversi.
:::

::: exercise exr:rcrt-gaussian-5 {level=2}
1. Usa la @prop:ufd-gaussian-mod-p e la scomposizione $x^2 + 1 = (x - 2)(x + 2)$ su $\mathbb{F}_5$ per dimostrare che $\mathbb{Z}[i]/(5) \cong \mathbb{F}_5 \times \mathbb{F}_5$.
2. Trova i due idempotenti di $\mathbb{Z}[i]/(5)$ diversi da $0$ e $1$, nella forma $a + bi$ con $0 \leq a, b \leq 4$, e verifica che siano idempotenti.
3. Dimostra che $\mathbb{Z}[i]/(3)$ è un campo, quindi non è un prodotto di due anelli non nulli.
:::

::: exercise exr:rcrt-hermite-one {level=2}
1. Trova il polinomio $f$ in $\mathbb{Q}[x]$ di grado al più $2$ tale che $f(1) = 2$, $f'(1) = -1$ e $f''(1) = 4$. Scrivila in potenze di $x - 1$.
2. Trova il polinomio $f$ di grado al più $2$ tale che $f(0) = 1$, $f'(0) = 0$ e $f(1) = 0$, usando gli ideali $(x^2)$ e $(x - 1)$.
3. Spiega perché il punto 1 è il caso $k = 1$ del @cor:rcrt-hermite e perché corrisponde alla formula di Taylor.
:::

::: exercise exr:rcrt-roots-105 {level=2}
1. Trova gli elementi $e_1$, $e_2$, $e_3$ dell'@alg:rcrt-integers per i moduli $3$, $5$ e $7$.
2. Trova le otto radici quadrate di $1$ in $\mathbb{Z}/105$ come somme $\pm e_1 \pm e_2 \pm e_3$.
3. Per ogni radice quadrata $u \neq \pm 1$, calcola $\gcd(u - 1, 105)$.
:::

::: exercise exr:rcrt-crt-induction {level=3}
Dimostra il @thm:rcrt-crt per $k$ ideali per induzione su $k$, a partire dal caso $k = 2$.

1. Dimostra il caso $k = 2$ usando gli elementi $a$ e $b$ dell'@eq:rcrt-one.
2. Per $k \geq 3$, poni $J = I_1 \cdots I_{k-1}$. Dimostra che $J$ e $I_k$ sono coprimi e che $R/JI_k \cong R/J \times R/I_k$.
3. Concludi l'induzione e verifica che l'isomorfismo che ottieni è l'applicazione dell'@eq:rcrt-map.
:::

::: exercise exr:rcrt-split-direct {level=3}
Sia $e$ un idempotente di un anello commutativo $R$. Dimostra la @prop:rcrt-idempotent-split senza usare il @thm:rcrt-crt.

1. Dimostra che $Re = \{re : r \in R\}$ è chiuso rispetto alla somma e al prodotto di $R$ e che è un anello con identità $e$.
2. Dimostra che $R \to Re \times R(1 - e)$, $r \mapsto (re, r(1 - e))$, è un isomorfismo di anelli.
3. Dimostra che un dominio non ha idempotenti diversi da $0$ e $1$, quindi un dominio non è un prodotto di due anelli non nulli.
4. Siano $e$ ed $f$ idempotenti con $ef = 0$. Dimostra che $e + f$ è idempotente.
:::

::: exercise exr:rcrt-x4-minus-1 {level=3}
Scrivi ogni anello come prodotto di campi, usando la scomposizione di $x^4 - 1$ e il @thm:rcrt-crt.

1. $\mathbb{C}[x]/(x^4 - 1)$.
2. $\mathbb{R}[x]/(x^4 - 1)$, con $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$.
3. $\mathbb{F}_5[x]/(x^4 - 1)$ e $\mathbb{F}_3[x]/(x^4 - 1)$.

In ogni caso, conta gli idempotenti.
:::

::: exercise exr:rcrt-needs-coprime {level=3}
Siano $I$ e $J$ ideali di un anello commutativo $R$.

1. Dimostra che l'applicazione $R/(I \cap J) \to R/I \times R/J$ è suriettiva esattamente quando $I + J = R$. Suggerimento: se $r$ viene mandato in $(1, 0)$, considera $1 - r$ e $r$.
2. Dimostra che $\mathbb{Z}/mn \to \mathbb{Z}/m \times \mathbb{Z}/n$ è un isomorfismo esattamente quando $\gcd(m, n) = 1$.
3. In $\mathbb{Z}[x]$, poni $I = (2)$ e $J = (x)$. Dimostra che $(1, 0)$ non appartiene all'immagine di $\mathbb{Z}[x] \to \mathbb{Z}[x]/I \times \mathbb{Z}[x]/J$.
:::

::: exercise exr:rcrt-sunzi {level=4 source=oconnor2003sz}
Il *Sunzi Suanjing* chiede di trovare un numero che lascia il resto $2$ quando si conta a gruppi di tre, il resto $3$ quando si conta a gruppi di cinque e il resto $2$ quando si conta a gruppi di sette. La sua regola moltiplica i tre resti per $70$, $21$ e $15$, somma e sottrae multipli di $105$ [@oconnor2003sz].

1. Dimostra che $70$, $21$ e $15$ sono gli elementi $e_1$, $e_2$, $e_3$ dell'@alg:rcrt-integers per i moduli $3$, $5$ e $7$, e verifica che siano idempotenti modulo $105$.
2. Usa la regola per trovare il numero e verifica il risultato.
3. Trova i numeri che svolgono il ruolo di $70$, $21$ e $15$ per i moduli $4$, $5$ e $9$.
:::

::: exercise exr:rcrt-qin {level=4 source=oconnor2003qj}
Qin Jiushao, nel suo trattato del 1247, risolve sistemi i cui moduli non sono a due a due coprimi. Per prima cosa sostituisce i moduli con altri a due a due coprimi, che hanno le stesse soluzioni [@oconnor2003qj].

1. Dimostra che $x \equiv a \pmod{12}$, $x \equiv b \pmod{18}$ ha una soluzione esattamente quando $a \equiv b \pmod 6$.
2. Dimostra che quando esiste, il sistema equivale a $x \equiv a \pmod 4$, $x \equiv b \pmod 9$. Risolvilo per $a = 5$ e $b = 11$.
3. Dati i moduli $m_1, \dots, m_k$, spiega come scegliere divisori $n_i$ di $m_i$ a due a due coprimi con lo stesso minimo comune multiplo. Suggerimento: assegna ogni potenza di un primo a un solo modulo che la contiene per intero.
:::

::: exercise exr:rcrt-garner {level=4 source=knuth1997}
Il metodo di Garner scrive la soluzione di $x \equiv a_i \pmod{m_i}$, $i = 1, \dots, k$, come
$$ x = v_1 + v_2 m_1 + v_3 m_1 m_2 + \dots + v_k m_1 \cdots m_{k-1}, \qquad 0 \leq v_i < m_i . $$
Leggi il metodo in [@knuth1997, Sezione 4.3.2].

1. Dimostra che $v_1 = a_1 \bmod m_1$ e che $v_2 = (a_2 - v_1) c \bmod m_2$, dove $c$ è l'inverso di $m_1$ modulo $m_2$.
2. Dai il passo per $v_i$ in generale e mostra che utilizza solo numeri minori dei moduli, se ogni $m_i$ è una parola.
3. Risolvi il problema di Sunzi con questo metodo.
4. Confronta il numero di operazioni sulle parole con quello dell'@alg:rcrt-integers.
:::

::: exercise exr:rcrt-multiply-go {level=2 compute=true}
Usa il pacchetto `crt` e la sua funzione `MulModular`.

1. Quanti numeri primi minori di $2^{31}$ sono necessari per moltiplicare due numeri di $1000$ cifre decimali? Trovali con `Primes`.
2. Moltiplica $50$ coppie casuali di numeri di $1000$ cifre attraverso questi primi e confronta ogni risultato con il prodotto di `math/big`.
3. Ripeti con un numero insufficiente di primi e verifica che il risultato sia il prodotto modulo $M$.
4. Misura il tempo dei due metodi e spiega il risultato con la @sec:rcrt-computing.
:::

## Parliamone

- I numeri $70$, $21$ e $15$ risolvono ogni sistema modulo $3$, $5$ e $7$ in una volta sola. Spiega a un amico perché un elenco di tre numeri è sufficiente e che cosa c'entra con i vertici di un cubo.
- L'interpolazione di Lagrange e il problema di Sunzi sono lo stesso teorema. Discuti quali parti della dimostrazione cambiano quando $\mathbb{Z}$ diventa $F[x]$ e quali restano uguali.
- Un anello che è un prodotto è un dominio solo quando un fattore è nullo. Rifletti su perché i campi, che non hanno divisori dello zero, siano i fattori in così tanti esempi, mentre i prodotti non lo siano mai.
- Un piccolo progetto: per ogni $n \leq 100$, conta gli idempotenti e le radici quadrate di $1$ in $\mathbb{Z}/n$. Trova i valori di $n$ per i quali i due conti differiscono e spiegali.
