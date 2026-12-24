---
title: Datazione con il carbonio-14
source: content/S18-exponentials-and-logarithms/10-half-lives/04-hlf-dating.md
source_hash: "a3c64003"
translator: agent
reviewed_by: ""
---

Un pezzo di carbone di un antico focolare, un osso o un utensile di legno: quanto è vecchio? Se proviene da un organismo vivente, il tempo di dimezzamento del carbonio-14 può dircelo.

## L'orologio negli organismi viventi

La maggior parte degli atomi di carbonio è carbonio-12, che è stabile. In alta atmosfera, i raggi cosmici producono un piccolo numero di atomi di carbonio-14, che sono radioattivi. Le piante assorbono carbonio dall'aria, gli animali mangiano le piante, e così ogni organismo vivente ha circa la stessa frazione di carbonio-14 dell'aria: circa un atomo su un milione di milioni. Quando la pianta o l'animale muore, non assorbe più carbonio nuovo. Da quel momento il suo carbonio-14 decade, con tempo di dimezzamento di circa 5730 anni [@godwin1962], mentre il carbonio-12 resta invariato (@fig:hlf-carbon-cycle).

::: figure fig:hlf-carbon-cycle {fig=s18-hlf-carbon-cycle width=0.85}
I raggi cosmici producono carbonio-14 nell'aria. Le piante lo assorbono e gli animali mangiano le piante, quindi la frazione di carbonio-14 negli organismi viventi è la stessa che nell'aria. Dopo la morte l'assorbimento cessa e il carbonio-14 decade con tempo di dimezzamento di 5730 anni.
:::

Un laboratorio misura la frazione $f$ di carbonio-14 ancora presente nel campione, rispetto a un organismo vivente. Con $H = 5730$ anni, la frazione dopo $t$ anni è $f = \left(\frac12\right)^{t/5730}$ per il @thm:hlf-half-life. Risolviamo rispetto a $t$.

::: proposition prop:hlf-age (L'età a partire dalla frazione)
Un campione conserva la frazione $f$ del suo carbonio-14, con $0 < f \le 1$. Allora la sua età in anni è
$$ t = 5730 \cdot \log_2 \frac1f = 5730 \cdot \frac{\log \frac1f}{\log 2}. $$
:::

::: proof
Da $f = \left(\frac12\right)^{t/5730}$, passando ai reciproci: $\frac1f = 2^{t/5730}$. Per la definizione di logaritmo (@def:logd-log), $\frac{t}{5730} = \log_2 \frac1f$. Moltiplichiamo per 5730 e cambiamo base con il @thm:logl-change.
:::

::: example ex:hlf-charcoal (Carbone di un focolare)
Il carbone di un focolare in una grotta contiene il 30% del carbonio-14 del legno vivo. Quanto è vecchio?

Qui $\frac1f = \frac{1}{0.3}$, e $t = 5730 \cdot \frac{\log 3.333}{\log 2} \approx 5730 \cdot 1.737 \approx 9950$ anni. Verifica: $9950$ anni corrispondono a $1.737$ tempi di dimezzamento, e $\left(\frac12\right)^{1.737} \approx 0.30$. Il fuoco bruciò circa 10 000 anni fa.
:::

La @fig:hlf-carbon-curve mostra il grafico di $f$ in funzione dell'età.

::: figure fig:hlf-carbon-curve {fig=s18-hlf-carbon-curve width=0.7}
La frazione di carbonio-14 che rimane dopo $t$ anni. I passi di dimezzamento sono a 5730, 11 460, 17 190 e 22 920 anni. Le linee tratteggiate fanno leggere l'età del carbone dell'@ex:hlf-charcoal: l'altezza 0.30 corrisponde all'età di 9950 anni.
:::

## Quanto è esatta l'età?

Nessuna misura è esatta. Supponiamo che il laboratorio trovi la frazione $f$ con un errore dell'1%. Quanto è grande l'errore sull'età? La risposta non dipende dall'età.

::: proposition prop:hlf-error (Un errore fisso in percentuale)
Se la frazione misurata è $f(1 + e)$ invece di $f$, con $e > -1$, allora l'età data dalla @prop:hlf-age diminuisce di $5730 \log_2(1 + e)$ anni.
:::

::: proof
Per la proprietà del quoziente dei logaritmi, $\log_2 \frac{1}{f(1 + e)} = \log_2 \frac1f - \log_2(1 + e)$. Moltiplichiamo per 5730.
:::

Per $e = 0.01$, l'errore è $5730 \cdot \frac{\log 1.01}{\log 2} \approx 82$ anni. Un campione di 2000 anni e un campione di 20 000 anni hanno lo stesso errore di circa 82 anni.

::: pitfall pit:hlf-dinosaurs (La datazione con il carbonio-14 ha un limite)
«La datazione con il carbonio-14 mostra che un osso di dinosauro ha 66 milioni di anni.» È falso. Dopo 50 000 anni, la frazione è $\left(\frac12\right)^{50\,000/5730} \approx 0.0024$, meno di un quarto per cento. Dopo 66 milioni di anni, $\left(\frac12\right)^{11\,500}$ è così piccolo che non resta nemmeno un atomo di carbonio-14. La datazione con il carbonio-14 è possibile fino a circa 50 000 anni.
:::

Per oggetti più antichi, gli scienziati usano atomi con tempi di dimezzamento più lunghi. L'uranio-238 ha tempo di dimezzamento di 4470 milioni di anni e il potassio-40 di 1250 milioni di anni. Con questi isotopi, i geologi determinano l'età delle rocce; la Terra ha circa 4500 milioni di anni. La @fig:hlf-isotopes mostra i tempi di dimezzamento su una scala di potenze di 10.

::: figure fig:hlf-isotopes {fig=s18-hlf-isotopes width=1}
Tempi di dimezzamento di alcuni atomi radioattivi, su una scala in cui ogni passo è un fattore 10 di tempo in secondi. Vanno dal polonio-214 (164 milionesimi di secondo) all'uranio-238 (4470 milioni di anni).
:::

::: remark rem:hlf-calibration (L'aria non è sempre stata la stessa)
Il metodo suppone che la frazione di carbonio-14 nell'aria non sia mai cambiata. Questo non è esattamente vero, quindi i laboratori correggono le età con tabelle ricavate dagli anelli di alberi antichi, chiamate curve di calibrazione.
:::

::: check chk:hlf-dating
1. Un osso contiene il 25% del carbonio-14 dell'osso vivo. Quanto è vecchio? Risolvi senza calcolatrice.
2. Un utensile di legno contiene l'80% del carbonio-14 del legno vivo. Quanto è vecchio?
3. Quale frazione di carbonio-14 rimane dopo 1000 anni?
4. Due laboratori misurano la frazione per lo stesso campione: 0.60 e 0.62. Di quanto differiscono le due età?
:::
