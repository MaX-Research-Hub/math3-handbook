---
title: Gli anelli locali regolari sono domini
label: sec:rlr-domain
source: content/A7-commutative-algebra/11-regular-local-rings/04-rlr-domain.md
source_hash: "8993129a"
translator: agent
reviewed_by: ""
---

L'anello locale delle rette $xy = 0$ nell'origine non è un dominio, e ha dimensione $1$ e dimensione di immersione $2$. Due componenti per un punto impongono una direzione tangente in più. Dimostriamo che questo vale in generale: un anello locale regolare è un dominio, quindi per un punto regolare passa una sola componente. La @prop:rlr-completion esclude anche due rami di una stessa componente.

## Un elemento per cui dividere

Nella dimostrazione dividiamo per un elemento $x$ di $\mathfrak{m}$ e usiamo l'induzione sulla dimensione. Il quoziente $A/(x)$ ha dimensione di immersione inferiore di uno se $x \notin \mathfrak{m}^2$. La sua dimensione è inferiore di uno se $x$ scansa i primi minimali. Ci servono le due cose insieme. Il lemma di scansamento dei primi (@prop:kpit-avoidance) non basta direttamente, poiché $\mathfrak{m}^2$ non è primo.

::: lemma lem:rlr-avoid (Scansare i primi e il quadrato)
Sia $(A, \mathfrak{m}, k)$ un anello locale con $\mathfrak{m} \ne \mathfrak{m}^2$, e siano $\mathfrak{p}_1, \dots, \mathfrak{p}_r$ primi diversi da $\mathfrak{m}$. Esiste un $x \in \mathfrak{m}$ che sta fuori da $\mathfrak{m}^2$ e fuori da tutti i $\mathfrak{p}_i$.
:::

::: proof
Possiamo eliminare ogni $\mathfrak{p}_i$ che è contenuto in un altro, quindi supponiamo che non ci siano inclusioni. Scegliamo $y \in \mathfrak{m}$ con $y \notin \mathfrak{m}^2$. Numeriamo i primi in modo che $y \in \mathfrak{p}_i$ per $i \le s$ e $y \notin \mathfrak{p}_i$ per $i > s$. Poniamo
$$ J = \mathfrak{m}^2 \cap \mathfrak{p}_{s+1} \cap \dots \cap \mathfrak{p}_r . $$
Sia $i \le s$. Un primo che contiene l'intersezione $J$ contiene $\mathfrak{m}^2$ oppure un $\mathfrak{p}_j$ con $j > s$. Il primo caso darebbe $\mathfrak{m} \subseteq \mathfrak{p}_i$, e il secondo è escluso. Quindi $J \not\subseteq \mathfrak{p}_i$. Per la @prop:kpit-avoidance esiste un $z \in J$ fuori da $\mathfrak{p}_1, \dots, \mathfrak{p}_s$. Per $s = 0$ prendiamo $z = 0$.

Poniamo $x = y + z$. Poiché $z \in \mathfrak{m}^2$, si ha $x \notin \mathfrak{m}^2$. Per $i \le s$ si ha $y \in \mathfrak{p}_i$ e $z \notin \mathfrak{p}_i$. Per $i > s$ si ha $z \in \mathfrak{p}_i$ e $y \notin \mathfrak{p}_i$. In entrambi i casi $x \notin \mathfrak{p}_i$.
:::

::: lean lem:rlr-avoid
:::

## Il teorema

::: theorem thm:rlr-domain (Gli anelli locali regolari sono domini)
Ogni anello locale regolare è un dominio d'integrità.
:::

::: proof
Usiamo l'induzione su $d = \dim A$: dividiamo per un opportuno $x$, e poi mostriamo che un primo minimale è $0$ per il lemma di Nakayama.

Sia $d = 0$. Allora $\operatorname{edim} A = 0$, quindi $\mathfrak{m} = 0$ e $A$ è un campo.

Sia $d \ge 1$. Allora $\operatorname{edim} A = d \ne 0$, quindi $\mathfrak{m} \ne \mathfrak{m}^2$. L'anello $A$ ha un numero finito di primi minimali (@thm:prsp-components). Nessuno di essi è $\mathfrak{m}$, altrimenti $\mathfrak{m}$ sarebbe l'unico primo e $d = 0$. Quindi per il @lem:rlr-avoid esiste un $x \in \mathfrak{m}$ fuori da $\mathfrak{m}^2$ e fuori da tutti i primi minimali.

Poniamo $B = A/(x)$. Un primo $\mathfrak{p}$ con $\dim A/\mathfrak{p} = d$ è minimale, quindi non contiene $x$, e $\dim B = d - 1$ per la @prop:hsam-hypersurface. Per il @lem:rlr-cut si ha anche $\operatorname{edim} B = d - 1$. Quindi $B$ è regolare e, per induzione, è un dominio. Dunque $(x)$ è un ideale primo di $A$.

Il primo $(x)$ contiene un primo minimale $\mathfrak{p}$ di $A$, e $x \notin \mathfrak{p}$. Sia $a \in \mathfrak{p}$. Allora $a = xb$ per un certo $b \in A$. Poiché $\mathfrak{p}$ è primo e $x \notin \mathfrak{p}$, segue $b \in \mathfrak{p}$. Quindi $\mathfrak{p} = x\mathfrak{p} \subseteq \mathfrak{m}\mathfrak{p}$, e per il lemma di Nakayama (@thm:jrad-nakayama) si ha $\mathfrak{p} = 0$. Poiché $0$ è un ideale primo, $A$ è un dominio.
:::

::: lean thm:rlr-domain
:::

Il viceversa è falso: l'anello locale della cuspide nell'origine è un dominio e non è regolare. Il teorema ha un significato geometrico. Se due componenti di una varietà passano per un punto, allora l'anello locale in quel punto ha due primi minimali, quindi non è regolare.

::: example ex:rlr-two-branches (Il nodo e le rette)
Nell'origine le rette $xy = 0$ hanno due primi minimali, $(x)$ e $(y)$, quindi l'anello locale non è regolare. Il nodo $y^2 = x^2 + x^3$ è più delicato. Il suo anello locale è un dominio, poiché $x^2(1 + x)$ non è un quadrato in $k(x)$. Nel completamento $1 + x$ ha una radice quadrata $g$ quando $\operatorname{char} k \ne 2$ (@prop:acmp-hensel). Lì $(y - xg)(y + xg) = 0$, e nessuno dei due fattori è $0$, poiché l'equazione non ha parte lineare. Così compaiono i due rami.
:::

::: check chk:rlr-domain
1. Nella dimostrazione, dove entra $x \notin \mathfrak{m}^2$ e dove entra $x \notin \mathfrak{p}$?
2. Sia $A$ l'anello locale di $k[x, y]/(x^2, xy)$ nell'origine. Calcola $\dim A$ e $\operatorname{edim} A$. Quale elemento mostra che $A$ non è un dominio?
3. L'anello locale di $k[x, y, z]/(xz, yz)$ nell'origine può essere regolare?
:::
