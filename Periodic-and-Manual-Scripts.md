# Periodic and Manual Server-side Scripts

## Overview

The SimplyE [Circulation Manager](https://github.com/NYPL-Simplified/circulation) manages data in two primary ways:

1. in response to real-time API requests, such as initiating a loan to a patron; and
1. by executing data management scripts, either periodically or manually, to do things like update bibliographic metadata across the entire system.

These dual approaches are supported by deploying the codebase twice, once as a web application and once as a job runner. The job runner does not respond to web requests, and is instead responsible for executing scripts via [`cron`](https://en.wikipedia.org/wiki/Cron).

### Script Scheduling

The timing of automated tasks is set in [`docker/services/simplified_crontab`](https://github.com/NYPL-Simplified/circulation/blob/develop/docker/services/simplified_crontab), in the Circulation Manager repository. If  `crontab` syntax is unfamiliar, the website [crontab.guru](https://crontab.guru) is helpful for decoding individual timing expressions.

Each script will, before beginning, look for any currently running instance of itself. If it is already active (likely still running from a previous cron job), the new script invocation will exit to avoid race conditions. The script will run again at the next scheduled time, as long as no copies of it are already running.

### How Scripts Execute

The executable lines in the crontab file all reference a Bash shell script, [`core/bin/run`](https://github.com/NYPL-Simplified/server_core/blob/develop/bin/run), passing it the name of a Python script (mostly found in the Circulation Manager's [`bin/`](https://github.com/NYPL-Simplified/circulation/tree/develop/bin) directory) as an argument.

The `core/bin/run` script is responsible for three things for each script it kicks off:

1. Making sure that two copies of the same script don't run at the same time
2. Setting up a log file for the script, in the `/var/log/simplified` directory
3. Passing any additional command line parameters to the script as arguments

The Python scripts in the `bin/` directory are themselves typically quite compact, and mostly serve as hooks for the various Monitor subclasses discussed below. Take for example the [`axis_monitor`](https://github.com/NYPL-Simplified/circulation/blob/develop/bin/axis_monitor) script:

```Python
#!/usr/bin/env python
"""Monitor the Axis 360 collection by asking about recently changed books."""
import os
import sys

bin_dir = os.path.split(__file__)[0]
package_dir = os.path.join(bin_dir, "..")
sys.path.append(os.path.abspath(package_dir))

from core.scripts import RunCollectionMonitorScript
from api.axis import Axis360CirculationMonitor

RunCollectionMonitorScript(Axis360CirculationMonitor).run()
```

Like many of the scripts in `bin/`, it simply imports a particular Monitor and passes it to one of the execution functions in [`core.scripts`](https://github.com/NYPL-Simplified/server_core/blob/develop/scripts.py), such as `RunCollectionMonitorScript`, which contain execution logic specific to the type of Monitor being run.

#### Inter-Script Communication

SimplyE scripts do not communicate with each other directly at run-time. However, there are tables in the database which are used to track items that scripts should address on their next run. The presence or absence of a record in one of these tables indicates that a related object should be reviewed or refreshed:

* `coveragerecords` - tracks `Identifier` records which need attention
* `workcoveragerecords` - tracks `Work` records which need attention

Some SimplyE data management depends on a cascade of steps executed by consecutive runs of different scripts, each of which checks these tables for relevant records. For example, a Collection Monitor might obtain new metadata for a work, indicating that its classifications have changed. The Collection Monitor script won't do the reclassification itself, but it will delete the work's record in `workcoveragerecords`, so that when the `work_classification` script next runs it will notice the lack of a work coverage record, and re-classify the work.

### Types of Script

The majority of SimplyE's automated scripts fall into one (or more) of a few categories of common behavior. Base classes that define shared functionality across similar scripts can be found in the [`core.monitor`](https://github.com/NYPL-Simplified/server_core/blob/develop/monitor.py) module.

#### Collection Monitors

Collection Monitors are scripts which synchronize data related to one or more `Collection` records. Each collection in the set is processed separately, and the works within that collection may all be checked, or only checked if they require specific attention.

#### Timeline Monitors

Timeline Monitor scripts (which are all also Collection Monitors, via multiple inheritance) are responsible for sychronizing data which changed during a specified window of time. While implementation details differ (because external APIs each represent event streams differently), each Timeline Monitor pulls in data from the time between its last run and the present. It then starts with the oldest data and iterates forward chronologically, so that in the event of a crash the timeline is maintained.

#### Sweep Monitors

Sweep Monitors are specialized Collection Monitors which audit and potentially update every item in a Collection (or in some cases an entire database table). In contrast to tasks which look for records marked for attention, these are checks which must be run on every record periodically. For example, the 

#### Reapers

Reaper scripts remove or update records which have become incorrect due to passive expiration. Take as an example an ebook for which we have licensed a total of 10 checkouts. Each checkout by a patron creates an API call to the distributor that reduces the total available checkouts by 1. Knowing when we have hit zero remaining checkouts is important, but that event is not published in an event stream as metadata updates are. To make sure we correctly represent the current number of checkouts available for each item, a reaper script periodically audits the license usage for each work and adjusts the database accordingly.

Other uses for reaper scripts are to remove works we no longer have rights to loan, delete old or invalid cached versions of OPDS feeds, delete unused credentials for removed system integrations, etc.

_Note: Some reaper scripts are specialized `SweepMonitor` classes, such as `api.axis.AxisCollectionReaper`, while others are derived from the `ReaperMonitor` class, such as `CredentialReaper`._

## Periodic / Automated Scripts, by Frequency

### Scripts that run multiple times per hour

#### `cache_opds_blocks`

**Description:**  _Refresh the top-level OPDS groups._

**Schedule:** `*/5 * * * *` _(Every 5th minute)_

**Notes:**

* Many parts of SimplyE are represented in transit by Open Publication Distribution System ([OPDS](https://en.wikipedia.org/wiki/Open_Publication_Distribution_System)) feeds. These are XML documents which describe different ways of aggregating and associating publications. For instance, an OPDS document might list all books in a catalog by a single author.
* Because they can represent arbitrary sets of publications aggregated along many different axes, feed documents can be inefficient to produce in real-time during a web request.
* This script is responsible for periodically generating OPDS documents for all grouped feeds (lanes with sub-lanes), across SimplyE, and making sure those documents are stored in the back end database as [`CachedFeed`](https://github.com/NYPL-Simplified/Simplified/wiki/CommonDataModel#cachedfeed) records.

--------------------------------

#### `search_index_refresh`

**Description:**  _Re-index any Works whose entries in the search index have become out of date._

**Schedule:** `*/6 * * * *` _(Every 6th minute)_

**Notes:**

* Searches in SimplyE are supported by [Elasticsearch](https://www.elastic.co/elasticsearch/), an open-source indexing and search server which runs alongside the Circulation Manager.
* We index works on a number of axes, including age and genre classification, membership in custom lists, and availability. A number of events can cause an entry in those indexes to become out of date, such as a patron checking out the last available copy of a work or a vendor updating the spelling of a work's title.
* When a work needs to be re-indexed, the script which notices that will flag the work for re-indexing by deleting the entry in the `workcoveragerecords` table for that work which has `update-search-index` as its `operation` field.
* This script looks for works with no current record in `workcoveragerecords` for the `update-search-index` operation, re-indexes those works, and adds new success records to `workcoveragerecords` for those works.
* The script runs very frequently, but it is worth noting that it is not efficient to refresh search indexes in real time, which is why we batch these updates via a periodic script.

--------------------------------

#### `metadata_wrangler_collection_registrar`

**Description:** _Gather information from the metadata wrangler. This script should be invoked as metadata_wrangler_collection_registrar. metadata_wrangler_collection_sync is a deprecated name for the same script._

**Schedule:** `*/10 * * * *` _(Every 10th minute)_

**Notes:**
  * Because the Metadata Wrangler is currently deprecated, scripts related to it run perform no work.

--------------------------------

#### `axis_monitor`

**Description:** _Monitor the Axis 360 collection by asking about recently changed books._

**Schedule:** `*/15 * * * *` _(Every 15th minute)_

**Notes:**

* A Collection Monitor / Timeline Monitor script responsible for querying the Baker & Taylor [Axis360](https://www.baker-taylor.com/axis360.cfm) API for works which have had their bibliographic metadata updated since the last time the script ran.
* We pass the Axis360 API a date in the past (the script determines this based on the last time it ran), and receive a set of all works with changes from that date to the present.
* While the data we receive resembles an event stream, it does consolidate multiple change events in the requested time window such that we receive a single record per work, representing the most current metadata.

--------------------------------

#### `bibliotheca_monitor`

**Description:** _Monitor the Bibliotheca collections by asking about recently changed events._

**Schedule:** `*/15 * * * *` _(Every 15th minute)_

**Notes:**

* A Collection Monitor / Timeline Monitor script responsible for querying the Bibliotheca API for metadata change events relevant to works from that distributor.
* In contrast to the Axis360 API for change events, the Bibliotheca API serves an unconsolidated event stream for all events between supplied start and end dates.
* A notable limitation of the Bibliotheca API is that it will only return the first 100 events for a given slice of time, and does not indicate if that limit overflows. Consequently we ask for five minute slices, iterating backwards to reach the last time the script can account for.
* Once we reach the end time of a previous successful run, the script iterates forward through the stored event stream, replaying changes in chronological order onto our records.
* Because the event stream may silently overflow, we do not rely on this script alone to update Bibliotheca metadata--several other scripts cover similar operations, to keep our metadata in sync with Bibliotheca's.

--------------------------------

#### `odilo_monitor_recent`

**Description:** _Updates an Odilo collection._
**Schedule:** `*/15 * * * *` _(Every 15th minute)_
**Notes:**
	* Currently investigating to determine if Odilo collections should be supported going forward.

--------------------------------

#### `overdrive_monitor_recent`

**Description:** _Monitor the Overdrive collections by going through the recently changed list._
**Schedule:** `*/15 * * * *` _(Every 15th minute)_
**Notes:**
  * A Collection Monitor / Timeline Monitor script responsible for querying the Overdrive API for updates to bibliographic metadata.
  * The Overdrive API allows you to specify a time delta backwards from the present, and in response gives you a list of all Overdrive identifiers that have changed during that period. Once we obtain that list, we separately query for the metadata of those works, to find updates to apply to our records.

--------------------------------

#### `overdrive_reaper`

**Description:** _Monitor the Overdrive collections by looking for books with lost licenses._

**Schedule:** `*/15 * * * *` _(Every 15th minute)_

**Notes:**


### Scripts that run multiple times per day

--------------------------------

#### `metadata_wrangler_collection_updates`

**Description:** _Monitor bibliographic updates to the Metadata Wrangler remote collection._

**Schedule:** `*/59 * * * *` _(Every 59th minute)_

**Notes:**

* Because the Metadata Wrangler is currently deprecated, scripts related to it run perform no work.

--------------------------------

#### `work_classification`

**Description:** _Re-classify any Works that need it._

**Schedule:** `0 */3 * * *` _(At minute 0, every 3rd hour)_

--------------------------------

#### `work_presentation_editions`

**Description:** _Re-generate presentation editions of any Works that need it._

**Schedule:** `0 */3 * * *` _(At minute 0, every 3rd hour)_

--------------------------------

#### `rbdigital_availability_monitor`

**Description:** _Monitor the RBdigital collections by going through the availability endpoint result list. Update RBDigital Licensepools to have either 0 or 1 available copies, based on availability flag returned from RBDigital._

**Schedule:** `0 */4 * * *` _(At minute 0, every 4th hour)_

--------------------------------

#### `bibliotheca_purchase_monitor`

**Description:** _Ask the Bibliotheca API about license purchases, potentially purchases that happened many years in the past._

**Schedule:** `0 */5 * * *` _(At minute 0, every 5th hour)_

--------------------------------

#### `enki_import`

**Description:** _monitor the Enki collection by asking about recently changed books._

**Schedule:** `0 */6 * * *` _(At minute 0, every 6th hour)_

--------------------------------

#### `shared_odl_import_monitor`

**Description:** _Update the circulation manager server with new books from shared ODL collections._

**Schedule:** `5 */6 * * *` _(At minute 5, every 6th hour)_

--------------------------------

#### `odl_hold_reaper`

**Description:** _Check for ODL holds that have expired and delete them._

**Schedule:** `0 */8 * * *` _(At minute 0, every 8th hour)_


### Scripts that run once a day

#### `update_custom_list_size`

**Description:** _Update the cached sizes of all custom lists._

**Schedule:** `0 0 * * *` _(At minute 0 of hour 0)_

--------------------------------

#### `search_index_clear`

**Description:** _Mark all Works as having out-of-date search index entries.This guarantees that the search index is periodically rebuilt from scratch, providing automatic recovery from bugs and major metadata changes._

**Schedule:** `10 0 * * *` _(At minute 10 of hour 0)_

--------------------------------

#### `cache_marc_files`

**Description:** _Refresh and store the MARC files for lanes._

**Schedule:** `0 1 * * *` _(At minute 0 of hour 1)_

--------------------------------

#### `database_reaper`

**Description:** _Remove miscellaneous expired things (Credentials, CachedFeeds, Loans, etc.) from the database._

**Schedule:** `0 2 * * *` _(At minute 0 of hour 2)_

--------------------------------

#### `overdrive_new_titles`

**Description:** _Look for new titles added to Overdrive collections which slipped through the cracks._

**Schedule:** `0 3 * * *` _(At minute 0 of hour 3)_

--------------------------------

#### `update_nyt_best_seller_lists`

**Description:** _Bring in the entire history of all NYT best-seller lists._

**Schedule:** `30 3 * * *` _(At minute 30 of hour 3)_

--------------------------------

#### `axis_reaper`

**Description:** _Monitor the Axis collection by looking for books that have been removed._

**Schedule:** `0 4 * * *` _(At minute 0 of hour 4)_

#### `opds_for_distributors_import_monitor`

**Description:** _Update the circulation manager server with new books from OPDS import collections that have authentication._

**Schedule:** `0 4 * * *` _(At minute 0 of hour 4)_

--------------------------------

#### `overdrive_format_sweep`

**Description:** _Sweep through our Overdrive collections updating delivery mechanisms._

**Schedule:** `0 4 * * *` _(At minute 0 of hour 4)_

--------------------------------

#### `bibliotheca_circulation_sweep`

**Description:** _Sweep through our Bibliotheca collections verifying circulation stats._

**Schedule:** `0 5 * * *` _(At minute 0 of hour 5)_

--------------------------------

#### `opds_import_monitor`

**Description:** _Update the circulation manager server with new books from OPDS import collections._

**Schedule:** `0 5 * * *` _(At minute 0 of hour 5)_

--------------------------------

#### `saml_monitor`

**Description:** _Refreshes SAML federated metadata. Please note that the monitor looks up for federations in `samlfederations` table. Currently, there is no way to configure SAML federations in the admin interface._

**Schedule:** `0 5 * * *` _(At minute 0 of hour 5)_

--------------------------------

#### `opds2_import_monitor`

**Description:** _Update the circulation manager server with new books from OPDS 2.0 import collections._

**Schedule:** `30 5 * * *` _(At minute 30 of hour 5)_

--------------------------------

#### `odl_import_monitor`

**Description:** _Update the circulation manager server with new books from ODL collections._

**Schedule:** `0 6 * * *` _(At minute 0 of hour 6)_

--------------------------------

#### `update_lane_size`

**Description:** _Update the cached sizes of all lanes._

**Schedule:** `0 10 * * *` _(At minute 0 of hour 10)_

--------------------------------

#### `metadata_upload_coverage`

**Description:** _Upload information to the metadata wrangler._

**Schedule:** `30 21 * * *` _(At the 30th minute of hour 21)_

**Notes:**

* Because the Metadata Wrangler is currently deprecated, scripts related to it run perform no work.

--------------------------------

#### `metadata_wrangler_collection_reaper`

**Description:** _Remove unlicensed items from the remote metadata wrangler Collection._

**Schedule:** `0 */22 * * *` _(At minute 0 of every 22nd hour)_

**Notes:**

* Because the Metadata Wrangler is currently deprecated, scripts related to it run perform no work.

--------------------------------

#### `work_classify_unchecked_subjects`

**Description:** _(Re)calculate the presentation of works associated with unchecked subjects._

**Schedule:** `30 22 * * *` _(At minute 30 of hour 22)_

--------------------------------

#### `opds_entry_coverage`

**Description:** _Make sure all presentation-ready works have up-to-date OPDS entries._

**Schedule:** `40 22 * * *` _(At the 40th minute of hour 22)_

--------------------------------

#### `rbdigital_collection_delta`

**Description:** _Make sure an RBDigital collection is up to date._

**Schedule:** `0 23 * * *` _(At minute 0 of hour 23)_

--------------------------------

#### `rbdigital_initial_import`

**Description:** _Perform the initial population of an RBdigital collection with works from the RBdigital content server._

**Schedule:** `0 23 * * *` _(At minute 0 of hour 23)_

--------------------------------

#### `marc_record_coverage`

**Description:** _Make sure all presentation-ready works have up-to-date MARC records._

**Schedule:** `40 23 * * *` _(At the 40th minute of hour 23)_

### Scripts that run less than once a day

#### `feedbooks_import_monitor`

**Description:** _Update the circulation manager server with new books from Feedbooks collections._

**Schedule:** `0 0 */7 * *` _(At minute 0 of hour 0 on every 7th day of the month)_

--------------------------------

#### `proquest_import_monitor`

**Description:** _Import ProQuest OPDS 2.0 feeds into Circulation Manager._

**Schedule:** `0 7 * * 2,5` _(At minute 0 of hour 7 on Tuesdays and Fridays)_

--------------------------------

#### `enki_reaper`

**Description:** _Monitor the Enki collection by looking for books with lost licenses._

**Schedule:** `0 0 1 * *` _(At minute 0 of hour 0 on the 1st day of the month)_

--------------------------------

#### `opds_for_distributors_reaper_monitor`

**Description:** _Update the circulation manager server with to remove books that have been removed from OPDS for distributors collections._

**Schedule:** `0 0 2 * *` _(At minute 0 of hour 0 on the 2nd day of the month)_

--------------------------------

#### `metadata_wrangler_auxiliary_metadata`

**Description:** _Monitor metadata requests from the Metadata Wrangler remote collection._

**Schedule:** `0 3 * * 3` _(At minute 0 of hour 3 on Wednesdays)_

**Notes:**

* Because the Metadata Wrangler is currently deprecated, scripts related to it run perform no work.

--------------------------------

#### `novelist_update`

**Description:** _Get all ISBNs for all collections in a library and send to NoveList._

**Schedule:** `0 0 * * 0` _(At minute 0 of hour 0 on Sundays)_

## Manually Executed Scripts