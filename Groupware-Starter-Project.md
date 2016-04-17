# Introduction

The Groupware Starter Project is should demonstrate how to use a host of different Pinax apps in a configuration around being able to create and join groups where the content from those apps are partitioned by the group.

In addition to group-only partitioning there could be some apps that have a global context.

If you want to find out more about the Groupware Starter Project, please watch [this short video](https://www.youtube.com/watch?v=kjQCYkL-bhU) (starting at 6:43).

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

## Milestone 0

**Existing Projects**: There are a several existing projects that are useful harnesses for progressing different apps.

### Documents

The [Documents Starter Project](https://github.com/pinax/pinax-starter-projects/tree/documents) could motivate improvements in:

* Documents via [pinax-documents](https://github.com/pinax/pinax-documents/)
  * [x] [#8 Move post_save receiver to receivers.py](https://github.com/pinax/pinax-documents/issues/8)
  * [x] [#7 Add HookSets](https://github.com/pinax/pinax-documents/issues/7)
  * [x] [#6 Update all urls with the pinax prefix](https://github.com/pinax/pinax-documents/issues/6)
  * [x] [#5 Rewrite views as class based views](https://github.com/pinax/pinax-documents/issues/5)
  * [x] [#4 All templates should be under `pinax/documents/`](https://github.com/pinax/pinax-documents/issues/4)
  * [x] [#3 Implement document deletion](https://github.com/pinax/pinax-documents/issues/3)
  * [x] [#13 Implement folder deletion](https://github.com/pinax/pinax-documents/issues/13)
* Ratings (on documents) via [pinax-ratings](https://github.com/pinax/pinax-ratings/)
  * [ ] [#4 Display overall ratings as stars](https://github.com/pinax/pinax-ratings/issues/4)
  * [ ] [#7 Add Migrations](https://github.com/pinax/pinax-ratings/issues/7)
  * [x] [#22 Update against latest pinax-starter-app standards](https://github.com/pinax/pinax-ratings/issues/22)
  * [ ] [#23 Update and merge the one step voting widget PR](https://github.com/pinax/pinax-ratings/issues/23)
  * [ ] [#24 Add django-appconf for settings/configuration](https://github.com/pinax/pinax-ratings/issues/24)
  * [x] [#25 Rewrite view as a class based view](https://github.com/pinax/pinax-ratings/issues/25)
  * [ ] [#26 Add hookset to provide a hook for reformatting the data returned from the POST](https://github.com/pinax/pinax-ratings/issues/26)
  * [x] [#27 Update app for Django 1.9 compatiblity](https://github.com/pinax/pinax-ratings/issues/27)
  * [ ] [#28 Do the custom user model integration correctly](https://github.com/pinax/pinax-ratings/issues/28)
  * [ ] [#29 Refactor categories.py](https://github.com/pinax/pinax-ratings/issues/29)
  * [x] [#30 Refactor user_rating template tag](https://github.com/pinax/pinax-ratings/issues/30)
  * [x] [#31 Refactor overall_rating template tag](https://github.com/pinax/pinax-ratings/issues/31)
  * [ ] [#32 Pull out statics into an npm package](https://github.com/pinax/pinax-ratings/issues/32)
* Comments (on documents) via [pinax-comments](https://github.com/pinax/pinax-comments/)
  * [x] [#8 Update against latest pinax-starter-app](https://github.com/pinax/pinax-comments/issues/8)
  * [x] [#9 Rewrite views as class based views](https://github.com/pinax/pinax-comments/issues/9)
  * [x] [#10 Add migrations](https://github.com/pinax/pinax-comments/issues/10)
  * [x] [#11 Add django-conf for settings](https://github.com/pinax/pinax-comments/issues/11)
  * [x] [#12 Use DUA if available for login required](https://github.com/pinax/pinax-comments/issues/12)
  * [x] [#13 Drop authorization code for hooksets](https://github.com/pinax/pinax-comments/issues/13)
  * [x] [#14 Rewrite template tags to be assignment tags](https://github.com/pinax/pinax-comments/issues/14)

See the following issues in the starter project itself:

* [ ] [#18 Update documents starter project for outlined changes in `pinax-documents`](https://github.com/pinax/pinax-starter-projects/issues/18)
* [ ] [#19 Add ratings on documents](https://github.com/pinax/pinax-starter-projects/issues/19)
* [ ] [#20 Add commenting on documents](https://github.com/pinax/pinax-starter-projects/issues/20)

Some of the biggest work around Documents is the front-end of some great looking and functioning UI with templates that ideally get pushed back to [pinax-theme-bootstrap](http://github.com/pinax/pinax-theme-bootstrap).


### Wiki

The [Wiki Starter Project](https://github.com/pinax/pinax-starter-projects/tree/wiki) could motivate improvements in:

* Wikis via [pinax-wiki](https://github.com/pinax/pinax-wiki/)

This too is likely mostly improving the user experience through tidying up the UI and pushing templates back to PTB.


### Blog

The [Blog Starter Project](https://github.com/pinax/pinax-starter-projects/tree/blog) could motivate improvements in:

* Blogs (still focusing on single user) via [pinax-blog](https://github.com/pinax/pinax-blog/)

The current blog project is pretty useful for a single user blog where the author will just use the admin and has no need for commenting.  One thing that would be cool to add to the existing `blog` branch is some front-end admin for authoring and managing blog content without using the admin.

Then once that is done, branch, creating a `blog-multi-user` branch, and build out the ability to have multiple blogs on a single site partitioned by user/author.


## Milestone 1

**No Grouping / Group of One** - we need to do a lot of work on most of these apps without regard for how to solve group partitioning. In fact, this can be it's own starter project (it's own branch).  It can be branched from [`account`](https://github.com/pinax/pinax-starter-projects/tree/account) and named something like `community` with the idea that this site could be used to stand up a community based site for a club or organization to use.

The first milestone should focus on just a subset of the apps:

* User to User Messaging via [pinax-messages](https://github.com/pinax/pinax-messages/)
* Documents via [pinax-documents](https://github.com/pinax/pinax-documents/)
* Announcements via [pinax-announcements](https://github.com/pinax/pinax-announcements/)
* Blogs (per user) via [pinax-blog](https://github.com/pinax/pinax-blog/)
* Wikis via [pinax-wiki](https://github.com/pinax/pinax-wiki/)
* Pages via [pinax-pages](https://github.com/pinax/pinax-pages/)

## Milestone 2

We might just roll this into the `community` project from **Milestone 1** or branch and call it `community-plus` or something.  Not sure yet.

Still no grouping but we add in a few more apps:

* Forums via [pinax-forums](https://github.com/pinax/pinax-forums/)
* Ratings (on forum threads and documents) via [pinax-ratings](https://github.com/pinax/pinax-ratings/)
* Likes (on forum posts) via [pinax-likes](https://github.com/pinax/pinax-likes/)
* Comments (on blog posts) via [pinax-comments](https://github.com/pinax/pinax-comments/)


## Milestone 3

Create a branch off of the single group starter project, and work on making various apps partitioned by group.


