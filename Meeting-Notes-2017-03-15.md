## Attendees ##

- Joe
- TODO

## Progress Review ##

- Change the data communication between the server and client so that only mesh updates are sent after the initial mesh state is sent.
  - Update the C++ websocket server so that it sends the whole mesh on its first send and then only the updated position list on each successive send (e.g. update the positions so that some subset of the points move each frame).
    - TODO
  - Update the mesh viewer client so that it renders the entire mesh when it receives in on the first update from the server and then only renders vertex position changes for each successive update.
    - TODO
  - Revise the mesh viewer client code so that it recalculates the bounding box of the rendering view when new mesh positions are received from the server.
    - TODO
- Add support for sending and rendering field data.
  - Write a quick script that takes the ["blueprint_mesh.json"](https://github.com/LLNL-Collaboration/uiuc2016/blob/master/convertor/blueprint_mesh.json) file and adds a new per-element field that uses the value of the element's index in the elements array as its field value.
    - TODO
  - Update the C++ websocket server so that it sends updated field data on each update frame (e.g. by incrementing each field's value by 1).
    - TODO
  - Implement rendering of field data in the mesh viewer through a simple color map.
    - TODO

## Upcoming Tasks ##

- TODO