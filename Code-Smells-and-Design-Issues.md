Code Smells and Design Issues
03/31/2024
Team 5

Throughout our project we encountered some code smells and design issues we had to persist through. Here is a list with the refactoring that mitigated this:
Code Smells/Design Issues: 
Large classes such as PostgreSQL class which acts as connection to database had gotten too large so several of the methods were refactored into a new classes closer to their respective features
Primitive obsession such as originally using ArrayList for orders was refactored to use an Orders class which encapsulated this and improved readability
Over Reliance on local storage rather than using database such as for employees was refactored to be sent to database
Orders were being added food by food and are now dumped to database whenever order is confirmed
Kitchen side completion of an order removed it from the database which caused issues because then we weren’t able to get the running table also since there was no table number saved so table number and is completed columns were added to the Orders table
AYCE option was nonfunctional as it wouldn’t ensure everything but alcohol was free when a table chose AYCE so we added Tables table in database to check if a table was AYCE to set prices
