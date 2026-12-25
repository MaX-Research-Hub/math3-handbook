---
title: Negare gli enunciati con quantificatori
source: content/F1-proofs/02-quantifiers/03-negating-quantifiers.md
source_hash: "141e327c"
translator: agent
reviewed_by: ""
---

Un insegnante dice: «Tutti gli studenti hanno superato l'esame». Tu sai che non è vero. Che cosa sai? Non che tutti gli studenti sono stati bocciati. Sai solo che almeno uno studente non lo ha superato. La negazione di «tutti gli studenti hanno superato l'esame» è «alcuni studenti non hanno superato l'esame». Allo stesso modo, la negazione di «alcuni studenti hanno preso il voto massimo» non è «alcuni studenti non hanno preso il voto massimo». È «nessuno studente ha preso il voto massimo», cioè «tutti gli studenti hanno preso meno del voto massimo».

Quindi un «non» davanti a un quantificatore trasforma «per ogni» in «esiste» ed «esiste» in «per ogni», e si sposta all'interno, sul predicato. Ecco la regola in simboli.

::: proposition prop:negate-forall (Negazione di «per ogni»)
Sia $P(x)$ un predicato su un dominio $D$. Allora $\neg \, \forall x \, P(x)$ e $\exists x \, \neg P(x)$ hanno lo stesso valore di verità.
:::

::: proof
L'enunciato $\forall x \, P(x)$ è falso esattamente quando $P(a)$ è falso per almeno un oggetto $a$ di $D$. Questo accade esattamente quando $\neg P(a)$ è vero per almeno un $a$, che è il significato di $\exists x \, \neg P(x)$.
:::

::: lean prop:negate-forall
:::

::: proposition prop:negate-exists (Negazione di «esiste»)
Sia $P(x)$ un predicato su un dominio $D$. Allora $\neg \, \exists x \, P(x)$ e $\forall x \, \neg P(x)$ hanno lo stesso valore di verità.
:::

::: proof
L'enunciato $\exists x \, P(x)$ è falso esattamente quando non esiste alcun oggetto $a$ di $D$ con $P(a)$ vero. Questo accade esattamente quando $P(a)$ è falso per ogni $a$, cioè quando $\neg P(a)$ è vero per ogni $a$. Questo è il significato di $\forall x \, \neg P(x)$.
:::

Sul dominio 1, 2, 3 le due proposizioni sono le leggi di De Morgan della @prop:de-morgan-logic:
$$ \neg \bigl( P(1) \wedge P(2) \wedge P(3) \bigr) \equiv \neg P(1) \vee \neg P(2) \vee \neg P(3) , $$
e lo stesso con «e» e «o» scambiati. Quindi la regola di scambio è la legge di De Morgan per una lunga «e» e una lunga «o». La @fig:quant-negation-swap la rappresenta come uno spostamento del segno $\neg$ da sinistra a destra, attraverso ogni quantificatore. A ogni passo il quantificatore cambia.

::: figure fig:quant-negation-swap {fig=f1-negation-swap width=0.9}
La regola di scambio. Il segno $\neg$ si sposta verso destra attraverso un quantificatore alla volta, e ogni quantificatore che attraversa cambia: $\forall$ diventa $\exists$ e $\exists$ diventa $\forall$. Alla fine il segno si trova davanti al predicato.
:::

## Negazioni a parole

Una negazione è utile solo quando riesci a leggerla. Spingi il «non» il più possibile verso l'interno, poi di' il risultato a parole semplici.

::: example ex:quant-negate-words (Negazioni di enunciati sui numeri)
1. «Ogni numero primo è dispari.» In simboli: $\forall n, \; n \text{ primo} \Rightarrow n \text{ dispari}$. La negazione è $\exists n, \; \neg(n \text{ primo} \Rightarrow n \text{ dispari})$. Per l'@ex:stmt-negate-implication, la negazione di un'implicazione è «l'ipotesi vale e la tesi no». Quindi la negazione è $\exists n, \; n \text{ primo} \wedge n \text{ pari}$: «alcuni numeri primi sono pari». Questa negazione è vera e 2 ne è un testimone. Quindi il primo enunciato è falso.
2. «Esiste un numero naturale massimo.» In simboli: $\exists m \in \mathbb{N}, \; \forall n \in \mathbb{N}, \; n \le m$. La negazione è $\forall m \in \mathbb{N}, \; \exists n \in \mathbb{N}, \; n > m$: «per ogni numero naturale ce n'è uno più grande». La negazione è vera: per ogni $m$, il numero $m + 1$ è più grande.
3. «Ogni numero reale $x > 0$ ha una radice quadrata in $\mathbb{Q}$.» La negazione è «alcuni numeri reali $x > 0$ non hanno radice quadrata in $\mathbb{Q}$». Il Capitolo 3 dimostra che $x = 2$ è un numero di questo tipo.
:::

Nel punto 2 il segno $\neg$ ha attraversato due quantificatori, ed entrambi sono cambiati. Questa è la regola generale: uno scambio per ogni quantificatore. Il predicato alla fine è anch'esso negato, e con esso ogni disuguaglianza: la negazione di $n \le m$ è $n > m$.

## La condizione resta

Con una condizione, come in $\forall x > 0, \; P(x)$, la regola di scambio agisce sul quantificatore e sul predicato, ma non sulla condizione. L'enunciato $\forall x > 0, \; P(x)$ significa $\forall x, \; x > 0 \Rightarrow P(x)$. La sua negazione è $\exists x, \; x > 0 \wedge \neg P(x)$, che è $\exists x > 0, \; \neg P(x)$. Allo stesso modo, la negazione di $\exists x > 0, \; P(x)$ è $\forall x > 0, \; \neg P(x)$.

::: pitfall pit:quant-negate-condition (Non negare la condizione)
La negazione di «per ogni $\varepsilon > 0$, $P(\varepsilon)$» è «per un certo $\varepsilon > 0$, non $P(\varepsilon)$». Non è «per un certo $\varepsilon \le 0$, non $P(\varepsilon)$». La condizione $\varepsilon > 0$ ti dice dove abita la lettera, e la negazione non sposta la lettera in una nuova posizione.
:::

::: pitfall pit:quant-not-all (Non tutti non significa nessuno)
«Non tutte le risposte sono giuste» è la negazione di «tutte le risposte sono giuste». Significa che almeno una risposta è sbagliata. Non significa che tutte le risposte sono sbagliate. La lingua di ogni giorno confonde le due cose: chi dice «tutte le risposte non sono giuste» spesso intende «non tutte le risposte sono giuste». In matematica, scrivi il «non» al suo posto, prima o dopo il quantificatore.
:::

::: check chk:quant-negation
1. Nega ogni enunciato, spingendo il «non» il più possibile verso l'interno. (a) $\forall x \in \mathbb{R}, \; x^2 > 0$. (b) $\exists n \in \mathbb{N}, \; n^2 = 2n$. (c) $\forall x > 0, \; \exists y > 0, \; y < x$.
2. Per ogni enunciato della domanda 1, è vero l'enunciato o la sua negazione? Dai un testimone o un controesempio.
3. Nega «ogni studente della classe ha letto almeno un libro di Tolstoj», a parole semplici.
:::
