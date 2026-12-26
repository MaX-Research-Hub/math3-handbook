---
title: Tabelle dai caratteri di permutazione
source: content/A8-representations-of-finite-groups/08-symmetric-group/05-symr-tables.md
source_hash: "4d2c06c0"
translator: agent
reviewed_by: ""
---

Il teorema della @sec:symr-characters elenca i caratteri irriducibili ma non li calcola ancora. Questa sezione mostra che $\xi^\lambda$ è $\chi^\lambda$ più caratteri di partizioni superiori nell'ordine di dominanza. A quel punto il processo di Gram-Schmidt trova la tabella.

::: proposition prop:symr-triangular (I caratteri di permutazione sono triangolari) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
Sia $\lambda$ una partizione di $n$. Allora
$$ \xi^\lambda = \chi^\lambda + \sum_{\mu \triangleright \lambda} m_{\lambda\mu}\chi^\mu $$
con interi $m_{\lambda\mu} \ge 0$.
:::

::: proof
Sia $\chi^\mu$ una componente di $\xi^\lambda$. È anche una componente di $\varepsilon\xi^{\mu'}$, quindi $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle \ge 1$, e $\mu \trianglerighteq \lambda$ per il @thm:symr-unique-common. La componente $\chi^\lambda$ compare una volta, per lo stesso teorema.
:::

Per $S_4$ le molteplicità danno $\xi^{(3, 1)} = \chi^{(4)} + \chi^{(3, 1)}$, $\xi^{(2, 2)} = \chi^{(4)} + \chi^{(3, 1)} + \chi^{(2, 2)}$ e $\xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)}$. Il Capitolo 9 conta i $m_{\lambda\mu}$ con riempimenti del diagramma.

## I prodotti scalari dei caratteri di permutazione

I prodotti scalari $\langle \xi^\lambda, \xi^\mu \rangle$ seguono dal @lem:symr-double-cosets.

::: proposition prop:symr-gram (I prodotti scalari dei caratteri di permutazione) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
Siano $\lambda$ e $\mu$ partizioni di $n$. Allora $\langle \xi^\lambda, \xi^\mu \rangle$ è il numero di matrici di interi non negativi con somme di riga $\lambda_1, \lambda_2, \dots$ e somme di colonna $\mu_1, \mu_2, \dots$.
:::

::: proof
Per il @cor:mck-intertwining con $H = S_\lambda$, $K = S_\mu$ e $\psi = \varphi = 1$, il prodotto scalare è $\sum_s \langle 1, 1 \rangle_{K_s}$ su $K \backslash S_n / H$. Ogni termine vale $1$, quindi è il numero di classi laterali doppie. Per il @lem:symr-double-cosets, questo è il numero di matrici.
:::

Ad esempio, $\langle \xi^{(3, 2)}, \xi^{(3, 2)} \rangle = 3$, dalle matrici con righe $(3, 0), (0, 2)$, righe $(2, 1), (1, 1)$ e righe $(1, 2), (2, 0)$. La @fig:symr-gram mostra tutti i prodotti scalari per $n = 5$. L'ultima riga è $\langle \xi^{(1^5)}, \xi^\mu \rangle = \xi^\mu(1)$, poiché $\xi^{(1^5)}$ è il carattere regolare.

::: figure fig:symr-gram {fig=a8-symr-gram width=0.95}
La matrice dei prodotti scalari $\langle \xi^\lambda, \xi^\mu \rangle$ per le sette partizioni di $5$, nell'ordine $(5), (4, 1), \dots, (1^5)$. Ogni elemento conta le matrici di interi non negativi con somme di riga $\lambda$ e somme di colonna $\mu$. La matrice è simmetrica e i suoi elementi crescono da $1$ in alto a sinistra fino a $120$ in basso a destra.
:::

## Il processo di Gram-Schmidt

Elenchiamo le partizioni di $n$ in ordine lessicografico decrescente. Per la @sec:symr-dominance, se $\mu \triangleright \lambda$ allora $\mu$ precede $\lambda$. Per la @prop:symr-triangular, $\xi^\lambda - \chi^\lambda$ è una combinazione dei $\chi^\mu$ che precedono $\lambda$, e $\chi^\lambda$ è ortogonale a tutti loro. Quindi
$$ \chi^\lambda = \xi^\lambda - \sum_{\mu \text{ prima di } \lambda}\langle \xi^\lambda, \chi^\mu \rangle\chi^\mu . $$ {#eq:symr-gram-schmidt}
Questo è il processo di Gram-Schmidt applicato ai $\xi^\lambda$ in questo ordine, tranne che nessun passo divide per una norma. Ogni nuovo vettore ha norma $1$, per il @thm:symr-irreducibles.

::: algorithm alg:symr-gram-schmidt (Caratteri di $S_n$ mediante il processo di Gram-Schmidt)
Ingressi: un intero $n \ge 1$. Output: i caratteri $\chi^\lambda$ sulle classi di $S_n$.

1. Elenca le classi e le partizioni di $n$ con l'@alg:symr-classes.
2. Per ogni partizione $\lambda$ in ordine lessicografico decrescente, calcola $\xi^\lambda$ sulle classi con l'@alg:symr-young-character.
3. Sottrai da esso $\langle \xi^\lambda, \chi^\mu \rangle\chi^\mu$ per ogni $\chi^\mu$ trovato finora, con il prodotto scalare della @sec:symr-opening. Il risultato è $\chi^\lambda$.
:::

```go file=examples/A8/symmetric/symmetric.go region=gram-schmidt
var chi [][]*big.Rat
for _, lam := range parts {
    v := YoungChar(cl, lam)
    for _, w := range chi {
        a := Inner(cl, v, w)
        for c := range v {
            v[c].Sub(v[c], new(big.Rat).Mul(a, w[c]))
        }
    }
    chi = append(chi, v)
}
```

Il pacchetto lavora con frazioni esatte. I suoi test verificano per $n \le 7$ che il risultato è ortonormale, ha valori interi, soddisfa $\chi^{\lambda'} = \varepsilon\chi^\lambda$ e ha gradi con somma dei quadrati $n!$.

## La tabella di $S_5$

Prendiamo le classi di $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3)(4\ 5)$, $(1\ 2\ 3\ 4)$ e $(1\ 2\ 3\ 4\ 5)$, di dimensioni $1, 10, 15, 20, 20, 30, 24$. Contando i modi di disporre i cicli nelle righe si ottiene
$$ \xi^{(4, 1)} = 5, 3, 1, 2, 0, 1, 0, \qquad \xi^{(3, 2)} = 10, 4, 2, 1, 1, 0, 0, \qquad \xi^{(3, 1, 1)} = 20, 6, 0, 2, 0, 0, 0 . $$
Prima $\chi^{(5)} = \xi^{(5)} = 1$. Poi $\langle \xi^{(4, 1)}, 1 \rangle = 1$, quindi $\chi^{(4, 1)} = 4, 2, 0, 1, -1, 0, -1$. Infine $\xi^{(3, 2)}$ ha prodotti scalari $1$ e $1$ con $\chi^{(5)}$ e $\chi^{(4, 1)}$, quindi
$$ \chi^{(3, 2)} = \xi^{(3, 2)} - \xi^{(4, 1)} = 5, 1, 1, -1, 1, -1, 0 . $$
Il carattere $\xi^{(3, 1, 1)}$ ha prodotti scalari $1$, $2$ e $1$ con i tre caratteri finora, quindi
$$ \chi^{(3, 1, 1)} = 6, 0, -2, 0, 0, 0, 1 . $$
Le altre tre righe sono $\varepsilon\chi^{(3, 2)}$, $\varepsilon\chi^{(4, 1)}$ ed $\varepsilon$, per la @prop:symr-conjugate. La @fig:symr-s5-table mostra l'intera tabella. I gradi sono $1, 4, 5, 6, 5, 4, 1$, e $1 + 16 + 25 + 36 + 25 + 16 + 1 = 120$.

::: figure fig:symr-s5-table {fig=a8-symr-s5-table width=0.95}
La tabella dei caratteri di $S_5$, con una riga per ogni partizione e una colonna per ogni classe, la classe di $1$ per prima. Gli elementi positivi sono colorati con un colore e quelli negativi con un altro, con tonalità più scure per valori maggiori. Le righe di $\lambda$ e $\lambda'$ differiscono per i segni nelle tre colonne dispari, e lì la riga di $(3, 1, 1)$ è $0$.
:::

La riga $\chi^{(3, 1, 1)}$ si restringe ad $A_5$ come somma dei due caratteri di grado $3$ (@cor:mck-index-two), e $\chi^{(3, 1, 1)}$ è il quadrato esterno di $\chi^{(4, 1)}$, per la formula della @prop:chor-sym-alt.

::: corollary cor:symr-rational (I caratteri di $S_n$ sono interi) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
Ogni carattere di $S_n$ assume valori interi.
:::

::: proof
Per la @prop:symr-triangular, la matrice delle molteplicità $\langle \xi^\lambda, \chi^\mu \rangle$, con le partizioni in ordine lessicografico decrescente, è triangolare inferiore con elementi interi e $1$ sulla diagonale. La sua inversa è di nuovo di questa forma. Quindi ogni $\chi^\lambda$ è una combinazione dei $\xi^\mu$ con coefficienti interi. I $\xi^\mu$ contano i tabloidi fissati, quindi assumono valori interi, e così pure i $\chi^\lambda$. Ogni carattere è una somma di caratteri irriducibili.
:::

::: check chk:symr-tables
1. Trova tutte le matrici di interi non negativi con somme di riga $(2, 2)$ e somme di colonna $(2, 1, 1)$, e confronta con $\langle \xi^{(2, 2)}, \xi^{(2, 1, 1)} \rangle$.
2. Calcola $\langle \xi^{(3, 1, 1)}, \chi^{(4, 1)} \rangle$ dai valori sopra.
3. Trova $\chi^{(2, 2, 1)}$ in $(1\ 2)$ senza il processo di Gram-Schmidt.
:::
