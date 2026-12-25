---
title: Esercizi
source: content/F5-computability/04-partial-recursive/exercises.md
source_hash: "282a1548"
translator: agent
reviewed_by: ""
---

::: exercise exr:murec-total {level=1}
La funzione $x \mapsto \mu y \, [\, x + y = 3 \,]$ è totale? Determinane il dominio e i valori, e indica quale dei due casi della @fig:murec-search la lascia indefinita dove è indefinita.
:::

::: exercise exr:murec-sqrt-ten {level=1}
Calcola $\mu y \, [\, y^2 \ge x \,]$ per $x = 10$, scrivendo il valore del test per ogni $y$ che la ricerca prova. Confronta il risultato con la radice quadrata intera di $10$, e indica per quali $x$ le due funzioni coincidono.
:::

::: exercise exr:murec-half {level=1}
Scrivi l'inversa di $x \mapsto 2x$ come minimizzazione, per la @prop:murec-inverse. Determinane il dominio e usa la parte 2 della @prop:murec-inverse per decidere se $13$ e $14$ appartengono all'immagine.
:::

::: exercise exr:murec-isqrt {level=2}
Sia $r(x) = \lfloor \sqrt{x} \rfloor$.

1. Dimostra che $r(x) = \mu y \, [\, (y + 1)^2 > x \,]$, e che la ricerca si ferma per un certo $y \le x$.
2. Concludi che $r$ è ricorsiva primitiva, per la @def:prec-bounded-minimization.
3. Scrivi $r$ come termine con un solo $\operatorname{Mu}$, come nella @fig:murec-search, e valutalo per $x = 10$ con il valutatore con budget, oppure a mano.
:::

::: exercise exr:murec-finite-domain {level=2}
1. Dimostra che $f(x) = \mu y \, [\, \operatorname{sg}(x \mathbin{\dot -} 2) + y = 0 \,]$ è ricorsiva parziale con dominio $\{0, 1, 2\}$.
2. Dimostra che ogni funzione parziale con dominio finito è ricorsiva parziale.
:::

::: exercise exr:murec-composition-domain {level=2}
Siano $h(x) = \mu y \, [\, 2y = x \,]$ e $q(x) = \mu y \, [\, y^2 = x \,]$. Determina i domini di $h \circ q$, $q \circ h$ e $\operatorname{zero} \circ h$, per la @prop:murec-composition-partial. $\operatorname{zero} \circ h$ è la funzione $\operatorname{zero}$?
:::

::: exercise exr:murec-config-code {level=2}
Scrivi l'esecuzione del programma Add del Capitolo 1 sull'ingresso $0, 1$, come configurazioni $(\ell; r_0, r_1, r_2, r_3)$. Calcola il codice dell'@eq:murec-config-code della prima configurazione e di quella di arresto, e $U$ del codice dell'esecuzione. Quali codici di configurazione condivide questa esecuzione con l'esecuzione della @fig:murec-t-predicate?
:::

::: exercise exr:murec-goldbach {level=2}
1. Scrivi il predicato tra parentesi quadre dell'@eq:murec-goldbach con quantificatori limitati da $2n$, e concludi che è ricorsivo primitivo.
2. Sia $G(n)$ il predicato tra parentesi quadre dell'@eq:murec-goldbach, e $\gamma'(x) = \mu n \, [\, n \ge x \wedge G(n) \,]$. Dimostra che $\gamma'$ è ricorsiva parziale, che la congettura di Goldbach vale esattamente quando $\gamma'$ ha il dominio vuoto, e che il dominio di $\gamma'$ è finito esattamente quando la congettura ha un numero finito di controesempi.
3. Spiega perché ciò non permette a un programma di decidere se la congettura vale.
:::

::: exercise exr:murec-integers {level=2}
Con il codice $\zeta$ della @sec:murec-equivalence:

1. calcola i codici di $-2$, $3$ e $-6$, e verifica che il prodotto degli interi con codice $3$ e $6$ ha codice $11$;
2. scrivi la moltiplicazione tra interi in termini di codici come definizione per casi, e dimostra che è ricorsiva primitiva.
:::

::: exercise exr:murec-rule110 {level=2}
Codifica una riga di $n$ celle $w_1 \cdots w_n \in \{0, 1\}^n$ come $\operatorname{code}(w_1, \dots, w_n)$.

1. Dimostra che l'applicazione dal codice di una riga al codice della riga dopo un passo della regola 110, con $0$ oltre gli estremi, è ricorsiva primitiva.
2. Dimostra che $(z, t) \mapsto$ il codice della riga dopo $t$ passi è ricorsiva primitiva.
3. Quale parte del @thm:murec-step-primitive replica questo esercizio?
:::

::: exercise exr:murec-compile-registers {level=3}
1. Dimostra che il programma con macro dell'@alg:murec-compile per $\operatorname{Mu}(f)$ non modifica $R_1, \dots, R_k$, e che quello per $\operatorname{Rec}(f, g)$ modifica solo $R_0$ e $R_k, R_{k + 1}, R_{k + 2}$.
2. Il programma $\mathrm{copy}(2, 0)$, $\mathrm{halt}$ per $\operatorname{proj}^3_2$ nomina $R_0$ e $R_2$. Espandilo con l'@alg:rgm-expand usando solo i registri nuovi dopo $R_2$, eseguilo su $5, 7, 9$, e indica cosa va storto. Poi espandilo con i registri nuovi dopo $R_3$.
:::

::: exercise exr:murec-step-clear {level=3}
Aggiungi alla macchina a registri l'istruzione $\mathrm{zero}(r)$, che pone $R_r$ a $0$ e passa all'istruzione successiva, con numero $3r + 2$, mentre $\mathrm{inc}(r)$ e $\mathrm{dec}(r, j)$ hanno numero $3r + 1$ e $3\pi(r, j) + 3$. Dimostra la forma del @thm:murec-step-primitive per questa macchina, e concludi che il teorema di forma normale vale per essa.
:::

::: exercise exr:murec-graph {level=3}
Con $T = T_1$ e $U$ della @def:murec-t-predicate, mostra che:

1. $\varphi_e(x)$ è definita esattamente quando $\exists s \, T(e, x, s)$;
2. $\varphi_e(x) = y$ esattamente quando $\exists s \, [\, T(e, x, s) \wedge U(s) = y \,]$.

Quindi il dominio e il grafo di una funzione calcolabile sono proiezioni di relazioni ricorsive primitive. Il Capitolo 8 dà un nome a questa classe di insiemi.
:::

::: exercise exr:murec-pair-search {level=3}
Dimostra che nella @prop:murec-one-mu la funzione $u$ può essere scelta come $\pi_1$, la prima componente di una coppia: ogni funzione ricorsiva parziale $f$ di $k$ argomenti è $f(x) \simeq \pi_1(\mu z \, [\, g(x, z) = 0 \,])$ per una $g$ ricorsiva primitiva. (Cerca la coppia formata dal valore e dall'esecuzione.)
:::

::: exercise exr:murec-kleene1936 {level=4 source=kleene1936}
Leggi l'articolo di Kleene sulle funzioni ricorsive generali [@kleene1936].

1. In quale forma vi enuncia il teorema di forma normale, e in cosa differisce dal suo predicato rispetto al $T_k$ della @def:murec-t-predicate, che codifica esecuzioni di programmi a registri?
2. Kleene lavora con funzioni ricorsive generali, definite da sistemi di equazioni, non con programmi. Che cosa svolge il ruolo di un'esecuzione di un programma nella sua dimostrazione?
:::

::: exercise exr:murec-gandy1980 {level=4 source=gandy1980}
Leggi l'articolo di Gandy sui principi per i meccanismi [@gandy1980].

1. Enuncia i suoi quattro principi con parole tue, e verifica che un automa cellulare su righe finite, come nella @fig:murec-gandy, li soddisfa.
2. Considera una macchina le cui parti possono tutte agire l'una sull'altra entro un singolo passo, a qualsiasi distanza e senza limite sul loro numero. Quale principio viola, e perché il teorema di Gandy non dice allora nulla su ciò che calcola?
:::

::: exercise exr:murec-compute {level=2 compute=true}
Usa il pacchetto Go `examples/F5/mu`, con `go test ./F5/mu` da `examples`, oppure un tuo programma.

1. Compila i termini $\operatorname{mult}$, $\dot -$ e $\lfloor \sqrt{\cdot} \rfloor$ del pacchetto in programmi a registri, eseguili sugli argomenti della tabella della @sec:murec-to-machines, e verifica i valori, le istruzioni e i passi della tabella.
2. Valuta gli stessi termini con `Eval` e verifica il numero di chiamate. Il numero di passi di un programma compilato è approssimativamente un multiplo fisso del numero di chiamate?
3. Trova il budget minimo per cui `Eval` restituisce $\lfloor \sqrt{20} \rfloor$.
:::

::: exercise exr:murec-lean {level=2 lean=true}
In Lean con Mathlib, dimostra `Computable (fun n : ℕ => n * n + 1` a partire da `Primrec.nat_mul`, `Primrec.succ`, `Primrec.id`, `Primrec.comp`, `Primrec₂.comp` e `Primrec.to_comp`. Poi leggi gli enunciati di `Nat.rfind_spec`, `Nat.rfind_min` e `Nat.Partrec.Code.exists_code`, e indica a quali risultati di questo capitolo corrispondono.
:::

::: lean exr:murec-lean
:::
