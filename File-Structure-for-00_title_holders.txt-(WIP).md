## This pages details the structure of the file used in the mod

Description of the structure present in <b> _00_title_holders.txt_ </b> file with examples

Variables in '[  ]' bracket are to be filled out according to particulars of the flavourisation


***
There are two types of flavourizations, one for the Title Holder and another for the Title Tier.
The localization structure is mixture of various variable listed below
* [title] = baron, count, duke, king, emperor, title_prince
* [tier] = barony, county, duchy, kingdom, empire
* [special] = holder, ruler_child,queen_mother,councillor
* [government] = feudal, republic, clan, tribal, theocratic, holy_order, mercenary
* [sex] = male, female
* [culture] = name of culture or culture group
* [religion] = name of the religion

#### Note: ruler_child flavourizations is only for landed princes, unlanded princes flavourizations are present in a different file
***

## Title Holder
<pre><code>
[title]_[government]_[sex]_[culture]_[religion] = {
        type = character
	gender = [sex]
	special = [special]
	tier = [tier] (specific to title)
	priority = based on various factors (yet to be finalized)
	top_liege = no
	governments = { [government]_government }
	culture_groups (or) cultures = { [culture] }
    }
</code></pre>


#### Note : variables can be skipped over if no conditions apply i.e, is generic type
For example, 
<pre><code>
king_tribal_male = {
	type = character
	gender = male
	special = holder
	tier = kingdom
	priority = 46
	top_liege = no
	governments = { tribal_government }
}
</code></pre> 
This code block is valid even though skips over the culture and religion variables


***
## Title Tier
<pre><code>
[tier]_[government]_[sex]_[culture]_[religion] = {
        type = title
	tier = [tier] 
	priority = based on various factors (yet to be finalized)
	top_liege = no
	governments = { [government]_government }
	culture_groups (or) cultures = { [culture] }
    }
</code></pre>


#### Note : variables can be skipped over if no conditions apply i.e, is generic type
For example, 
<pre><code>
duchy_tribal = {
	type = title
	tier = duchy
	top_liege = no
	priority = 26
	governments = { tribal_government }
}
</code></pre> 
This code block is valid even though skips over the culture and religion variables

***
###Priority Allocation
This system suggested here is a general guideline on how to give priority numbers to titles so that they don't clash with pre-existing paradox titles. They are a few outliers within the original game folder which can potentially upset this system. These are listed out at the end of this section.  

The system follows a method of increasing the priority value based on the additional conditions assigned to it.  

Base priority values based on tier of title/holding  

* barony  : 5 
* county  : 16  
* duchy   : 25  
* kingdom : 45  
* empire  : 100  

Additions based on condition
<pre><code>
[government]    : priority + 1  
[culture_group] : priority + 1  
[culture]       : priority + 2   
                     (or)    
                  priority + 1 if <culture_group> is already specified    
[religion]      : priority + 1   
[faith]         : priority + 2    
                     (or)   
                  priority + 1 if <religion> is already specified   
[independent]   : priority + 1   
</code></pre> 
For other conditions, like [only_holder],[special],[sex] etc. there are no changes to priority   

#### Examples 
<pre><code>
baron_[government_type] : 6  
baron_[government_type]_[culture_group] : 7  
baron_[government_type]_[culture_group]_[culture] : 8   
baron_[government_type]_[culture] : 8    
baron_[government_type]_[religions] : 7       
baron_[government_type]_[religions]_<faith> : 8    
baron_[government_type]_[faith] : 8
baron_[government_type]_[independent] : 7  
baron_[government_type]_[culture]_[faith]_[independent] : 12  
</code></pre> 

The priority values for special titles is usually 300, it's used very sporadic and shouldn't be a problem


***
Outliers in Paradox Game Folder 

* duke_feudal_female_hausan_independent
* count_feudal_female_hausan_independent
* count_feudal_male_norse
* count_feudal_female_norse
* county_feudal_norse