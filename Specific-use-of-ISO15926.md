# Specific use of ISO15926

The foundation of SSO is provided by the ISO-19926 series of standards:

`ISO 15926 “Industrial automation systems and integration — Integration of life-cycle data for process plants including oil and gas production facilities”`

In general, ISO 15926 provides a much deeper and clean semantic foundation compared to the ISO 10303 series of standard. Conceptual basis of SSO is the **data model **as defined in [ISO 15926-2:2003](https://www.iso.org/standard/29557.html). One part of this data model focuses on a 4D approach to describe Individuals in time and space. Another part of this data model focuses on higher level classes (2nd and 3rd degree) and relations between them. SSO is taken full advantage of the 4D approach, but decided to skip most of the higher level classes and relations between them and to use primarily individuals that are member of simple classes. As a consequence of this, SSO requires intensive use of an additional **isDefinedBy **relationship that is not needed for the original ISO 15926 approach. 

Note: Many debates on data model are about what is the correct approach and want is wrong. These question are typically not much useful as long as the alternative data models are consistent in itself. The real good question is about which data model is more appropriate for a particular use case. For SSO we decided that we want to model and implement things like parts, designs and physical individuals is a single unified way. As an example take the design of a house. It should not make any difference if the design house and building of the house is done only once, or if the house design is used for many very similar or even identical houses.
