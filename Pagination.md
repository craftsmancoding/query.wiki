The Query snippet ties into its own pagination library.  Pagination formatting can be subtly complex because it involves a handful of possible formatting chunks.

## Overview 

`
	<<First <<Prev 1 2 3 Next>> Last>>`
	`\_____/ \____/ ^ ^ ^ \____/ \____/`
	   `|       |   | | |    |      +----- lastTpl`
	   `|       |   | | |    +------------ nextTpl`
	   `|       |   | | +----------------- currentPageTpl`
	   `|       |   +-+------------------- pageTpl`
	   `|       +------------------------- prevTpl`
	   `+--------------------------------- firstTpl`

`\_________________________________________________/`
                    `|`
                    `+-------------------- outerTpl
`

* **lastTpl** : formats the link that jumps to the last page of results.
* **nextTpl** : formats the link that jumps to the next page of results.
* **currentPageTpl** : formats the indicator of the current page (usually not a link).
* **pageTpl** : formats a link to a specific page of results.
* **prevTpl** : formats a link that jumps to the previous page of results.
* **firstTpl** : formats a link that jumps to the first page of results.
* **outerTpl** : formats the HTML that wraps the entire generated set of links.