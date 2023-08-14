la base de donné est structuré de maniere standart pour un projet django 
nous ne nous arreterons pas sur les table nécesaire et generé par django qui sont similaire dans une majorite de projet qui sont l'ensemble des table dont le nom commence par auth,django et sqlite 
hormis ses table 
la DB est composé de 3 tables lettings_letting ,lettings_adress et profiles_profile

# lettings
cette parti decrit les table de l'application lettings 
## lettings_letting 
cette table est la table qui regroupe toute les instance d'objet Letting

| #        	| ID  	| title                             	| address_id 	|
|----------	|-----	|-----------------------------------	|------------	|
| type     	| int 	| varchar(256)                      	| int        	|
| exemlple 	| 1   	| Joshua Tree Green Haus /w Hot Tub 	| 1          	|

dans la table ci dessuss address_id est une clé qui pointe vers la table adress 


## lettings_address 
cette table est la table qui regroupe toute les instance d'objet Adresse

| #       	| id  	| number       	| street         	| city        	| state      	| zip_code     	| country_iso_code 	|
|---------	|-----	|--------------	|----------------	|-------------	|------------	|--------------	|------------------	|
| type    	| int 	| unsigned int 	| varchar(64)    	| varchar(64) 	| varchar(2) 	| unsigned int 	| varchar(3)       	|
| exemple 	| 1   	| 7217         	| Bedford Street 	| Brunswick   	| GA         	| 31525        	| USA              	|


## profiles_profile 
cette table regroupe toute les instance d'objet Profile 

| #       	| id  	| favorite city 	| user_id 	|
|---------	|-----	|---------------	|---------	|
| type    	| int 	| varchar(64)   	| integer 	|
| exemple 	| 1   	| Buenos Aires  	| 5       	|

dans la table ci dessus user_id est une clée qui pointe vers la table auth_user qui n'est pas partagé ici pour des raison de securité 
si vous voulez plus d'information contacter les equipe de development ou renseigné vous aupres de la documentation django 



