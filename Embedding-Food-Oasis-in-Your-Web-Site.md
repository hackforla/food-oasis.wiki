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

https://geohub.lacity.org/datasets/neighborhood-council-boundaries-2018/explore

Here is a list of the neighborhood councils with their neighborhood ids that Food Oasis uses:

![image](https://github.com/user-attachments/assets/08126717-15ce-4d0b-9b47-1c66087ddce4)




