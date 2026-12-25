---
title: Che cosa dimostra l'aritmetica di Peano
source: content/F2-logic/10-peano-arithmetic/03-pa-proves.md
source_hash: "7f2a78a6"
translator: agent
reviewed_by: ""
---

Con lo schema di induzione, le leggi aritmetiche che F1 dimostrava per induzione diventano teoremi di $\mathsf{PA}$. Le dimostriamo in un modello arbitrario $\mathfrak{M}$ di $\mathsf{PA}$ e poi usiamo la completezza, come nella @sec:pa-axioms. Per applicare $\mathrm{I}_\varphi$ verifichiamo $\varphi(0)$ e il passo da $\varphi(x)$ a $\varphi(S(x))$, per valori fissi dei parametri. Scriviamo $\mathsf{PA} \vdash \varphi$ per una formula $\varphi$ quando $\mathsf{PA}$ deriva la sua chiusura universale.

## Le leggi dell'addizione e della moltiplicazione

::: proposition prop:pa-add-commutative (Leggi aritmetiche in PA)
$\mathsf{PA}$ dimostra le seguenti formule:

1. $0 + x = x$ e $S(x) + y = S(x + y)$;
2. $x + y = y + x$ e $(x + y) + z = x + (y + z)$;
3. $x + z = y + z \to x = y$;
4. $x \cdot y = y \cdot x$, $(x \cdot y) \cdot z = x \cdot (y \cdot z)$ e $x \cdot (y + z) = x \cdot y + x \cdot z$.
:::

::: proof
Dimostriamo i punti 1 e 2. L'@exr:pa-arith-laws chiede i punti 3 e 4.

1. Sia $\varphi(x)$ la formula $0 + x = x$. Allora $\varphi(0)$ vale per Q4, e se $0 + x = x$ allora $0 + S(x) = S(0 + x) = S(x)$ per Q5. Quindi $\mathrm{I}_\varphi$ dà $\forall x \, \varphi(x)$. Per la seconda legge, fissiamo $x$ e usiamo l'induzione su $y$ con il parametro $x$. Per $y = 0$ vale $S(x) + 0 = S(x) = S(x + 0)$ per Q4. Se $S(x) + y = S(x + y)$, allora $S(x) + S(y) = S(S(x) + y) = S(S(x + y)) = S(x + S(y))$ per Q5 applicato due volte.
2. Fissiamo $x$ e usiamo l'induzione su $y$. Per $y = 0$ vale $x + 0 = x = 0 + x$ per Q4 e il punto 1. Se $x + y = y + x$, allora $x + S(y) = S(x + y) = S(y + x) = S(y) + x$ per Q5 e il punto 1. Per l'associatività, fissiamo $x$ e $y$ e usiamo l'induzione su $z$. Per $z = 0$ entrambi i membri sono uguali a $x + y$. Il passo è $(x + y) + S(z) = S((x + y) + z) = S(x + (y + z)) = x + S(y + z) = x + (y + S(z))$, per Q5 applicato tre volte.
:::

La dimostrazione della commutatività usa l'induzione sulla formula $x + y = y + x$ con il parametro $x$. Il modello della @prop:pa-q-not-commutative soddisfa $\mathsf{Q}$ ma non questo assioma di induzione.

## L'ordine

::: proposition prop:pa-order (Leggi dell'ordine in PA)
$\mathsf{PA}$ dimostra le seguenti formule:

1. $\neg (x < x)$, e $(x < y \wedge y < z) \to x < z$;
2. $x < y \vee x = y \vee y < x$;
3. $x < S(y) \leftrightarrow x \leq y$;
4. $0 \leq x$;
5. $x < y \to x + z < y + z$, e $(x < y \wedge z \neq 0) \to x \cdot z < y \cdot z$.
:::

::: proof
Il punto 3 è già dimostrato in $\mathsf{Q}$ nella @prop:pa-numerals. Il punto 4 segue da Q3, poiché $0 + S(y) = S(y)$ per la @prop:pa-add-commutative.

Per il punto 1: per Q8, $x < x$ significa $x + S(z) = x$ per un certo $z$. Mostriamo $\forall z \, (x + S(z) \neq x)$ per induzione su $x$. Per $x = 0$ vale $0 + S(z) = S(z) \neq 0$ per Q1. Se $S(x) + S(z) = S(x)$, allora $S(x + S(z)) = S(x)$ per il punto 1 della @prop:pa-add-commutative, quindi $x + S(z) = x$ per Q2. Per la transitività, se $x + S(u) = y$ e $y + S(v) = z$, allora $z = x + (S(u) + S(v)) = x + S(S(u) + v)$, quindi $x < z$.

Per il punto 2 usiamo l'induzione su $x$ per la formula $\forall y \, (x < y \vee x = y \vee y < x)$. Per $x = 0$, il punto 4 dà $0 = y$ oppure $0 < y$. Supponiamo la tesi per $x$, e sia $y$ dato. Se $y \leq x$, allora $y < S(x)$ per il punto 3. Se $x < y$, allora $x + S(z) = y$ per un certo $z$. Se $z = 0$, allora $y = S(x)$. Se $z = S(w)$, allora $y = S(x + S(w)) = S(x) + S(w)$, quindi $S(x) < y$.

Il punto 5 è l'@exr:pa-arith-laws.
:::

Quindi in ogni modello di $\mathsf{PA}$ la relazione $<$ è un ordine lineare con elemento minimo $0$. Per il punto 3 nessun elemento sta strettamente tra $x$ e $S(x)$, quindi l'ordine è *discreto*.

## Il principio del minimo

Il principio di buon ordinamento di F1 afferma che ogni insieme non vuoto di numeri naturali ha un elemento minimo. In $\mathsf{PA}$ questo diventa uno schema, un enunciato per ogni formula.

::: proposition prop:pa-least-number (Principio del minimo)
Per ogni formula $\varphi(x, \bar{y})$ di $\mathcal{L}_A$,
$$ \mathsf{PA} \vdash \exists x \, \varphi(x, \bar{y}) \to \exists x \, \bigl( \varphi(x, \bar{y}) \wedge \forall z \, (z < x \to \neg \varphi(z, \bar{y})) \bigr) . $$
:::

::: proof
Fissiamo i valori di $\bar{y}$ in un modello $\mathfrak{M}$ di $\mathsf{PA}$, e supponiamo che nessun elemento $x$ sia il minimo tra quelli che soddisfano $\varphi$. Sia $\psi(x)$ la formula $\forall z \, (z < x \to \neg \varphi(z))$, con i parametri $\bar{y}$. Allora $\psi(0)$ vale per il punto 3 della @prop:pa-numerals. Supponiamo $\psi(x)$. Se $z < S(x)$, allora $z < x$ oppure $z = x$ per il punto 3 della @prop:pa-order. Nel primo caso $\neg \varphi(z)$ per $\psi(x)$. Nel secondo caso, $\varphi(x)$ farebbe di $x$ il minimo tra quelli che soddisfano $\varphi$, quindi $\neg \varphi(x)$. Allora vale $\psi(S(x))$, e $\mathrm{I}_\psi$ dà $\forall x \, \psi(x)$. Ora ogni $x$ soddisfa $x < S(x)$ e $\psi(S(x))$, quindi $\neg \varphi(x)$. Questo significa $\neg \exists x \, \varphi(x)$.
:::

## La divisione con resto

::: proposition prop:pa-division (Divisione con resto in PA)
$\mathsf{PA} \vdash y \neq 0 \to \exists q \, \exists r \, (r < y \wedge x = y \cdot q + r)$, e la coppia $q, r$ è unica. In particolare, $\mathsf{PA}$ dimostra che ogni $x$ è pari o dispari e non entrambi:
$$ \mathsf{PA} \vdash \exists q \, (x = q + q \vee x = S(q + q)) . $$
:::

::: proof
Fissiamo $y \neq 0$ e usiamo l'induzione su $x$. Per $x = 0$, prendiamo $q = 0$ e $r = 0$: allora $0 < y$ per il punto 4 della @prop:pa-order, e $y \cdot 0 + 0 = 0$. Supponiamo $x = y \cdot q + r$ con $r < y$. Allora $S(x) = y \cdot q + S(r)$ per Q5. Da $r < y$ si ottiene $S(r) \leq y$: altrimenti $y < S(r)$ per il punto 2 della @prop:pa-order, quindi $y \leq r$ per il punto 3, in contraddizione con $r < y$ e il punto 1. Se $S(r) < y$, la coppia $q, S(r)$ funziona. Se $S(r) = y$, allora $S(x) = y \cdot q + y = y \cdot S(q) + 0$ per Q7 e Q4, e la coppia $S(q), 0$ funziona.

Per l'unicità, sia $y \cdot q + r = y \cdot q' + r'$ con $r, r' < y$, e supponiamo $q < q'$, quindi $q' = q + S(k)$ per un certo $k$. Allora $y \cdot q' + r' = y \cdot q + y \cdot S(k) + r'$, e $y \cdot S(k) \geq y > r$. Con il punto 5 della @prop:pa-order questo dà $y \cdot q' + r' > y \cdot q + r$, una contraddizione. Quindi $q = q'$, e allora $r = r'$ per il punto 3 della @prop:pa-add-commutative. L'ultima affermazione è il caso $y = \bar{2}$, poiché $\bar{2} \cdot q = q + q$.
:::

## Quantificatori limitati

Alcune formule possono essere verificate mediante una ricerca finita. Se $x$ non compare nel termine $t$, scriviamo
$$ \forall x < t \; \varphi \quad \text{per} \quad \forall x \, (x < t \to \varphi), \qquad \exists x < t \; \varphi \quad \text{per} \quad \exists x \, (x < t \wedge \varphi) . $$
Questi sono i *quantificatori limitati*.

::: definition def:pa-delta-zero (Formula limitata)
Le **formule limitate**, o formule $\Delta_0$, di $\mathcal{L}_A$ formano il più piccolo insieme di formule che contiene le formule atomiche ed è chiuso rispetto ai connettivi e rispetto ai quantificatori limitati $\forall x < t$ e $\exists x < t$.
:::

::: lean def:pa-delta-zero
:::

La formula $\exists z < S(y) \; (x \cdot z = y)$ afferma che $x$ divide $y$. La formula
$$ \bar{1} < x \wedge \forall y < x \; \forall z < x \; \neg (y \cdot z = x) $$
afferma che $x$ è primo. La formula $\exists y \, (y + y = x)$ non è limitata, ma è equivalente in $\mathfrak{N}$ alla formula limitata $\exists y < S(x) \; (y + y = x)$.

::: proposition prop:pa-delta-zero-absolute (Le formule limitate sono decise da Q)
Sia $\varphi(x_1, \dots, x_k)$ una formula limitata e $n_1, \dots, n_k \in \mathbb{N}$. Se $\mathfrak{N} \models \varphi[n_1, \dots, n_k]$, allora $\mathsf{Q} \vdash \varphi(\bar{n}_1, \dots, \bar{n}_k)$. Altrimenti $\mathsf{Q} \vdash \neg \varphi(\bar{n}_1, \dots, \bar{n}_k)$.
:::

::: proof
Sia $\mathfrak{M} \models \mathsf{Q}$. Dimostriamo per induzione su $\varphi$ che $\mathfrak{M} \models \varphi(\bar{n}_1, \dots, \bar{n}_k)$ se e solo se $\mathfrak{N} \models \varphi[n_1, \dots, n_k]$. Poi la completezza dà la tesi. Sia $t$ un termine con variabili tra $x_1, \dots, x_k$, e sia $m$ il suo valore in $\mathfrak{N}$ per $n_1, \dots, n_k$. Per il punto 1 della @prop:pa-numerals e per induzione su $t$, $\mathsf{Q} \vdash t(\bar{n}_1, \dots, \bar{n}_k) = \bar{m}$. Quindi una formula atomica $t = u$ o $t < u$ confronta due numerali in $\mathfrak{M}$, e i punti 2 e 4 della @prop:pa-numerals mostrano che $\mathfrak{M}$ dà la stessa risposta di $\mathfrak{N}$. I passi per i connettivi sono diretti.

Sia $\varphi$ la formula $\forall x < t \; \psi$, e sia $m$ il valore di $t$ come sopra. Per il punto 3 della @prop:pa-numerals, gli elementi di $\mathfrak{M}$ minori di $\bar{m}$ sono esattamente i valori di $\bar{0}, \dots, \overline{m - 1}$. Quindi $\mathfrak{M} \models \varphi(\bar{n}_1, \dots, \bar{n}_k)$ se e solo se $\mathfrak{M} \models \psi(\bar{j}, \bar{n}_1, \dots, \bar{n}_k)$ per ogni $j < m$. Per l'ipotesi induttiva, ciò vale se e solo se $\mathfrak{N} \models \psi[j, n_1, \dots, n_k]$ per ogni $j < m$, cioè se e solo se $\mathfrak{N} \models \varphi[n_1, \dots, n_k]$. Il caso $\exists x < t \; \psi$ è analogo con «qualche $j < m$».
:::

Una formula $\exists x \, \varphi$ con $\varphi$ limitata è detta formula $\Sigma_1$. Se un enunciato $\Sigma_1$ $\exists x \, \varphi(x)$ è vero in $\mathfrak{N}$, allora $\mathfrak{N} \models \varphi[n]$ per un certo $n$. Quindi $\mathsf{Q} \vdash \varphi(\bar{n})$ per la @prop:pa-delta-zero-absolute, e $\mathsf{Q} \vdash \exists x \, \varphi(x)$. Ogni enunciato $\Sigma_1$ vero è un teorema di $\mathsf{Q}$. Il Capitolo 11 usa questo fatto.

La dimostrazione dà un algoritmo. Ogni quantificatore limitato varia su una quantità finita di numeri, quindi il suo valore di verità si trova provandoli tutti.

::: algorithm alg:pa-delta-zero (Verità di una formula limitata)
Ingresso: una formula limitata $\varphi$ e numeri per le sue variabili libere. Uscita: se $\mathfrak{N} \models \varphi$ per quei numeri.

1. se $\varphi$ è atomica, calcola i valori dei suoi due termini in $\mathbb{N}$ e confrontali
2. se $\varphi$ è $\neg \varphi_1$ oppure $(\varphi_1 \circ \varphi_2)$, decidi le parti e combina le risposte
3. se $\varphi$ è $\forall x < t \; \psi$ oppure $\exists x < t \; \psi$, calcola il valore $m$ di $t$ e decidi $\psi$ con $x = 0, 1, \dots, m - 1$, uno alla volta; fermati al primo $x$ che determina la risposta
:::

La funzione `Sat` in examples/F2/arith realizza l'algoritmo. Il suo passo 3 è:

```go file=examples/F2/arith/delta0.go region=bounded
t, body, ok := bound(f)
if !ok {
    return false, fmt.Errorf("arith: the quantifier %s%s is not bounded", map[fol.Kind]string{fol.All: "∀", fol.Ex: "∃"}[f.Kind], f.Var)
}
n := Value(t, s) // the bound, computed before x changes
old, had := s[f.Var]
defer func() {
    if had {
        s[f.Var] = old
    } else {
        delete(s, f.Var)
    }
}()
for a := uint64(0); a < n; a++ {
    s[f.Var] = a
    v, err := Sat(body, s)
    if err != nil {
        return false, err
    }
    if v == (f.Kind == fol.Ex) { // a witness for ∃, or a counterexample for ∀
        return v, nil
    }
}
return f.Kind == fol.All, nil
```

I test verificano `Sat` rispetto al calcolo diretto, per le formule di «pari», «primo» e «quadrato» e per una formula con quattro quantificatori limitati annidati. Una formula con un quantificatore non limitato viene rifiutata, poiché nessuna ricerca finita la decide in generale.

::: check chk:pa-proves
1. Quale assioma di induzione dimostra $0 + x = x$ nel punto 1 della @prop:pa-add-commutative? Indica la sua formula e i suoi parametri.
2. Scrivi una formula limitata che affermi «$x$ è una potenza di $2$», cioè ogni divisore di $x$ diverso da $1$ è pari, e $x \neq 0$.
3. È $\forall x \, \exists y < S(x) \; (x = y + y \vee x = S(y + y))$ una formula limitata? È vera in $\mathfrak{N}$? È un teorema di $\mathsf{PA}$?
:::
