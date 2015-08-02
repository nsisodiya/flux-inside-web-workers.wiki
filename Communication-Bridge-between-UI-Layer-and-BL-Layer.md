Origin
=======
Large frontend codebase is difficult to manage. We can separate frontend code into UI Layer and BL Layer. I have wrote a long blogpost on this topic - https://medium.com/@nsisodiya/flux-inside-web-workers-cc51fb463882, Business Layer (BL) layer can be executed inside Web workers. BL Layer and UI Layer need a medium of communication.

BL Layer and UI Layer can communicate with each other using postMessage API. This is ok, but what about the browsers who do have support of Web workers. In this case, BL Layer and UI Layer can communicate using a "shared event bus or message broker".

Lets have a 3rd case, when BL Layer is executing on server. Then BL Layer and UI Layer can communicate using XMLHTTPRequest or WebSocket.

So we now have 4 methods of communication. 

"Bridge" is a wrapper over all 4 methods. In this blog, we will be examining minimum API needed for this communication.

Basic Idea
==========
"Bridge" is basically a communication API for so that - One JavaScript Code can communicate to another JavaScript Code running in same or different environment.

Usage
=====
Bridge is created mainly for UI-BL Layer communication, but It can be useful in many places. The baseline idea is one JavaScript code can communicate to another JavaScript code.

API
====

