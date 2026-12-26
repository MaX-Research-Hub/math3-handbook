---
title: La varietà centrale
source: content/N10-dynamical-systems/03-stable-manifolds/07-stm-center.md
source_hash: "34948e6b"
translator: agent
reviewed_by: ""
---

Quando la derivata in un equilibrio ha autovalori sull'asse immaginario, la parte lineare non decide più che cosa succede: $x' = -x^3$ e $x' = x^3$ hanno la stessa parte lineare $0$, ma comportamenti opposti. Le varietà stabile e instabile esistono ancora, ma tralasciano le direzioni che contano. Queste direzioni formano una terza varietà invariante, sulla quale decidono i termini non lineari, e il sistema si può ridurre a questa varietà. Il Capitolo 5 usa questa riduzione per studiare le biforcazioni.

## Il teorema

Sia $0$ un equilibrio di $x' = f(x)$, dopo una traslazione, con $f$ di classe $C^k$, $1 \le k < \infty$. Scrivi $f(x) = Bx + g(x)$ con $B = Df(0)$, in modo che $g(0) = 0$ e $Dg(0) = 0$. Siano $E^s$, $E^c$ e $E^u$ le somme degli autospazi generalizzati di $B$ relativi agli autovalori con parte reale negativa, nulla e positiva. Sono invarianti per $B$, e $\mathbb{R}^n = E^s \oplus E^c \oplus E^u$. Il sottospazio $E^c$ è lo *spazio centrale*. Gli indici $c$ e $su$ denotano le componenti dei vettori e di $B$ in $E^c$ e in $E^s \oplus E^u$.

::: definition def:stm-center-manifold (Varietà centrale)
Una **varietà centrale** di $0$ è una varietà $M$ di classe $C^1$ passante per $0$, tangente a $E^c$ in $0$, che è localmente invariante. Questo significa che esiste un intorno $U$ di $0$ tale che una soluzione che parte da $M \cap U$ resta su $M$, in avanti e all'indietro nel tempo, finché resta in $U$.
:::

::: theorem thm:stm-center-manifold (Teorema della varietà centrale)
Con queste ipotesi $0$ ha una varietà centrale di classe $C^k$, che è il grafico $\{ a + h(a) \}$ di una funzione $h$ di classe $C^k$ da un intorno di $0$ in $E^c$ a $E^s \oplus E^u$ con $h(0) = 0$ e $Dh(0) = 0$. Se $E^u = 0$, vale questa riduzione: se $0$ è stabile, asintoticamente stabile o instabile per l'equazione ridotta
$$ a' = B_c \, a + g_c\big( a + h(a) \big) $$ {#eq:stm-reduced}
su $E^c$, allora $0$ è stabile, asintoticamente stabile o instabile per $x' = f(x)$.
:::

Non dimostriamo il teorema; vedi Kelley [@kelley1967] per l'esistenza e il libro di Carr [@carr1981] per la riduzione. La dimostrazione di esistenza è la trasformazione del grafico della @sec:stm-graph-transform, con le direzioni centrali al posto di quelle instabili, dopo un taglio. Nel taglio si perde l'unicità, poiché tagli diversi possono dare varietà diverse. Lo stesso teorema vale per le applicazioni, con gli autovalori di modulo $1$ al posto di quelli sull'asse immaginario.

Per trovare $h$, sostituisci $x = a + h(a)$ nell'equazione. L'invarianza dice che la velocità lungo il grafico è tangente al grafico:
$$ Dh(a) \, \big( B_c a + g_c(a + h(a)) \big) = B_{su} h(a) + g_{su}\big( a + h(a) \big) . $$ {#eq:stm-center-equation}
L'equazione si risolve con una serie di potenze.

::: example ex:stm-center-reduction (Riduzione alla varietà centrale)
Sia $x' = xy$, $y' = -y - x^2$. L'origine è un punto di equilibrio con $B = \operatorname{diag}(0, -1)$, quindi $E^c$ è l'asse $x$ e $E^s$ è l'asse $y$. Il sistema è invariante per $x \mapsto -x$, così prova con una funzione pari $h(x) = c_2 x^2 + c_4 x^4 + O(x^6)$. Allora l'@eq:stm-center-equation diventa $h'(x) \, x h(x) = -h(x) - x^2$, cioè
$$ (2c_2 x + 4c_4 x^3)(c_2 x^3 + c_4 x^5) = -(c_2 + 1) x^2 - c_4 x^4 + O(x^6) . $$
Il coefficiente di $x^2$ dà $c_2 = -1$ e quello di $x^4$ dà $2c_2^2 = -c_4$, quindi $c_4 = -2$ e $h(x) = -x^2 - 2x^4 + O(x^6)$. L'equazione ridotta è
$$ x' = x \, h(x) = -x^3 - 2x^5 + O(x^7) , $$
e $0$ è asintoticamente stabile per questa equazione. Per il @thm:stm-center-manifold l'origine è asintoticamente stabile, benché la sua linearizzazione abbia autovalore $0$. Le soluzioni vicine cadono prima sulla varietà centrale con tasso $e^{-t}$ e poi scivolano lungo la varietà verso $0$ come $x \approx 1/\sqrt{2t}$ (@fig:stm-center).
:::

::: figure fig:stm-center {fig=n10-stm-center width=0.62}
Soluzioni di $x' = xy$, $y' = -y - x^2$ vicino all'origine. Cadono rapidamente sulla varietà centrale $y = h(x) \approx -x^2 - 2x^4$ (in colore) e poi si muovono lentamente lungo la varietà verso l'origine. I punti segnano le soluzioni ai tempi $t = 0, 1, 2, 4, 8, 16, 32$.
:::

## Le varietà centrali possono non essere uniche

::: proposition prop:stm-center-nonunique (Molte varietà centrali)
Per il sistema $x' = x^2$, $y' = -y$ e ogni $c \in \mathbb{R}$, la curva
$$ M_c = \{ (x, c \, e^{1/x}) : x < 0 \} \cup \{ (x, 0) : x \ge 0 \} $$
è una varietà centrale di classe $C^\infty$ dell'origine.
:::

::: proof
Gli autovalori in $0$ sono $0$ e $-1$, con $E^c$ l'asse $x$. La funzione $k(x) = c e^{1/x}$ per $x < 0$ e $k(0) = 0$ è di classe $C^\infty$ su $(-\infty, 0]$ con tutte le derivate nulle in $0$, poiché ogni derivata di $e^{1/x}$ è un polinomio in $1/x$ moltiplicato per $e^{1/x}$, che tende a $0$ per $x \to 0^-$. Quindi $M_c$ è il grafico di una funzione di classe $C^\infty$ su $\mathbb{R}$, tangente all'asse $x$ in $0$. Per $x < 0$, lungo una soluzione, $\frac{d}{dt} \big( c e^{1/x} \big) = -\frac{x'}{x^2} c e^{1/x} = -c e^{1/x}$, che è $y'$ per $y = c e^{1/x}$, quindi le soluzioni che partono da $M_c$ con $x < 0$ vi restano; la loro $x$ cresce fino a $0$. La semiretta $y = 0$, $x \ge 0$, è anch'essa invariante.
:::

Tutte le varietà $M_c$ coincidono per $x \ge 0$, dove le soluzioni si allontanano da $0$ lungo la direzione centrale. Dal lato $x < 0$, dove si avvicinano a $0$ così lentamente che la direzione stabile ha il tempo di attrarre ogni soluzione vicina, ce n'è una per ogni $c$. La non unicità non disturba la riduzione: tutte le varietà centrali danno la stessa equazione ridotta a ogni ordine nella serie di potenze, qui $x' = x^2$. Una varietà centrale di un sistema di classe $C^\infty$ può non essere di classe $C^\infty$; per ogni $k$ è di classe $C^k$ su un intorno che può ridursi al crescere di $k$ [@carr1981].

::: check chk:stm-center
1. Trova lo spazio centrale dell'equilibrio $0$ di $x' = -x + y^2$, $y' = y^3$, e il primo termine di una varietà centrale.
2. Nella @prop:stm-center-nonunique, perché non esiste varietà centrale diversa da $y = 0$ sul lato $x > 0$?
3. Il @thm:stm-center-manifold decide la stabilità di $0$ per $x' = x^2$, $y' = -y$?
:::
