---
title: Riepilogo
source: content/C1-numerical-analysis/12-stiffness/summary.md
source_hash: "36b9cc89"
translator: agent
reviewed_by: ""
---

- *Rigidità.* Un problema è rigido quando è la stabilità, non l'accuratezza, a limitare il passo di un metodo esplicito, tanto che un metodo implicito lo risolve con molto meno lavoro. La sua jacobiana ha autovalori con parti reali negative e grandi in modulo accanto a quelli lenti, come nel problema di Robertson @eq:stf-robertson.
- *Funzione di stabilità.* Sull'equazione di prova $y' = \lambda y$ (@def:stf-test-equation) un metodo di Runge-Kutta dà $y_1 = R(z) y_0$ con $z = h \lambda$ (@def:stf-stability-function). $R$ è un polinomio per i metodi espliciti e una funzione razionale per quelli impliciti (@thm:stf-stability-function). Per un sistema lineare diagonalizzabile il metodo è stabile quando ogni $h \lambda_k$ appartiene alla regione (@prop:stf-linear-system).
- *Regioni.* La regione di stabilità assoluta $\mathcal{S}$ è l'insieme dei valori di $z$ per i quali le soluzioni dell'equazione di prova restano limitate (@def:stf-region). Per un metodo a più passi il suo bordo è contenuto nel luogo di frontiera (@prop:stf-boundary-locus). Le regioni di Adams sono piccole e limitate, mentre le regioni dei BDF sono l'esterno di un insieme limitato.
- *A-stabilità.* Un metodo è A-stabile quando la sua regione contiene il semipiano sinistro (@def:stf-a-stable), è L-stabile quando inoltre $R(\infty) = 0$ (@def:stf-l-stable) ed è A($\alpha$)-stabile quando la regione contiene un settore attorno all'asse negativo (@def:stf-a-alpha). I metodi espliciti hanno regioni limitate e non sono mai A-stabili (@thm:stf-explicit-not-a-stable). Per una $R$ razionale senza poli nel semipiano sinistro è l'asse immaginario a decidere (@prop:stf-maximum-principle).
- *Seconda barriera.* Un metodo lineare a più passi A-stabile ha ordine al più 2 e, di ordine 2, ha costante d'errore $C \le -\frac{1}{12}$, con uguaglianza per il metodo dei trapezi (@thm:stf-second-barrier). Le stelle d'ordine offrono una seconda lettura di questo risultato.
- *Metodi di Runge-Kutta impliciti.* I metodi di collocazione hanno funzione di stabilità $N/D$ e ordine $s + r$ quando $M$ è ortogonale ai polinomi di grado inferiore a $r$ (@def:stf-collocation, @thm:stf-collocation-order). I metodi di Gauss hanno ordine $2 s$ e sono A-stabili (@thm:stf-gauss-a-stable), e i metodi di Radau IIA hanno ordine $2 s - 1$ e sono L-stabili (@prop:stf-radau-l-stable). Ogni passo risolve un sistema di dimensione $s n$ con un il metodo di Newton semplificato.
- *Pratica.* Sul problema di Robertson Radau IIA di ordine 5 richiede 23 passi, BDF2 393 passi e la coppia esplicita di Dormand-Prince 36140 passi. I codici per problemi rigidi usano metodi BDF con cambio di ordine, oppure metodi di Runge-Kutta impliciti come Radau IIA.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $R(z)$ | la funzione di stabilità di un metodo, il fattore con $y_1 = R(z) y_0$ nell'equazione di prova $y' = \lambda y$, $z = h\lambda$ | @sec:stf-regions |
| $\mathcal{S}$ | la regione di stabilità assoluta di un metodo, l'insieme dei valori di $z$ in $\mathbb{C}$ per i quali le sue soluzioni di $y' = \lambda y$ con $h \lambda = z$ restano limitate | @sec:stf-regions |
