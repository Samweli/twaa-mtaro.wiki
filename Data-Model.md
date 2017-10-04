This page explains about twaa mtaro drainage data model


|  Field 	|  Description 	|   Type	|  Example 	|
|--------------	|---	|---	|---	|
| gid          	| Primary key  	|   Integer	|   1	|
| the_geom     	| Geometric field 	|  geom 	|   	|
| waterway     	|  Waterway type  	| String  	|  Drain, ditch, culvert 	|
| name         	|   	|   	|   	|
| address      	|  Address of the feature, currently using the closest road name	|   String	|  Kawawa road 	|
| zipcode      	|   	|   	|   	|
| cleared      	| Cleaness status of the drain  	|   	|   	|
| need_help    	|   	|   	|   	|
| lat          	|  Center latitude value of the feature 	|   	|   	|
| lng          	|  Center longitude value of the feature 	|   	|   	|
| covered      	|   	|   	|   	|
| claims_count 	| Total number of people who have currently claimed the feature  	|   	|   1	|
| blockage     	|  Type of blockage on the drain	|   String	|   	|