## Paper/patent level metadata (first level delimiter ";", 2nd level delimiter "|")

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
| AffiliationCountries  | Two-letter codes (alpha-2) for affiliations/companies, 2-level delimited list, first level ordered the same as AuthorIds |      
## MAG affiliation table
- /N/project/rcsc/raw_data/2020_02_03/MAGInstTable.csv

affiliationID	displayName	normalizedName	wiki	paperTotal	citationTotal	Latitude	Longitude	GRIDid

It contains additioanl information for MAG insititutions, with the following columns:

| Column|Description|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------|
| affiliationID         | MAG affiliationIDs, mapped to affiliationids of the CORD-MAG mapping table |
| displayName 	        | MAG affiliation displayName |
| normalizedName        | MAG affiliation normalizedName |
| wiki                  | MAG affiliation wikipedia link |
| paperTotal            | MAG affiliation paper count in all of MAG |
| paperFamilyTotal      | MAG affiliation paperFamily count in all of MAG |
| Iso3166Code           | MAG affiliation Iso3166Code |
| citationTotal         | MAG affiliation citation count in all of MAG |
| Latitude       	| MAG Latitude for recorresponding MAG affiliation |
| Longitude       	| MAG Longitude for recorresponding MAG affiliation |
| GRIDid         	| GRIDids for recorresponding MAG affiliation |