## This pages details the structure of the file used in the mod

Description of the file with example as given in the original game file as it follows the same nomenclature system

This file will also list the priorities of different tiers that is to be followed to make sure that there are no clashes

Variables in '[  ]' bracket are to be filled out according to particulars of the flavourisation

***

### Special Titles 
> priority = 300


***
### Theocracy Titles (Ruler/Holding Titles based on Religion)
## Ruler Titles
* Theocratic Ruler (baron/duke/count/king/emperor) 
<pre><code>
[tier]_theocracy_[sex]_[religion] = {
        type = character
	gender = [sex]
	special = holder
	tier = [tier]
	priority = 7 
	top_liege = no
	governments = { theocracy_government }
	religions = { [religion] }
    }
</code></pre>
* Theocratic Holding (barony/duchy/county/kingdom/empire)
<pre><code>
[tier]_theocracy_[religion] = {
        type = title
	tier = [tier]
	priority = 7 
	top_liege = no
        holding = church_holding
	governments = { theocracy_government }
	religions = { [religion] }
    }
</code></pre>