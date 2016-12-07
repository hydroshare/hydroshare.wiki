# UI Testing Notes

Notes from December 2016 HydroShare call.

See Mark Lavin's DjangoCon 2015 talk: https://www.youtube.com/watch?v=5AWuT5hEgRA
* https://github.com/mlavin/fileapi
* Amazing ^^ breaks features out into digestible chunks by commit

See Current UI testing PR: https://github.com/hydroshare/hydroshare/pull/1614

## Why test?
* You can catch bugs you wouldn't have caught while you're coding
* You make sure that bugs are not reintroduced
* Almost like writing documentation
* More confident refactoring
* You write better code because you're writing tests
 * EG writing unit tests. You write more testable reusable units.

## QUnit 
* From the JQuery project.
* Unit testing (like Django unit tests) for Javascript
* Unit tests!
 * They're like Django unit tests (not BDD etc.)
 * AssertEquals, AssertNotEqual
* Tests written in Javascript
* hydroshare.org/tests added in the PR (will be protected or only avail on dev/staging)
* https://github.com/hydroshare/hydroshare/blob/develop/theme/static/js/hs_resource_table.js#L502
* https://github.com/hydroshare/hydroshare/pull/1614/files#diff-b625538fccb465210426672ef9af2a3bR1
* https://github.com/hydroshare/hydroshare/pull/1614/files#diff-3843761ef012bc04facd47aae925afcbR1
* https://github.com/hydroshare/hydroshare/pull/1614/files#diff-da2070a7b0efa6de1002761a4dba7b26R507
 * ^^ required code improvement.

### Test events
* sinon.js
* Haven't added this in yet into HS.
* Spies -- has a method been called?
 * eg assert(function.calledOnce)
 * eg on event X does this callback get called?
* Mocking features

### Tests DOM changes 
* Call a JS function --- "Does DOM element X exist?"
* This can happen on QUnit "fixtures"
* eg. you setup JS in the DOM to be tested. either in HTML or in JS setup/teardown equiv

### Tests to business logic / help style functions
* EG. Formatting bytes into X MB, Y GB.

### Summary
* Issues: creating context
* CAN be run via Selenium... but it's kind of a hack & doesn't give good error reports
* For examples see:
* https://www.smashingmagazine.com/2012/06/introduction-to-javascript-unit-testing/

## Selenium --
* Browser based integration / functional tests
* Runnable via Django test runner. Uses the livestatic server test case.
* Written in Python
* Uses the PhantomJS headless WebKit browser (WebKit = Safari, forks for Chrome & Opera)
* Load a page --- Does "is DOM element X viewable in a browser?"
 * eg. https://github.com/hydroshare/hydroshare/issues/1061
 * OR, the Login link in HS is no longer 
 * The Profile link was not viewable on profile pages
* Fill in forms, click around,
 * --- Wait, you can't see the form? Then Selenium can't fill it in.
 * --- Make sure you can SEE error messages.
* Issues:
 * Fragile tests (EG front-end dev could change CSS selectors)
 * Creating context
 * Tests can be slow (waiting for timeouts, redirects, API calls, etc.)
 * Will miss cross-browser issues

## QA Plans:
* Pre-deploy checklist https://docs.google.com/document/d/1iHySO-5Kpfp1sBgixWj-Hv0yFy95WUVPvsmg2JmURaU/edit
* Caktus' template
* Someone related to the project but not on the dev team
* Cross browser testing.
* More than "visible" eg is it a readable color combination?
* Test new features for sure
* Add new features to test plan along with the PR
* Add carry over the test plan release-to-release

## Summary:
* QUnit: 
 * Django-like unit tests in JS.
 * Encourages writing better JS in general
 * Test events, dom changes, business logic / helper functions
 * Not great reporting in CI, creating context
* Selenium: Tests for what a user SEES / can do / can click / interactions
 * Allows tests for visibility
 * Fragile tests, misses cross-browser issues.
* QA
 * Human eyes.
 * Cross device / browser