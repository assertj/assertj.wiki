This document is meant to help you migrate your application to AssertJ 4.0, specifically for the modules:

* AssertJ Core
* AssertJ Guava

> [!NOTE]  
> This is a preview draft of the migration guide. It will be completed when AssertJ 4.0.0 is released.

# Before You Start

## Upgrade to the Latest `3.x` Version

Before you start the upgrade, make sure to upgrade to the latest available `3.x` version.

Please take time to review any calls you might be making to deprecated methods, as these will be removed in version 4.0.

## Review System Requirements

AssertJ 4.0 requires Java 17 or later, and can also be used with other JVM languages:

* With Groovy v5.0 or later
* With Kotlin v2.1 or later

## Review Deprecations from AssertJ 3.x

Classes and methods that were deprecated in AssertJ 3.x have been removed in this release. Please ensure that you aren’t calling deprecated methods before upgrading.

# Upgrade to AssertJ 4

Once you have reviewed the state of your project, upgrade to the latest maintenance release of AssertJ 4.0.

## Deprecated APIs

The following APIs have been deprecated:

*

## Removed APIs

The following APIs were deprecated in version 3.x and have been removed in version 4.0:

* 