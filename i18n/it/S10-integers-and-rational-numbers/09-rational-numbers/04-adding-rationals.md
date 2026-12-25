---
title: Addizione e sottrazione di numeri razionali
source: content/S10-integers-and-rational-numbers/09-rational-numbers/04-adding-rationals.md
source_hash: "3ef7df7d"
translator: agent
reviewed_by: ""
---

Dopo una settimana di piogge, il livello del lago è $\tfrac{2}{3}$ di metro sopra il segno. Poi scende di $\tfrac{3}{4}$ di metro. Qual è il nuovo livello? La discesa è una variazione di $-\tfrac{3}{4}$, quindi il nuovo livello è $\tfrac{2}{3} + (-\tfrac{3}{4}) = \tfrac{2}{3} - \tfrac{3}{4}$. La @fig:rq-add mostra i due spostamenti su una retta in dodicesimi. Il primo spostamento va di 8 dodicesimi verso destra, il secondo di 9 dodicesimi verso sinistra. Quindi il livello arriva a un dodicesimo di metro sotto il segno: $\tfrac{2}{3} - \tfrac{3}{4} = -\tfrac{1}{12}$.

::: figure fig:rq-add {fig=s10-rq-add width=0.9}
La somma $\tfrac{2}{3} + (-\tfrac{3}{4})$ come due spostamenti: $+\tfrac{8}{12}$ da 0, poi $-\tfrac{9}{12}$. Gli spostamenti arrivano a $-\tfrac{1}{12}$.
:::

Gli spostamenti sono quelli del Capitolo 3, con passi di un dodicesimo al posto di passi di 1. Quindi le regole per i numeri interi dovrebbero funzionare ancora. E in effetti funzionano.

::: proposition prop:rq-add-rules (Le regole per addizione e sottrazione)
Le regole dei Capitoli 3 e 4 valgono per tutti i numeri razionali:

1. Per sommare due numeri con lo stesso segno, somma i loro valori assoluti e mantieni il segno.
2. Per sommare due numeri con segni diversi, sottrai il valore assoluto minore dal maggiore e prendi il segno del numero con il valore assoluto maggiore.
3. Per sottrarre un numero, somma il suo opposto: $p - q = p + (-q)$.
:::

::: proof
Nei Capitoli 3 e 4 le regole seguivano dalle proprietà dell'addizione, da $q + (-q) = 0$, e dal significato della sottrazione come numero mancante. Il Capitolo 3 ha mostrato che le proprietà dell'addizione valgono anche per frazioni e numeri decimali, con spostamenti sulla retta. Le dimostrazioni non usavano altro, e in particolare non usavano il fatto che i numeri fossero interi. Quindi le stesse dimostrazioni valgono, parola per parola, per tutti i numeri razionali.
:::

Con le frazioni c'è uno strumento in più. Con un denominatore positivo comune $d$, i numeratori sono numeri interi, e
$$\frac{a}{d} + \frac{c}{d} = \frac{a + c}{d}.$$
Questo vale perché $\tfrac{a}{d}$ è $a$ passi di $\tfrac{1}{d}$, e $\tfrac{c}{d}$ è $c$ passi di $\tfrac{1}{d}$. Insieme sono $a + c$ passi di $\tfrac{1}{d}$. Quindi una somma di frazioni diventa una somma di numeri interi al numeratore.

::: example ex:rq-add (Somme e differenze)
1. $\tfrac{2}{3} - \tfrac{3}{4} = \tfrac{8}{12} - \tfrac{9}{12} = \tfrac{-1}{12} = -\tfrac{1}{12}$.
2. $\tfrac{3}{4} - \tfrac{5}{6} = \tfrac{9}{12} - \tfrac{10}{12} = -\tfrac{1}{12}$.
3. $-\tfrac{2}{5} + (-\tfrac{1}{10}) = \tfrac{-4}{10} + \tfrac{-1}{10} = \tfrac{-5}{10} = -\tfrac{1}{2}$.
4. $(-7) - (-3) = (-7) + 3 = -4$.
5. $-1.5 + 0.25 = -1.25$: i segni sono diversi, e $1.5 - 0.25 = 1.25$.
:::

::: example ex:rq-add-non (Un controesempio)
Leo scrive $(-\tfrac{1}{2}) + (-\tfrac{1}{3}) = -\tfrac{2}{5}$. Ha sommato i numeratori e ha sommato i denominatori. Ma due numeri negativi danno una somma più lontana da 0 di ciascuno dei due, e $-\tfrac{2}{5}$ sta tra $-\tfrac{1}{2}$ e $-\tfrac{1}{3}$. Con denominatore comune 6, la somma è $\tfrac{-3}{6} + \tfrac{-2}{6} = \tfrac{-5}{6}$.
:::

## Un metodo per ogni somma o differenza

::: example ex:rq-method-add (Sottrazione di una frazione negativa)
Calcola $-\tfrac{5}{6} - (-\tfrac{3}{8})$.

Passo 1. Trasforma la sottrazione nell'addizione dell'opposto: $-\tfrac{5}{6} - (-\tfrac{3}{8}) = -\tfrac{5}{6} + \tfrac{3}{8}$.

Passo 2. Trova un denominatore comune. $\operatorname{lcm}(6, 8) = 24$, quindi $-\tfrac{5}{6} = \tfrac{-20}{24}$ e $\tfrac{3}{8} = \tfrac{9}{24}$.

Passo 3. Somma i numeratori come numeri interi: $(-20) + 9 = -11$.

Passo 4. Quindi la risposta è $\tfrac{-11}{24} = -\tfrac{11}{24}$. Controlla l'ordine di grandezza: $-\tfrac{5}{6}$ è circa $-0.83$, e $\tfrac{3}{8} = 0.375$. La somma è circa $-0.46$, e $-\tfrac{11}{24}$ è circa $-0.46$.
:::

::: pitfall pit:rq-numerator-sign (Prima metti il segno al numeratore)
In $-\tfrac{3}{4} + \tfrac{1}{6}$, scrivi $-\tfrac{3}{4} = \tfrac{-9}{12}$ prima di sommare. Poi $\tfrac{-9}{12} + \tfrac{2}{12} = \tfrac{-7}{12}$. Un errore comune è $\tfrac{9}{12} + \tfrac{2}{12} = \tfrac{11}{12}$ con un segno meno aggiunto davanti alla fine, che dà $-\tfrac{11}{12}$. I due numeri hanno segni diversi, quindi i loro valori assoluti si sottraggono, non si sommano.
:::

::: check chk:rq-adding-rationals
1. Calcola $\tfrac{1}{4} - \tfrac{2}{3}$ e $-\tfrac{1}{4} - \tfrac{2}{3}$.
2. Calcola $-2\tfrac{1}{2} + 1\tfrac{3}{4}$.
3. La temperatura è $-1.8$ gradi e sale di 2.5 gradi. Qual è la nuova temperatura?
4. Senza fare calcoli, $-\tfrac{5}{7} + \tfrac{2}{3}$ è positivo o negativo? Perché?
:::
