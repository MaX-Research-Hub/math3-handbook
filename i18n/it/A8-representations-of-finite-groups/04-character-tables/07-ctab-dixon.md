---
title: Calcolo della tabella
source: content/A8-representations-of-finite-groups/04-character-tables/07-ctab-dixon.md
source_hash: "83ada854"
translator: agent
reviewed_by: ""
---

## Il metodo di Burnside

Le costanti di classe restituiscono la tabella, per algebra lineare. Per ogni classe $C_i$, sia $M_i$ la matrice $r \times r$ con elementi $(M_i)_{jk} = a_{ijk}$. Per $\chi \in \operatorname{Irr}(G)$, sia $w^\chi$ il vettore con elementi $w^\chi_k = \omega_\chi(z_k) = |C_k|\chi(g_k)/\chi(1)$, quindi $w^\chi_1 = 1$.

1. Le matrici $M_i$ commutano tra loro. La trasposta di $M_i$ è la matrice dell'applicazione $u \mapsto z_iu$ sul centro di $\mathbb{C}[G]$ nella base $z_1, \dots, z_r$. Queste applicazioni commutano, poiché commutano gli $z_i$.
2. Ciascun $w^\chi$ è un autovettore di ogni $M_i$, con autovalore $w^\chi_i$. Applichiamo $\omega_\chi$ a $z_iz_j = \sum_k a_{ijk}z_k$. Questo dà $w^\chi_iw^\chi_j = \sum_k a_{ijk}w^\chi_k = (M_iw^\chi)_j$.
3. I vettori $w^\chi$ sono linearmente indipendenti. La matrice con righe $w^\chi$ è $D_1^{-1}XD$, dove $X$ è la tabella, $D$ contiene le dimensioni delle classi e $D_1$ i gradi, e $X$ è invertibile (Sezione 4.2).

Quindi le $M_i$ hanno una base comune di autovettori. Un autospazio comune è l'insieme dei $v$ tali che $M_iv = \lambda_iv$ per ogni $i$, per un elenco fissato $\lambda$. Scriviamo $v$ nella base $w^\chi$. Allora possono comparire solo i $w^\chi$ con autovalori $w^\chi_i = \lambda_i$ per ogni $i$, cioè $w^\chi = \lambda$. Quindi ogni autospazio comune è una retta. Burnside calcolò le tabelle in questo modo: spezzò $\mathbb{C}^r$ negli autospazi di $M_2$, spezzò ciascuno di essi con $M_3$, e così via. Alla fine ci sono $r$ rette, una per ogni $\chi$.

Nella retta di $\chi$ scegliamo $w$ in modo che $w_1 = 1$. Allora $\chi(g_k) = \chi(1)w_k/|C_k|$, e il grado si ricava dalla norma. Sia $k^*$ la classe di $g_k^{-1}$. Allora $w_{k^*} = |C_k|\overline{\chi(g_k)}/\chi(1)$, e $\langle \chi, \chi \rangle = 1$ diventa
$$ \chi(1)^2 = |G| \Big/ \sum_{k=1}^{r}\frac{w_kw_{k^*}}{|C_k|} . $$
La @fig:ctab-dixon esegue questo per $S_4$. Lì, la matrice delle trasposizioni ha cinque autovalori distinti, quindi spezza da sola $\mathbb{C}^5$ in rette.

::: figure fig:ctab-dixon {fig=a8-ctab-dixon width=0.95}
A sinistra: la matrice $M$ della classe delle trasposizioni di $S_4$, nella base delle classi di $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3\ 4)$. A destra: i suoi autovalori $6, -6, 0, 2, -2$, gli autovettori con $w_1 = 1$, e le righe $\chi(1)w_k/|C_k|$ della tabella.
:::

Per $S_3$, con le classi $1$, $t$ e $c$ come nella Sezione 4.6, le costanti di classe danno
$$ M_t = \begin{pmatrix} 0 & 1 & 0 \\ 3 & 0 & 3 \\ 0 & 2 & 0 \end{pmatrix} . $$
Un autovettore $(1, w_t, w_c)$ con autovalore $\lambda$ ha $w_t = \lambda$, $3 + 3w_c = \lambda^2$ e $2\lambda = \lambda w_c$. Per $\lambda \ne 0$ questo dà $w_c = 2$ e $\lambda = \pm 3$. Per $\lambda = 0$ si ottiene $w = (1, 0, -1)$. I vettori $(1, 3, 2)$ e $(1, -3, 2)$ danno $s = \sum_k w_kw_{k^*}/|C_k| = 6$, quindi $\chi(1) = 1$, e le righe $1, 1, 1$ e $1, -1, 1$. Il vettore $(1, 0, -1)$ dà $s = 1 + 0 + \frac{1}{2} = \frac{3}{2}$, quindi $\chi(1)^2 = 4$, e la riga $2, 0, -1$.

## Il metodo di Dixon

Gli autovalori sono numeri algebrici, e lavorare esattamente con essi è lento. Dixon nel 1967 eseguì gli stessi passaggi modulo un primo $p$, e ne nacque l'**algoritmo di Burnside-Dixon**. Sia $e$ l'esponente di $G$. Ciascun $\chi(g)$ è una somma di radici $e$-esime dell'unità, quindi appartiene a $\mathbb{Z}[\zeta_e]$ con $\zeta_e = e^{2\pi i/e}$. Scegliamo un primo $p \equiv 1 \pmod{e}$ con $p^2 > 4|G|$. Ogni fattore primo di $|G|$ divide $e$, quindi $p$ non divide $|G|$.

Il gruppo $\mathbb{F}_p^\times$ è ciclico di ordine $p - 1$, quindi ha un elemento $z$ di ordine $e$. Allora $z$ è una radice del polinomio ciclotomico $\Phi_e$ in $\mathbb{F}_p$. Il polinomio $\Phi_e$ è irriducibile (A5, Capitolo 7), quindi $\mathbb{Z}[\zeta_e] \cong \mathbb{Z}[x]/(\Phi_e)$, ed esiste un omomorfismo di anelli $\theta: \mathbb{Z}[\zeta_e] \to \mathbb{F}_p$ con $\theta(\zeta_e) = z$. Si estende alle frazioni $a/b$ con $p \nmid b$. Applichiamo $\theta$ a quanto precede.

- Ciascun $\chi(1)$ è minore di $p/2$, poiché $\chi(1)^2 \le |G| < p^2/4$. Ciascun $|C_k|$ divide $|G|$. Quindi $p$ non divide né l'uno né l'altro, e i $\theta(w^\chi)$ sono definiti. Sono autovettori comuni delle matrici $M_i$ modulo $p$.
- Essi sono indipendenti su $\mathbb{F}_p$. La relazione tra le righe $XDX^* = |G|I$ dà $\det X \cdot \overline{\det X} \cdot \prod_k|C_k| = |G|^r$, e il secondo membro non è $0$ modulo $p$. Quindi $\theta(\det X) \ne 0$.
- Come su $\mathbb{C}$, ogni autospazio comune modulo $p$ è una retta.

Dalla retta si ottiene $d = \chi(1)$ come radice di $d^2 = |G|/s$ in $\mathbb{F}_p$ con $d < p/2$, e poi $x_k = \theta(\chi(g_k)) = dw_k/|C_k|$. L'ultimo passaggio riporta $x_k$ a $\mathbb{Z}[\zeta_e]$. Sia $g = g_k$, e sia $m_t$ il numero di autovalori $\zeta_e^t$ di $\rho(g)$, tale che $\chi(g) = \sum_t m_t\zeta_e^t$. Sommando una serie geometrica si ottiene
$$ m_t = \frac{1}{e}\sum_{l=0}^{e-1}\chi(g^l)\zeta_e^{-tl} . $$
Applichiamo $\theta$. Poiché $0 \le m_t \le \chi(1) < p$, il residuo di $m_t$ determina $m_t$. I valori $\chi(g^l)$ richiedono l'applicazione delle potenze: la classe di $g_k^l$ per ogni $k$ e $l$.

::: algorithm alg:ctab-dixon (L'algoritmo di Burnside e Dixon)
Ingressi: un gruppo finito $G$ tramite la sua tabella di moltiplicazione. Output: la tabella dei caratteri di $G$, con valori in $\mathbb{Z}[\zeta_e]$.

1. Calcola le classi partendo dalla classe di $1$, le costanti di classe $a_{ijk}$, l'esponente $e$, le applicazioni delle potenze, e il più piccolo primo $p \equiv 1 \pmod e$ con $p^2 > 4|G|$.
2. Parti dall'elenco formato dal solo spazio $\mathbb{F}_p^r$. Per $i = 2, \dots, r$, sostituisci ogni spazio di dimensione superiore a $1$ con i suoi autospazi per $M_i$ modulo $p$. Interrompi se non restano $r$ rette.
3. Per ogni retta, scegli $w$ con $w_1 = 1$. Calcola $s = \sum_k w_kw_{k^*}/|C_k|$ e la radice $d < p/2$ di $d^2 = |G|/s$ modulo $p$.
4. Poni $x_k = dw_k/|C_k|$. Per ogni classe $k$ e ogni $t < e$, calcola $m_t = \frac{1}{e}\sum_l x_{k,l}z^{-tl}$ modulo $p$, dove $x_{k,l}$ è il valore $x$ nella classe di $g_k^l$. Restituisci $\chi(g_k) = \sum_t m_t\zeta_e^t$.
:::

Il pacchetto `examples/A8/chartab` segue questi passaggi. Conta le coppie per $a_{ijk}$ sulla tabella di moltiplicazione. Il passo 2 è il seguente ciclo, dove `eigenspace` restituisce una base dell'autospazio di $M_i$ relativo a $\lambda$ all'interno del sottospazio generato da `B`.

```go file=examples/A8/chartab/chartab.go region=dixon
start := make([][]int64, r)
for k := range start {
    start[k] = make([]int64, r)
    start[k][k] = 1
}
spaces := [][][]int64{start}
for i := 1; i < r; i++ {
    var next [][][]int64
    for _, B := range spaces {
        if len(B) == 1 {
            next = append(next, B)
            continue
        }
        for lambda := int64(0); lambda < p; lambda++ {
            if E := eigenspace(a[i], B, lambda, p); len(E) > 0 {
                next = append(next, E)
            }
        }
    }
    spaces = next
}
```

I passi 3 e 4 per un vettore `w` sono i seguenti. Qui `z` ha ordine $e$ modulo $p$, `pow[k][l]` è la classe di $g_k^l$, e il valore è memorizzato come polinomio in $\zeta_e$, come nel Capitolo 3.

```go file=examples/A8/chartab/chartab.go region=values
s := int64(0)
for k := range w {
    s = mod(s+w[k]*w[inv[k]]%p*inverse(int64(cl.Size[k]), p), p)
}
d2 := order % p * inverse(s, p) % p
d := int64(1)
for d < p && d*d%p != d2 {
    d++
}
x := make([]int64, r) // chi(Rep[k]) modulo p
for k := range x {
    x[k] = d * w[k] % p * inverse(int64(cl.Size[k]), p) % p
}
for k := range x {
    v := characters.Int(e, 0)
    for t := 0; t < e; t++ {
        m := int64(0)
        for l := 0; l < e; l++ {
            m = mod(m+x[pow[k][l]]*power(z, int64((e-t)*l%e), p), p)
        }
        m = m * inverse(int64(e), p) % p
        v.C[t].SetInt64(m)
    }
    T[n] = append(T[n], v)
}
```

Una tabella dovrebbe essere verificata prima di essere usata. Il secondo algoritmo verifica una tabella rispetto ai risultati dei Capitoli 3 e 4.

::: algorithm alg:ctab-check (Verifica di una tabella)
Ingressi: le classi di $G$ e una tabella $T$ con valori in $\mathbb{Q}(\zeta_m)$. Output: successo, oppure il primo controllo fallito.

1. Verifica che le righe siano ortonormali, con l'@alg:chor-inner.
2. Verifica che $\sum_\chi \chi(g_c)\overline{\chi(g_d)} = \delta_{cd}|G|/|C_c|$ per tutte le classi $c$ e $d$.
3. Verifica che ogni grado sia un intero positivo che divide $|G|$, e che i quadrati dei gradi sommino a $|G|$.
:::

```go file=examples/A8/chartab/chartab.go region=check
for i := range T {
    for j := range T {
        want := characters.Int(m, 0)
        if i == j {
            want = characters.Int(m, 1)
        }
        if !characters.Equal(characters.Inner(cl, T[i], T[j]), want) {
            return fmt.Errorf("the rows %d and %d are not orthonormal", i, j)
        }
    }
}
for c := range r {
    for d := range r {
        s, want := characters.Int(m, 0), characters.Int(m, 0)
        for _, chi := range T {
            s = s.Add(chi[c].Mul(chi[d].Conj()))
        }
        if c == d {
            want = characters.Int(m, int64(n/cl.Size[c]))
        }
        if !characters.Equal(s, want) {
            return fmt.Errorf("the columns %d and %d fail column orthogonality", c, d)
        }
    }
}
sum := int64(0)
for _, chi := range T {
    q, ok := chi[cl.Of[0]].Rational()
    if !ok || !q.IsInt() || q.Sign() <= 0 || int64(n)%q.Num().Int64() != 0 {
        return fmt.Errorf("the degree %v does not divide %d", chi[cl.Of[0]].C, n)
    }
    sum += q.Num().Int64() * q.Num().Int64()
}
if sum != int64(n) {
    return fmt.Errorf("the squares of the degrees add up to %d, not %d", sum, n)
}
```

La divisibilità nel passo 3 è un teorema del Capitolo 7, e qui è un controllo in più. I test eseguono l'algoritmo sui gruppi di questo libro e verificano ogni risultato. I primi sono $7$ per $S_3$, $13$ per $S_4$ e $\mathrm{SL}_2(\mathbb{F}_3)$, $31$ per $A_5$, $61$ per $S_5$ e $73$ per $\mathrm{GL}_2(\mathbb{F}_3)$. La tabella di $S_4$ è quella della Sezione 4.1. Per $A_5$ il programma trova $\varphi$ come $1 + \zeta_{30}^6 + \zeta_{30}^{24}$, e verifica $\varphi^2 = \varphi + 1$. I gradi sono $1, 1, 4, 4, 5, 5, 6$ per $S_5$, $1, 1, 1, 2, 2, 2, 3$ per $\mathrm{SL}_2(\mathbb{F}_3)$, e $1, 1, 2, 2, 2, 3, 3, 4$ per $\mathrm{GL}_2(\mathbb{F}_3)$. I test confermano anche che $D_4$ e $Q_8$ danno la stessa tabella.

::: check chk:ctab-dixon
1. Perché l'autovalore di $M_i$ su $w^\chi$ è uguale all'elemento $w^\chi_i$?
2. Per $A_5$, trova $e$ e verifica che $p = 31$ soddisfa entrambe le condizioni.
3. Nella @fig:ctab-dixon, calcola $\chi(1)$ dall'autovettore $(1, 2, -1, 0, -2)$.
:::
