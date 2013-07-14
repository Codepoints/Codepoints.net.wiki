# The Codepoints API

The API of Codepoints.net can be reached at

    http://codepoints.net/api/v1/

It is a REST API giving access to Unicode data. Mostly,
[JSON](http://json.org) will be returned. In the case of an error the
API adheres to the
[Problem Details for HTTP APIs](http://tools.ietf.org/html/draft-nottingham-http-problem-04)
draft specification. What this means concretely is detailed on the
[[API-Errors|errors description page]].

The API sends a [CORS](http://enable-cors.org/) header to allow true
cross-domain requests in newer browsers.
