---
title: Sicuro e veloce
source: content/C1-numerical-analysis/02-nonlinear-equations/05-nle-brent.md
source_hash: "0cea0dc9"
translator: agent
reviewed_by: ""
---

La bisezione converge sempre e guadagna una cifra binaria per passo. Il metodo di Newton e il metodo delle secanti convergono rapidamente vicino a uno zero semplice. Ma possono fallire con un punto iniziale sfavorevole: per $f(x) = x^{1/3}$ il passo di Newton è $x - 3x = -2x$, che raddoppia la distanza dallo zero a ogni passo. Un buon programma deve essere veloce quanto il metodo delle secanti vicino allo zero e non molto più lento della bisezione. Questa sezione costruisce un metodo di questo tipo.

## Interpolazione quadratica inversa

Tre punti danno più informazioni di due. Un controesempio di buon passo: far passare per i tre punti una parabola $y = Q(x)$ e risolvere $Q(x) = 0$ richiede una radice quadrata, e le radici possono essere zero, una o due. È meglio scrivere $x$ come funzione di $y$.

Siano $a, b, c$ tre punti con valori distinti $f_a, f_b, f_c$. L'**interpolazione quadratica inversa** prende il polinomio interpolatore $x = q(y)$ di grado 2 con $q(f_a) = a$, $q(f_b) = b$, $q(f_c) = c$, e il nuovo punto $q(0)$. La formula di Lagrange dà
$$ q(0) = \frac{a f_b f_c}{(f_a - f_b)(f_a - f_c)} + \frac{b f_a f_c}{(f_b - f_a)(f_b - f_c)} + \frac{c f_a f_b}{(f_c - f_a)(f_c - f_b)} . $$ {#eq:nle-iqi}
Vicino a uno zero semplice il metodo ha ordine $1.839$, la radice reale di $q^3 = q^2 + q + 1$ [@brent1973]. La @fig:nle-brent mostra un passo.

::: figure fig:nle-brent {fig=c1-nle-brent width=0.85}
Un passo di interpolazione quadratica inversa per $x^3 - 2x - 5$ attraverso i punti in $x = 1.5$, $2.5$ e $3$. La parabola coricata $x = q(y)$ (linea tratteggiata) taglia l'asse in $2.013$. La secante per i primi due punti dà $1.951$, che è $1.8$ volte più lontano dallo zero.
:::

## Il metodo di Brent

Il **metodo di Brent** mantiene tre punti: $b$, il miglior punto finora; $a$, il $b$ precedente; e $c$, con $f(b) f(c) < 0$, così che una radice sta tra $b$ e $c$. Ogni passo fa quanto segue [@brent1973, Capitolo 4].

1. Se $\lvert f(c) \rvert < \lvert f(b) \rvert$, scambia $b$ e $c$, così che $b$ sia il miglior punto.
2. Fermati se $\lvert c - b \rvert / 2 \le \tau = 4u \lvert b \rvert + t$, con una tolleranza $t$ scelta dall'utente, oppure se $f(b) = 0$.
3. Prova un passo da $b$: con l'@eq:nle-iqi attraverso $a, b, c$ se $a \ne c$, altrimenti con la secante per $a$ e $b$.
4. Accetta il punto di prova se sta nei primi $3/4$ del tratto da $b$ a $c$, e se il passo è meno della metà del passo precedente. Altrimenti prendi il punto medio tra $b$ e $c$.
5. Sposta $b$ in $a$ e il nuovo punto in $b$, con uno spostamento di almeno $\tau$; mantieni come $c$ un vecchio punto in cui $f$ ha l'altro segno.

Il passo 4 forza i passi a ridursi, e il passo 5 mantiene l'intervallo di ricerca. La funzione Go `Brent` in `brent.go` segue la procedura `zero` di Brent [@brent1971]. Su $x^3 - 2x - 5$ da $[2, 3]$ con $t = 0$ stampa il tipo di ogni passo, il nuovo punto e il suo errore, e poi il risultato:

```text
1 secant            2.0588235294117645 -3.57e-02
2 inverse quadratic 2.0956589322913497  1.11e-03
3 secant            2.094528891117347 -2.26e-05
4 secant            2.0945514674640098 -1.41e-08
5 inverse quadratic 2.094551481542327  4.44e-16
6 secant            2.0945514815423261 -4.44e-16
2.094551481542327
```

Dopo sei passi l'intervallo di ricerca contiene i due numeri in virgola mobile più vicini a $p$, e il risultato dista una unità nell'ultima cifra da $p$. Non è stato necessario alcun passo di bisezione. Brent dimostrò che il suo metodo converge sempre, e che richiede al massimo circa $N^2$ valutazioni di $f$, dove $N$ è il numero che la bisezione richiede per la stessa tolleranza [@brent1973, Capitolo 4]. La dimostrazione usa i passi ridotti del passo 4; vedi l'@exr:nle-brent-guarantee. Su funzioni facili il metodo è veloce quanto il metodo delle secanti, e la @fig:nle-orders lo colloca tra i metodi superlineari.

Su $(x - 10^{-3})^{1/3}$ su $[-1, 7]$ con $t = 10^{-12}$, dove il metodo di Newton fallisce, il metodo di Brent richiede 31 passi e la bisezione 43. Un test Go verifica che il metodo di Brent non richieda mai più di tre volte il numero di passi della bisezione su questa funzione.

::: pitfall pit:nle-no-bracket
Il metodo di Brent richiede un cambio di segno. Non può trovare la radice doppia di $(x - 1)^2$, e su un intervallo $[a, b]$ con un numero dispari di radici ne trova una, senza che tu possa scegliere quale.
:::

::: check chk:nle-brent
1. Calcola $q(0)$ dell'@eq:nle-iqi per i punti $x = 0, 1, 2$ con i valori $-1, 1, 5$.
2. Perché il metodo di Brent mantiene il punto $c$ anche quando $a$ e $b$ sono più vicini allo zero?
3. Quando il passo 3 passa dall'interpolazione quadratica inversa al passo della secante?
:::
