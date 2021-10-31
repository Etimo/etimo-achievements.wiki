This page describes the code standard decisions made in this project.

# Endpoints

## Resource names

All our resources use **plural** form, e.g. `/users` for the **users** resource.

## Endpoint ordering

The following order of endpoints are used in our controllers (and will be reflected on the Swagger page, too).

```
1. GET /<resource>
2. GET /<resource>/<id>
3. POST /<resource>
4. PUT /<resource>/<id>
5. DELETE /<resource>/<id>
```

We do not use the `PATCH` method.

## Verbs

The following verbs are used in the methods of our api and services:

* `get` is used for getting a list of resources or a single resource.
* `create` is used for creating resources.
* `update` is used for updating resources.
* `delete` is used for deleting resources.