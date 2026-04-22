Project Dashboard

1) Install dependencies:

   npm install

2) Run the server (it will probe common ports and pick a free one):

   npm start

3) Open the URL printed in the console (e.g. http://localhost:3000)

Notes:
- The server scans .html files in the same folder to extract `title`, `input[name="name"]`, `select[name="workarea"]`, and `offerDate` fields. It serves structured JSON at `/api/projects`.
- The frontend uses Chart.js and Leaflet (via CDN). The Somalia choropleth loads a public GeoJSON; an internet connection is required for the map tiles and GeoJSON.
- If you want a CSV/Excel export, tell me which columns you need and I'll add an endpoint to export.
# som
