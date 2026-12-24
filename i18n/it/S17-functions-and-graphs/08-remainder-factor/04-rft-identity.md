---
title: Polinomi uguali
source: content/S17-functions-and-graphs/08-remainder-factor/04-rft-identity.md
source_hash: "b969e9e1"
translator: agent
reviewed_by: ""
---

In S15, Capitolo 3 ci siamo posti una domanda. Due polinomi in forma standard con gli stessi coefficienti hanno lo stesso valore per ogni numero. Se due polinomi hanno lo stesso valore per ogni numero, hanno gli stessi coefficienti? S15 lo ha dimostrato per i polinomi di primo grado e per quelli di secondo grado con l'aiuto del Capitolo 6 (@exr:poly-equal-quadratic). Lì abbiamo affermato che la risposta è sì per tutti i polinomi, ma non abbiamo dimostrato il caso generale. Ora possiamo dimostrarlo, e basta molto meno: è sufficiente che i valori siano uguali in pochi numeri.

## Il teorema di identità

::: theorem thm:rft-identity (Polinomi che coincidono in abbastanza numeri)
Siano $p$ e $q$ polinomi, ciascuno nullo o di grado al massimo $n$. Supponiamo che $p(a) = q(a)$ per $n + 1$ numeri $a$ distinti. Allora $p$ e $q$ hanno gli stessi coefficienti. In particolare, due polinomi che hanno lo stesso valore per ogni numero hanno gli stessi coefficienti.
:::

::: proof
Sia $d = p - q$. Per la @prop:poly-degree-sum, $d$ è 0 oppure ha grado al massimo $n$. In ciascuno degli $n + 1$ numeri $a$ si ha $d(a) = p(a) - q(a) = 0$. Quindi $d$ ha $n + 1$ radici distinte, più di $n$. Per il @cor:rft-zero, $d$ è il polinomio nullo. Quindi ogni coefficiente di $p$ meno il coefficiente corrispondente di $q$ è 0, e i coefficienti sono uguali.

Per l'ultima frase, sia $n$ il maggiore dei due gradi, oppure 0 se entrambi sono 0. Valori uguali per ogni numero danno valori uguali in $n + 1$ numeri distinti, come $0, 1, \ldots, n$.
:::

Un'uguaglianza come $(x + 1)^2 = x^2 + 2x + 1$, vera per ogni numero $x$, è un'*identità*. Il teorema dice che un'identità tra polinomi equivale all'uguaglianza dei coefficienti. Quindi esiste una sola forma standard di un polinomio: non possiamo scrivere la stessa funzione con due elenchi diversi di coefficienti.

Il numero $n + 1$ non si può ridurre. Due polinomi di grado al massimo $n$ possono coincidere in $n$ numeri e restare comunque diversi.

::: example ex:rft-agree
Questo è un controesempio. I polinomi $x^3$ e $x$ hanno gli stessi valori in $-1$, 0 e 1 (@fig:rft-agree). Hanno coefficienti diversi. Non c'è contraddizione: hanno grado al massimo 3, quindi il teorema richiede quattro numeri, e nel quarto numero 2 si ottiene $8 \ne 2$. Allo stesso modo, $x^2$ e $3x - 2$ coincidono in 1 e 2, e sono polinomi diversi di grado al massimo 2.
:::

::: figure fig:rft-agree {fig=s17-rft-agree width=0.8}
I grafici di $y = x^3$ e $y = x$. Si incontrano in tre punti, sopra $-1$, 0 e 1, e in nessun altro punto. Due polinomi di grado al massimo 3 che coincidono in tre numeri possono essere diversi.
:::

## Confronto dei coefficienti

Il teorema dà un metodo per trovare numeri incogniti. Supponiamo di voler scrivere un polinomio in una data forma con coefficienti incogniti. Sviluppiamo la forma, e il teorema di identità dice che i coefficienti di ogni potenza di $x$ devono coincidere. Si ottiene un'equazione per ogni potenza.

::: definition def:rft-undetermined (Il metodo dei coefficienti indeterminati)
Il **metodo dei coefficienti indeterminati** trova numeri incogniti in un'identità tra polinomi. Scrivi entrambi i membri in forma standard e poni uguali i coefficienti di ogni potenza di $x$. Invece di un coefficiente, si possono anche confrontare i valori in numeri scelti da noi.
:::

Entrambe le forme del metodo si basano sul @thm:rft-identity. Coefficienti uguali danno lo stesso polinomio. Anche valori uguali in abbastanza numeri danno lo stesso polinomio.

::: example ex:rft-shift-form
Scrivi $x^2 + 5x + 7$ in potenze di $x + 1$, cioè come $a(x + 1)^2 + b(x + 1) + c$. Sviluppa:
$$ a(x + 1)^2 + b(x + 1) + c = a\,x^2 + (2a + b)\,x + (a + b + c). $$
I coefficienti devono essere quelli di $x^2 + 5x + 7$, quindi
$$ a = 1, \qquad 2a + b = 5, \qquad a + b + c = 7. $$
Quindi $a = 1$, $b = 3$ e $c = 3$, e $x^2 + 5x + 7 = (x + 1)^2 + 3(x + 1) + 3$.
:::

Un confronto tra valori è spesso più rapido. Qui $x = -1$ annulla due termini e dà subito $c = (-1)^2 + 5(-1) + 7 = 3$.

::: example ex:rft-partial
Trova i numeri $A$ e $B$ tali che
$$ \frac{1}{x(x + 1)} = \frac{A}{x} + \frac{B}{x + 1} \quad \text{per ogni } x \ne 0, -1. $$
Moltiplica per $x(x + 1)$: dobbiamo avere $1 = A(x + 1) + Bx$ per ogni $x \ne 0, -1$. Entrambi i membri sono il polinomio nullo o di grado al massimo 1, e coincidono in molti numeri, quindi per il @thm:rft-identity sono lo stesso polinomio. Ora coincidono per ogni numero, anche in 0 e $-1$. Con $x = 0$ si ottiene $1 = A$. Con $x = -1$ si ottiene $1 = -B$, quindi $B = -1$. Quindi
$$ \frac{1}{x(x + 1)} = \frac{1}{x} - \frac{1}{x + 1}. $$
:::

Il passo «ora coincidono per ogni numero» richiede il teorema. L'equazione $1 = A(x + 1) + Bx$ all'inizio era vera solo per $x \ne 0, -1$. Senza il teorema di identità non potremmo porvi $x = 0$.

Questa forma è utile per le somme. Per esempio,
$$ \frac{1}{1 \cdot 2} + \frac{1}{2 \cdot 3} + \cdots + \frac{1}{99 \cdot 100} = \left(1 - \frac{1}{2}\right) + \left(\frac{1}{2} - \frac{1}{3}\right) + \cdots + \left(\frac{1}{99} - \frac{1}{100}\right) = 1 - \frac{1}{100}. $$
Tutti i termini intermedi si annullano, e la somma è $\frac{99}{100}$.

::: example ex:rft-cubic-form
Trova i numeri $a$, $b$, $c$ e $d$ tali che $x^3 = a(x - 1)^3 + b(x - 1)^2 + c(x - 1) + d$. Poniamo $t = x - 1$, quindi $x = t + 1$:
$$ (t + 1)^3 = t^3 + 3t^2 + 3t + 1. $$
Entrambi i membri sono polinomi in $t$, e il teorema di identità dà $a = 1$, $b = 3$, $c = 3$ e $d = 1$. Verifica con $x = 2$: $1 + 3 + 3 + 1 = 8 = 2^3$.
:::

## Identità ed equazioni

Un'identità è vera per ogni numero, e un'equazione è vera per alcuni numeri. Il metodo confronta i coefficienti solo per un'identità.

::: pitfall pit:rft-compare
L'equazione $x^2 = 3x - 2$ è vera per $x = 1$ e $x = 2$. Non confrontare qui i coefficienti: $1 = 0$ per $x^2$ è falso, ma l'equazione ha comunque delle radici. Confronta i coefficienti solo quando i due membri devono coincidere per ogni numero, o per più numeri del grado.
:::

::: check chk:rft-identity
1. Trova $a$, $b$ e $c$ tali che $a(x - 2)^2 + b(x - 2) + c = x^2 - x + 1$ per ogni $x$.
2. Due polinomi di grado al massimo 4 coincidono in 0, 1, 2, 3 e 4. Sono uguali? E se coincidono solo in 0, 1, 2 e 3?
3. Trova $A$ e $B$ tali che $\frac{3}{x(x + 3)} = \frac{A}{x} + \frac{B}{x + 3}$.
:::
