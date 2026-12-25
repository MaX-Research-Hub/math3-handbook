---
title: "Un'applicazione: il teorema di Ax-Grothendieck"
source: content/F2-logic/09-definability-theories/07-dfn-ax-grothendieck.md
source_hash: "6301c7ca"
translator: agent
reviewed_by: ""
---

Questa sezione usa la completezza di $\mathrm{ACF}_p$ e la compattezza per dimostrare un teorema sui polinomi su $\mathbb{C}$. Un'*applicazione polinomiale* $f \colon \mathbb{C}^n \to \mathbb{C}^n$ è un'applicazione $f = (f_1, \dots, f_n)$, dove ogni $f_i$ è un polinomio in $n$ variabili a coefficienti complessi. L'applicazione $x \mapsto x^2$ di $\mathbb{C}$ è suriettiva ma non iniettiva. Il teorema afferma che la condizione opposta vale sempre.

::: proposition prop:dfn-ax-grothendieck (Ax-Grothendieck)
Ogni applicazione polinomiale iniettiva $f \colon \mathbb{C}^n \to \mathbb{C}^n$ è suriettiva.
:::

::: lean prop:dfn-ax-grothendieck
:::

La dimostrazione passa per i campi finiti, come mostra la @fig:dfn-ax-grothendieck. Per un insieme finito l'enunciato è il principio dei cassetti. La chiusura algebrica di $\mathbb{F}_p$ è un'unione di campi finiti, quindi l'enunciato vale anche lì. La completezza lo estende a tutti i modelli di $\mathrm{ACF}_p$, e la compattezza lo estende dalla caratteristica $p$ alla caratteristica $0$.

::: figure fig:dfn-ax-grothendieck {fig=f2-dfn-ax-grothendieck width=0.95}
Lo schema della dimostrazione della @prop:dfn-ax-grothendieck. Ogni freccia porta il nome dello strumento che trasporta l'enunciato $\sigma_{n,d}$ di un passo verso destra.
:::

## L'enunciato

I coefficienti di $f$ non sono simboli di $\mathcal{L}_{\mathrm{ring}}$, quindi quantifichiamo su di essi. Fissiamo $n$ e $d$. C'è un numero finito di monomi $m_1, \dots, m_N$ nelle variabili $x_1, \dots, x_n$ di grado al massimo $d$. Per le variabili $c_{i,j}$ con $i \leq n$ e $j \leq N$, sia $f_i(\bar{x})$ il termine $c_{i,1} m_1 + \dots + c_{i,N} m_N$. Sia $\sigma_{n,d}$ l'enunciato
$$
\forall \bar{c} \, \Big( \forall \bar{x} \, \forall \bar{y} \, \big( \textstyle\bigwedge_{i} f_i(\bar{x}) = f_i(\bar{y}) \to \bigwedge_{i} x_i = y_i \big) \to \forall \bar{z} \, \exists \bar{x} \, \textstyle\bigwedge_{i} f_i(\bar{x}) = z_i \Big) ,
$$
dove $\bar{c}$ elenca tutti i $c_{i,j}$ e ogni congiunzione varia su $i = 1, \dots, n$. Un campo $K$ soddisfa $\sigma_{n,d}$ esattamente quando ogni applicazione polinomiale iniettiva $K^n \to K^n$ di grado al massimo $d$ è suriettiva. Quindi la @prop:dfn-ax-grothendieck afferma che $\mathbb{C} \models \sigma_{n,d}$ per ogni $n$ e $d$.

## Campi finiti e loro unione

::: lemma lem:dfn-ax-finite
Sia $L$ un campo finito. Ogni applicazione polinomiale iniettiva $L^n \to L^n$ è suriettiva. Quindi $L \models \sigma_{n,d}$ per ogni $n$ e $d$.
:::

::: proof
L'insieme $L^n$ è finito, e una funzione iniettiva da un insieme finito in sé stesso è suriettiva.
:::

Sia $p$ un primo e sia $K_p$ una chiusura algebrica di $\mathbb{F}_p$. Usiamo un fatto di algebra: ogni sottoinsieme finito di $K_p$ è contenuto in un sottocampo finito di $K_p$. Ogni elemento di $K_p$ è radice di un polinomio a coefficienti in $\mathbb{F}_p$, e un numero finito di queste radici genera un campo di dimensione finita su $\mathbb{F}_p$, che è un campo finito.

::: lemma lem:dfn-ax-closure
Per ogni primo $p$ vale $K_p \models \sigma_{n,d}$ per ogni $n$ e $d$. Quindi $\mathrm{ACF}_p \models \sigma_{n,d}$.
:::

::: proof
Sia $f \colon K_p^n \to K_p^n$ un'applicazione polinomiale iniettiva e sia $\bar{b} \in K_p^n$. Sia $L$ un sottocampo finito di $K_p$ che contiene i coefficienti di $f$ e le coordinate di $\bar{b}$. Le somme e i prodotti di elementi di $L$ appartengono a $L$, quindi $f$ manda $L^n$ in $L^n$, e la restrizione è iniettiva. Per il @lem:dfn-ax-finite la restrizione è suriettiva, quindi $\bar{b} = f(\bar{a})$ per un certo $\bar{a} \in L^n$. Questo dimostra che $K_p \models \sigma_{n,d}$.

Il campo $K_p$ è un modello di $\mathrm{ACF}_p$, e $\mathrm{ACF}_p$ è completa per la @prop:dfn-acf-complete. Quindi $\neg \sigma_{n,d} \notin \mathrm{ACF}_p$, e perciò $\sigma_{n,d} \in \mathrm{ACF}_p$.
:::

## Dalla caratteristica $p$ alla caratteristica $0$

::: lemma lem:dfn-lefschetz (Principio di Lefschetz)
Per ogni enunciato $\sigma$ di $\mathcal{L}_{\mathrm{ring}}$, queste affermazioni sono equivalenti.

1. $\mathbb{C} \models \sigma$.
2. $\mathrm{ACF}_0 \models \sigma$.
3. Esiste un numero $N$ tale che $\mathrm{ACF}_p \models \sigma$ per ogni primo $p > N$.
4. $\mathrm{ACF}_p \models \sigma$ per infiniti primi $p$.
:::

::: proof
Le affermazioni (1) e (2) sono equivalenti per la @prop:dfn-complete-iff-equivalent, poiché $\mathrm{ACF}_0$ è completa e $\mathbb{C}$ ne è un modello.

Da (2) a (3). L'insieme $F \cup \{\alpha_n : n \geq 1\} \cup \{\neg \chi_n : n \geq 1\}$ ha come conseguenza $\sigma$. Per il @cor:lsk-compactness-consequence lo stesso vale per un sottoinsieme finito, che è contenuto in $F \cup \{\alpha_n : n \geq 1\} \cup \{\neg \chi_n : n \leq N\}$ per un certo $N$. Un modello di $\mathrm{ACF}_p$ con $p > N$ soddisfa questi enunciati, quindi soddisfa $\sigma$. È il ragionamento della @prop:lsk-char-p.

Da (3) a (4) non c'è nulla da dimostrare.

Da (4) a (2). Se $\mathrm{ACF}_0 \not\models \sigma$, allora $\mathrm{ACF}_0 \models \neg \sigma$ per completezza. Per il passo da (2) a (3) applicato a $\neg \sigma$, esiste $N$ tale che $\mathrm{ACF}_p \models \neg \sigma$ per $p > N$. Ogni $\mathrm{ACF}_p$ ha un modello, quindi $\mathrm{ACF}_p \not\models \sigma$ per $p > N$. Ciò contraddice (4).
:::

::: lean lem:dfn-lefschetz
:::

::: proof (Dimostrazione della @prop:dfn-ax-grothendieck)
Sia $f$ iniettiva di grado al massimo $d$. Per il @lem:dfn-ax-closure si ha $\mathrm{ACF}_p \models \sigma_{n,d}$ per ogni primo $p$. Per il @lem:dfn-lefschetz si ha $\mathbb{C} \models \sigma_{n,d}$. Assegniamo alle variabili $\bar{c}$ i coefficienti di $f$: l'ipotesi dell'implicazione è soddisfatta, quindi $f$ è suriettiva.
:::

La dimostrazione mostra che ogni punto ha una controimmagine, ma non dà un metodo per trovarla. Il teorema vale in ogni campo algebricamente chiuso di caratteristica $0$ con la stessa dimostrazione, perché il @lem:dfn-lefschetz vale anche con un qualsiasi modello di $\mathrm{ACF}_0$ al posto di $\mathbb{C}$. Non vale per campi che non sono algebricamente chiusi (@chk:dfn-ax-grothendieck).

::: check chk:dfn-ax-grothendieck
1. Dimostra che $x \mapsto x^3$ è un'applicazione iniettiva da $\mathbb{Q}$ a $\mathbb{Q}$ che non è suriettiva. Quale passo della dimostrazione non vale per $\mathbb{Q}$?
2. Scrivi esplicitamente $\sigma_{1,2}$.
3. In quale passo della dimostrazione si usa la compattezza?
:::
