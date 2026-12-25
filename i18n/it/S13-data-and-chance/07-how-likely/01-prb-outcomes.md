---
title: Esiti equiprobabili
source: content/S13-data-and-chance/07-how-likely/01-prb-outcomes.md
source_hash: "9e0bdd4d"
translator: agent
reviewed_by: ""
---

Leo lancia un dado. Il dado può mostrare 1, 2, 3, 4, 5 o 6, e nient'altro. Prima del lancio, nessuno sa quale numero uscirà. Leo non può nemmeno dire quale numero sia più probabile, perché le sei facce del dado sono uguali in tutto tranne che nei punti. Ogni faccia ha la stessa possibilità di finire in alto.

## Esiti

Un esperimento casuale è un'azione il cui risultato non possiamo prevedere, come un lancio di dado, un lancio di moneta o un'estrazione da un sacchetto. Ogni risultato possibile è un esito. Per descrivere un esperimento, elenchiamo prima tutti i suoi esiti.

- Un lancio di moneta ha due esiti: testa (T) e croce (C).
- Un lancio di dado ha sei esiti: 1, 2, 3, 4, 5 e 6.
- Un'estrazione dal sacchetto di Mai ha sei esiti, uno per ogni gettone. Se numeriamo i gettoni, gli esiti sono rosso 1, rosso 2, rosso 3, blu 1, blu 2 e verde.

L'elenco deve contenere ogni risultato possibile, e ogni risultato deve comparire una sola volta. Un elenco «1, 2, 3, 4, 5» per un dado è troppo corto. Un elenco «pari, 6, dispari» conta il 6 due volte, perché 6 è pari.

::: definition def:prb-equally-likely (Esiti equiprobabili) {lean="none: the school word for outcomes of an experiment of chance that all have the same chance, decided by symmetry and not by a formula"}
Gli esiti di un esperimento sono **esiti equiprobabili** quando nessun esito ha più possibilità di un altro.
:::

Decidiamo che gli esiti sono equiprobabili guardando come è fatto l'esperimento. Un dado è un cubo, e girando il cubo ogni faccia può prendere il posto di qualsiasi altra, quindi nessuna faccia è speciale. Una moneta ha due facce della stessa forma e massa. I gettoni di un sacchetto hanno la stessa grandezza e al tatto sono uguali, e scuotiamo il sacchetto prima di estrarre. Questi motivi non sono dimostrazioni. Sono un modello del dado, della moneta o del sacchetto reali. Il Capitolo 8 verifica il modello con esperimenti.

::: example ex:prb-cards (Una carta da 1 a 10)
Dieci carte portano i numeri da 1 a 10. Hanno la stessa grandezza e, dopo essere state mescolate bene, sono coperte. Mai prende una carta. Gli esiti sono i dieci numeri 1, 2, 3, ..., 10. Nessuna carta ha più possibilità di un'altra, quindi i dieci esiti sono equiprobabili.
:::

::: example ex:prb-pin (Un controesempio: una puntina da disegno)
Leo lascia cadere una puntina da disegno su un tavolo. La puntina si ferma con la punta in alto oppure su un fianco. Questi due esiti non sono equiprobabili, perché la puntina non è uguale dalle due parti: la testa tonda è pesante e la punta è sottile. Nessuno può ricavare la probabilità di «punta in alto» dalla forma della puntina. Il Capitolo 8 la trova con un esperimento.
:::

## Ruote con parti di grandezza diversa

Una ruota è un cerchio con una freccia che gira attorno al centro. Quando la freccia si ferma, indica una parte del cerchio. Parti della stessa grandezza hanno la stessa probabilità. Una parte più grande ha una probabilità maggiore. La @fig:prb-spinners mostra una ruota la cui parte rossa è metà del cerchio, e le cui parti blu e verde sono un quarto ciascuna.

::: figure fig:prb-spinners {fig=s13-prb-spinners width=0.9}
(a) Una ruota con tre parti. Il rosso (R) è metà del cerchio, e il blu (B) e il verde (V) sono un quarto ciascuno. I tre colori non sono equiprobabili. (b) La stessa ruota, con la metà rossa divisa in due quarti. Ora il cerchio ha quattro parti uguali, e le quattro parti sono esiti equiprobabili.
:::

I tre colori della ruota in (a) non sono equiprobabili: il rosso è due volte più probabile del blu. Ma possiamo dividere la metà rossa in due quarti, come in (b). Allora i quattro quarti sono quattro esiti equiprobabili, e il rosso ne occupa due. Questo trucco funziona per ogni ruota le cui parti sono frazioni semplici del cerchio.

::: example ex:prb-spinner-cut (Dividere una ruota in parti uguali)
Una ruota ha tre parti: il giallo è $\tfrac{1}{2}$ del cerchio, il bianco è $\tfrac{1}{3}$ e il nero è $\tfrac{1}{6}$. Trova gli esiti equiprobabili per questa ruota.

Passo 1. Scrivi le tre frazioni con uno stesso denominatore: $\tfrac{1}{2} = \tfrac{3}{6}$, $\tfrac{1}{3} = \tfrac{2}{6}$ e $\tfrac{1}{6} = \tfrac{1}{6}$.

Passo 2. Dividi il cerchio in 6 parti uguali, di $60^\circ$ ciascuna.

Passo 3. Il giallo occupa 3 parti, il bianco 2 e il nero 1. Verifica: $3 + 2 + 1 = 6$.

Le 6 parti sono esiti equiprobabili. Il giallo si verifica in 3 di esse, il bianco in 2 e il nero in 1.
:::

La stessa idea funziona per il sacchetto della pagina iniziale. I tre colori non sono equiprobabili, ma i sei gettoni sì. Quindi elenchiamo i gettoni, non i colori.

::: pitfall pit:prb-colours (Colori al posto dei gettoni)
Leo dice: «Il sacchetto ha gettoni rossi, blu e verdi. Quindi ci sono tre esiti e ogni colore ha probabilità $\tfrac{1}{3}$.» Ma nel sacchetto ci sono 3 gettoni rossi e 1 gettone verde, quindi il rosso è più probabile del verde. I colori non sono esiti equiprobabili. Prima di contare, chiediti: «Gli esiti della mia lista hanno tutti la stessa probabilità?». Se non è così, dividi la lista in esiti più piccoli ed equiprobabili, come i singoli gettoni o parti uguali di una ruota.
:::

::: check chk:prb-outcomes
1. Elenca gli esiti quando prendi una lettera della parola MATHS, dopo che le cinque lettere sono scritte su carte uguali.
2. Gli esiti «somma di 2» e «somma di 7» di due dadi sono equiprobabili? Usa le 36 possibilità di S8.
3. Una ruota è $\tfrac{3}{4}$ bianca e $\tfrac{1}{4}$ nera. In quante parti uguali dovresti dividerla, e quante di esse sono bianche?
4. Leo elenca gli esiti di un dado come «piccolo (1, 2, 3)», «grande (4, 5, 6)» e «sei». Che cosa c'è di sbagliato nel suo elenco?
:::
