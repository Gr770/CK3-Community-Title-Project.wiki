# Welcome to the CK3-Community-Title-Project wiki!


## Adding/Changing Ruler and Landed Titles Prefixes

### In 00_title_holders.txt

 rulertype_culture = {

    type = character      (applied to "character" or landed title "title"       
     
 	tier = kingdom        (Which tier would this apply to. barony, county, duchy, kingdom, or empire

    gender = male         (gender = male or female.    **Not used for landed titles**)

    special = holder      (relationship to holder. holder, queen_mother, and ruler_child   **Not used for landed titles**)

 	priority = 48         (priority = dignity of ck2.   barony = 7, county = 18, duchy = 28, kingdom = 48, empire = 102. Add +1 for independent)

 	cultures = { french } (Which culture(s) to apply this to)
  
    culture_groups = { frankish } (which culture group(s) to apply this too

 	governments = { feudal_government tribal_government }  (government types to apply this to) 
         (#Note: City holdings takes republic_government type and Church holdings take theocratic_government type)

	top_liege = no    (Checks if conditions should be based on top holder or not. Always add top_liege = no for this project.)

    only_independent = yes   (Should only apply to independent counties/duchies)

    only_holder = yes  (Will not use opposite gender for spouse. EXAMPLE: Mayor's wife won't have a title.)

 }


### Under culture_title_names.yml

rulertype_culture:0 "Cool Guy"


