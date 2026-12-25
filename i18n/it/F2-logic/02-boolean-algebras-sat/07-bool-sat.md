---
title: Il problema della soddisfacibilità
source: content/F2-logic/02-boolean-algebras-sat/07-bool-sat.md
source_hash: "1c5c14bc"
translator: agent
reviewed_by: ""
---

Ora passiamo dalla struttura al calcolo. Molte domande di logica si riducono a una sola domanda: un dato insieme di clausole è soddisfacibile? Per la @prop:plf-consequence-unsat, $\Gamma \models \varphi$ esattamente quando $\Gamma \cup \{\neg \varphi\}$ non è soddisfacibile, e una formula è una tautologia esattamente quando la sua negazione non è soddisfacibile.

::: definition def:bool-sat (Il problema della soddisfacibilità)
Il **problema della soddisfacibilità**, o SAT, chiede: dato un insieme finito $S$ di clausole, esiste un'assegnazione di verità che soddisfi ogni clausola di $S$?
:::

::: lean def:bool-sat
:::

La tavola di verità risponde in tempo dell'ordine di $2^n \ell$, con $n$ variabili e lunghezza totale $\ell$. Non si conosce alcun algoritmo che risponda in tempo limitato da un polinomio in $\ell$. Questa sezione tratta una classe di ingressi con un algoritmo veloce, e un modo di ridurre ogni formula a SAT senza la crescita della @prop:bool-cnf-blowup.

## Formule di Horn

::: definition def:bool-horn (Formula di Horn)
Una **formula di Horn** è una CNF in cui ogni clausola ha al più un letterale positivo.
:::

::: lean def:bool-horn
:::

Una clausola di Horn si legge come una regola. La clausola $\neg p_1 \vee \dots \vee \neg p_k \vee q$ è equivalente a $p_1 \wedge \dots \wedge p_k \to q$: se valgono tutte le $p_1, \dots, p_k$, allora vale $q$. Con $k = 0$ è il fatto $q$. Una clausola senza letterali positivi, $\neg p_1 \vee \dots \vee \neg p_k$, dice che $p_1, \dots, p_k$ non valgono tutte; la chiamiamo obiettivo. L'algoritmo segna le variabili che ogni assegnazione che soddisfa la formula deve rendere vere.

::: algorithm alg:bool-horn (Algoritmo di marcatura)
1. segna la variabile di ogni fatto
2. finché qualche regola $p_1 \wedge \dots \wedge p_k \to q$ ha $p_1, \dots, p_k$ segnate e $q$ non segnata: segna $q$
3. se qualche obiettivo ha tutte le sue variabili segnate: restituisci «non soddisfacibile»
4. altrimenti: restituisci l'assegnazione che dà 1 alle variabili segnate e 0 alle altre
:::

::: theorem thm:bool-horn-sat (Soddisfacibilità di Horn)
L'algoritmo l'@alg:bool-horn è corretto. Se $H$ è soddisfacibile, l'assegnazione $v_M$ che restituisce soddisfa $H$, e ogni assegnazione che soddisfa $H$ dà 1 a ogni variabile che $v_M$ rende vera. Con un contatore per ogni clausola, l'algoritmo funziona in tempo lineare nella lunghezza di $H$.
:::

::: proof
Sia $w$ un'assegnazione che soddisfa $H$. Dimostriamo per induzione lungo l'ordine di marcatura che $w$ dà 1 a ogni variabile segnata. Una variabile $q$ viene segnata da una regola le cui altre variabili sono state segnate prima; $w$ dà loro 1, e $w$ soddisfa la regola, quindi $w(q) = 1$. Perciò se un obiettivo ha tutte le sue variabili segnate, $w$ non lo soddisfa, e nessuna assegnazione soddisfa $H$.

Supponiamo che nessun obiettivo abbia tutte le sue variabili segnate. Allora un obiettivo ha una variabile non segnata $p$, e $\neg p$ ha valore 1 in $v_M$. Una regola con testa $q$ è soddisfatta se $q$ è segnata. Se $q$ non è segnata, qualche $p_i$ non è segnata, perché altrimenti il passo 2 segnerebbe $q$; allora $\neg p_i$ ha valore 1. Quindi $v_M$ soddisfa $H$.

Per il tempo, teniamo per ogni clausola il numero dei suoi letterali negativi la cui variabile non è segnata, e per ogni variabile la lista delle clausole in cui compare negata. Segnare una variabile diminuisce questi contatori, e una regola si attiva quando il suo contatore arriva a 0. Ogni letterale viene trattato una volta sola.
:::

La @fig:bool-horn-marking esegue l'algoritmo su cinque clausole. Il programma examples/F2/sat/horn.go lo implementa con i contatori della dimostrazione.

::: figure fig:bool-horn-marking {fig=f2-bool-horn-marking width=0.9}
L'algoritmo di marcatura sulla formula di Horn con le clausole $p$, $p \to q$, $p \wedge q \to r$, $r \wedge s \to t$ e l'obiettivo $\neg t$. Il passo 1 segna $p$, e il passo 2 segna $q$ e poi $r$. La regola per $t$ non si attiva mai, perché $s$ non è segnata. L'obiettivo è soddisfatto, e la risposta è $p = q = r = 1$, $s = t = 0$.
:::

## La trasformazione di Tseitin

Per decidere se una formula $\varphi$ è soddisfacibile, possiamo metterla in CNF, ma per la @prop:bool-cnf-blowup la CNF può essere esponenzialmente lunga. La via d'uscita è chiedere meno dell'equivalenza. Dai una nuova variabile $x_\psi$ a ogni sottoformula $\psi$ di $\varphi$ che non è una variabile, e scrivi $x_p = p$ per una variabile $p$. Per ognuna di queste $\psi$, scrivi le clausole che dicono $x_\psi \leftrightarrow \psi$ in termini delle nuove variabili delle sue parti. Per esempio, per $\psi = \alpha \wedge \beta$, la formula $x_\psi \leftrightarrow (x_\alpha \wedge x_\beta)$ è equivalente alle tre clausole
$$ \neg x_\psi \vee x_\alpha, \quad \neg x_\psi \vee x_\beta, \quad x_\psi \vee \neg x_\alpha \vee \neg x_\beta. $$
La **trasformazione di Tseitin** $T(\varphi)$ di $\varphi$ è l'insieme di tutte queste clausole insieme alla clausola unitaria $x_\varphi$, che dice che $\varphi$ è vera (@fig:bool-tseitin).

::: figure fig:bool-tseitin {fig=f2-bool-tseitin width=0.9}
La trasformazione di Tseitin di $(p \wedge q) \vee \neg r$. Ogni nodo interno dell'albero riceve una nuova variabile: $x_1$ per la radice, $x_2$ per $p \wedge q$ e $x_3$ per $\neg r$. Le clausole accanto a ogni nodo dicono che la sua variabile ha il valore del nodo. La clausola unitaria $x_1$ chiede che la radice sia vera. In tutto ci sono 9 clausole.
:::

::: algorithm alg:bool-tseitin (Trasformazione di Tseitin)
1. percorri l'albero di formazione di $\varphi$ dalle foglie verso l'alto
2. | in una variabile $p$: il suo letterale è $p$
3. | in un nodo $\psi$ le cui parti hanno letterali $a$ (e $b$): prendi una nuova variabile $x$, e aggiungi le clausole di $x \leftrightarrow \psi$ in $a$ e $b$; il letterale di $\psi$ è $x$
4. aggiungi la clausola unitaria formata dal letterale della radice
:::

Ecco il corpo della funzione `tseitin` di examples/F2/sat, che restituisce il letterale di un nodo. I letterali sono interi, e `-x` è $\neg x$.

```go file=examples/F2/sat/tseitin.go region=tseitin
if f.Kind == formula.Var {
    return vs.Lit(f.Name, false)
}
x := vs.Fresh()
add := func(cs ...Clause) { *out = append(*out, cs...) }
switch f.Kind {
case formula.Bot: // x ↔ ⊥
    add(Clause{-x})
    return x
case formula.Not: // x ↔ ¬a
    a := tseitin(f.A, vs, out)
    add(Clause{-x, -a}, Clause{x, a})
    return x
}
a, b := tseitin(f.A, vs, out), tseitin(f.B, vs, out)
switch f.Kind {
case formula.And: // x ↔ (a ∧ b)
    add(Clause{-x, a}, Clause{-x, b}, Clause{x, -a, -b})
case formula.Or: // x ↔ (a ∨ b)
    add(Clause{-x, a, b}, Clause{x, -a}, Clause{x, -b})
case formula.Imp: // x ↔ (a → b)
    add(Clause{-x, -a, b}, Clause{x, a}, Clause{x, -b})
case formula.Iff: // x ↔ (a ↔ b)
    add(Clause{-x, -a, b}, Clause{-x, a, -b}, Clause{x, a, b}, Clause{x, -a, -b})
}
return x
```

::: proposition prop:bool-tseitin (Trasformazione di Tseitin)
Sia $\varphi$ una formula con $m$ nodi nel suo albero di formazione. Allora $T(\varphi)$ ha al massimo $4m + 1$ clausole, ciascuna di al più 3 letterali, ed è soddisfacibile esattamente quando lo è $\varphi$. Più precisamente, ogni assegnazione che soddisfa $\varphi$ si estende in un unico modo a un'assegnazione che soddisfa $T(\varphi)$, e ogni assegnazione che soddisfa $T(\varphi)$ soddisfa $\varphi$.
:::

La dimostrazione è l'@exr:bool-tseitin. $T(\varphi)$ non è equivalente a $\varphi$, perché ha più variabili, ma è soddisfacibile esattamente quando lo è $\varphi$, e questo è tutto ciò di cui SAT ha bisogno. Quindi SAT per le CNF è altrettanto difficile della soddisfacibilità per tutte le formule, a meno di un costo lineare. Con la stessa idea, ogni clausola può essere spezzata in clausole di 3 letterali, così SAT per clausole di al più 3 letterali, il 3-SAT, è altrettanto difficile di SAT. Per le clausole di al più 2 letterali esiste un algoritmo lineare (@exr:bool-2sat).

## Il teorema di Cook

Nel 1971 S. Cook dimostrò che SAT è altrettanto difficile di ogni problema in una vasta classe [@cook1971]. Un problema appartiene alla classe NP se una risposta proposta, come un'assegnazione che soddisfa le clausole, può essere verificata in tempo polinomiale. Cook mostrò che ogni problema in NP si riduce a SAT: un programma che funziona in tempo polinomiale trasforma ogni ingresso del problema in una CNF che è soddisfacibile esattamente quando la risposta è sì. Quindi un algoritmo polinomiale per SAT darebbe un algoritmo polinomiale per ogni problema in NP. Non si conosce un tale algoritmo, e la questione se esista è il problema P contro NP. F5 definisce macchine e tempo e dimostra il teorema di Cook.

::: check chk:bool-sat
1. Quali clausole sono di Horn: $\neg p \vee q$, $p \vee q$, $\neg p \vee \neg q$, $r$?
2. Esegui l'algoritmo di marcatura su $p$, $p \to q$, $q \wedge r \to s$, $\neg p \vee \neg q$.
3. Scrivi le clausole di $x \leftrightarrow (a \vee b)$.
:::
