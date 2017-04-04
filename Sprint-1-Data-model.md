### Driver public attributes (available to ML)  
Age - randomized attribute (18-75)  
Work start - randomized attribute (7-12)  
Work duration - randomized attribute (4-12)  
Experience - randomized attribute, depends on Age (less then `Age - 18`)  
Work end = Work start + Work duration  
Home - randomized location (civil POIs - schools, etc)  
Work - randomized location (business POIs), depends on Home  
Route distance - per day, depends on Home & Work


### Driver private attributes (not available to ML)  
Skill factor - randomized attribute, depends on Experience  
Rush factor (tendency to drive by higher speed) - randomized attribute, depends on Age  

### Accident probability depends on (positive if larger value leads to higher accident rate)
Rush factor (positive)  
Skill factor (negative)  
Route length (positive, approx. linear)  
Road load factor (positive)  

To make prediction better we'll simulate several periods (years) before current one and calculate additional input parameter for the ML model:  
Previous accidents (number)  

Target to predict:  
Accidents (number)  