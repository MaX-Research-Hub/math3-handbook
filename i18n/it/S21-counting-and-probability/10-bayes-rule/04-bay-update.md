---
title: "Imparare da più indizi"
source: content/S21-counting-and-probability/10-bayes-rule/04-bay-update.md
source_hash: "3cd00f30"
translator: agent
reviewed_by: ""
---

Un medico che riceve un risultato positivo per una malattia rara spesso chiede un secondo test. Dopo il primo test, la probabilità della malattia era circa il 15%. Qual è dopo un secondo risultato positivo? Il teorema di Bayes risponde di nuovo alla domanda, con un nuovo punto di partenza.

## Un secondo test

Prima del primo test, la probabilità della malattia era la prevalenza. Dopo il primo test, è $P(I \mid T)$. Per il secondo test, questo nuovo numero prende il posto della prevalenza. La probabilità prima del risultato si chiama probabilità a priori, e la probabilità dopo il risultato si chiama probabilità a posteriori. La probabilità a posteriori di un passo è la probabilità a priori del passo successivo.

Questo funziona quando i due risultati sono indipendenti per ogni persona malata e per ogni persona sana. Per esempio, il secondo test può essere un test diverso, eseguito in un laboratorio diverso. In questa sezione supponiamo che sia così.

::: example ex:bay-second (Due risultati positivi)
Prendi il test dell'@ex:bay-table, con sensibilità del 90% e specificità del 95%. Dopo un risultato positivo, $P(I \mid T) = \frac{90}{585} = \frac{2}{13}$. Dopo un secondo risultato positivo,
$$ P(I \mid T_1 \cap T_2) = \frac{0.9 \cdot \frac{2}{13}}{0.9 \cdot \frac{2}{13} + 0.05 \cdot \frac{11}{13}} = \frac{1.8}{1.8 + 0.55} = \frac{36}{47} \approx 0.77. $$
Un conteggio diretto dà lo stesso risultato. Prendi 1 000 000 di persone. Delle 10 000 persone malate, 9000 hanno un primo risultato positivo e 8100 di queste hanno un secondo risultato positivo. Delle 990 000 persone sane, 49 500 hanno un primo risultato positivo e 2475 di queste hanno un secondo risultato positivo. Quindi $\frac{8100}{8100 + 2475} = \frac{8100}{10\,575} = \frac{36}{47}$.
:::

Un risultato positivo ha alzato la probabilità dall'1% a circa il 15%. Un secondo risultato positivo la alza a circa il 77%, e un terzo a circa il 98%. La @fig:bay-update mostra i passi.

::: figure fig:bay-update {fig=s21-bay-update width=0.75}
La probabilità della malattia prima di qualsiasi test e dopo uno, due e tre risultati positivi, per il test con sensibilità del 90% e specificità del 95% e con prevalenza dell'1%. Le barre sono 0.01, circa 0.15, circa 0.77 e circa 0.98.
:::

::: pitfall pit:bay-same-cause (Risultati non indipendenti)
Se il secondo test ripete il primo sullo stesso campione di sangue nello stesso laboratorio, un errore può derivare da una causa che resta la stessa. Un esempio è una sostanza nel sangue della persona. Allora una persona sana con un falso positivo ha molte probabilità di avere anche un secondo falso positivo. La regola dell'@ex:bay-second dà allora una probabilità troppo alta. Due risultati con la stessa causa contano quasi come un solo risultato.
:::

## La quota (odds)

I passi dell'@ex:bay-second sono più semplici con la **quota**, in inglese *odds*.

::: definition def:bay-odds (Quota (odds)) {lean="none: the school name for the quotient P(A) / P(A^c)"}
Sia $A$ un evento con $P(A) < 1$. La quota di $A$ è il numero
$$ \frac{P(A)}{P(A^{c})} = \frac{P(A)}{1 - P(A)}. $$
Spesso scriviamo la quota $\frac{a}{b}$ come «$a$ a $b$». Per un test con probabilità $P(T \mid I^{c}) > 0$ di falso positivo, il **rapporto di verosimiglianza** di un risultato positivo è il numero $\frac{P(T \mid I)}{P(T \mid I^{c})}$, cioè la sensibilità divisa per il tasso di falsi positivi.
:::

La quota $a$ a $b$ dà la probabilità $\frac{a}{a + b}$. Per esempio, una probabilità di $\frac{1}{4}$ dà la quota 1 a 3, e la quota 2 a 11 dà la probabilità $\frac{2}{13}$.

::: theorem thm:bay-odds (Teorema di Bayes con la quota) {lean="none: a quotient of two cases of Bayes' rule in a finite probability space"}
Siano $0 < P(I) < 1$, $P(T) > 0$ e $P(T \mid I^{c}) > 0$. Allora
$$ \frac{P(I \mid T)}{P(I^{c} \mid T)} = \frac{P(T \mid I)}{P(T \mid I^{c})} \cdot \frac{P(I)}{P(I^{c})}. $$
A parole, la quota dopo il risultato è il prodotto del rapporto di verosimiglianza per la quota prima del risultato.
:::

::: proof
Per il @thm:cnd-swap, $P(I \mid T) \cdot P(T) = P(T \mid I) \cdot P(I)$ e $P(I^{c} \mid T) \cdot P(T) = P(T \mid I^{c}) \cdot P(I^{c})$. Il secondo numero è positivo. Dividiamo la prima equazione per la seconda. Il fattore $P(T)$ si semplifica.
:::

::: example ex:bay-odds-steps (I passi con la quota)
Per il test con sensibilità del 90% e specificità del 95%, il rapporto di verosimiglianza di un risultato positivo è $\frac{0.9}{0.05} = 18$. La prevalenza dell'1% dà la quota 1 a 99.

- Dopo un risultato positivo: $18 \cdot \frac{1}{99} = \frac{2}{11}$, la quota 2 a 11, quindi la probabilità è $\frac{2}{13}$.
- Dopo due risultati positivi: $18 \cdot \frac{2}{11} = \frac{36}{11}$, quindi la probabilità è $\frac{36}{47}$.
- Dopo tre risultati positivi: $18 \cdot \frac{36}{11} = \frac{648}{11}$, quindi la probabilità è $\frac{648}{659} \approx 0.98$.

Ogni risultato positivo moltiplica la quota per 18.
:::

Un risultato negativo ha rapporto di verosimiglianza $\frac{P(T^{c} \mid I)}{P(T^{c} \mid I^{c})} = \frac{0.1}{0.95} = \frac{2}{19}$, che è minore di 1. Divide la quota per 9.5. Un risultato con rapporto di verosimiglianza pari a 1 non cambia la quota. Un risultato di questo tipo non ci dice niente sulla malattia.

::: check chk:bay-update
1. Trasforma le probabilità $\frac{1}{5}$ e $\frac{9}{10}$ in quote, e la quota 3 a 7 in una probabilità.
2. Un test ha sensibilità dell'80% e specificità del 90%. Trova il rapporto di verosimiglianza di un risultato positivo e di uno negativo.
3. Con il test della domanda 2 e la prevalenza del 5%, trova la probabilità della malattia dopo due risultati positivi, usando la quota.
:::
