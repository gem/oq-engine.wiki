#OpenQuake Community Plan

##Intention
The purpose of this document is to provide an outline of the OpenQuake community, specifically to identify partnerships, collaborations and other types of community relationships within the open source community as they relate to OpenQuake activities. OpenQuake intends to foster this kind of community to provide an ecosystem with like-minded organizations.

OpenQuake software provides calculation and assessment of seismic hazard, risk and socio-economic impact of earthquakes via the data, methods and standards that are being developed by GEM and its collaborators on global and regional scale. OpenQuake was designed on FOSS to enable the participation of the Open Source community to further the development and feature sets of Open Quake. For more information please see http://www.globalquakemodel.org/model-facility
 
Document Audience:
The audience for this document will be anyone from the Understanding Risk Community and/or the greater hazard and risk mitigation community. These include students, researchers, educators, developers, policy makers, and key funders. Members of the Open Source Community will also have interests due to the FOSS platform. If you feel that you or your organization could benefit form a collaboration or partnership with this project please contact us at info@openquake.org.

##How we engage with our community:

Policy:
 - Data policy
 - Source code licenses and contributor agreements
 - Support, etc.
 - Code of conduct: [[http://freenode.net/channel_guidelines.shtml]]

- The document audience should be able to:
   - Decide to engage with GEM
   - Select a level and direction of engagement
   - Find and start using the right tools to do so

- Communication Systems:
   - Wiki: [[https://github.com/gem/openquake/wiki]]
   - Mailing lists: development@openquake.org - automated access?
   - Internet Relay Chat (IRC): freenode #openquake
   - Github source code repository: [[https://github.com/gem/openquake]] To gain access to the project, create a Github account and connect to the openquake project.

##Events:
OpenQuake facilitates a number of events annually to work with our partners to build relations, promote Open Source Community and the directions of OpenQuake.These functions are a great opportunity to meet our partners.
    * Design summits: TBA
    * Periodic hackathons (OpenQuake)
    * Participation in RHoK events: TBA
    * IT Reviews (6 months) as required

##Specific Partnerships (see appendix A):
(See the Jakarta Accords [[http://drrlabs.org/Jakarta-20Workshop]] )

- TWB
- AIFDR

##Collaborators (see appendix B):
(See the  Jakarta Accords [[http://drrlabs.org/Jakarta-20Workshop]] )
 - GeoNode 

##Several open source projects:

 - OpenQuake. OpenQuake is used to make assessment of seismic hazard, seismic risk and socio-economic impact of earthquakes. Please refer to Appendix C for a high level architecture diagram.
 - RiskLib. RiskLib consists of the eventual refactoring of risk-generic libraries from the openquake project, see Appendix C.
 - Risk data services:
   - GED
   - Vulnerability Function Data Service
   - Consequences Data Service
- NRML Format. A key goal of GEM is to implement a standard format for data exchange for Risk and Hazard. In order to meet the objective it has been determined that a NRML schema be developed in order to encompass a wide variety of risk and hazard data formats (see http://opengem.globalquakemodel.org/docs/schema.html )

**Appendix A** - Specific Partnerships

The World Bank
         Relationship: IT development
        Interval of communication: not sure
        We can  offer: development/customization of GeoNode/OpenGeo
        They can  offer us: insight & compatibility to joining the global risk/hazard  community
                lessons learned & experiences  with SDI/GeoNode pilot project CAPRA
        Developers:          Ariel Nunez, Colombia, ingenieroariel@gmail.com
        Methods of  communication:
                Email:         eanderson1@woldbank.org
                Website: http://www.worldbank.org
                Twitter: http://twitter.com/WorldBank

Geoscience Australia/Australia-Indonesia Facility  for Disaster Reduction (AIFDR)
        Relationship:  IT/science development
        Interval of communication: not sure
        We can  offer: Global risk/hazard modeling standards, additional modeling  tools  
        They can offer us: insight & lessons  learned with risk/hazard software development  
         Developers:           Ole Neilson(sp?)
                                       Duncan Parks

**Appendix B**  - Collaborators:

GeoNode:
        Relationship: IT development  
        Interval of  communication: weekly (or as the development needs)
        We  can offer:         development/customization of GeoNode
        They can  offer us: product support
        Developers:         Andreas Hocevar,  Austria, Geospatial Solutions Engineer,  
                                     David Winslow, USA, Technical Lead, dwinslow@opengeo.org
                                     Sebastian Benthall
        Methods of communication:  
                 IRC (on freenode.net,): #geonode, #opengeo, #geoserver, #geoext,  #openlayers
                mailing lists: geonode@librelist.com
                                     geoserver-users@lists.sourceforge.net
                                     geoserver-devel@lists.sourceforge.net
                 Skype: Sebastian.Benthall
                Github: [[http://github.com/GeoNode/geonode]]
                 Website: http://geonode.org/
                 Twitter: http://twitter.com/OpenGeo

**Appendix C** - OpenQuake Architecture diagram
[[http://www.globalquakemodel.org/system/files/images/GEM-IT_architecture.png]]