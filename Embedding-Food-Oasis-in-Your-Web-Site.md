If you want to embed Food Oasis in your own web site, you may do so by including the following snippet in your HTML:

```
<iframe
      src="https://la.foodoasis.net/widget"
      allow="geolocation"
      width="100%"
      height="100%"
      style="margin: 0; border: 2px solid #336699; box-sizing: border-box"
>
```


For example, the following HTML page will display a minimal page with Food Oasis embedded:

```
<html>
  <body
    style="margin: 1em; background-color: lightblue; font-family: sans-serif"
  >
    <h1>HTML Page Hosting Food Oasis</h1>
    <div style="height: 80vh">
      <iframe
        src="https://la.foodoasis.net/widget"
        allow="geolocation"
        width="100%"
        height="100%"
        style="margin: 0; border: 2px solid #336699; box-sizing: border-box"
      >
        >
      </iframe>
    </div>
  </body>
</html>
```
The resulting page should look like this:

<img width="1253" height="772" alt="image" src="https://github.com/user-attachments/assets/dd689e89-e058-40cd-96a7-35ff9d38f0c4" />

The above code is to access the Los Angeles version of Food Oasis. You may use some of the other regions by substituting the appropriate URL, as shown on this wiki's [[Home]] Page. For example, the url for the src attribute should be "https://hi.foodoasis.net/widget" for Hawaii.

As an example of a site where the Food Oasis app is embedded, see https://www.hackforla.org/projects/food-oasis

## Showing a Neighborhood Boundary on an Embedded Widget
(Only supported on the Los Angeles site at this time)

If you append a neighborhood council query string parameter to the URL, the map will show a shaded region representing the corresponding Los Angeles neighborhood council boundary, and center the map on the centroid of the neighborhood, for example, the URL
```
https://la.foodoasis.net/widget?neighborhood_id=74
```
Will outline the South Central LA neighborhood. 

For example, our test page for the widget looks like this:

<img width="1253" height="772" alt="image" src="https://github.com/user-attachments/assets/61e1a179-0b32-4b64-acac-7d5f54fe8dff" />
where the dashed region shows the South Central Neighborhood boundary.

There is a [LA City Geohub URL ](https://geohub.lacity.org/datasets/neighborhood-council-boundaries-2018/explore) that publishes the neighborhood council information.

Here is a list of the neighborhood councils with their neighborhood ids that Food Oasis uses, where the neghborhoodId in the query string matches the id value in this table:

Map id | Neighborhood Council | Neighborhood Council on Food Oasis Embedding URL
-- | -- | --
1 | Arleta | https://la.foodoasis.net/widget?neighborhood_id=1
2 | Arroyo Seco | https://la.foodoasis.net/widget?neighborhood_id=2
3 | Atwater Village | https://la.foodoasis.net/widget?neighborhood_id=3
4 | Bel Air-Beverly Crest | https://la.foodoasis.net/widget?neighborhood_id=4
5 | Boyle Heights | https://la.foodoasis.net/widget?neighborhood_id=5
6 | CANNDU | https://la.foodoasis.net/widget?neighborhood_id=6
7 | Canoga Park | https://la.foodoasis.net/widget?neighborhood_id=7
8 | Central Alameda | https://la.foodoasis.net/widget?neighborhood_id=8
9 | Central Hollywood | https://la.foodoasis.net/widget?neighborhood_id=9
10 | Central San Pedro | https://la.foodoasis.net/widget?neighborhood_id=10
11 | Chatsworth | https://la.foodoasis.net/widget?neighborhood_id=11
12 | Coastal San Pedro | https://la.foodoasis.net/widget?neighborhood_id=12
13 | Del Rey | https://la.foodoasis.net/widget?neighborhood_id=13
14 | Downtown Los Angeles | https://la.foodoasis.net/widget?neighborhood_id=14
15 | Eagle Rock | https://la.foodoasis.net/widget?neighborhood_id=15
16 | East Hollywood | https://la.foodoasis.net/widget?neighborhood_id=16
17 | Echo Park | https://la.foodoasis.net/widget?neighborhood_id=17
18 | Elysian Valley Riverside | https://la.foodoasis.net/widget?neighborhood_id=18
19 | Empowerment Congress Central | https://la.foodoasis.net/widget?neighborhood_id=19
20 | Empowerment Congress North | https://la.foodoasis.net/widget?neighborhood_id=20
21 | Empowerment Congress Southeast | https://la.foodoasis.net/widget?neighborhood_id=21
22 | Empowerment Congress Southwest | https://la.foodoasis.net/widget?neighborhood_id=22
23 | Empowerment Congress West | https://la.foodoasis.net/widget?neighborhood_id=23
24 | Encino | https://la.foodoasis.net/widget?neighborhood_id=24
25 | Foothill Trails District | https://la.foodoasis.net/widget?neighborhood_id=25
26 | Glassell Park | https://la.foodoasis.net/widget?neighborhood_id=26
27 | Granada Hills North | https://la.foodoasis.net/widget?neighborhood_id=27
28 | Granada Hills South | https://la.foodoasis.net/widget?neighborhood_id=28
29 | Greater Cypress Park | https://la.foodoasis.net/widget?neighborhood_id=29
30 | Greater Toluca Lake | https://la.foodoasis.net/widget?neighborhood_id=30
31 | Greater Valley Glen | https://la.foodoasis.net/widget?neighborhood_id=31
32 | Greater Wilshire | https://la.foodoasis.net/widget?neighborhood_id=32
33 | Harbor City | https://la.foodoasis.net/widget?neighborhood_id=33
34 | Harbor Gateway North | https://la.foodoasis.net/widget?neighborhood_id=34
35 | Harbor Gateway South | https://la.foodoasis.net/widget?neighborhood_id=35
36 | Hermon | https://la.foodoasis.net/widget?neighborhood_id=36
37 | Arts District Little Tokyo | https://la.foodoasis.net/widget?neighborhood_id=37
38 | Historic Cultural North | https://la.foodoasis.net/widget?neighborhood_id=38
39 | Historic Highland Park | https://la.foodoasis.net/widget?neighborhood_id=39
40 | Hollywood Hills West | https://la.foodoasis.net/widget?neighborhood_id=40
41 | Hollywood Studio District | https://la.foodoasis.net/widget?neighborhood_id=41
42 | Hollywood United | https://la.foodoasis.net/widget?neighborhood_id=42
43 | LA32 | https://la.foodoasis.net/widget?neighborhood_id=43
44 | Lake Balboa | https://la.foodoasis.net/widget?neighborhood_id=44
45 | Lincoln Heights | https://la.foodoasis.net/widget?neighborhood_id=45
46 | Los Feliz | https://la.foodoasis.net/widget?neighborhood_id=46
47 | MacArthur Park | https://la.foodoasis.net/widget?neighborhood_id=47
48 | Mar Vista | https://la.foodoasis.net/widget?neighborhood_id=48
49 | Mid City | https://la.foodoasis.net/widget?neighborhood_id=49
50 | Mid City West | https://la.foodoasis.net/widget?neighborhood_id=50
51 | Mission Hills | https://la.foodoasis.net/widget?neighborhood_id=51
52 | NoHo | https://la.foodoasis.net/widget?neighborhood_id=52
53 | North Hills East | https://la.foodoasis.net/widget?neighborhood_id=53
54 | North Hills West | https://la.foodoasis.net/widget?neighborhood_id=54
55 | North Hollywood Northeast | https://la.foodoasis.net/widget?neighborhood_id=55
56 | North Hollywood West | https://la.foodoasis.net/widget?neighborhood_id=56
57 | North Westwood | https://la.foodoasis.net/widget?neighborhood_id=57
58 | Northridge East | https://la.foodoasis.net/widget?neighborhood_id=58
59 | Northridge South | https://la.foodoasis.net/widget?neighborhood_id=59
60 | Northridge West | https://la.foodoasis.net/widget?neighborhood_id=60
61 | Northwest San Pedro | https://la.foodoasis.net/widget?neighborhood_id=61
62 | Olympic Park | https://la.foodoasis.net/widget?neighborhood_id=62
63 | Pacoima | https://la.foodoasis.net/widget?neighborhood_id=63
64 | Palms | https://la.foodoasis.net/widget?neighborhood_id=64
65 | Panorama City | https://la.foodoasis.net/widget?neighborhood_id=65
66 | Park Mesa Heights | https://la.foodoasis.net/widget?neighborhood_id=66
67 | P.I.C.O. | https://la.foodoasis.net/widget?neighborhood_id=67
68 | Pico Union | https://la.foodoasis.net/widget?neighborhood_id=68
69 | Porter Ranch | https://la.foodoasis.net/widget?neighborhood_id=69
70 | Rampart Village | https://la.foodoasis.net/widget?neighborhood_id=70
71 | Reseda | https://la.foodoasis.net/widget?neighborhood_id=71
72 | Sherman Oaks | https://la.foodoasis.net/widget?neighborhood_id=72
73 | Silver Lake | https://la.foodoasis.net/widget?neighborhood_id=73
74 | South Central | https://la.foodoasis.net/widget?neighborhood_id=74
75 | South Robertson | https://la.foodoasis.net/widget?neighborhood_id=75
76 | Studio City | https://la.foodoasis.net/widget?neighborhood_id=76
77 | Sun Valley | https://la.foodoasis.net/widget?neighborhood_id=77
78 | Sunland-Tujunga | https://la.foodoasis.net/widget?neighborhood_id=78
79 | Sylmar | https://la.foodoasis.net/widget?neighborhood_id=79
80 | Tarzana | https://la.foodoasis.net/widget?neighborhood_id=80
81 | United Neighborhoods | https://la.foodoasis.net/widget?neighborhood_id=81
82 | Valley Village | https://la.foodoasis.net/widget?neighborhood_id=82
83 | Van Nuys | https://la.foodoasis.net/widget?neighborhood_id=83
84 | Venice | https://la.foodoasis.net/widget?neighborhood_id=84
85 | Voices | https://la.foodoasis.net/widget?neighborhood_id=85
86 | Watts | https://la.foodoasis.net/widget?neighborhood_id=86
87 | West Adams | https://la.foodoasis.net/widget?neighborhood_id=87
88 | West Hills | https://la.foodoasis.net/widget?neighborhood_id=88
89 | West LA - Sawtelle | https://la.foodoasis.net/widget?neighborhood_id=89
90 | Westchester/Playa | https://la.foodoasis.net/widget?neighborhood_id=90
91 | Westlake North | https://la.foodoasis.net/widget?neighborhood_id=91
92 | Westlake South | https://la.foodoasis.net/widget?neighborhood_id=92
93 | Westside | https://la.foodoasis.net/widget?neighborhood_id=93
94 | Westwood | https://la.foodoasis.net/widget?neighborhood_id=94
95 | Wilmington | https://la.foodoasis.net/widget?neighborhood_id=95
96 | Wilshire Center Koreatown | https://la.foodoasis.net/widget?neighborhood_id=96
97 | Winnetka | https://la.foodoasis.net/widget?neighborhood_id=97
98 | Woodland Hills-Warner Center | https://la.foodoasis.net/widget?neighborhood_id=98
99 | Zapata King | https://la.foodoasis.net/widget?neighborhood_id=99

_The Map id above does not correspond to the Los Angeles Department of Neighborhood Empowerment Neighborhood Council ids and are specific to Food Oasis._