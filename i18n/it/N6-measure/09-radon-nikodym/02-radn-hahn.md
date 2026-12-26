---
title: La decomposizione di Hahn
source: content/N6-measure/09-radon-nikodym/02-radn-hahn.md
source_hash: "1e230456"
translator: agent
reviewed_by: ""
---

Per $\nu = f \cdot \mu$ lo spazio si divide nell'insieme positivo $\{f \ge 0\}$ e nell'insieme negativo $\{f < 0\}$. La @fig:radn-hahn mostra una suddivisione di questo tipo nel piano. Il teorema di Hahn afferma che ogni misura con segno si divide in questo modo, anche senza una densità.

::: figure fig:radn-hahn {fig=n6-radn-hahn width=0.95}
La misura con segno $\nu = f \cdot m_2$ su $[-1, 1]^2$, con $f = R(\theta) - r$ in coordinate polari e $R(\theta) = 0.55 + 0.15 \cos 3\theta$. A sinistra: l'insieme positivo $P = \{r \le R(\theta)\}$, con $\nu(P) \approx 0.194$, e l'insieme negativo $N$, con $\nu(N) \approx -1.054$. A destra: un disco $A$ con $\nu(A) \approx -0.020$. La sua parte in $P$ ha il valore maggiore $\nu(A \cap P) \approx 0.023$.
:::

::: theorem thm:radn-hahn (Decomposizione di Hahn)
Sia $\nu$ una misura con segno su $(X, \mathcal{A})$. Esiste un insieme positivo $P$ tale che $N = X \setminus P$ sia un insieme negativo. Se $P'$ e $N' = X \setminus P'$ sono un'altra coppia con questa proprietà, allora $P \setminus P'$ e $P' \setminus P$ sono insiemi di misura nulla per $\nu$.
:::

La coppia $(P, N)$ è una **decomposizione di Hahn** di $\nu$. La dimostrazione trova $P$ come un insieme di valore massimo per $\nu$.

::: proof
Sia $s = \sup \{\nu(A) : A \in \mathcal{A}\}$. Allora $s \ge \nu(\emptyset) = 0$. Che $s < \infty$ richiede un ragionamento a parte, che è nell'@exr:radn-hahn-proof. Qui lo assumiamo. Per ogni $A, B \in \mathcal{A}$, $\nu(A \cup B) \le s$, quindi
$$ \nu(A \cap B) = \nu(A) + \nu(B) - \nu(A \cup B) \ge \nu(A) + \nu(B) - s . $$ {#eq:radn-meet}
Scegli $A_k \in \mathcal{A}$ con $\nu(A_k) > s - 2^{-k}$. Fissa $n$. Per l'@eq:radn-meet e per induzione su $j \ge n$, $\nu(A_n \cap \dots \cap A_j) \ge s - 2^{-n} - \dots - 2^{-j} > s - 2^{1 - n}$. Questi insiemi decrescono verso $B_n = \bigcap_{k \ge n} A_k$, quindi la continuità dall'alto dà $\nu(B_n) \ge s - 2^{1 - n}$. Gli insiemi $B_n$ crescono verso un insieme $P$, e la continuità dal basso dà $\nu(P) \ge s$. Dunque $\nu(P) = s$.

Se $E \subseteq P$ avesse $\nu(E) < 0$, allora $\nu(P \setminus E) = s - \nu(E) > s$. Se $E \subseteq N$ avesse $\nu(E) > 0$, allora $\nu(P \cup E) = s + \nu(E) > s$. Entrambe le cose sono impossibili, quindi $P$ è positivo e $N$ è negativo.

Per l'unicità, $P \setminus P' = P \cap N'$ è un sottoinsieme dell'insieme positivo $P$ e dell'insieme negativo $N'$. Quindi ogni insieme misurabile $E \subseteq P \setminus P'$ soddisfa $\nu(E) \ge 0$ e $\nu(E) \le 0$. Lo stesso vale per $P' \setminus P$.
:::

Dunque l'insieme positivo $P$ dà il valore massimo di $\nu$, e $N$ dà il valore minimo. Su un insieme finito non servono passaggi al limite.

::: algorithm alg:radn-hahn (Decomposizione di Hahn su un insieme finito)
1. date le masse $w_1, \dots, w_n$ di una misura con segno su $\{1, \dots, n\}$
2. poni $P = \{i : w_i > 0\}$ e $s = \sum_{i \in P} w_i$
3. restituisci $P$, il suo complementare $N$ e il valore massimo $s$
:::

```go file=examples/N6/radon/radon.go region=hahn
pos = make([]bool, len(w))
for i, x := range w {
    if x > 0 { // the point i is in P
        pos[i] = true
        top += x
    }
}
return pos, top
```

Ogni sottoinsieme $A$ soddisfa $\nu(A) = \sum_{i \in A} w_i \le \sum_{i \in P} w_i$. I test confrontano $s$ con il massimo di tutte le $2^n$ somme per masse casuali con $n \le 16$. Un punto con $w_i = 0$ può stare in $P$ oppure in $N$, quindi la decomposizione non è unica, come il teorema permette.

Per $\nu = f \cdot \mu$ la coppia $\{f \ge 0\}$, $\{f < 0\}$ è una decomposizione di Hahn. Un'altra è $\{f > 0\}$, $\{f \le 0\}$. Le due coppie differiscono per l'insieme $\{f = 0\}$, che ha misura nulla per $\nu$.

::: check chk:radn-hahn
1. Trova una decomposizione di Hahn di $\nu = \delta_0 - 2 \delta_1 + \frac12 \delta_2$ su $\mathcal{B}(\mathbb{R})$, e il valore massimo di $\nu$.
2. Per $\nu = f \cdot m$ con $f(x) = \pi \cos \pi x + \frac12$ su $[0, 3]$, quale insieme dà il valore massimo di $\nu$, e quanto vale?
3. In quali punti la dimostrazione usa che $\nu$ è numerabilmente additiva e non solo finitamente additiva?
:::
