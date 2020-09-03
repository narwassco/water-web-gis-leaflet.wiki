## create SQLs for `analyze` all the tables

```sql
psql -h localhost -U postgres -d narwassco
narwassco=# select 'ANALYZE ' || tablename ||';' as sql FROM pg_tables WHERE schemaname='public';
                    sql                    
-------------------------------------------
 ANALYZE spatial_ref_sys;
 ANALYZE Cattle_Trough;
 ANALYZE Kiosks;
 ANALYZE area;
 ANALYZE basemap_buildings;
 ANALYZE basemap_places;
 ANALYZE basemap_plots;
 ANALYZE basemap_rivers;
 ANALYZE basemap_roads;
 ANALYZE billing_bkup;
 ANALYZE category;
 ANALYZE contours;
 ANALYZE customer;
 ANALYZE dma;
 ANALYZE firehydrant;
 ANALYZE fittings;
 ANALYZE fittingtype;
 ANALYZE intake;
 ANALYZE kenya_protected_areas;
 ANALYZE kenya_towns;
 ANALYZE kenya_waterbodies;
 ANALYZE material;
 ANALYZE meter;
 ANALYZE meterarea;
 ANALYZE metertype;
 ANALYZE ntulele_pipe;
 ANALYZE ntulele_point;
 ANALYZE officers;
 ANALYZE sewercon;
 ANALYZE pipe_fittings;
 ANALYZE pipenet;
 ANALYZE pipetype;
 ANALYZE places;
 ANALYZE planner_bridges;
 ANALYZE planner_buildings;
 ANALYZE planner_plot;
 ANALYZE planner_river_main;
 ANALYZE planner_river_tributary;
 ANALYZE planner_roads;
 ANALYZE re_aligned_lastmile_connectivity;
 ANALYZE schemearea;
 ANALYZE tank;
 ANALYZE target_area;
 ANALYZE usedmaterials;
 ANALYZE valve;
 ANALYZE valvetype;
 ANALYZE village;
 ANALYZE washout;
 ANALYZE worksheets;
 ANALYZE worktype;
 ANALYZE wtp;
(51 rows)
```

## Execute all of above SQLs to analyze tables.
You can just execute below the SQLs by psql or pgAdmin4.
```sql
ANALYZE spatial_ref_sys;ANALYZE Cattle_Trough;ANALYZE Kiosks;ANALYZE area;ANALYZE basemap_buildings;ANALYZE basemap_places;ANALYZE basemap_plots;ANALYZE basemap_rivers;ANALYZE basemap_roads;ANALYZE billing_bkup;ANALYZE category;ANALYZE contours;ANALYZE customer;ANALYZE dma;ANALYZE firehydrant;ANALYZE fittings;ANALYZE fittingtype;ANALYZE intake;ANALYZE kenya_protected_areas;ANALYZE kenya_towns;ANALYZE kenya_waterbodies;ANALYZE material;ANALYZE meter;ANALYZE meterarea;ANALYZE metertype;ANALYZE ntulele_pipe;ANALYZE ntulele_point;ANALYZE officers;ANALYZE sewercon;ANALYZE pipe_fittings;ANALYZE pipenet;ANALYZE pipetype;ANALYZE places;ANALYZE planner_bridges;ANALYZE planner_buildings;ANALYZE planner_plot;ANALYZE planner_river_main;ANALYZE planner_river_tributary;ANALYZE planner_roads;ANALYZE re_aligned_lastmile_connectivity;ANALYZE schemearea;ANALYZE tank;ANALYZE target_area;ANALYZE usedmaterials;ANALYZE valve;ANALYZE valvetype;ANALYZE village;ANALYZE washout;ANALYZE worksheets;ANALYZE worktype;ANALYZE wtp;
```