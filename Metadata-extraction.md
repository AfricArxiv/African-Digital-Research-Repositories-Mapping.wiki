

The African Digital Research Repositories Mapping resource interactive map extends the work of the IAI to include organizational, governmental, and international repositories. It also maps the interactions between research repositories. This repository hosts the dataset with listings, as currently defined by Wikipedia, Research Organization Registry (ROR), ROARMAP, Scholia, LIBSENSE, Google Scholar, Zenodo, Figshare, Dimensions, Open Science Framework (OSF), Academia.edu, The Lens, and OK-MAPS.

## Spreadsheet Description and Metadata
The African Digital Research Repositories Mapping spreadsheet is housed in the AfricArXiv google drive, from which it is linked to KUMU Maps for visualization. 
The spreadsheet currently lists the Research Institution repositories, ROR institutions, Research Institution libraries, Search by Country and Countries.

### Research Institution Repositories
This contains data on organizational, governmental and international repositories including the accepted file formats, URL, City , Country, the host institution and the Open Science Policy document where applicable.

### ROR Institutions
ROR [(Research Organization Registry)](https://ror.org/about/) is a community-led registry of open, sustainable, usable, and unique identifiers for every research organization in the world.
The sheet contains data on the name of organization, URL, ROR ID, WikiData ID, Country, City.

### Journal and Publishers
This section contains data on various African journals and publishers including their Institution Name/ Label, Type, URL, Description, Country, City, Host Institution, Languages, Software, Open Sciene Policy, ROR ID and Image

### Institution Libraries
Lists down the various institution libraries, URL, Country, City and Open Science Policy

### Search by Country
The Search by Country sheet, consists of links leading up to research and research institutions listed by the named registries. These include: [Google Scholar](https://scholar.google.com/scholar?hl=en&as_sdt=0%2C5&q=Africa&btnG=), [ROR](https://ror.org/search?query=Africa), [Figshare](https://southafrica.figshare.com/search?q=Africa), [Dimensions](https://app.dimensions.ai/discover/publication?search_mode=content&search_text=Africa&search_type=kws&search_field=full_search), [Scholia](https://scholia.toolforge.org/search?q=Africa), [The Lens](https://www.lens.org/lens/search/scholar/list?q=Africa&p=0&n=10&s=_score&d=%2B&f=false&e=false&l=en&authorField=author&dateFilterField=publishedYear&orderBy=%2B_score&presentation=false&preview=true&stemmed=true&useAuthorId=false), [OSF](https://osf.io/search/?q=Africa&page=1), [OK MAPS](https://openknowledgemaps.org/map/5c41752f98ad9b98c8ab978652e38469).

### Country
This sheet contains the 54 independent countries, 3 dependencies, and one disputed territory, their wikipedia entry URL and their flags in svg format.
The flags can be extracted from [Wikimedia Commons](https://commons.wikimedia.org/wiki/Main_Page)

### Figures
This sheet contains tabulated entries of various metrics such as cumulative sums for the software column, Repositories per countries and their graphical representations


Here is how we extract the data:

## Extract from Research Organization Registry (ROR) data dump on Zenodo

Files for new and updated ROR records are created by the ROR metadata curation lead and curation advisory board as part of the process managed in [ror-updates](https://github.com/ror-community/ror-updates). These can be accessed via [Zenodo](https://zenodo.org/record/6347575) and are in JSON format.

…
…
### Workflow
Navigate to the ROR Data submission on Zenodo and download the Json file.
Parse the file with your preferred software. See a sample using R [here](https://github.com/AfricArxiv/African-Digital-Research-Repositories-Mapping/blob/main/ROR_Data_R.Rmd)
Upload the generated .csv file to github

### Previous workflows that you could reference:
[The decolonise science Zenodo extraction](https://github.com/AfricArxiv/decolonise-science/wiki/Metadata-extraction)

## Extraction from ROARMAP
Navigate to the [ROARMAP](https://roarmap.eprints.org/view/country/002.html)search by country page. Since we are mapping African institutions, filter the search by Africa and subsequently by the African Region or country that you would like to access.
From the research institution Landing page, grab the relevant links in which in this case are the Policymaker name, Policymaker URL, Policy URL, Repository URL and the Content types specified under the mandate.

## Extraction from LIBSENSE Regional Open Science Policy Development Workshop document
This is a compendium with case studies that have been solicited with the help of the LIBSENSE policy working group. They represent a broad range of open access/open science policy development initiatives from the perspectives of those involved in developing and implementing them. The representative universities cover a range of public and private institutions where research activity is taking place.

### Workflow
Navigate to the [LIBSENSE Regional Open Science Policy Development Workshop document](https://zenodo.org/record/5637962#.Yiomk98o8wt) on Zenodo.
Extract the links as per the requirement i.e the policy description lists whether the institution has a working policy document with links attached. Copy this links address and add to the Repositores spreadsheet, Open Science Policy Column.




