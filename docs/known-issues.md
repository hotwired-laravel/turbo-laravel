---
extends: _layouts.docs
title: Known Issues
description: Known Issues
order: 13
---

# Known Issues

If you ever encounter an issue with the package, look here first for documented solutions.

## Fixing Laravel's Previous URL Issue

Turbo Frame visits hit your application just like regular visits, and by default Laravel keeps track of previously visited URLs for helpers like `url()->previous()`. This can be confusing, since you probably don't want to redirect users to the URL of the most recent Turbo Frame request. To avoid storing Turbo Frame visits as Laravel's previous URL, see the [issue](https://github.com/hotwired-laravel/turbo-laravel/issues/60#issuecomment-1123142591) where a solution was discussed.
