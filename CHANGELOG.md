# Changelog

## v1.8.4

* Drop Python 3.10 support. Minimum supported Python is now 3.11.

## v1.8.3 2026-05-08

* Drop Python 3.9 support. Minimum supported Python is now 3.10.
* Drop Django versions below 5.2. Supported Django versions are 5.2 LTS and 6.0.
* `DRFResponseHandler` no longer reads `request.data` in its constructor. `request.data` is a lazy property in Django REST Framework, so reading it triggers request body parsing, which could raise parser errors for responses whose body was never parsed during dispatch (for example a `404` raised before the view touched the body). It is now resolved lazily, only when request validation actually needs it.
* Add `ResponseHandler.method` and `ResponseHandler.path` properties so response validation can resolve the endpoint without building a `GenericRequest`.

## v1.8.2 2026-06-18

* Fix `serialize_json` decorator so the `content_type` argument is forwarded to the wrapped client method.

## v1.8.0 2026-01-22

* Add feature for excluding endpoints or entire API paths from validation.

## v1.7.1 2025-12-06

* Drop python 3.8 support as minimum support from `openapi-spec-validator` is now `3.9`.

## 1.5.3 2025-04-28

* Adding `int32` and `int64` format validation support for `integer` values.
* Adding `null` type (OpenAPI `3.1.x`) validation support.

## v1.5.2 2024-12-12

* Improving response handlers creation, by checking supported frameworks and ensuring failure in case response type is not handled.
* Remove unnecessary log entry at `clients` module when `django-ninja` is not installed.

## v1.5.0 2024-10-19

* Adding `readOnly` properties validation for requests.

## v1.4.0 2024-06-10

* Adding support for Django Ninja test client.

## v1.3.2 2024-05-07

* Fixing serialization for date values.
* Adding support for validation of string type schemas with numerical values.
* Refactor tests and serialization.

## v1.3.1 2024-04-04

* Adding support for `Django 5.0` (it was limited at the dependency configuration)
* Improving error messages.
* Serializing `json` requests data when `application/json` header is passed.
* Replacing black and isort linters with `ruff` (https://github.com/astral-sh/ruff)

## v1.2.0 2024-03-01

* Adding support for Django Ninja.
* Allowing to use `OpenAPIClient` against `Django Ninja` API endpoints, handling `HttpResponse` objects for `OpenAPI` validation.
* Adding small `Django Ninja` test project.

## v1.1.0 2024-02-29

* Update `openapi-spec-validator` to lastest version.
* Fix deprecated imports and libraries used.
* Drop python 3.7 support as minimum support from `openapi-spec-validator` is now `3.8`.

## v1.0.0 2024-02-29

* Package refactored and renamed from `drf-contract-tester` to `django-contract-tester`
* Added support for validating request payloads
