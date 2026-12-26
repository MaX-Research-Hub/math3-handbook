---
title: Curve nel piano
source: content/N5-complex-analysis/03-cauchy-theorem/01-cint-curves.md
source_hash: "419598f9"
translator: agent
reviewed_by: ""
---

N2, Capitolo 12 integra campi vettoriali lungo ciascuna [[piecewise-smooth-curve|curva liscia a tratti]] in $\mathbb{R}^n$. In questo capitolo il piano è $\mathbb{C}$ e una curva è una funzione di variabile reale a valori complessi. Questa sezione fissa le notazioni e le operazioni sulle curve che le sezioni successive utilizzano.

## Curve come funzioni a valori complessi

Una curva in $\mathbb{C}$ è un'applicazione continua $\gamma \colon [a, b] \to \mathbb{C}$. Scriviamo $\gamma(t) = x(t) + i y(t)$ con funzioni reali $x$ e $y$, così che $\gamma$ è la curva $t \mapsto (x(t), y(t))$ di $\mathbb{R}^2$. La curva è di classe $C^1$ quando lo sono $x$ e $y$, e allora la sua derivata è
$$ \gamma'(t) = x'(t) + i y'(t) = \lim_{h \to 0} \frac{\gamma(t + h) - \gamma(t)}{h} , $$ {#eq:cint-curve-derivative}
dove $h$ è reale. È il vettore velocità di N2, scritto come numero complesso. La curva è liscia a tratti quando esiste una partizione $a = t_0 < t_1 < \dots < t_k = b$ tale che $\gamma$ è di classe $C^1$ su ogni $[t_{j-1}, t_j]$, con derivate unilaterali agli estremi (@def:piecewise-smooth-curve). È una [[closed-curve|curva chiusa]] quando $\gamma(a) = \gamma(b)$. L'immagine $\gamma([a, b])$ è la traccia di $\gamma$, che indichiamo con $\gamma^*$. Per il @thm:mcont-compact-image la traccia è un insieme compatto.

D'ora in poi una curva è liscia a tratti, salvo diversa indicazione. Le regole per le derivate di funzioni a valori complessi di variabile reale sono quelle delle funzioni reali, applicate alle parti reale e immaginaria. Vale la regola del prodotto e vale anche la regola della catena $\frac{d}{dt} F(\gamma(t)) = F'(\gamma(t)) \gamma'(t)$ per una funzione $F$ derivabile in $\gamma(t)$, con la dimostrazione di N1.

Quattro curve tornano di continuo.

- Il segmento $[z_0, z_1]$ è $\gamma(t) = z_0 + t(z_1 - z_0)$ per $0 \le t \le 1$, con $\gamma'(t) = z_1 - z_0$.
- La circonferenza $C(c, r)$ di centro $c$ e raggio $r > 0$ è $\gamma(t) = c + r e^{it}$ per $0 \le t \le 2\pi$, percorsa una volta in senso antiorario. Qui $e^{it} = \cos t + i \sin t$, e $\gamma'(t) = i r e^{it}$ per il Capitolo 2.
- Il poligono $[z_0, z_1, \dots, z_m]$ percorre i segmenti $[z_{j-1}, z_j]$ uno dopo l'altro. È chiuso quando $z_m = z_0$.
- Il bordo $\partial T$ di un triangolo $T$ con vertici $z_0, z_1, z_2$ è il poligono chiuso $[z_0, z_1, z_2, z_0]$.

Un triangolo qui è un insieme chiuso, l'inviluppo convesso dei suoi tre vertici, quindi contiene sia il suo interno sia il suo bordo. L'orientazione di $\partial T$ dipende dall'ordine dei vertici, e un cambio di ordine può invertirla.

## Curve inverse e incollate

La curva inversa di $\gamma \colon [a, b] \to \mathbb{C}$ è $-\gamma$, con $(-\gamma)(t) = \gamma(a + b - t)$. Ha la stessa traccia e la percorre in senso opposto. Se $\gamma_1$ finisce dove $\gamma_2$ comincia, la curva incollata $\gamma_1 + \gamma_2$ percorre prima $\gamma_1$ e poi $\gamma_2$, come in N2. La @fig:cint-curves mostra entrambe le operazioni.

::: figure fig:cint-curves {fig=n5-cint-curves width=1}
(a) Il segmento $\gamma_1 = [0, 2]$ e la semicirconferenza superiore di $C(1, 1)$ da $2$ a $0$, chiamata $\gamma_2$. Incollate, formano la curva chiusa $\gamma_1 + \gamma_2$, di lunghezza $2 + \pi \approx 5.142$. (b) Lo stesso arco di circonferenza e la sua inversa $-\gamma_2$, che va da $0$ a $2$ sulla stessa traccia. L'inversa è disegnata leggermente all'interno dell'arco, così si vedono entrambe.
:::

Per le curve chiuse ammettiamo anche somme formali come $\gamma_1 + \gamma_2$ quando $\gamma_1$ e $\gamma_2$ non si incontrano. I cicli della @sec:cint-general danno un significato a queste somme. Fino ad allora una somma di curve è una curva incollata.

## Riparametrizzazione

Sia $\varphi \colon [c, d] \to [a, b]$ una biiezione di classe $C^1$ con $\varphi' > 0$. Allora $\gamma \circ \varphi$ è una riparametrizzazione di $\gamma$. Percorre gli stessi punti nello stesso ordine, con un'altra velocità. Per esempio, $C(0, 1)$ è $e^{it}$ su $[0, 2\pi]$, e $e^{2\pi i s}$ su $[0, 1]$ ne è una riparametrizzazione, con $\varphi(s) = 2\pi s$. Quando $\varphi' < 0$ la curva composta percorre in senso opposto, ed è una riparametrizzazione di $-\gamma$.

La curva $e^{2it}$ su $[0, 2\pi]$ non è una riparametrizzazione di $C(0, 1)$. Percorre la circonferenza due volte, e l'indice della @sec:cint-index distingue le due curve.

## Lunghezza

La lunghezza di una curva liscia a tratti è
$$ L(\gamma) = \int_a^b |\gamma'(t)| \, dt = \sum_{j=1}^{k} \int_{t_{j-1}}^{t_j} \sqrt{x'(t)^2 + y'(t)^2} \, dt , $$ {#eq:cint-length}
la [[arc-length|lunghezza d'arco]] di N2. Il segmento $[z_0, z_1]$ ha lunghezza $|z_1 - z_0|$, e la circonferenza $C(c, r)$ ha lunghezza $\int_0^{2\pi} |i r e^{it}| \, dt = 2\pi r$. La lunghezza di un poligono è la somma delle lunghezze dei suoi segmenti.

Una riparametrizzazione non cambia la lunghezza, per la sostituzione $t = \varphi(s)$. La curva inversa ha la stessa lunghezza, e $L(\gamma_1 + \gamma_2) = L(\gamma_1) + L(\gamma_2)$.

::: check chk:cint-curves
1. Scrivi il segmento da $1$ a $i$ e la circonferenza di raggio $2$ centrata in $-1$ come funzioni di $t$, e calcola le loro derivate.
2. $\gamma(t) = e^{-it}$ su $[0, 2\pi]$ è una riparametrizzazione di $C(0, 1)$ o di $-C(0, 1)$?
3. Trova la lunghezza del bordo del triangolo con vertici $0$, $3$ e $4i$.
:::
