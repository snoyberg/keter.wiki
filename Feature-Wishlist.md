## Feature Requests and Suggestions

Discussed in more detail here:

https://github.com/snoyberg/keter/issues/67


### Memory usage

I have done some preliminary EKG integration but also I stumbled upon the following discussion:

https://groups.google.com/forum/#!topic/yesodweb/NI-BcSOyRVE

Basically, someone has implemented a Wai Subsite for getting garbage collection details from a running app and Michael has implemented the WaiSubsite integration which lets us embed that into any WAI app (no need for Snap via EKG).

### Request/Response//Traffic

http://demo.nginx.com/status.html

### Email notifications:

I want basic notifications for things like errors, daily statistics, etc.

### More Logfile Features:

I'm leaving this one vague because it's one of the easier issues to solve server side with existing tools.

There are ways to do some of these by using existing tools like (Monit, Munin, Supervisord). Either way it would be nice to have some of these features manageable from Keter (or at least some level of integration).


### Useful examples

I think we can have some example bundles which provide really useful functionality out of the box. Some ideas I've been playing with on my own servers are:

- `apt-cacher-ng` proxy. https://www.unix-ag.uni-kl.de/~bloch/acng/html/

apt-cacher-ng is a package manager proxy which can handle and several different environments including Debian, Arch Linux, Cygwin, among others.


### Test Suites

More comprehensive test suites.

### User Manuals

Use `pandoc` to transform README.md to man page.

e.g. `pandoc --standalone --to=man --output=doc/man/keter.1 README.md`


