# Author

Ian Ibbotson (@ianibbo/ian.ibbotson@semweb.co)

# Purpose

This page is an attempt to explain the overall architecture of the alert-hub software. Our aim is to be detailed, but logically structured so that you can jump to the specific section you need, and find enough detail to be able to understand the code and it's place in the overall architecture.

# Overview

The alert hub is a loosely coupled system which currently consists of two high level services: feedFetcher and CAPAggregator. feedFetcher is responsible for polling external sources such as (But not limited to) RSS and ATOM feeds. feedFetcher announces new entries in those feeds using RabbitMQ topics and it's work is done. CAPAggregator listens to those topics, validates the new entries, and then if the entry is valid CAP, attempts to match the alert against it's database/high speed spatial index of alert subscriptions. Matching subscriptions are announced on a different topic and a number of subscribers perform different publication actions on a match.

# Core kernel / system components

## RabbitMQ

The AlertHub broadly belongs to a class of application called message oriented middleware. Currently, AlertHub uses RabbitMQ as it's messaging substrate. Extensive use is made of Rabbit Topics, Queues and delivery semantics. It is not unreasonable to consider how the hub might be based on an event log implementation such as Kafka, but our currently chosen implementation is Rabbit. There is experimental work to configure Kafka as a target for the publication subsystem - so that on a matching alert an event stream is maintained. In the future, we expect Kafka/Rabbit to work as different implementations of the abstract messaging substrate for the Hub overall, with both feedFetcher and CAPAggregator able to both emit and consume messages using either service.

## PostgreSQL

AlertHub needs a source of truth for alert sources, subscriptions and tracking the state of alert sources and individual alert entries. That source of truth is PostgreSQL. The two primary components each have their own postgres database. The database names differ between production, test and development - capcollatordev, capcollatorprod, feedfacade, feedfacadedev.

### capcollator[dev|prod] database structure

The CAPCollator database consists of the following tables

* cc_role - auth roles
* cc_setting - application settings / configuration
* cc_sub - subscriptions - one row per loaded subscription
* cc_user - Users
* cc_user_role - User/Role link table
* cc_web_hook - Web hooks registered - 1:M with cc_sub - one cc_sub has many cc_web_hook

### feedfacade[dev] database structure

* entry - an occurrence of an entry in a source feed - could be an alert, or could be a plain old ATOM or RSS entry
* feed_event_log - A log of problems or other events with a log
* feed_issue - an log of issues which keeps count - one row with a counter - EG we fail to connect - there is a connect-failed issue, this gets incremented every time we encounter the issue - there will be an event_log for each occurrence, feed_issue is a more human readable way to spot frequently occurring problems in a feed.
* feed_topic - Feeds can have topics, 1 feed has many feed_topic
* ff_role - User/Auth roles
* ff_setting - Configuration settings
* ff_user - Users
* ff_user_role - User/Role link table
* ff_pending_request - Not currently in use - pubsubhubub pending requests
* source_feed - One row per source
* source_feed_stats - Information about the number of failures, successes and entries harvested on each attempt. The basis of the histogram in the ff app.
* source_tag - Tags added to the source.
* subscription - Pubsubhubub subscriptions - not to be confused with CAP subscriptions
* subscription_entry - as above
* tag - A tag - one tag can appear against many source feeds
* topic - A topic - one topic can appear against many source feeds

## ElasticSearch

AlertHub needs to be able to quickly locate subscriptions by searching for subscriptions who's alert area overlap with the polygon provided in an alert. ElasticSearch provides a way to do this which follows the CQRS pattern - this means we can perform (and scale out) our spatial matching in isolation from the source of truth which is postgres. Essentially, Postgres is the write store for AlertHub, and ElasticSearch is the read store. In processing, we also maintain an ES index of actual alerts, this is not extensively used at the moment, but is  capable of supporting fully dynamic RSS feeds of alerts.

## Docker

Not specifically a component - but AlertHub deployments are managed by docker and docker swarm and some of the design decisions are made specifically to ease the way Docker expects services to fail-fast and be restarted by the control plane rather than have the app retry itself.

# Use cases

## FeedFacade 

FeedFacade sourcecode can be found here: https://github.com/SemwebServices/PubSubHubBubFacade

### Application startup

FeedFacade is a SpringBoot2 application created using the Grails 4.0.1 framework. At startup the application will connect with RabbitMQ and PostgreSQL. If it is unable, startup fails. If connections are made, the application performs a check to synchronise it's domain class definitions (See https://github.com/SemwebServices/PubSubHubBubFacade/tree/master/feedFacade/grails-app/domain/feedfacade) with those in the application. Any changes needed are automatically applied. This means FeedFacade is a self-upgrading application, and a site wishing to upgrade will simply run a new version against an existing (or clean) database. N.B. Sites wishing to do blue/green deployments would normally copy the database and set up new credentials for the new version.

### loading the initial set of source feeds

After successful startup and connecting with the database and rabbit, feedFacade performs a number of checks, most importantly, loading the known list of source feeds. This process is triggered by 
this [line in the app bootstrap file](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/init/feedfacade/BootStrap.groovy#L21). this invokes the feedFacade [SourceListService](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/services/feedfacade/SourceListService.groovy) which is responsible for loading a list of sources and populating the PostgreSQL database tables. The call to setUpSources can be repeated and on each repeated run, any newly defined sources in the target URL will be added to the database, and any changes to existing feeds will be added. Feeds are never removed however. When new feeds are added, they are added in a disabled state - IE when the system starts, it has a list of feeds which are defined (By the default list of sources), but not active.

### Activating sources

In order to start polling feeds a user will need to log on to the feedFacade console and click the "toggle" link under the "Enabled" column of the Alert Sources page OR use the Admin -> Enable All (operating) link which will enable all operating feeds. Activating a source does very little aside from updating the database to mark a feed as enabled.

### Polling feeds

A grails timer task [FeedCheckerJob](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/jobs/feedfacade/FeedCheckerJob.groovy) is configured to run every 30 seconds. This job simply requests that the feedCheckerService does it's work via the call   [feedCheckerService.triggerFeedCheck()](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/services/feedfacade/FeedCheckerService.groovy). This call is the workhorse of feedFacade. It is made more complex because it is designed to work in a cluster, and therefore needs to be aware that in the time between identifying a list of candidate feeds that need checking [Currently line 113](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/services/feedfacade/FeedCheckerService.groovy#L113) and starting to process that entry [see line 201](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/services/feedfacade/FeedCheckerService.groovy#L201) another running process may have grabbed that job.

feedCheckerService keeps looking for the next feed that needs processing and issuing an attempt to process that feed until there are none left to process. If another process has grabbed the feed to process it, the service will move on to the next feed needing attention, or exit, going back to sleep. In this way, a cluster of feedFacade instances will nibble at the queue of pending feeds to check until all have been processed. Each instance will wake up every 30 seconds and scan for new feeds needing checking. Currently, a single feedFacade on an M4Large instance (8g memory, 2cores) easily copes with 300 source feeds - initial checking when all activated can take a while, but once settled the system performs well.

If feedCheckerService [ChecksAFeed](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/services/feedfacade/FeedCheckerService.groovy#L457) and discovers that there [are new entries](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/services/feedfacade/FeedCheckerService.groovy#L558) it will call the [newEventService](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/services/feedfacade/FeedCheckerService.groovy#L292) to handle the processing of a new entry. If there were [problems processing the feed](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/services/feedfacade/FeedCheckerService.groovy#L316) then the relevant error is trapped and reported.

#### New Entries detected

When a new entry is detected as above, [newEventService](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/services/feedfacade/NewEventService.groovy) is called to process the entry. New event service essentially just [publishes an event](https://github.com/SemwebServices/PubSubHubBubFacade/blob/master/feedFacade/grails-app/services/feedfacade/NewEventService.groovy#L67) to the RabbitMQ "CAPExchange" with the routing key [ATOM|RSS|Other]-SourceID and a number of other headers that consumers can use to select and filter the event. N.B. at this stage, we only know that there is a new Entry on a source, not what kind of entry it is - Sometimes we see ordinary ATOM or RSS messages that are not CAP events, all source feed entries are equal at this stage. 

FeedFacade has done it's work at this stage - it's detected a new entry in a source feed (With some duplicate checking and other handy features) and emitted an event that lets downstream services know that we have detected an event. We have essentially turned an external Poll or Pull based feed into an internal push based event stream.

## CAPCollator activities

### CAP Collator - loading the list of subscritions

### CAPCollator - watching CAPExchange for new feed Entries and detecting new CAP Events

### CAPCollator - processing new CAPEvents

### CAPCollator - processing subscription matches

### CAPCollator - publishing to S3
