This guide will show you how to create a table for storing all of your plots for your district.

```sql
-- create the plots table
drop table plots;
CREATE TABLE plots 
(
  id serial primary key,
  plot_owner_name text NOT NULL,
  type_of_boundary text NOT NULL CHECK(type_of_boundary IN ('wall', 'fence', 'cornerstone', 'treeline', 'corner trees', 'corner pole', 'no visible', 'other')),
  boundary_indicated_by text NOT NULL CHECK(boundary_indicated_by IN ('owner', 'neighbour', 'relative', 'chief', 'community council', 'guessed_by_app', 'guessed_by_survey', 'other')),
  contact_details text NOT NULL,
  shape_length float,
  shape_area float,
  the_geom geometry(Geometry,22289)
);
CREATE INDEX plots_index ON plots USING GIST(the_geom);


-- create the perimeter function
CREATE OR REPLACE FUNCTION shape_perm() RETURNS trigger AS
$BODY$BEGIN
  NEW.shape_length := ST_Perimeter(NEW.the_geom);
  RETURN NEW;
END;$BODY$ LANGUAGE plpgsql;

DROP TRIGGER get_new_plot_length on plots;
CREATE TRIGGER get_new_plot_length
  BEFORE INSERT OR UPDATE ON plots
  FOR EACH ROW EXECUTE PROCEDURE shape_perm();

-- create the area function
CREATE OR REPLACE FUNCTION shape_area() RETURNS trigger AS
$BODY$BEGIN
  NEW.shape_area := ST_Area(NEW.the_geom);
  RETURN NEW;
END;$BODY$ LANGUAGE plpgsql;


CREATE TRIGGER get_new_plot_area
  BEFORE INSERT OR UPDATE ON plots
  FOR EACH ROW EXECUTE PROCEDURE shape_area();


-- add the triggers to the table

CREATE TRIGGER get_new_plot_area
  BEFORE INSERT OR UPDATE ON plots
  FOR EACH ROW EXECUTE PROCEDURE shape_area();

CREATE TRIGGER get_new_plot_length
  BEFORE INSERT OR UPDATE ON plots
  FOR EACH ROW EXECUTE PROCEDURE shape_perm();

```

Boundary Type.csv
```csv
value, description
owner, Owner
neighbour, Neighbour
relative, Relative
chief, Chief
community council, Community Council
guessed_by_app, Guessed by APP
guessed_by_survey, Guessed by Survey
other, Other
```