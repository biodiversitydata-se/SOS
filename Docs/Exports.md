# Exports

The SOS API offers three ways to extract large amounts of observations. Choose based on how many observations you need and in what form:

| I want... | Use | Limit |
|:---|:---|:---|
| All public observations, or a complete data provider dataset | [Prebuilt DwC-A datasets](#prebuilt-dwc-a-datasets) | No limit |
| To harvest a filtered set programmatically as JSON | [ObservationsByCursor](ObservationsByCursor.md) | 2 million observations |
| A filtered set as a file (CSV, Excel, GeoJSON or DwC-A) | [File exports](#file-exports) | 25 000 observations (direct download)<br/>2 million observations (asynchronous order) |

## Prebuilt DwC-A datasets

For extractions larger than 2 million observations, or when you want to filter a large dataset locally, download a prebuilt Darwin Core Archive (DwC-A). These downloads are not subject to the 2 million observation limit that applies to cursor pagination and asynchronous file orders.

[Darwin Core Archive (DwC-A)](https://dwc.tdwg.org/text/) is a biodiversity informatics data standard that uses Darwin Core terms to produce a single, self-contained dataset. The archive is a set of text files in standard tab-delimited format, with a simple descriptor file. Only fields with [Darwin Core terms](https://dwc.tdwg.org/terms/) are included, so the archive does not contain every field available in the SOS observation JSON structure.

1. Call `GET /Exports/Datasets` using the [API portal](https://api-portal.artdatabanken.se/api-details#api=sos-api-v1&operation=Exports_GetDatasetsList).
2. Select the entry whose `name` is `sos.dwca.zip` for all public observations, or choose a data provider dataset.
3. Download the file from the entry's `downloadUrl`, extract it and filter the observations locally.

Each entry includes `created` and `size` (in bytes), so you can check the file's age and size before downloading. Files are usually generated once a day.

## ObservationsByCursor

For programmatic harvesting of up to 2 million observations, use [ObservationsByCursor](ObservationsByCursor.md). It returns observations as JSON, one page at a time, and lets you apply a [search filter](SearchFilter.md) to select the observations you need.

## File exports

If you want a downloadable file with filtered observations, use the export endpoints. The supported formats are CSV, GeoJSON, Excel and DwC-A.

CSV, GeoJSON and Excel use a [flat observation structure](FlatObservation.md). In GeoJSON the structure can be hierarchical if the parameter `flat` is set to `false`. DwC-A follows the Darwin Core standard described [above](#prebuilt-dwc-a-datasets).

There are two kinds of endpoints:

- **Download** returns the file directly in the response. The limit is 25 000 observations.
- **Order** starts an asynchronous file order. When the file is ready, you will receive an email containing a download link. The limit is 2 million observations.

| Format | Download (max 25 000) | Order (max 2 million) |
|:---|:---|:---|
| CSV | `POST /Exports/Download/Csv` | `POST /Exports/Order/Csv` |
| GeoJSON | `POST /Exports/Download/GeoJson` | `POST /Exports/Order/GeoJson` |
| Excel | `POST /Exports/Download/Excel` | `POST /Exports/Order/Excel` |
| DwC-A | `POST /Exports/Download/DwC` | `POST /Exports/Order/DwC` |

### Parameters

| Name | Description | Applies to |
|:---|:---|:---|
| description | A description of your download. Will be displayed in the email (when using order). | CSV, Excel, GeoJSON, DwC-A |
| cultureCode | The culture code used for translation of [vocabulary values](Vocabularies.md). | CSV, Excel, GeoJSON |
| outputFieldSet | The observation property [field set](FieldSets.md). | CSV, Excel, GeoJSON |
| propertyLabelType | The label (column header) type to use. Use one of the following:<br/>- PropertyName (StartTime)<br/>- PropertyPath (Event.StartTime)<br/>- Swedish (Starttid)<br/>- English (Start time) | CSV, Excel, GeoJSON |
| flat | If false, the observations will use the same hierarchical JSON structure as described on the [Observation page](Observation.md). | GeoJSON |
| excludeNullValues | Exclude properties with null values. | GeoJSON |

### How to create an asynchronous file order using the SLU Artdatabanken developer portal

1. Create the search filter you want to use. Use the [search filter documentation page](SearchFilter.md) for reference.
2. Make sure the number of observations does not exceed 2 million by making a request to the `/Observations/Count` endpoint. You can use the [SLU Artdatabanken developer portal](https://api-portal.artdatabanken.se/docs/services/sos-api-v1/operations/Observations_Count) to make the request.
3. Go to the `/Exports/Order/{format}` endpoint you want to use, for example [/Exports/Order/GeoJson](https://api-portal.artdatabanken.se/docs/services/sos-api-v1/operations/Exports_OrderGeoJson). Click the "Try it" button.<br/>
  ![Try it button](Images/developer-portal-order-geojson-tryit-button.png "Try it button")
4. Authorize using your SLU Artdatabanken (Artportalen) account. You will then get an access token:<br/>
  ![Authorize](Images/developer-portal-authorize-small.png "Authorize")<br/><br/>
  It will look like this when authorization is done:<br/>
  ![Authorized](Images/developer-portal-authorized-small.png "Authorized")
5. Make the request by pressing Skicka (Send). You will then get an HTTP 200 response code and a jobId.<br/>
  ![File order response](Images/developer-portal-file-order-queued-small.png "File order response")
6. Use the `/Jobs/{jobId}/Status` endpoint to check the status of your file order.
7. When the file is ready you will receive an email with the following subject:<br/>
  ![File order ZendTo mail subject](Images/ZendTo-mail-title-small.png "File order ZendTo mail subject")<br/>
  The email contains a download link to your file.