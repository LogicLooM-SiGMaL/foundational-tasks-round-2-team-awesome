# Please write your answers for Task 2 here ...
## Activity 1  
SELECT name, rank  
FROM crew;  

## Activity 2  
SELECT ship_name, ship_type  
FROM ships;  

## Activity 3  
SELECT map_name, treasure_location  
FROM maps;  

## Activity 4  
SELECT c.name AS crew_name, c.rank, s.ship_name  
FROM crew c  
JOIN ships s ON c.ship_id = s.ship_id;  

## Activity 5  
SELECT s.ship_name, r.start_location, r.end_location, r.distance_km  
FROM routes r  
JOIN ships s ON r.ship_id = s.ship_id;  

## Activity 6  
SELECT rank, COUNT(*) AS number_of_pirates  
FROM crew  
GROUP BY rank;  

## Activity 7  
SELECT m.map_name, m.treasure_location  
FROM ships s  
JOIN routes r ON s.ship_id = r.ship_id  
JOIN maps m ON r.end_location = m.treasure_location  
WHERE s.ship_name = 'The Black Pearl';  

## Activity 8  
SELECT s.ship_name, COUNT(c.crew_id) AS crew_count  
FROM ships s  
JOIN crew c ON s.ship_id = c.ship_id  
GROUP BY s.ship_name  
ORDER BY crew_count DESC  
LIMIT 1;  
