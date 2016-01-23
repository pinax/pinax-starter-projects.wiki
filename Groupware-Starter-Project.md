# Introduction

The Groupware Starter Project is should demonstrate how to use a host of different Pinax apps in a configuration around being able to create and join groups where the content from those apps are partitioned by the group.

In addition to group-only partitioning there could be some apps that have a global context.

# Features / Apps

* User to User Messaging via [pinax-messages](https://github.com/pinax/pinax-messages/)
* Blogs (partitioned per user per group) via [pinax-blog](https://github.com/pinax/pinax-blog/)
* Wikis (partitioned per group) via [pinax-wiki](https://github.com/pinax/pinax-wiki/)
* Pages (partitioned per group) via [pinax-pages](https://github.com/pinax/pinax-pages/)
* Documents (partitioned per group) via [pinax-documents](https://github.com/pinax/pinax-documents/)
* Announcements (partitioned per group) via [pinax-announcements](https://github.com/pinax/pinax-announcements/)
* Forums (partitioned per group) via [pinax-forums](https://github.com/pinax/pinax-forums/)
* Ratings (on forum threads and documents) via [pinax-ratings](https://github.com/pinax/pinax-ratings/)
* Likes (on forum posts) via [pinax-likes](https://github.com/pinax/pinax-likes/)
* Comments (on blog posts) via [pinax-comments](https://github.com/pinax/pinax-comments/)

# Milestones

## Milestone 1

**No Grouping / Group of One** - we need to do a lot of work on most of these apps without regard for how to solve group partitioning

In addition, I think the first milestone should focus on just a subset of the apps:

* User to User Messaging via [pinax-messages](https://github.com/pinax/pinax-messages/)
* Documents via [pinax-documents](https://github.com/pinax/pinax-documents/)
* Announcements via [pinax-announcements](https://github.com/pinax/pinax-announcements/)
* Blogs (per user) via [pinax-blog](https://github.com/pinax/pinax-blog/)
* Wikis via [pinax-wiki](https://github.com/pinax/pinax-wiki/)
* Pages via [pinax-pages](https://github.com/pinax/pinax-pages/)

## Milestone 2

Still no grouping but we add in a few more apps:

* Forums via [pinax-forums](https://github.com/pinax/pinax-forums/)
* Ratings (on forum threads and documents) via [pinax-ratings](https://github.com/pinax/pinax-ratings/)
* Likes (on forum posts) via [pinax-likes](https://github.com/pinax/pinax-likes/)
* Comments (on blog posts) via [pinax-comments](https://github.com/pinax/pinax-comments/)


## Milestone 3

Create a branch off of the single group starter project, and work on making various apps partitioned by group.
