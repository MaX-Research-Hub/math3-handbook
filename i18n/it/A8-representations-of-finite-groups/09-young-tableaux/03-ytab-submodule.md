---
title: Il teorema del sottomodulo
source: content/A8-representations-of-finite-groups/09-young-tableaux/03-ytab-submodule.md
source_hash: "d1d7f9f0"
translator: agent
reviewed_by: ""
---

Questa sezione dimostra che $S^\lambda$ è irriducibile con carattere $\chi^\lambda$. La dimostrazione di James usa un prodotto scalare su $M^\lambda$ e il lemma sulle righe e sulle colonne del Capitolo 8. Non servono i valori dei caratteri.

## Un prodotto scalare sul modulo di permutazione

Diamo a $M^\lambda$ il prodotto scalare per cui i tabloidi formano una base ortonormale:
$$ \Big\langle \sum_{\{s\}} a_{\{s\}}\{s\}, \sum_{\{s\}} b_{\{s\}}\{s\} \Big\rangle = \sum_{\{s\}} a_{\{s\}}\overline{b_{\{s\}}} . $$
Ogni $\sigma \in S_n$ permuta i tabloidi, quindi $\langle \sigma u, \sigma v \rangle = \langle u, v \rangle$ e $\langle \sigma u, v \rangle = \langle u, \sigma^{-1}v \rangle$. Quando $q$ percorre $C_t$, anche $q^{-1}$ lo percorre, e $\varepsilon(q^{-1}) = \varepsilon(q)$. Dunque
$$ \langle \kappa_t u, v \rangle = \langle u, \kappa_t v \rangle \qquad (u, v \in M^\lambda) . $$ {#eq:ytab-self-adjoint}
Per un sottomodulo $U$, il complemento ortogonale $U^\perp$ è un sottomodulo, e $M^\lambda = U \oplus U^\perp$ (@cor:msk-unitary-complement).

## Il teorema del sottomodulo di James

::: lemma lem:ytab-submodule (Il teorema del sottomodulo) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
Sia $t$ un tableau di Young di forma $\lambda$.

1. Sia $s$ un tableau di Young di forma $\mu$ di $n$. Se due numeri di una riga di $s$ stanno nella stessa colonna di $t$, allora $\kappa_t\{s\} = 0$. Se $\mu = \lambda$ e due numeri di una riga di $s$ non stanno mai nella stessa colonna di $t$, allora $\kappa_t\{s\} = \pm e_t$.
2. Per ogni $u \in M^\lambda$, $\kappa_t u$ è un multiplo di $e_t$.
3. Ogni sottomodulo $U$ di $M^\lambda$ contiene $S^\lambda$ oppure è contenuto in $(S^\lambda)^\perp$.
:::

::: proof
1. Siano $a$ e $b$ due numeri nella stessa riga di $s$ e nella stessa colonna di $t$. Allora $\tau = (a\ b)$ appartiene a $C_t$, e $\tau\{s\} = \{s\}$. Siano $p_1, \dots, p_m$ rappresentanti delle classi laterali sinistre di $\{1, \tau\}$ in $C_t$. Poiché $\varepsilon(p_i\tau) = -\varepsilon(p_i)$,
$$ \kappa_t = \sum_i \varepsilon(p_i)\,p_i(1 - \tau), \qquad \kappa_t\{s\} = \sum_i \varepsilon(p_i)\,p_i(\{s\} - \tau\{s\}) = 0 . $$
Ora sia $\mu = \lambda$, senza due numeri di una stessa riga di $s$ nella stessa colonna di $t$. Per il punto 2 del @lem:symr-row-column, per ogni $i$ i numeri della riga $i$ di $s$ stanno nelle colonne $1, \dots, \lambda_i$ di $t$, uno in ciascuna. Quindi la colonna $c$ di $t$ contiene un numero da ciascuna delle righe $1, \dots, \lambda'_c$ di $s$. Sia $q \in C_t$ la permutazione che, in ogni colonna, porta il numero che sta nella riga $i$ di $s$ nella riga $i$. Allora $qt$ e $s$ hanno le stesse righe, quindi $\{s\} = q\{t\}$. Per il @lem:ytab-polytabloid-action, $\kappa_t\{s\} = \kappa_t q\{t\} = \varepsilon(q)e_t$.
2. Scriviamo $u$ come combinazione di tabloidi e applichiamo il punto 1 a ciascuno di essi.
3. Supponiamo prima che $\kappa_t u \ne 0$ per un certo $u \in U$ e un certo tableau $t$. Per il punto 2, $\kappa_t u = ce_t$ con $c \ne 0$. Poiché $U$ è un sottomodulo, $\kappa_t u \in U$, quindi $e_t \in U$. Allora $U$ contiene ogni $\sigma e_t = e_{\sigma t}$, dunque $S^\lambda \subseteq U$. Altrimenti $\kappa_t u = 0$ per ogni $u \in U$ e ogni $t$. Per l'@eq:ytab-self-adjoint, $\langle u, e_t \rangle = \langle u, \kappa_t\{t\} \rangle = \langle \kappa_t u, \{t\} \rangle = 0$. Quindi $U \subseteq (S^\lambda)^\perp$.
:::

## I moduli di Specht sono i moduli irriducibili

::: theorem thm:ytab-irreducible (I moduli di Specht sono irriducibili) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
Siano $\lambda$ e $\mu$ partizioni di $n$.

1. $S^\lambda$ è irriducibile.
2. Se esiste un omomorfismo non nullo $S^\lambda \to M^\mu$, allora $\lambda \trianglerighteq \mu$.
3. Il carattere di $S^\lambda$ è $\chi^\lambda$. Dunque gli $S^\lambda$ sono a due a due non equivalenti, e ogni rappresentazione irriducibile di $S_n$ è equivalente a uno e uno solo di essi.
:::

::: proof
1. Sia $U$ un sottomodulo di $S^\lambda$. Per il punto 3 del @lem:ytab-submodule, $U = S^\lambda$, oppure $U \subseteq S^\lambda \cap (S^\lambda)^\perp = 0$.
2. Sia $\theta: S^\lambda \to M^\mu$ un omomorfismo non nullo. Estendiamolo a $M^\lambda = S^\lambda \oplus (S^\lambda)^\perp$ ponendolo uguale a $0$ sul secondo addendo. Gli $e_t$ generano $S^\lambda$, quindi $\theta(e_t) \ne 0$ per un certo $t$, e $\theta(e_t) = \theta(\kappa_t\{t\}) = \kappa_t\theta(\{t\})$. Scriviamo $\theta(\{t\})$ come combinazione di tabloidi di forma $\mu$. Allora $\kappa_t\{s\} \ne 0$ per uno di essi, $\{s\}$. Per il punto 1 del @lem:ytab-submodule, due numeri di una riga di $s$ non stanno mai nella stessa colonna di $t$. Per il punto 1 del @lem:symr-row-column, con $s$ al posto del suo riempimento $t$, si ottiene $\lambda \trianglerighteq \mu$.
3. Sia $\psi^\lambda$ il carattere di $S^\lambda$. Se $\psi^\lambda$ è una componente di $\xi^\mu$, allora per il teorema di Maschke $M^\mu$ ha un sottomodulo isomorfo a $S^\lambda$, e il punto 2 dà $\lambda \trianglerighteq \mu$. Quindi se $\psi^\lambda = \psi^\nu$, allora $S^\nu \subseteq M^\nu$ dà $\lambda \trianglerighteq \nu$, allo stesso modo $\nu \trianglerighteq \lambda$, e $\lambda = \nu$. Ora ordiniamo le partizioni in ordine lessicografico decrescente, che elenca $\nu$ prima di $\lambda$ ogni volta che $\nu \triangleright \lambda$ (@sec:symr-dominance). Supponiamo che $\psi^\nu = \chi^\nu$ per tutte le $\nu$ precedenti $\lambda$. Poiché $S^\lambda \subseteq M^\lambda$, $\psi^\lambda$ è una componente di $\xi^\lambda$. Per la @prop:symr-triangular è $\chi^\lambda$ oppure un $\chi^\nu$ con $\nu \triangleright \lambda$. Nel secondo caso $\psi^\lambda = \chi^\nu = \psi^\nu$ con $\nu \ne \lambda$, il che è impossibile. Quindi $\psi^\lambda = \chi^\lambda$ per ogni $\lambda$. L'ultima affermazione segue dal @thm:symr-irreducibles.
:::

Dunque $M^\lambda = S^\lambda \oplus (S^\lambda)^\perp$, dove $S^\lambda$ porta $\chi^\lambda$ e $(S^\lambda)^\perp$ porta $\xi^\lambda - \chi^\lambda$. Per $\lambda = (2, 1)$, $M^{(2, 1)} = \mathbb{C}^3$ e $S^{(2, 1)}$ è il piano dei vettori con somma delle coordinate $0$, con la retta di $(1, 1, 1)$ come suo complemento.

## Matrici razionali

::: corollary cor:ytab-rational (Rappresentazioni razionali) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
Ogni rappresentazione irriducibile di $S_n$ su $\mathbb{C}$ è equivalente a una rappresentazione con matrici a elementi razionali.
:::

::: proof
Per il @thm:ytab-irreducible, basta considerare $S^\lambda$. I politabloidi generano $S^\lambda$, quindi alcuni di essi, $e_{t_1}, \dots, e_{t_d}$, formano una base. Sia $A$ la matrice le cui colonne sono le loro coordinate nella base dei tabloidi; ha elementi interi e rango $d$. Scegliamo $d$ righe di $A$ che formano una matrice invertibile $A_0$. Per $\sigma \in S_n$, il vettore $\sigma e_{t_k} = e_{\sigma t_k}$ ha coordinate intere $b$, e $b = Ac$ per le sue coordinate $c$ nella base. Allora $c = A_0^{-1}b_0$, dove $b_0$ contiene le righe scelte di $b$. Per la regola di Cramer, $c$ è razionale.
:::

Le dimostrazioni di questa sezione valgono parola per parola su $\mathbb{Q}$, con lo stesso prodotto scalare. Su un campo di caratteristica $p$ il prodotto scalare può essere nullo su $S^\lambda$, il punto 1 del teorema può non valere, e il Capitolo 11 studia questi campi (@exr:ytab-submodule-field).

::: check chk:ytab-submodule
1. Sia $t = 12|3$ e $s = 13|2$. Calcola $\kappa_t\{s\}$ e verifica il punto 1 del @lem:ytab-submodule.
2. Usa il punto 2 del @thm:ytab-irreducible per dimostrare che $M^{(2, 2)}$ non ha sottomoduli isomorfi a $S^{(2, 1, 1)}$.
3. Trova $(S^\lambda)^\perp$ per $\lambda = (n - 1, 1)$.
:::
