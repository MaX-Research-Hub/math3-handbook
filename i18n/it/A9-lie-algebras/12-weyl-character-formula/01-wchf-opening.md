---
title: Conteggio dei pesi
source: content/A9-lie-algebras/12-weyl-character-formula/01-wchf-opening.md
source_hash: "a20541cf"
translator: agent
reviewed_by: ""
---

Quanti vettori linearmente indipendenti ha il modulo irriducibile $L(\lambda)$? Per $\mathfrak{sl}_2$ la risposta è $m + 1$ per il peso massimo $m$. Cominciamo con $\mathfrak{sl}_3$.

## Una tabella di dimensioni

Scriviamo $L(a, b)$ per il modulo irriducibile di $\mathfrak{sl}_3$ di peso massimo $a\omega_1 + b\omega_2$. Alcune dimensioni sono note dal Capitolo 11. Il modulo $L(a, 0)$ è la [[symmetric-power|potenza simmetrica]] $S^a\mathbb{C}^3$. Ha come base i monomi di grado $a$ in tre variabili, quindi la sua dimensione è $\tfrac12(a + 1)(a + 2)$. Il modulo aggiunto è $L(1, 1)$, di dimensione $8$, e nell'@ex:hwm-27 si è trovato $\dim L(2, 2) = 27$.

Questi valori sono concordi con un'unica formula, che dimostriamo nella @sec:wchf-dimension:
$$ \dim L(a, b) = \tfrac12(a + 1)(b + 1)(a + b + 2) . $$ {#eq:wchf-sl3-dimension}

| | $b = 0$ | $b = 1$ | $b = 2$ | $b = 3$ |
|---|---|---|---|---|
| $a = 0$ | $1$ | $3$ | $6$ | $10$ |
| $a = 1$ | $3$ | $8$ | $15$ | $24$ |
| $a = 2$ | $6$ | $15$ | $27$ | $42$ |
| $a = 3$ | $10$ | $24$ | $42$ | $64$ |

I tre fattori $a + 1$, $b + 1$ e $a + b + 2$ appartengono alle tre radici positive $\alpha_1$, $\alpha_2$ e $\alpha_1 + \alpha_2$. Ognuno è il valore di $\lambda + \rho$ su una coradice, dove $\rho = \omega_1 + \omega_2$. Il fattore $\tfrac12$ rende il valore in $\lambda = 0$ uguale a $1$.

## Perché il conteggio è difficile

L'insieme dei pesi di $L(\lambda)$ è noto dalla @prop:hwm-weight-set. È l'unione delle orbite dei pesi dominanti $\mu \leq \lambda$. La dimensione non è il numero di questi pesi, perché un peso può avere una molteplicità maggiore di $1$. Il modulo $L(2, 2)$ ha $19$ pesi e dimensione $27$. Qui le molteplicità sono $1$, $2$ e $3$ su tre gusci.

Per le molteplicità abbiamo finora solo una limitazione superiore. Il modulo di Verma $M(\lambda)$ si applica su tutto $L(\lambda)$, quindi
$$ \dim L(\lambda)_\mu \leq p(\lambda - \mu) $$
per il @cor:hwm-verma-dims. Per $L(2, 2)$ e $\mu = 0$ la limitazione è $p(2\alpha_1 + 2\alpha_2) = 3$, ed è raggiunta. Per $\mu = -2\alpha_1 - 2\alpha_2$ la limitazione è $5$, ma la molteplicità è $1$.

## Due domande

1. Esiste una formula prodotto come l'@eq:wchf-sl3-dimension per ogni algebra di Lie semplice?
2. Esiste una formula per la molteplicità di ogni peso?

Entrambe le risposte sono sì. Per $\mathfrak{sl}_2$ possiamo vedere l'idea. Raccogliamo i pesi di $V(m)$ in una somma di potenze di una variabile $x$, una potenza per ogni peso. È una somma geometrica:
$$ x^m + x^{m-2} + \dots + x^{-m} = \frac{x^{m+1} - x^{-(m+1)}}{x - x^{-1}} . $$ {#eq:wchf-sl2-quotient}
Il primo membro ha $m + 1$ termini, e il numeratore del secondo membro ne ha due. I due esponenti $m + 1$ e $-(m + 1)$ sono scambiati dalla riflessione di $\mathfrak{sl}_2$, e i segni $+$ e $-$ sono i suoi determinanti. In generale il numeratore ha un termine per ogni elemento di $W$. Quindi un modulo di dimensione $10^{10}$ su un'algebra con un gruppo di Weyl piccolo ha un numeratore breve.

La dimostrazione usa tre strumenti dei capitoli precedenti: la simmetria rispetto a $W$, i caratteri dei moduli di Verma e il valore dell'elemento di Casimir su un modulo di peso massimo.

::: check chk:wchf-opening
1. Usa l'@eq:wchf-sl3-dimension per trovare $\dim L(4, 0)$ e $\dim L(1, 4)$.
2. I pesi di $L(1, 1)$ sono le sei radici e $0$. Trova la molteplicità di $0$ dalla dimensione $8$.
3. Poni $m = 3$ nell'@eq:wchf-sl2-quotient e verifica per moltiplicazione.
:::
