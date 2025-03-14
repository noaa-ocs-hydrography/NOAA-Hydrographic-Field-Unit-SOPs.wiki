Before creating a line plan, the Project Instructions should be reviewed for any required methodology, line
spacing, or coverage requirements. Besides Project Instruction requirements, factors such as general
bathymetry, traffic patterns, shoreline features, currents, prevailing weather, and sea states, and distance from
GNSS base stations should also be considered during line plan creation. New features discovered during
operations may warrant additional adjustments to line plans as the survey progresses. It should be noted that
survey limits are subject to revision based upon command decisions and/or requirements for safe vessel
operation. Any significant survey limit adjustments should be coordinated through the project manager.
Line plans used for data acquisition can be classified into the following categories. Safety should never be
compromised for the sole purpose of following a line plan:

* Mainscheme ([MBES](https://github.com/noaa-ocs-hydrography/NOAA-Hydrographic-Field-Unit-SOPs/wiki/Line-Planning#MBES-line-planning), [SSS](https://github.com/noaa-ocs-hydrography/NOAA-Hydrographic-Field-Unit-SOPs/wiki/Line-Planning#sss-line-planning), or SBES)
* Holidays (MBES, SSS or SBES)
* Crosslines (MBES or SBES)
* Developments (MBES or SBES)
* Bathymetric Splits
* Target Files
* Special Circumstances

Acquisition requirements vary depending upon the data category and the type of equipment used. 

## Calculating Line Spacing

[Thomas Jefferson 2022 SOP on Line Spacing](https://github.com/noaa-ocs-hydrography/NOAA-Hydrographic-Field-Unit-SOPs/blob/main/NOAA_SOPs/Planning/2022%20-%20How%20to%20calculate%20LINE%20SPACING%20101.pdf)

## Mainscheme (MBES, SSS, or SBES)

### MBES Line Planning

#### Set Line Planning

### SSS Line Planning

Side scan sonar data quality will inherently degrade both at nadir and at outer ranges. Because of this
characteristic, line plans for the second 100% should be either offset or oriented differently than the first 100%.
Alternatively, offsetting 200% lines by ½ of the line spacing for the first 100% lines achieves object detection
quality.

The line spacing necessary to obtain 100% SSS coverage is dependent upon the effective range scale, achievable
positional accuracy, and any positioning errors inherent to a towed system. Range scale refers to the
athwartships distance ensonified on each side of the towfish. Thus, range scale equals one half of the total swath
ensonified. A good rule of thumb to obtain complete coverage is to plan survey line spacing at 1.6 x Range
Scale, allowing for an overlap of 40% of the range scale (20% of the total swath) between adjacent swaths.
Generally, the SSS range scale is chosen for maximum survey efficiency. The sonar should be maintained at an
altitude of 8–20% of the range scale during acquisition; thus, water depth will determine an upper range scale
limit of a particular survey area. However, the hydrographer should also consider the system configuration
(towed, hull or pole mounted) and if a minimum sonar depth will be necessary to avoid water column
disturbances such as propeller wash. Based on the chosen range scale’s corresponding ping rate, vessel speed
should be adjusted to ensure that data are sufficient to meet coverage requirements as indicated in the project
instructions.

Multibeam backscatter imagery is not considered equivalent to or a replacement for side scan sonar imagery.
Side scan sonar provides low grazing-angle imagery that enables identification of features not visible in lower
resolution, higher grazing-angle MBES backscatter imagery.


***


1. Line Spacing= 1.6 x Range Scale (RS)
2. Towfish height range = 8-20% Range Scale (RS)
 

| Range Scale (m)             | height range (m) | Line Spacing (m) |
| :---------------- | :------: | ----: |
|100       |   8-20   | 160 |
| 75           |   6-15   | 120 |
| 50  |  4-10   | 80 |
| 25 |  2-4   | 40 |

## Holiday Line Plan

Holidays are described in the HSSD and are defined as gaps in mainscheme data or areas where accuracy
requirements have not been met. Holidays may be caused by various events such as vessel maneuvering, survey
equipment problems, unexpected shoals, or rejection of poor quality data during post-processing.
Holiday line plans are typically developed to address these data gaps as mainscheme acquisition progresses
rather than at the end of mainscheme operations. This practice will minimize the transit time required to revisit
each area of the survey with a holiday and the time required to acquire, process, and manage additional sound
speed profiles. If the field unit uses a real-time coverage map during mainscheme data acquisition, most holidays
should be identified and collected before ceasing operations that day, thus increasing survey efficiency.
When estimating time to complete a survey, additional time should be allocated to ensure data coverage is
adequate for the required coverage. A general rule of thumb for survey planning is holiday collection will use
about 1% of the total time to complete the survey. 


## Crosslines (MBES or SBES)

Crossline data are used to identify any systematic data problems by comparing the crosslines to mainscheme
data (Figure 2-2). As much as possible, crosslines should be independent of the main-scheme lines of which
they check. Different systems, vessels, times, and days should be used for crossline data acquisition to help
identify any vessel-to-vessel system errors.
Crossline comparisons can call attention to a variety of vessel, tidal, and positional errors. Collecting crossline
data before mainscheme data collection allows the hydrographer to determine data issues early. It also offers a reconnaissance of the survey area at the start of acquisition. Collecting crossline data after mainscheme data
ensures that the crosslines do run perpendicular to mainscheme coverage. Regardless of when crosslines are
collected, the hydrographer should ensure that the proper amount of required crossline coverage is collected.
Crossline data may not agree well with mainscheme soundings if acquired in areas of irregular submarine relief
and/or if SBES systems are used. In rocky areas, large depth differences may occur over small horizontal
distances, making a small positioning error appear to be a large depth error. This effect is often noted when
using SBES systems due to the large beam footprint.

## Developments (MBES or SBES)

A development is performed to either obtain a least depth over a known point feature or further define an areabased feature such as a shoal. Typically, dense MBES data are acquired for developments although multiple
SBES lines can be appropriate. If an SBES system is used to determine the least depth on a point feature, several
parallel lines should be run over the feature until the hydrographer is confident that the least depth is recorded,
or it is not safe to survey further (Figure 2-3).

Conducting developments during high stages of tide will improve MBES efficiency and may also provide
increased vessel safety by maximizing under-keel clearance. If development lines are created to be run during
a specific tide range, the hydrographer must be certain to convey this information to the vessel crew that will
be acquiring the data.

When developing point features, least depths should be acquired using the center region of the MBES swath,
typically 45° or less off the nadir. This section of the MBES swath will have fewer errors because of refraction
or side lobe interference than the outer beams. It is recommended that, during development acquisition, a
confidence swath be run in an orthogonal direction to the primary development lines. A common MBES
development line plan may appear to be an assortment of “H” or “+” patterns over numerous features. 



### Hypack

Hypack is ____. Within hypack it is possible to create a line plan....

[THE SOP!!!] (https://github.com/noaa-ocs-hydrography/NOAA-Hydrographic-Field-Unit-SOPs/blob/main/NOAA_SOPs/Planning/HYPACK/2022%20-%20How%20to%20create%20a%20LINE%20PLAN%20in%20HYPACK.pdf)






***
Sources and Addtional SOP's for refrances
Line Planning SOP:
[NOAA Ship Thomas Jefferson - Hypack version 2018-2025](https://github.com/noaa-ocs-hydrography/NOAA-Hydrographic-Field-Unit-SOPs/blob/main/NOAA_SOPs/Planning/HYPACK/2022%20-%20How%20to%20create%20a%20LINE%20PLAN%20in%20HYPACK.pdf)
