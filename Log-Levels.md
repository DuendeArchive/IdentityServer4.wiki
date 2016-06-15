- Trace 
	- very low level stuff (stuff you typically don't need to see at all)
		- e.g. entering method x, exiting method x
- Debug
	- useful for debugging - not so useful for production
		- e.g. "Starting token validation"

- Info
	- success events (maybe with summary)
		- e.g. token validation success (+ details)
- Warn
	- warning - but request can continue
		- e.g. ?

- Error
	- request cannot continue
		- e.g. validation error
- Critical
	- unhandled exception (where?)