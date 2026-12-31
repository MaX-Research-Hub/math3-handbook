---
title: Note
source: content/G7-algebraic-varieties/04-dimension-of-varieties/notes.md
source_hash: "8d4b3a55"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1882 Leopold Kronecker ordinò le soluzioni di un sistema di equazioni secondo il numero dei loro parametri liberi, con il suo metodo di eliminazione [@kronecker1882]. Nella stessa opera dimostrò un teorema che, in linguaggio moderno, afferma che $n + 1$ ipersuperfici bastano per ogni insieme algebrico in $\mathbb{P}^n$ [@hartshornepolini2021]. La definizione con catene di ideali primi è dovuta a Wolfgang Krull. Dimostrò il teorema dell'ideale principale nel 1928 [@krull1928b]. In geometria è il @thm:vdim-hypersurface.

Claude Chevalley definì gli insiemi costruibili e dimostrò nel seminario di Henri Cartan nel 1955 che l'immagine di un insieme costruibile è costruibile [@chevalley1955]. Questa è la @prop:vdim-image. Serge Lang e André Weil stimarono nel 1954 il numero dei punti di una varietà su un campo finito [@langweil1954]. David Eisenbud e Graham Evans dimostrarono nel 1973 che $n$ ipersuperfici bastano per ogni insieme algebrico nello spazio a $n$ dimensioni [@eisenbudevans1973]. L'@exr:vdim-n-hypersurfaces dà la dimostrazione per $\mathbb{P}^n$.

## Dove porta

Il Capitolo 5 confronta la dimensione di una varietà con la dimensione dei suoi spazi tangenti, e usa il @thm:vdim-hypersurface-model. Il Capitolo 7 definisce il grado di una varietà proiettiva e calcola i gradi delle componenti di un taglio per un'ipersuperficie. Il Capitolo 10 usa il @thm:vdim-fibres e il @thm:vdim-irreducible per i sottospazi lineari, e dimostra che ogni superficie cubica contiene una retta. Il Capitolo 11 parte da una di queste rette e trova tutte le $27$ rette di una superficie cubica liscia. A7 contiene l'algebra alla base di questo capitolo: il @thm:nlst-dimension per le catene e il @thm:kpit-height per più equazioni.

Per gli schemi la definizione di morfismo finito è la stessa, con lo spettro di un anello al posto di una varietà affine. Lì un morfismo proprio a fibre finite è finito, e la @prop:vdim-finite-fibres è un caso particolare.

In Mathlib [@mathlib2026] `topologicalKrullDim` è la dimensione di uno spazio topologico con catene di sottoinsiemi chiusi irriducibili. La dimensione di un anello di polinomi su un anello noetheriano è `MvPolynomial.ringKrullDim_of_isNoetherianRing`, e il teorema dell'ideale principale è `Ideal.height_le_one_of_isPrincipal_of_mem_minimalPrimes`.

## Altri libri

Shafarevich tratta i morfismi finiti e la dimensione nel Capitolo I, Sezioni 5 e 6 [@shafarevich2013]. Harris ha molti esempi nelle Lezioni 11 e 12, tra cui le varietà determinantali e le varietà di incidenza [@harris1992]. Mumford dimostra il teorema sulla dimensione delle fibre nel Capitolo I, Sezione 8 [@mumford1999]. Reid definisce la dimensione con gli spazi tangenti e dimostra nella Sezione 6 che è il grado di trascendenza del campo delle funzioni [@reid1988].
