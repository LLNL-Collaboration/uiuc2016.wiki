## Attendees ##

- Joe
- Huck
- Xingrui
- Tong (?)
- Kenny

## Progress Review ##

- Huck: Add support for rendering Blueprint meshes directly to the mesh viewer.
  - Implemented support for rendering Blueprint meshes directly to the viewer.
  - Implemented rendering for points directly using D3 and rendering for connectivity using Ming's existing code.
- Xingrui: Figure out how Conduit's server capabilities could be leveraged to send real-time Blueprint mesh data to the mesh viewer.
  - Implemented a REST server using `node.js` that is able to get/post simple data.
- All: Plot out an agenda for the project over the course of the next few weeks using the GitHub issue tracker.
  - Couldn't find a good meeting time, so this needs to be postponed until next week.
  - Planning to do this by lining out all tasks that need to be completed in the short term and then assigning priority and assignee after review.

## Upcoming Tasks ##

- Huck: Use the [Conduit websocket example](https://github.com/LLNL/conduit/tree/master/src/libs/relay/web_clients/wsock_test) to implement a websocket in the mesh viewer that receives Blueprint mesh data.
- Xingrui/Tong: Create a server that uses Conduit (Relay) like the [Conduit websocket example](https://github.com/LLNL/conduit/blob/master/src/tests/relay/t_relay_websocket.cpp) that loads a Blueprint mesh and sends it repeatedly to the mesh viewer over a websocket.
- All: Plot out an agenda for the project over the course of the next few weeks using the GitHub issue tracker.