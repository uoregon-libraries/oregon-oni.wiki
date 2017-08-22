Rebuilding map points
===

Map points are a pain because some of them overlap.  This means rebuilding the map JSON is a multi-step process and can be error-prone if you're not careful.

1: Generate map JSON file
---

On production, or a staging server which contains a mirror of *ALL* production titles, run this command:

    /opt/openoni/manage.py map_places brody76 OR | tail -n +4 > /tmp/map.json

Verify that the map.json's first line is `var cities = [`, and the last line is `];`, otherwise something went wrong.  The file should be hundreds of lines long.

The geonames username isn't necessary if all the places already have lat/lng data.  Check the `core_place` table for NULL values if you are uncertain.  Otherwise, just register a geonames user.

2: Find overlaps
---

Open up an SQL console

    SELECT name, city FROM core_place WHERE concat(latitude, longitude) IN (
        SELECT CONCAT(latitude, longitude) AS latlng FROM core_place GROUP BY latlng HAVING COUNT(latlng) > 1
    );

This shows which places have the same lat/lng locations.  The map JSON generator will work if the cities are an exact match, such as "Hood River" and "Heppner", but "St. Helens" and "Saint Helens" are a problem.

The fix requires destroying the "St. Helens" entry in the JSON, which should look like this:

    {     
      "latlong": [
        45.864,
        -122.80649
      ],    
      "name": "St. Helens",
      "papers": {
        "The Oregon mist.": "2004260421"
      }     
    },    

Copy and paste all papers (currently just The Oregon mist) into the proper "Saint Helens" entry's "papers" list.

If new places end up overlapping, this same general process still applies.

3: Put the new map into the wrapper project
---

Get `/tmp/map.json` into the theme (this project), in `static/js/cities_list.js`.