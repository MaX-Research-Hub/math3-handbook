---
title: Sequenti classici
source: content/F7-type-theory/04-cut-elimination/07-cutel-lk.md
source_hash: "ab24750b"
translator: agent
reviewed_by: ""
---

Gentzen presentò due calcoli in [@gentzen1935]: LJ per la logica intuizionistica e LK per la logica classica. In LK un sequente ha un multinsieme di formule anche a destra, e le regole sono quelle di LJ con il lato destro libero. Questa sezione presenta LK nella forma di Kleene, chiamato G3cp in [@troelstra2000], mostra che una ricerca in LK decide la verità classica e ne trae una breve dimostrazione dell'eliminazione del taglio per LK.

## Il calcolo LK

Un sequente di LK è $\Gamma \Rightarrow \Delta$, con multinsiemi $\Gamma$ e $\Delta$ di formule. Vale sotto un'assegnazione di verità (@def:plf-truth-assignment) se qualche formula di $\Gamma$ è falsa o qualche formula di $\Delta$ è vera: la congiunzione del lato sinistro implica la disgiunzione del lato destro. Le regole sono
$$ \Gamma, p \Rightarrow \Delta, p\ \mathrm{Ax} \qquad \Gamma, \bot \Rightarrow \Delta\ \mathrm{L}{\bot} $$
$$ \dfrac{\Gamma, A, B \Rightarrow \Delta}{\Gamma, A \wedge B \Rightarrow \Delta}\ \mathrm{L}{\wedge} \qquad \dfrac{\Gamma \Rightarrow \Delta, A \qquad \Gamma \Rightarrow \Delta, B}{\Gamma \Rightarrow \Delta, A \wedge B}\ \mathrm{R}{\wedge} $$
$$ \dfrac{\Gamma, A \Rightarrow \Delta \qquad \Gamma, B \Rightarrow \Delta}{\Gamma, A \vee B \Rightarrow \Delta}\ \mathrm{L}{\vee} \qquad \dfrac{\Gamma \Rightarrow \Delta, A, B}{\Gamma \Rightarrow \Delta, A \vee B}\ \mathrm{R}{\vee} $$
$$ \dfrac{\Gamma \Rightarrow \Delta, A \qquad \Gamma, B \Rightarrow \Delta}{\Gamma, A \to B \Rightarrow \Delta}\ \mathrm{L}{\to} \qquad \dfrac{\Gamma, A \Rightarrow \Delta, B}{\Gamma \Rightarrow \Delta, A \to B}\ \mathrm{R}{\to} $$
dove $p$ è un atomo. C'è una sola regola $\mathrm{R}{\vee}$, che mantiene entrambe le parti, e la premessa sinistra di $\mathrm{L}{\to}$ non mantiene $A \to B$. L'LJ di Gentzen è LK con al massimo una formula a destra di ogni sequente [@gentzen1935], ed è proprio questa restrizione a renderlo intuizionistico. Sotto tale restrizione, $\mathrm{R}{\vee}$ deve scegliere una sola parte, come fanno $\mathrm{R}{\vee}_1$ e $\mathrm{R}{\vee}_2$, e la premessa sinistra di $\mathrm{L}{\to}$, che ha $A$ a destra, perde la formula a destra della conclusione.

Ecco la legge di Peirce in LK, come la stampa `seq -lk "((p → q) → p) → p"`:

```text
R→   ⇒ ((p → q) → p) → p
  L→   (p → q) → p ⇒ p
    R→   ⇒ p, p → q
      Ax   p ⇒ p, q
    Ax   p ⇒ p
```

Il passo che LJ non può compiere è la terza riga: il sequente $\Rightarrow p, p \to q$ mantiene $p$ a destra mentre dimostra $p \to q$, e l'assioma sopra di esso usa questo $p$. In LJ il lato destro della premessa sinistra di $\mathrm{L}{\to}$ dovrebbe essere solo $p \to q$, e $p \Rightarrow q$ non è derivabile. Per la legge $\neg\neg p \to p$ succede lo stesso:

```text
R→   ⇒ ¬¬p → p
  L→   ¬¬p ⇒ p
    R→   ⇒ p, ¬p
      Ax   p ⇒ p, ⊥
    L⊥   ⊥ ⇒ p
```

## La ricerca decide la verità classica

Ogni regola di LK ha una proprietà che LJ non possiede: un'assegnazione di verità confuta la conclusione se e solo se confuta qualche premessa. Per $\mathrm{L}{\to}$, la conclusione fallisce sotto $v$ se tutte le formule di $\Gamma$ e $A \to B$ sono vere e tutte quelle di $\Delta$ sono false. Allora $A$ è falsa oppure $B$ è vera, e quindi la premessa sinistra o quella destra fallisce. Le altre regole si verificano nello stesso modo. Perciò l'ordine delle regole non conta e una ricerca non deve mai tornare indietro.

::: algorithm alg:cutel-lk (Ricerca in LK) {lean="none: the classical calculus LK is not yet defined in Lean"}
Ingressi: un sequente $\Gamma \Rightarrow \Delta$. Uscita: una derivazione in LK, oppure un'assegnazione di verità che confuta il sequente.

1. Se un atomo di $\Delta$ è in $\Gamma$, oppure $\bot$ è in $\Gamma$, restituisci l'assioma o $\mathrm{L}{\bot}$.
2. Se $\Gamma$ o $\Delta$ contiene una formula che non è un atomo né $\bot$, applica la regola corrispondente, prima quella sinistra, e cerca per ciascuna premessa. Se una premessa produce un'assegnazione, restituiscila; altrimenti restituisci la regola applicata alle derivazioni delle premesse.
3. Altrimenti ogni formula è un atomo o $\bot$, nessun atomo compare su entrambi i lati e $\bot$ non compare a sinistra. Restituisci l'assegnazione che rende veri gli atomi di $\Gamma$ e falsi tutti gli altri.
:::

Ecco il passo 2 nella funzione `ProveLK`, dove `step` cerca le premesse una dopo l'altra:

```go file=examples/F7/seq/lk.go region=cutel-lk
for _, m := range g {
    rest := without(g, m)
    switch m.Kind {
    case cuho.And:
        return step(LAnd, m, [2][]*P{with(rest, m.A, m.B), delta})
    case cuho.Or:
        return step(LOr, m, [2][]*P{with(rest, m.A), delta}, [2][]*P{with(rest, m.B), delta})
    case cuho.Imp:
        return step(LImp, m, [2][]*P{rest, with(delta, m.A)}, [2][]*P{with(rest, m.B), delta})
    }
}
for _, m := range delta {
    rest := without(delta, m)
    switch m.Kind {
    case cuho.And:
        return step(RAnd, m, [2][]*P{g, with(rest, m.A)}, [2][]*P{g, with(rest, m.B)})
    case cuho.Or:
        return step("R∨", m, [2][]*P{g, with(rest, m.A, m.B)})
    case cuho.Imp:
        return step(RImp, m, [2][]*P{with(g, m.A), with(rest, m.B)})
    }
}
```

::: theorem thm:cutel-lk (Completezza di LK senza tagli) {lean="none: the classical calculus LK and its invertible rules are not yet defined in Lean"}
Un sequente $\Gamma \Rightarrow \Delta$ è derivabile in LK se e solo se vale sotto ogni assegnazione di verità. L'@alg:cutel-lk si arresta su ogni sequente, e restituisce una derivazione se il sequente vale sotto ogni assegnazione, oppure un'assegnazione che lo confuta in caso contrario.
:::

::: proof
Ogni premessa di una regola ha un connettivo in meno della conclusione, così la ricerca si arresta. Ogni regola è corretta, poiché una confutazione della conclusione confuta una premessa, quindi un sequente derivabile vale sotto ogni assegnazione. Se la ricerca arriva a un sequente di atomi al passo 3, l'assegnazione confuta quel sequente. Rende vero ogni atomo a sinistra e falso ogni atomo a destra, e $\bot$ non compare a sinistra. Una confutazione di una premessa è una confutazione della conclusione, così l'assegnazione risale il ramo fino a $\Gamma \Rightarrow \Delta$. Perciò se il sequente vale sotto ogni assegnazione, la ricerca non può restituire un'assegnazione, e restituisce una derivazione.
:::

Il test `TestLK` esegue la ricerca su $2000$ formule casuali e verifica che derivi esattamente le tautologie date dalla tavola di verità. Su $p \to q$ stampa `no derivation; refuted by p = 1, q = 0`.

Il teorema dà subito l'eliminazione del taglio per LK. Aggiungiamo a LK la regola del taglio
$$ \dfrac{\Gamma \Rightarrow \Delta, D \qquad \Gamma, D \Rightarrow \Delta}{\Gamma \Rightarrow \Delta}\ \mathrm{Cut}. $$
È corretta: se un'assegnazione confuta la conclusione, confuta la premessa sinistra o quella destra, a seconda del valore di $D$. Quindi un sequente derivabile in LK + Taglio vale sotto ogni assegnazione, e per il @thm:cutel-lk è derivabile in LK. Questa dimostrazione è breve, ma non fornisce un metodo per trasformare una derivazione con tagli, né un limite alla dimensione del risultato. Dipende inoltre dal teorema di completezza, che per la logica del primo ordine richiede una dimostrazione propria. La dimostrazione di Gentzen per LK [@gentzen1935] ha i casi del @lem:cutel-cut e funziona anche per la logica del primo ordine; in tale contesto il costo della rimozione dei tagli è molto maggiore che nella @prop:cutel-growth. Se ne occupa F13, Teoria della dimostrazione.

::: check chk:cutel-lk
1. Usa l'@alg:cutel-lk su $\Rightarrow p \vee \neg p$. Quali regole utilizza?
2. Quale assegnazione restituisce l'@alg:cutel-lk per $(p \to q) \to p \Rightarrow q$?
3. Perché la dimostrazione del @thm:cutel-lk non funziona per LJ?
:::
