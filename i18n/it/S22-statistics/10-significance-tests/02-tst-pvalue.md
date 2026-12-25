---
title: "Il valore p"
source: content/S22-statistics/10-significance-tests/02-tst-pvalue.md
source_hash: "aa8a9092"
translator: agent
reviewed_by: ""
---

Il degustatore ha trovato tutte e 4 le tazze. Una persona che tira a indovinare lo fa con probabilità $\frac{1}{70}$. Questa probabilità è la misura di evidenza che ogni test usa. E ha un nome.

## La definizione

::: definition def:tst-pvalue (Valore p)
Supponiamo che $H_0$ sia vera. Il **valore p** dei dati è la probabilità, calcolata sotto $H_0$, che la statistica del test assuma un valore estremo almeno quanto quello che abbiamo osservato. «Estremo» significa lontano da ciò che $H_0$ prevede, nella direzione di $H_a$.
:::

Un valore p piccolo significa che i dati sarebbero rari se $H_0$ fosse vera. Quindi i dati sono evidenza contro $H_0$. Un valore p grande significa che risultati come il nostro sono comuni sotto $H_0$, quindi i dati non danno alcun motivo di dubitarne.

Ecco la lettura corretta di un valore p in una frase.

> Il valore p è la probabilità di ottenere un risultato estremo almeno quanto il nostro, se l'ipotesi nulla è vera.

Prima di continuare, di' questa frase con parole tue a chi ti siede accanto. Poi controlla che la tua versione contenga ancora le due parti: «estremo almeno quanto il nostro» e «se l'ipotesi nulla è vera». La maggior parte delle letture sbagliate dimentica la seconda parte.

::: example ex:tst-tea-three (Tre tazze su quattro)
Supponiamo che il degustatore avesse trovato solo 3 delle 4 tazze con il latte per primo. I risultati estremi almeno quanto 3 sono 3 e 4. Per la @prop:tst-tea il valore p è
$$ \frac{16}{70} + \frac{1}{70} = \frac{17}{70} \approx 0.243 . $$
Una persona che tira a indovinare fa altrettanto bene circa una volta su 4. Quindi 3 tazze su 4 sono una debole evidenza di abilità. Con tutte e 4 le tazze il valore p è $\frac{1}{70} \approx 0.014$, che è un'evidenza molto più forte.
:::

## Il livello di significatività

Quanto deve essere piccolo il valore p? Nessuna legge di natura lo dice. Di solito si fissa una soglia in anticipo.

::: definition def:tst-level (Livello di significatività)
Il **livello di significatività** $\alpha$ di un test è un numero, fissato prima di vedere i dati, per esempio 0.05 o 0.01. Un risultato è **statisticamente significativo** al livello $\alpha$ quando il suo valore p è minore di $\alpha$. Allora rifiutiamo $H_0$. Altrimenti non rifiutiamo $H_0$.
:::

Con $\alpha = 0.05$, il test del tè con tutte e 4 le tazze trovate è significativo, perché $0.014 < 0.05$. Con 3 tazze trovate non è significativo, perché $0.243 > 0.05$. Con 8 tazze nessun altro risultato è significativo al 5%: il valore p più piccolo dopo 4 è 0.243.

Il livello 0.05 proviene da Ronald Fisher, che chiamò 1 su 20 un limite comodo (vedi le Note). È un'abitudine, non un teorema. Uno studio che richiede evidenza più forte usa un livello più piccolo, come 0.01.

::: example ex:tst-arbuthnot (Maschi e femmine a Londra)
Nel 1710 John Arbuthnot esaminò le nascite registrate a Londra per gli 82 anni dal 1629 al 1710. In ognuno degli 82 anni nacquero più maschi che femmine. Prendi come $H_0$ che in ogni anno «più maschi» e «più femmine» siano equiprobabili, con probabilità $\frac12$, e che gli anni siano indipendenti. Sotto $H_0$ la probabilità che ci siano più maschi in tutti gli 82 anni è
$$ \left(\frac12\right)^{82} \approx 2.07 \times 10^{-25} . $$
Questo è il valore p, perché nessun risultato è più estremo di «maschi ogni anno». È circa 1 su $4.8 \times 10^{24}$. Arbuthnot concluse che il caso non decide il sesso di un figlio. In parole moderne: $H_0$ viene rifiutata a ogni livello usuale, e la probabilità di un maschio non è $\frac12$.
:::

## Che cosa non è il valore p

::: pitfall
Un valore p di 0.03 non significa che $H_0$ ha una probabilità del 3% di essere vera. Il valore p è calcolato supponendo che $H_0$ sia vera, quindi non può essere la probabilità che $H_0$ sia vera. È una probabilità dei dati dato $H_0$, non una probabilità di $H_0$ dati i dati. In S21 queste sono $P(A \mid B)$ e $P(B \mid A)$, e possono essere molto diverse. Il Capitolo 11 lo mostra con un test medico.
:::

::: pitfall
Un valore p grande non dimostra $H_0$. Dice solo che i dati non forniscono evidenza contro di essa. Un degustatore che trova 3 tazze su 4 può avere un'abilità vera; 8 tazze sono troppo poche per dimostrarlo. «Non significativo» significa «non dimostrato», non «dimostrato falso».
:::

::: check chk:tst-pvalue
1. Uno studio riporta $p = 0.002$. Di' in una frase che cosa significa questo numero.
2. Al livello $\alpha = 0.01$, il test del tè con tutte e 4 le tazze trovate è significativo?
3. Uno studente dice: «Il valore p è 0.04, quindi c'è un 96% di probabilità che $H_a$ sia vera.» Che cosa c'è di sbagliato?
:::
