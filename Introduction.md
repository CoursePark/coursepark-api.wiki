The CoursePark API is **REST** driven and provides simple interfaces for most CoursePark functionality. We provide responses in `XML` or `JSON`.

Our current API is under development and is subject to change without notice.

## Calling The API

### Definitions
* `{resource}`: A resource name, must map to the class name.
* `{format}`: A format type, if provided must be one of json or xml
* `{method}`: Must be one of get, post, delete or put
* `{id}`: Any integer representing an unique id for a resource

### URIs
There are several ways to make a call through the API; the most basic way is `/api/{resource}`. You can also attach an id using this format `/api/{resource}/{id}` which is the same as calling `/api/{resource}?id={id}`. Because support for `DELETE` and `PUT` is limited in some cases you can also use `/api/{method}/{resource}` and `/api/{method}/{resource}/{id}` to make requests using `POST` (the only exception to using `POST` is when `{method}` is `get` then it will be treated as a `GET` request). Another way to set the method is to use the `_method` parameter as a POST variable. For example: `/api/{resource}/{id}?_method=delete`. `{method}` must be one of `get`, `post`, `delete` or `put`.

### Response Format
It is possible to set the response format by prepending a format specifier to the resource like so `/api/{resource}.{format}`. The default format is to return a `JSON` object, which is what will be returned if no format is provided. The only valid response formats that are available are `json` and `xml`. The `xml` format should be avoided and has limited support.

### Nested Resources
The uri for a nested resource is in the format `/api/{resource1}/{id}/{resource2}` or `/api/{resource1}/{id}/{resource2}/{id}`. Resources can be nested as deep as needed, for example /api/{resource1}/{resource2}/{resource3}/{id}. All other properties from the basic UIR apply to nested resource URIs.

### Example URIs
* `/api/delete/MyResource/1`
* `/api/get/MyResource/1`
* `/api/get/MyResource`
* `/api/post/MyResource`
* `/api/MyResource`
* `/api/MyResource/1`
* `/api/MyResource/my/long/id`
* `/api/MyResource.xml`
* `/api/MyResource.json`
* `/api/MyResource1/1/NestedResource`
* `/api/MyResource1/1/NestedResource/2`
* `/api/MyResource1/NestedResource/AnotherNestedResource`
* `/api/MyResource1/1/NestedResource/AnotherNestedResource`
* `/api/MyResource1/NestedResource/AnotherNestedResource/1`