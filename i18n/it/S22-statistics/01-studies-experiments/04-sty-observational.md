---
title: "Studi osservazionali e variabili confondenti"
source: content/S22-statistics/01-studies-experiments/04-sty-observational.md
source_hash: "3fafade4"
translator: agent
reviewed_by: ""
---

Uno studio segue per dieci anni 1000 adulti. Le persone che bevono caffè ogni giorno si ammalano di una certa malattia cardiaca più spesso di chi non lo beve. Il caffè causa la malattia? Lo studio non può dirlo. Non ha scelto chi beve caffè; sono state le persone a decidere per sé. E chi beve molto caffè può differire dalle altre persone anche in altri modi, per esempio nella quantità di sigarette fumate.

## Osservare e agire

::: definition def:sty-observational (Studio osservazionale)
Uno studio confronta un **gruppo di trattamento**, cioè i soggetti che ricevono un trattamento, con un **gruppo di controllo**, cioè i soggetti che non lo ricevono. Lo studio è uno **studio osservazionale** quando sono i soggetti, o qualcos'altro che non siano i ricercatori, a decidere chi sta in quale gruppo. I ricercatori si limitano a osservare.
:::

Qui «trattamento» indica qualsiasi condizione di cui vogliamo conoscere l'effetto, come un farmaco, una dieta o un'abitudine. Alcune domande si possono studiare solo osservando: nessuno può obbligare le persone a fumare per vent'anni. Gli studi osservazionali hanno mostrato che i fumatori muoiono di cancro ai polmoni molto più spesso dei non fumatori [@freedman2007, Capitolo 2]. Possono mostrare una forte associazione. Ma un'associazione non dimostra di per sé quale cosa causi l'altra, né se una terza cosa le causi entrambe.

## Variabili confondenti

::: definition def:sty-confounding (Variabile confondente)
Una **variabile confondente** in un confronto è una variabile che differisce tra il gruppo di trattamento e il gruppo di controllo ed è anche legata alla risposta. Il suo effetto risulta così mescolato all'effetto del trattamento.
:::

La proposizione seguente mostra come una variabile confondente possa creare una differenza dal nulla. Dividi ogni gruppo secondo una variabile con due livelli, per esempio fumatori e non fumatori.

::: proposition prop:sty-rate-mix (Il tasso di un gruppo è una media ponderata)
In un gruppo, una frazione $a$ dei membri ha il livello 1 di una variabile e la frazione $1 - a$ ha il livello 2. Se il tasso di una malattia è $q_1$ tra i membri con livello 1 e $q_2$ tra quelli con livello 2, allora il tasso nell'intero gruppo è
$$ a\, q_1 + (1 - a)\, q_2 . $$
Se due gruppi hanno gli stessi tassi $q_1$ e $q_2$ all'interno dei livelli, ma le frazioni $a$ e $b$ al livello 1 sono diverse, allora i loro tassi complessivi differiscono di $(a - b)(q_1 - q_2)$.
:::

::: proof
Sia il gruppo formato da $m$ membri. Ha $am$ membri al livello 1, di cui $q_1 am$ malati. Ha $(1 - a)m$ membri al livello 2, di cui $q_2 (1 - a) m$ malati. Quindi il tasso del gruppo è $\frac{q_1 a m + q_2 (1 - a) m}{m} = a q_1 + (1 - a) q_2$. Per due gruppi la differenza dei tassi è
$$ \big(a q_1 + (1 - a) q_2\big) - \big(b q_1 + (1 - b) q_2\big) = (a - b) q_1 - (a - b) q_2 = (a - b)(q_1 - q_2) . $$
:::

La differenza è 0 quando $a = b$ oppure quando $q_1 = q_2$. Quindi una variabile con due livelli confonde il confronto solo se è sbilanciata nei due gruppi e cambia anche il tasso. Queste sono le due condizioni della @def:sty-confounding.

::: example ex:sty-coffee (Caffè e fumo)
I numeri di questo esempio sono inventati. Su 500 bevitori di caffè, il 60% fuma; su altre 500 persone, il 20% fuma. In entrambi i gruppi il 12% dei fumatori e il 4% dei non fumatori contrae la malattia. Quindi, all'interno di ciascun livello, il caffè non fa alcuna differenza. Per la @prop:sty-rate-mix i tassi dei gruppi sono
$$ 0.6 \cdot 12\% + 0.4 \cdot 4\% = 8.8\% \quad\text{e}\quad 0.2 \cdot 12\% + 0.8 \cdot 4\% = 5.6\% . $$
Cioè 44 malati tra chi beve caffè e 28 tra gli altri. La differenza è $(0.6 - 0.2)(12\% - 4\%) = 3.2$ punti percentuali e deriva unicamente dal fumo. La @fig:sty-confound mostra i due gruppi.
:::

::: figure fig:sty-confound {fig=s22-sty-confound width=1}
I tassi della malattia in percentuale, con dati inventati. La larghezza di ogni barra è la quota di fumatori o non fumatori nel gruppo, e la sua altezza è il tasso in quella parte. La linea tratteggiata indica il tasso dell'intero gruppo.
:::

In questo esempio la variabile confondente è nota, quindi possiamo confrontare fumatori con fumatori e non fumatori con non fumatori. I buoni studi osservazionali fanno questo per ogni variabile confondente che riescono a immaginare. Ma uno studio non può mai essere sicuro di averle pensate tutte. Una variabile sconosciuta potrebbe comunque differire tra i gruppi.

::: pitfall pit:sty-association (L'associazione non è causalità)
«Chi fa X è più spesso Y» non significa «X causa Y». Poni tre domande. Potrebbe essere Y a causare X? Potrebbe essere una terza variabile a causarle entrambe? I gruppi potrebbero essere diversi per il modo in cui sono stati raccolti i dati? Il Capitolo 6 torna su questo ragionamento con il coefficiente di correlazione, e il Capitolo 11 mostra un esempio in cui il confronto all'interno dei livelli e il confronto complessivo indicano direzioni opposte.
:::

::: example ex:sty-reverse (Da dove nasce il problema?)
Un'indagine rileva che le persone che dormono poco dichiarano più stress. Lo stress potrebbe causare un sonno scarso, il sonno scarso potrebbe causare lo stress, e una terza variabile come troppe ore di lavoro potrebbe causarle entrambe. Solo uno studio che cambi di proposito una delle variabili riesce a separare questi casi.
:::

::: check chk:sty-observational
1. Nella @prop:sty-rate-mix, poni $a = 0.5$, $b = 0.1$, $q_1 = 0.2$ e $q_2 = 0.05$. Calcola entrambi i tassi complessivi e la loro differenza.
2. Uno studio rileva che i bambini che fanno colazione prendono voti migliori. Indica una possibile variabile confondente e spiega perché soddisfa entrambe le condizioni della @def:sty-confounding.
3. Un'indagine su 5000 persone riguardo alla loro dieta e alla loro salute è uno studio osservazionale o un esperimento? Perché?
:::
