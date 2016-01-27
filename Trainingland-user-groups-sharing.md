The general principle is that no metadata (including data elements, data sets, favorites etc) should be public. Sharing is done in three levels:
- Data access. Relates to data elements, indicators, data element groups, indicator groups.
- Details. Relates to data element and indicator groups
- Output.

The reason for not having any public metadata is to make it possible to share background and to make it possible to use reuse as much metadata and data as possible for different purposes (training, developing standard metadata), but at the same time making it possible to have completely isolated ”views” of the metadata.

Note: how to share datasets and programs have not yet been discussed?


### Data access
Data access gives access to data, through data elements and indicators with their groups. There are currently two data access group, but more could be added as needed:
Data access – core
Data access - WHO

All users need be part of one or both of these groups to be able to see any data (data element or indicators). 

This setup makes it possible to reuse even the data element and indicator groups, and the content of the groups will depend on what data access group(s) the user is part of. We have tried to re-use rather than duplicate the common data element and indicator groups like Malaria, HIV, EPI etc.


### Details
This group pertains only to data element and indicator groups, and can be used in cases where you want certain users to see more specific data element groups for a certain area. For example, there is one main ”Immunization” data element group that any user will see (because it is shared with the ”Data access” groups. However, additional sub-groups can be added for e.g. Immunisation and shared with the ”Details – immunisation” group:

Example:
| | Shared with user groups |
| --- | --- |
|  |  |
| Immunisation – vaccines | Details - immunisation |
| Immunisation – stock | Details - immunisation |
| Immunisation – cold chain | Details - immunisation |


| Group 	| Shared with user groups 	|
|---	|---	|
| Immunisation 	| Data access – core/WHO 	|
| Immunisation – vaccines  	| Details - immunisation  	|
| Immunisation – stock  	| Details - immunisation  	|


### Output
Any output, i.e. report favorites, dashboards, standard reports, should be shared with specific groups other than the ”Data access” and ”Details” groups. Examples of the groups currently used is for example:
Trainingland dashboards
National EPI
District EPI
National Malaria Control
District Malaria Control
WHO Malaria
WHO Malaria facility dashboard
Etc


### Trainingland admins
All data elements, indicators, data sets, data element groups, indicator groups should also be shared (with read/write access) with the ”Trainingland admins” group. 
Outputs (favorites, dashboards etc) can (should?) also be shared with at least ”read” access, and write if it is not critical that it is not changed.


### Example of use
’We want to have malaria data and outputs to use for training, and at the same time to develop a ”WHO-recommended malaria dashboard” based on specific requirements. Almost all the underlying data elements are the same, but the WHO dashboard has more detailed data on types of malaria test than what is desired for training purposes. In addition, the outputs are different. 

In this case, all common data elements and indicators will have both Data access – core and Data access – WHO, whilst the ones that are different will only have one of the two. The outputs will be shared with different groups. 

Two users could then be configured like this, to use almost all the same data, but have completely customizable outputs:


User
User role
User groups
Training user
Data analysis
Data access – core; Details – malaria; District malaria control
WHO malaria demo
Data analysis
Data access – WHO; Details – malaria; WHO Malaria