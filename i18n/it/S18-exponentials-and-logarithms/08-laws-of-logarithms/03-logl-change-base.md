---
title: Cambiamento di base
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/03-logl-change-base.md
source_hash: "f4887ae5"
translator: agent
reviewed_by: ""
---

Una calcolatrice scientifica ha due tasti per i logaritmi: $\log$ per la base 10 e $\ln$ per la base $e$. Come si calcolano $\log_2 10$ o $\log_3 50$? Si cambia la base.

## La formula

Supponiamo che $y = \log_2 10$. Allora $2^y = 10$. Prendiamo il logaritmo decimale di entrambi i membri e usiamo la proprietà della potenza a sinistra: $y \log 2 = \log 10 = 1$. Quindi $y = \frac{1}{\log 2} \approx 3.3219$. Gli stessi passi valgono per ogni coppia di basi. Un **cambiamento di base** esprime un logaritmo in una base mediante logaritmi in un'altra base.

::: theorem thm:logl-change (Cambiamento di base)
Siano $a$ e $b$ numeri positivi, entrambi diversi da 1, e sia $x > 0$. Allora
$$ \log_b x = \frac{\log_a x}{\log_a b}. $$
:::

::: proof
Poniamo $y = \log_b x$, quindi $b^y = x$. Entrambi i membri sono positivi, quindi possiamo prendere i loro logaritmi in base $a$. Numeri uguali hanno logaritmi uguali, e la proprietà della potenza (@thm:logl-power) dà
$$ y \log_a b = \log_a x. $$
Poiché $b \ne 1$, $\log_a b \ne 0$: l'unico numero con logaritmo 0 è 1. Quindi possiamo dividere per $\log_a b$, e $y = \dfrac{\log_a x}{\log_a b}$.
:::

Con $a = 10$ oppure $a = e$, la formula permette di calcolare ogni logaritmo con i tasti di una calcolatrice:
$$ \log_b x = \frac{\log x}{\log b} = \frac{\ln x}{\ln b}. $$

::: example ex:logl-calculator (Logaritmi con una calcolatrice)
Calcola $\log_3 50$ e $\log_{1.05} 2$ con tre cifre decimali.

$\log_3 50 = \frac{\ln 50}{\ln 3} \approx \frac{3.9120}{1.0986} \approx 3.561$. Verifica: $3^{3.561} \approx 50.0$. Poi, $\log_{1.05} 2 = \frac{\log 2}{\log 1.05} \approx \frac{0.30103}{0.021189} \approx 14.207$. Quindi una somma che cresce del 5% all'anno raddoppia in poco più di 14 anni. Il Capitolo 10 torna su questo problema.
:::

## Due basi che si scambiano

Poniamo $x = a$ nel cambiamento di base. Poiché $\log_a a = 1$, si ottiene una regola breve.

::: proposition prop:logl-swap (Scambio tra base e numero)
Siano $a$ e $b$ numeri positivi, entrambi diversi da 1. Allora
$$ \log_b a = \frac{1}{\log_a b}, \qquad \text{quindi} \qquad \log_a b \cdot \log_b a = 1. $$
:::

::: proof
Per il @thm:logl-change con $x = a$, $\log_b a = \frac{\log_a a}{\log_a b} = \frac{1}{\log_a b}$. Moltiplichiamo entrambi i membri per $\log_a b$ per ottenere la seconda forma.
:::

Ad esempio, $\log_8 2 = \frac{1}{\log_2 8} = \frac13$. Questo è coerente con $8^{1/3} = 2$.

::: example ex:logl-four-nine (Due logaritmi che sembrano diversi)
Dimostra che $\log_4 9 = \log_2 3$.

Passiamo alla base 2: $\log_4 9 = \frac{\log_2 9}{\log_2 4} = \frac{2 \log_2 3}{2} = \log_2 3$. Qui $\log_2 9 = \log_2 3^2 = 2\log_2 3$ per la proprietà della potenza.
:::

## Tutti i grafici dei logaritmi sono un solo grafico

Fissiamo la base $a$. Per ogni altra base $b$, il cambiamento di base dice
$$ \log_b x = c \cdot \log_a x, \qquad \text{con la costante } c = \frac{1}{\log_a b}. $$
Quindi il grafico di $y = \log_b x$ è il grafico di $y = \log_a x$ dilatato verticalmente del fattore $c$. Se $b$ è compreso tra 0 e 1, allora $\log_a b < 0$ per $a > 1$, e il fattore $c$ è negativo: la dilatazione è accompagnata da una simmetria rispetto all'asse $x$. La @fig:logl-bases mostra quattro basi.

::: figure fig:logl-bases {fig=s18-logl-bases width=0.75}
I grafici di $y = \log_2 x$, $y = \ln x$, $y = \log x$ e $y = \log_{1/2} x$. Tutti passano per $(1, 0)$. Ogni grafico è il grafico di $y = \log x$ dilatato verticalmente: per i fattori $3.32$, $2.30$, 1 e $-3.32$.
:::

La @fig:logl-ratio mostra il rapporto costante. Per questo motivo uno scienziato che lavora con una base può sempre passare a un'altra con una sola moltiplicazione. Gli informatici usano spesso la base 2, gli ingegneri la base 10 e i matematici la base $e$.

::: figure fig:logl-ratio {fig=s18-logl-ratio width=0.85}
Il rapporto $\frac{\log_2 x}{\log x}$ nei punti $x = 0.25, 0.5, 2, 4, 8$ e 16. Le ordinate cambiano, ma il rapporto è sempre $\frac{1}{\log 2} \approx 3.32$. Per $x = 1$ entrambe le ordinate sono 0.
:::

::: proposition prop:logl-flip (La base e il suo reciproco)
Sia $b > 0$ con $b \ne 1$, e sia $x > 0$. Allora $\log_{1/b} x = -\log_b x$.
:::

::: proof
Per il cambiamento di base con la nuova base $b$ e la @prop:logl-reciprocal,
$$ \log_{1/b} x = \frac{\log_b x}{\log_b \frac{1}{b}} = \frac{\log_b x}{-1} = -\log_b x. $$
:::

Quindi il grafico di $y = \log_{1/2} x$ è l'immagine simmetrica del grafico di $y = \log_2 x$ rispetto all'asse $x$, come mostra la @fig:logl-bases.

::: check chk:logl-change-base
1. Calcola $\log_7 100$ con tre cifre decimali usando una calcolatrice, e verifica il risultato con il tasto $x^y$.
2. Calcola $\log_{27} 3$ e $\log_9 27$ senza calcolatrice.
3. Dimostra che $\log_{25} x = \frac12 \log_5 x$ per ogni $x > 0$.
4. Semplifica $\log_2 5 \cdot \log_5 8$.
:::
