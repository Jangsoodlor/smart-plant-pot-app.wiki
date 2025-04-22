# Schema
## Plant Sensor Table
![image](https://github.com/user-attachments/assets/fbebd31f-c156-4415-8209-4f36392fac11)

## Weather Table
![image](https://github.com/user-attachments/assets/561935b4-7a11-4bdb-b70b-51abd68bfa4f)

## Plant Water table
![image](https://github.com/user-attachments/assets/b78597a4-7703-430c-acff-b6a00e70d2f1)

# Set Up
## Plant Sensor Table
The name of the table must match PLANT_SENSOR_TABLE in `api/config.py`
```sql
CREATE TABLE `plant_sensor`(
    `id` INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `ts` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `light` FLOAT,
    `temperature` FLOAT,
    `soil_moisture` FLOAT
);
```
## Plant Water Table
```sql
CREATE TABLE `plant_water`(
    `id` INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `ts` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `watered` INT -- always = 1; collect when press S1 button.
);
```
## Weather Table
The name of the table must match WEATHER_TABLE in `api/config.py`
```sql
CREATE TABLE `open-meteo`(
    `id` INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `ts` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `humidity` FLOAT,
    `temperature` FLOAT,
    `precipitation ` FLOAT,
    `cloud_cover` FLOAT
);
```

# Data Integration
This is to prepare data for training the prediction model. You do not need to set up this in order to run the app/API.
## Schema for integrated table
![image](https://github.com/user-attachments/assets/d8fdcb85-4510-4958-94e3-961d0ec036ea)
## Query for data insertion
Change the tables' name if necessary.
```sql
INSERT INTO `sarimax` (ts, light, temperature, soil_moisture, humidity, api_temp, precipitation, cloud_cover)

WITH tempTable AS (
    SELECT
        DATE_ADD(DATE(`ts`), INTERVAL FLOOR(TIME_TO_SEC(TIME(`ts`)) / (15 * 60)) * 15 * 60 SECOND) AS `ts`,
        AVG(`light`) AS `avg_light`,
        AVG(`temperature`) AS `avg_temperature`,
        AVG(`soil_moisture`) AS `avg_soil_moisture`
    FROM `plant_sensor`
    GROUP BY DATE_ADD(DATE(`ts`), INTERVAL FLOOR(TIME_TO_SEC(TIME(`ts`)) / (15 * 60)) * 15 * 60 SECOND)
)

SELECT 
    t.ts,
    t.avg_light,
    t.avg_temperature,
    t.avg_soil_moisture,
    w.humidity,
    w.temperature AS api_temp,
    w.precipitation,
    w.cloud_cover
FROM tempTable t
INNER JOIN `open-meteo` w ON t.ts = w.ts;
```