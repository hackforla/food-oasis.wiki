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


For example, the follow HTML page will display a minimal page with Food Oasis embedded:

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

![image](https://user-images.githubusercontent.com/9939032/139506679-5521701d-30df-4dd2-a83f-77b3de6aaf09.png)

The above code is to access the Los Angeles version of Food Oasis. You may use some of the other regions by substituting the appropriate URL, as shown on this wiki's [[Home]] Page. For example, the url for the src attribute should be "https://hi.foodoasis.net/widget" for Hawaii.

As an example of a site where the Food Oasis app is embedded, see https://www.hackforla.org/projects/food-oasis

## Showing a Neighborhood Boundary on an Embedded Widget
(Only supported on the Los Angeles site at this time)

If you append a neighborhood council query string parameter to the URL, the map will show a shaded region representing the corresponding Los Angeles neighborhood council boundary, and center the map on the centroid of the neighborhood, for example, the URL
```
https://la.foodoasis.net/widget?neighborhood_id=78
```
Will outline the South Central LA neighborhood. There used to be a published open data set containing the neighborhood council data at [Neighborhood Councils Data Set](https://data.lacity.org/City-Infrastructure-Service-Requests/Neighborhood-Councils-Certified-/fu65-dz2f) (link is now broken), from which we gathered the attributes, including boundaries of the neighborhood councils.  

 For example, our test page for the widget looks like this:

![image](https://user-images.githubusercontent.com/9939032/169425031-4207be0a-e065-43a9-bb0d-0dfd63d087c0.png)
where the dashed region shows the South Central Neighborhood boundary.

There is a new [LA City geohub URL ](https://geohub.lacity.org/datasets/neighborhood-council-boundaries-2018/explore) that publishes the neighborhood council information, but unfortunately, it does not use exactly the same names or IDs as the site we imported previously.

Here is a list of the neighborhood councils with their neighborhood ids that Food Oasis uses:

|	Neighborhood_ID	|	Name	|
|	---	|	---	|
|	6	|	ARLETA NC	|
|	42	|	ARROYO SECO NC	|
|	37	|	ATWATER VILLAGE NC	|
|	64	|	BEL AIR-BEVERLY CREST NC	|
|	50	|	BOYLE HEIGHTS NC	|
|	13	|	CANOGA PARK NC	|
|	110	|	CENTRAL ALAMEDA NC	|
|	32	|	CENTRAL HOLLYWOOD NC	|
|	95	|	CENTRAL SAN PEDRO NC	|
|	99	|	CHATSWORTH NC	|
|	96	|	COASTAL SAN PEDRO NC	|
|	86	|	COMMUNITY AND NEIGHBORS FOR NINTH DISTRICT UNITY (CANNDU)	|
|	70	|	DEL REY NC	|
|	52	|	DOWNTOWN LOS ANGELES	|
|	40	|	EAGLE ROCK NC	|
|	34	|	EAST HOLLYWOOD NC	|
|	44	|	ECHO PARK NC	|
|	43	|	ELYSIAN VALLEY RIVERSIDE NC	|
|	81	|	EMPOWERMENT CONGRESS CENTRAL AREA NDC	|
|	77	|	EMPOWERMENT CONGRESS NORTH AREA NDC	|
|	87	|	EMPOWERMENT CONGRESS SOUTHEAST AREA NDC	|
|	84	|	EMPOWERMENT CONGRESS SOUTHWEST AREA NDC	|
|	79	|	EMPOWERMENT CONGRESS WEST AREA NDC	|
|	18	|	ENCINO NC	|
|	9	|	FOOTHILL TRAILS DISTRICT NC	|
|	39	|	GLASSELL PARK NC	|
|	4	|	GRANADA HILLS NORTH NC	|
|	118	|	GRANADA HILLS SOUTH NC	|
|	102	|	GREATER CYPRESS PARK NC	|
|	28	|	GREATER TOLUCA LAKE NC	|
|	21	|	GREATER VALLEY GLEN COUNCIL	|
|	119	|	GREATER WILSHIRE NC	|
|	92	|	HARBOR CITY NC	|
|	90	|	HARBOR GATEWAY NORTH NC	|
|	91	|	HARBOR GATEWAY SOUTH NC	|
|	126	|	HERMON NC	|
|	46	|	HISTORIC CULTURAL NC	|
|	128	|	HISTORIC CULTURAL NORTH NC	|
|	41	|	HISTORIC HIGHLAND PARK NC	|
|	29	|	HOLLYWOOD HILLS WEST NC	|
|	33	|	HOLLYWOOD STUDIO DISTRICT NC	|
|	30	|	HOLLYWOOD UNITED NC	|
|	48	|	LA-32 NC	|
|	19	|	LAKE BALBOA NC	|
|	47	|	LINCOLN HEIGHTS NC	|
|	36	|	LOS FELIZ NC	|
|	54	|	MACARTHUR PARK NC	|
|	67	|	MAR VISTA CC	|
|	73	|	MID CITY NC	|
|	58	|	MID CITY WEST CC	|
|	101	|	MISSION HILLS NC	|
|	25	|	NC VALLEY VILLAGE	|
|	71	|	NC WESTCHESTER/PLAYA	|
|	24	|	NOHO NC	|
|	22	|	NOHO WEST NC	|
|	112	|	NORTH HILLS EAST	|
|	111	|	NORTH HILLS WEST NC	|
|	23	|	NORTH HOLLYWOOD NORTHEAST NC	|
|	120	|	NORTHRIDGE EAST	|
|	124	|	NORTHRIDGE SOUTH NC	|
|	113	|	NORTHRIDGE WEST	|
|	94	|	NORTHWEST SAN PEDRO NC	|
|	127	|	NORTH WESTWOOD NC	|
|	104	|	OLYMPIC PARK NC	|
|	7	|	PACOIMA NC	|
|	115	|	PALMS NC	|
|	100	|	PANORAMA CITY NC	|
|	80	|	PARK MESA HEIGHTS CC	|
|	60	|	P.I.C.O. NC	|
|	76	|	PICO UNION NC	|
|	114	|	PORTER RANCH NC	|
|	53	|	RAMPART VILLAGE NC	|
|	15	|	RESEDA NC	|
|	26	|	SHERMAN OAKS NC	|
|	38	|	SILVER LAKE NC	|
|	78	|	SOUTH CENTRAL NC	|
|	61	|	SOUTH ROBERTSON NC	|
|	27	|	STUDIO CITY NC	|
|	10	|	SUNLAND-TUJUNGA NC	|
|	8	|	SUN VALLEY AREA NC	|
|	5	|	SYLMAR NC	|
|	17	|	TARZANA NC	|
|	74	|	UNITED NEIGHBORHOODS OF THE HISTORIC ARLINGTON HEIGHTS, WEST ADAMS, AND JEFFERSON PARK COMMUNITY	|
|	20	|	VAN NUYS NC	|
|	68	|	VENICE NC	|
|	109	|	VOICES OF 90037	|
|	88	|	WATTS NC	|
|	75	|	WEST ADAMS NC	|
|	11	|	WEST HILLS NC	|
|	97	|	WESTLAKE NORTH NC	|
|	121	|	WESTLAKE SOUTH NC	|
|	66	|	WEST LOS ANGELES NC	|
|	62	|	WESTSIDE NC	|
|	63	|	WESTWOOD NC	|
|	93	|	WILMINGTON NC	|
|	55	|	WILSHIRE CENTER - KOREATOWN NC	|
|	14	|	WINNETKA NC	|
|	16	|	WOODLAND HILLS-WARNER CENTER NC	|
|	125	|	ZAPATA KING NC	|

