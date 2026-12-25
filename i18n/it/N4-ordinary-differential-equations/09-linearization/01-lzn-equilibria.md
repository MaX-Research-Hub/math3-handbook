---
title: Equilibri di sistemi
source: content/N4-ordinary-differential-equations/09-linearization/01-lzn-equilibria.md
source_hash: "e1da7791"
translator: agent
reviewed_by: ""
---

In questo capitolo $W \subseteq \mathbb{R}^n$ è aperto e $\mathbf{f} : W \to \mathbb{R}^n$ è di classe $C^1$. Il sistema è
$$ \mathbf{x}' = \mathbf{f}(\mathbf{x}) , $$ {#eq:lzn-system}
e $\varphi_t$ è il suo flusso (@def:exu-flow). Un punto $\mathbf{p} \in W$ con $\mathbf{f}(\mathbf{p}) = \mathbf{0}$ è un equilibrio, come nella @def:foe-equilibrium per $n = 1$. La funzione costante $\mathbf{x}(t) = \mathbf{p}$ è allora una soluzione per ogni $t$, quindi $\varphi_t(\mathbf{p}) = \mathbf{p}$ per ogni $t$, e l'insieme $\{\mathbf{p}\}$ è invariante (@def:exu-invariant). Trovare gli equilibri significa risolvere $n$ equazioni in $n$ incognite, ed è un problema di algebra. La domanda di questo capitolo è che cosa fanno le soluzioni vicino a un equilibrio. Prima guardiamo quattro sistemi che vengono dalla meccanica, dall'ecologia e dall'epidemiologia.

## Il pendolo

::: example ex:lzn-pendulum (Il pendolo smorzato)
Un pendolo con angolo $x_1$ rispetto alla posizione più bassa, velocità angolare $x_2$ e attrito proporzionale alla velocità soddisfa
$$ x_1' = x_2 , \qquad x_2' = -\sin x_1 - c \, x_2 $$ {#eq:lzn-pendulum}
con una costante $c \ge 0$, in unità in cui la lunghezza e la gravità danno il fattore $1$. Gli equilibri sono i punti con $x_2 = 0$ e $\sin x_1 = 0$, cioè $(k\pi, 0)$ per interi $k$. Per $k$ pari il pendolo pende verso il basso, per $k$ dispari è in verticale.
:::

L'angolo è definito solo modulo $2\pi$, quindi $(0, 0)$ e $(2\pi, 0)$ sono la stessa posizione. Nel piano sono punti diversi, e così si tiene il conto dei giri. La @fig:lzn-opening mostra le orbite per $c = \frac12$. Gli equilibri con $k$ pari attraggono i loro vicini, quelli con $k$ dispari respingono tutte le orbite tranne due. Senza attrito, $c = 0$, l'energia $E = \frac12 x_2^2 - \cos x_1$ è un primo integrale (@def:exu-first-integral, @ex:exu-pendulum-energy), e le orbite vicino a $(0, 0)$ sono curve chiuse. Con $c > 0$ l'energia decresce: $E' = x_2 x_2' + \sin x_1 \, x_1' = -c \, x_2^2$.

## Due specie

Siano $x$ e $y$ le dimensioni di due popolazioni, misurate in unità opportune. Ciascuna cresce in proporzione alla propria dimensione quando l'altra è assente, e il tasso dipende da entrambe le dimensioni. Due modelli di questo tipo sono classici.

::: example ex:lzn-predator-prey (Predatore e preda)
Nel sistema di Lotka e Volterra
$$ x' = x (1 - y) , \qquad y' = y (x - 1) , $$
la preda $x$ cresce senza predatori, e i predatori $y$ muoiono senza prede. Gli incontri, contati dal prodotto $x y$, riducono la preda e nutrono i predatori. Gli equilibri risolvono $x (1 - y) = 0$ e $y (x - 1) = 0$. O $x = 0$, e allora $y = 0$, oppure $y = 1$, e allora $x = 1$. Ci sono quindi due equilibri: $(0, 0)$, dove entrambi sono assenti, e $(1, 1)$, dove coesistono. Il Capitolo 11 studia questo sistema nell'intero quadrante.
:::

::: example ex:lzn-competition (Due specie in competizione)
Due specie che competono per una risorsa seguono
$$ x' = x (3 - x - 2y) , \qquad y' = y (2 - x - y) . $$ {#eq:lzn-competition}
Senza l'altra specie, $x$ cresce in modo logistico fino a $3$ e $y$ fino a $2$. Ciascuna specie riduce il tasso di crescita dell'altra. Gli equilibri risolvono $x = 0$ oppure $x + 2y = 3$, insieme a $y = 0$ oppure $x + y = 2$. Si ottengono quattro punti: $(0, 0)$, $(3, 0)$, $(0, 2)$ e la soluzione $(1, 1)$ di $x + 2y = 3$, $x + y = 2$.
:::

La @fig:lzn-competition mostra le orbite nel quadrante chiuso, che è invariante, poiché lo sono gli assi. Quasi ogni orbita termina in $(3, 0)$ oppure in $(0, 2)$, quindi una specie scompare. Quale dipende dal punto di partenza. Una curva per $(1, 1)$ separa i due esiti, e le orbite su di essa tendono a $(1, 1)$. La @sec:lzn-stable-manifold mostra che questa curva è la varietà stabile del punto di sella $(1, 1)$.

::: figure fig:lzn-competition {fig=n4-lzn-competition width=0.62}
Le specie in competizione @eq:lzn-competition nel quadrante $0 \le x \le 3.6$, $0 \le y \le 2.5$. I cerchi vuoti sono il nodo instabile $(0, 0)$ e il punto di sella $(1, 1)$, e i punti sono i nodi stabili $(3, 0)$ e $(0, 2)$. Le orbite che tendono alla sella (in colore) separano le orbite che terminano in $(3, 0)$ da quelle che terminano in $(0, 2)$. Le orbite che lasciano la sella (linea spessa) terminano nei due nodi.
:::

## Un'epidemia

In un'epidemia la popolazione si divide in suscettibili, infetti e rimossi, con frazioni $S$, $I$ e $R$ e $S + I + R = 1$. Una persona infetta incontra altre persone con un tasso fisso e infetta un suscettibile con una probabilità fissa. Questo produce nuove infezioni al tasso $\beta S I$. Gli infetti guariscono o muoiono al tasso $\gamma I$. Il **modello SIR** è il sistema
$$ S' = -\beta S I , \qquad I' = \beta S I - \gamma I , \qquad R' = \gamma I $$ {#eq:lzn-sir}
con costanti $\beta, \gamma > 0$. W. O. Kermack e A. G. McKendrick lo ricavarono nel 1927 [@kermack1927]. La somma $S + I + R$ è costante, quindi $R = 1 - S - I$, e le prime due equazioni formano un sistema piano per $(S, I)$ nel triangolo $S, I \ge 0$, $S + I \le 1$.

::: example ex:lzn-sir (La soglia di un'epidemia)
Gli equilibri del sistema piano sono i punti con $I = 0$: se non ci sono infetti, nulla cambia. Quindi ogni punto del segmento $\{ (S, 0) : 0 \le S \le 1 \}$ è un equilibrio, e questi equilibri non sono isolati. Sia $\rho = \gamma / \beta$. Poiché $I' = \beta I (S - \rho)$, il numero degli infetti cresce esattamente quando $S > \rho$. Quindi un'epidemia può iniziare solo se la frazione di suscettibili supera la soglia $\rho$. Su un'orbita con $I > 0$,
$$ \frac{dI}{dS} = \frac{\beta S I - \gamma I}{-\beta S I} = -1 + \frac{\rho}{S} , $$
quindi $I + S - \rho \ln S$ è un primo integrale per $S > 0$. Con $\beta = 0.3$ e $\gamma = 0.1$, quindi $\rho = \frac13$, e con condizione iniziale $S = 0.99$, $I = 0.01$, la frazione di infetti raggiunge il suo massimo dove $S = \rho$, con valore
$$ I_{\max} = 1 - \rho \ln 0.99 - \rho + \rho \ln \rho = 0.3038 . $$
L'epidemia termina sulla retta degli equilibri al valore $S_\infty$ con $S_\infty - \rho \ln S_\infty = 1 - \rho \ln 0.99$, cioè $S_\infty = 0.0588$. Quindi circa il $94\%$ della popolazione si infetta prima o poi. La @fig:lzn-sir mostra questa soluzione e alcune altre.
:::

::: figure fig:lzn-sir {fig=n4-lzn-sir width=1.0}
Il modello SIR @eq:lzn-sir con $\beta = 0.3$ e $\gamma = 0.1$. A sinistra: $S$, $I$ e $R$ in funzione di $t$ da $S = 0.99$, $I = 0.01$. La frazione di infetti raggiunge il massimo $0.3038$ vicino a $t = 26.6$. A destra: orbite nel piano di $S$ e $I$. Ciascuna cresce mentre $S > \gamma/\beta = \frac13$ (linea tratteggiata), raggiunge il massimo su quella retta e termina sull'asse $I = 0$, che consiste di equilibri.
:::

Gli esempi mostrano le domande. Un equilibrio attrae le soluzioni vicine, e con quale rapidità? Quali soluzioni vi tendono quando non le attrae tutte? Una piccola modifica del sistema cambia le risposte? La sezione successiva linearizza il campo nell'equilibrio, e trasforma queste domande in domande su una matrice.

::: check chk:lzn-equilibria
1. Trova gli equilibri di $x' = y$, $y' = x - x^3$.
2. Per il pendolo @eq:lzn-pendulum con $c = 0$, verifica che $E = \frac12 x_2^2 - \cos x_1$ è costante lungo le soluzioni.
3. Nel modello SIR con $\beta = 0.5$ e $\gamma = 0.2$, per quali valori di $S$ cresce $I$?
:::
