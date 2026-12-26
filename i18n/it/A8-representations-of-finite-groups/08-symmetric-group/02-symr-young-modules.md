---
title: Sottogruppi di Young e moduli di permutazione
source: content/A8-representations-of-finite-groups/08-symmetric-group/02-symr-young-modules.md
source_hash: "6a2056db"
translator: agent
reviewed_by: ""
---

Il gruppo $S_n$ ha una rappresentazione di permutazione per ogni modo di dividere $\{1, \dots, n\}$ in blocchi di date dimensioni. Queste rappresentazioni sono facili da scrivere e i loro caratteri sono facili da calcolare. Questa sezione le costruisce.

## Sottogruppi di Young

Sia $\lambda = (\lambda_1, \dots, \lambda_k)$ una partizione di $n$. Dividiamo $\{1, \dots, n\}$ nei blocchi di numeri consecutivi
$$ R_1 = \{1, \dots, \lambda_1\}, \quad R_2 = \{\lambda_1 + 1, \dots, \lambda_1 + \lambda_2\}, \quad \dots, \quad R_k . $$

::: definition def:symr-young-subgroup (Sottogruppo di Young)
Il **sottogruppo di Young** $S_\lambda$ è il sottogruppo delle permutazioni $\sigma \in S_n$ con $\sigma(R_i) = R_i$ per $i = 1, \dots, k$.
:::

::: lean def:symr-young-subgroup
:::

Una permutazione in $S_\lambda$ è un elenco di permutazioni dei blocchi, una per ogni blocco. Quindi $S_\lambda \cong S_{\lambda_1} \times \dots \times S_{\lambda_k}$ e $|S_\lambda| = \lambda_1! \cdots \lambda_k!$. Per esempio, $S_{(n)} = S_n$, $S_{(1^n)} = 1$ e $S_{(2, 2)} = \{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$. Se $B_1, \dots, B_k$ sono blocchi qualsiasi che dividono $\{1, \dots, n\}$ con $|B_i| = \lambda_i$, scegliamo $s \in S_n$ con $s(R_i) = B_i$. Allora lo stabilizzatore di tutti i $B_i$ è $sS_\lambda s^{-1}$. Quindi l'ordine dei blocchi e la scelta dei loro elementi cambiano $S_\lambda$ solo per coniugio.

## Tabloidi

Un riempimento del diagramma di $\lambda$ colloca i numeri $1, \dots, n$ nelle sue caselle, un numero in ogni casella. Il gruppo $S_n$ agisce sui riempimenti: $\sigma t$ sostituisce ogni elemento $a$ di $t$ con $\sigma(a)$.

::: definition def:symr-tabloid (Tabloide)
Due riempimenti di $\lambda$ sono equivalenti per righe se ogni riga di uno contiene lo stesso insieme di numeri della stessa riga dell'altro. Un **tabloide** di forma $\lambda$ è una classe di riempimenti equivalenti per righe. Scriviamo $\{t\}$ per il tabloide di un riempimento $t$.
:::

::: lean def:symr-tabloid
:::

Quindi un tabloide è un elenco $(T_1, \dots, T_k)$ di insiemi disgiunti con $|T_i| = \lambda_i$ che coprono $\{1, \dots, n\}$: le righe di un riempimento, senza un ordine dentro ogni riga. Lo rappresentiamo come il riempimento, con le sole linee tra le righe. La regola $\sigma\{t\} = \{\sigma t\}$ è ben definita, poiché $\sigma$ manda righe uguali in righe uguali. Il numero di tabloidi di forma $\lambda$ è il coefficiente multinomiale
$$ \frac{n!}{\lambda_1!\, \lambda_2! \cdots \lambda_k!} , $$
dato che gli $n!$ riempimenti si suddividono in classi di $\lambda_1! \cdots \lambda_k!$ riempimenti ciascuna. La @fig:symr-tabloids mostra i $6$ tabloidi di forma $(2, 2)$.

::: figure fig:symr-tabloids {fig=a8-symr-tabloids width=0.95}
I sei tabloidi di forma $(2, 2)$. Ciascuno è una scelta dei due numeri della riga superiore, e gli altri due numeri formano la riga inferiore. Il tabloide $\{1, 2\}$ sopra $\{3, 4\}$ è fissato da $S_{(2, 2)}$ e la sua orbita per $S_4$ è formata da tutti e sei.
:::

## I moduli di permutazione

::: definition def:symr-permutation-module (Modulo di permutazione di Young)
Il **modulo di permutazione di Young** $M^\lambda$ è la rappresentazione di permutazione di $S_n$ sui tabloidi di forma $\lambda$, su $\mathbb{C}$ (@def:rgal-permutation). Il suo carattere è scritto $\xi^\lambda$.
:::

::: lean def:symr-permutation-module
:::

L'azione sui tabloidi è transitiva, poiché $S_n$ è transitivo sui riempimenti. Il tabloide $\{t_0\}$ con le righe $R_1, \dots, R_k$ ha stabilizzatore $S_\lambda$. Per la @prop:indr-induced-perm,
$$ M^\lambda \cong \operatorname{Ind}_{S_\lambda}^{S_n} 1, \qquad \xi^\lambda = \operatorname{Ind}_{S_\lambda}^{S_n} 1, \qquad \dim M^\lambda = \frac{n!}{\lambda_1! \cdots \lambda_k!} . $$
Per la @def:indr-permutation-character, $\xi^\lambda(\sigma)$ è il numero di tabloidi fissati da $\sigma$. Un tabloide $(T_1, \dots, T_k)$ è fissato esattamente quando $\sigma(T_i) = T_i$ per ogni $i$, cioè quando ogni $T_i$ è unione di cicli di $\sigma$. Quindi $\xi^\lambda(\sigma)$ è il numero di modi per collocare i cicli di $\sigma$ in $k$ righe, in modo che i cicli nella riga $i$ abbiano lunghezza totale $\lambda_i$.

Tre casi sono familiari. Un tabloide di forma $(n)$ ha una sola riga, quindi $M^{(n)}$ è la rappresentazione banale. Un tabloide di forma $(n - 1, 1)$ è determinato dall'elemento della sua seconda riga, quindi $M^{(n - 1, 1)}$ è la rappresentazione di permutazione $\mathbb{C}^n$ e $\xi^{(n - 1, 1)}$ è il numero di punti fissi. Un tabloide di forma $(1^n)$ è un riempimento, quindi $M^{(1^n)}$ è la rappresentazione regolare.

Prendiamo $\lambda = (2, 2)$ e le classi di $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ e $(1\ 2\ 3\ 4)$ di $S_4$. I cicli di $(1\ 2)$ sono $\{1, 2\}$, $\{3\}$ e $\{4\}$. Si dispongono in due righe di lunghezza $2$ in $2$ modi, con $\{1, 2\}$ sopra o sotto. L'elemento $(1\ 2)(3\ 4)$ dà pure $2$, e i tipi di ciclo $(3, 1)$ e $(4)$ danno $0$. Quindi
$$ \xi^{(2, 2)} = 6, 2, 2, 0, 0 . $$
Con la tabella della @sec:ctab-opening, $\langle \xi^{(2, 2)}, 1 \rangle = (6 + 12 + 6)/24 = 1$, $\langle \xi^{(2, 2)}, \chi_3 \rangle = (18 + 12 - 6)/24 = 1$, $\langle \xi^{(2, 2)}, \chi_2 \rangle = (12 + 12)/24 = 1$, e gli altri due prodotti sono $0$. Quindi $\xi^{(2, 2)} = 1 + \chi_3 + \chi_2$, e la somma dei gradi è $6$.

::: algorithm alg:symr-young-character (Carattere di un modulo di permutazione di Young)
Ingressi: partizioni $\mu$ e $\rho$ di $n$. Output: $\xi^\mu$ in una permutazione di tipo di ciclo $\rho$.

1. Assegna alla riga $r$ lo spazio $\mu_r$.
2. Colloca i cicli di lunghezze $\rho_1, \rho_2, \dots$ uno alla volta in una riga con spazio sufficiente, in tutti i modi possibili, e riduci lo spazio di quella riga.
3. Conta i modi in cui ogni ciclo trova una riga.
:::

```go file=examples/A8/symmetric/symmetric.go region=young-character
room := append([]int(nil), mu...)
var count func(i int) int64
count = func(i int) int64 {
    if i == len(rho) {
        return 1
    }
    var s int64
    for r := range room {
        if room[r] >= rho[i] {
            room[r] -= rho[i]
            s += count(i + 1)
            room[r] += rho[i]
        }
    }
    return s
}
return count(0)
```

Lo spazio totale è $n$, la somma delle lunghezze dei cicli, quindi ogni riga è piena alla fine. Il test del pacchetto confronta il conteggio con i tabloidi fissati da una permutazione, per tutti i $\mu$ e $\rho$ con $n \le 6$.

::: check chk:symr-young-modules
1. Calcola $\dim M^{(3, 2)}$ e $\xi^{(3, 2)}$ in $(1\ 2)$.
2. Dimostra che $\xi^{(n - 1, 1)} = 1 + \chi$ per un carattere irriducibile $\chi$ quando $n \ge 2$.
3. Perché $\xi^\lambda(\sigma) = 0$ quando $\sigma$ ha un ciclo più lungo di $\lambda_1$?
:::
