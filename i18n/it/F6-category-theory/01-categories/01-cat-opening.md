---
title: Una figura in quattro libri
source: content/F6-category-theory/01-categories/01-cat-opening.md
source_hash: "e66c554d"
translator: agent
reviewed_by: ""
---

Questa sezione legge i quattro pannelli della @fig:cat-opening uno alla volta, con gli elementi reinseriti. Poi rimuove di nuovo gli elementi e chiede che cosa resta. La risposta è la definizione della sezione successiva.

## Il gruppo libero

Sia $S = \{a, b\}$ e sia $G = S_3$. Manda $a$ nella trasposizione $(1\,2)$ e $b$ nel ciclo $(1\,2\,3)$. A3 ha dimostrato che questa applicazione $f \colon S \to G$ si estende a un unico omomorfismo $\varphi \colon F(S) \to G$ (@thm:pres-universal). L'estensione è obbligata. Una parola come $a b^{-1} a$ deve andare in $(1\,2)(1\,2\,3)^{-1}(1\,2)$, poiché $\varphi$ rispetta i prodotti e gli inversi. La dimostrazione in A3 ha mostrato che questo valore obbligato è ben definito sulle parole ridotte e rispetta i prodotti.

Il pannello (a) della figura disegna l'enunciato con tre frecce. La freccia $S \to F(S)$ manda ogni lettera nella parola di lunghezza uno. La freccia $f \colon S \to G$ è data. La freccia tratteggiata $\varphi$ è l'omomorfismo che esiste ed è unico, e il triangolo dice $\varphi(s) = f(s)$ per ogni $s \in S$. Compaiono due tipi di freccia: funzioni tra insiemi e omomorfismi tra gruppi. Annotiamo questo aspetto e ci torneremo nel Capitolo 6.

## L'anello dei polinomi

Sia $R = \mathbb{Z}$, sia $S = \mathbb{Z}/7$, sia $\psi \colon \mathbb{Z} \to \mathbb{Z}/7$ la riduzione modulo $7$, e sia $s = 3$. A4 ha dimostrato che esiste esattamente un omomorfismo di anelli $\Phi \colon \mathbb{Z}[x] \to \mathbb{Z}/7$ che coincide con $\psi$ sulle costanti e manda $x$ in $3$ (@prop:pring-universal). È la valutazione in $3$ seguita dalla riduzione:
$$ \Phi(x^2 + 1) = 3^2 + 1 = 10 = 3 \text{ in } \mathbb{Z}/7 . $$
Anche qui il valore è obbligato. Un omomorfismo di anelli rispetta somme e prodotti, quindi il suo valore su $a_0 + a_1 x + \dots + a_m x^m$ è noto appena si conoscono i suoi valori sulle costanti e su $x$. Il pannello (b) disegna l'enunciato come un triangolo, con l'inclusione $\mathbb{Z} \to \mathbb{Z}[x]$, la $\psi$ data e la $\Phi$ tratteggiata.

## Il prodotto degli spazi

Sia $Z = [0, 2\pi]$ e sia $X = Y = \mathbb{R}$, e prendi le applicazioni continue $\cos \colon Z \to X$ e $\sin \colon Z \to Y$. L'applicazione $t \mapsto (\cos t, \sin t)$ va da $Z$ a $X \times Y$ e percorre la circonferenza goniometrica. G1 ha dimostrato che un'applicazione in un prodotto è continua esattamente quando le sue coordinate sono continue (@thm:spq-product-universal). Quindi questa applicazione è continua. Inoltre è l'unica applicazione $h$ tale che $p_1 \circ h = \cos$ e $p_2 \circ h = \sin$, poiché un punto di $X \times Y$ è determinato dalle sue due coordinate. Il pannello (c) disegna $h$ come freccia tratteggiata, con le due proiezioni $p_1$ e $p_2$ uscenti da $X \times Y$.

## L'estremo superiore

Ordina i divisori di $12$ per divisibilità: $a \le c$ quando $a$ divide $c$. L'estremo superiore di $4$ e $6$ è $12$, il loro minimo comune multiplo. F1 ha definito l'estremo superiore mediante due condizioni: è un maggiorante ed è minore o uguale a ogni maggiorante (@def:least-upper-bound). Scrivi $a \vee b$ per indicarlo. La seconda condizione dice: se $a \le c$ e $b \le c$, allora $a \vee b \le c$. Il pannello (d) disegna le relazioni $a \le c$ e $b \le c$ come frecce, e $a \vee b \le c$ come freccia tratteggiata. Qui c'è al massimo una freccia tra due elementi, quindi l'unicità è gratuita e solo l'esistenza dice qualcosa.

## Che cosa condividono le quattro figure

Ogni enunciato ha la stessa forma.

1. Alcuni oggetti sono dati: un insieme e un gruppo, due anelli, tre spazi, tre elementi di un insieme parzialmente ordinato.
2. Alcune frecce tra essi sono date.
3. Poi esiste un'altra freccia, ed è l'unica freccia che rende commutativi i triangoli.

Per enunciare questa forma una volta per tutte e quattro le situazioni, serve un contesto con oggetti, frecce tra essi e un modo di comporre due frecce. Serve anche la regola «il triangolo commuta», che significa che due percorsi attorno alla figura danno la stessa freccia. Nient'altro entra nelle quattro figure.

Che cosa hanno in comune le frecce? Un omomorfismo di gruppi, un omomorfismo di anelli, un'applicazione continua e una relazione $a \le c$ sono cose diverse. Ma in ogni caso:

1. due frecce $X \to Y$ e $Y \to Z$ danno una freccia $X \to Z$;
2. questa composizione è associativa;
3. ogni oggetto ha una freccia verso sé stesso che non cambia nulla quando la si compone.

Per le applicazioni questi fatti sono l'associatività della composizione e l'applicazione identità. Per un insieme parzialmente ordinato sono la transitività e la riflessività. La sezione successiva prende questi tre fatti come definizione di categoria. Nel linguaggio delle categorie, le quattro frecce tratteggiate sono quattro casi di un'unica nozione, la proprietà universale del Capitolo 4.

## La domanda del libro

Le quattro dimostrazioni nei libri precedenti avevano dettagli diversi. La dimostrazione per il gruppo libero lavorava con le parole ridotte, e quella per l'anello dei polinomi lavorava con i coefficienti. Questo libro chiede quali parti di una simile dimostrazione dipendono dagli elementi e quali dipendono solo dalle frecce.

Una parte che dipende solo dalle frecce si può dimostrare una volta e usare in ogni categoria. Ecco un primo esempio, che il Capitolo 4 dimostra con il lemma di Yoneda. Prendi due oggetti con la stessa proprietà universale, per esempio due gruppi che soddisfano entrambi l'enunciato del gruppo libero su $S$. Allora esiste esattamente un isomorfismo tra essi che rispetta le frecce date. Quella singola dimostrazione copre i gruppi liberi, gli anelli di polinomi, i prodotti di spazi e gli estremi superiori.

Il prezzo è una nuova abitudine. Una freccia non è sempre una funzione, e un oggetto non ha necessariamente elementi. Nella categoria di un insieme parzialmente ordinato una freccia è il fatto $a \le c$. Nella categoria di un gruppo c'è un solo oggetto e una freccia è un elemento del gruppo. Gli esempi nella @sec:cat-small rendono concreti questi casi.

::: check chk:cat-opening
1. Nel pannello (a), quanto vale $\varphi(a b)$, come permutazione di $\{1, 2, 3\}$?
2. Nel pannello (b), quanto vale $\Phi(x^3 + 2x)$ in $\mathbb{Z}/7$?
3. Nel pannello (d), con $a = 2$ e $b = 3$ tra i divisori di $12$, quanto vale $a \vee b$ e quali $c$ soddisfano $a \le c$ e $b \le c$?
:::
