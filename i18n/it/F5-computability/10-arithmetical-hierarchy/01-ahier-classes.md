---
title: Relazioni Sigma-n e Pi-n
source: content/F5-computability/10-arithmetical-hierarchy/01-ahier-classes.md
source_hash: "e0ccf4d9"
translator: agent
reviewed_by: ""
---

Un insieme r.e. ha la forma $\{ x : \exists y \, R(x, y) \}$ con $R$ decidibile. L'insieme $\mathrm{Tot}$ dei programmi totali richiede $\forall x \, \exists s$ davanti al predicato $T$ di Kleene (@def:murec-t-predicate).

::: definition def:ahier-sigma-n (Relazioni $\Sigma_n$ e $\Pi_n$)
Sia $n \ge 1$. Una relazione $R \subseteq \mathbb{N}^k$ è una **relazione $\Sigma_n$** se esiste una relazione decidibile $D \subseteq \mathbb{N}^{k + n}$ tale che
$$ R(x) \iff \exists y_1 \, \forall y_2 \, \exists y_3 \cdots \mathsf{Q} y_n \; D(x, y_1, \dots, y_n) $$
per ogni $x \in \mathbb{N}^k$. Qui gli $n$ quantificatori si alternano, e $\mathsf{Q}$ è $\exists$ per $n$ dispari e $\forall$ per $n$ pari. Una **relazione $\Pi_n$** è una della stessa forma in cui il primo quantificatore è $\forall$. Una **relazione $\Delta_n$** è una che è sia $\Sigma_n$ sia $\Pi_n$. Un insieme $A \subseteq \mathbb{N}$ è un **insieme aritmetico** se è $\Sigma_n$ per un certo $n$.
:::

::: lean def:ahier-sigma-n
:::

Le classi $\Sigma_n$, $\Pi_n$ e $\Delta_n$ formano la **gerarchia aritmetica** (@fig:ahier-opening). Portando $\neg$ oltre i quantificatori si vede che i complementari delle relazioni $\Sigma_n$ sono $\Pi_n$. Un quantificatore su una nuova variabile, alla fine o all'inizio, mostra che $\Sigma_n \cup \Pi_n \subseteq \Delta_{n + 1}$.

Gli insiemi $\Sigma_1$ sono gli insiemi r.e. (@thm:cenum-equivalent-forms), e gli insiemi $\Delta_1$ sono gli insiemi decidibili (@thm:cenum-complement). Lo stesso vale su $\mathbb{N}^k$ tramite la funzione coppia (@alg:rgm-pair). Per relazione $\Sigma_0$ o $\Pi_0$ intendiamo una relazione decidibile.

## Contrazione

::: proposition prop:ahier-contraction (Contrazione)
1. Se $D$ è decidibile, allora $\exists y \, \exists z \, D(x, y, z) \iff \exists w \, D(x, \pi_1(w), \pi_2(w))$ e $\forall y \, \forall z \, D(x, y, z) \iff \forall w \, D(x, \pi_1(w), \pi_2(w))$, con matrici decidibili. Quindi $n$ blocchi alternati di quantificatori uguali davanti a una relazione decidibile definiscono una relazione $\Sigma_n$ quando il primo blocco è $\exists$, e una relazione $\Pi_n$ quando è $\forall$.
2. Una relazione è $\Sigma_n$ se e solo se è definita in $\mathfrak{N}$ da una formula con $n$ blocchi alternati di quantificatori non limitati, il primo dei quali è $\exists$, davanti a una formula limitata (@def:pa-delta-zero). Lo stesso vale per $\Pi_n$ con il primo blocco $\forall$.
:::

::: proof
Parte 1: $(y, z)$ percorre $\mathbb{N}^2$ esattamente quando $w = \pi(y, z)$ percorre $\mathbb{N}$, e $\pi_1$ e $\pi_2$ sono calcolabili.

Parte 2, da destra a sinistra: una formula limitata definisce una relazione decidibile (@alg:pa-delta-zero), e la parte 1 fonde ogni blocco. Da sinistra a destra: sia $R(x) \iff \exists y_1 \cdots \mathsf{Q} y_n \, D(x, y)$ con $D$ decidibile. Allora $D$ e $\neg D$ sono r.e., quindi per il @thm:ginc-ce-sigma-one esistono formule limitate $\theta$ e $\theta'$ e blocchi $u = (u_1, \dots, u_m)$ e $v = (v_1, \dots, v_l)$ tali che
$$ D(x, y) \iff \mathfrak{N} \models \exists u_1 \cdots \exists u_m \, \theta(x, y, u) \iff \mathfrak{N} \models \forall v_1 \cdots \forall v_l \, \neg \theta'(x, y, v). $$
Se $\mathsf{Q}$ è $\exists$, si pone il blocco $\exists u$ con $\theta$ al posto di $D$; se $\mathsf{Q}$ è $\forall$, si pone il blocco $\forall v$ con $\neg \theta'$. Il nuovo blocco si unisce all'ultimo blocco, e la formula ha $n$ blocchi. Per $\Pi_n$ la dimostrazione è la stessa.
:::

::: lean prop:ahier-contraction
:::

All'interno di una formula, la formula limitata $z + z = (x + y) \cdot S(x + y) + (y + y)$ dice $z = \pi(x, y)$, e contrae un blocco (@fig:ahier-prefixes).

::: algorithm alg:ahier-classify (Livello di una formula prenessa)
Ingresso: una formula $\varphi$ di $\mathcal{L}_A$. Uscita: il suo livello, oppure «non di questa forma».

1. Togli i quantificatori non limitati dall'inizio finché il resto è limitato. Se compare prima un connettivo, restituisci «non di questa forma».
2. Se non è stato tolto nessun quantificatore, restituisci $\Delta_0$. Altrimenti conta i blocchi, siano $n$, e restituisci $\Sigma_n$ se il primo è $\exists$ e $\Pi_n$ se è $\forall$.
:::

```go file=examples/F5/hier/classify.go region=classify
qs, _, err := Prefix(f)
if err != nil || len(qs) == 0 {
    return Level{}, err
}
l := Level{Sigma: qs[0].Kind == fol.Ex, N: 1}
for i := 1; i < len(qs); i++ {
    if qs[i].Kind != qs[i-1].Kind {
        l.N++ // a new block starts here
    }
}
return l, nil
```

Il livello è solo un limite superiore: `Classify` colloca $\forall y \, \exists z \, (y < z \wedge x = x)$, che definisce $\mathbb{N}$, in $\Pi_2$.

::: figure fig:ahier-prefixes {fig=f5-ahier-prefixes width=1.0}
Ogni blocco di quantificatori uguali è una casella. Il prefisso $\exists \exists \forall \forall \exists$ ha $3$ blocchi ed è $\Sigma_3$.
:::

## Chiusura

::: theorem thm:ahier-closure (Chiusura)
Sia $n \ge 1$.

1. Se $R \subseteq \mathbb{N}^j$ è $\Sigma_n$ e $f \colon \mathbb{N}^k \to \mathbb{N}^j$ è calcolabile totale, allora $\{ x : R(f(x)) \}$ è $\Sigma_n$. Quindi $A \le_m B \in \Sigma_n$ implica $A \in \Sigma_n$.
2. $\Sigma_n$ è chiuso rispetto a $\wedge$, $\vee$, $\exists y$ e i quantificatori limitati $\forall y < z$ e $\exists y < z$.
3. $\Pi_n$ è chiuso rispetto a $\wedge$, $\vee$, $\forall y$ e i quantificatori limitati, e $\Delta_n$ rispetto a $\wedge$, $\vee$, $\neg$ e i quantificatori limitati.
:::

::: proof
Parte 1: $D(f(x), y)$ è decidibile.

Parte 2, per $\wedge$ e $\vee$: con variabili legate distinte, $(\exists y_1 \forall y_2 \cdots D) \wedge (\exists u_1 \forall u_2 \cdots D')$ è equivalente a $\exists y_1 \, \exists u_1 \, \forall y_2 \, \forall u_2 \cdots (D \wedge D')$, e la @prop:ahier-contraction fonde le coppie. Un $\exists y$ all'inizio si fonde con il primo blocco.

Per i quantificatori limitati si dimostra per induzione su $n \ge 0$ che $\Sigma_n$ e $\Pi_n$ sono chiusi rispetto a $\forall y < z$ e $\exists y < z$. Per $n = 0$ un programma verifica i $z$ casi. Sia $n \ge 1$. Una relazione $\Sigma_n$ ha la forma $\exists v \, P$ con $P$ in $\Pi_{n - 1}$. Allora
$$ \forall y < z \, \exists v \, P(x, y, v) \iff \exists s \, \forall y < z \, P(x, y, \operatorname{entry}(s, y + 1)). $$
Da sinistra a destra, si codificano i testimoni $v_0, \dots, v_{z - 1}$ come una singola sequenza $s$ (@thm:rgm-sequence-coding). La relazione $P(x, y, \operatorname{entry}(s, y + 1))$ è $\Pi_{n - 1}$ per la parte 1 e per i complementari (direttamente quando $n = 1$), e lo è anche la sua $\forall y < z$ per l'ipotesi induttiva. Inoltre $\exists y < z \, \exists v \, P \iff \exists v \, \exists y < z \, P$, che è $\Sigma_n$ per l'ipotesi induttiva su $\Pi_{n - 1}$. Il caso di $\Pi_n$ è quello duale, passando ai complementari.

La parte 3 segue dalla parte 2 passando ai complementari.
:::

::: lean thm:ahier-closure
:::

::: check chk:ahier-classes
1. Quale livello assegna l'@alg:ahier-classify a $\forall x \, \forall y \, \exists z \, \exists w \, (x + y < z \cdot w)$?
2. $\{ e : W_e \ne \emptyset \}$ è un insieme $\Sigma_1$? Scrivi i quantificatori.
3. Perché la dimostrazione del @thm:ahier-closure richiede la sequenza $s$ per $\forall y < z \, \exists v$?
:::
