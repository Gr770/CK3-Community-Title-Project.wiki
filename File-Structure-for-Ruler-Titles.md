## This pages details the structure of the file used in the mod

Description of the structure present in <b> _00_title_holders.txt_ </b> file with examples

Variables in '[  ]' bracket are to be filled out according to particulars of the flavourisation


***
There are two types of flavourizations, one for the Title Holder and another for the Title Tier.
The localization structure is mixture of various variable listed below
* [title] = baron, count, duke, king, emperor, title_prince
* [tier] = barony, county, duchy, kingdom, empire
* [special] = holder, ruler_child 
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