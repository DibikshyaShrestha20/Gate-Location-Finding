# Gate Location Finding for House Numbering

This repository finds the gate location of each building from building footprints and a road network. It was made to support the house numbering work of Kathmandu Metropolitan City. Before a house can be given a number, we need to know which road it opens onto and where its gate is. This code places one gate point on each building using simple geometric rules.

## Input Data

| File | Type | Description |
|------|------|-------------|
| `buildings.shp` | Polygon | Building footprints |
| `road.shp` | Line | Road network with a `ROAD_CLASS` attribute (A, B, C or D) |


## Method

### Step 1: Find the building edges and their midpoints

1. The outline of each building polygon is taken.
2. The outline is split into separate edges.
3. The midpoint of each edge is calculated.

### Step 2: Choose one midpoint as the gate

For each building, one midpoint is selected using the rules below. The distance from a midpoint to a road is the shortest distance.

**Case I: Only one road near the building**

The gate is on the side facing that road. The midpoint with the shortest perpendicular distance to the road is selected.

**Case II: More than one road (building at a junction or on an L-shaped road section)**

The road class decides. The midpoint facing the higher class road is selected, using the `ROAD_CLASS` attribute:

```
A > B > C > D
```

Among the edges facing that road, the midpoint with the shortest perpendicular distance is chosen.

**Case II exception: Roads have the same class**

If the roads have the same class, direction decides, in this order of preference:

```
East > South-East > South > North > West
```

So a road on the east is preferred over one on the south-east, then south, north and west.


## Notebooks

| Notebook | Description |
|----------|-------------|
| `Gate_Location_Finding.ipynb` | Main workflow. Creates edges and midpoints, applies the road class and direction rules, and gives one gate point per building. |
| `finalpoint_roadwidth.ipynb` | Earlier version. Creates edges and midpoints and keeps the nearest midpoint to each nearby road (candidate points, before the class and direction rules are applied). |

## Requirements

- Python 3
- geopandas
- shapely
- pandas, numpy
- matplotlib

## Limitations

- Gate points are always placed at the middle of an edge, but the real gate may be at a corner or elsewhere on the wall.
- Results depend on the quality of the building and road data. The output should be checked in the field or on imagery before use.

## Author

Dibikshya Shrestha
GIS Engineer, Kathmandu Metropolitan City
