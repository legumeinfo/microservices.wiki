This version of the services API is still under active development and is subject to change.

## Micro-Synteny

### Genes to Tracks
Takes a set of focus gene identifiers and the number of neighbors to display on either side of each gene.
Returns the set of tracks (genomic contexts) centered about the given focus genes.

* **URL**

  /v2/micro/genes-to-tracks

* **Method:**

  GET
  
*  **URL Params**
  
   **Required:** <br />
   `genes=[gene_id, ...]` <br />
   `neighbors=Number`

   **Optional:** <br />
   None
  

* **Success Response:**

  **Code:** 200 <br />
  **Content:**
  ```javascript
  {
    "families": [{
      "id": String,
      "name": String
    }, ...],
    "groups": [{
      "chromosome_name": String,
      "chromosome_id": String,
      "genus": String,
      "species": String,
      "species_id": String,
      "genes": [{
        "id": String,
        "name": String,
        "fmin": Integer,
        "fmax": Integer,
        "strand": 0 | -1 | 1,
        "family": String
      }]
    }, ...]
  }
  ```
 
* **Error Response:**

  **Code:** 400 BAD REQUEST

  Note: In some cases, a genomic context may not be returned for some but not all of the given gene identifiers. For this reason, if no genomic contexts were constructed, a response containing an empty `families` list and an empty `groups` list is returned, rather than a 404.

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v2/micro/genes-to-tracks",
      dataType: "json",
      data: {
        genes: ["lotja.Lj0g3v0166889", "Ccicar.Ca_05015_gene"],
        neighbors: 10
      },
      type: "GET",
      success: function (r) {
        console.log(r);
      }
    });
  ```


### Find Similar Tracks
Takes a query track, that is, an list of gene family identifiers and search parameters: minimum number of matched families and maximum number of non-matching families between any two matched families.
Returns all tracks (genomic contexts) in the database that meet the given parameter constraints.

* **URL**

  /v2/micro/find-similar-tracks

* **Method:**

  GET
  
*  **URL Params**

   **Required:** <br />
   `families=[family_id, ...]` <br />
   `minmatched=Integer` <br />
   `maxinsert=Integer`
   
   **Optional:** <br />
   None

* **Success Response:**

  **Code:** 200 <br />
  **Content:**
  ```javascript
  {
    "families": [{
      "id": String,
      "name": String
    }, ...],
    "groups": [{
      "chromosome_name": String,
      "chromosome_id": String,
      "genus": String,
      "species": String,
      "species_id": String,
      "genes": [{
        "id": String,
        "name": String,
        "fmin": Integer,
        "fmax": Integer,
        "strand": 0 | -1 | 1,
        "family": String
      }]
    }, ...]
  }
  ```
 
* **Error Response:**

  **Code:** 400 BAD REQUEST
  
  Note: This service performs a search, meaning it is possible that it will not find any tracks that meet the search parameters. For this reason, if no result tracks are found, a response containing an empty `families` list and an empty `groups` list is returned, rather than a 404.

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v2/micro/find-similar-tracks",
      dataType: "json",
      data: {
        families: ["phytozome_10_2.59177331", "phytozome_10_2.59249630", "phytozome_10_2.59166071"],
        minmatched: 6,
        maxintermediate: 3
      },
      type: "GET",
      success: function (r) {
        console.log(r);
      }
    });
  ```


## Macro-Synteny

### Compute Syntenic Blocks
Takes a reference chromosome as an ordered list of gene families, and optionally a set of target chromosomes, and returns synteny blocks computed between the provided chromosome and each of the target chromosomes. If no target chromosomes were specified, then synteny blocks are computed for all chromosomes in the database.

* **URL**

  /v2/macro/compute-syntenic-blocks

* **Method:**

  GET
  
*  **URL Params**

   **Required:** <br />
   `chromosome=[family_id, ...]` <br />
   `minmatched=Number` <br />
   `maxinsert=Number` <br />

   **Optional:** <br />
   `familymask?=Number` <br />
   `targets?=[chromosome_id, ...]`

* **Success Response:**

  **Code:** 200 <br />
  **Content:**
  ```javascript
  {
    "chromosome": String,
    "length": Integer,
    "tracks": [{
      "genus": String,
      "species": String,
      "chromosome": String,
      "blocks": [{
        "start": Integer,
        "stop": Integer,
        "orientation": "-" | "+"
      }, ...]
    }, ...]
  }
  ```
 
* **Error Response:**

  **Code:** 400 BAD REQUEST

  Note: In some cases, syntenic blocks may not be returned for some but not all of the target chromosomes. For this reason, if no synteny blocks were computed, a response containing an empty `tracks` list is returned, rather than a 404.

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v2/macro/compute-syntenic-blocks",
      dataType: "json",
      data: {
        // there should be as many families in the list as there are genes on the chromosome
        chromosome: [
          "legfed_v1_0.L_PLNLH7",                                                      
          "legfed_v1_0.L_KF0HCQ",                                                      
          "legfed_v1_0.L_C5RRH2",                                                      
          "legfed_v1_0.L_11ST28",                                                      
          "legfed_v1_0.L_11ST28",                                                      
          "legfed_v1_0.L_Q99YLX",                                                      
          "legfed_v1_0.L_Y9G2MW",                                                      
          "legfed_v1_0.L_KM3B7J",                                                      
          "legfed_v1_0.L_L4DQCN",                                                      
          "legfed_v1_0.L_CFK93R"
        ],
        targets: ["aradu.Aradu.A08", "cicar.Ca4"]
        minmatched: 20,
        maxinsert: 15,
        familymask: 20
      },
      type: "GET",
      success: function (r) {
        console.log(r);
      }
    });
  ```


### Get Homologous Genes
Takes a set of gene families and a chromosome as input and returns all the genes on the given chromosome that are members of the given gene families.

* **URL**

  /v2/macro/get-homologous-genes

* **Method:**

  GET
  
*  **URL Params**

   **Required:** <br />
  `chromosome=chromosome_id` <br />
  `families=[family_id, ...]`

   **Optional:** <br />
   None

* **Success Response:**

  **Code:** 200 <br />
  **Content:**
  ```javascript
  [{
    "id": String,
    "name": String,
    "fmin": Integer,
    "fmax": Integer,
    "strand": 0 | -1 | 1,
    "family": String
  }, ...]
  ```
 
* **Error Response:**

  **Code:** 404 NOT FOUND

  OR

  **Code:** 400 BAD REQUEST

  Note: A 404 will be returned if the chromosome does not exist in the database, but if the chromosome does exist but no homologous genes were found, then an empty list will be returned.

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v2/macro/get-homologous-genes",
      dataType: "json",
      data: {
        chromosome: "glyma.Chr06",
        families: ["phytozome_10_2.59311269", "phytozome_10_2.59048794", "phytozome_10_2.59311269"]
      },
      type: "GET",
      success: function (r) {
        console.log(r);
      }
    });
  ```


### Get Chromosome
Takes a chromosome identifier as input and returns an object representing the chromosome, including the chromosome's length (in base-pairs), the chromosome's ordered list of gene identifiers, and the chromosome's ordered list of gene families.

* **URL**

  /v2/macro/get-chromosome

* **Method:**

  GET
  
*  **URL Params**

   **Required:** <br />
  `chromosome=chromosome_id` <br />

   **Optional:** <br />
   None

* **Success Response:**

  **Code:** 200 <br />
  **Content:**
  ```javascript
  [{
    "length": Integer,
    "genes": String[],
    "families": String[],
  }, ...]
  ```
 
* **Error Response:**

  **Code:** 404 NOT FOUND

  OR

  **Code:** 400 BAD REQUEST

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/v2/macro/get-chromosome",
      dataType: "json",
      data: {
        chromosome: "glyma.Chr06",
      },
      type: "GET",
      success: function (r) {
        console.log(r);
      }
    });
  ```
