---
title: Risposte al test iniziale
source: content/A5-galois-theory/99-back/01-a5-answers.md
source_hash: "fdb20414"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:a5-are-you-ready all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione di A3, A4 o A2 che insegna quell'abilità. Se hai sbagliato una domanda, leggi quella sezione e poi riprova.

1. I cicli $(1\,2)$ e $(3\,4\,5)$ sono disgiunti, quindi l'ordine di $\sigma$ è il minimo comune multiplo delle loro lunghezze, $\operatorname{lcm}(2, 3) = 6$. Una trasposizione è dispari e un 3-ciclo è pari, quindi $\sigma$ è dispari e il suo segno è $-1$. (A3, Sezioni 6.1 e 6.3.)
2. Il segno è un omomorfismo da $S_n$ al gruppo $\{1, -1\}$ con la moltiplicazione, e il suo kernel è $A_n$. Un kernel è un sottogruppo normale. Il teorema dell'omomorfismo dà $S_n/A_n \cong \{1, -1\}$, un gruppo ciclico di ordine 2, quindi $A_n$ ha indice 2. (A3, Sezioni 3.5, 6.3 e 6.5.)
3. $\mathbb{Z}/12$ ha un sottogruppo per ogni ordine $d$ che divide 12: $\{0\}$, $\langle 6 \rangle$ di ordine 2, $\langle 4 \rangle$ di ordine 3, $\langle 3 \rangle$ di ordine 4, $\langle 2 \rangle$ di ordine 6, e il gruppo intero. Uno contiene l'altro esattamente quando l'ordine del secondo divide l'ordine del primo. Quindi il reticolo ha la forma dei divisori di 12: $\{0\}$ in basso, $\langle 6 \rangle$ e $\langle 4 \rangle$ subito sopra, poi $\langle 3 \rangle$ sopra $\langle 6 \rangle$ e $\langle 2 \rangle$ sopra entrambi, e il gruppo intero in cima. (A3, Sezioni 2.2 e 2.7.)
4. Ogni numero può essere mandato a 4, quindi l'orbita di 4 è $\{1, 2, 3, 4\}$. Lo stabilizzatore è l'insieme delle permutazioni che fissano 4, una copia di $S_3$ con 6 elementi. Il teorema orbita-stabilizzatore dice $|S_4| = 4 \cdot 6 = 24$, il che è vero. (A3, Sezioni 4.2 e 4.3.)
5. $|S_4| = 24 = 2^3 \cdot 3$, quindi un 2-sottogruppo di Sylow ha ordine 8. Per il terzo teorema di Sylow il loro numero divide 3 ed è dispari, quindi è 1 oppure 3. Se fosse 1, quel sottogruppo conterrebbe ogni elemento il cui ordine è una potenza di 2. Sono le 6 trasposizioni, i 3 prodotti di due trasposizioni disgiunte e i 6 4-cicli. Con l'identità si arriva a 16 elementi, più di 8. Quindi ce ne sono 3. Sono le tre copie di $D_4$, una per ogni modo di collocare 1, 2, 3 e 4 ai vertici di un quadrato. (A3, Sezione 5.3.)
6. La catena $S_4 \supset A_4 \supset V_4 \supset \{e\}$ ha ogni gruppo normale in quello precedente, e i quozienti hanno ordini 2, 3 e 4. I gruppi di ordine 2 e 3 sono ciclici, e $V_4$ è abeliano, quindi tutti e tre i quozienti sono abeliani e $S_4$ è risolubile. A3 dimostra che $S_n$ è risolubile esattamente quando $n \le 4$, quindi $S_5$ non è risolubile. (A3, Sezioni 6.5 e 10.1.)
7. L'applicazione $\mathbb{Z}[x] \to \mathbb{Z}[i]$ che manda $f$ in $f(i)$ è un omomorfismo di anelli, ed è suriettiva, poiché $a + bx$ va in $a + bi$. Il polinomio $x^2 + 1$ è monico, quindi ogni $f$ si può dividere per $x^2 + 1$ con resto: $f = (x^2 + 1)q + a + bx$ con $a$ e $b$ interi. Allora $f(i) = a + bi$, che è $0$ solo quando $a = b = 0$. Quindi il kernel è $(x^2 + 1)$, e il teorema dell'omomorfismo dà $\mathbb{Z}[x]/(x^2 + 1) \cong \mathbb{Z}[i]$. (A4, Sezioni 2.2 e 5.2.)
8. Il polinomio $x^2 + x + 1$ ha grado 2 e nessuna radice in $\mathbb{F}_2$, poiché i suoi valori in $0$ e $1$ sono entrambi $1$. Quindi è irriducibile, e il quoziente è un campo. I suoi elementi sono $0$, $1$, $\alpha$ e $\alpha + 1$. Da $\alpha^2 = \alpha + 1$ si ottiene $\alpha \cdot \alpha = \alpha + 1$, $\alpha(\alpha + 1) = \alpha^2 + \alpha = 1$ e $(\alpha + 1)^2 = \alpha^2 + 1 = \alpha$. (A4, Sezioni 2.6 e 6.1.)
9. $x^2 - 2$ non ha radice razionale, poiché $\sqrt2$ è irrazionale, quindi è irriducibile su $\mathbb{Q}$ e $(x^2 - 2)$ è massimale. $x^2 - 1 = (x - 1)(x + 1)$, quindi le classi di $x - 1$ e $x + 1$ sono divisori dello zero non nulli in $\mathbb{Q}[x]/(x^2 - 1)$. Quell'anello non è un campo, e $(x^2 - 1)$ non è massimale. (A4, Sezioni 2.4 e 2.6.)
10. Per il criterio di Eisenstein con $p = 5$ il polinomio è irriducibile: il primo 5 divide i coefficienti $-10$ e $5$ dopo quello direttore, non divide il coefficiente direttore 1, e $25$ non divide il termine noto $5$. (A4, Sezione 6.3.)
11. $x^6 - 1 = x^2(x^4 - 1) + (x^2 - 1)$, e $x^4 - 1 = (x^2 + 1)(x^2 - 1)$ con resto $0$. Quindi il massimo comune divisore è $x^2 - 1$. (A4, Sezioni 4.3 e 5.2.)
12. Per la formula del binomio di Newton, $(a + b)^p = \sum_{k=0}^{p} \binom{p}{k} a^k b^{p-k}$. Per $0 < k < p$ il primo $p$ divide $\binom{p}{k} = \frac{p!}{k!(p-k)!}$, poiché divide il numeratore e non il denominatore, quindi quei termini sono $0$ in $R$. Rimane solo $a^p + b^p$. In $\mathbb{F}_p$, l'applicazione $a \mapsto a^p$ è additiva, quindi per induzione $(1 + \dots + 1)^p = 1 + \dots + 1$, e ogni elemento di $\mathbb{F}_p$ è una somma di uni. Quindi $a^p = a$. (A4, Sezione 3.4.)
13. Un polinomio di grado 2 è irriducibile esattamente quando non ha radici. Controllando i valori in $0$, $1$ e $2$ se ne trovano tre: $x^2 + 1$, $x^2 + x + 2$ e $x^2 + 2x + 2$. Questo è coerente con il conteggio $(3^2 - 3)/2 = 3$. (A4, Sezioni 6.1 e 6.4.)
14. Per la legge della torre, $12 = [L : K][K : F] = 3[L : K]$, quindi $[L : K] = 4$. I numeri $a + b\sqrt2$ sono tutti gli elementi di $\mathbb{Q}(\sqrt2)$, quindi $1$ e $\sqrt2$ lo generano. Se $a + b\sqrt2 = 0$ con $b \ne 0$, allora $\sqrt2 = -a/b$ è razionale, il che è falso. Quindi $b = 0$, allora $a = 0$, e $1$ e $\sqrt2$ sono linearmente indipendenti. (A2, Sezioni 1.1 e 1.7.)
15. La matrice compagna di $x^3 + a_2x^2 + a_1x + a_0$ ha uni sotto la diagonale e l'ultima colonna $-a_0, -a_1, -a_2$. Per $x^3 - 2$ è
$$C = \begin{bmatrix} 0 & 0 & 2 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix}.$$
Allora
$$xI - C = \begin{bmatrix} x & 0 & -2 \\ -1 & x & 0 \\ 0 & -1 & x \end{bmatrix},$$
e sviluppando il determinante lungo la prima riga si ottiene $x \cdot x^2 + (-2) \cdot \big((-1)(-1) - x \cdot 0\big) = x^3 - 2$. Il polinomio caratteristico di una matrice compagna è sempre il polinomio stesso. (A2, Sezione 7.2.)
