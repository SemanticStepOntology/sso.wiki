Welcome to the sso wiki!

Note: This site is currently (June 2021) under construction

# This is the Semantic STEP Ontology page 

Semantic STEP Ontology (**SSO**) is a new approach to implement the ISO 10303 (STEP) and ISO 15926 (Oil & Gas) series of standards on the basis of OWL/RDF. ISO 10303 and ISO 15926 and other series of standards are developed by [ISO/TC184/SC4](https://www.iso.org/committee/54158.html) that stands for:

`ISO Technical Committee 184: Automation Systems and Integration, Subcommittee 4: Industrial data.`

Unlike other implementations that are directly standardized under ISO 10303 and ISO 15926, SSO is developed outside of ISO/TC184/SC4 under the hood of LKSoftWare GmbH and in parallel with an optimized implementation by the Semantic STEP Technology GmbH.
****
## The Problem to solve

There are many different kinds of [Computer-aided technology (CAx)](https://en.wikipedia.org/wiki/Computer-aided_technologies) systems around. For all organizations that are involved in the design, production, maintenance and commercial use of industrial products a smooth exchange of data between these tools would be needed. Also please have in mind that for most industrial production a big supply network has to be coordinated; each with it’s own specific tools.

The reality is that data exchange between these system is often not possible and if available the interface tools are incomplete as they exchange only some, but not all needed data. The problem get even worse as often the systems have to be used in a cyclic iterative way to deal with design changes. The truth is also that for all CAx systems a big part of the of software development power (if not the biggest part) is spent on the interfaces to other system, not on the core functionality the system provide.

STEP is a big attempt to address this issue. In the introduction of [ISO 10303-1:1994 “Overview and fundamental principles”](https://www.iso.org/obp/ui/#iso:std:iso:10303:-1:ed-2:v1:en) and extended in the 2021 edition we can read:

`ISO 10303 is an International Standard for the computer-interpretable representation of product information and for the exchange of product data. The objective is to provide a neutral mechanism capable of describing products throughout their life cycle. This mechanism is suitable not only for neutral file exchange, but also as a basis for implementing and sharing product databases, and as a basis for archiving. The information generated about a product during its design, manufacture, use, maintenance, and disposal is used for many purposes. The use can involve many computer systems, including some that can be located in different organizations. In order to support such uses, organizations need to be able to represent their product information in a common computer-interpretable form that is required to remain complete and consistent when exchanged among different computer systems.`


In the introduction of [ISO 15926-1:2004 “Overview and fundamental principles”](https://www.iso.org/obp/ui/#iso:std:iso:15926:-1:ed-1:v1:en) we can see slightly different but highly overlapping goals

The goals of the ISO 10303 and ISO 15926 series of standards are only very partially achieved today in practise.
The aim of SSO is to make the main content of these standards available in a single integrated data model that is directly based on OWL and thus is able to be implemented by all available RDF tools.
