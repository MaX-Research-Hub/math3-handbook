---
title: Numerazione di Gödel
source: content/F2-logic/11-incompleteness/01-inc-numbering.md
source_hash: "01102df7"
translator: agent
reviewed_by: ""
---

Una formula di $\mathcal{L}_A$ è una stringa finita di simboli, e una derivazione è un albero finito di formule. Per permettere all'aritmetica di parlarne, assegniamo a ciascuna un numero dal quale la si può rileggere. Qualsiasi codifica con questa proprietà va bene. Noi usiamo la codifica con le potenze dei primi, perché F1 ha dimostrato che la scomposizione in primi è unica (@thm:fundamental-theorem-arithmetic).

## Codici di successioni

Sia $p_1 = 2$, $p_2 = 3$, $p_3 = 5$, e in generale sia $p_i$ l'$i$-esimo primo.

::: definition def:inc-godel-number (Numero di Gödel)
1. Il *codice* di una successione finita $(a_1, \dots, a_k)$ di numeri naturali è
$$ \langle a_1, \dots, a_k \rangle = p_1^{a_1 + 1} \, p_2^{a_2 + 1} \cdots p_k^{a_k + 1} , $$
e il codice della successione vuota è $\langle \rangle = 1$.
2. Ogni simbolo $s$ delle stringhe ufficiali di $\mathcal{L}_A$ riceve il numero $\# s$ della tabella seguente. La variabile $v_i$ riceve $\# v_i = 17 + i$.
3. Il **numero di Gödel** di una stringa $s_1 s_2 \cdots s_k$ di simboli è $\ulcorner s_1 \cdots s_k \urcorner = \langle \# s_1, \dots, \# s_k \rangle$. In particolare ogni termine e ogni formula ha un numero di Gödel.
:::

::: lean def:inc-godel-number
:::

| Simbolo | Numero | Simbolo | Numero | Simbolo | Numero |
|---|---|---|---|---|---|
| $\bot$ | $1$ | $\forall$ | $7$ | $0$ | $12$ |
| $\neg$ | $2$ | $\exists$ | $8$ | $S$ | $13$ |
| $\wedge$ | $3$ | $=$ | $9$ | $+$ | $14$ |
| $\vee$ | $4$ | $($ | $10$ | $\cdot$ | $15$ |
| $\to$ | $5$ | $)$ | $11$ | $<$ | $16$ |
| $\leftrightarrow$ | $6$ | | | $v_i$ | $17 + i$ |

L'assegnazione di numeri ai simboli, e attraverso i simboli alle formule, si chiama **numerazione di Gödel**. L'esponente è $a_i + 1$ e non $a_i$, così un elemento $0$ lascia comunque il suo primo nel codice. Quindi dal codice si può leggere la lunghezza della successione.

::: example ex:inc-codes (Alcuni numeri di Gödel)
1. La formula $\bot$ ha il numero $\langle 1 \rangle = 2^2 = 4$, e $\neg \bot$ ha il numero $\langle 2, 1 \rangle = 2^3 \cdot 3^2 = 72$.
2. La formula $0 = 0$ è la stringa ufficiale $= 0 \, 0$. Il suo numero è $\langle 9, 12, 12 \rangle = 2^{10} \cdot 3^{13} \cdot 5^{13} = 1\,992\,903\,750\,000\,000\,000$.
3. Scriviamo $x$ per $v_0$. La formula $\neg (S(x) = 0)$ è la stringa ufficiale $\neg = S v_0 \, 0$, quindi il suo numero è $\langle 2, 9, 13, 17, 12 \rangle = 2^3 \cdot 3^{10} \cdot 5^{14} \cdot 7^{18} \cdot 11^{13}$, un numero di $45$ cifre. La @fig:inc-coding mostra il calcolo.
:::

::: figure fig:inc-coding {fig=f2-inc-coding width=0.95}
Il numero di Gödel di $\neg (S(x) = 0)$. La stringa ufficiale ha cinque simboli. Ogni simbolo si cerca nella tabella dei numeri, l'$i$-esimo numero $a_i$ diventa l'esponente $a_i + 1$ dell'$i$-esimo primo, e il prodotto è il numero di Gödel.
:::

I numeri sono grandi, ma la loro dimensione non conta. A mano li calcoliamo solo in piccoli esempi. Ciò che conta è che determinano ciò che codificano.

::: proposition prop:inc-coding-injective (La codifica è iniettiva)
1. Se $\langle a_1, \dots, a_k \rangle = \langle b_1, \dots, b_m \rangle$, allora $k = m$ e $a_i = b_i$ per ogni $i$.
2. Un numero $n$ è il codice di una successione se e solo se $n \geq 1$ e ciascuno di $p_1, \dots, p_k$ divide $n$, dove $p_k$ è il più grande primo che divide $n$.
3. Stringhe diverse hanno numeri di Gödel diversi. In particolare, formule diverse hanno numeri di Gödel diversi.
:::

::: proof
1. Il primo $p_i$ divide $\langle a_1, \dots, a_k \rangle$ esattamente $a_i + 1$ volte per $i \leq k$, e nessuna volta per $i > k$. Per la scomposizione unica, i due codici hanno gli stessi primi con gli stessi esponenti. Quindi $k$, il numero di primi che dividono il codice, è uguale a $m$, e $a_i + 1 = b_i + 1$.
2. Un codice ha la forma indicata, con $p_1, \dots, p_k$ che lo dividono. Viceversa, se $n$ ha questa forma, sia $e_i \geq 1$ il numero di volte che $p_i$ divide $n$. Allora $n = \langle e_1 - 1, \dots, e_k - 1 \rangle$. Per $n = 1$ la lista dei primi è vuota, e $n$ codifica la successione vuota.
3. Simboli diversi hanno numeri diversi nella tabella. Due stringhe con lo stesso numero di Gödel hanno la stessa successione di numeri di simboli per il punto 1, quindi sono la stessa stringa. Le formule sono stringhe (@def:fol-formula).
:::

::: lean prop:inc-coding-injective
:::

Il punto 2 dà una procedura: dividi $n$ per $2, 3, 5, \dots$ uno alla volta, conta quante volte ogni primo divide, e fermati quando il quoziente è $1$. Il numero $100 = 2^2 \cdot 5^2$ non è un codice, perché $5$ lo divide e $3$ no. Il numero $108 = 2^2 \cdot 3^3$ codifica la successione $(1, 2)$, cioè la stringa $\bot \neg$. Questa stringa non è una formula, quindi $108$ non è il numero di Gödel di una formula.

## Codifica e decodifica

Il pacchetto examples/F2/godel codifica le formule del pacchetto examples/F2/fol del Capitolo 5. Scrive $x, y, z, u, w$ per $v_0, \dots, v_4$, e v5, v6 e così via per le altre variabili.

::: algorithm alg:inc-encode (Numero di Gödel di una formula)
Ingresso: una formula $\varphi$ di $\mathcal{L}_A$. Uscita: $\ulcorner \varphi \urcorner$.

1. scrivi $\varphi$ come sua stringa ufficiale: termini e formule atomiche in forma polacca, parentesi solo attorno a un connettivo binario
2. sostituisci ogni simbolo $s$ con il suo numero $\# s$, per ottenere $a_1, \dots, a_k$
3. restituisci $p_1^{a_1 + 1} \cdots p_k^{a_k + 1}$, calcolato con numeri di qualsiasi dimensione
:::

```go file=examples/F2/godel/godel.go region=encode

// Encode is the Gödel number of f: the code of the sequence of the codes of the symbols of its official string.
func Encode(f *fol.Formula) (*big.Int, error) {
    syms, err := Symbols(f)
    if err != nil {
        return nil, err
    }
    codes := make([]int64, len(syms))
    for i, s := range syms {
        if c, ok := Code[s]; ok {
            codes[i] = c
        } else {
            v, _ := strconv.ParseInt(s[1:], 10, 64) // s is v0, v1, ...
            codes[i] = VarBase + v
        }
    }
    return Seq(codes), nil
}
```

::: algorithm alg:inc-decode (La formula di un numero)
Ingresso: un numero $n$. Uscita: la formula $\varphi$ con $\ulcorner \varphi \urcorner = n$, oppure la risposta «nessuna».

1. dividi $n$ per $p_1, p_2, \dots$ uno alla volta come nel punto 2 della @prop:inc-coding-injective; se $n$ non è un codice, fermati con «nessuna»
2. trasforma gli esponenti $e_1, \dots, e_k$ nei simboli con i numeri $e_1 - 1, \dots, e_k - 1$; se un numero non ha un simbolo corrispondente, fermati con «nessuna»
3. leggi una formula dalla stringa, da sinistra a destra, dove il primo simbolo fissa la forma, come nella dimostrazione della @prop:fol-formula-readability; se la lettura non riesce o restano simboli, fermati con «nessuna»
:::

Il passo 3 non ha mai bisogno di tornare indietro. Una formula che inizia con $=$ o $<$ è seguita da due termini, e $\neg$ da una formula. Un quantificatore è seguito da una variabile e da una formula, e $($ da una formula, un connettivo, una formula e $)$. Un termine che inizia con $S$ è seguito da un termine, e $+$ o $\cdot$ da due. Il listato mostra questo lettore.

```go file=examples/F2/godel/godel.go region=decode

// term reads a term in Polish form: a variable, 0, S t, + t u or · t u.
func (r *reader) term() (*fol.Term, error) {
    s, isVar, err := r.next()
    if err != nil {
        return nil, err
    }
    n, ok := Lang.Funcs[s]
    if isVar {
        return fol.V(s), nil
    } else if !ok {
        return nil, fmt.Errorf("godel: a term cannot start with %s", s)
    }
    args := make([]*fol.Term, n)
    for i := range args {
        if args[i], err = r.term(); err != nil {
            return nil, err
        }
    }
    return fol.F(s, args...), nil
}

// formula reads a formula: ⊥, = t u, < t u, ¬φ, (φ ∘ ψ), ∀v φ or ∃v φ. The first symbol fixes the form, so the
// reader never goes back.
func (r *reader) formula() (*fol.Formula, error) {
    s, isVar, err := r.next()
    if err != nil {
        return nil, err
    }
    switch {
    case isVar:
        return nil, fmt.Errorf("godel: a formula cannot start with the variable %s", s)
    case s == "⊥":
        return fol.Falsum(), nil
    case s == "=" || s == "<":
        t, err := r.term()
        if err != nil {
            return nil, err
        }
        u, err := r.term()
        if err != nil {
            return nil, err
        }
        if s == "=" {
            return fol.Equals(t, u), nil
        }
        return fol.R("<", t, u), nil
    case s == "¬":
        a, err := r.formula()
        if err != nil {
            return nil, err
        }
        return fol.Neg(a), nil
    case s == "∀" || s == "∃":
        x, isVar, err := r.next()
        if err != nil || !isVar {
            return nil, fmt.Errorf("godel: a quantifier must be followed by a variable")
        }
        a, err := r.formula()
        if err != nil {
            return nil, err
        }
        if s == "∀" {
            return fol.Forall(x, a), nil
        }
        return fol.Exists(x, a), nil
    case s == "(":
        a, err := r.formula()
        if err != nil {
            return nil, err
        }
        c, _, err := r.next()
        k, ok := map[string]fol.Kind{"∧": fol.And, "∨": fol.Or, "→": fol.Imp, "↔": fol.Iff}[c]
        if err != nil || !ok {
            return nil, fmt.Errorf("godel: a binary connective is missing")
        }
        b, err := r.formula()
        if err != nil {
            return nil, err
        }
        if c, _, err := r.next(); err != nil || c != ")" {
            return nil, fmt.Errorf("godel: a closing parenthesis is missing")
        }
        return fol.Binary(k, a, b), nil
    }
    return nil, fmt.Errorf("godel: a formula cannot start with %s", s)
}
```

I test decodificano il numero di ogni formula dell'aritmetica del Capitolo 5 e di ogni assioma di $\mathsf{Q}$, e verificano che il risultato sia la formula. Verificano anche i numeri dell'@ex:inc-codes, e che $100$ e $108$ vengano rifiutati.

## Codici di derivazioni

Una derivazione è un albero. La sua radice porta la conclusione, le sue foglie portano le ipotesi, e ogni altro nodo è un passo di una regola. Numeriamo le regole dei Capitoli 3 e 6 come $1, 2, \dots, r$ in un ordine fisso, e assegniamo alle foglie, cioè alle ipotesi, il numero $0$. Il codice di una derivazione $D$ è definito per ricorsione sull'albero:

- se $D$ è un'ipotesi $\varphi$ con l'etichetta $n$, allora $\ulcorner D \urcorner = \langle 0, n, \ulcorner \varphi \urcorner \rangle$;
- se $D$ termina con un passo della regola numerata $j$, con l'etichetta $n$ ($n = 0$ quando la regola non scarica nulla), la conclusione $\varphi$ e le premesse $D_1, \dots, D_m$, allora $\ulcorner D \urcorner = \langle j, n, \ulcorner \varphi \urcorner, \ulcorner D_1 \urcorner, \dots, \ulcorner D_m \urcorner \rangle$.

Quindi il codice di una derivazione è un codice di codici. Per il punto 1 della @prop:inc-coding-injective e per induzione sull'albero, il codice determina la derivazione. Ogni elemento di un codice è più piccolo del codice, quindi i codici delle premesse sono più piccoli di $\ulcorner D \urcorner$.

::: proposition prop:inc-derivation-check (Verificare le derivazioni tramite i numeri)
Sia $T$ un insieme di enunciati di $\mathcal{L}_A$ tale che un programma decida, per ogni numero, se è il numero di Gödel di un enunciato di $T$. Allora un programma decide, per ogni coppia di numeri $(n, m)$, se $n$ è il codice di una derivazione la cui conclusione ha numero di Gödel $m$ e le cui ipotesi aperte sono tutte in $T$. Ogni ciclo di questo programma scorre su numeri sotto un limite calcolato da $n$ e $m$ prima che il ciclo inizi.
:::

::: proof
Il programma scompone $n$ come nell'@alg:inc-decode, provando a dividere per i primi fino a $n$. Legge il numero della regola, l'etichetta e il numero della conclusione, e decodifica la conclusione. Tratta nello stesso modo gli elementi che corrispondono alle premesse, per ricorsione, e questi elementi sono più piccoli di $n$. Se ogni passo riesce, ha ricostruito l'albero. Esegue il verificatore del Capitolo 6 (@alg:fnd-eigenvariable) sull'albero, che visita ogni nodo un numero limitato di volte. Infine, verifica ogni ipotesi aperta con il programma per $T$, e confronta il numero della conclusione con $m$. Ogni ricerca in questa descrizione scorre su numeri sotto $n$ o sotto $m$, o sui nodi dell'albero, che sono meno di $n$.
:::

L'ultima frase della proposizione è importante nella @sec:inc-representable. Un programma i cui cicli hanno tutti limiti fissati in anticipo non può funzionare all'infinito. Il programma per $T$ deve avere la stessa proprietà perché la frase valga così com'è scritta. Per $T = \mathsf{Q}$ la verifica è un confronto con otto numeri. Per $T = \mathsf{PA}$ verifica anche se un enunciato è un assioma di induzione $\mathrm{I}_\varphi$, e questo è un controllo sulla forma della stringa.

::: check chk:inc-numbering
1. Calcola i numeri di Gödel delle formule $\neg \neg \bot$ e $0 < 0$, come prodotti di potenze di primi.
2. $2^3 \cdot 3^2 \cdot 7^2$ è il codice di una successione? E $2 \cdot 3 \cdot 5$?
3. Perché la @prop:inc-derivation-check richiede un programma che decida l'appartenenza a $T$, e non solo un programma che elenchi $T$?
:::
