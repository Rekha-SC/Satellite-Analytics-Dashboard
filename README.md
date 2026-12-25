# Satellite Analytics Dashboard | Power BI

A 3-page interactive Power BI report on who operates satellites, what they are used for, which orbits they use and how launches have changed over time.

**Tools:** Power BI Desktop, Power Query, DAX

## Key findings

- **Operators:** The USA operates more satellites than the next four countries combined.
- **Users:** Commercial satellites outnumber government, military and civil satellites combined.
- **Purpose:** Communications is the largest category.
- **Launches:** Numbers rose sharply from 2020. Falcon 9 launched the most satellites.

## Dashboard pages

### 1. Global fleet overview
![Overview page](screenshots/overview.png)

### 2. Orbital classifications and mission profiles
Shown here with the Orbit Class slicer set to Elliptical.

![Orbits page](screenshots/orbits.png)

### 3. Launch timeline and payload mass
![Launches page](screenshots/launches.png)

## How it was built

1. **Power Query:** removed empty columns, renamed fields, set data types, corrected orbit labels and split combined values such as "Government/Commercial" into separate rows.
2. **DAX:** created KPI measures, including:

```dax
Total Unique Satellites = DISTINCTCOUNT(Sheet1[Satellite])

Most Congested Orbit =
TOPN(1, VALUES(Sheet1[Orbit Class]), [Total Unique Satellites], DESC)
```

3. **Visuals:** KPI cards, treemap, bar, line and area charts, slicers and a decomposition tree.

## Notes

- This is a practice project. The source file has 7,560 satellites, but a Power Query step keeps only part of the rows, so the dashboard totals (5,016) describe a sample.
- Splitting combined values repeats some satellites, so the average mass and lifetime are approximate.
- The data ends in early 2023, so 2023 is a partial year.

## Data

[UCS Satellite Database](https://www.ucs.org/resources/satellite-database), Union of Concerned Scientists, May 1, 2023 release. A copy is in the `data` folder.

## Author

Rekha S C | [LinkedIn](https://www.linkedin.com/in/rekha-s-c-406084388/) | [GitHub](https://github.com/Rekha-SC) | [Medium](https://medium.com/@rekharaju1016)
