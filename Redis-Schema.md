GCV Microservices uses [Redis](https://redis.io/) as its datastore. Though scripts are provided to load data from a [Chado](http://gmod.org/wiki/Chado_-_Getting_Started) database, here we describe the schema so that developers may wrap their own loading scripts or build services on the GCV database.

## Organisms

Each organism has a hash:

  `organism:ID` &rarr; `{commonname: String}`

where `ID` is of the form `genus:species`.

Each organism also has an ordered list of all its chromosomes:

  `organism:ID:chromosomes` &rarr; `[chromosome:ID, ...]`

## Chromosomes

Each chromosome has a hash:

  `chromosome:ID` &rarr; `{name: String, length: int, organism: organism:ID}`

Here `ID` can be any identifier so long as it's unique. When loading data from Chado, `ID` is assigned the value of the `uniquename` field from the chromosome's entry in the `Feature` table.

Each chromosome also has an ordered list of all its genes:

  `chromosome:ID:genes` &rarr; `[gene:ID, ...]`

Similarly, each chromosome has an ordered list of all its genes' families:

  `chromosome:ID:families` &rarr; `[family:ID, ...]`

And each chromosome has an ordered list of all its genes' locations:

  `chromosome:ID:locations` &rarr; `[begin:end, ...]`

Here `begin` and `end` are the gene's interbase coordinates. When loading data from Chado, `begin` and `end` correspond to the `fmin` and `fmax` fields, respectively, from the gene's entry in the `Featureloc` table.

Lastly, there is a set of all the chromosomes in the database:

  `chromosomes` &rarr; `{chromosome:ID, ...}`

## Genes

Each gene has a hash:

  `gene:ID` &rarr; `{name: String, begin: int, end: int, orientation: '+'|'-', family: family:ID, chromosome: chromosome:ID, number: int}`

Here `ID` can be any identifier so long as it's unique. When loading data from Chado, `ID` is assigned the value of the `uniquename` field from the gene's entry in the `Feature` table. `begin` and `end` are the gene's interbase coordinates and the orientation represents the directionality (strandedness) of the gene. When loading data from Chado, `begin`, `end`, and `orientation` correspond to the `fmin`, `fmax`, and `strand` fields, respectively, from the gene's entry in the `Featureloc` table. The `number` field contains the gene's index in its chromosome's ordered list of genes. For example, the first gene of a chromosome would have `number` value `0`, the second would have value `1`, and so on.

## Gene Families

Each gene family has a set of gene identifiers of its members:

  `family:ID` &rarr; `{gene:ID, ...}`

Here `ID` can be any identifier so long as it's unique.