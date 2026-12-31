---
title: Volume
source: content/G8-riemannian-geometry/01-riemannian-metrics/08-rmet-volume.md
source_hash: "3449f193"
translator: agent
reviewed_by: ""
---

Su una varietà orientata la metrica determina la forma di volume $dV_g$, che vale $1$ sulle basi ortonormali positive (@def:stk-riemannian-volume). Il piano proiettivo non è orientabile, quindi non ha forma di volume. Ma ha un'area, e un'area non richiede segni.

In ogni punto $p$ sia
$$ |dV_g|(v_1, \dots, v_n) = \sqrt{\det \big( \langle v_i, v_j \rangle \big)} \qquad \text{per } v_1, \dots, v_n \in T_pM . $$ {#eq:rmet-density}
Questa è il volume del parallelepipedo generato dai vettori (@thm:wedge-gram-volume). Vale $1$ su ogni base ortonormale, e un'applicazione lineare $A$ di $T_pM$ la moltiplica per $|\det A|$, dove una $n$-forma ha il fattore $\det A$. La funzione $|dV_g|$ è la **densità riemanniana** di $g$. Su una varietà orientata è il valore assoluto di $dV_g$, e noi scriviamo $dV_g$ in tutti i casi. In una carta $|dV_g|(\partial_1, \dots, \partial_n) = \sqrt{\det(g_{ij})}$.

::: proposition prop:rmet-density (Integrazione rispetto alla densità)
Sia $(M, g)$ una varietà riemanniana, connessa o meno, orientata o meno. Esiste esattamente un'applicazione lineare $f \mapsto \int_M f \, dV_g$ sulle funzioni continue a supporto compatto tale che, per ogni carta $x \colon U \to \mathbb{R}^n$ e ogni $f$ con supporto in $U$,
$$ \int_M f \, dV_g = \int_{x(U)} \big( f \sqrt{\det(g_{ij})} \big) \circ x^{-1} \, dx^1 \cdots dx^n . $$ {#eq:rmet-density-chart}
L'integrale è $\ge 0$ per $f \ge 0$. Se $F \colon N \to M$ è un'isometria, allora $\int_N (f \circ F) \, dV = \int_M f \, dV$. Se $M$ è orientata e $f$ è liscia, si tratta dell'integrale della forma $f \, dV_g$.
:::

::: proof
*Due carte danno lo stesso valore.* Sia il supporto di $f$ contenuto nei domini delle carte $x$ e $y$, e sia $J = \big( \frac{\partial x^i}{\partial y^j} \big)$. Per l'@eq:rmet-change si ha $\sqrt{\det(\tilde{g}_{ij})} = |\det J| \sqrt{\det(g_{ij})}$. Il cambio di variabili in $\mathbb{R}^n$ dà lo stesso fattore $|\det J|$ (@thm:change-of-variables). Quindi il secondo membro dell'@eq:rmet-density-chart è lo stesso in tutte e due le carte.

*Esistenza.* Sia $f$ a supporto compatto $K$. Prendi carte $x_\alpha$ su insiemi aperti $U_\alpha$ che coprono $M$, e una partizione dell'unità $(\rho_\alpha)$ con $\operatorname{supp} \rho_\alpha \subseteq U_\alpha$ (@thm:pou-partition-exists). Solo un numero finito di $\rho_\alpha$ non è identicamente $0$ su $K$. Definisci
$$ \int_M f \, dV_g = \sum_\alpha I_\alpha(\rho_\alpha f) , $$ {#eq:rmet-density-sum}
dove $I_\alpha$ è il secondo membro dell'@eq:rmet-density-chart per la carta $x_\alpha$. Questa definizione è lineare in $f$ ed è $\ge 0$ per $f \ge 0$. Se il supporto di $f$ è contenuto nel dominio di una carta $x$ con integrale $I$, allora $I_\alpha(\rho_\alpha f) = I(\rho_\alpha f)$ per il primo passo. La somma è $I(\sum_\alpha \rho_\alpha f) = I(f)$, che è l'@eq:rmet-density-chart.

*Unicità.* Un'applicazione lineare che soddisfa l'@eq:rmet-density-chart assume il valore $I_\alpha(\rho_\alpha f)$ su $\rho_\alpha f$, quindi assume su $f = \sum_\alpha \rho_\alpha f$ il valore @eq:rmet-density-sum. Quindi la somma non dipende dalle carte né dalla partizione dell'unità.

*Gli ultimi due enunciati.* Se $F$ è un'isometria e $x$ è una carta di $M$, allora $x \circ F$ è una carta di $N$ con le stesse componenti della metrica. Quindi $f \mapsto \int_N (f \circ F) \, dV$ soddisfa l'@eq:rmet-density-chart, e la tesi segue per l'unicità. Se $M$ è orientata, l'integrale della forma $f \, dV_g$ soddisfa l'@eq:rmet-density-chart per l'@eq:stk-volume-chart. In una carta negativa sia la forma sia l'integrale cambiano segno.
:::

Il volume di una varietà compatta $M$ è $\mathrm{vol}(M) = \int_M 1 \, dV_g$. Per un insieme aperto o una varietà non compatta, $\mathrm{vol}$ è l'estremo superiore degli integrali delle funzioni continue $0 \le f \le 1$ a supporto compatto, e può essere $\infty$. Un insieme di misura nulla in ogni carta, come una circonferenza in $S^2$, non conta (confronta @lem:stk-null-sets).

Se $\pi \colon \tilde{M} \to M$ è un'isometria locale e un rivestimento a $k$ fogli, allora $\mathrm{vol}(\tilde{M}) = k \, \mathrm{vol}(M)$, per una partizione dell'unità con supporti in carte uniformemente rivestite. Quindi $\mathrm{vol}(\mathbb{R}P^2) = \frac12 \cdot 4\pi = 2\pi$. Integrando su una cella, $\mathrm{vol}(\mathbb{R}^n/\Lambda) = |\det(v_1, \dots, v_n)|$.

## Prodotti torti e submersioni

In una carta prodotto di un prodotto distorto $B \times_f F$ con $\dim F = m$, la matrice di $g$ ha i blocchi $g_B$ e $f^2 g_F$. Il suo determinante è quindi $f^{2m} \det g_B \det g_F$, e
$$ dV_g = f^m \, dV_{g_B} \, dV_{g_F} , \qquad \mathrm{vol}(B \times_f F) = \mathrm{vol}(F) \int_B f^m \, dV_{g_B} $$ {#eq:rmet-warped-volume}
per $F$ compatta. Se $B$ non è compatta, l'integrale è di nuovo un estremo superiore. Per una metrica rotazionale, la palla di raggio $R$ centrata nel polo ha volume $\mathrm{vol}(S^{n-1}) \int_0^R f(r)^{n-1} \, dr$.

::: proposition prop:rmet-submersion-volume (Volume e submersioni)
Sia $\pi \colon M \to N$ una submersione riemanniana tra varietà compatte in cui tutte le fibre hanno volume $c$. Allora $\mathrm{vol}(M) = c \cdot \mathrm{vol}(N)$.
:::

::: proof
Vicino a $p \in M$ prendi una carta $(x, y)$ di $M$ in cui $\pi$ è $(x, y) \mapsto x$ (@cor:sie-local-forms). Sia $X_i$ il sollevamento orizzontale del campo coordinato $\partial_{x^i}$ di $N$. In $M$, $\partial_{x^i} - X_i$ è verticale, quindi è una combinazione dei $\partial_{y^k}$. Quindi il passaggio dalla base $(\partial_{x^i}, \partial_{y^k})$ alla base $(X_i, \partial_{y^k})$ ha determinante $1$. I $X_i$ sono ortogonali ai $\partial_{y^k}$, quindi $\det(g) = (\det(h) \circ \pi) \cdot \det(g_{\text{fibre}})$.

Per il teorema di Fubini, per una funzione continua $f$ con supporto in questa carta,
$$ \int_M f \, dV_g = \int_N \Big( \int_{\pi^{-1}(q)} f \, dV \Big) dV_h(q) . $$ {#eq:rmet-coarea}
Per una partizione dell'unità questa formula vale per ogni funzione continua $f$ su $M$. Per $f = 1$ l'integrale interno è $c$.
:::

::: example ex:rmet-cpn-volume (Il volume dello spazio proiettivo complesso)
Le fibre di $S^{2n+1} \to \mathbb{C}P^n$ sono circonferenze massime di lunghezza $2\pi$. La palla unitaria in $\mathbb{R}^{2n+2}$ ha volume $\frac{\pi^{n+1}}{(n+1)!}$ (@thm:volume-ball) e il suo bordo ha volume $2n + 2$ volte questo, per coordinate polari. Quindi
$$ \mathrm{vol}(S^{2n+1}) = \frac{2\pi^{n+1}}{n!} , \qquad \mathrm{vol}(\mathbb{C}P^n) = \frac{\mathrm{vol}(S^{2n+1})}{2\pi} = \frac{\pi^n}{n!} . $$
Per $n = 1$ ottieni $\pi$, l'area della sfera di raggio $\frac12$. Per $n = 2$, $\mathrm{vol}(S^5) = \pi^3 = 31.0063$ e $\mathrm{vol}(\mathbb{C}P^2) = \frac{\pi^2}{2} = 4.93480$. Una somma su $200000$ punti casuali, con la densità dell'@eq:rmet-fs-chart, dà $3.1460$ per $\mathbb{C}P^1$ e $4.9375$ per $\mathbb{C}P^2$.
:::

::: check chk:rmet-volume
1. Calcola il volume di $\mathbb{R}P^3$.
2. Trova l'area del disco di raggio $R$ in $\mathbb{H}^2$.
3. Qual è il volume della parte $y \ge 1$, $0 \le x \le 1$ del semipiano?
:::
