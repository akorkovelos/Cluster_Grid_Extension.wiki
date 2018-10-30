# Step 1. Collecting necessary GIS input data

The first step of the analysis requires the collection of a few settlements’ characteristics. In this study, each settlement is represented by a vector polygon. Each polygon has unique size and geometry. The center of mass is identified for each polygon and is given 8 attributes using common GIS routines. The attributes include the following:

1. Coordinates (X,Y) of the settlement in degrees and EPSG XXXX
1. Size of the settlement (in km2)
1. Distance from the national grid network (in km)
1. Number of people living in the settlement 
1. Targeted electricity level in 2030 (in kWh/person/year)
1. Number of people per household (in ppl/household)
1. Productive demand i(n kWh/year)
1. Number of productive nodes (schools, hospitals, commercial etc.)
