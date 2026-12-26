---
title: Il teorema dei residui
source: content/N5-complex-analysis/06-residues/02-res-theorem.md
source_hash: "0e54b035"
translator: agent
reviewed_by: ""
---

La forma generale del teorema di Cauchy (@thm:cint-general) afferma che l'integrale di una funzione olomorfa lungo un ciclo è $0$ quando il ciclo non avvolge alcun punto esterno alla regione. Se la funzione ha singolarità isolate nella regione, ogni singolarità aggiunge il proprio residuo, contato con l'indice del ciclo rispetto alla singolarità.

## Il teorema

::: theorem thm:res-residue-theorem (Il teorema dei residui) {lean="none: Mathlib has no residue theorem for cycles"}
Sia $U \subseteq \mathbb{C}$ aperto, sia $S = \{a_1, \dots, a_k\}$ un sottoinsieme finito di $U$, e sia $f$ olomorfa su $U \setminus S$. Sia $\Gamma$ un ciclo in $U \setminus S$ con $n(\Gamma, w) = 0$ per ogni $w \notin U$. Allora
$$ \oint_\Gamma f(z) \, dz = 2\pi i \sum_{j=1}^{k} n(\Gamma, a_j) \operatorname{Res}(f, a_j) . $$ {#eq:res-residue-theorem}
:::

::: proof
Sia $P_j(z) = \sum_{n \ge 1} c^{(j)}_{-n} (z - a_j)^{-n}$ la parte principale di $f$ in $a_j$ (@def:laur-principal-part). È una serie di potenze in $\frac{1}{z - a_j}$ che converge per ogni $z \ne a_j$. Quindi $P_j$ è olomorfa su $\mathbb{C} \setminus \{a_j\}$, e la serie converge uniformemente su ogni insieme $|z - a_j| \ge \delta$ con $\delta > 0$.

Sia $g = f - P_1 - \dots - P_k$ su $U \setminus S$. In un intorno di $a_j$, la differenza $f - P_j$ è la parte di serie di potenze della serie di Laurent di $f$, e le altre $P_i$ sono olomorfe in $a_j$. Quindi $g$ è limitata in un intorno di ogni $a_j$ e, per il teorema di Riemann sulle singolarità eliminabili (@thm:laur-riemann-removable), si estende a una funzione olomorfa su $U$. Per il @thm:cint-general, $\oint_\Gamma g \, dz = 0$.

Resta da integrare ogni $P_j$. La traccia $\Gamma^*$ è compatta e non contiene $a_j$, quindi è contenuta in un insieme $|z - a_j| \ge \delta$. Possiamo integrare la serie termine a termine (@prop:cint-uniform-limit). Per $n \ge 2$ la funzione $(z - a_j)^{-n}$ ha primitiva $\frac{(z - a_j)^{1-n}}{1 - n}$ su $\mathbb{C} \setminus \{a_j\}$, e il suo integrale lungo ogni curva chiusa è $0$ (@thm:cint-primitive-integral). Per $n = 1$ l'integrale è $2\pi i \, n(\Gamma, a_j)$ per la @def:cint-index. Quindi $\oint_\Gamma P_j \, dz = 2\pi i \, n(\Gamma, a_j) \, c^{(j)}_{-1}$, e la somma su $j$ dà l'@eq:res-residue-theorem.
:::

Chiamiamo il @thm:res-residue-theorem **teorema dei residui**. Nella maggior parte delle applicazioni $\Gamma$ è una circonferenza, il bordo di un rettangolo oppure un'altra curva chiusa che percorre una volta in senso antiorario una regione limitata $D$ con $\bar D \subseteq U$. Allora $n(\Gamma, a) = 1$ per $a \in D$ e $0$ per $a \notin \bar D$, e l'@eq:res-residue-theorem diventa
$$ \oint_\Gamma f(z) \, dz = 2\pi i \sum_{a_j \in D} \operatorname{Res}(f, a_j) . $$ {#eq:res-inside}

::: example ex:res-three-poles (Due poli interni e uno esterno)
Sia $f(z) = \frac{1}{z(z - 1)(z - 3)}$ e $\Gamma = C(0, 2)$. I poli $0$ e $1$ sono interni, mentre $3$ è esterno. Per l'@eq:res-simple-pole, $\operatorname{Res}(f, 0) = \frac{1}{(-1)(-3)} = \frac13$ e $\operatorname{Res}(f, 1) = \frac{1}{1 \cdot (-2)} = -\frac12$. Quindi $\oint_{C(0, 2)} f \, dz = 2\pi i \big( \frac13 - \frac12 \big) = -\frac{\pi i}{3}$.
:::

La formula integrale del Capitolo 4 è un caso particolare. Se $f$ è olomorfa su $U$ e $w \in U \setminus \Gamma^*$, allora $\frac{f(z)}{z - w}$ ha al più un polo semplice in $w$ con residuo $f(w)$, e l'@eq:res-residue-theorem dà $n(\Gamma, w) f(w) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(z)}{z - w} \, dz$, che è il @thm:cif-general-formula. La dimostrazione qui sopra usa il Capitolo 3 e non questa formula, quindi i due risultati non dipendono l'uno dall'altro. L'@exr:res-prove-residue-theorem fornisce una seconda dimostrazione con circonferenze piccole.

## Residui sulla sfera

::: theorem thm:res-sphere-sum (La somma di tutti i residui) {lean="none: rests on thm:res-residue-theorem"}
Sia $f$ olomorfa su $\mathbb{C}$ eccetto nei punti $a_1, \dots, a_k$. Allora
$$ \sum_{j=1}^{k} \operatorname{Res}(f, a_j) + \operatorname{Res}(f, \infty) = 0 . $$ {#eq:res-sphere-sum}
:::

::: proof
Scegli $\rho > \max_j |a_j|$. La circonferenza $C(0, \rho)$ ha indice $1$ rispetto a ogni $a_j$, e $U = \mathbb{C}$ non ha punti esterni. Per il @thm:res-residue-theorem, $\oint_{C(0, \rho)} f \, dz = 2\pi i \sum_j \operatorname{Res}(f, a_j)$. Per l'@eq:res-residue-infinity lo stesso integrale è $-2\pi i \operatorname{Res}(f, \infty)$.
:::

Sul piano esteso del Capitolo 1, il punto $\infty$ è un punto in più, e il teorema afferma che tutti i residui hanno somma $0$. Una funzione razionale $P/Q$ con $\deg Q \ge \deg P + 2$ ha residuo $0$ in $\infty$, quindi i residui nei suoi poli finiti hanno somma $0$. Per $\frac{1}{1 + z^4}$ si ottiene $-\frac14 (a_0 + a_1 + a_2 + a_3) = 0$, poiché le quattro radici di $z^4 + 1$ hanno somma $0$.

Il teorema permette inoltre di sostituire molti residui con uno solo. Considera
$$ \oint_{C(0, 2)} \frac{dz}{(z^5 - 1)(z - 3)} . $$
Le cinque radici dell'unità sono interne alla circonferenza e $3$ è esterna. Il grado del denominatore è $6$, quindi il residuo in $\infty$ è $0$. Per l'@eq:res-sphere-sum i cinque residui interni hanno somma $-\operatorname{Res}(f, 3) = -\frac{1}{3^5 - 1} = -\frac{1}{242}$, e l'integrale è $-\frac{2\pi i}{242} = -\frac{\pi i}{121}$.

I residui forniscono anche la decomposizione in fratti semplici. Sia $R = \frac{P}{Q}$ con $\deg P < \deg Q$, e siano $a_1, \dots, a_n$ gli zeri semplici di $Q$. In un intorno di $a_j$, la funzione $R(z) - \frac{\operatorname{Res}(R, a_j)}{z - a_j}$ è limitata, per la @prop:res-simple-pole. Quindi la funzione razionale
$$ D(z) = R(z) - \sum_{j=1}^{n} \frac{\operatorname{Res}(R, a_j)}{z - a_j} $$
non ha poli, ed è un polinomio. Tende a $0$ per $z \to \infty$, quindi $D = 0$. Ciò dimostra la formula
$$ \frac{P(z)}{Q(z)} = \sum_{j=1}^{n} \frac{P(a_j)}{Q'(a_j)} \cdot \frac{1}{z - a_j} , $$ {#eq:res-partial-fractions}
che è la forma complessa dei fratti semplici (@thm:partial-fractions). Ogni coefficiente richiede un solo valore da calcolare, senza risolvere alcun sistema lineare.

::: example ex:res-partial-fractions (Due decomposizioni)
Per $\frac{1}{z^2 - 1}$, i valori $\frac{1}{2a}$ in $a = \pm 1$ danno
$$ \frac{1}{z^2 - 1} = \frac12 \cdot \frac{1}{z - 1} - \frac12 \cdot \frac{1}{z + 1} . $$
Per $\frac{1}{1 + z^4}$, i residui dell'@ex:res-quartic danno $\frac{1}{1 + z^4} = -\frac14 \sum_{k=0}^{3} \frac{a_k}{z - a_k}$, con $a_k = e^{i\pi(2k+1)/4}$. Sommando i termini di $a_k$ e $\bar a_k$, si ottiene la decomposizione reale in due fattori quadratici di N1.
:::

::: check chk:res-theorem
1. Calcola $\oint_{C(0, 2)} \frac{dz}{z^2 + 1}$.
2. Calcola $\oint_{C(0, 1)} \frac{dz}{\sin z}$.
3. Trova $\operatorname{Res}(\frac{z^2}{z^3 + 1}, \infty)$ e da esso la somma dei residui di $\frac{z^2}{z^3 + 1}$ nei suoi tre poli.
:::
