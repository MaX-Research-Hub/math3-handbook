---
title: Trasformate che non sono funzioni
source: content/N8-fourier-analysis/08-tempered-distributions/01-tdis-examples.md
source_hash: "7a4fb8cb"
translator: agent
reviewed_by: ""
---

La funzione costante $1$ su $\mathbb{R}$ non ha una trasformata data da un integrale. Gli integrali troncati
$$ \int_{-R}^{R} e^{-2\pi i x \xi} \, dx = \frac{\sin 2\pi R \xi}{\pi \xi} $$
non hanno limite per $R \to \infty$, per nessun $\xi$. Per $\xi \ne 0$ oscillano, e per $\xi = 0$ valgono $2R$. Cerchiamo la trasformata di $1$ in un altro modo.

## La costante 1

Smorza la costante con una gaussiana. Per il @thm:ftr-gaussian la funzione $e^{-\pi \delta x^2}$ ha trasformata $G_\delta(\xi) = \delta^{-1/2} e^{-\pi \xi^2 / \delta}$. Per $\delta \to 0$, la funzione tende a $1$, mentre $G_\delta(\xi) \to 0$ per $\xi \ne 0$ e $G_\delta(0) \to \infty$. Quindi le trasformate non hanno un limite che sia una funzione utile. I loro integrali contro una funzione fissa hanno invece un limite. Sia $\varphi \in \mathcal{S}(\mathbb{R})$. La sostituzione $\xi = \sqrt\delta \, t$ e la convergenza dominata (@thm:mct-dominated) danno
$$ \int G_\delta(\xi) \, \varphi(\xi) \, d\xi = \int e^{-\pi t^2} \varphi(\sqrt\delta \, t) \, dt \to \varphi(0) . $$ {#eq:tdis-gauss-limit}
Per $\varphi(\xi) = e^{-\pi \xi^2}$ l'integrale vale $(1 + \delta)^{-1/2}$. È $0.7071$, $0.8944$ e $0.9701$ per $\delta = 1, \frac14, \frac1{16}$, e il limite è $\varphi(0) = 1$.

Quindi la trasformata di $1$ dovrebbe essere la regola che manda $\varphi$ in $\varphi(0)$. Questa regola non è una funzione, ma è un funzionale lineare: prende una funzione $\varphi$ e restituisce un numero. N7, *Analisi funzionale*, la chiama delta di Dirac $\delta$ in $0$.

C'è un secondo modo di arrivare alla stessa regola. La formula di moltiplicazione (@thm:ftr-multiplication) dice che $\int \hat f \, \varphi = \int f \, \hat \varphi$ per $f$ e $\varphi$ integrabili. Il secondo membro ha un senso per $f = 1$ e $\varphi \in \mathcal{S}(\mathbb{R})$. Per la formula di inversione (@thm:ftr-inversion) si ha
$$ \int 1 \cdot \hat \varphi(x) \, dx = \varphi(0) . $$ {#eq:tdis-one}
Questa formula dice quanto deve valere «$\int \hat 1 \, \varphi$», senza bisogno di scegliere un limite.

## Un'onda e un seno

Sia $a \in \mathbb{R}$ e $f(x) = e^{2\pi i a x}$. Anche qui l'inversione dà $\int e^{2\pi i a x} \, \hat \varphi(x) \, dx = \varphi(a)$. Quindi la trasformata dell'onda pura di frequenza $a$ dovrebbe essere la delta in $a$. Tutta l'onda è concentrata su una sola frequenza.

Sia $f(x) = \frac{\sin x}{x}$. Questa funzione non è integrabile, ma appartiene a $L^2(\mathbb{R})$, quindi il Capitolo 6 le assegna una trasformata. Sia $s(x) = \frac{\sin \pi x}{\pi x}$, con $\mathcal{F} s = \mathbf{1}_{[-1/2, 1/2]}$ per la Sezione 6.3. Poiché $f(x) = s(x/\pi)$, la regola per le dilatazioni dà
$$ \mathcal{F} f(\xi) = \pi \, \mathcal{F} s(\pi \xi) = \pi \, \mathbf{1}_{[-1/(2\pi), \, 1/(2\pi)]}(\xi) . $$
Questa trasformata soddisfa la stessa formula. Il teorema di Plancherel (@thm:plch-plancherel) dà $\int (\mathcal{F} f) \varphi = \int f \hat \varphi$ per ogni $f \in L^2(\mathbb{R})$ e $\varphi \in \mathcal{S}(\mathbb{R})$. Lo dimostra la Sezione 8.4. Quindi un'unica formula copre $L^1$, $L^2$ e gli esempi che non hanno trasformata in questi spazi.

## Il piano

Gli esempi suggeriscono tre passi.

1. Sostituisci la funzione $f$ con il funzionale $\varphi \mapsto \int f \varphi$ su $\mathcal{S}(\mathbb{R}^n)$. Ogni funzione a crescita polinomiale definisce un funzionale di questo tipo, e lo stesso vale per le delta.
2. Definisci la trasformata di un funzionale $T$ ponendo $\hat T(\varphi) = T(\hat \varphi)$. Questo ha senso perché $\hat \varphi$ è di nuovo in $\mathcal{S}(\mathbb{R}^n)$.
3. Porta i teoremi dei Capitoli 5 e 6 dalle funzioni test ai funzionali.

Il passo 2 è il motivo per cui si introduce lo spazio di Schwartz. La trasformata di una funzione test a supporto compatto non ha mai supporto compatto, a meno che la funzione non sia $0$. Quindi i funzionali su $C_c^\infty(\mathbb{R}^n)$, le distribuzioni di N7 (@def:lcvx-distribution), sono troppi per il passo 2. Dobbiamo prendere quelli che si estendono a $\mathcal{S}(\mathbb{R}^n)$.

::: check chk:tdis-examples
1. Quale numero assegna la formula $\int \hat f \, \varphi = \int f \, \hat \varphi$ a $f = 1$ e $\varphi(x) = e^{-\pi (x - 1)^2}$?
2. Quale funzionale dovrebbe essere la trasformata di $f(x) = \cos 2\pi x$?
3. Perché $\int e^x \, \hat \varphi(x) \, dx$ non è definito per ogni $\varphi \in \mathcal{S}(\mathbb{R})$?
:::
