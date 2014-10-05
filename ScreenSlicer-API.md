ScreenSlicer's Java API is com.screenslicer.api.webapp.ScreenSlicer.

ScreenSlicer's JSON API runs on 127.0.0.1:8887. It's only accessibly to the localhost, so it has no authentication.

**Methods**

POST http://127.0.0.1:8887/screenslicer/query-keyword
* Request JSON: KeywordQuery
* Response: SearchResult[]

POST http://127.0.0.1:8887/screenslicer/query-form
* Request JSON: FormQuery
* Response: SearchResult[]

POST http://127.0.0.1:8887/screenslicer/load-form
* Request JSON: FormLoad
* Response: HtmlNode[]

POST http://127.0.0.1:8887/screenslicer/fetch
* Request JSON: Fetch
* Response: String (cleaned HTML)

POST http://127.0.0.1:8887/screenslicer/cancel/{runGuid}
* Request JSON: (no content)
* Response: (HTTP 200, no content)