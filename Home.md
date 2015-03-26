Welcome to the webcrawlTest wiki!

Topic: decentralized infrastructure - centralized content ?
or How dependent is the content of the Internet on Hypergiants.

In order to tackle this question, we first need to find a dataset which lets us perform research towards this end. In other words, your first task is the following:
 - get a list of popular websites/domains (we can probably start with the Top1K or Top 1M from alexa.com)
 - build a framework that measures the following when accessing these websites:
  - finding all directly linked pages on the same domain
  - download all the pages that were found
  - remember the timing of all connections that were initiated for the webpages, including
   - hostnames, DNS CNAME chains, IP addresses,  starttime, stoptime, transfered bytes, number of elements per server, protocol type (HTTP/HTTPS), HTTP redirections
  - save all the gathered data to files/database for analysis


Goal of project
TO DO list
Usage :How to build code
what is expected output

