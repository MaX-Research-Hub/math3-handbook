---
title: Il teorema di Burnside
source: content/A8-representations-of-finite-groups/07-burnside-paqb/05-bpq-milestone.md
source_hash: "97db5b65"
translator: agent
reviewed_by: ""
---

In A3 il teorema di Burnside è enunciato come il @thm:solv-burnside e la dimostrazione è rimandata a questo volume. Questa sezione dà la dimostrazione. Un ulteriore passaggio trasforma il lemma delle classi in un criterio di semplicità: una classe la cui dimensione è una potenza di un primo maggiore di $1$ esclude che il gruppo sia semplice. Poi l'induzione e due fatti sui gruppi di Sylow di A3 completano la dimostrazione.

## Classi di dimensione potenza di un primo

::: theorem thm:bpq-prime-power-class (Classi di dimensione potenza di un primo) {lean="none: Mathlib does not have Burnside's theorem on groups of order p^a q^b, and its proof rests on Burnside's class lemma, which is left to a later pass"}
Sia $p$ un primo e $k \ge 1$. Se un gruppo finito $G$ ha una classe con $p^k$ elementi, allora $G$ non è semplice.
:::

::: proof
Supponiamo che $G$ sia semplice e sia $g$ un elemento della classe $C$ con $|C| = p^k$. Poiché $|C| > 1$, si ha $g \notin Z(G)$ e $g \ne 1$. Dunque $G$ non è abeliano e il sottogruppo normale $Z(G)$ non è $G$. Essendo $G$ semplice, $Z(G) = 1$.

Sia $\chi \in \operatorname{Irr}(G)$ con $\chi \ne 1$ e sia $\rho$ una rappresentazione di carattere $\chi$. Il suo nucleo è un sottogruppo normale (@prop:ctab-kernel). Non è $G$, poiché $\chi$ è irriducibile e non banale. Dunque $\ker\chi = 1$ e $\rho$ è iniettiva.

Supponiamo inoltre che $p \nmid \chi(1)$. Allora $\gcd(|C|, \chi(1)) = 1$, quindi per il @thm:bpq-class-lemma si ha $\chi(g) = 0$ oppure $|\chi(g)| = \chi(1)$. In questo secondo caso, per il punto 4 della @prop:chor-basic, $\rho(g) = cI$. Allora $\rho(g)$ commuta con ogni $\rho(h)$ e, poiché $\rho$ è iniettiva, $g$ commuta con ogni $h$. Si otterrebbe così $g \in Z(G) = 1$, che è assurdo. Dunque $\chi(g) = 0$ per ogni $\chi \ne 1$ con $p \nmid \chi(1)$.

Le colonne di $1$ e di $g$ sono ortogonali per il @thm:ctab-column-orthogonality, e il carattere banale dà il termine $1$. Quindi
$$ 0 = \sum_{\chi \in \operatorname{Irr}(G)} \chi(1)\chi(g) = 1 + \sum_{\chi \ne 1,\ p \mid \chi(1)} \chi(1)\chi(g) . $$
Dividiamo per $p$. Allora $-1/p$ è una somma di prodotti $(\chi(1)/p)\,\chi(g)$, dove $\chi(1)/p$ è un intero. Per la @prop:bpq-character-values e il @thm:bpq-ring, questa somma è un intero algebrico. Ma $-1/p$ è razionale e non è intero, in contraddizione con la @prop:bpq-rational.
:::

Il gruppo $A_5$ è semplice e le sue dimensioni di classe $15, 20, 12, 12$ non sono potenze di un primo, come richiede il teorema. Il gruppo $A_4$ ha dimensioni di classe $1, 3, 4, 4$, e la classe di dimensione $3$ insieme a $1$ forma il sottogruppo normale $V_4$.

La dimostrazione mostra anche da dove proviene il sottogruppo normale. Prendiamo $G = S_4$ e $g = (1\ 2)(3\ 4)$, la cui classe ha $3$ elementi, quindi $p = 3$. I caratteri $\chi \ne 1$ con $3 \nmid \chi(1)$ sono $\operatorname{sgn}$ e $\chi_2$. Entrambi assumono il valore $\chi(1)$ in $g$, quindi $g$ agisce come identità in entrambe le rappresentazioni. Dunque $g$ appartiene ai due nuclei: $\ker \operatorname{sgn} = A_4$ e $\ker \chi_2 = V_4$. Questi sono sottogruppi normali propri diversi da $1$. La relazione tra colonne della dimostrazione è
$$ 1 \cdot 1 + 1 \cdot 1 + 2 \cdot 2 + 3 \cdot (-1) + 3 \cdot (-1) = 0 . $$
Qui i due caratteri di grado $3$ danno $-6$, un multiplo di $3$, e gli altri tre danno $6$. In un gruppo semplice, i caratteri con $3 \nmid \chi(1)$ danno solo il termine $1$ del carattere banale, e $1$ non è un multiplo di $3$.

## Il teorema

::: theorem thm:bpq-burnside (Teorema di Burnside su $p^a q^b$) {lean="none: Mathlib does not have Burnside's theorem on groups of order p^a q^b, and its proof rests on Burnside's class lemma, which is left to a later pass"}
Siano $p$ e $q$ primi e $a, b \ge 0$. Ogni gruppo di ordine $p^aq^b$ è risolubile.
:::

È il **teorema di Burnside su $p^a q^b$**, il risultato centrale del capitolo.

::: proof
Procediamo per induzione su $|G|$. Un gruppo di ordine $1$ è risolubile. Sia $|G| = p^aq^b > 1$ e supponiamo che il teorema valga per tutti gli ordini minori di questa forma. Se $G$ è abeliano, è risolubile. Dunque supponiamo che $G$ non sia abeliano. Basta trovare un sottogruppo normale $N$ con $1 \ne N \ne G$. Allora $N$ e $G/N$ hanno ordini $p^{a'}q^{b'}$ minori di $|G|$, quindi sono risolubili per induzione. Allora $G$ è risolubile per il @thm:solv-closure, punto 3.

Se $a = 0$ oppure $b = 0$, allora $G$ è un $p$-gruppo o un $q$-gruppo. Il suo centro non è $1$ per la @prop:act-p-group-center. Il centro non è $G$, poiché $G$ non è abeliano. Dunque $N = Z(G)$ funziona.

Siano $a, b \ge 1$. Per il @thm:syl-first, $G$ ha un sottogruppo $Q$ di ordine $q^b$. Il suo centro non è $1$, quindi scegliamo $g \in Z(Q)$ con $g \ne 1$. Ogni elemento di $Q$ commuta con $g$, quindi $Q \le C_G(g)$. Sia $C$ la classe di $g$. Per la @prop:act-class-size, $|C| = [G : C_G(g)]$, e questo divide $[G : Q] = p^a$.

Se $|C| = 1$, allora $g \in Z(G)$. Dunque $Z(G) \ne 1$ e $N = Z(G)$ funziona come prima. Se $|C| = p^k$ con $k \ge 1$, allora $G$ non è semplice per il @thm:bpq-prime-power-class. Poiché $G \ne 1$, si ottiene un sottogruppo normale $N$ con $1 \ne N \ne G$.
:::

Applichiamo la dimostrazione a due gruppi. Per $A_4$ di ordine $2^2 \cdot 3$, prendiamo $q = 3$ e $Q = \langle (1\ 2\ 3) \rangle$, e $g = (1\ 2\ 3)$. Allora $C_G(g) = Q$ e $|C| = 12/3 = 4 = 2^2$. Dunque $A_4$ non è semplice, e infatti $V_4$ è normale. Per $S_4$ di ordine $2^3 \cdot 3$, prendiamo $q = 2$ e un $2$-sottogruppo di Sylow $Q \cong D_4$. Il suo centro è generato da un prodotto di due trasposizioni, la cui classe in $S_4$ ha $3$ elementi. Dunque il passaggio usa $p = 3$, come nell'esempio dopo il @thm:bpq-prime-power-class.

La @fig:bpq-proof mostra come i risultati del capitolo confluiscono nella dimostrazione. Il teorema secondo cui i gradi dividono l'ordine è un ramo laterale: il lemma delle classi non lo usa, ma usa i caratteri centrali della stessa sezione. Solo la teoria dei gruppi a destra proviene da A3.

::: figure fig:bpq-proof {fig=a8-bpq-proof width=0.95}
I risultati del capitolo che conducono al teorema di Burnside. Una freccia va da un risultato a uno che lo usa. Per mantenere chiara la figura, la maggior parte degli utilizzi successivi del @thm:bpq-ring e della @prop:bpq-rational non è rappresentata. Le caselle a sinistra riguardano gli interi algebrici, le caselle al centro riguardano i caratteri, e le caselle a destra sono i fatti di A3 sui centri e sui sottogruppi di Sylow.
:::

Con il @lem:solv-simple, il teorema afferma che un gruppo semplice non abeliano ha ordine con almeno tre fattori primi. Questo è l'enunciato della @fig:bpq-orders. L'ordine $60 = 2^2 \cdot 3 \cdot 5$ di $A_5$ ne ha tre, e il @thm:alt-a5-simple di A3 mostra che tre bastano.

::: check chk:bpq-milestone
1. Quali tra gli ordini $72$, $100$, $120$, $200$ e $360$ sono coperti dal @thm:bpq-burnside?
2. Il gruppo $S_4$ ha dimensioni di classe $1, 6, 3, 8, 6$. Quali classi hanno dimensione potenza di un primo maggiore di $1$? Quale sottogruppo normale genera ciascuna di esse?
3. Nella dimostrazione del @thm:bpq-burnside, perché si prende $g$ nel centro di $Q$, e non come un qualsiasi elemento di ordine $q$?
:::
