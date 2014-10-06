'''JSON Object'''
{|
!Type!!Name!!Description
|-|String||'''site'''||URL of search page||-
|-|String||'''formId'''||HTML element ID the the search form||-
|-|[[HtmlNode]][]||'''formSchema'''||Schema of the search form (obtained from load-form function)||-
|-|Map&lt;String,&nbsp;String[]&gt;||'''formModel'''||Model of the search form. The map keys are GUIDs from the formSchema, and the map values are lists of strings. Except for multi-select inputs (i.e., selects or checkboxes) the list should only have one string.||-
|-|[[HtmlNode]][]||'''preAuthClicks'''||Clicks on HTML elements prior to authentication||-
|-|[[HtmlNode]][]||'''preSearchClicks'''||Clicks on HTML elements prior to searching||-
|-|[[Credentials]]||'''credentials'''||Credentials for authentication||-
|-|String[]||'''instances'''||IP addresses of ScreenSlicer instances||-
|-|Integer||'''timeout'''||Page load timeout, in seconds. Defaults to 25 seconds.||-
|-|[[Proxy]]||'''proxy'''||Proxy settings. Defaults to a local tor-socks (socks 5) connection at 9050.||-
|-|String||'''runGuid'''||GUID assigned to any ScreenSlicer request. Defaults to a new GUID (just a random string).||-
|-|Boolean||'''continueSession'''||Whether the browser session should be retained from prior request. Defaults to false which is generally what's advisable.||-
|}