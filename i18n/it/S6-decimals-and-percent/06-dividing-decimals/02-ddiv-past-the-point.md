---
title: Andare oltre la virgola
source: content/S6-decimals-and-percent/06-dividing-decimals/02-ddiv-past-the-point.md
source_hash: "bec0eefa"
translator: agent
reviewed_by: ""
---

Kim ha un nastro lungo 7 m. Lo taglia in 4 pezzi uguali per 4 regali. Quanto è lungo ogni pezzo?

## Un resto non è la fine

In S3 hai scritto $7 \div 4 = 1$ resto 3. Per il nastro, questo significa: ogni pezzo è lungo 1 m e avanzano 3 m di nastro. Ma Kim non vuole avanzi. Può tagliare anche quei 3 m. Guarda la @fig:ddiv-ribbon.

::: figure fig:ddiv-ribbon {fig=s6-ddiv-ribbon width=1}
Un nastro di 7 m sopra un righello in metri. È tagliato in 4 pezzi uguali di 1.75 m.
:::

Scriviamo 7 come 7.00. Questo non cambia il numero: 7 unità sono 70 decimi, e 70 decimi sono 700 centesimi. Ora la divisione può andare oltre la virgola. Guarda la @fig:ddiv-long-7by4.

::: figure fig:ddiv-long-7by4 {fig=s6-ddiv-long-7by4 width=0.4}
La divisione in colonna $7.00 \div 4 = 1.75$.
:::

- 7 unità diviso 4 fa 1 unità, resto 3 unità.
- 3 unità sono 30 decimi. 30 decimi diviso 4 fa 7 decimi, resto 2 decimi.
- 2 decimi sono 20 centesimi. 20 centesimi diviso 4 fa 5 centesimi, resto 0.

Quindi $7 \div 4 = 1.75$, e ogni pezzo di nastro è lungo 1.75 m. Controlla: $4 \times 1.75 = 7$.

::: pitfall pit:ddiv-remainder-point (Un resto non è un numero decimale)
Ben scrive $7 \div 4 = 1.3$, perché la risposta è «1 resto 3». Questo è sbagliato. Il resto 3 significa 3 unità che non sono ancora state divise. Non significa 3 decimi. Controlla: $4 \times 1.3 = 5.2$, non 7. Per dividere il resto, trasformalo in decimi e continua la divisione.
:::

Puoi aggiungere tanti zeri dopo la virgola quanti ne vuoi. Fermati quando il resto è 0. Nel Capitolo 7 vedrai che per alcune divisioni il resto non diventa mai 0.

::: example ex:ddiv-rice (Dividere 9 tra 8)
Lan divide 9 kg di riso in 8 sacchetti uguali. Scrivi 9 come 9.000. Poi $9 \div 8$: 9 unità danno 1 unità, resto 1. 10 decimi danno 1 decimo, resto 2. 20 centesimi danno 2 centesimi, resto 4. 40 millesimi danno 5 millesimi, resto 0. Ogni sacchetto contiene 1.125 kg di riso.
:::

## Le frazioni come numeri decimali

In S5, Capitolo 10, hai visto che una frazione è una divisione: $\frac{3}{4} = 3 \div 4$. Quindi una divisione trasforma una frazione in un numero decimale. Scrivi 3 come 3.00. Poi $3 \div 4 = 0.75$, e $\frac{3}{4} = 0.75$.

La @fig:ddiv-three-quarters mostra lo stesso risultato con i quadrati da cento. Dividi 3 interi tra 4. Taglia ogni intero in 4 blocchi uguali di 25 caselle, e dai un blocco di ogni intero a una parte. La parte riceve 3 blocchi. Mettili insieme su un quadrato da cento: riempiono 75 caselle su 100.

::: figure fig:ddiv-three-quarters {fig=s6-ddiv-three-quarters width=0.95}
(a) Tre interi. Ogni quadrato da cento è tagliato in 4 blocchi uguali di 25 caselle, e un blocco di ogni intero è colorato: sono la parte di una persona. (b) I 3 blocchi di quella parte messi insieme su un quadrato da cento: 75 centesimi.
:::

::: proposition prop:ddiv-fraction-division (Una frazione è una divisione)
Per numeri naturali $a$ e $b$, con $b$ diverso da 0, la frazione $\frac{a}{b}$ e il quoziente $a \div b$ sono lo stesso numero. Quindi la divisione in colonna di $a$ per $b$, continuata oltre la virgola, trasforma $\frac{a}{b}$ in un numero decimale.
:::

::: proof (Perché funziona)
Dividi $a$ interi tra $b$ persone. Taglia ogni intero in $b$ parti uguali e dai a ogni persona una parte di ogni intero. Quindi ogni persona riceve $a$ parti di grandezza $\frac{1}{b}$, cioè $\frac{a}{b}$. Nella @fig:ddiv-three-quarters, 3 interi sono divisi tra 4. Ogni persona riceve un blocco da ogni intero, quindi 3 blocchi di $\frac{1}{4}$, cioè $\frac{3}{4}$. Mettendo insieme i 3 blocchi si riempiono 75 caselle di un quadrato da cento, quindi $\frac{3}{4} = 0.75$. La divisione in colonna trova la stessa parte in decimi, centesimi e millesimi.
:::

Ecco altre frazioni che la divisione trasforma in numeri decimali:

$$\frac{1}{2} = 0.5, \qquad \frac{1}{4} = 0.25, \qquad \frac{1}{5} = 0.2, \qquad \frac{3}{8} = 0.375, \qquad \frac{7}{20} = 0.35.$$

Per $\frac{1}{2}$, $\frac{1}{5}$ e $\frac{7}{20}$ c'è un secondo modo: far diventare il denominatore 10 o 100, come in S5, Capitolo 3. Per esempio, $\frac{7}{20} = \frac{35}{100} = 0.35$. La divisione funziona per ogni frazione, anche quando non è facile trovare un denominatore così, come per $\frac{3}{8}$.

::: check chk:ddiv-past-point
1. Calcola $5 \div 4$ e $3 \div 8$.
2. Ben dice che $11 \div 2 = 5.1$. Trova il suo errore e la risposta giusta.
3. Scrivi $\frac{9}{20}$ e $\frac{5}{8}$ come numeri decimali.
:::
