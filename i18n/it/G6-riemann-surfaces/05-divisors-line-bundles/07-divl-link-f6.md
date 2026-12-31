---
title: "Collegamento: divisori e fasci"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/07-divl-link-f6.md
source_hash: "60d62229"
translator: agent
reviewed_by: ""
---

F6 ha costruito fasci, spighe e successioni esatte. Questa sezione riformula $L(D)$ in quel linguaggio. I capitoli successivi non ne dipendono.

## Il fascio di un divisore {#sec:divl-link-sheaf link=F6}

Sia $D$ un divisore sulla superficie compatta $X$. Per un insieme aperto $U \subseteq X$ sia $\mathcal{O}(D)(U)$ lo spazio vettoriale delle funzioni meromorfe $f$ su $U$ con $\operatorname{ord}_p f \geq - D(p)$ per ogni $p \in U$, dove la funzione che è $0$ vicino a $p$ ha ordine $\infty$ in quel punto. La condizione è locale, quindi questi spazi con le applicazioni di restrizione formano un fascio (@def:shv-sheaf). Per il @thm:divl-bundle-divisor è il fascio delle sezioni olomorfe del fibrato in rette $O(D)$. Per $D = 0$ è il fascio $\mathcal{O}$ delle funzioni olomorfe. Le sue sezioni su tutto $X$ sono $L(D)$.

Se $D \leq E$, allora $\mathcal{O}(D)$ è un fascio di sottospazi di $\mathcal{O}(E)$. Per $E = D + p$ l'applicazione $c$ della dimostrazione del @thm:divl-dimension-bound manda una funzione nel suo coefficiente in $z^{-D(p) - 1}$. Dà una successione esatta di fasci
$$ 0 \to \mathcal{O}(D) \to \mathcal{O}(D + p) \to S_p \to 0 , $$ {#eq:divl-sheaf-sequence}
dove $S_p$ è il fascio grattacielo con gruppo $\mathbb{C}$ in $p$ (@def:shv-skyscraper). È esatta in $S_p$, poiché vicino a $p$ la funzione $z^{-D(p) - 1}$ ha coefficiente $1$. Sulle sezioni su $X$ l'ultima applicazione può non essere suriettiva. Su un toro con $D = 0$, $L([0]) = L(0)$, quindi nessuna funzione globale ha coefficiente $1$. Lo stesso accade nella @prop:shv-exponential: una funzione continua senza zeri su $\mathbb{C} \setminus \{ 0 \}$ ha un logaritmo continuo vicino a ogni punto, ma non sempre uno globale. La parte mancante è misurata da un gruppo di coomologia. Nel Capitolo 6 lo spazio $H^1(D)$ svolge questo ruolo, ed è costruito senza fasci.

Le funzioni di transizione di un fibrato in rette sono sezioni sugli insiemi $U_i \cap U_j$ del fascio $\mathcal{O}^*$ delle funzioni olomorfe senza zeri, e l'@eq:divl-cocycle e l'@eq:divl-isomorphic dicono quali famiglie si contano come uguali. Nel linguaggio della coomologia dei fasci, i fibrati in rette a meno di isomorfismo sono gli elementi del primo gruppo di coomologia di $\mathcal{O}^*$.
