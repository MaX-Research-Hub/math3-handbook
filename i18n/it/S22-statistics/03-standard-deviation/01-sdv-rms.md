---
title: "La media quadratica"
source: content/S22-statistics/03-standard-deviation/01-sdv-rms.md
source_hash: "a2609640"
translator: agent
reviewed_by: ""
---

Di quanto si allontanano i valori di una lista dalla loro media? Ogni valore $x_i$ ha il suo [[deviation-from-mean|scarto]] $x_i - \bar{x}$. Vogliamo un solo numero che rappresenti la grandezza tipica degli scarti. La loro media non serve, perché la somma degli scarti è sempre 0 (@prop:dst-deviations): gli scarti positivi e quelli negativi si compensano.

## La grandezza dei numeri

Ci sono due modi naturali di evitare che i segni si compensino. Possiamo prendere i valori assoluti, oppure elevare al quadrato. La media dei valori assoluti è facile da capire. I quadrati portano a un numero con proprietà algebriche migliori, ed è quello che si usa nel resto della statistica.

::: definition def:sdv-rms (Media quadratica)
La **media quadratica** dei numeri $a_1, \ldots, a_n$ è la radice della media dei loro quadrati:
$$ \sqrt{\frac{1}{n} \sum_{i=1}^{n} a_i^2} . $$
:::

L'ordine dei passi conta. Prima si eleva ogni numero al quadrato, poi si calcola la media dei quadrati, infine si prende la radice quadrata di quella media. La radice annulla l'elevamento al quadrato, così il risultato ha le stesse unità di misura dei numeri.

::: example ex:sdv-rms (Gli scarti di una piccola lista)
La lista 1, 2, 4, 7, 11 ha media 5 e scarti $-4$, $-3$, $-1$, 2 e 6. I loro quadrati sono 16, 9, 1, 4 e 36. La media dei quadrati è $\frac{66}{5} = 13.2$, quindi la media quadratica degli scarti è $\sqrt{13.2} \approx 3.63$. La media dei valori assoluti è $\frac{4 + 3 + 1 + 2 + 6}{5} = 3.2$.
:::

La @fig:sdv-squares rappresenta ogni scarto come un quadrato. L'area media è 13.2, e il lato di un quadrato con questa area è 3.63.

::: figure fig:sdv-squares {fig=s22-sdv-squares width=1}
Gli scarti $-4$, $-3$, $-1$, 2 e 6 della lista 1, 2, 4, 7, 11 come quadrati. L'ultimo quadrato ha come area la loro media 13.2, e il suo lato è la media quadratica 3.63.
:::

Nell'esempio la media quadratica è maggiore della media dei valori assoluti. Questo vale sempre, a meno che tutte le grandezze non siano uguali.

::: proposition prop:sdv-rms-mean (La media quadratica non è minore della grandezza media)
Sia $R$ la media quadratica di $a_1, \ldots, a_n$, e sia $m = \frac{1}{n} \sum_{i=1}^{n} |a_i|$. Allora $R \geq m$. L'uguaglianza vale esattamente quando tutti i numeri $|a_i|$ sono uguali.
:::

::: proof
Una somma di quadrati non è mai negativa, quindi
$$ 0 \leq \frac{1}{n} \sum_{i=1}^{n} (|a_i| - m)^2 = \frac{1}{n} \sum_{i=1}^{n} a_i^2 - 2m \cdot \frac{1}{n} \sum_{i=1}^{n} |a_i| + m^2 = R^2 - 2m^2 + m^2 = R^2 - m^2 . $$
Qui abbiamo usato $|a_i|^2 = a_i^2$ e le regole di S20. Quindi $R^2 \geq m^2$, e poiché $R \geq 0$ e $m \geq 0$, si ha $R \geq m$. L'uguaglianza vale esattamente quando ogni quadrato $(|a_i| - m)^2$ è 0, cioè quando ogni $|a_i|$ è uguale a $m$.
:::

I quadrati danno più peso ai numeri grandi. Nell'esempio, lo scarto 6 contribuisce con 36 al totale di 66. Quindi la media quadratica reagisce di più ai valori lontani rispetto alla media dei valori assoluti.

::: pitfall pit:sdv-order (L'ordine dei passi)
I passi della media quadratica non si possono scambiare. Il quadrato della media di $-4$, $-3$, $-1$, 2 e 6 è 0, e la media delle radici quadrate delle grandezze non serve a niente. Prima si eleva al quadrato, poi si calcola la media, infine si prende la radice.
:::

::: check chk:sdv-rms
1. Calcola la media quadratica di 3, $-4$, 5 e 0, e la media dei loro valori assoluti.
2. Calcola la media quadratica della lista 7, 7, 7, 7.
3. La media quadratica di una lista è 0. Che cosa puoi dire sulla lista?
:::
