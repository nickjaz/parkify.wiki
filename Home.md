# Router Tests

## `GET` Routes
* Valid Request
  * expect `200` status code.
  * expect correct property values.
* Nonexistent Id
  * expect `404` status code.
* Unauthorized Request
  * expect `401` status code.
## `PUT` Routes
* Valid Request
  * expect `200` status code.
  * expect updated property values.
* Unauthorized Request
  * expect `401` status code.
* Nonexistent Id
  * expect `404` status code.
* Invalid Data
  * expect `400` status code.
## `POST` Routes
* Valid Request
  * expect `201` status code.
  * expect updated property values.
* Unauthorized Request
  * expect `401` status code.
* Nonexistent Id
  * expect `404` status code.
* Invalid Data
  * expect `400` status code.
## `DELETE` Routes
* Valid Request
  * expect `204` status code.
  * expect updated property values.
* Unauthorized Request
  * expect `401` status code.
* Nonexistent Id
  * expect `404` status code.
