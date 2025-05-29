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

## Activity 
