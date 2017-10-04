This page explains about twaa mtaro drainage data model


|  Field 	|  Description 	|   Type	|  Example 	|
|--------------	|---	|---	|---	|
| gid          	| Primary key  	|   Integer	|   1	|
| the_geom     	| Geometric field 	|  geom 	|   	|
| waterway     	|  Waterway type  	| String  	|  Drain, ditch, culvert 	|
| name         	|   	|   	|   	|
| address      	|  Address of the feature, currently using the closest road name	|   String	|  Kawawa road 	|
| cleared      	| Cleaness status of the drain  	| Boolean  	|   True or False	|
| need_help    	|   	|   	|   	|
| lat          	|  Center latitude value of the feature 	|  Float 	|   	|
| lng          	|  Center longitude value of the feature 	|  Float 	|   	|
| covered      	|   	|   	|   	|
| claims_count 	| Total number of people who have currently claimed the feature  	|  Integer 	|   1	|
| blockage     	|  Type of blockage on the drain	|   String	|   plastic	|