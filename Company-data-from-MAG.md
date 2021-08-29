## Document (individual paper or patent) level metadata (first level delimiter ";", 2nd level delimiter "|")

| Column|Description|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------|
| MAGid                 | MAG document unique ID |
| CoreSet            	| Focal document authored by select companies|
| RefSet                | Documents referenced by focal documents|
| DocType               | Can only be one of the two: Journal paper or Patent |
| Year                  | Document publication year |
| Doi                   | Doi for the document |
| PaperTitle            | Title of the journal paper |
| JournalId             | MAG journal unique ID |
| Publisher             | Journal publisher |
| CitationCount       	| Citation count in all of MAG  |
| RefCount              | Reference count of the document |
| OrigVenue             | Original publishing venue |
| FoSnames              | MAG fields of study, delimited list |
| FoSlevels             | MAG fields of study levels, delimited list, ordered the same as FoSnames |
| PatentIds             | Patent ID numbers, delimited list |
| PMIDs          	| Pubmed ID numbers, delimited list |     
| AuthorIds             | MAG author unique IDs, delimited list |  
| AuthorOrders          | The order in which the author appear in document, delimited list, ordered the same as AuthorIds |  
| AuthorNames           | Author name strings, delimited list, ordered the same as AuthorIds |  
| AffiliationIds        | MAG unique IDs for affiliations/companies, 2-level delimited list, first level ordered the same as AuthorIds |  
| AffiliationNames      | MAG name strings for affiliations/companies, 2-level delimited list, first level ordered the same as AuthorIds |   
| AffiliationWikis      | Wikipedia links for affiliations/companies, 2-level delimited list, first level ordered the same as AuthorIds |  
| AffiliationCountries  | Two-letter country codes (alpha-2) for affiliations/companies, 2-level delimited list, first level ordered the same as AuthorIds |   
| CiteSet               | Documents that cite the self-citing documents referenced by focal documents (narrow definition of self-citation by select companies only) |

## Paper/patent citation data contains all references between journal papers and patents (including two columns: Citing, Cited)

## Company level index per year. pharmaIndicesCorrected.csv:

| Column|Description|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------|
| AffiliationId       | MAG affiliationID of the company, |
| Year                | Year of the focal document |
| cKey                | Mapped company id from input |
| cLegalName          | Mapped company legal name from input  |
| AffiliationName     | MAG affiliation name |  Wikipedia links for affiliations/companies
| AffiliationWiki     | Wikipedia link of MAG affiliations |
| AffiliationCountry  | Two-letter country codes (alpha-2) for affiliations/companies |
| PJTotal     | Focal document count |
| PTotal       | Focal patent count |
| JTotal       | Focal paper count |
| RefCountTotal       | Total backward citations by focal documents |
| PPBackward   | backward citations by focal patents to patents |
| JJBackward | backward citations by focal papers to papers |
| PJBackward  | backward citations by focal patent to papers |
| JPBackward  | backward citations by focal papers to patents|
| SelfRefTotal        | Total backward self citations by focal documents (narrow definition of self-citation by select companies only) |
| PPBackwardSelf   | backward self citations by focal patents to patents |
| JJBackwardSelf | backward self citations by focal papers to papers |
| PJBackwardSelf  | backward self citations by focal patents to papers |
| JPBackwardSelf  | backward self citations by focal papers to patents |
| SelfRefTotal2ndOrd    | Total 2nd order forward citations to self-cited focal documents (narrow definition of self-citation by select companies only) |
| PPForward2ndOrd | 2nd order forward (patent & paper) citations to self-cited patents by the focal patents|
| JJForward2ndOrd | 2nd order forward (patent & paper) citations to self-cited papers by the focal papers|
| PJForward2ndOrd | 2nd order forward (patent & paper) citations to self-cited papers by the focal patents|
| JPForward2ndOrd | 2nd order forward (patent & paper) citations to self-cited patents by the focal papers|
| SelfRefTotal2ndOrdSelf| Total 2nd order forward self (patent & paper) citations to self-cited documents by the focal documents (narrow definition of self-citation by select companies only) |
| PPForward2ndOrdSelf | 2nd order forward self (patent & paper) citations to self-cited patents by the focal patent|
| JJForward2ndOrdSelf | 2nd order forward self (patent & paper) citations to self-cited papers by the focal papers|
| PJForward2ndOrdSelf | 2nd order forward self (patent & paper) citations to self-cited papers by the focal patent|
| JPForward2ndOrdSelf | 2nd order forward self (patent & paper) citations to self-cited Patent by the focal papers|
| PPPForward2ndOrdSelf | 2nd order forward self patent citations to self-cited patents by the focal patent|
| JJJForward2ndOrdSelf | 2nd order forward self paper citations to self-cited papers by the focal paper|
| PPPForward2ndOrd | 2nd order forward patent citations to self-cited patents by the focal patent|
| JJJForward2ndOrd | 2nd order forward paper citations to self-cited papers by the focal paper|  

Note: 
1. P = Patent, J =  Journal paper
2. Narrow definition of self-citation: the document is considered self-cited if both the citing document and cited document contain the focal company, rather than one of the co-authoring institutions.

