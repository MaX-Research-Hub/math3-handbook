---
title: "La somma di una serie geometrica infinita"
source: content/S20-sequences-and-series/11-infinite-geometric-series/01-igs-formula.md
source_hash: "2ae40cab"
translator: agent
reviewed_by: ""
---

Nel Capitolo 5 abbiamo sommato i primi $n$ termini di una progressione geometrica. Ora sommiamo tutti i termini, nel senso della @def:inf-sum. Il numero $S$ è la [[sum-of-infinite-series|somma]] di una serie se per ogni $\varepsilon > 0$ esiste un $N$ tale che $|S_n - S| < \varepsilon$ per ogni $n \ge N$, dove $S_n$ sono le [[series-partial-sum|somme parziali]].

::: definition def:igs-series (Serie geometrica infinita)
Una **serie geometrica infinita** è una [[infinite-series|serie infinita]] $a + ar + ar^2 + \dots$ i cui termini sono i termini di una progressione geometrica con primo termine $a$ e ragione $r$. Le sue somme parziali sono $S_n = a + ar + \dots + ar^{n-1}$.
:::

La serie di Zenone $\frac12 + \frac14 + \frac18 + \dots$ del @thm:inf-halves ha $a = \frac12$ e $r = \frac12$, e la sua somma è 1. Il suo scarto $1 - S_n = \frac{1}{2^n}$ si dimezza a ogni passo. La stessa idea funziona per ogni ragione compresa tra $-1$ e 1.

## La formula

::: theorem thm:igs-sum (La somma di una serie geometrica infinita)
Sia $|r| < 1$. Allora la serie $a + ar + ar^2 + \dots$ ha somma e
$$ a + ar + ar^2 + \dots = \frac{a}{1 - r}. $$
:::

::: proof
Sia $S = \frac{a}{1 - r}$. Poiché $r \ne 1$, il @thm:gsm-sum dà
$$ S_n = \frac{a(1 - r^n)}{1 - r} = S - \frac{a}{1 - r}\,r^n, \quad\text{quindi}\quad S - S_n = \frac{a}{1 - r}\,r^n. $$
Se $a = 0$, allora ogni $S_n$ vale 0, e anche $S$ vale 0. Supponiamo $a \ne 0$. Gli scarti $b_n = \frac{ar}{1 - r}\,r^{n-1}$ formano una progressione geometrica di ragione $r$. Poiché $|r| < 1$, la parte 2 del @thm:gsq-size dà, per ogni $\varepsilon > 0$, un $N$ tale che $|b_n| < \varepsilon$ per ogni $n \ge N$. Quindi $|S_n - S| < \varepsilon$ per ogni $n \ge N$, e $S$ è la somma della serie.
:::

A parole: la somma è il primo termine diviso per 1 meno la ragione. La dimostrazione dà più della somma. Dà lo scarto esatto dopo $n$ termini:
$$ S - S_n = \frac{ar^n}{1 - r}. $$
È il primo termine tralasciato, $ar^n$, diviso per $1 - r$. Se $0 < r < 1$ e $a > 0$, ogni scarto è positivo, quindi le somme parziali crescono verso $S$ senza mai superarlo. Se $r < 0$, il segno dello scarto cambia a ogni passo, quindi le somme parziali saltano da una parte all'altra di $S$. La @fig:igs-partial mostra i due casi.

::: figure fig:igs-partial {fig=s20-igs-partial width=1}
Le somme parziali da $S_1$ a $S_8$ come punti, con primo termine 1. (a) Per $r = \frac12$ salgono verso la linea tratteggiata a 2. (b) Per $r = -\frac12$ saltano sopra e sotto la linea tratteggiata a $\frac23$, e i salti diventano sempre più piccoli. (c) Per $r = -1$ sono $1, 0, 1, 0, \dots$ e non si stabilizzano.
:::

::: example ex:igs-alternate (Segni che cambiano)
Per $1 - \frac12 + \frac14 - \frac18 + \dots$ abbiamo $a = 1$ e $r = -\frac12$. La somma è $\frac{1}{1 + \frac12} = \frac23$. Le somme parziali sono $1$, $0.5$, $0.75$, $0.625$, $0.6875$, ..., e ogni scarto da $\frac23$ è la metà dello scarto precedente, con il segno opposto.
:::

## Quanti termini bastano?

La dimostrazione del @thm:gsq-size dà un $N$ senza calcolatrice. Scrivi $\frac{1}{|r|} = 1 + h$. La disuguaglianza di Bernoulli (@prop:dbl-bernoulli) dà $(1 + h)^n \ge 1 + nh$, quindi $|r|^n \le \frac{1}{1 + nh}$.

::: example ex:igs-how-many (La ragione 0.9)
Per $1 + 0.9 + 0.81 + \dots$ la somma è $\frac{1}{0.1} = 10$ e lo scarto dopo $n$ termini è $\frac{0.9^n}{0.1} = 10 \cdot 0.9^n$. Quando lo scarto è minore di $0.01$? Qui $\frac{1}{0.9} = 1 + \frac19$, quindi $h = \frac19$ e
$$ 10 \cdot 0.9^n \le \frac{10}{1 + \frac{n}{9}} = \frac{90}{9 + n}. $$
Il secondo membro è minore di $0.01$ quando $9 + n > 9000$, quindi $n = 8992$ termini bastano. Una calcolatrice mostra che $0.9^{65} \approx 0.00106$ e $0.9^{66} \approx 0.00096$, quindi bastano già 66 termini. La stima è grossolana, ma dimostra che esiste un $N$.
:::

## Quando non c'è somma

::: proposition prop:igs-no-sum (Nessuna somma per una ragione grande)
Sia $a \ne 0$ e $|r| \ge 1$. Allora la serie $a + ar + ar^2 + \dots$ è [[divergent-infinite-series|divergente]].
:::

::: proof
Ogni termine ha $|ar^{n-1}| = |a| \cdot |r|^{n-1} \ge |a|$. Quindi con $\varepsilon = |a| > 0$ nessun termine è più piccolo di $\varepsilon$ in valore assoluto, e i termini non si stabilizzano vicino a 0. Per il @thm:inf-term-test la serie non ha somma.
:::

Per $r = 1$ le somme parziali $na$ crescono senza limite. Per $r = -1$ sono $a, 0, a, 0, \dots$, come nella @prop:inf-jump e nella @fig:igs-partial (c), e saltano all'infinito.

::: pitfall pit:igs-minus-one ($1 + 2 + 4 + 8 + \dots$ è uguale a $-1$?)
Tom sostituisce $a = 1$ e $r = 2$ nella formula e ottiene $\frac{1}{1 - 2} = -1$. Una somma di numeri positivi non può essere negativa. Le somme parziali sono $2^n - 1$ e crescono senza limite. Per la @prop:igs-no-sum la serie non ha somma, e la formula del @thm:igs-sum non vale per $r = 2$.
:::

Un trucco rapido dà la formula. Se $S = a + ar + ar^2 + \dots$, allora $S = a + r(a + ar + \dots) = a + rS$, quindi $S = \frac{a}{1 - r}$. Per $r = 2$ lo stesso trucco dà $S = 1 + 2S$ e $S = -1$. L'errore sta nel primo passo: il trucco tratta $S$ come un numero, ma per $r = 2$ quel numero non esiste. Quindi prima dimostra che la somma esiste, con il @thm:igs-sum. Poi il trucco è un buon modo per ricordare la formula.

::: check chk:igs-formula
1. Calcola $6 + 2 + \frac23 + \dots$.
2. Calcola $5 - \frac54 + \frac{5}{16} - \dots$.
3. La serie $1 - 1.1 + 1.21 - \dots$ ha una somma?
4. Per $1 + \frac13 + \frac19 + \dots$, trova lo scarto $S - S_n$ e il primo $n$ per cui è minore di $0.001$.
:::
