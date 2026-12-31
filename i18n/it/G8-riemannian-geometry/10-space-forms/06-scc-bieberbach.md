---
title: Il primo teorema di Bieberbach
source: content/G8-riemannian-geometry/10-space-forms/06-scc-bieberbach.md
source_hash: "eb180a39"
translator: agent
reviewed_by: ""
---

Una **varietà riemanniana piatta** è una varietà riemanniana con $K = 0$. Se è completa e connessa, allora è $\mathbb{R}^n/\Gamma$ per un gruppo $\Gamma$ di applicazioni $g(x) = Ax + a$ con $A \in O(n)$. Chiamiamo $A$ la *parte rotazionale* di $g$ e $a = g(0)$ la sua *parte traslazionale*. I tori piatti hanno gruppi di traslazioni. Esistono gruppi privi di traslazioni?

Chiamiamo $\Gamma$ *discreto* se per ogni $r$ solo un numero finito di $g \in \Gamma$ soddisfa $|g(0)| \le r$. Questo vale per il gruppo di una forma spaziale, perché la sua azione è libera e i punti di un'orbita non si accumulano. Ma un gruppo discreto può avere elementi con punti fissi. Il quoziente $\mathbb{R}^n/\Gamma$ è compatto esattamente quando esiste un numero $d$ tale che ogni punto di $\mathbb{R}^n$ dista al più $d$ dall'orbita di $0$. Il teorema seguente è il **primo teorema di Bieberbach**.

::: theorem thm:scc-bieberbach (Bieberbach)
Sia $\Gamma$ un gruppo discreto di isometrie di $\mathbb{R}^n$ con quoziente compatto. Allora le traslazioni in $\Gamma$ formano un sottogruppo normale $L \cong \mathbb{Z}^n$ di indice finito, e $L$ contiene $n$ traslazioni linearmente indipendenti.
:::

*Idea:* se due parti rotazionali sono vicine a $1$, il commutatore è molto più vicino. I commutatori di commutatori sono così vicini all'identità da essere l'identità, poiché il gruppo è discreto. Questo mostra che le parti rotazionali piccole commutano e poi che sono $1$ (@fig:scc-bieberbach).

Usiamo la norma $|X| = \max_{|v| = 1} |Xv|$ di una matrice. Non cambia se moltiplichiamo per una matrice ortogonale. Scrivi $[g, h] = ghg^{-1}h^{-1}$. Per $g(x) = Ax + a$ e $h(x) = Bx + b$, la parte rotazionale di $[g, h]$ è $C = [A, B]$. Da $C - 1 = \big((A - 1)(B - 1) - (B - 1)(A - 1)\big)A^{-1}B^{-1}$ ottieni
$$ |C - 1| \le 2\,|A - 1|\,|B - 1| . $$ {#eq:scc-commutator}
La parte traslazionale $c$ soddisfa $C(Ba + b) + c = Ab + a$, perché $[g, h]hg = gh$. Quindi
$$ c = (A - 1)b - (B - 1)a - (C - 1)(Ba + b) . $$ {#eq:scc-commutator-shift}

::: lemma lem:scc-frobenius (Commutare con un commutatore)
Siano $A, B \in O(n)$, con $A$ che commuta con $[A, B]$, e sia $|B - 1| < \sqrt{2}$. Allora $AB = BA$.
:::

::: proof
$[A, B] = A \cdot BA^{-1}B^{-1}$, quindi $A$ commuta con $A' = BAB^{-1}$. Sia $V_\lambda \subseteq \mathbb{C}^n$ l'autospazio di $A$ per l'autovalore $\lambda$. Gli autospazi sono ortogonali tra loro, e i $BV_\lambda$ sono gli autospazi di $A'$. Poiché $A$ commuta con $A'$, manda $BV_\lambda$ in se stesso, quindi $BV_\lambda$ è la somma diretta degli spazi $BV_\lambda \cap V_\mu$. Supponi che $BV_\lambda \cap V_\mu \ne 0$ con $\mu \ne \lambda$. Allora esiste un versore $v \in V_\lambda$ con $Bv \in V_\mu$. Quindi $v \perp Bv$ e $|Bv - v| = \sqrt{2}$, e questa è una contraddizione. Quindi $BV_\lambda = V_\lambda$ per ogni $\lambda$, e $B$ commuta con $A$.
:::

::: proof (Dimostrazione del @thm:scc-bieberbach)
*Passo 1. Se $g, h \in \Gamma$ hanno $|A - 1| < \frac14$ e $|B - 1| < \frac14$, allora $AB = BA$.* Sia $h_0 = h$ e $h_{i+1} = [g, h_i]$, con le parti $B_i$ e $b_i$. Per l'@eq:scc-commutator si ha $|B_{i+1} - 1| \le \frac12|B_i - 1|$, quindi $|B_i - 1| \le 2^{-i-2}$. Per l'@eq:scc-commutator-shift
$$ |b_{i+1}| \le \tfrac14|b_i| + |B_i - 1|\,|a| + |B_{i+1} - 1|\,(|a| + |b_i|) \le \tfrac12|b_i| + 2^{-i-1}|a| . $$
Quindi $b_i \to 0$. Poiché $\Gamma$ è discreto, gli $h_i$ sono un numero finito di elementi distinti. Convergono all'identità, quindi $h_i = 1$ per qualche $i$, e $B_i = 1$. Se $B_{i+1} = 1$ con $i \ge 1$, allora $A$ commuta con $B_i = [A, B_{i-1}]$. Per il @lem:scc-frobenius commuta con $B_{i-1}$, quindi $B_i = 1$. Così scendi fino a $B_1 = [A, B] = 1$.

*Passo 2. Sia $u$ un versore, $\varepsilon > 0$ e $r > 0$. Esiste un $h \in \Gamma$ con $|B - 1| < \varepsilon$, $|b| > r$ e $\big|\frac{b}{|b|} - u\big| < \varepsilon$.* Per ogni intero $j \ge 1$ esiste un $h_j \in \Gamma$ con $|h_j(0) - ju| \le d$. Il gruppo $O(n)$ è compatto, quindi le parti rotazionali $B_j$ convergono per una sottosuccessione. Fissa in questa un $i$ grande, tale che $|B_jB_i^{-1} - 1| < \varepsilon$ per tutti i $j$ successivi. L'elemento $h = h_jh_i^{-1}$ ha parte traslazionale $b_j - B_jB_i^{-1}b_i$. La sua distanza da $ju$ è al più $d + |b_i|$. Quindi per $j$ grande è lunga e ha direzione quasi $u$.

*Passo 3. Se $g \in \Gamma$ ha $|A - 1| < \frac14$, allora $A = 1$.* Supponi che $A \ne 1$. Sia $W$ il complemento ortogonale del nucleo di $A - 1$. Poiché $A$ è ortogonale, manda $W$ in se stesso, e $A - 1$ è invertibile su $W$. Quindi esiste un $\sigma > 0$ con $|(A - 1)^2w| \ge \sigma|w|$ per $w \in W$. Prendi un versore $w \in W$ e un $h$ come nel Passo 2 con $u = w$, $\varepsilon < \frac14$ e $\varepsilon < \sigma$. Per il Passo 1, $C = [A, B] = 1$, quindi $[g, h]$ è la traslazione per $c = (A - 1)b - (B - 1)a$. Se $\Gamma$ contiene la traslazione per $x$, il suo commutatore con $g$ è la traslazione per $(A - 1)x$. Quindi $\Gamma$ contiene le traslazioni per $(A - 1)^kc$ per ogni $k$. Tendono a $0$, quindi $(A - 1)^kc = 0$ per qualche $k$. La matrice $A - 1$ è invertibile su $W$ e nulla su $W^\perp$, quindi $(A - 1)c = 0$. Cioè,
$$ (A - 1)^2b = (A - 1)(B - 1)a . $$
Il secondo membro ha lunghezza al più $\frac{1}{16}|a|$. Nel primo membro $b = |b|(w + e)$ con $|e| < \varepsilon$, quindi la lunghezza è almeno $|b|(\sigma - \frac{\varepsilon}{16}) \ge \frac{\sigma}{2}|b|$. Questa è una contraddizione, perché $|b|$ può essere grande quanto si vuole.

*Passo 4. Le traslazioni generano $\mathbb{R}^n$.* Usa il Passo 2 con $\varepsilon < \frac14$. Per il Passo 3 l'elemento $h$ è una traslazione, e la sua direzione è vicina a $u$ quanto si vuole. Con $u$ vicino agli $n$ vettori di una base ortonormale si ottengono $n$ traslazioni indipendenti $t_1, \dots, t_n$. Il gruppo $L$ di tutte le traslazioni in $\Gamma$ è il nucleo di $g \mapsto A$, quindi è normale. Come sottogruppo discreto di $\mathbb{R}^n$ ha solo un numero finito di elementi nella cella generata dalle $t_i$, quindi $\mathbb{Z}t_1 + \dots + \mathbb{Z}t_n$ ha indice finito $m$ in $L$. Quindi $L$ è compreso tra questo gruppo e il suo multiplo per $\frac{1}{m}$, e $L \cong \mathbb{Z}^n$.

*Passo 5. L'indice è finito.* Se le parti rotazionali $A$, $A'$ di $g, g' \in \Gamma$ soddisfano $|A' - A| < \frac14$, allora $|A'A^{-1} - 1| < \frac14$. Per il Passo 3, $A' = A$. Quindi parti rotazionali diverse hanno distanza almeno $\frac14$. Nell'insieme compatto $O(n)$ esistono solo un numero finito di queste matrici. Il loro gruppo è isomorfo a $\Gamma/L$.
:::

Il gruppo $\Gamma/L$ delle parti rotazionali è il [[holonomy-group|gruppo di olonomia]] di una varietà piatta $\mathbb{R}^n/\Gamma$: i trasporti paralleli lungo i lacci in un punto sono queste matrici.

::: figure fig:scc-bieberbach {fig=g8-scc-bieberbach width=1.0}
(a) Passo 1 per due rotazioni di $\mathbb{R}^3$ di $14°$ attorno ad assi ortogonali. I punti sono $|B_i - 1|$ su scala logaritmica. La retta è il limite $2^{-i-2}$ della dimostrazione. (b) Passo 3 nel piano $W$, per una rotazione $A$ di $14°$. I vettori $(A - 1)^kc$ danno traslazioni di $\Gamma$. Tendono a $0$, e questo è impossibile in un gruppo discreto. La scala cresce di un fattore $4$ da una freccia alla successiva.
:::

::: corollary cor:scc-flat-cover (Un toro come rivestimento)
Sia $M$ una varietà riemanniana piatta compatta e connessa. Allora esistono un toro piatto $T$ e un gruppo finito $G$ che agisce liberamente su $T$ per isometrie, con $M$ isometrica a $T/G$. In particolare $T \to M$ è un rivestimento normale con un numero finito di fogli.
:::

::: proof
$M = \mathbb{R}^n/\Gamma$ per il @thm:scc-killing-hopf, e $\Gamma$ è discreto con quoziente compatto. Con $L$ del @thm:scc-bieberbach, sia $T = \mathbb{R}^n/L$ e $G = \Gamma/L$. Poiché $L$ è normale, $G$ agisce su $T$, e $T/G = \mathbb{R}^n/\Gamma$. Sia $gL$ un elemento che fissa il punto di $x$. Allora $g(x) = x + t$ con un $t \in L$, quindi $t^{-1}g$ fissa $x$. Poiché $\Gamma$ agisce liberamente, $g = t \in L$.
:::

Citiamo senza dimostrazione altri due teoremi di Bieberbach [@bieberbach1912]. Il *secondo* afferma che in ogni dimensione esistono solo un numero finito di gruppi discreti con quoziente compatto, se si contano una volta sola i gruppi isomorfi. Il *terzo* afferma che un isomorfismo tra due questi gruppi è della forma $g \mapsto \psi g\psi^{-1}$ per un'applicazione affine $\psi(x) = Px + s$ con matrice invertibile $P$. Quindi esistono solo un numero finito di varietà piatte compatte di ogni dimensione a meno di applicazioni affini. La metrica non è determinata, come mostrano i tori piatti.

::: check chk:scc-bieberbach
1. Il gruppo di un moto elicoidale $x \mapsto Ax + e_3$ di $\mathbb{R}^3$, con una rotazione $A$ attorno all'asse di $e_3$ di un angolo $\theta$ che non è un multiplo razionale di $\pi$, non contiene traslazioni tranne $1$. Quale ipotesi del @thm:scc-bieberbach non è soddisfatta?
2. Dove la dimostrazione usa che $\Gamma$ è discreto? Indica due punti.
3. Qual è $L$ per la bottiglia di Klein dell'@ex:chad-flat-manifolds, e qual è il suo indice?
:::
