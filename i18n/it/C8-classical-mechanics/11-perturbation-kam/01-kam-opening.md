---
title: Vicino a un sistema integrabile
source: content/C8-classical-mechanics/11-perturbation-kam/01-kam-opening.md
source_hash: "6e44e9bd"
translator: agent
reviewed_by: ""
---

Pochi sistemi naturali sono integrabili. Molti però sono vicini a uno che lo è. I pianeti si disturbano un poco a vicenda, e un orologio oscilla su un supporto che trema. Questo capitolo si chiede che cosa fa una piccola modifica ai tori del Capitolo 10.

## Il problema

Sia $T^n \times D$ un insieme di variabili azione-angolo come nel @thm:larn-action-angle, con gli angoli $\varphi$ e le azioni $I \in D \subseteq \mathbb{R}^n$. Studiamo la funzione hamiltoniana
$$ H(\varphi, I) = H_0(I) + \varepsilon H_1(\varphi, I) , \qquad 0 < \varepsilon \ll 1 , $$ {#eq:kam-perturbed}
dove $H_0$ e $H_1$ sono lisce. La funzione $H_0$ è la parte integrabile, e $\varepsilon H_1$ è la perturbazione. Con l'applicazione delle frequenze $\nu(I) = \partial H_0/\partial I$ della @def:larn-frequency-map, le equazioni di Hamilton sono
$$ \varphi' = \nu(I) + \varepsilon\frac{\partial H_1}{\partial I} , \qquad I' = -\varepsilon\frac{\partial H_1}{\partial\varphi} . $$ {#eq:kam-equations}
Per $\varepsilon = 0$ le azioni sono costanti, e ogni toro $I = \text{const}$ è invariante. Per $\varepsilon > 0$ le azioni si muovono, ma lentamente. Se $\lvert\partial H_1/\partial\varphi\rvert \le C$, allora
$$ \lvert I(t) - I(0)\rvert \le C\varepsilon t . $$ {#eq:kam-trivial}
Questa stima dice che non succede nulla per tempi corti rispetto a $1/\varepsilon$. Al tempo $1/\varepsilon$ permette un cambiamento dell'ordine di $1$. Quindi ci sono due domande.

1. Che cosa fanno le azioni fino al tempo $1/\varepsilon$? Le medie rispondono a questa domanda, nella @sec:kam-averaging e nella @sec:kam-adiabatic.
2. Che cosa fanno per ogni tempo? Il teorema KAM risponde a questa domanda per la maggior parte dei tori, nella @sec:kam-theorem.

## Due modelli

::: example ex:kam-planets (I pianeti)
Due pianeti con masse $\varepsilon m_1$ e $\varepsilon m_2$ orbitano attorno a un sole di massa $1$. Se i pianeti non interagissero tra loro, ognuno si muoverebbe su un'ellisse kepleriana. Questo dà $H_0$, nelle variabili di Delaunay della @prop:hjac-delaunay. La forza tra i pianeti è minore della forza del sole di un fattore $\varepsilon$. Per Giove questo fattore è circa $1/1000$. Il modello ha una difficoltà: per la @prop:hjac-delaunay l'energia di un'ellisse kepleriana dipende da $\Lambda$, ma non dalle altre due azioni. Quindi $H_0$ è degenere.
:::

::: example ex:kam-extended (Una forza periodica)
Sia $H(q, p, t)$ periodica in $t$ di periodo $2\pi$. Aggiungi un angolo $s$ e un momento $P$, e poni
$$ \hat H(q, s, p, P) = H(q, p, s) + P . $$ {#eq:kam-extended}
Le equazioni di Hamilton danno $s' = 1$, e per $s(0) = 0$ le equazioni di $q$ e $p$ sono quelle di partenza. Quindi un grado di libertà con una forza periodica è un sistema con due gradi di libertà che non dipende dal tempo. La forza scuote il pendolo nella Sezione 11.2, e dà dei colpi al rotore nella Sezione 11.6.
:::

## Perché le serie di potenze non funzionano

La prima idea è scrivere la soluzione come serie di potenze in $\varepsilon$. L'esempio seguente mostra che questa idea può essere corretta e inutile allo stesso tempo.

::: example ex:kam-secular (Un termine secolare)
L'oscillatore $x'' + (1 + \varepsilon)^2x = 0$ con $x(0) = 1$ e $x'(0) = 0$ ha la soluzione
$$ x(t) = \cos\bigl( (1 + \varepsilon)t \bigr) = \cos t - \varepsilon t\sin t - \tfrac12\varepsilon^2t^2\cos t + \cdots $$ {#eq:kam-secular}
La serie converge per ogni $t$ e $\varepsilon$. Ma la soluzione è limitata, e le somme parziali dopo la prima non lo sono. Per $t = \pi/\varepsilon$ i primi due termini possono avere modulo $\pi$. Il fattore $t$ nasce da un piccolo errore nella frequenza.
:::

Un termine che cresce con $t$ in questo modo è detto secolare. Il rimedio è correggere la frequenza insieme alla soluzione, come si fa nella @sec:kam-small-divisors. Con due o più frequenze compare una seconda difficoltà. La serie ha allora denominatori $\langle z, \nu\rangle$ con $z \in \mathbb{Z}^n$. Sono $0$ in un [[resonant-torus|toro risonante]], e per un $H_0$ non degenere i tori risonanti sono densi per la @prop:larn-resonant-dense. Quindi, su ogni insieme aperto di azioni, alcuni termini sono infiniti, a meno che i loro numeratori si annullino.

::: check chk:kam-opening
1. Risolvi l'@eq:kam-equations per $H_0 = \nu I$, $H_1 = \cos\varphi$ e $n = 1$. L'@eq:kam-trivial è una buona stima per $t$ grande?
2. Risolvile per $H_0 = I_1$, $H_1 = \cos\varphi_2$ e $n = 2$. Che cosa dice ora l'@eq:kam-trivial?
3. Quanti termini dell'@eq:kam-secular bastano per un errore inferiore a $10^{-3}$ per $t = 1/\varepsilon$?
:::
