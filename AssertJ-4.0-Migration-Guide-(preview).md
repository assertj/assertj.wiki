This document is meant to help you migrate your application to AssertJ 4.0.

> [!NOTE]  
> This is a preview draft of the migration guide. It will be completed when AssertJ 4.0.0 is released.

# Before You Start

## Upgrade to the Latest `3.x` Version

Before you start the upgrade, make sure to upgrade to the latest available `3.x` version. This will make sure that you are building against the most recent dependencies of that line.

Please take time to review any calls you might be making to deprecated methods as these will be removed in AssertJ 4.0.

## Review System Requirements

AssertJ 4.0 requires Java 17 or later.

AssertJ 4.0 can also be used with other JVM languages:

* With Groovy, where v5.0 or later must be used.
* With Kotlin, where v2.1 or later must be used.

## Review Deprecations from AssertJ 3.x

Classes and methods that were deprecated in AssertJ 3.x have been removed in this release. Please ensure that you aren’t calling deprecated methods before upgrading.

# Upgrade to AssertJ 4

Once you have reviewed the state of your project and its dependencies, upgrade to the latest maintenance release of AssertJ 4.0.