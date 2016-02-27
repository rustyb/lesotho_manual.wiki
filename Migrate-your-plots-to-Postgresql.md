
Triggers for auto updating your area and perimeter fields
```
CREATE OR REPLACE FUNCTION "calc_area"()
	$BODY$BEGIN
	UPDATE nutzungen SET shape_area=ST_AREA(NEW.the_geom);
	END;$BODY$
	LANGUAGE plpgsql VOLATILE

	ALTER FUNCTION "calc_area"()
	OWNER TO postgres;


CREATE TRIGGER area_calculate AFTER INSERT OR UPDATE ON plots
    FOR EACH ROW EXECUTE PROCEDURE calc_area();



CREATE OR REPLACE FUNCTION calc_area(text)
  $BODY$BEGIN
' UPDATE plots SET shape_area=ST_AREA(NEW.the_geom);  '
  LANGUAGE sql IMMUTABLE STRICT
  END;$BODY$;

ALTER FUNCTION calc_area(text)
  OWNER TO colinbroderick;

 create or replace function update_area() returns trigger as
$$
 begin
 -- delete
UPDATE plots
    SET shape_area = (ST_Area(the_geom));
   return NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_areas AFTER INSERT OR UPDATE ON plots
    FOR EACH ROW EXECUTE PROCEDURE update_area();
``