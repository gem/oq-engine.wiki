# Consolidation of OpenQuake Engine Documentation

## About the GEM Foundation and the OpenQuake-engine
The Global Earthquake Model Foundation (GEM) is a non-governmental organization (NGO) with the mandate to calculate and communicate earthquake hazard and risk worldwide. Through its international network of experts, regional collaborations, and global projects, GEM leads and facilitates the development of tools, models, and datasets that support the creation of risk reduction strategies. GEM is a unique organization due to its scientific credibility, global coverage, and commitment to openness and transparency.

Since its foundation in 2009, GEM has supported a number of global projects that have resulted in databases of tectonic faults, buildings and infrastructure exposed to earthquakes, seismic fragility and vulnerability models, and a classification system to categorize buildings worldwide. These efforts involved more than 200 international experts and the resulting products are currently being used extensively by the disaster risk reduction community, academic institutions, engineering companies, and the insurance sector. During these years, GEM has also developed an open-source software for the assessment of earthquake hazard and risk, named the OpenQuake-engine (https://github.com/gem/oq-engine). This tool has been used for the derivation of national hazard maps in various nations such as [Colombia](https://amenazasismica.sgc.gov.co/), [Turkey](https://en.afad.gov.tr/turkeys-new-earthquake-hazard-map-is-published), Italy, [Taiwan](https://tem.tw/TEM2020/), Armenia, [New Zealand](https://nshm.gns.cri.nz/), [Australia](https://community-safety-production.ga.gov.au/data-and-products/nsha) and [Canada](https://earthquakescanada.nrcan.gc.ca/hazard-alea/zoning-zonage/NBCC2020maps-en.php); which have been incorporated in the seismic design regulations of the respective countries. Furthermore, the OpenQuake-engine has been used to create [seismic risk profiles for most countries in the world](https://www.globalquakemodel.org/country-risk-profiles). These efforts led to the development of global earthquake [hazard](https://www.globalquakemodel.org/product/interactive-hazard) and [risk](https://www.globalquakemodel.org/product/interactive-risk) maps, which were initially released in 2018, being the first in its kind in terms of coverage and quality.

Over the years since its launch, the OpenQuake-engine has become the worldwide benchmark tool, with which earthquake scientists develop their hazard and risk models, as well as run their calculations. The outputs from these studies and models, provide valuable information to local governments and public organizations, allowing them to assess their risk to earthquakes and ultimately take actions to build resilience to these catastrophic events. 
 
_More information available online at_[ www.globalquakemodel.org](http://www.globalquakemodel.org/)

## The Problem
Even though the OpenQuake project has been widely adopted by the earthquake science and engineering community and has had significant impact already within its first decade of existence, with a staff of fewer than 30 employees, of which only a few are dedicated exclusively to the development of OpenQuake, some aspects of the software (particularly its documentation) have lagged.
Currently, the existing OpenQuake documentation is in different formats and scattered across different locations, ranging from: 
- the [project GitHub](https://github.com/gem/oq-engine) repository, which contains [installation instructions](https://github.com/gem/oq-engine/tree/master/doc/installing#installing-the-openquake-engine), [FAQ pages](https://github.com/gem/oq-engine/blob/master/doc/faq-risk.md), a few one-off [markdown doc pages](https://github.com/gem/oq-engine/blob/master/doc/implementing-new-gsim.md), documentation of the [REST API](https://github.com/gem/oq-engine/blob/master/doc/web-api.md)
- sphinx-generated HTML doc sites for its [basic user manual](https://docs.openquake.org/oq-engine/manual/latest/) and [advanced user manual](https://docs.openquake.org/oq-engine/advanced/master/), and documentation of the [codebase](https://docs.openquake.org/oq-engine/reference/master/) generated from docstrings
- a [YouTube channel](https://www.youtube.com/@gemglobalearthquakemodel3652) containing playlists of video [tutorials in English](https://www.youtube.com/playlist?list=PL08aqbvcszvQxT_HMoSk0XisLw1twc3V4) and [tutorials in Spanish](https://www.youtube.com/watch?v=2rbDm-wiwbw&list=PL08aqbvcszvT6YG353CnIyL9d7gdZblBX), and
- static PDF documents built from LaTeX source files, explaining the underlying [earthquake hazard](https://cloud-storage.globalquakemodel.org/public/wix-new-website/pdf-collections-wix/publications/OQ%20Hazard%20Science%201.0.pdf) and [earthquake risk](https://cloud-storage.globalquakemodel.org/public/wix-new-website/pdf-collections-wix/publications/OQ%20Risk%20Science%201.0.pdf) science

The OpenQuake-engine [user forum on Google Groups](https://groups.google.com/g/openquake-users) is quite active. However, a significant fraction of the questions asked on the forum are triggered by documentation that's not easy to find or that's no longer relevant for the current version of the OpenQuake-engine. 

The main outcome of the documentation project would be to restructure and consolidate all the existing information into a single location and search-friendly format, following the 4-quadrant [documentation system proposed by DIVIO](https://documentation.divio.com/), given that reference material does exist for each of the four functions – tutorials, how-to guides, technical reference and explanation – but is not often easily reachable or searchable or linked with the appropriate version number of the software.

## Project Scope
The Consolidation for OpenQuake Engine Documentation project will:
* Create a layered structure by which the existing OpenQuake documentation will be organized, following the [four quadrant documentation system](https://documentation.divio.com/).
* Create a location to serve as an online repository for all existing OpenQuake documentation.
* Migrate the content of the current HTML websites for the [basic](https://docs.openquake.org/oq-engine/manual/latest/) and [advanced](https://docs.openquake.org/oq-engine/advanced/master/) user guides, following the proposed structure.
* Transform the static PDF documents for the underlying [hazard](https://cloud-storage.globalquakemodel.org/public/wix-new-website/pdf-collections-wix/publications/OQ%20Hazard%20Science%201.0.pdf) and [risk](https://cloud-storage.globalquakemodel.org/public/wix-new-website/pdf-collections-wix/publications/OQ%20Risk%20Science%201.0.pdf) science, so that it can be uniformly accessed in the newly formed online repository.
* Host the locations for the relevant YouTube training videos, for each of the existing modules.

Work that is out-of-scope for this project:
* This project will not deal with the update of technical content or development of new documentation for currently undocumented features of the OpenQuake-engine.
* This project will not cover the documentation of other open-source software projects developed by the GEM Foundation, other than the aforementioned items relating to the OpenQuake-engine.
We estimate that this work will take four months to complete. The Secretary General, overall management and key members of the GEM Foundation staff, have committed to supporting the project.

## Tracking Project Success
The metrics that will be used to track the results of the project are related to three main components: the number of website locations that a user needs to access to review the existing OpenQuake documentation, the perceived satisfaction from OpenQuake users (measured with a survey), improvements of the SEO of the OpenQuake documentation.

Currently, users must navigate several locations with resources to learn about OpenQuake, this typically requires a member of staff or an experienced user to point them in the right direction; the most straightforward outcome of the project will be to consolidate all existing resources in a single location. In terms of perceived satisfaction, this is something difficult to quantify; however, it could be collected by applying a survey in the [OpenQuake users forum](https://groups.google.com/g/openquake-users) on Google Groups, which is an active community of over 700 users. Finally, in terms of improving SEO, it is noted that currently when a user searches for “OpenQuake documentation” on Google, the top ranked result leads to a [static PDF with the basic user manual](https://docs.openquake.org/manuals/OpenQuake%20Manual%20%28latest%29.pdf). It is expected that, three months after the consolidated website is completed, this website will become the top ranked result for the same keyword search in Google.

We would consider the project successful if, three months after publication of the new documentation:
* The totality of existing OpenQuake documentation can be accessed through a single website
* The perceived rating of the OpenQuake documentation, as evidenced by the results from the surveys to be carried out at the beginning and end of the project, increases by 30%
* The website created for the documentation comes as a top results when searching “OpenQuake documentation” on Google

## Timeline
The project itself will take four months to complete, followed by a three month passive period allowed to track the performance of its outputs. Once the tech writer is hired, we'll spend two weeks on tech writer orientation, then move onto the definition of the consolidated documentation structure including indexing and rearranging all existing material (two more weeks), the migration of existing static documentation from other formats (eg. TeX and PDF) to HTML, and finally work the last two months on populating the newly created website for documentation with all available resources.

| Dates       | Action Items                                                            |
| ----------- | ----------------------------------------------------------------------- |
| May         | ▸ Orientation                                                             |
|             | ▸ Inventory of existing documentation                                     |
|             | ▸ Definition of consolidated documentation structure                      |
|             | ▸ Definition and application of initial documentation satisfaction survey |
| June - July | ▸ Migrate static documentation to HTML                                    |
|             | ▸ Create website location for consolidated documentation                  |
|             | ▸ Populate website with all existing documentation                        |
| August      | ▸ Review and testing of consolidated documentation                        |
|             | ▸ Final changes requested by project members                              |
|             | ▸ Consolidated documentation goes live                                    |
| November    | ▸ Application of final documentation survey                               |
|             | ▸ Writing of project completion report                                    |

## Project Budget
| Budget item                                                                      |  Amount         |  Running Total | Notes/justifications                                                                                                                   |
| -------------------------------------------------------------------------------- | --------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Technical writer consolidation of existing documentation of the OpenQuake Engine |  $ 5,310  |  $ 5,310 | Equivalent amount to 5,000 €, the contract with the technical writer will be given in Euros, since the organization is located in Italy |
| Project swag (6 t-shirts, 50 stickers)                                           |  $ 150 |  $ 5,460 |                                                                                                                                        |
| **TOTAL**                                                                            |                 |  **$ 5,460** |                                                                                                                                       

## Additional Information
* **Previous experience with technical writers or documentation**: The GEM Foundation staff has experience in writing technical software documentation since the first release of the OpenQuake Engine in 2010. The team is very capable in producing technical documentation, as evidenced by the quality of the existing resources that detail the use of OpenQuake. However, as a non-profit organization, there are limited resources to invest in improving the overall structure and functionality of the existing documentation, bringing it to current best-practices and standards. Furthermore, GEM Foundation does not have experience in bringing external technical writers to support in this task, but we hope that the Google Season of Docs initiative can provide an opportunity to derive this experience, and have this exercise be a regular part of documentation maintenance.
* **Previous participation in Google Season of Docs, Google Summer of Code or others**: The GEM Foundation has never participated in the application of the aforementioned grants from Google.

## Contact us
If you are an experienced OpenQuake user, who is interested to collaborate with the GEM Foundation in the Google Season of Docs 2023 as a Technical Writer, please send a statement of interest to:  [andres.abarca@globalquakemodel.org](mailto:andres.abarca@globalquakemodel.org)