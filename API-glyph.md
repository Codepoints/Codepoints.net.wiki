# Request a Sample Glyph

_This endpoint returns a PNG image._

Template for this request:

    http://codepoints.net/api/v1/glyph/{codepoint}

where `{codepoint}` is a hexadecimal number. The response is a 16x16 pixel
glyph as rendered on the main site.

## Response

A sample response image looks like this: [[API-glyph-sample.png]]

## Possible Errors

In all cases a PNG image will be returned. It is the usual representation of
an unknown Unicode codepoint, a question mark in a diamond.
[[API-glyph-error.png]] (The same as the main site’s favicon.)

1.  400 Bad Request: If the value for `{codepoint}` is not a valid hexadecimal
    number.
2.  404 Not Found: If the value for `{codepoint}` has no associated image
    (but is a valid hexadecimal number). This says nothing about whether the
    codepoint exists or not! use [[the codepoint|API-codepoint]] or
    [[name|API-name]] endpoints for this.
