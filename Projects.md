**Proposed projects**

* __The rOpenSci cookbook__ [[repo](https://github.com/ropensci/docs)]  
Generating documentation in book form. More on the [original issue](https://github.com/ropensci/hackathon/issues/11). Chat with [Martin Fenner](https://github.com/mfenner) or join the __docs__ room to participate.  Note: This project is closely related to the reproducibility guide (https://github.com/ropensci/reproducibility-guide) so it might be worth combining forces.

* __Native R kernel for IPython__ [[repo](https://github.com/takluyver/IR_kernel)]  
_This R package allows interaction with the R kernel without requiring R magic_. Chat with [Thomas Kluyver](https://github.com/takluyver), or join the __hackathon__ room in chat.

* __rMaps: Interactive Maps from R__ [[repo](https://github.com/ramnathv/rMaps)]
_rMaps is an R package to create, customize and publish interactive maps from R. The goal of this project (at least in my mind!) during the hackathon would be four-fold_
  1. Identify mapping requirements of `rOpenSci` packages.
  2. Consolidate map data formats that R users typically work with.
  3. Identify javascript mapping libraries that provide needed mapping functionality.
  4. Write simple functions in rMaps that allow users to create and customize interactive maps using a syntax interface that is not far from how they would do static maps.


* __Interoperabilty of data formats from rOpenSci Packages__

  See discussion in Issue [#20](https://github.com/ropensci/hackathon/issues/20)

  _Possible goals_

  - Identify standard data schema for serializing relevant data that can be interpreted between packages. (Metadata standards such as [EML], [OAI-ORE], common relevant ontologies [Dublin Core], [Darwin Core], ...)
  - Identify ropensci packages accessing related data but returning that data in different formats (literature packages, spocc-associated packages, etc) 
  - Create worked example of code to support automated data integration through serializing data sources into a common  standard and then performing the integration step based on the standard. 
  - A simple first example could be citations to data.  Almost all packages access things a researcher might want to cite, and standard, portable schema for citations are common (e.g. R's native `bibentry` class can already read and write into the decades-old standard `bibtex`; we also have support for reading this information in more modern standards such as crossref and datacite schema, and Dublin core / OAI-PMH).  



* __API Status Dashboard__

    See discussion in issue [#3](https://github.com/ropensci/hackathon/issues/3)

    We work with a lot of web APIs in ropensci. It would be great for us, and for our users, to have a one stop website to see status of all APIs we work with. There are a lot of options here in terms of frameworks (e.g., Dashing), and languages (dogfood our code in R, or use Ruby, JS, etc.). 