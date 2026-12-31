---
title: Spazi di probabilità discreti
source: content/P1-probability/01-probability-spaces/06-ps-discrete.md
source_hash: "81174b61"
translator: agent
reviewed_by: ""
---

La moneta lanciata fino alla prima testa ha dato i pesi $2^{-n}$ su $\Omega = \{1, 2, 3, \ldots\}$, e abbiamo calcolato la probabilità di un lancio di posto pari come somma di pesi. I lanci infiniti e il dardo non seguivano questa ricetta, perché i loro spazi campionari non sono numerabili. Su uno spazio campionario numerabile la ricetta funziona, e questa sezione lo dimostra. È il quadro della maggior parte del corso di matematica discreta, con «finito» sostituito da «numerabile».

## Somme su insiemi numerabili

Un insieme numerabile in generale non ha un ordine naturale, quindi una somma su di non è una serie con un ordine dato. Dobbiamo prima dire che cosa significa $\sum_{\omega \in A} p(\omega)$ quando $A$ è infinito. Per termini non negativi, l'ordine non conta, e possiamo usare somme finite.

Per $p : \Omega \to [0, \infty)$ e $A \subseteq \Omega$, definisci
$$ \sum_{\omega \in A} p(\omega) = \sup \left\{ \sum_{\omega \in E} p(\omega) : E \subseteq A, \ E \text{ finito} \right\} , $$
un numero in $[0, \infty]$. Se $A = \{a_1, a_2, a_3, \ldots\}$ è elencato senza ripetizioni, questa è la somma della [[series|serie]] $\sum_k p(a_k)$. Infatti ogni somma parziale è una somma su un insieme finito $E$, quindi la serie è al più l'estremo superiore. Inoltre ogni insieme finito $E \subseteq A$ sta in $\{a_1, \ldots, a_K\}$ per qualche $K$, quindi la sua somma è al più una somma parziale. In particolare la serie ha la stessa somma per ogni ordine di enumerazione, come dice la @prop:ser-rearrange-absolute.

::: definition def:discrete-probability-space (Spazio di probabilità discreto)
Sia $\Omega$ un insieme numerabile e sia $p : \Omega \to [0, \infty)$ una funzione con $\sum_{\omega \in \Omega} p(\omega) = 1$. Per ogni $A \subseteq \Omega$ poni
$$ \mathbb{P}(A) = \sum_{\omega \in A} p(\omega) . $$
La terna $(\Omega, \mathcal{P}(\Omega), \mathbb{P})$ è uno **spazio di probabilità discreto**, e $p$ è la sua funzione di massa.
:::

::: lean def:discrete-probability-space
:::

La definizione chiama la terna uno spazio di probabilità. La proposizione seguente mostra che merita questo nome.

::: proposition prop:ps-discrete-is-space (I pesi danno una probabilità)
La terna della @def:discrete-probability-space è uno spazio di probabilità, e $\mathbb{P}(\{\omega\}) = p(\omega)$ per ogni $\omega \in \Omega$.
:::

::: proof
$\mathcal{P}(\Omega)$ è una σ-algebra. Per ogni $A$, ogni somma finita su $E \subseteq A$ è anche una somma finita su un sottoinsieme di $\Omega$, quindi $0 \le \mathbb{P}(A) \le \mathbb{P}(\Omega) = 1$. Per un singolo esito, gli unici sottoinsiemi finiti sono $\varnothing$ e $\{\omega\}$, quindi $\mathbb{P}(\{\omega\}) = p(\omega)$.

Siano $A_1, A_2, \ldots$ a due a due disgiunti, con unione $A$. Dimostriamo due disuguaglianze.

Primo: $\mathbb{P}(A) \le \sum_n \mathbb{P}(A_n)$. Sia $E \subseteq A$ finito. Poiché gli insiemi $A_n$ sono disgiunti, $E$ si scompone negli insiemi finiti disgiunti $E \cap A_n$, e solo un numero finito di essi, diciamo per $n \le N$, non è vuoto. Quindi
$$ \sum_{\omega \in E} p(\omega) = \sum_{n=1}^{N} \sum_{\omega \in E \cap A_n} p(\omega) \le \sum_{n=1}^{N} \mathbb{P}(A_n) \le \sum_{n=1}^{\infty} \mathbb{P}(A_n) . $$
Questo vale per ogni $E \subseteq A$ finito, quindi vale per l'estremo superiore $\mathbb{P}(A)$.

Secondo: $\sum_n \mathbb{P}(A_n) \le \mathbb{P}(A)$. Fissa $N$ e $\varepsilon > 0$. Per ogni $n \le N$ scegli un sottoinsieme finito $E_n \subseteq A_n$ con $\sum_{E_n} p > \mathbb{P}(A_n) - \varepsilon / N$, per definizione di estremo superiore. Gli insiemi $E_1, \ldots, E_N$ sono disgiunti e contenuti in $A$, quindi la loro unione $E$ è un sottoinsieme finito di $A$, e
$$ \sum_{n=1}^{N} \mathbb{P}(A_n) - \varepsilon < \sum_{n=1}^{N} \sum_{\omega \in E_n} p(\omega) = \sum_{\omega \in E} p(\omega) \le \mathbb{P}(A) . $$
Poiché $\varepsilon > 0$ è arbitrario, ogni somma parziale $\sum_{n \le N} \mathbb{P}(A_n)$ è al più $\mathbb{P}(A)$, e lo è anche il suo limite.
:::

::: lean prop:ps-discrete-is-space
:::

Quindi una probabilità su un insieme numerabile è la stessa cosa di una funzione di massa. Viceversa, ogni misura di probabilità $\mathbb{P}$ su $(\Omega, \mathcal{P}(\Omega))$ con $\Omega$ numerabile viene dai pesi $p(\omega) = \mathbb{P}(\{\omega\})$: ogni $A$ è l'unione numerabile e disgiunta dei suoi punti, quindi l'additività numerabile dà $\mathbb{P}(A) = \sum_{\omega \in A} p(\omega)$.

## Esempi

::: example ex:ps-discrete-examples (Spazi di probabilità discreti)
1. Ogni spazio finito della @prop:finite-space-is-probability-space è discreto.
2. La prima testa: $\Omega = \{1, 2, \ldots\}$ con $p(n) = 2^{-n}$. Più in generale, per una moneta con probabilità di testa $q \in (0, 1]$, $p(n) = (1 - q)^{n-1} q$. La somma di questi pesi è $q \cdot \frac{1}{1 - (1 - q)} = 1$ per la serie geometrica.
3. Eventi rari: $\Omega = \{0, 1, 2, \ldots\}$ con $p(n) = e^{-\lambda} \lambda^n / n!$ per un numero $\lambda > 0$. La somma di questi pesi è $e^{-\lambda} e^{\lambda} = 1$, per la serie della funzione esponenziale. Il Capitolo 5 mostra da dove vengono.
4. Un esito certo: fissa $a \in \Omega$ e poni $p(a) = 1$ e $p(\omega) = 0$ per $\omega \ne a$. Allora $\mathbb{P}(A) = 1$ quando $a \in A$ e $\mathbb{P}(A) = 0$ altrimenti. Questa è la massa puntuale in $a$.
:::

::: example ex:ps-discrete-worked (Un esempio svolto con pesi)
Su $\Omega = \{1, 2, 3, \ldots\}$, poni $p(n) = c / (n(n + 1))$. Trova $c$ e trova la probabilità dell'evento $\{n \ge 10\}$.

I termini si cancellano a catena: $\frac{1}{n(n + 1)} = \frac1n - \frac{1}{n + 1}$, quindi le somme parziali sono $1 - \frac{1}{N + 1}$, e la somma totale è 1. Quindi $c = 1$. Allo stesso modo,
$$ \mathbb{P}(\{n \ge 10\}) = \sum_{n=10}^{\infty} \left(\frac1n - \frac{1}{n + 1}\right) = \frac{1}{10} . $$
:::

Un controesempio: non esiste una scelta uniforme di un numero naturale. Supponi che $\mathbb{P}$ sia una probabilità su $\mathbb{N} = \{0, 1, 2, \ldots\}$ con lo stesso peso $c$ per ogni numero. Se $c = 0$, allora $\mathbb{P}(\mathbb{N}) = 0 + 0 + \cdots = 0$. Se $c > 0$, allora $\mathbb{P}(\{0, \ldots, n\}) = (n + 1) c > 1$ per $n$ abbastanza grande. Tutti e due i casi contraddicono $\mathbb{P}(\mathbb{N}) = 1$. Un'espressione come «scegli un numero naturale a caso» non ha significato finché non si assegnano i pesi.

::: pitfall pit:ps-weights-not-density (I pesi non sono per forza uguali)
Su un insieme finito spesso si prendono pesi uguali. Su un insieme infinito numerabile i pesi uguali sono impossibili, come mostra il controesempio. Quindi un modello discreto su un insieme infinito privilegia sempre alcuni esiti. Quando un problema parla di «un intero casuale», chiedi quali pesi intende, oppure se intende un limite di scelte uniformi su $\{1, \ldots, n\}$.
:::

::: check chk:ps-discrete
1. Su $\{1, 2, 3, \ldots\}$ con $p(n) = 2^{-n}$, trova la probabilità che la prima testa esca a un lancio di posto divisibile per 3.
2. Per quali valori di $c$ la funzione $p(n) = c \cdot 3^{-n}$, $n = 0, 1, 2, \ldots$, è una funzione di massa?
3. Perché la @def:discrete-probability-space non funziona per gli infiniti lanci della moneta della @sec:ps-beyond-finite?
:::
