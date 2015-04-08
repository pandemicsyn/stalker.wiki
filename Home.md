Welcome to the stalker wiki! A collection of information about the Stalker monitoring system.

### Current State

Stalker is in the middle of a rewrite. The [initial version](http://github.com/pandemicsyn/stalker/tree/lastgen) was written in python and depended on MongoDB. The first step of the rewrite is [a line by line port](https://github.com/pandemicsyn/stalker/commit/3798b72ae570c36c68ffbbda56a087bd82294c00) of the backed services (stalker-runner/stalker-manager) to Go. This also includes transitioning from Mongo to [RethinkDB](http://rethinkdb.com), as well as a unification of the backend services into a single binary called "stalkerd".

### Design Notes

### Install/Deployment docs
