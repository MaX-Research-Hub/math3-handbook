---
title: "Il modello va bene?"
source: content/S24-precalculus/11-fitting-models/05-fit-residuals.md
source_hash: "5dc94bb0"
translator: agent
reviewed_by: ""
---

I dati reali non stanno mai esattamente su una curva. Dopo aver scelto un modello, ci chiediamo quanto si adatta bene, e se lo si può usare al di fuori dei dati.

## Residui

::: definition def:fit-residual (Residuo)
Sia $y = f(x)$ un modello e sia $(x_i, y_i)$ un punto dei dati. Il *residuo* del punto è il valore misurato meno il valore del modello:
$$ r_i = y_i - f(x_i). $$
:::

Per una [[trend-line|retta di tendenza]] questo è l'errore di un punto di cui parla S14. Il residuo è positivo quando il punto sta sopra il grafico del modello, e negativo quando sta sotto. Un grafico dei residui $r_i$ in funzione degli $x_i$ si chiama grafico dei residui. Mostra quello che il modello non coglie, su una scala abbastanza grande da vederlo.

Un buon modello lascia residui piccoli e senza regolarità: i segni si alternano come a caso. Una regolarità nei residui significa che il modello ha la forma sbagliata.

## Una retta a mano

::: example ex:fit-line-stopping (Una retta per gli spazi di arresto)
Supponiamo di non esserci accorti della curva negli spazi di arresto dell'@ex:fit-stopping e di aver tracciato una retta con il metodo dei due gruppi (@prop:trd-groups). La metà sinistra ha come punto delle medie $\left(40, \frac{64}{3}\right)$, e la metà destra ha $\left(100, \frac{244}{3}\right)$. La retta per questi due punti ha pendenza $\frac{180/3}{60} = 1$, quindi è
$$ d = v - \tfrac{56}{3}. $$
Passa per il punto delle medie $\left(70, \frac{154}{3}\right)$ di tutti e sei i punti, quindi per la @prop:trd-means i suoi residui hanno somma 0. Sono
$$ \tfrac{20}{3}, \quad -\tfrac{4}{3}, \quad -\tfrac{16}{3}, \quad -\tfrac{16}{3}, \quad -\tfrac{4}{3}, \quad \tfrac{20}{3}. $$
Non sono piccoli e hanno un andamento chiaro: positivi alle estremità e negativi in mezzo.
:::

La @fig:fit-residuals mostra la retta e il suo grafico dei residui. La U nei residui è la curva che la retta non ha colto.

::: figure fig:fit-residuals {fig=s24-fit-residuals width=0.9}
(a) La retta dei due gruppi per gli spazi di arresto, con un segmento verticale da ogni punto alla retta. (b) Il grafico dei residui. I residui formano una U, quindi i dati si curvano rispetto alla retta.
:::

La U non è un caso. Quando i dati stanno su una parabola, i residui di ogni retta stanno anch'essi su una parabola.

::: proposition prop:fit-u-shape (Una retta per dati su una parabola)
Siano i dati sulla parabola $y = ax^2 + bx + c$ con $a > 0$, e sia $y = mx + k$ una qualsiasi retta. Allora i residui sono i valori della funzione di secondo grado $r(x) = ax^2 + (b - m)x + (c - k)$. I loro segni cambiano al massimo due volte lungo la tabella. Se cambiano due volte, i residui sono positivi a entrambe le estremità e negativi in mezzo.
:::

::: proof
Il residuo in $x_i$ è $ax_i^2 + bx_i + c - (mx_i + k) = r(x_i)$. La funzione di secondo grado $r$ ha al massimo due zeri. Tra due zeri consecutivi, e all'esterno di essi, $r$ non cambia segno, poiché il suo grafico è una parabola, senza salti. Quindi al crescere di $x_i$, il segno di $r(x_i)$ cambia al massimo due volte. Poiché $a > 0$, il valore $r(x)$ è positivo per ogni $x$ abbastanza a sinistra o a destra. Quindi se ci sono due cambi di segno, i segni sono $+, -, +$.
:::

Quindi un grafico dei residui a forma di U, o di una U capovolta quando $a < 0$, dice: prova un modello quadratico, o uno esponenziale. Rappresenta di nuovo i dati come nella @sec:fit-ratios o nella @sec:fit-power-laws, e guarda se si allineano.

## Residui su scala logaritmica

Nel grafico di $\log(T - 20)$ per il caffè dell'@ex:fit-cooling, i residui sono al massimo di $0.003$ e i loro segni si alternano. Su scala logaritmica un residuo ha un significato proprio.

::: proposition prop:fit-log-residual (Un residuo logaritmico è un fattore)
Un modello dica che $\log y \approx \ell(x)$, e un punto abbia residuo $\rho = \log y_i - \ell(x_i)$. Allora
$$ y_i = 10^{\rho} \cdot 10^{\ell(x_i)}. $$
Quindi il valore misurato è $10^{\rho}$ volte il valore del modello. Un residuo di $0.01$ significa un valore circa il $2.3$ per cento sopra il modello, e un residuo di $-0.01$ significa circa il $2.3$ per cento sotto.
:::

::: proof
$y_i = 10^{\log y_i} = 10^{\ell(x_i) + \rho} = 10^{\rho} \cdot 10^{\ell(x_i)}$ per le proprietà delle potenze. Inoltre $10^{0.01} \approx 1.023$, mentre $10^{-0.01} \approx 0.977$.
:::

Quindi su un grafico semilogaritmico o bilogaritmico, residui uguali significano percentuali uguali, non quantità uguali.

## Extrapolazione

Usare un modello all'interno dell'intervallo dei dati si chiama interpolazione. Usarlo fuori da quell'intervallo è extrapolazione, ed è un rischio. I dati non dicono nulla su ciò che accade fuori dal loro intervallo.

Il modello esponenziale $P = 3.929 \cdot 1.346^n$ dell'@ex:fit-census si adatta ai censimenti dal 1790 al 1860 con errori entro il 2 per cento. Per gli anni successivi dà:

| Anno | 1870 | 1900 | 1950 | 2000 |
|---|---|---|---|---|
| Modello, in milioni | 42.3 | 103.2 | 456 | 2015 |
| Censimento, in milioni | 38.6 | 76.2 | 151.3 | 281.4 |

La @fig:fit-extrapolate mostra come il modello e i censimenti si allontanano. La guerra di secessione, dal 1861 al 1865, rallentò la crescita, e in seguito il tasso di natalità diminuì. La crescita del 35 per cento per decennio non durò.

::: figure fig:fit-extrapolate {fig=s24-fit-extrapolate width=0.85}
Il modello esponenziale adattato ai censimenti dal 1790 al 1860 (punti pieni) e i censimenti dal 1870 al 1950 (punti vuoti). Fuori dall'intervallo dei dati il modello si discosta dalle rilevazioni.
:::

::: pitfall pit:fit-extrapolate (Un buon adattamento non è una legge)
Un modello che si adatta bene ai suoi dati può comunque fallire al di fuori di essi. Prima di estrapolare, chiediti se c'è una legge dietro il modello. Il modello demografico non aveva una legge alle spalle, solo un'abitudine a crescere, e dopo 40 anni non valeva più. La legge di Keplero $T = a^{3/2}$ fu trovata a partire da sei pianeti, eppure per Urano dà $84.06$ anni, contro i $84.01$ misurati, e per Nettuno $164.9$ anni, contro i $164.8$ misurati. Più tardi Newton la spiegò con la gravità. Una legge trovata dai dati merita fiducia quando continua a funzionare su nuovi dati.
:::

## Il metodo dei minimi quadrati

Due persone che tracciano una retta a occhio disegnano due rette diverse. Per mettersi d'accordo serve una regola che dica quale retta è la migliore. La regola usata dal 1800 circa è rendere la somma dei quadrati dei residui,
$$ S = r_1^2 + r_2^2 + \dots + r_n^2, $$
la più piccola possibile. Adrien-Marie Legendre pubblicò questo metodo dei minimi quadrati nel 1805 [@legendre1805], e Carl Friedrich Gauss lo pubblicò nel 1809 in un libro sulle orbite dei pianeti [@gauss1809]. Con i quadrati ogni residuo conta come positivo, e gli scarti grandi pesano più di quelli piccoli. Il caso più semplice mostra già come funziona il metodo.

::: proposition prop:fit-mean-best (La media è la costante migliore)
Siano $y_1, \dots, y_n$ numeri di [[mean|media]] $q$. Per un numero $c$, sia
$$ S(c) = (y_1 - c)^2 + (y_2 - c)^2 + \dots + (y_n - c)^2. $$
Allora $S(c) = S(q) + n(q - c)^2$. Quindi $S(c)$ è minima in $c = q$, e solo lì.
:::

::: proof
Scriviamo $y_i - c = (y_i - q) + (q - c)$. Elevando al quadrato si ottiene
$$ (y_i - c)^2 = (y_i - q)^2 + 2(q - c)(y_i - q) + (q - c)^2. $$
Sommiamo queste espressioni per $i = 1, \dots, n$. I primi termini danno $S(q)$, e gli ultimi termini danno $n(q - c)^2$. I termini centrali danno $2(q - c)\left((y_1 + \dots + y_n) - nq\right) = 0$, poiché $y_1 + \dots + y_n = nq$. Quindi $S(c) = S(q) + n(q - c)^2$. L'ultimo termine è almeno 0, ed è 0 solo quando $c = q$.
:::

::: corollary cor:fit-through-mean (La retta migliore passa per il punto delle medie)
Siano $(x_1, y_1), \dots, (x_n, y_n)$ punti con punto delle medie $(p, q)$, e sia fissata una pendenza $m$. Tra le rette $y = mx + k$ con questa pendenza, la somma dei quadrati dei residui è minima per la retta che passa per $(p, q)$.
:::

::: proof
I residui della retta sono $z_i - k$ con $z_i = y_i - mx_i$. I numeri $z_i$ hanno media $q - mp$. Per la @prop:fit-mean-best la somma dei quadrati di $z_i - k$ è minima per $k = q - mp$, cioè quando $q = mp + k$ e la retta passa per $(p, q)$.
:::

Quindi la retta migliore passa per il punto delle medie, come la retta dei due gruppi. Resta da scegliere la pendenza. I libri di statistica la trovano con lo stesso tipo di algebra. Per gli spazi di arresto la pendenza migliore è 1, come per la retta dei due gruppi, e anche la retta migliore lascia una U.

::: check chk:fit-residuals
1. Il modello è $y = 2x + 1$, e i dati sono $(1, 3.4)$, $(2, 4.8)$ e $(3, 7.3)$. Trova i residui.
2. I residui di una retta, in ordine di $x$, hanno i segni $+, +, -, -, -, +, +$. Che cosa ti dicono, e che cosa proveresti dopo?
3. Su un grafico semilogaritmico un punto ha residuo $-0.02$. Di quale percentuale, all'incirca, il valore misurato è inferiore al modello?
4. Trova il numero $c$ che rende $(2 - c)^2 + (5 - c)^2 + (8 - c)^2 + (9 - c)^2$ la più piccola possibile, e il valore minimo.
:::
