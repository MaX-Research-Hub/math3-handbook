---
title: I limiti dei teoremi e la strada che resta
source: content/F2-logic/11-incompleteness/07-inc-road.md
source_hash: "9f1c4e7e"
translator: agent
reviewed_by: ""
---

I teoremi d'incompletezza vengono spesso citati in forme che non sostengono. Questa sezione prima elenca ciò che non dicono. Poi trae un'altra conseguenza, l'indecidibilità della dimostrabilità, ed elenca ciò che F5, *Calcolabilità*, dimostra.

## Ciò che i teoremi non dicono

Ogni ipotesi del @thm:inc-first è necessaria. La @fig:inc-map colloca le teorie di questo volume.

1. Non ogni teoria aritmetica è incompleta. L'aritmetica di Presburger è completa e decidibile (@thm:pa-presburger-complete). Il suo linguaggio non ha moltiplicazione, quindi non contiene $\mathsf{Q}$, e il @thm:inc-first non si applica.
2. La teoria $\operatorname{Th}(\mathfrak{N})$ contiene $\mathsf{Q}$ ed è completa (@prop:dfn-th-complete). Quindi il suo insieme di assiomi non è decidibile e nessun programma lo elenca (@exr:inc-th-not-listable). L'incompletezza è una proprietà delle teorie che un programma può verificare, non dell'aritmetica.
3. L'enunciato $G_T$ non è «vero ma non dimostrabile» in senso assoluto. È vero in $\mathfrak{N}$ e non dimostrabile in $T$. La teoria $T \cup \{G_T\}$ lo dimostra, e questa teoria ha il proprio enunciato $G_{T \cup \{G_T\}}$ che non decide.
4. Il secondo teorema non dice che la coerenza di $\mathsf{PA}$ sia in dubbio. Dice che $\mathsf{PA}$ non dimostra $\mathrm{Con}_{\mathsf{PA}}$. Teorie più forti lo dimostrano. La teoria degli insiemi dimostra che $\mathfrak{N}$ è un modello di $\mathsf{PA}$, quindi per la correttezza dimostra $\mathrm{Con}_{\mathsf{PA}}$. F13, *Teoria della dimostrazione*, dimostra $\mathrm{Con}_{\mathsf{PA}}$ in una teoria debole con un principio aggiunto, l'induzione lungo l'ordinale $\varepsilon_0$.
5. I teoremi richiedono una teoria che un programma possa verificare, ma basta un elenco. Se un programma elenca gli assiomi $\alpha_0, \alpha_1, \dots$ di $T$, si sostituisce $\alpha_n$ con la congiunzione di $n + 1$ copie di $\alpha_n$. Il nuovo insieme di assiomi ha gli stessi teoremi, ed è decidibile: conta le copie, poi esegui l'elenco fino a quell'indice.

::: figure fig:inc-map {fig=f2-inc-map width=0.95}
Teorie aritmetiche. L'aritmetica di Presburger $\mathsf{Pr}$ è completa e decidibile, e non contiene $\mathsf{Q}$. Le teorie $\mathsf{Q} \subseteq \mathsf{PA} \subseteq \mathsf{PA} \cup \{\mathrm{Con}_{\mathsf{PA}}\}$ hanno insiemi di assiomi decidibili e non sono complete. La teoria $\operatorname{Th}(\mathfrak{N})$ le contiene tutte ed è completa, e nessun programma la elenca.
:::

## La dimostrabilità non è decidibile

L'ragionamento diagonale del teorema di Tarski funziona per ogni insieme che è rappresentato in $\mathsf{Q}$. Con l'insieme dei teoremi di $T$ si ottiene il risultato seguente. Qui la teoria $T$ può anche non avere un insieme di assiomi decidibile.

::: corollary cor:inc-church (Indecidibilità della dimostrabilità)
1. Sia $T$ una teoria coerente in $\mathcal{L}_A$ che contiene $\mathsf{Q}$. Allora nessun programma decide, per ogni enunciato $\sigma$, se $T \vdash \sigma$.
2. Nessun programma decide, per ogni enunciato $\sigma$ di $\mathcal{L}_A$, se $\sigma$ è valido.
:::

::: proof
1. Supponiamo che un programma decida se $T \vdash \sigma$. Allora un programma decide l'appartenenza all'insieme $D$ dei numeri di Gödel dei teoremi di $T$: decodifica il numero con l'@alg:inc-decode, verifica che sia un enunciato, ed esegui il primo programma. Per il punto 2 della @prop:inc-representability, una formula $\theta(y)$ rappresenta $D$ in $\mathsf{Q}$. Il lemma diagonale, applicato a $\neg \theta(y)$, dà $\sigma$ con $\mathsf{Q} \vdash \sigma \leftrightarrow \neg \theta(\overline{\ulcorner \sigma \urcorner})$. Se $T \vdash \sigma$, allora $\ulcorner \sigma \urcorner \in D$, quindi $\mathsf{Q} \vdash \theta(\overline{\ulcorner \sigma \urcorner})$, quindi $\mathsf{Q} \vdash \neg \sigma$, e $T$ è incoerente. Se $T \nvdash \sigma$, allora $\mathsf{Q} \vdash \neg \theta(\overline{\ulcorner \sigma \urcorner})$, quindi $\mathsf{Q} \vdash \sigma$, e $T \vdash \sigma$. Entrambi i casi sono impossibili.
2. Sia $\kappa$ la congiunzione degli otto assiomi di $\mathsf{Q}$. Un enunciato $\sigma$ è un teorema di $\mathsf{Q}$ se e solo se $\vdash \kappa \to \sigma$, per ${\to}\mathrm{I}$ e ${\to}\mathrm{E}$, e se e solo se $\kappa \to \sigma$ è valido, per la correttezza e il teorema di completezza (@thm:henk-completeness). Quindi un programma che decide la validità decide anche la dimostrabilità in $\mathsf{Q}$. La teoria $\mathsf{Q}$ è coerente, poiché $\mathfrak{N} \models \mathsf{Q}$, e il punto 1 si applica.
:::

Il punto 2 è la forma del teorema di Church (@thm:henk-church) per il linguaggio $\mathcal{L}_A$ [@church1936; @turing1937]. Insieme alla @prop:henk-listable mostra che nessun programma elenca gli enunciati di $\mathcal{L}_A$ che non sono validi. Il punto 1 dà anche una seconda dimostrazione della conclusione del @cor:inc-rosser. Una teoria completa con un insieme di assiomi elencabile è decidibile (@rem:dfn-complete-decidable), e per il punto 1 una $T$ coerente che contiene $\mathsf{Q}$ non è decidibile. Quindi una $T$ così non è completa. Questa dimostrazione non indica però un enunciato che $T$ non decide.

## Che cosa dimostra F5

Due risultati di questo capitolo sono solo enunciati: il teorema di rappresentabilità (@prop:inc-representability) e le condizioni di derivabilità (@prop:inc-derivability-conditions). Entrambi richiedono una definizione esatta di programma. F5, *Calcolabilità*, la dà, e la @fig:inc-road mostra come le parti si incastrano.

::: figure fig:inc-road {fig=f2-inc-road width=0.95}
I risultati di questo capitolo. I risultati nei riquadri tratteggiati sono enunciati qui e dimostrati in F5: rappresentabilità e condizioni di derivabilità. Gli altri sono dimostrati in questo capitolo a partire da questi, dalla codifica della @sec:inc-numbering e dalla funzione $\beta$ della @sec:inc-beta.
:::

F5 definisce le funzioni calcolabili in diversi modi, per macchine e per ricorsione, e dimostra che le definizioni coincidono. Dimostra che un insieme è decidibile se e solo se sia l'insieme sia il suo complementare sono elencabili, e che l'insieme dei programmi che si fermano è elencabile ma non decidibile. Dimostra la @prop:inc-representability con la funzione $\beta$ della @sec:inc-beta. F8, *Teoria dei modelli*, ritorna ai modelli non standard di $\mathsf{PA}$, in cui $\neg G_{\mathsf{PA}}$ è vero e il testimone di $\mathrm{Prov}_{\mathsf{PA}}$ è un numero non standard. F13, *Teoria della dimostrazione*, misura la forza di $\mathsf{PA}$ e dimostra $\mathrm{Con}_{\mathsf{PA}}$ come descritto sopra.

::: check chk:inc-road
1. L'aritmetica di Presburger ha un insieme di assiomi decidibile ed è coerente. Quale ipotesi del @thm:inc-first non vale in questo caso?
2. Sia $\mathfrak{M}$ un modello di $\mathsf{PA} \cup \{\neg G_{\mathsf{PA}}\}$. Spiega perché un elemento $c$ con $\mathfrak{M} \models \mathrm{Prf}_{\mathsf{PA}}[c, \ulcorner G_{\mathsf{PA}} \urcorner]$ non è il valore di un numerale.
3. Perché il punto 1 del @cor:inc-church non richiede un insieme di assiomi decidibile, mentre il @thm:inc-first sì?
:::
