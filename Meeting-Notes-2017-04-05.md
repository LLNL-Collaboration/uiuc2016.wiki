## Attendees ##

- Joe
- TODO

## Progress Review ##

- Attempt to render more complete mesh examples using Conduit's example meshes.
  - Change the C++ Blueprint server implementation to send out mesh updates for a Conduit example mesh (which can be retrieved by calling `conduit::blueprint::mesh::examples::braid("quads", 20, 20, 1, node)`) instead of the translated version of Ming's mesh.
  - Add an update function that arbitrarily (and non-uniformly) perturbs the example mesh's positions and fields to verify that the update functionality works with the more complex Conduit example mesh.
- Set up local repositories for everyone to enable everyone to push to every development repository (i.e. [MeshViewer](https://github.com/LLNL-Collaboration/uiuc2016) and [Conduit](https://github.com/LLNL-Collaboration/conduit)).

## Upcoming Tasks ##

- TODO