---
title: Acidi e pH
source: content/S18-exponentials-and-logarithms/11-log-scales/03-lsc-ph.md
source_hash: "ffdd6330"
translator: agent
reviewed_by: ""
---

Il succo di limone sa di acido perché contiene molti ioni idrogeno, le particelle $\mathrm{H}^+$ che rendono un liquido acido. I chimici li contano in moli per litro (mol/L). Scriviamo $[\mathrm{H}^+]$ per questa concentrazione. Nel succo di limone $[\mathrm{H}^+]$ è circa $0.005$ mol/L. Nell'acqua pura a 25 °C è $10^{-7}$ mol/L, e nella candeggina domestica è circa $3 \cdot 10^{-13}$ mol/L. Questi valori coprono più di 10 ordini di grandezza, e la maggior parte sono numeri piccoli con molti zeri. Un logaritmo li trasforma in numeri da 0 a 14.

## La definizione

::: definition def:lsc-ph (pH)
Sia $[\mathrm{H}^+]$ la concentrazione di ioni idrogeno di una soluzione, in mol/L. Il **pH** della soluzione è
$$ \mathrm{pH} = -\log [\mathrm{H}^+]. $$
:::

Il segno meno rende i valori abituali positivi. Per la @prop:logd-cancel, la definizione equivale a
$$ [\mathrm{H}^+] = 10^{-\mathrm{pH}}. $$
Quindi l'acqua pura ha $\mathrm{pH} = -\log 10^{-7} = 7$, e il succo di limone ha $\mathrm{pH} = -\log 0.005 \approx 2.3$. Una soluzione con $\mathrm{pH} < 7$ è acida, e una soluzione con $\mathrm{pH} > 7$ è basica. La @fig:lsc-ph-scale mostra valori arrotondati per alcuni liquidi.

::: figure fig:lsc-ph-scale {fig=s18-lsc-ph-scale width=1}
La scala del pH con valori arrotondati. Sotto un segno sì e uno no, la concentrazione $[\mathrm{H}^+] = 10^{-\mathrm{pH}}$ in mol/L. Gli acidi sono a sinistra di 7 e le basi a destra.
:::

::: proposition prop:lsc-ph-step (Un passo è un fattore 10)
Se il pH di una soluzione diminuisce di $d$, allora $[\mathrm{H}^+]$ viene moltiplicato per $10^d$. In particolare, una soluzione di pH 3 ha 10 volte più ioni idrogeno per litro di una soluzione di pH 4, e 100 volte più di una soluzione di pH 5.
:::

::: proof
Il pH passa da $p$ a $p - d$. La concentrazione passa da $10^{-p}$ a $10^{-(p - d)} = 10^{-p} \cdot 10^{d}$, per le proprietà delle potenze (@thm:rexp-laws).
:::

::: example ex:lsc-blood (Sangue e caffè)
Il sangue ha un pH di circa 7.4, e il corpo lo mantiene tra 7.35 e 7.45. Il caffè ha un pH di circa 5. Trova $[\mathrm{H}^+]$ per ciascuno e confronta.

Per il sangue, $[\mathrm{H}^+] = 10^{-7.4} \approx 4.0 \cdot 10^{-8}$ mol/L. Per il caffè, $[\mathrm{H}^+] = 10^{-5}$ mol/L. Il rapporto è $10^{7.4 - 5} = 10^{2.4} \approx 250$. Una tazza di caffè ha circa 250 volte la concentrazione di ioni idrogeno del sangue, anche se i due valori di pH differiscono solo di 2.4.
:::

::: example ex:lsc-ocean (Oceani più acidi)
La superficie degli oceani aveva un pH di circa 8.2 nel XVIII secolo e ha circa 8.1 oggi, perché l'acqua assorbe anidride carbonica dall'aria. Per quale fattore si è moltiplicata $[\mathrm{H}^+]$?

Per la @prop:lsc-ph-step, il fattore è $10^{0.1} \approx 1.26$. La concentrazione di ioni idrogeno è cresciuta di circa il 26%, anche se il pH è cambiato solo di 0.1. Una piccola variazione su una scala logaritmica può essere una grande variazione della quantità.
:::

## Acqua e pOH

L'acqua contiene anche ioni idrossido $\mathrm{OH}^-$, e a 25 °C le due concentrazioni soddisfano
$$ [\mathrm{H}^+] \cdot [\mathrm{OH}^-] = 10^{-14}. $$
I chimici definiscono $\mathrm{pOH} = -\log [\mathrm{OH}^-]$ allo stesso modo. La proprietà del prodotto dà $\log[\mathrm{H}^+] + \log[\mathrm{OH}^-] = \log 10^{-14} = -14$, quindi
$$ \mathrm{pH} + \mathrm{pOH} = 14. $$
Nell'acqua pura le due concentrazioni sono uguali, entrambe $10^{-7}$, quindi $\mathrm{pH} = 7$. Nella candeggina, con $\mathrm{pH} = 12.5$, il pOH è 1.5.

## Diluire un acido

L'acido cloridrico a 0.1 mol/L fornisce circa 0.1 mol/L di ioni idrogeno, quindi il suo pH è 1. Aggiungiamo acqua finché il volume è 10 volte più grande. La concentrazione si divide per 10, e il pH aumenta di 1, a 2. Ogni diluizione di un fattore 10 aggiunge 1 al pH.

Possiamo rendere basico l'acido diluendolo molte volte? No. L'acqua stessa fornisce $10^{-7}$ mol/L di ioni idrogeno. Quando l'acido ne fornisce molti meno, è l'acqua a decidere il pH, e questo resta sotto 7. Tenendo conto degli ioni dell'acqua, un calcolo attento dà
$$ [\mathrm{H}^+] = \frac{c}{2} + \sqrt{\frac{c^2}{4} + 10^{-14}} $$
per un acido di concentrazione $c$ mol/L. La @fig:lsc-ph-dilute mostra il risultato: il pH sale a passi di 1 fino a circa 6, poi si incurva verso 7.

::: figure fig:lsc-ph-dilute {fig=s18-lsc-ph-dilute width=0.85}
Il pH dell'acido cloridrico a 0.1 mol/L dopo $k$ diluizioni di un fattore 10. La linea tratteggiata è $1 + k$. I punti la seguono fino a $k = 5$ e poi restano sotto la linea tratteggiata $\mathrm{pH} = 7$.
:::

::: pitfall pit:lsc-ph-mean
Uno studente mescola 1 litro di un liquido di pH 2 con 1 litro di un liquido di pH 4, entrambi acidi, e dice che la miscela ha pH 3. Ma gli ioni si sommano, non i valori di pH. I 2 litri contengono $0.01 + 0.0001 = 0.0101$ moli di ioni idrogeno, quindi $[\mathrm{H}^+] \approx 0.00505$ mol/L e $\mathrm{pH} \approx 2.3$. L'acido più forte decide quasi tutto, come la sorgente più forte nella @sec:lsc-decibels.
:::

::: check chk:lsc-ph
1. Trova il pH per $[\mathrm{H}^+] = 10^{-4}$ e per $[\mathrm{H}^+] = 3 \cdot 10^{-9}$ mol/L.
2. Trova $[\mathrm{H}^+]$ per un pH di 6.5.
3. L'aceto ha pH 2.4 e il latte ha pH 6.6. Confronta le loro concentrazioni di ioni idrogeno.
4. Un detergente ha pOH 3. Qual è il suo pH? È acido o basico?
:::
