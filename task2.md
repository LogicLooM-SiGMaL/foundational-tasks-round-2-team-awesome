# Please write your answers for Task 2 here ...
## Activity 1  
### The crew's ready to set sail! Get to know who’s part of this pirate team by listing all crew members. What are their names and ranks? Type the SQL query you used below.  
SELECT name, rank  
FROM crew;  

## Activity 2  
### Our fleet's assembled, but can you identify the ships and their types? Let’s get a glimpse of our pirate ships and their categories. Type the query that helped you find this out.  
SELECT ship_name, ship_type  
FROM ships;  

## Activity 3  
### The treasure hunt begins! But first, you need to find out where the treasures are hidden. List all treasure maps and their locations. Which one will lead you to the next big discovery? Type your query below.  
SELECT map_name, treasure_location  
FROM maps;  

## Activity 4  
### Every pirate's got their ship! Can you pair each crew member with the ship they belong to? Find out who’s on what ship. Type your query below.  
SELECT c.name AS crew_name, c.rank, s.ship_name  
FROM crew c  
JOIN ships s ON c.ship_id = s.ship_id;  

## Activity 5  
### Every pirate ship follows a route. Can you trace the path of our fleet? Find the start and end points of each route, and the distance they cover. What’s the longest journey? Type your query below.  
SELECT s.ship_name, r.start_location, r.end_location, r.distance_km  
FROM routes r  
JOIN ships s ON r.ship_id = s.ship_id;  

## Activity 6  
### How many pirates hold the same rank? Let’s group them by their positions in the crew and count the number of pirates at each rank. Type your query below and give us the numbers.  
SELECT rank, COUNT(*) AS number_of_pirates  
FROM crew  
GROUP BY rank;  

## Activity 7  
### Each ship has its own map. Can you figure out which treasure map is associated with "The Black Pearl"? Type the SQL query you used to find the answer.  
SELECT m.map_name, m.treasure_location  
FROM ships s  
JOIN routes r ON s.ship_id = r.ship_id  
JOIN maps m ON r.end_location = m.treasure_location  
WHERE s.ship_name = 'The Black Pearl';  

## Activity 8  
### Which ship has the most crew members? Let’s find the ship with the biggest crew. Type your query below and let us know the answer.  
SELECT s.ship_name, COUNT(c.crew_id) AS crew_count  
FROM ships s  
JOIN crew c ON s.ship_id = c.ship_id  
GROUP BY s.ship_name  
ORDER BY crew_count DESC  
LIMIT 1;  
