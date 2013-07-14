# API Errors

On error the API will respond with the appropriate HTTP error code
and a JSON object detailing what went wrong. This JSON object looks
something like this:

    ```json
    {
        "problemType": "http://codepoints.net/api/v1/problem/not_found",
        "title": "Not a block"
    }
    ```

The `problemType` and `title` fields are always present. They categorize
the error. Additional information is available under the URL given in
`problemType`.

There might be other fields present in the response, such as `description` or
an URI template for correct API calls.
