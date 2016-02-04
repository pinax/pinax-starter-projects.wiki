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


# Existing Starter Projects

It might be even easier to start work on existing starter projects prior to even Milestone 1.


## Documents

The [Documents Starter Project](https://github.com/pinax/pinax-starter-projects/tree/documents) could motivate improvements in:

* Documents via [pinax-documents](https://github.com/pinax/pinax-documents/)
* Ratings (on documents) via [pinax-ratings](https://github.com/pinax/pinax-ratings/)

Some of the biggest work around Documents is the front-end of some great looking and functioning UI with templates that ideally get pushed back to [pinax-theme-bootstrap](http://github.com/pinax/pinax-theme-bootstrap).


## Wiki

The [Wiki Starter Project](https://github.com/pinax/pinax-starter-projects/tree/wiki) could motivate improvements in:

* Wikis via [pinax-wiki](https://github.com/pinax/pinax-wiki/)

This too is likely mostly improving the user experience through tidying up the UI and pushing templates back to PTB.


## Blog

The [Blog Starter Project](https://github.com/pinax/pinax-starter-projects/tree/blog) could motivate improvements in:

* Blogs (still focusing on single user) via [pinax-blog](https://github.com/pinax/pinax-blog/)
* Comments (on blog posts) via [pinax-comments](https://github.com/pinax/pinax-comments/)

The current blog project is pretty useful for a single user blog where the author will just use the admin and has no need for commenting.  One thing that would be cool to add to the existing `blog` branch is some front-end admin for authoring and managing blog content without using the admin.

Then once that is done, branch, creating a `blog-multi-user` branch, and build out the ability to have multiple blogs on a single site partitioned by user/author.

I am not sure where the best place to integrate comments as I find it useful to have a blog without comments, not to mention there is the whole issue of solving authentication with comments and you typically want to have people be able to comment without having to establish identity on your site first, but `pinax-comments` really is designed for a more trusted environment.  So the question is, do we add features to `pinax-comments` to support a commenting environment like a public blog, or implement `pinax-comments` on some other content model in another starter project.


