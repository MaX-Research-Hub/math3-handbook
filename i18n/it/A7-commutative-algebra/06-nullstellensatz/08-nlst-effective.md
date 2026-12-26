---
title: Forme efficaci
source: content/A7-commutative-algebra/06-nullstellensatz/08-nlst-effective.md
source_hash: "e7c93190"
translator: agent
reviewed_by: ""
---

Per calcolare un certificato $1 = g_1 f_1 + \dots + g_m f_m$ ci serve una limitazione per i gradi dei $g_i$.

## L'algebra lineare con un grado massimo

Fissato $N$, cerchiamo i $g_i$ di grado totale al più $N$. Il numero di monomi di grado al più $N$ in $n$ variabili è $\binom{n + N}{n}$. Quindi ci sono $m\binom{n + N}{n}$ coefficienti incogniti, e l'@eq:nlst-certificate è un'equazione lineare per ogni monomio.

L'eliminazione di Gauss dà la stessa risposta su $k$ e su $\overline{k}$. Quindi il più piccolo $N$ che va bene non cambia quando si sostituisce $k$ con $\overline{k}$. Questo dimostra di nuovo il punto 3 del @cor:nlst-any-field.

Se si conosce in anticipo una limitazione $N$, un sistema lineare decide se i polinomi hanno uno zero comune su $\overline{k}$.

## Due limitazioni

Siano $f_1, \dots, f_m \in k[x_1, \dots, x_n]$ di grado totale al più $d$ e senza zeri comuni in $\overline{k}^n$. Nel 1926 Hermann dimostrò che esiste un certificato con
$$ \deg(g_i f_i) \leq 2 (2d)^{2^{n-1}} \quad \text{per ogni } i $$ {#eq:nlst-hermann}
[@hermann1926]. La limitazione è doppiamente esponenziale in $n$. Kollár dimostrò nel 1988 che per $n \geq 2$ esiste sempre un certificato con
$$ \deg(g_i f_i) \leq \max(3, d)^n $$ {#eq:nlst-kollar}
[@kollar1988]. Le enunciamo entrambe come fa l'introduzione di [@krickpardosombra2001], senza dimostrarle. Per $n = 3$ e $d = 3$ la prima vale $2 \cdot 6^4 = 2592$, mentre la seconda vale $27$.

La limitazione di Kollár richiede $n \geq 2$. Su $\mathbb{Q}$ ogni certificato $1 = g_1 x^4 + g_2 (x - 1)^4$ ha $\deg(g_1 x^4) \geq 7$. Infatti la derivata mostra che $(x - 1)^3$ divide $4g_1 + x g_1'$, che non è zero, quindi $\deg g_1 \geq 3$.

## Un sistema che richiede gradi grandi

Nessuna limitazione può essere molto migliore di quella di Kollár. Per due variabili possiamo dimostrarlo a mano.

::: example ex:nlst-degree (Un certificato di grado $d^2$)
Sia $d \geq 2$, e sia
$$ f_1 = x^d , \qquad f_2 = 1 - x y^{d-1} $$
in $k[x, y]$, per ogni campo $k$. Uno zero comune avrebbe $x = 0$, e allora $f_2 = 1$. Quindi non ne esistono. Con $u = x y^{d-1}$ si ha $1 = u^d + (1 - u)(1 + u + \dots + u^{d-1})$, che è il certificato
$$ 1 = y^{d(d-1)} \cdot f_1 + (1 + u + \dots + u^{d-1}) \cdot f_2 . $$
Qui $\deg g_1 = \deg g_2 = d(d-1)$, e $\deg(g_1 f_1) = d^2$.

Nessun certificato ha un grado minore per $g_1$. Sia $1 = g_1 f_1 + g_2 f_2$, e sostituiamo $x = t^{d-1}$ e $y = 1/t$ con una variabile $t$. Allora $x y^{d-1} = 1$, quindi $f_2$ diventa $0$, e
$$ g_1(t^{d-1}, 1/t) \cdot t^{d(d-1)} = 1 . $$
Quindi il termine $t^{-d(d-1)}$ compare in $g_1(t^{d-1}, 1/t)$. Un monomio $x^i y^j$ diventa $t^{(d-1)i - j}$. Quindi qualche monomio di $g_1$ ha $(d - 1)i - j = -d(d-1)$, da cui $j \geq d(d-1)$. Questo dimostra che $\deg g_1 \geq d^2 - d$ e $\deg(g_1 f_1) \geq d^2$. Per $d \geq 3$ questo è esattamente il valore della limitazione di Kollár.
:::

I punti $(t^{d-1}, 1/t)$ percorrono la curva $f_2 = 0$, e $f_1 = t^{d(d-1)}$ vi tende a $0$ quando $t$ tende a $0$. Quindi le due curve si incontrano solo all'infinito, e $g_1$ deve crescere abbastanza velocemente per compensare il valore piccolo di $f_1$. In $n$ variabili la stessa idea dà sistemi di grado $d$ che richiedono $\deg(g_1 f_1) \geq d^n$, come nell'@exr:nlst-degree-three per $n = 3$. Esempi di questo tipo sono dovuti a Masser e Philippon, come riporta [@krickpardosombra2001].

I test in `examples/A7/nullstellensatz` confermano questo. Per $d = 2$ non esiste un certificato con $N = 1$, e ce n'è uno con $N = 2$. Per $d = 3$ il più piccolo $N$ è $6$.

La ricerca con un grado massimo è lenta. Il Capitolo 13 calcola certificati con una base di Gröbner di $(f_1, \dots, f_m)$, che contiene una costante non nulla esattamente quando l'ideale è tutto l'anello. Con il @lem:nlst-rabinowitsch una base di Gröbner decide anche se un polinomio appartiene al radicale di un ideale.

La @fig:nlst-map mostra come i risultati del capitolo dipendono l'uno dall'altro.

::: figure fig:nlst-map {fig=a7-nlst-map width=0.95}
I risultati principali del capitolo. Una freccia da una casella a un'altra significa che il primo risultato viene usato per dimostrare il secondo. È evidenziato il lemma di Zariski, che serve a tutti i risultati della seconda e della terza colonna. La normalizzazione di Noether è dimostrata senza di esso.
:::

::: check chk:nlst-effective
1. Quanti coefficienti incogniti ha la ricerca di un certificato per $m = 2$, $n = 2$ e $N = 6$?
2. Scrivi il certificato dell'@ex:nlst-degree per $d = 2$ e verificalo.
3. Siano $f_1, f_2 \in \mathbb{Q}[x]$ polinomi non costanti in una variabile senza radici complesse comuni. Mostra con la divisione con resto che esiste un certificato con $\deg g_1 < \deg f_2$ e $\deg g_2 < \deg f_1$.
:::
