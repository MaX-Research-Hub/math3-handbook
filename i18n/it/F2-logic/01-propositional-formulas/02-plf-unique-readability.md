---
title: Alberi di formazione e leggibilità unica
source: content/F2-logic/01-propositional-formulas/02-plf-unique-readability.md
source_hash: "dd2231c2"
translator: agent
reviewed_by: ""
---

Scrivi $p \wedge q \vee r$ senza parentesi. Può significare $((p \wedge q) \vee r)$ oppure $(p \wedge (q \vee r))$, e queste due formule assumono valori diversi quando $p$ vale 0 e $r$ vale 1: la prima vale 1 e la seconda vale 0. Un linguaggio in cui una stringa ha due significati è inutile per la logica. Le parentesi della @def:plf-formula servono proprio a impedire questo. In questa sezione dimostriamo che funziona: ogni formula si legge in un solo modo.

## Alberi di formazione

Una lettura di una formula è un albero. La radice contiene il connettivo applicato per ultimo, e i sottoalberi sotto di essa sono le letture delle parti.

::: definition def:plf-formation-tree (Albero di formazione)
Un **albero di formazione** è un albero finito con radice in cui ogni nodo ha un'etichetta e i suoi figli sono ordinati da sinistra a destra, come segue. Una foglia è etichettata da una variabile o da $\bot$. Un nodo etichettato $\neg$ ha un solo figlio. Un nodo etichettato da un connettivo binario ha due figli, uno sinistro e uno destro. La *stringa di un albero* è definita dal basso verso l'alto. Una foglia dà la sua etichetta. Un nodo $\neg$ il cui figlio ha stringa $\psi$ dà $\neg \psi$, e un nodo $\circ$ i cui figli hanno stringhe $\psi$ e $\chi$ dà $(\psi \circ \chi)$.
:::

::: lean def:plf-formation-tree
:::

La stringa di un albero di formazione è una formula. Ogni formula è la stringa di qualche albero di formazione: segui una sequenza di costruzione e costruisci un albero per ogni stringa a partire dagli alberi delle stringhe precedenti. La @fig:plf-opening mostra l'albero di $((p \wedge q) \to \neg r)$. La domanda è se una formula possa essere la stringa di due alberi diversi. Senza parentesi, le due letture di $p \wedge q \vee r$ sono due tali alberi. Con le parentesi, questo non può accadere.

## Conteggio delle parentesi

Per una stringa $\sigma$, sia $c(\sigma)$ il numero di parentesi aperte in $\sigma$ meno il numero di parentesi chiuse. Leggi una formula da sinistra a destra e tieni questo conteggio. La @fig:plf-parenthesis-count mostra il conteggio lungo una formula.

::: figure fig:plf-parenthesis-count {fig=f2-plf-parenthesis-count width=0.95}
Il conteggio $c$ di parentesi aperte meno chiuse lungo $((p \wedge q) \to \neg (r \vee p))$. L'altezza della linea sopra ogni simbolo è il conteggio del segmento iniziale che termina con quel simbolo. Il conteggio resta a 1 o più fino all'ultimo simbolo, dove diventa 0.
:::

::: lemma lem:plf-parenthesis-count (Conteggio delle parentesi)
Sia $\varphi$ una formula. Allora:

1. $c(\varphi) = 0$;
2. ogni segmento iniziale proprio non vuoto $\tau$ di $\varphi$ ha $c(\tau) > 0$, oppure è formato solo da simboli $\neg$.
:::

::: proof
Dimostriamo entrambe le affermazioni per tutte le formule per induzione forte sulla lunghezza di $\varphi$ (@thm:strong-induction). Sia dunque $\varphi$ una formula e supponiamo entrambe le affermazioni per tutte le formule più corte. Osserva che in entrambi i casi dell'affermazione 2, $c(\tau) \geq 0$. Per il @lem:plf-forms ci sono tre casi.

Se $\varphi$ è una variabile o $\bot$, allora $c(\varphi) = 0$, e $\varphi$ ha lunghezza 1, quindi non ha segmenti iniziali propri non vuoti.

Se $\varphi = \neg \psi$, allora $c(\varphi) = c(\psi) = 0$. Un segmento iniziale proprio non vuoto di $\varphi$ è $\neg$, oppure $\neg \tau$ con $\tau$ segmento iniziale proprio non vuoto di $\psi$. Nel secondo caso, $\tau$ ha $c(\tau) > 0$ oppure è formato solo da simboli $\neg$, per l'ipotesi su $\psi$; quindi lo stesso vale per $\neg \tau$.

Se $\varphi = (\psi \circ \chi)$, allora $c(\varphi) = 1 + c(\psi) + c(\chi) - 1 = 0$. Un segmento iniziale proprio non vuoto di $\varphi$ è uno tra
$$ (, \quad (\tau, \quad (\psi, \quad (\psi \circ, \quad (\psi \circ \tau', \quad (\psi \circ \chi , $$
dove $\tau$ e $\tau'$ sono segmenti iniziali propri non vuoti di $\psi$ e $\chi$. I loro conteggi sono $1$, $1 + c(\tau)$, $1$, $1$, $1 + c(\tau')$ e $1$, e ciascuno di questi è almeno 1, poiché $c(\tau) \geq 0$ e $c(\tau') \geq 0$.
:::

::: corollary cor:plf-no-prefix (Nessuna formula inizia un'altra)
Nessun segmento iniziale proprio di una formula è una formula.
:::

::: proof
La stringa vuota non è una formula, poiché una sequenza di costruzione non contiene stringhe vuote. Una stringa formata solo da simboli $\neg$ non è una formula. Per il @lem:plf-forms sarebbe $\neg \psi$ con $\psi$ una formula più corta dello stesso tipo, e per induzione sulla lunghezza si arriverebbe alla stringa vuota. Sia ora $\tau$ un segmento iniziale proprio non vuoto di una formula. Per il @lem:plf-parenthesis-count, $c(\tau) > 0$ oppure $\tau$ è formato solo da simboli $\neg$. Nel primo caso $\tau$ non è una formula, perché ogni formula ha conteggio 0. Nemmeno nel secondo caso è una formula.
:::

::: lean cor:plf-no-prefix
:::

## Leggibilità unica

::: theorem thm:plf-unique-readability (Leggibilità unica)
Ogni formula $\varphi$ è esattamente di una delle quattro forme del @lem:plf-forms. Inoltre:

1. se $\varphi = \neg \psi$, allora la formula $\psi$ è unica;
2. se $\varphi = (\psi \circ \chi)$, allora le formule $\psi$ e $\chi$ e il connettivo binario $\circ$ sono unici.
:::

::: proof
Il primo simbolo di $\varphi$ determina la forma. Una formula della forma $\neg \psi$ inizia con $\neg$; una della forma $(\psi \circ \chi)$ inizia con una parentesi aperta; e una formula atomica è una variabile o $\bot$. Quindi nessuna formula ha due forme.

Se $\varphi = \neg \psi$, allora $\psi$ è $\varphi$ senza il primo simbolo, quindi è unica.

Sia $\varphi = (\psi \circ \chi) = (\psi' \circ' \chi')$ con formule $\psi, \chi, \psi', \chi'$ e connettivi binari $\circ, \circ'$. Rimuovi il primo simbolo. Allora le formule $\psi$ e $\psi'$ iniziano entrambe dal secondo simbolo di $\varphi$, quindi una delle due è un segmento iniziale dell'altra. Per il @cor:plf-no-prefix, nessuna delle due è un segmento iniziale proprio dell'altra, quindi $\psi = \psi'$. Il simbolo successivo dà $\circ = \circ'$. Ciò che resta è $\chi)$ e $\chi')$, quindi $\chi = \chi'$.
:::

::: lean thm:plf-unique-readability
:::

La forma di una formula che non è atomica determina il suo *connettivo principale*: $\neg$ per $\neg \psi$, e $\circ$ per $(\psi \circ \chi)$. Il teorema dice che il connettivo principale e le parti sono ben definiti.

::: corollary cor:plf-unique-tree (Un albero per ogni formula)
Ogni formula è la stringa di esattamente un albero di formazione.
:::

::: proof
Per induzione forte sulla lunghezza di $\varphi$. Se $\varphi$ è atomica, l'albero è una foglia con etichetta $\varphi$. Se $\varphi = \neg \psi$, la radice di qualsiasi albero per $\varphi$ ha etichetta $\neg$, e il suo sottoalbero è un albero per $\psi$; per il @thm:plf-unique-readability, $\psi$ è unica, e per ipotesi ha un solo albero. Il caso $(\psi \circ \chi)$ è analogo con due sottoalberi.
:::

::: lean cor:plf-unique-tree
:::

Possiamo quindi parlare di *l'*albero di formazione di una formula. D'ora in poi passiamo liberamente tra una formula e il suo albero senza ulteriori osservazioni. In questo senso le formule hanno la proprietà di **leggibilità unica**: ogni formula ha un solo albero.

## Leggere una formula con un programma

La dimostrazione del @thm:plf-unique-readability è anche un algoritmo. Legge una formula da sinistra a destra, e il simbolo successivo determina sempre che cosa fare.

::: algorithm alg:plf-parse (Lettura di una formula)
1. leggi una formula a partire dal simbolo successivo, come segue
2. | se il simbolo è una variabile o $\bot$: restituisci una foglia con quella etichetta
3. | se il simbolo è $\neg$: leggi una formula $\psi$ e restituisci l'albero $\neg$ sopra $\psi$
4. | se il simbolo è $($: leggi una formula $\psi$, un connettivo binario $\circ$, una formula $\chi$ e il simbolo $)$; restituisci l'albero $\circ$ sopra $\psi$ e $\chi$
5. | altrimenti: fermati e segnala che la stringa non è una formula
6. dopo la lettura esterna, verifica che non restino simboli
:::

Quando la stringa è una formula, l'algoritmo restituisce il suo albero. Ogni lettura ricorsiva restituisce una formula che inizia nel punto indicato, e il @cor:plf-no-prefix dice che nessuna formula più corta o più lunga inizia lì, quindi nessuna scelta è mai sbagliata. Ogni simbolo viene letto una sola volta, quindi il tempo è lineare nella lunghezza della stringa. Un metodo che decide che cosa fare in base al simbolo successivo, con una chiamata ricorsiva per ogni parte della grammatica, si dice discesa ricorsiva.

Il programma examples/F2/formula segue la @alg:plf-parse. Ecco il corpo del suo metodo `formula`, che legge una formula; `p.next()` fornisce il simbolo successivo.

```go file=examples/F2/formula/formula.go region=parse
t, ok := p.next()
if !ok {
    return nil, fmt.Errorf("formula: the string ends inside a formula")
}
switch {
case isVar(t):
    return V(t), nil
case t == "⊥":
    return Falsum(), nil
case t == "¬":
    a, err := p.formula()
    if err != nil {
        return nil, err
    }
    return Neg(a), nil
case t == "(":
    a, err := p.formula()
    if err != nil {
        return nil, err
    }
    c, _ := p.next()
    k, ok := binary[c]
    if !ok {
        return nil, fmt.Errorf("formula: a binary connective is missing at symbol %d", p.pos)
    }
    b, err := p.formula()
    if err != nil {
        return nil, err
    }
    if r, _ := p.next(); r != ")" {
        return nil, fmt.Errorf("formula: ) is missing at symbol %d", p.pos)
    }
    return Binary(k, a, b), nil
}
return nil, fmt.Errorf("formula: no formula starts with %q", t)
```

Il pacchetto sa anche ristampare un albero come stringa, e i suoi test verificano che lettura e stampa restituiscano l'ingresso, per ogni formula di un ampio insieme di prova.

## Notazione polacca

Le parentesi sono un modo per ottenere la leggibilità unica. Jan Łukasiewicz ne trovò un altro: scrivi il connettivo davanti alle sue parti e ometti le parentesi. La *forma polacca* di una formula è definita a partire dal suo albero. Una formula atomica è la propria forma polacca. La forma polacca di $\neg \psi$ è $\neg$ seguita da quella di $\psi$, e quella di $(\psi \circ \chi)$ è $\circ$ seguita da quelle di $\psi$ e di $\chi$. Elenca le etichette dell'albero in preordine, con ogni nodo prima dei suoi figli e il sottoalbero sinistro prima di quello destro.

::: example ex:plf-polish (Forma polacca)
La forma polacca di $((p \to q) \to (\neg p \vee r))$ è $\to \to p q \vee \neg p r$. La @fig:plf-polish mostra l'albero con ogni nodo numerato in preordine; la forma polacca elenca le etichette in quell'ordine. Le forme polacche delle due letture di $p \wedge q \vee r$ sono $\vee \wedge p q r$ e $\wedge p \vee q r$, due stringhe diverse.
:::

::: figure fig:plf-polish {fig=f2-plf-polish width=0.95}
L'albero di $((p \to q) \to (\neg p \vee r))$ con i suoi nodi numerati in preordine. La forma polacca $\to \to p q \vee \neg p r$ elenca le etichette in quest'ordine e non ha bisogno di parentesi.
:::

Anche la notazione polacca ha leggibilità unica (@exr:plf-polish). Per leggere una stringa polacca, assegna a ogni variabile e a $\bot$ il peso $1$, a $\neg$ il peso $0$, e a ogni connettivo binario il peso $-1$. Una stringa è la forma polacca di una formula esattamente quando il suo peso totale è 1 e ogni segmento iniziale proprio non vuoto ha peso al più 0. Il pacchetto Go legge le stringhe polacche con la stessa discesa ricorsiva, senza parentesi da controllare al punto 4.

::: check chk:plf-unique-readability
1. Disegna l'albero di formazione di $(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$ e indica il suo connettivo principale.
2. Calcola $c(\tau)$ per ogni segmento iniziale $\tau$ di $(\neg (p \to q) \vee p)$.
3. Scrivi $((p \wedge q) \to \neg r)$ in forma polacca, e leggi $\leftrightarrow \neg p \vee q \neg r$ nella forma ordinaria.
:::
