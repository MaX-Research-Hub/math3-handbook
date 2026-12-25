---
title: Prima e dopo
source: content/S5-fractions/11-fraction-stories/04-before-and-after.md
source_hash: "b2f9aa57"
translator: agent
reviewed_by: ""
---

In alcune storie una quantità cambia. Qualcuno spende, regala o usa una parte, e poi una parte di quello che resta. Disegniamo la quantità prima del cambiamento, e poi tagliamo di nuovo la barra.

## Una parte del resto

Kim aveva 48 francobolli. Ne ha dato $\frac{1}{3}$ a Ben. Poi ha dato $\frac{1}{4}$ del resto a Lan. Quanti francobolli ha Kim adesso?

Per prima cosa disegna una barra di 3 unità per i 48 francobolli, e colora 1 unità per Ben. Il resto è 2 unità. Ora dobbiamo dividere il resto in 4 parti uguali. Due unità non si dividono bene in 4 parti, quindi tagliamo ogni unità della barra in 2. La barra ora ha 6 unità piccole, e il resto è di 4 unità piccole. Guarda la @fig:fst-before-after.

::: figure fig:fst-before-after {fig=s5-story-before-after width=0.9}
In alto: i 48 francobolli di Kim in 3 unità, con 1 unità per Ben. In basso: la stessa barra in 6 unità. Lan prende 1 delle 4 unità del resto, e restano 3 unità.
:::

Le 6 unità piccole sono 48 francobolli, quindi 1 unità piccola è 8 francobolli. Ben ha preso 2 unità piccole, Lan 1 unità piccola, e restano 3 unità piccole. Kim ha ora $3 \times 8 = 24$ francobolli.

Verifica: $\frac{1}{3}$ di 48 è 16 per Ben, e il resto è 32. $\frac{1}{4}$ di 32 è 8 per Lan, e $32 - 8 = 24$. Kim ha ora 24 francobolli.

Lan ha preso $\frac{1}{4}$ del resto, ma solo $\frac{1}{6}$ dei francobolli. Una parte del resto è una parte di una parte, come nel Capitolo 9.

::: proposition prop:fst-part-of-rest (Una parte del resto)
Prendi $\frac{a}{b}$ di un intero. Il resto è $1 - \frac{a}{b}$ dell'intero. Allora $\frac{c}{d}$ del resto è $\frac{c}{d} \times \left(1 - \frac{a}{b}\right)$ dell'intero.
:::

::: proof (Perché funziona)
Il resto è $1 - \frac{a}{b}$ dell'intero. La seconda parte è $\frac{c}{d}$ del resto, quindi è $\frac{c}{d}$ di $1 - \frac{a}{b}$ dell'intero. Una frazione di una frazione è un prodotto (Capitolo 9). Per i francobolli di Kim, $\frac{1}{4} \times \left(1 - \frac{1}{3}\right) = \frac{1}{4} \times \frac{2}{3} = \frac{2}{12} = \frac{1}{6}$, come mostra la barra nella @fig:fst-before-after.
:::

::: pitfall pit:fst-rest-not-whole (Il resto non è l'intero)
«$\frac{1}{4}$ del resto» non è «$\frac{1}{4}$ dei francobolli». Se calcoli $\frac{1}{4}$ di 48, ottieni 12, ed è sbagliato. La parte di Lan è una parte dei 32 francobolli che restavano, non una parte dei 48 francobolli.
:::

## Dalla fine all'inizio

Lunedì Ben ha letto $\frac{2}{5}$ di un libro. Martedì ha letto $\frac{1}{3}$ del resto. Sono rimaste 40 pagine. Quante pagine ha il libro?

Disegna una barra di 5 unità per il libro e colora 2 unità per lunedì. Il resto è di 3 unità, quindi $\frac{1}{3}$ del resto è 1 unità. Tratteggiala per martedì. Restano due unità, cioè le 40 pagine. Osserva la @fig:fst-reverse.

::: figure fig:fst-reverse {fig=s5-story-reverse width=0.9}
Il libro di Ben in 5 unità: 2 unità lunedì (colorate), 1 unità martedì (tratteggiata) e 2 unità che restano, cioè 40 pagine.
:::

Due unità sono 40 pagine, quindi 1 unità è 20 pagine. Il libro ha $5 \times 20 = 100$ pagine. Verifica: lunedì Ben ha letto 40 pagine, e ne sono rimaste 60. Martedì ha letto $\frac{1}{3}$ di 60, cioè 20 pagine. Sono rimaste $60 - 20 = 40$ pagine. Il libro ha 100 pagine.

::: example ex:fst-water (Un serbatoio d'acqua)
Un serbatoio era pieno d'acqua. Il primo giorno è stata usata $\frac{1}{2}$ dell'acqua. Il secondo giorno è stata usata $\frac{1}{2}$ del resto. Sono rimasti 15 l. Quanti litri d'acqua contiene il serbatoio pieno?

Disegna una barra di 2 unità, e usa 1 unità il primo giorno. Dividi ogni unità in 2, così la barra ha 4 unità piccole. Il secondo giorno è stata usata 1 delle 2 unità piccole del resto. Resta un'unità piccola, ed è 15 l. Il serbatoio pieno contiene $4 \times 15 = 60$ l. Verifica: 60, poi 30, poi 15.
:::

::: check chk:fst-before-after
1. Lan aveva 30 adesivi. Ne ha dato $\frac{1}{5}$ a Kim, e poi $\frac{1}{2}$ del resto a Ben. Quanti adesivi ha Lan adesso?
2. Kim ha speso $\frac{1}{4}$ delle sue monete per un libro e $\frac{1}{3}$ del resto per una penna. Le sono rimaste 18 monete. Quante monete aveva all'inizio?
3. Nel problema 2, quale frazione delle sue monete ha speso Kim per la penna?
:::
