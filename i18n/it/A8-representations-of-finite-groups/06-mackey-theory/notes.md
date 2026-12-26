---
title: Note
source: content/A8-representations-of-finite-groups/06-mackey-theory/notes.md
source_hash: "2263f771"
translator: agent
reviewed_by: ""
---

## Storia

Frobenius studiò le classi laterali doppie di due sottogruppi nel 1887 [@frobenius1887]. Clifford dimostrò nel 1937 che la restrizione di una rappresentazione irriducibile a un sottogruppo normale è una somma di coniugati con un'unica molteplicità: è il @thm:mck-clifford [@clifford1937]. Mackey decompose la restrizione di una rappresentazione indotta rispetto alle classi laterali doppie nel 1951, e diede il criterio del @thm:mck-criterion [@mackey1951]. Jordan e Schur calcolarono i caratteri dei gruppi lineari di grado $2$ su campi finiti nel 1907 [@jordan1907; @schur1907]. Steinberg costruì la rappresentazione di grado $q^{n(n-1)/2}$ del gruppo lineare generale su un campo finito a partire dalla sua azione sulle bandiere di sottospazi nel 1951 [@steinberg1951]. I suoi articoli del 1956 e del 1957 estesero ciò ad altri gruppi.

## Dove porta questo capitolo

Il Capitolo 7 usa la formula di Mackey per un sottogruppo $H$ con $H \cap sHs^{-1} = 1$ per ogni $s \notin H$, e dimostra il teorema di Frobenius su questi gruppi. Il Capitolo 8 usa la formula di Mackey per i sottogruppi di Young e la teoria di Clifford per la restrizione da $S_n$ ad $A_n$. Il metodo della Sezione 6.6, con tori, sottogruppi parabolici e caratteri cuspidali, è l'inizio della teoria dei caratteri dei gruppi finiti di Lie.

In Mathlib [@mathlib2026], la classe laterale doppia $HaK$ è `DoubleCoset.doubleCoset a H K`, l'insieme $H \backslash G / K$ è `DoubleCoset.Quotient`, e `DoubleCoset.iUnion_quotToDoubleCoset` afferma che le classi laterali doppie coprono $G$. L'@exr:mck-lean-double-coset usa `DoubleCoset.mem_doubleCoset_self`. La formula di Mackey, il teorema di Clifford e i caratteri di $\mathrm{GL}_2$ su un campo finito non sono ancora in Mathlib.

## Altri libri

[@serre1977, Sezioni 7.3, 7.4, 8.1 e 8.2] dimostra la formula di Mackey, il criterio, i risultati di Clifford sui sottogruppi normali e il metodo del piccolo gruppo. [@fultonharris1991, Sezione 5.2] costruisce la tabella dei caratteri di $\mathrm{GL}_2$ su un campo finito con tutte e quattro le famiglie e i loro valori. [@isaacs1976, Capitolo 6] sviluppa ulteriormente la teoria di Clifford. [@curtisreiner1962] dimostra i teoremi di Mackey sulla restrizione e sui prodotti tensoriali per moduli su un campo qualsiasi.
