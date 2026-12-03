# Feed

The `update URL` given to `EUM_Handler::run()` serves a JSON document describing the release the requesting site should be offered.

## Request

* Method: `GET`, with a 10 second timeout (change either through the third `EUM_Handler::run()` argument or the `eum_<type>_<slug>_api_request_options` filter)
* Query arguments added to the `update URL`, replacing any of the same name already on it (other query arguments are kept as given):
  * `php`: the site's full PHP version, e.g. `8.2.12`
  * `wp`: the site's full WordPress version, e.g. `6.8.1`

  They are already on the URL the `eum_<type>_<slug>_api_update_url` filter receives, so a callback there keeps or removes them. Remove them there when the `update URL` cannot take extra arguments, such as a pre-signed URL whose signature covers the query string.
* User agent: the WordPress default, `WordPress/<version>; <site URL>`

The response is cached for an hour by default (change it through the `eum_<type>_<slug>_remote_data_expiration` filter), and requested again sooner when the site's PHP or WordPress version changes.
