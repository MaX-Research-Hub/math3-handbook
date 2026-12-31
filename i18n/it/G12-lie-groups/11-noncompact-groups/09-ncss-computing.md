---
title: Calcolo dei fattori
source: content/G12-lie-groups/11-noncompact-groups/09-ncss-computing.md
source_hash: "3a74faf9"
translator: agent
reviewed_by: ""
---

Per $SL(n, \mathbb{R})$ troviamo tutti i fattori con rotazioni tra due coordinate. Una tale rotazione mantiene le lunghezze delle colonne, quindi non aumenta gli errori di arrotondamento.

::: algorithm alg:ncss-factor (Tre fattorizzazioni)
**Input:** $g \in SL(n, \mathbb{R})$. **Output:** $g = kan$, $g = k_1Dk_2$ con $D$ in $\overline{A^+}$, e $g = kp$ con $p$ positivo.

1. Sia $r = g$ e $q = 1$. Per $j = 1, \dots, n - 1$ e $i = j + 1, \dots, n$ moltiplica $r$ e $q$ a sinistra per la rotazione delle coordinate $j$ e $i$ che rende $r_{ij} = 0$ e $r_{jj} \ge 0$. Alla fine $k = q^T$, $a$ è la diagonale di $r$, e $n = a^{-1}r$.
2. Sia $h = g$ e $v = 1$. Finché due colonne di $h$ non sono ortogonali, moltiplica $h$ e $v$ a destra per la rotazione di queste due coordinate che le rende ortogonali.
3. Ordina le colonne di $h$, e quelle di $v$ nello stesso modo, in modo che le lunghezze delle colonne di $h$ diminuiscano. Queste lunghezze sono la diagonale di $D$. Sia $k_1$ la matrice $h$ con colonne di lunghezza $1$, e sia $k_2 = v^T$. Se $\det k_2 = -1$, cambia il segno della prima colonna di $k_1$ e della prima riga di $k_2$.
4. Sia $k = k_1k_2$ e $p = k_2^TDk_2$.
:::

Il passo 1 è corretto perché $qg = r$ a ogni istante, e gli zeri che compaiono restano tali. L'ultimo elemento $r_{nn}$ è positiva poiché $\det g = 1$. Nel passo 2 si ha $h = gv$ a ogni istante. Una rotazione diminuisce la somma dei quadrati dei prodotti scalari tra colonne diverse, del quadrato del prodotto che elimina. Con una piccola tolleranza pochi passaggi bastano nei test.

```go file=examples/G12/decompositions/factor.go region=iwasawa
func Iwasawa(g Matrix) (k Matrix, a []float64, n Matrix) {
    n, q := Mul(g, Identity(len(g))), Identity(len(g)) // always qg = n
    for j := range n {
        for i := j + 1; i < len(n); i++ {
            if s := math.Hypot(n[j][j], n[i][j]); s > 0 {
                cos, sin := n[j][j]/s, n[i][j]/s
                rotate(n[j], n[i], cos, sin)
                rotate(q[j], q[i], cos, sin)
                n[i][j] = 0
            }
        }
        a = append(a, n[j][j])
        for l := range n[j] {
            n[j][l] /= a[j]
        }
    }
    return Transpose(q), a, n
}
```

La funzione `KAK` nello stesso file esegue i passi 2 e 3. I test ripetono i numeri dell'@ex:ncss-three. Fattorizzano inoltre $1000$ matrici casuali di $SL(4, \mathbb{R})$ e moltiplicano di nuovo i fattori. Tutti gli elementi coincidono entro $10^{-10}$.

La permutazione del @thm:ncss-bruhat è un altro tipo di risultato. Salta se un elemento passa da $0$ a $10^{-16}$, quindi l'arrotondamento non è ammesso.

::: algorithm alg:ncss-bruhat (La permutazione di una matrice)
**Input:** una matrice $g$ di determinante $1$ con elementi razionali. **Output:** la permutazione $w$ con $g \in BwB$.

1. Calcola i ranghi $r_{ij}$ degli angoli in basso a sinistra di $g$ con eliminazione esatta.
2. Per ogni colonna $j$ sia $w(j)$ la riga $i$ per cui vale l'@eq:ncss-corners.
:::

Questa è la funzione `Permutation` nel file `bruhat.go`. Un test verifica che $w$ non cambi se moltiplichiamo $g$ a sinistra e a destra per matrici triangolari superiori.

*Radici ristrette.* Per $H \in \mathfrak{a}$ la matrice di $\operatorname{ad} H$ in una base ortonormale è simmetrica. I suoi autovalori sono i numeri $\alpha(H)$ con le multiplicabilità $m_\alpha$, insieme a $0$. Se tutti gli $\alpha(H)$ sono distinti, un solo $H$ basta. Per $\mathfrak{su}(3, 2)$ e $t = (1, 4)$ il programma trova gli autovalori positivi $1, 4, 3, 5$ con molteplicità $2$ e $2, 8$ con molteplicità $1$. Questi sono $t_1$, $t_2$, $t_2 - t_1$, $t_1 + t_2$, $2t_1$ e $2t_2$.

::: check chk:ncss-computing
1. Quali autovalori ha $\operatorname{ad} H$ in $\mathfrak{su}(3, 2)$ per $t = (1, 2)$? Perché questo $H$ non mostra le radici?
2. Le matrici $\begin{pmatrix} 1 & 0 \\ \varepsilon & 1 \end{pmatrix}$ convergono a $1$ per $\varepsilon \to 0$. Che cosa succede a $w$ e ai fattori $k, a, n$?
:::
