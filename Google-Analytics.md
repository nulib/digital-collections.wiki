Notes related to Google Analytics and Google Tag Manager.
### Googlebot
We need to test against the Googlebot in Browserstack to verify that pages are getting picked up.  

Google uses Chrome version #41 (at time of this writing - 2019-05-09) to crawl pages, which initially was returning no content for the Digital Collections application, due to ES6/7 polyfills not being applied.  

The issue [has been resolved](https://github.com/nulib/next-gen-front-end-react/pull/394), and Google is able to crawl [Digital Collections](https://dc.library.northwestern.edu/).