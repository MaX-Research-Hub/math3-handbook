---
title: Un piano per scomporre
source: content/S15-polynomials-and-quadratic-equations/05-factoring/05-fac-strategy.md
source_hash: "91ac4bf6"
translator: agent
reviewed_by: ""
---

Scomponi $2x^3 - 18x$. Uno studente vede il fattore comune $2x$ e scrive $2x\left(x^2 - 9\right)$. Ha finito? No: la parentesi è una differenza di quadrati, quindi
$$ 2x^3 - 18x = 2x(x + 3)(x - 3). $$
Ora nessun fattore si può scomporre oltre. Una scomposizione è completa solo quando si ricontrolla ogni fattore.

::: definition def:fac-complete (Polinomio scomposto completamente)
Un polinomio a coefficienti interi è **scomposto completamente** quando è scritto come prodotto di un intero e di polinomi a coefficienti interi, con due condizioni. I coefficienti di ogni fattore polinomiale non hanno un divisore comune maggiore di 1. Nessun fattore polinomiale è prodotto di due polinomi di grado inferiore a coefficienti interi.
:::

Quindi $2x\left(x^2 - 9\right)$ non è scomposto completamente, perché $x^2 - 9 = (x + 3)(x - 3)$. Il prodotto $2x(x + 3)(x - 3)$ è scomposto completamente: un fattore di grado 1 non si può spezzare in fattori di grado inferiore. Il fattore numerico 2 è stato raccolto; scomporre i numeri in fattori primi è un'altra questione.

## Il piano

Il piano della @fig:fac-plan ordina i metodi di questo capitolo.

1. Raccogli il massimo comun divisore di tutti i termini. Se il coefficiente direttore è negativo, raccogli un fattore negativo.
2. Conta i termini della parentesi. Due termini: prova la differenza di quadrati e la somma o differenza di due cubi. Tre termini: prova un quadrato perfetto, poi la regola della somma e del prodotto, oppure la scissione del termine centrale. Quattro termini: prova il raccoglimento parziale.
3. Ricontrolla ogni nuovo fattore e ripeti per lui il passo 2.
4. Verifica svolgendo il prodotto.

::: figure fig:fac-plan {fig=s15-fac-plan width=1}
Un piano per scomporre. Prima raccogli il fattore comune. Poi il numero di termini sceglie il metodo: due termini, tre termini o quattro termini. Ogni nuovo fattore rientra nel piano, e la risposta si verifica svolgendo il prodotto.
:::

::: example ex:fac-plan
(a) $3x^3 - 3x^2 - 18x = 3x\left(x^2 - x - 6\right) = 3x(x - 3)(x + 2)$. Il passo 1 raccoglie $3x$; la parentesi ha tre termini, e la coppia $-3$, $2$ ha prodotto $-6$ e somma $-1$.

(b) $x^4 - 13x^2 + 36$. Con $t = x^2$ si ha $t^2 - 13t + 36 = (t - 4)(t - 9)$. Quindi $x^4 - 13x^2 + 36 = \left(x^2 - 4\right)\left(x^2 - 9\right) = (x - 2)(x + 2)(x - 3)(x + 3)$.

(c) $x^3 - x^2 - 4x + 4 = x^2(x - 1) - 4(x - 1) = (x - 1)\left(x^2 - 4\right) = (x - 1)(x - 2)(x + 2)$. Il raccoglimento parziale dà una differenza di quadrati, che il passo 3 individua.

(d) $-4a^2 + 24ab - 36b^2 = -4\left(a^2 - 6ab + 9b^2\right) = -4(a - 3b)^2$.

(e) $x^6 - 64$. Come differenza di quadrati, $\left(x^3 - 8\right)\left(x^3 + 8\right)$, e poi come due cubi:
$$ x^6 - 64 = (x - 2)\left(x^2 + 2x + 4\right)(x + 2)\left(x^2 - 2x + 4\right). $$
:::

In (e) siamo partiti dai quadrati. Si poteva partire anche dai cubi: $x^6 - 64 = \left(x^2\right)^3 - 4^3 = \left(x^2 - 4\right)\left(x^4 + 4x^2 + 16\right)$. Questo prodotto è corretto, ma non completo: la seconda parentesi si scompone in $\left(x^2 + 2x + 4\right)\left(x^2 - 2x + 4\right)$, cosa non facile da vedere. Quindi, quando valgono entrambe le regole, usa prima la differenza di quadrati.

::: pitfall pit:fac-not-complete
Una risposta come $\left(x^2 - 1\right)\left(x^2 + 4\right)$ per $x^4 + 3x^2 - 4$ è un prodotto corretto, ma non è completa: $x^2 - 1 = (x - 1)(x + 1)$. Ricontrolla ogni fattore prima di fermarti.
:::

## Trinomi che non si scompongono

Come facciamo a sapere che un trinomio non si scompone? Una ricerca fallita non è una dimostrazione, a meno che la ricerca non copra tutti i casi. Per gli interi i casi sono finiti.

::: proposition prop:fac-no-integer-factors
Non esistono interi $p$ e $q$ tali che $x^2 + x + 1 = (x + p)(x + q)$ per ogni $x$.
:::

::: proof
Supponiamo che due interi $p$ e $q$ di questo tipo esistano. Per la @prop:fac-monic, $p + q = 1$ e $pq = 1$. Gli unici interi con prodotto 1 sono $p = q = 1$ e $p = q = -1$. Le loro somme sono $2$ e $-2$, e nessuna delle due vale 1. Questo contraddice $p + q = 1$, quindi $p$ e $q$ non esistono.
:::

La @fig:fac-fail mostra lo stesso fatto con le tessere. C'è una sola striscia $x$, quindi può stare lungo un solo lato del quadrato.

::: figure fig:fac-fail {fig=s15-fac-fail width=0.9}
Due tentativi di disporre le tessere di $x^2 + x + 1$ come rettangolo. (a) Il quadrato e la striscia formano un rettangolo $x$ per $x + 1$, e il quadratino avanza. (b) Con il quadratino nell'angolo, manca una seconda striscia (tratteggiata): sarebbero le tessere di $(x + 1)^2 = x^2 + 2x + 1$.
:::

Per la @prop:fac-split-converse vale lo stesso per ogni scomposizione $(px + q)(rx + s)$ con interi: la ricerca sulle coppie con prodotto $ac$ è finita. Infatti $x^2 + x + 1$ non ha alcun fattore $x - r$ con un numero qualsiasi $r$, nemmeno una frazione o un radicale. Con un fattore di questo tipo il valore per $x = r$ sarebbe 0. Ma se si sviluppa si vede che $x^2 + x + 1 = \left(x + \frac{1}{2}\right)^2 + \frac{3}{4}$, e un quadrato non è mai negativo, quindi il valore è sempre almeno $\frac{3}{4}$. Il Capitolo 7 mostra come trovare questa forma, e il Capitolo 8 dà un criterio per tutti i trinomi.

Che cosa conta come «scomposto» dipende dai numeri che ammettiamo. Con gli interi, $x^2 - 2$ non si scompone: le coppie con prodotto $-2$ sono $1, -2$ e $-1, 2$, con somme $-1$ e $1$, non 0. Con i radicali si scompone: $x^2 - 2 = \left(x + \sqrt{2}\right)\left(x - \sqrt{2}\right)$. In questo capitolo «scomporre» significa «scomporre con gli interi», salvo diversa indicazione.

## A cosa serve scomporre

Un prodotto si legge più facilmente di una somma. Ecco tre usi che tornano nei capitoli successivi.

::: example ex:fac-uses
(a) Frazioni. Per $x \ne 3$ e $x \ne -3$,
$$ \frac{x^2 - 5x + 6}{x^2 - 9} = \frac{(x - 2)(x - 3)}{(x + 3)(x - 3)} = \frac{x - 2}{x + 3}. $$
Possiamo semplificare $x - 3$ solo dove non vale 0.

(b) Valori. $x^2 + 5x + 6 = (x + 2)(x + 3)$ vale 0 in $x = -2$ e in $x = -3$. Il Capitolo 6 mostra che non esistono altri valori di $x$ con questa proprietà.

(c) Segni. $x^2 - 4 = (x + 2)(x - 2)$ è negativo esattamente quando i due fattori hanno segni opposti, cioè quando $-2 < x < 2$.
:::

::: check chk:fac-strategy
1. Scomponi completamente: $5x^3 - 20x$, $2x^3 + 4x^2 - 30x$ e $x^4 - 1$.
2. Scomponi completamente: $x^3 + 2x^2 - 9x - 18$.
3. Uno studente scompone $x^4 - 16$ come $\left(x^2 - 4\right)\left(x^2 + 4\right)$. La risposta è completa?
4. Dimostra che $x^2 + 5$ non si scompone come $(x + p)(x + q)$ con $p$ e $q$ interi.
:::
