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
