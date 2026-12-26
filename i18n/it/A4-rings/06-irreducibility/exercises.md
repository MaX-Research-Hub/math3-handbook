---
title: Esercizi
source: content/A4-rings/06-irreducibility/exercises.md
source_hash: "e7a066aa"
translator: agent
reviewed_by: ""
---

::: exercise exr:irrt-cubic {level=1}
Sia $f = x^3 - 2x + 7$.

1. Elenca i candidati a radice razionale e dimostra che nessuno di essi è una radice. Concludi che $f$ è irriducibile su $\mathbb{Q}$.
2. Dimostra di nuovo che $f$ è irriducibile, per riduzione modulo 5.
3. Dimostra che $f$ ha una radice modulo 2 e modulo 3, quindi questi primi non aiutano.
:::

::: exercise exr:irrt-eisenstein-check {level=1}
Dimostra che $3x^5 + 15x + 10$ è un polinomio di Eisenstein in 5. Spiega perché non lo è in 2 né in 3. È irriducibile in $\mathbb{Z}[x]$?
:::

::: exercise exr:irrt-f2-quartic {level=1}
Su $\mathbb{F}_2$:

1. dimostra che $x^4 + x + 1$ è irriducibile;
2. scomponi $x^4 + x^2 + 1$;
3. scomponi $x^4 + x^3 + x + 1$.
:::

::: exercise exr:irrt-x4-plus-1-q {level=2}
Dimostra che $x^4 + 1$ è irriducibile su $\mathbb{Q}$ senza usare il criterio di Eisenstein. Dimostra che non ha radici razionali. Poi supponi $x^4 + 1 = (x^2 + ax + b)(x^2 + cx + d)$ con $a, b, c, d$ interi, confronta i coefficienti e giungi a una contraddizione. Perché puoi assumere coefficienti interi?
:::

::: exercise exr:irrt-artin-schreier-root {level=2}
Sia $p$ un primo e $a \in \mathbb{F}_p$ con $a \neq 0$. Dimostra che $x^p - x - a$ non ha radici in $\mathbb{F}_p$. Concludi che $x^2 + x + 1$ è irriducibile su $\mathbb{F}_2$ e $x^3 - x - 1$ su $\mathbb{F}_3$.
:::

::: exercise exr:irrt-cubics-f3 {level=2}
Elenca i polinomi di terzo grado monici irriducibili su $\mathbb{F}_3$, cercando le radici. Verifica che ce ne sono $N_3(3) = 8$. Per la @prop:irrt-frobenius-product il loro prodotto è $(x^{27} - x)/(x^3 - x)$. Verifica che i gradi coincidono.
:::

::: exercise exr:irrt-quintic {level=2 compute=true}
Sia $f = x^5 - 5x + 12$.

1. Dimostra che $f$ non ha radici razionali.
2. Dimostra che $f$ non è un polinomio di Eisenstein in nessun primo.
3. Riduci $f$ modulo 3 e scomponi il risultato. Spiega perché il primo 3 non dimostra l'irriducibilità.
4. Usa la funzione `FactorDegrees` del pacchetto per dimostrare che $f$ è irriducibile modulo 7, e concludi che $f$ è irriducibile su $\mathbb{Q}$.
:::

::: exercise exr:irrt-phi9 {level=2}
Sia $\Phi_9(x) = x^6 + x^3 + 1 = \Phi_3(x^3)$.

1. Calcola $\Phi_9(x + 1)$ e dimostra che è un polinomio di Eisenstein in 3.
2. Dimostra che $\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$ per ogni primo $p$ e $k \geq 1$, e che $\Phi_{p^k}(x + 1) \equiv x^{\varphi(p^k)}$ modulo $p$.
3. Dimostra che $\Phi_{p^k}(1) = p$ e concludi che $\Phi_{p^k}$ è irriducibile su $\mathbb{Q}$.
:::

::: exercise exr:irrt-non-monic-mod-p {level=2}
1. Dimostra che $5x^3 + 8x^2 + 3x + 15$ è irriducibile su $\mathbb{Q}$, per riduzione modulo 2.
2. Il polinomio $3x^2 + 7x + 2$ è riducibile. Scomponilo, riducilo modulo 3 e spiega perché il @thm:irrt-mod-p non si applica.
3. Sia $f$ primitivo e supponi che $p$ divida il coefficiente direttore di $f$ e che $\overline{f}$ sia irriducibile di grado $\deg f - 1$. Dimostra che $f$ è irriducibile oppure ha un fattore di grado 1.
:::

::: exercise exr:irrt-degree-patterns {level=2}
Un polinomio monico $f$ di grado 7 in $\mathbb{Z}[x]$ ha i gradi dei fattori $3, 4$ modulo 2, i gradi $1, 6$ modulo 3 e i gradi $1, 2, 4$ modulo 5.

1. Dimostra che $f$ è irriducibile.
2. Quali gradi può avere un fattore di $f$ se conosci solo i dati modulo 2 e modulo 5?
3. Indica i gradi dei fattori di un polinomio monico di grado 4 rispetto a due primi che insieme dimostrano l'irriducibilità, anche se nessun primo da solo lo dimostra.
:::

::: exercise exr:irrt-eisenstein-domain {level=3}
Sia $R$ un dominio a fattorizzazione unica con campo delle frazioni $K$, e sia $\pi$ un elemento primo di $R$.

1. Enuncia il criterio di Eisenstein per $f = a_n x^n + \dots + a_0$ in $R[x]$ rispetto a $\pi$, e dimostralo. Usa il dominio $R/(\pi)$ al posto di $\mathbb{F}_p$.
2. Sia $F$ un campo. Dimostra che $x^n - y$ è irriducibile in $F[x, y] = (F[y])[x]$ per ogni $n \geq 1$.
3. Dimostra che $x^2 + y^2 - 1$ è irriducibile in $\mathbb{Q}[x, y]$. Usa l'elemento primo $y - 1$ di $\mathbb{Q}[y]$.
:::

::: exercise exr:irrt-count-formula {level=3}
La funzione di Möbius è $\mu(1) = 1$, $\mu(d) = (-1)^k$ quando $d$ è un prodotto di $k$ primi distinti, e $\mu(d) = 0$ altrimenti. L'inversione di Möbius dice: se $g(n) = \sum_{d \mid n} h(d)$ per ogni $n \geq 1$, allora $h(n) = \sum_{d \mid n} \mu(d) g(n/d)$.

1. Dimostra che $N_p(n) = \frac{1}{n} \sum_{d \mid n} \mu(d) p^{n/d}$.
2. Calcola $N_2(12)$ e $N_3(6)$ con la formula.
3. Deduci che $\sum_{d \mid n} \mu(d) p^{n/d}$ è divisibile per $n$ per ogni primo $p$. Che cosa dice questo quando $n$ è primo?
:::

::: exercise exr:irrt-biquadratic {level=3}
Sia $f = x^4 - 10x^2 + 1$, il polinomio che ha come radice $\sqrt 2 + \sqrt 3$.

1. Dimostra che $f$ è irriducibile su $\mathbb{Q}$. Escludi prima le radici razionali, poi i fattori $(x^2 + ax + b)(x^2 + cx + d)$ su $\mathbb{Z}$.
2. Dimostra che $f = (x^2 - 1)^2 - 8x^2 = (x^2 + 1)^2 - 12x^2 = (x^2 - 5)^2 - 24$.
3. Dimostra che $f$ è riducibile modulo ogni primo. Usa il @lem:irrt-squares per i numeri $2$, $3$ e $6$.
:::

::: exercise exr:irrt-artin-schreier {level=3}
Sia $p$ un primo, $a \neq 0$ in $\mathbb{F}_p$, e $f = x^p - x - a$.

1. Sia $\alpha$ una radice di $f$ in un campo $K$ che contiene $\mathbb{F}_p$ (@cor:rquo-root-exists). Dimostra che $\alpha + c$ è una radice per ogni $c \in \mathbb{F}_p$, e che $f = \prod_{c \in \mathbb{F}_p} (x - \alpha - c)$ in $K[x]$.
2. Supponi $f = gh$ in $\mathbb{F}_p[x]$ con $g$ monico di grado $k$, $1 \leq k < p$. Considera il coefficiente di $x^{k-1}$ in $g$ e dimostra che $\alpha \in \mathbb{F}_p$.
3. Concludi con l'@exr:irrt-artin-schreier-root che $f$ è irriducibile su $\mathbb{F}_p$. Quindi $x^5 - x - 1$ è irriducibile modulo 5.
:::

::: exercise exr:irrt-schonemann {level=4 source=schonemann1846}
Schönemann trovò il criterio quattro anni prima di Eisenstein, in uno studio sulle congruenze modulo potenze di primi.

1. Sia $f \in \mathbb{Z}[x]$ monico di grado $n$ con $f = (x - a)^n + pF$, dove $\deg F < n$ e $p \nmid F(a)$. Dimostra che $f(x + a)$ è un polinomio di Eisenstein in $p$. Viceversa, dimostra che ogni polinomio monico di Eisenstein ha questa forma con $a = 0$.
2. Dimostra la forma generale di Schönemann. Sia $f \in \mathbb{Z}[x]$ monico e sia $\varphi \in \mathbb{Z}[x]$ monico con $\overline{\varphi}$ irriducibile modulo $p$. Supponi $f = \varphi^n + pF$, dove $\overline{\varphi}$ non divide $\overline{F}$. Allora $f$ è irriducibile su $\mathbb{Q}$. Scrivi un fattore come $g = \varphi^s + pG$.
3. Applica il punto 2 a $f = (x^2 + 1)^2 + 3x$ con $p = 3$.
:::

::: exercise exr:irrt-lemniscate {level=4 source=eisenstein1850}
Eisenstein enunciò il suo criterio sia per gli interi gaussiani $\mathbb{Z}[i]$ sia per $\mathbb{Z}$, poiché gli serviva per le equazioni che dividono la lemniscata in archi uguali. Usa il risultato dell'@exr:irrt-eisenstein-domain, e il fatto che $\mathbb{Z}[i]$ è un dominio a fattorizzazione unica (Capitolo 4).

1. Dimostra che $x^n - (2 + i)$ è irriducibile su $\mathbb{Q}(i)$ per ogni $n \geq 1$.
2. Dimostra che $x^4 + 1$ è riducibile su $\mathbb{Z}[i]$. Poi verifica che il polinomio traslato $x^4 + 4x^3 + 6x^2 + 4x + 2$ non è un polinomio di Eisenstein rispetto al primo gaussiano $1 + i$, benché lo sia rispetto a $2$ su $\mathbb{Z}$.
3. Dimostra che $x^2 - 3$ è irriducibile su $\mathbb{Q}(i)$, con un ragionamento alla Eisenstein rispetto a un primo gaussiano.
:::

::: exercise exr:irrt-count-compute {level=2 compute=true}
1. Usa `CountIrreducible` e `GaussCount` per calcolare $N_2(n)$ con $n \leq 16$ e $N_3(n)$ con $n \leq 9$. Le due funzioni coincidono?
2. Per ogni caso, calcola $n N_p(n) / p^n$ e confrontalo con le limitazioni del @cor:irrt-exists.
3. Come cresce il tempo di esecuzione di `CountIrreducible` con $n$? Stima il tempo per $N_2(24)$.
:::

## Parliamone

- La riduzione modulo $p$ trasforma una questione sull'anello infinito $\mathbb{Z}[x]$ in una questione finita. Discuti con un amico altri casi in cui un problema su $\mathbb{Z}$ viene risolto lavorando modulo un primo.
- Il criterio di Eisenstein sembra un trucco. Dopo la dimostrazione per riduzione, spiega a un amico perché è naturale, e che cosa dice a riguardo la @fig:irrt-eisenstein-newton.
- Il polinomio $x^4 + 1$ si scompone modulo ogni primo, ma non su $\mathbb{Q}$. Discuti che cosa dice questo sui limiti del calcolo modulo un primo e come l'algoritmo di scomposizione di Zassenhaus se ne occupa.
- Un piccolo progetto: calcola i gradi dei fattori di $x^5 - x - 1$, $x^5 - 5x + 12$ e $x^4 + 1$ modulo i primi fino a 1000, e conta quante volte si verifica ciascuno schema. Cerca una regola nelle frequenze.
