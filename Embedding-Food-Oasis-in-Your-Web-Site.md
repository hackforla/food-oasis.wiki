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

Here is a list of the neighborhood councils with their neighborhood ids that Food Oasis uses. At this time (7/2/2025), you should use the nc_id value as the neighborhoodId query string parameter, but this should be changed soon, such that the neghborhoodId in the query string matches the neighborhoodId in the following table;

| neighborhoodId | nc_id | name | website | empower_link |
| --- | --- | --- | --- | --- |
| 39 | 6 | ARLETA NC | http://www.arletanc.org/ | http://empowerla.org/ANC |
|88 | 42 | ARROYO SECO NC | http://www.asnc.us/ | http://empowerla.org/ASNC |
|40 | 37 | ATWATER VILLAGE NC | http://www.atwatervillage.org/ | http://empowerla.org/AVNC |
|77 | 64 | BEL AIR-BEVERLY CREST NC | http://babcnc.org/ | http://empowerla.org/BABCNC |
|36 | 50 | BOYLE HEIGHTS NC | http://bhnc.net/ | http://empowerla.org/BHNC |
|35 | 13 | CANOGA PARK NC | http://www.canogaparknc.org/ | http://empowerla.org/CPNC |
|49 | 110 | CENTRAL ALAMEDA NC | https://centralalameda.com/ | https://empowerla.org/canc/ |
|32 | 32 | CENTRAL HOLLYWOOD NC | http://www.chnc.org/ | http://empowerla.org/CHNC |
|34 | 95 | CENTRAL SAN PEDRO NC | http://centralsanpedro.org/ | http://empowerla.org/CENTRALSPNC |
|41 | 99 | CHATSWORTH NC | http://chatsworthcouncil.org/ | http://empowerla.org/CNC |
|31 | 96 | COASTAL SAN PEDRO NC | http://www.cspnc.org/ | http://empowerla.org/CSPNC |
|44 | 86 | COMMUNITY AND NEIGHBORS FOR NINTH DISTRICT UNITY (CANNDU) | http://www.canndunc.org/ | http://empowerla.org/CANNDU |
|81 | 70 | DEL REY NC | http://delreync.org/ | http://empowerla.org/DRNC |
|72 | 52 | DOWNTOWN LOS ANGELES | http://dlanc.com/ | http://empowerla.org/DLANC |
|58 | 40 | EAGLE ROCK NC | http://www.eaglerockcouncil.org/ | http://empowerla.org/ERNC |
|56 | 34 | EAST HOLLYWOOD NC | http://easthollywood.net/ | http://empowerla.org/EHNC |
|100 | 44 | ECHO PARK NC | http://gepenc.org/ | http://empowerla.org/GEPENC |
|22 | 43 | ELYSIAN VALLEY RIVERSIDE NC | NULL | http://empowerla.org/EVRNC |
|33 | 81 | EMPOWERMENT CONGRESS CENTRAL AREA NDC | https://www.eccandc.org/ | https://empowerla.org/eccandc/ |
|30 | 77 | EMPOWERMENT CONGRESS NORTH AREA NDC | http://www.nandc.org/ | http://empowerla.org/ECNANDC |
|43 | 87 | EMPOWERMENT CONGRESS SOUTHEAST AREA NDC | NULL | https://empowerla.org/ecseandc/ |
|20 | 84 | EMPOWERMENT CONGRESS SOUTHWEST AREA NDC | http://southwestnc.org/ | http://empowerla.org/ECSWANDC |
|52 | 79 | EMPOWERMENT CONGRESS WEST AREA NDC | http://www.ecwandc.org/ | http://empowerla.org/ECWANDC |
|60 | 18 | ENCINO NC | http://www.encinonc.org/ | http://empowerla.org/ENC |
|9 | 9 | FOOTHILL TRAILS DISTRICT NC | http://www.ftdnc.org/ | http://empowerla.org/FTDNC |
|54 | 39 | GLASSELL PARK NC | http://glassellparknc.org/ | http://empowerla.org/GPNC |
|74 | 4 | GRANADA HILLS NORTH NC | http://ghnnc.org/ | http://empowerla.org/GHNNC |
|75 | 118 | GRANADA HILLS SOUTH NC | http://ghsnc.org/ | http://empowerla.org/GHSNC |
|90 | 102 | GREATER CYPRESS PARK NC | https://www.cypressparknc.com/ | https://empowerla.org/gcpnc/ |
|5 | 28 | GREATER TOLUCA LAKE NC | http://www.gtlnc.org/ | http://empowerla.org/GTLNC |
|67 | 21 | GREATER VALLEY GLEN COUNCIL | http://greatervalleyglencouncil.org/ | http://empowerla.org/GVGC |
|82 | 119 | GREATER WILSHIRE NC | http://www.greaterwilshire.org/ | http://empowerla.org/GWNC |
|28 | 92 | HARBOR CITY NC | http://www.harborcitync.com/index.html | http://empowerla.org/HARBORCITYNC |
|51 | 90 | HARBOR GATEWAY NORTH NC | http://www.harborgatewaynorth.org/ | http://empowerla.org/HGNNC |
|53 | 91 | HARBOR GATEWAY SOUTH NC | http://www.harborgatewaysouth.org/ | http://empowerla.org/HGSNC |
|102 | 126 | HERMON NC | https:/www./hermonnc.org/ | http://empowerla.org/hnc/ |
|103 | 46 | HISTORIC CULTURAL NC | http://www.hcncla.org/ | http://empowerla.org/HCNC |
|27 | 128 | HISTORIC CULTURAL NORTH NC | http://empowerla.org/HCNNC | http://empowerla.org/HCNNC |
|89 | 41 | HISTORIC HIGHLAND PARK NC | http://highlandparknc.com/ | http://empowerla.org/HHPNC |
|78 | 29 | HOLLYWOOD HILLS WEST NC | http://www.hhwnc.org/ | http://empowerla.org/HHWNC |
|55 | 33 | HOLLYWOOD STUDIO DISTRICT NC | http://hsdnc.org/ | http://empowerla.org/HSDNC |
|101 | 30 | HOLLYWOOD UNITED NC | http://www.hollywoodunitednc.org/ | http://empowerla.org/HUNC |
|87 | 48 | LA-32 NC | http://www.la32nc.org/ | http://empowerla.org/LA32 |
|59 | 19 | LAKE BALBOA NC | http://lakebalboanc.org/ | http://empowerla.org/LBNC |
|1 | 47 | LINCOLN HEIGHTS NC | http://www.lincolnheightsnc.org/ | http://empowerla.org/LHNC |
|3 | 36 | LOS FELIZ NC | http://www.losfeliznc.org/ | http://empowerla.org/LFNC |
|61 | 54 | MACARTHUR PARK NC | http://macarthurparknc.org/ | http://empowerla.org/MPNC |
|26 | 67 | MAR VISTA CC | http://marvistacc.org/ | http://empowerla.org/MVCC |
|66 | 73 | MID CITY NC | http://mincla.org/ | http://empowerla.org/MINC |
|25 | 58 | MID CITY WEST CC | http://www.midcitywest.org/ | http://empowerla.org/MCWCC |
|4 | 101 | MISSION HILLS NC | http://mhnconline.org/ | http://empowerla.org/MHNC |
|37 | 25 | NC VALLEY VILLAGE | http://www.myvalleyvillage.com/ | http://empowerla.org/NCVV |
|16 | 71 | NC WESTCHESTER/PLAYA | http://www.ncwpdr.org/ | http://empowerla.org/NCWP |
|13 | 24 | NOHO NC | http://www.midtownnoho.org/ | http://empowerla.org/NOHONC |
|68 | 22 | NOHO WEST NC | http://nohowest.org/ | http://empowerla.org/NOHOWESTNC |
|69 | 112 | NORTH HILLS EAST | http://www.northhillseastnc.org/ | http://empowerla.org/NHENC |
|84 | 111 | NORTH HILLS WEST NC | http://www.nhwnc.net/ | http://empowerla.org/NHWNC |
|14 | 23 | NORTH HOLLYWOOD NORTHEAST NC | http://www.nhnenc.org/ | http://empowerla.org/NHNENC |
|83 | 120 | NORTHRIDGE EAST | http://nenc-la.org/ | http://empowerla.org/NENC |
|62 | 124 | NORTHRIDGE SOUTH NC | http://www.northridgesouth.org/ | http://empowerla.org/NSNC |
|73 | 113 | NORTHRIDGE WEST | http://www.northridgewest.org/ | http://empowerla.org/NWNC |
|24 | 94 | NORTHWEST SAN PEDRO NC | http://www.nwsanpedro.org/ | http://empowerla.org/NWSPNC |
|105 | 127 | NORTH WESTWOOD NC | https://empowerla.org/nwwnc/ | https://empowerla.org/nwwnc/ |
|50 | 104 | OLYMPIC PARK NC | http://opnc.org/ | http://empowerla.org/OPNC |
|11 | 7 | PACOIMA NC | http://pacoimanc.com/ | http://empowerla.org/PNC |
|70 | 115 | PALMS NC | http://palmsla.org/ | http://empowerla.org/PALMSNC |
|57 | 100 | PANORAMA CITY NC | http://www.panoramacitync.org/ | http://empowerla.org/PCNC |
|92 | 80 | PARK MESA HEIGHTS CC | http://www.pmhcc90043.org/Home.html | http://empowerla.org/PMHCC |
|23 | 60 | P.I.C.O. NC | http://piconc.com/ | http://empowerla.org/PICO |
|8 | 76 | PICO UNION NC | http://www.picounionnc.org/ | http://empowerla.org/PUNC |
|46 | 114 | PORTER RANCH NC | http://www.prnc.org/ | http://empowerla.org/PRNC |
|76 | 53 | RAMPART VILLAGE NC | http://www.rvnc.org/ | http://empowerla.org/RVNC |
|12 | 15 | RESEDA NC | http://www.resedacouncil.org/ | http://empowerla.org/RNC |
|79 | 26 | SHERMAN OAKS NC | http://www.shermanoaksnc.org/ | http://empowerla.org/SONC |
|86 | 38 | SILVER LAKE NC | http://silverlakenc.org/ | http://empowerla.org/SLNC |
|6 | 78 | SOUTH CENTRAL NC | https://www.southcentralnc.org/ | https://empowerla.org/southcentralnc/ |
|91 | 61 | SOUTH ROBERTSON NC | http://www.soronc.org/ | http://empowerla.org/SORONC |
|80 | 27 | STUDIO CITY NC | http://studiocitync.org/ | http://empowerla.org/SCNC |
|7 | 10 | SUNLAND-TUJUNGA NC | http://stnc.org/ | http://empowerla.org/STNC |
|21 | 8 | SUN VALLEY AREA NC | http://svanc.org/ | http://empowerla.org/SVANC |
|45 | 5 | SYLMAR NC | http://www.sylmarneighborhoodcouncil.org/ | http://empowerla.org/SNC |
|10 | 17 | TARZANA NC | http://www.tarzananc.org/ | http://empowerla.org/TNC |
|19 | 74 | "UNITED NEIGHBORHOODS OF THE HISTORIC ARLINGTON HEIGHTS |  WEST ADAMS |  AND JEFFERSON PARK COMMUNITY" | http://www.unnc.org/index.html | http://empowerla.org/UNNC |
|18 | 20 | VAN NUYS NC | http://www.vnnc.org/ | http://empowerla.org/VNNC |
|29 | 68 | VENICE NC | http://www.venicenc.org/ | http://empowerla.org/VNC |
|2 | 109 | VOICES OF 90037 | https://www.voicesnc.org | https://empowerla.org/voicesof90037/ |
|38 | 88 | WATTS NC | http://thewattsnc.com/ | http://empowerla.org/WATTS |
|17 | 75 | WEST ADAMS NC | http://www.westadamsnc.org/ | http://empowerla.org/WANC |
|42 | 11 | WEST HILLS NC | http://www.westhillsnc.org/ | http://empowerla.org/WHNC |
|64 | 97 | WESTLAKE NORTH NC | https://www.westlakenorthnc.org | https://empowerla.org/wnnc/ |
|65 | 121 | WESTLAKE SOUTH NC | https://www.wsncla.org | https://empowerla.org/wsnc/ |
|48 | 66 | WEST LOS ANGELES NC | http://www.wlanc.com/ | http://empowerla.org/WLANC |
|71 | 62 | WESTSIDE NC | http://www.wncla.org/ | http://empowerla.org/WNC |
|104 | 63 | WESTWOOD NC | http://www.wwnc.org/ | http://empowerla.org/WWNC |
|15 | 93 | WILMINGTON NC | http://www.wilmingtonneighborhoodcouncil.com/ | http://empowerla.org/WILMINGTON |
|85 | 55 | WILSHIRE CENTER - KOREATOWN NC | http://wcknc.org/ | http://empowerla.org/WCKNC |
|63 | 14 | WINNETKA NC | http://www.winnetkanc.com/ | http://empowerla.org/WINNETKA |
|47 | 16 | WOODLAND HILLS-WARNER CENTER NC | http://www.whcouncil.org/index.php | http://empowerla.org/WHWCNC |
|93 | 125 | ZAPATA KING NC | http://www.zapatakingnc.org/ | http://empowerla.org/ZKNC |
