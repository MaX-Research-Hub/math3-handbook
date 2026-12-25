---
title: Esercizi
source: content/F5-computability/08-computably-enumerable/exercises.md
source_hash: "7fedb55e"
translator: agent
reviewed_by: ""
---

::: exercise exr:cenum-evens {level=1}
Descrivi l'insieme dei numeri pari in ciascuna delle quattro forme del @thm:cenum-equivalent-forms.
:::

::: exercise exr:cenum-squares {level=1}
Dimostra che l'immagine di $x \mapsto x^2$ è r.e. Poi dimostra che l'immagine di ogni funzione calcolabile totale strettamente crescente è decidibile. Concludi che nessun programma stampa i membri di $K$ in ordine crescente.
:::

::: exercise exr:cenum-injective {level=1}
Dimostra che ogni insieme r.e. infinito è l'immagine di una funzione calcolabile totale iniettiva. Quali insiemi r.e. non lo sono?
:::

::: exercise exr:cenum-dlo {level=1}
Dimostra che la teoria $\mathrm{DLO}$ degli ordini lineari densi senza estremi è decidibile. Usa la @prop:dfn-dlo-complete.
:::

::: exercise exr:cenum-uniform {level=2}
Trova funzioni calcolabili totali $u$ e $i$ di due argomenti tali che $W_{u(a, b)} = W_a \cup W_b$ e $W_{i(a, b)} = W_a \cap W_b$ per ogni $a$ e $b$.
:::

::: exercise exr:cenum-decidable-subset {level=2}
Dimostra che ogni insieme r.e. infinito ha un sottoinsieme infinito decidibile.
:::

::: exercise exr:cenum-tot-diagonal {level=2}
Dimostra senza il @thm:cenum-rice-shapiro che $\mathrm{Tot}$ non è r.e. Supponiamo che $\mathrm{Tot}$ sia l'immagine di una funzione calcolabile totale $h$, e considera $x \mapsto \varphi_{h(x)}(x) + 1$.
:::

::: exercise exr:cenum-graph {level=2}
Dimostra che una funzione parziale $f \colon \mathbb{N} \rightharpoonup \mathbb{N}$ è calcolabile se e solo se il suo grafo $\{ (x, y) : f(x) = y \}$ è r.e.
:::

::: exercise exr:cenum-cofinite {level=2}
Dimostra che $\{ e : \mathbb{N} \setminus W_e \text{ è finito} \}$ non è né r.e. né co-r.e.
:::

::: exercise exr:cenum-self-domain {level=2}
Dimostra che esiste un $e$ tale che $W_e = \{ e \}$, e un $e$ tale che $P_e$ e $P_{e + 1}$ calcolano la stessa funzione.
:::

::: exercise exr:cenum-finite-codes {level=3}
Codifica una funzione finita $\theta$ con dominio $x_1 < \dots < x_k$ come $\operatorname{code}(\pi(x_1, \theta(x_1)), \dots, \pi(x_k, \theta(x_k)))$. Sia $\mathcal{C}$ una classe r.e. Dimostra che l'insieme dei codici delle funzioni finite in $\mathcal{C}$ è r.e.
:::

::: exercise exr:cenum-converse {level=3}
Sia $\mathcal{C}$ la classe delle funzioni calcolabili parziali $\psi$ definite in qualche punto di $\overline{K}$. Dimostra che $\mathcal{C}$ ha la proprietà del @thm:cenum-rice-shapiro ma non è r.e.
:::

::: exercise exr:cenum-index-inseparable {level=3}
Dimostra con il @thm:cenum-recursion che $\{ e : \varphi_e(0) = 0 \}$ e $\{ e : \varphi_e(0) = 1 \}$ sono ricorsivamente inseparabili.
:::

::: exercise exr:cenum-simple {level=3}
Post chiamò *semplice* un insieme r.e. $S$ se $\overline{S}$ è infinito e non contiene alcun insieme r.e. infinito [@post1944]. Un programma intreccia la ricerca su tutti gli $e$, $x$ e $t$, e inserisce in $S$, per ogni $e$, il primo $x > 2e$ che trova in $W_e$. Dimostra che $S$ è semplice e non decidibile.
:::

::: exercise exr:cenum-kleene1938 {level=4 source=kleene1938}
Kleene enunciò il teorema di ricorsione in questa forma: per ogni funzione calcolabile parziale $\psi(z, x)$ esiste un $e$ tale che $\varphi_e(x) \simeq \psi(e, x)$ per ogni $x$. Deducilo dal @thm:cenum-recursion, e deduci il @thm:cenum-recursion da esso.
:::

::: exercise exr:cenum-thompson1984 {level=4 source=thompson1984}
Costruisci un modello del compilatore di Thompson. Sia $h$ totale e calcolabile, il compilatore onesto, e siano $L \ne s$ e $L'$ numeri: il programma di login, il sorgente di un compilatore e un programma di login con una porta sul retro. Dimostra che esiste un $e$ tale che $\varphi_e(L) = L'$, $\varphi_e(s) = e$ e $\varphi_e(x) = h(x)$ per ogni altro $x$. Spiega perché $e$, dato il sorgente pulito $s$, riproduce sé stesso.
:::

::: exercise exr:cenum-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/ce`.

1. Esegui `EnumerateK(60)`. Quanti membri di $K$ elenca, e quali numeri fino a $60$ mancano?
2. Scrivi un trasformatore per i numeri di Fibonacci, come `fact` lo è per il fattoriale nei test, ed esegui il suo punto fisso su $20$. Finisce con $1000$ unità di carburante?
3. Scrivi un programma Go nel pacchetto `main` che stampa il proprio testo con `fmt.Printf`, e un test che confronta la sua uscita con il file, byte per byte, come fa `TestQuine`.
:::

::: exercise exr:cenum-lean {level=2 lean=true}
In Lean con Mathlib, dimostra che un predicato `p : ℕ → Prop` con un'istanza `DecidablePred`, `REPred p` e `REPred fun n => ¬p n` è calcolabile. Usa `ComputablePred.computable_iff_re_compl_re` e indica quale teorema di questo capitolo è questo.
:::

::: lean exr:cenum-lean
:::
