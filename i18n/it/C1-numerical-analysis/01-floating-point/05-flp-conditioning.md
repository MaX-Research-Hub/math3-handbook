---
title: Condizionamento
source: content/C1-numerical-analysis/01-floating-point/05-flp-conditioning.md
source_hash: "013a71ef"
translator: agent
reviewed_by: ""
---

Calcola $f(x) = x - 1$ in $x = 1.000001$. Il dato memorizzato ha un errore assoluto vicino a $10^{-16}$, la sottrazione è esatta per il @lem:flp-sterbenz, e il risultato $10^{-6}$ conserva questo errore, con un errore relativo vicino a $10^{-10}$. Nessun metodo può fare di meglio: il valore esatto di $f$ sul dato memorizzato ha già questo errore. Questa sezione misura come un problema amplifica le variazioni dei suoi dati.

## Il numero di condizionamento relativo

::: definition def:flp-condition-number (Numero di condizionamento relativo)
Sia $f$ una funzione reale definita vicino a $x \ne 0$ con $f(x) \ne 0$. Il **numero di condizionamento relativo** di $f$ in $x$ è
$$ \kappa_f(x) = \lim_{\varepsilon \to 0} \ \sup_{0 < \lvert \Delta x \rvert \le \varepsilon \lvert x \rvert} \frac{\lvert f(x + \Delta x) - f(x) \rvert / \lvert f(x) \rvert}{\lvert \Delta x \rvert / \lvert x \rvert} . $$ {#eq:flp-kappa}
Per un problema con dati $x \in \mathbb{R}^n$ e risultato $f(x) \in \mathbb{R}^m$, la stessa formula con le norme al posto dei valori assoluti definisce $\kappa_f(x)$.
:::

::: lean def:flp-condition-number
:::

È il fattore massimo con cui una piccola variazione relativa dei dati può crescere nel risultato. Un problema è ben condizionato in $x$ se $\kappa_f(x)$ è piccolo e mal condizionato se è grande, in rapporto alla precisione: con $\kappa = 10^{8}$ la doppia precisione lascia circa 8 cifre esatte, mentre la precisione singola non ne lascia nessuna.

::: proposition prop:flp-kappa-derivative (Il numero di condizionamento di una funzione derivabile)
Se $f$ è derivabile in $x \ne 0$ e $f(x) \ne 0$, allora
$$ \kappa_f(x) = \Bigl\lvert \frac{x f'(x)}{f(x)} \Bigr\rvert . $$ {#eq:flp-kappa-derivative}
:::

::: proof
Scrivi $f(x + \Delta x) - f(x) = f'(x) \Delta x + r(\Delta x) \Delta x$ con $r(\Delta x) \to 0$ per $\Delta x \to 0$. Allora il rapporto nell'@eq:flp-kappa è
$$ \frac{\lvert f'(x) + r(\Delta x) \rvert \, \lvert \Delta x \rvert / \lvert f(x) \rvert}{\lvert \Delta x \rvert / \lvert x \rvert} = \Bigl\lvert \frac{x}{f(x)} \Bigr\rvert \, \lvert f'(x) + r(\Delta x) \rvert . $$
Per $\varepsilon \to 0$ l'estremo superiore su $0 < \lvert \Delta x \rvert \le \varepsilon \lvert x \rvert$ tende a $\lvert x f'(x)/f(x) \rvert$.
:::

::: lean prop:flp-kappa-derivative
:::

::: example ex:flp-kappa-examples (Numeri di condizionamento di funzioni semplici)
- Per $f(x) = x - 1$, $\kappa_f(x) = \lvert x/(x - 1) \rvert$, che vale $10^{6}$ in $x = 1.000001$, come nell'esempio iniziale.
- Per $f(x) = \sqrt{x}$, $\kappa_f(x) = 1/2$ per ogni $x > 0$: una radice quadrata dimezza gli errori relativi.
- Per $f(x) = e^{x}$, $\kappa_f(x) = \lvert x \rvert$, quindi $e^{700}$ ha $\kappa = 700$.
- Per $b \mapsto A^{-1} b$, il [[condition-number|numero di condizionamento]] $\kappa(A) = \lVert A \rVert \lVert A^{-1} \rVert$ di A1 (@def:condition-number) limita il fattore dell'@eq:flp-kappa per tutti i $b$ insieme (@thm:man-perturbation).
:::

Un caso contrario: $f(x) = (1 - \cos x)/x^2$ della @sec:flp-cancellation ha $f'(x) \approx -x/12$, quindi $\kappa_f(x) \approx x^2/6$, che è piccolissimo. I valori sbagliati della @fig:flp-cancellation venivano da una cattiva formula, non dal problema.

## Gli zeri di un polinomio

Sia $r$ uno zero semplice di $p(x) = \sum_{k = 0}^{n} a_k x^k$. Per piccoli $\Delta a_k$ il polinomio $p(x) + \Delta a_k x^k$ ha uno zero $r + \Delta r$ vicino a $r$ (@exr:flp-root-condition), e $0 \approx p'(r) \Delta r + \Delta a_k r^k$, quindi
$$ \Delta r \approx - \frac{\Delta a_k \, r^{k}}{p'(r)} , \qquad \kappa = \Bigl\lvert \frac{a_k r^{k - 1}}{p'(r)} \Bigr\rvert , $$ {#eq:flp-root-shift}
dove $\kappa$ è il numero di condizionamento relativo dello zero come funzione di $a_k$. Vicino a uno zero doppio $p'(r) \approx 0$, e una variazione $\Delta a_k$ sposta lo zero di circa $\sqrt{\lvert \Delta a_k \rvert}$. Quindi nessuna formula aiuta quando $b^2 \approx 4ac$.

Negli anni cinquanta J. Wilkinson scoprì che zeri molto distanti tra loro possono essere anch'essi mal condizionati [@wilkinson1959]. Il suo polinomio è
$$ w(x) = (x - 1)(x - 2) \cdots (x - 20) = x^{20} - 210 x^{19} + 20615 x^{18} - \dots + 20! , $$ {#eq:flp-wilkinson}
con zeri ben separati $1, 2, \dots, 20$. Cambia il coefficiente $-210$ di $-2^{-23}$, una variazione relativa di $5.7 \cdot 10^{-10}$. Per l'@eq:flp-root-shift lo zero $r$ si sposta di circa $2^{-23} r^{19}/w'(r)$. Per $r = 5$ questo vale $-7.2 \cdot 10^{-8}$. Per $r = 16$ vale $287$, con $\kappa = 3.2 \cdot 10^{10}$, molto più di quanto una stima del primo ordine possa descrivere: gli zeri lasciano la retta reale, come mostra la @fig:flp-wilkinson.

::: figure fig:flp-wilkinson {fig=c1-flp-wilkinson width=0.95}
Gli zeri del polinomio di Wilkinson $w(x) = (x - 1) \cdots (x - 20)$ dopo che il coefficiente $-210$ di $x^{19}$ viene cambiato di $-2^{-23}$, nel piano complesso. I punti vuoti sono gli zeri $1, \dots, 20$ di $w$. Dieci zeri restano reali, da $1$ a $8.917$ e $20.847$. Gli altri dieci formano cinque coppie complesse; la coppia $16.73 \pm 2.81 i$ è quella che si è allontanata di più dalla retta reale. Gli zeri sono stati calcolati con 80 cifre decimali.
:::

Cinque coefficienti di $w$ non stanno in doppia precisione, e arrotondarli sposta lo zero 14 in $14.00055$. Quindi nessun programma che memorizza questi coefficienti può trovare tutti gli zeri con più di quattro cifre corrette: i coefficienti sono un pessimo modo di descrivere gli zeri. Il Capitolo 2 riprende il condizionamento di uno zero.

::: pitfall pit:flp-blame-algorithm
Non dare la colpa all'algoritmo per un problema mal condizionato. Se $\kappa_f(x) = 10^{12}$, l'arrotondamento dei dati produce un errore vicino a $10^{-4}$, qualunque sia il metodo. Calcola prima il numero di condizionamento, poi giudica il metodo.
:::

::: check chk:flp-conditioning
1. Trova $\kappa_f(x)$ per $f(x) = 1/x$ e per $f(x) = \sin x$ in $x = \pi$ in doppia precisione, dove $\operatorname{fl}(\pi) \ne \pi$.
2. Per quali $x$ la funzione $f(x) = x - 1$ è mal condizionata?
3. Usa l'@eq:flp-root-shift per stimare la variazione dello zero $20$ di $w$ quando $a_{19}$ varia come qui sopra.
:::
