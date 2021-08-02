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
| PaperCountTotal     | Focal document count |
| RefCountTotal       | Total backward citations by focal documents |
| Patent-Patent-Backward   | backward citations by focal patents to patents |
| Journal-Journal-Backward | backward citations by focal papers to papers |
| Patent-Journal-Backward  | backward citations by focal patent to papers |
| Journal-Patent-Backward  | backward citations by focal papers to patents|
| SelfRefTotal        | Total backward self citations by focal documents (narrow definition of self-citation by select companies only) |
| Patent-Patent-Backward-self   | backward self citations by focal patents to patents |
| Journal-Journal-Backward-self | backward self citations by focal papers to papers |
| Patent-Journal-Backward-self  | backward self citations by focal patents to papers |
| Journal-Patent-Backward-self  | backward self citations by focal papers to patents |
| RefTotal2ndOrder    | Total 2nd order forward citations to self-cited focal documents (narrow definition of self-citation by select companies only) |
| Patent-Patent-Forward-2ndOrder | 2nd order forward (patent & paper) citations to self-cited patents by the focal patents|
| Journal-Journal-Forward-2ndOrder | 2nd order forward (patent & paper) citations to self-cited papers by the focal papers|
| Patent-Journal-Forward-2ndOrder | 2nd order forward (patent & paper) citations to self-cited papers by the focal patents|
| Journal-Patent-Forward-2ndOrder | 2nd order forward (patent & paper) citations to self-cited patents by the focal papers|
| RefTotal2ndOrderSelf| Total 2nd order forward self (patent & paper) citations to self-cited documents by the focal documents (narrow definition of self-citation by select companies only) |
| Patent-Patent-Forward-2ndOrder-self | 2nd order forward self (patent & paper) citations to self-cited patents by the focal patent|
| Journal-Journal-Forward-2ndOrder-self | 2nd order forward self (patent & paper) citations to self-cited papers by the focal papers|
| Patent-Journal-Forward-2ndOrder-self | 2nd order forward self (patent & paper) citations to self-cited papers by the focal patent|
| Journal-Patent-Forward-2ndOrder-self | 2nd order forward self (patent & paper) citations to self-cited Patent by the focal papers|
| Patent-Patent-Patent-Forward-2ndOrder-self | 2nd order forward self patent citations to self-cited patents by the focal patent|
| Journal-Journal-Journal-Forward-2ndOrder-self | 2nd order forward self paper citations to self-cited papers by the focal paper|
| Patent-Patent-Patent-Forward-2ndOrder | 2nd order forward self patent citations to self-cited patents by the focal patent|
| Journal-Journal-Journal-Forward-2ndOrder | 2nd order forward self paper citations to self-cited papers by the focal paper|  
|-------------------------------------------------------------------------------------------------------------------------------------------|
|----------------------	
Note: 
Please give the narrow definition of self-citation here:
