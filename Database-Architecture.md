# Database Tables
The Server Database holds one table called Hausa-Table

The Client Database also holds one table. Both tables are essentially the same. The Clientside Database has one more column: Favorite[Bool]

# Hausa-Table

Hausa Table has 9 Columns. 
### ID[String]
Distinct Identifier. Cannot be chosen, but is given in incrementing order for every new entry
### WordHausa[String]
The written word in Hausa
### WordEnglish[String]
The written word in English
### ImageURL[String]
The Http path to the Image
### BookReference[String]
A refernce in which book (and page) the entry can be found
### TimestampLastUpdate[String]
An ISO 8601 Date (e.g. 20171108-184132) from the last time the entry was changed.
### Views[Int]
A statistic how often this entry is looked at by users. Cannot be modifed but is updated through apps communicating the information to the server
### Active[Bool]
A boolean Value that determines if the entry is to be used. Instead of deleting entries they only ever are deactivated. (And can be reactivated)
### Favorite[Bool]
Only exists on Clientside Database. Users can set easily accessible favorites in the app