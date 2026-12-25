---
title: Conteggio dei passi
source: content/F5-computability/14-time/01-pnp-time.md
source_hash: "5a4b202c"
translator: agent
reviewed_by: ""
---

Il tempo di un'esecuzione è il suo numero di passi (@def:turm-configuration), misurato come funzione della lunghezza dell'ingresso.

::: definition def:pnp-time (Tempo)
1. Sia $M$ una macchina di Turing, a un nastro o a più nastri (@def:turm-machine, @def:turm-multitape), che si ferma su ogni parola sul suo alfabeto di ingresso $\Sigma$. Il tempo $t_M(w)$ di $M$ su $w$ è il numero di passi della sua esecuzione su $w$. La **complessità temporale** di $M$ è la funzione
$$ t_M(n) = \max \{ t_M(w) : w \in \Sigma^*, \ |w| = n \} . $$
2. Un programma a registri con aritmetica ha le istruzioni della @def:rgm-program e altre quattro: $\mathrm{add}(i, j, k)$ pone $R_i$ uguale a $R_j + R_k$, $\mathrm{sub}(i, j, k)$ uguale a $R_j \mathbin{\dot -} R_k$, $\mathrm{half}(i, j)$ uguale a $\lfloor R_j / 2 \rfloor$ e $\mathrm{mul}(i, j, k)$ uguale a $R_j R_k$. Il *costo unitario* di un'esecuzione è il numero di istruzioni che essa esegue, escluso $\mathrm{halt}$. Il suo *costo logaritmico* conta per ciascuna di queste istruzioni $1$ più la lunghezza binaria $\ell(R)$ di ciascun argomento a registro, contati con ripetizione e prima dell'istruzione, dove $\ell(0) = 0$ e $\ell(x) = \lfloor \log_2 x \rfloor + 1$ per $x \ge 1$.
:::

::: lean def:pnp-time
:::

La complessità temporale riguarda il caso peggiore. Succ della @prop:turm-binary-successor aggiunge $1$ a un numero in binario. Richiede $2n + 2$ passi su ogni parola di lunghezza $n$ diversa da $1^n$, e $2n + 3$ su $1^n$, anche per $n = 0$, quindi $t_{\mathrm{Succ}}(n) = 2n + 3$. La macchina Pal della @prop:turm-palindromes richiede $(n + 1)(n + 2)/2 + 1$ passi su ogni palindromo di lunghezza $n$ e meno sugli altri, quindi questo è $t_{\mathrm{Pal}}(n)$. `TestWorst` verifica entrambi per $n \le 10$.

Un numero $x$ ha lunghezza $x$ in unario e $\ell(x)$ in binario, quindi i $7xy$ passi del programma di moltiplicazione della @sec:rgm-computable sono esponenziali in binario. D'ora in poi i numeri sono in binario.

::: algorithm alg:pnp-steps (Conteggio dei passi)
Ingressi: una macchina di Turing $M$ e una lunghezza $n$.

1. Per ogni parola $w$ di lunghezza $n$ su $\{ 0, 1 \}$: esegui $M$ su $w$ e conta i suoi passi.
2. Restituisci il conteggio massimo, che è $t_M(n)$.
:::

La @fig:pnp-steps mette a confronto tre macchine per i palindromi su $0^n$, con $n \le 64$. Pal ha un nastro, Pal2 della @sec:turm-variants ne ha due e richiede $3n + 4$ passi, e la terza simula Pal2 su un solo nastro (@thm:turm-multitape).

::: figure fig:pnp-steps {fig=f5-pnp-steps width=1.0}
I passi di tre macchine per i palindromi su $0^n$, $n = 1, 2, 4, \dots, 64$, su assi logaritmici, con le rette tratteggiate $n$ e $n^2$. Pal2 con due nastri segue una retta di pendenza $1$. Pal e la simulazione di Pal2 su un nastro seguono rette di pendenza $2$.
:::

::: check chk:pnp-time
1. Quanto vale $t_{\mathrm{Pal}}(4)$ e quali parole di lunghezza $4$ lo raggiungono?
2. Una macchina richiede $x + 1$ passi sulla scrittura binaria di $x$. Qual è la sua complessità temporale come funzione della lunghezza $n$ dell'ingresso?
3. Qual è il costo logaritmico di $\mathrm{mul}(1, 1, 1)$ quando $R_1 = 12$?
:::
