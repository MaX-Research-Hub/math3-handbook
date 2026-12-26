---
title: Il teorema di rappresentazione di Riesz
source: content/N6-measure/12-riesz-representation/04-rmk-theorem.md
source_hash: "c1598095"
translator: agent
reviewed_by: ""
---

::: theorem thm:rmk-riesz (Teorema di rappresentazione di Riesz per funzionali positivi)
Sia $\Lambda$ un funzionale lineare positivo su $C_c(X)$. Esiste esattamente una misura di Radon $\mu$ su $X$ tale che
$$ \Lambda f = \int f \, d\mu \qquad \text{per ogni } f \in C_c(X) . $$
Per $U$ aperto e $K$ compatto,
$$ \mu(U) = \sup \{ \Lambda f : f \prec U \} , \qquad \mu(K) = \inf \{ \Lambda f : K \prec f \} . $$ {#eq:rmk-formulas}
:::

Il **teorema di rappresentazione di Riesz per funzionali positivi** porta anche i nomi di Riesz, Markov e Kakutani. Le formule dicono come trovare $\mu$. Nella @fig:rmk-opening, le tende $t_h \prec (1, 2)$ danno valori $\Lambda t_h$ che crescono verso $\mu((1, 2))$, e le tende $T_h$ con $[1, 2] \prec T_h$ danno valori che decrescono verso $\mu([1, 2])$.

::: proof
*Unicità.* Sia $\mu$ una misura di Radon con $\Lambda f = \int f \, d\mu$ su $C_c(X)$. Se $f \prec U$, allora $f \le \mathbf{1}_U$, quindi $\Lambda f \le \mu(U)$. Se $K \subseteq U$ è compatto, il @thm:rmk-urysohn-lch dà una funzione $f$ con $K \prec f \prec U$, e $\Lambda f \ge \mu(K)$. La regolarità interna su $U$ dà allora la prima formula dell'@eq:rmk-formulas. Quindi $\Lambda$ determina $\mu$ sugli insiemi aperti, e per la regolarità esterna su tutti gli insiemi di Borel.

*Esistenza.* Definiamo $\mu(U)$ per $U$ aperto con l'@eq:rmk-formulas. Se $U \subseteq V$, allora $f \prec U$ implica $f \prec V$, quindi $\mu(U) \le \mu(V)$. Per ogni insieme $E \subseteq X$ poniamo
$$ \mu^*(E) = \inf \{ \mu(U) : U \supseteq E, \ U \text{ aperto} \} . $$
Allora $\mu^* = \mu$ sugli insiemi aperti. Dimostriamo cinque affermazioni.

(1) $\mu^*$ è una misura esterna. Solo $f = 0$ soddisfa $f \prec \varnothing$, quindi $\mu^*(\varnothing) = 0$ e $\mu^*$ è monotona. Sia $U = \bigcup_j U_j$ con $U_j$ aperti, e $f \prec U$. Un numero finito di $U_j$ ricopre il compatto $\operatorname{supp} f$, per esempio $U_1, \dots, U_n$. La @prop:rmk-partition-unity dà $h_j \prec U_j$ con $\sum_j h_j = 1$ su $\operatorname{supp} f$. Allora $f = \sum_j f h_j$ e $f h_j \prec U_j$, da cui $\Lambda f = \sum_j \Lambda(f h_j) \le \sum_j \mu(U_j)$. Perciò $\mu(U) \le \sum_j \mu(U_j)$. Per insiemi qualsiasi $E_j$, scegli aperti $U_j \supseteq E_j$ con $\mu(U_j) \le \mu^*(E_j) + \varepsilon 2^{-j}$. Allora $\mu^*(\bigcup_j E_j) \le \sum_j \mu^*(E_j) + \varepsilon$.

(2) Gli aperti sono misurabili nel senso di Carathéodory. Sia $V$ aperto. Mostriamo che $\mu^*(E) \ge \mu^*(E \cap V) + \mu^*(E \setminus V)$ quando $\mu^*(E) < \infty$. Prima sia $E = U$ aperto. Prendi $f \prec U \cap V$ con $\Lambda f > \mu(U \cap V) - \varepsilon$, e poi $g \prec U \setminus \operatorname{supp} f$ con $\Lambda g > \mu(U \setminus \operatorname{supp} f) - \varepsilon$. I supporti di $f$ e $g$ sono disgiunti, quindi $f + g \prec U$, e
$$ \mu(U) \ge \Lambda f + \Lambda g > \mu(U \cap V) + \mu^*(U \setminus V) - 2 \varepsilon , $$
poiché $U \setminus V \subseteq U \setminus \operatorname{supp} f$. Per un $E$ generico, prendi un aperto $U \supseteq E$ con $\mu(U) < \mu^*(E) + \varepsilon$ e applica il caso di $U$. Per il @thm:omeas-caratheodory, $\mu^*$ è una misura su una σ-algebra che contiene gli aperti, e quindi gli insiemi di Borel. Sia $\mu$ la sua restrizione a $\mathcal{B}(X)$. È esternamente regolare per definizione.

(3) La seconda formula dell'@eq:rmk-formulas vale, quindi $\mu(K) < \infty$. Sia $K \prec f$ e $0 < \varepsilon < 1$. L'aperto $U_\varepsilon = \{f > 1 - \varepsilon\}$ contiene $K$. Se $g \prec U_\varepsilon$, allora $g \le f/(1 - \varepsilon)$, quindi $\mu(K) \le \mu(U_\varepsilon) \le \Lambda f/(1 - \varepsilon)$. Facendo tendere $\varepsilon$ a $0$ si ottiene il risultato. Viceversa, per un aperto $U \supseteq K$, prendi $f$ con $K \prec f \prec U$. Allora $\Lambda f \le \mu(U)$, e la regolarità esterna dà l'estremo inferiore.

(4) $\mu$ è internamente regolare sugli aperti. Sia $c < \mu(U)$ e prendi $f \prec U$ con $\Lambda f > c$. Sia $K = \operatorname{supp} f$. Per ogni aperto $V \supseteq K$ si ha $f \prec V$, quindi $\Lambda f \le \mu(V)$. Per la regolarità esterna, $\mu(K) \ge \Lambda f > c$. Quindi $\mu$ è una misura di Radon.

(5) $\Lambda f = \int f \, d\mu$. Entrambi i membri sono lineari, e $f = f^+ - f^-$ con $f^\pm \in C_c(X)$. Possiamo quindi supporre $0 \le f \le 1$. Fissa $N \ge 1$. Sia $K_0 = \operatorname{supp} f$, $K_j = \{f \ge j/N\}$ per $j = 1, \dots, N$, e
$$ f_j = \min\Big( \max\Big( f - \frac{j - 1}{N}, 0 \Big), \frac1N \Big) , \qquad j = 1, \dots, N . $$
Allora $f = f_1 + \dots + f_N$, la funzione $N f_j$ vale $1$ su $K_j$ e il suo supporto è contenuto in $K_{j-1}$. Quindi $K_j \prec N f_j$, e $N f_j \prec U$ per ogni aperto $U \supseteq K_{j-1}$. Per il punto (3) e la regolarità esterna, $\mu(K_j) \le N \Lambda f_j \le \mu(K_{j-1})$. Le stesse stime valgono per $N \int f_j \, d\mu$, poiché $\mathbf{1}_{K_j} \le N f_j \le \mathbf{1}_{K_{j-1}}$. Sommando su $j$, sia $\Lambda f$ sia $\int f \, d\mu$ risultano compresi tra $\frac1N \sum_{j=1}^{N} \mu(K_j)$ e $\frac1N \sum_{j=0}^{N-1} \mu(K_j)$. Quindi $|\Lambda f - \int f \, d\mu| \le (\mu(K_0) - \mu(K_N))/N \le \mu(\operatorname{supp} f)/N$. Facendo tendere $N$ a $\infty$ si conclude.
:::

La @fig:rmk-construction mostra funzioni $f \prec U$ che si avvicinano a $\mu(U)$ dall basso.

::: figure fig:rmk-construction {fig=n6-rmk-construction width=0.95}
L'insieme aperto $U = (0, 1) \cup (1.5, 3)$ (colorato) e $\Lambda f = \int f \, dx$. La funzione $f_r$ vale $0$ fuori da $[a + r, b - r]$, $1$ su $[a + 2r, b - 2r]$ ed è lineare nel resto, su ogni intervallo $(a, b)$ di $U$, quindi $f_r \prec U$. È disegnata per $r = 0.1, 0.05, 0.02$, con $\Lambda f_r = 2.5 - 6r = 1.9, 2.2, 2.38$. Questi valori crescono verso $\mu(U) = 2.5$.
:::

Per un funzionale su $C_c(\mathbb{R})$ dato come programma, le tende della @fig:rmk-opening danno stime per la misura di un intervallo.

::: algorithm alg:rmk-measure (Stime per la misura di un intervallo)
1. dato un funzionale positivo $\Lambda$ su $C_c(\mathbb{R})$, un intervallo $[a, b]$ e ampiezze $h$ con $4h < b - a$
2. per ogni ampiezza $h$
3. | sia $t_h$ uguale a $0$ fuori da $[a + h, b - h]$, $1$ su $[a + 2h, b - 2h]$ e lineare nel resto
4. | sia $T_h$ uguale a $1$ su $[a, b]$, $0$ fuori da $(a - h, b + h)$ e lineare nel resto
5. | registra $\Lambda t_h \le \mu((a, b))$ e $\mu([a, b]) \le \Lambda T_h$
6. restituisci le stime registrate
:::

```go file=examples/N6/riesz/riesz.go region=bounds
for _, h := range hs {
    lower = append(lower, L(InnerTent(a, b, h)))
    upper = append(upper, L(OuterTent(a, b, h)))
}
return lower, upper
```

Poiché $t_h \prec (a, b)$ e $[a, b] \prec T_h$, le stime valgono per l'@eq:rmk-formulas. Al diminuire di $h$, $t_h$ cresce verso $\mathbf{1}_{(a, b)}$ e $T_h$ decresce verso $\mathbf{1}_{[a, b]}$. Quindi le stime tendono a $\mu((a, b))$ e $\mu([a, b])$, per i teoremi di convergenza monotona e dominata. I test Go verificano i valori della @fig:rmk-opening, $1 - 3h$ e $\frac32 + h$, con precisione $10^{-9}$.

::: check chk:rmk-theorem
1. Sia $\Lambda f = f(0)$ su $C_c(\mathbb{R})$. Trova $\mu((-1, 1))$ e $\mu((0, 1))$ dall'@eq:rmk-formulas.
2. Nell'affermazione (2), perché $f + g \le 1$?
3. Prendi $\Lambda f = \int f \, dx$ su $C_c(\mathbb{R})$, $f(x) = \max(0, 1 - |x|)$ e $N = 2$ nell'affermazione (5). Trova $K_0$, $K_1$, $K_2$ e le due stime per $\Lambda f$.
:::
