# Periodic and Manual Server-side Scripts

## Overview

The [Circulation Manager](https://github.com/NYPL-Simplified/circulation) manages data in two primary ways:

1. in response to real-time API requests, such as initiating a loan to a patron; and
1. by executing data management scripts, either periodically or manually, to do things like update bibliographic metadata across the entire system.

These dual approaches are supported by deploying the codebase twice, once as a web application and once as a job runner. The job runner does not respond to web requests, and is instead responsible for executing scripts via [`cron`](https://en.wikipedia.org/wiki/Cron).

The timing of automated tasks is set via the file [`docker/services/simplified_crontab`](https://github.com/NYPL-Simplified/circulation/blob/develop/docker/services/simplified_crontab), in the Circulation Manager repository. If the syntax of `crontab` files is unfamiliar, the website [crontab.guru](https://crontab.guru) is helpful for decoding individual timing lines.

## Periodic / Automated Scripts

### Scripts that run multiple times per hour

* `bin/cache_opds_blocks`
  * Description: _Refresh the top-level OPDS groups._
  * Schedule: `*/5 * * * *` _(Every 5th minute)_
* `bin/search_index_refresh`
  * Description: _Re-index any Works whose entries in the search index have become out of date._
  * Schedule: `*/6 * * * *` _(Every 6th minute)_
* `bin/metadata_wrangler_collection_registrar`
  * Description: _Gather information from the metadata wrangler. This script should be invoked as metadata_wrangler_collection_registrar. metadata_wrangler_collection_sync is a deprecated name for the same script._
  * Schedule: `*/10 * * * *` _(Every 10th minute)_
* `bin/axis_monitor`
  * Description: _Monitor the Axis 360 collection by asking about recently changed books._
  * Schedule: `*/15 * * * *` _(Every 15th minute)_
* `bin/bibliotheca_monitor`
  * Description: _Monitor the Bibliotheca collections by asking about recently changed events._
  * Schedule: `*/15 * * * *` _(Every 15th minute)_
* `bin/odilo_monitor_recent`
  * Description: _Updates an Odilo collection._
  * Schedule: `*/15 * * * *` _(Every 15th minute)_
* `bin/overdrive_monitor_recent`
  * Description: _Monitor the Overdrive collections by going through the recently changed list._
  * Schedule: `*/15 * * * *` _(Every 15th minute)_
* `bin/overdrive_reaper`
  * Description: _Monitor the Overdrive collections by looking for books with lost licenses._
  * Schedule: `*/15 * * * *` _(Every 15th minute)_


### Scripts that run multiple times per day

* `bin/metadata_wrangler_collection_updates`
  * Description: _Monitor bibliographic updates to the Metadata Wrangler remote collection._
  * Schedule: `*/59 * * * *` _(Every 59th minute)_
* `bin/work_classification`
  * Description: _Re-classify any Works that need it._
  * Schedule: `0 */3 * * *` _(At minute 0, every 3rd hour)_
* `bin/work_presentation_editions`
  * Description: _Re-generate presentation editions of any Works that need it._
  * Schedule: `0 */3 * * *` _(At minute 0, every 3rd hour)_
* `bin/rbdigital_availability_monitor`
  * Description: _Monitor the RBdigital collections by going through the availability endpoint result list. Update RBDigital Licensepools to have either 0 or 1 available copies, based on availability flag returned from RBDigital._
  * Schedule: `0 */4 * * *` _(At minute 0, every 4th hour)_
* `bin/bibliotheca_purchase_monitor`
  * Description: _Ask the Bibliotheca API about license purchases, potentially purchases that happened many years in the past._
  * Schedule: `0 */5 * * *` _(At minute 0, every 5th hour)_
* `bin/enki_import`
  * Description: _monitor the Enki collection by asking about recently changed books._
  * Schedule: `0 */6 * * *` _(At minute 0, every 6th hour)_
* `bin/shared_odl_import_monitor`
  * Description: _Update the circulation manager server with new books from shared ODL collections._
  * Schedule: `5 */6 * * *` _(At minute 5, every 6th hour)_
* `bin/odl_hold_reaper`
  * Description: _Check for ODL holds that have expired and delete them._
  * Schedule: `0 */8 * * *` _(At minute 0, every 8th hour)_


### Scripts that run once a day

* `bin/update_custom_list_size`
  * Description: _Update the cached sizes of all custom lists._
  * Schedule: `0 0 * * *` _(At minute 0 of hour 0)_
* `bin/search_index_clear`
  * Description: _Mark all Works as having out-of-date search index entries.This guarantees that the search index is periodically rebuilt from scratch, providing automatic recovery from bugs and major metadata changes._
  * Schedule: `10 0 * * *` _(At minute 10 of hour 0)_
* `bin/cache_marc_files`
  * Description: _Refresh and store the MARC files for lanes._
  * Schedule: `0 1 * * *` _(At minute 0 of hour 1)_
* `bin/database_reaper`
  * Description: _Remove miscellaneous expired things (Credentials, CachedFeeds, Loans, etc.) from the database._
  * Schedule: `0 2 * * *` _(At minute 0 of hour 2)_
* `bin/overdrive_new_titles`
  * Description: _Look for new titles added to Overdrive collections which slipped through the cracks._
  * Schedule: `0 3 * * *` _(At minute 0 of hour 3)_
* `bin/update_nyt_best_seller_lists`
  * Description: _Bring in the entire history of all NYT best-seller lists._
  * Schedule: `30 3 * * *` _(At minute 30 of hour 3)_
* `bin/axis_reaper`
  * Description: _Monitor the Axis collection by looking for books that have been removed._
  * Schedule: `0 4 * * *` _(At minute 0 of hour 4)_
* `bin/opds_for_distributors_import_monitor`
  * Description: _Update the circulation manager server with new books from OPDS import collections that have authentication._
  * Schedule: `0 4 * * *` _(At minute 0 of hour 4)_
* `bin/overdrive_format_sweep`
  * Description: _Sweep through our Overdrive collections updating delivery mechanisms._
  * Schedule: `0 4 * * *` _(At minute 0 of hour 4)_
* `bin/bibliotheca_circulation_sweep`
  * Description: _Sweep through our Bibliotheca collections verifying circulation stats._
  * Schedule: `0 5 * * *` _(At minute 0 of hour 5)_
* `bin/opds_import_monitor`
  * Description: _Update the circulation manager server with new books from OPDS import collections._
  * Schedule: `0 5 * * *` _(At minute 0 of hour 5)_
* `bin/saml_monitor`
  * Description: _Refreshes SAML federated metadata. Please note that the monitor looks up for federations in `samlfederations` table. Currently, there is no way to configure SAML federations in the admin interface._
  * Schedule: `0 5 * * *` _(At minute 0 of hour 5)_
* `bin/opds2_import_monitor`
  * Description: _Update the circulation manager server with new books from OPDS 2.0 import collections._
  * Schedule: `30 5 * * *` _(At minute 30 of hour 5)_
* `bin/odl_import_monitor`
  * Description: _Update the circulation manager server with new books from ODL collections._
  * Schedule: `0 6 * * *` _(At minute 0 of hour 6)_
* `bin/update_lane_size`
  * Description: _Update the cached sizes of all lanes._
  * Schedule: `0 10 * * *` _(At minute 0 of hour 10)_
* `bin/metadata_upload_coverage`
  * Description: _Upload information to the metadata wrangler._
  * Schedule: `30 21 * * *` _(At the 30th minute of hour 21)_
* `bin/metadata_wrangler_collection_reaper`
  * Description: _Remove unlicensed items from the remote metadata wrangler Collection._
  * Schedule: `0 */22 * * *` _(At minute 0 of every 22nd hour)_
* `bin/work_classify_unchecked_subjects`
  * Description: _(Re)calculate the presentation of works associated with unchecked subjects._
  * Schedule: `30 22 * * *` _(At minute 30 of hour 22)_
* `bin/opds_entry_coverage`
  * Description: _Make sure all presentation-ready works have up-to-date OPDS entries._
  * Schedule: `40 22 * * *` _(At the 40th minute of hour 22)_
* `bin/rbdigital_collection_delta`
  * Description: _Make sure an RBDigital collection is up to date._
  * Schedule: `0 23 * * *` _(At minute 0 of hour 23)_
* `bin/rbdigital_initial_import`
  * Description: _Perform the initial population of an RBdigital collection with works from the RBdigital content server._
  * Schedule: `0 23 * * *` _(At minute 0 of hour 23)_
* `bin/marc_record_coverage`
  * Description: _Make sure all presentation-ready works have up-to-date MARC records._
  * Schedule: `40 23 * * *` _(At the 40th minute of hour 23)_

### Scripts that run less than once a day

* `bin/feedbooks_import_monitor`
  * Description: _Update the circulation manager server with new books from Feedbooks collections._
  * Schedule: `0 0 */7 * *` _(At minute 0 of hour 0 on every 7th day of the month)_
* `bin/proquest_import_monitor`
  * Description: _Import ProQuest OPDS 2.0 feeds into Circulation Manager._
  * Schedule: `0 7 * * 2,5` _(At minute 0 of hour 7 on Tuesdays and Fridays)_
* `bin/enki_reaper`
  * Description: _Monitor the Enki collection by looking for books with lost licenses._
  * Schedule: `0 0 1 * *` _(At minute 0 of hour 0 on the 1st day of the month)_
* `bin/opds_for_distributors_reaper_monitor`
  * Description: _Update the circulation manager server with to remove books that have been removed from OPDS for distributors collections._
  * Schedule: `0 0 2 * *` _(At minute 0 of hour 0 on the 2nd day of the month)_
* `bin/metadata_wrangler_auxiliary_metadata`
  * Description: _Monitor metadata requests from the Metadata Wrangler remote collection._
  * Schedule: `0 3 * * 3` _(At minute 0 of hour 3 on Wednesdays)_
* `bin/novelist_update`
  * Description: _Get all ISBNs for all collections in a library and send to NoveList._
  * Schedule: `0 0 * * 0` _(At minute 0 of hour 0 on Sundays)_

## Manually Executed Scripts