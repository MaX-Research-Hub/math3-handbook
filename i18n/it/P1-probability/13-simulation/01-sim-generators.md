---
title: Numeri pseudocasuali
source: content/P1-probability/13-simulation/01-sim-generators.md
source_hash: "f8ef1743"
translator: agent
reviewed_by: ""
---

Tutti i metodi di questo capitolo partono da numeri uniformi. Un computer segue un programma, e un programma con gli stessi dati in ingresso produce lo stesso risultato. Quindi un computer non può lanciare una moneta. Quello che può fare è calcolare una lunga successione di numeri che superano i test pensati per numeri uniformi indipendenti.

## Generatori

::: definition def:pseudorandom-generator (Generatore pseudocasuale)
Un **generatore pseudocasuale** è formato da un insieme finito $\Sigma$ di stati, da una funzione $f : \Sigma \to \Sigma$, il passo, e da una funzione $g : \Sigma \to [0, 1)$, l'uscita. Da uno stato $s_0$, il seme, calcola gli stati $s_{k+1} = f(s_k)$ e restituisce i numeri $u_k = g(s_k)$ per $k = 1, 2, \dots$.
:::

::: lean def:pseudorandom-generator
:::

Nella definizione non c'è probabilità. I numeri $u_1, u_2, \dots$ sono una successione fissa, determinata dal seme. Un generatore è buono quando la successione si comporta come un campione di variabili uniformi indipendenti per le domande che ti interessano.

::: proposition prop:sim-period (Ogni generatore ripete)
Sia un generatore con $|\Sigma| = N$ stati. Allora per ogni seme esistono interi $0 \le \mu < \mu + \lambda \le N$ tali che $s_{k + \lambda} = s_k$ per ogni $k \ge \mu$. Quindi l'uscita è periodica dal tempo $\mu$ in poi, con un periodo $\lambda \le N$.
:::

::: proof
Gli $N + 1$ stati $s_0, s_1, \dots, s_N$ appartengono a un insieme di $N$ elementi, quindi due sono uguali per il principio dei cassetti: $s_\mu = s_{\mu + \lambda}$ per qualche $\mu \ge 0$ e $\lambda \ge 1$ con $\mu + \lambda \le N$. Il passo è una funzione, quindi $s_{\mu + 1} = f(s_\mu) = f(s_{\mu + \lambda}) = s_{\mu + \lambda + 1}$, e per induzione $s_{k + \lambda} = s_k$ per ogni $k \ge \mu$. Le uscite $u_k = g(s_k)$ si ripetono nello stesso modo.
:::

::: lean prop:sim-period
:::

Il più piccolo $\lambda$ di questo tipo è il [periodo]{.idx} del generatore a partire dal seme. Una simulazione che usa più numeri del periodo usa due volte gli stessi numeri, e allora le sue barre d'errore sono false.

## Generatori congruenziali lineari

I primi generatori sui computer elettronici furono il metodo del quadrato medio di John von Neumann e i generatori congruenziali lineari di Derrick Lehmer (1949) [@vonneumann1951; @lehmer1951]. Fissa un modulo $m$, un moltiplicatore $a$ e un incremento $c$, e poni
$$ x_{k+1} = (a x_k + c) \bmod m , \qquad u_k = \frac{x_k}{m} . $$ {#eq:sim-lcg}
Lo stato è tutto $x_k \in \{0, 1, \dots, m - 1\}$, quindi il periodo è al più $m$.

## I generatori di Go

Il pacchetto `math/rand/v2` di Go, introdotto nel 2024, ha due generatori. Tutti e due soddisfano la @def:pseudorandom-generator.

- `PCG` ha uno stato di 128 bit e il passo di un generatore congruenziale lineare con $m = 2^{128}$. Questa è la famiglia PCG di Melissa O'Neill (2014) [@oneill2014]. Il periodo è $2^{128}$.
- `ChaCha8` è costruito sul cifrario a flusso ChaCha con 8 giri. È più lento di PCG, ma è sicuro per chiavi e password.

Negli esempi di questo libro, `rand.New(rand.NewPCG(1, 2026))` crea un generatore PCG con seme formato dai due numeri 1 e 2026. Il suo primo `Float64` è $0.864402$, ed è lo stesso su ogni computer e a ogni esecuzione.

Il metodo `Float64` restituisce ognuno dei $2^{53}$ numeri $j / 2^{53}$, $0 \le j < 2^{53}$, con la stessa probabilità, se i bit sono equilibrati. Il valore 0 può comparire, il valore 1 no. Il valore 0 è un problema per formule come $-\ln U$, come avvertito nel @pit:cl-log-zero.

## Semi e riproducibilità

Una simulazione con un seme fisso è un programma deterministico. Un test può fissare il seme e verificare numeri esatti, e un lettore può ripetere un calcolo di questo libro e ottenere i numeri nel testo. Tutti i test degli esempi in Go fissano i loro semi.

Un seme fisso ha un costo: un'esecuzione è un solo campione. Per vedere la variazione di una stima, esegui la simulazione con diversi semi, oppure usa un'unica esecuzione lunga e le barre d'errore della @sec:sim-monte-carlo. Non scegliere mai il seme dopo aver visto il risultato.

## Che cosa non è un generatore

Una successione pseudocasuale non è casuale, e i teoremi di probabilità non valgono direttamente per lei.

::: remark rem:sim-ideal (Il generatore ideale)
D'ora in poi supponi che un programma possa estrarre una successione $U_1, U_2, \dots$ di variabili aleatorie indipendenti, ognuna uniforme su $(0, 1)$. Ogni teorema di questo capitolo è un teorema su questa successione ideale. Vale per un programma se il generatore imita bene la successione ideale, e la @sec:sim-testing lo verifica.
:::

::: check chk:sim-generators
1. Esegui il generatore $x_{k+1} = (5 x_k + 1) \bmod 8$ dal seme 0. Qual è il suo periodo?
2. Un generatore ha uno stato di 32 bit. Una simulazione richiede $10^{10}$ numeri. Che cosa va storto?
3. Perché i test degli esempi in Go fissano il seme, e che cosa un seme fisso non mostra?
:::
