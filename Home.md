# Goal #

VisualCMI is a browser-based interactive mesh visualization tool that was developed to aid in visualizing mesh connectivity. Originally, the tool was intended to help developers better understand underlying mesh representations and aid them in debugging mesh connectivity problems while developing and refactoring mesh data structures.  More recently, the tool has garnered from interest from other projects that wish to leverage it in order to more easily visualize and debug meshes as they're manipulated during physics simulations.  

The goal of this effort is to extend this existing web tool to support the needs of its growing user base.  In general, this means improving VisualCMI in a number of different ways (e.g. improving interactivity, visualization capabilities, generality, et cetera).  For starters, we'd like to specifically focus on the following improvements:

- Loading several types of meshes conforming to LLNL's [Conduit Mesh Blueprint](http://software.llnl.gov/conduit/blueprint_mesh.html). The mesh blueprint describes the type of mesh (structured/unstructured), the types of its elements (e.g. triangle, quadrilateral, et cetera), the geometric positions of its vertices, and the connectivity of the elements.
- Adding websocket support for streaming mesh data from the compute node where the simulation is taking place to a visualization node (e.g. the user's local computer).
- Visualizing field data (ideally both scalar and vector data) defined over the mesh vertices and elements using clear and concise visualization techniques.

# Agenda #

The list below outlines the agenda for the project.  Generally speaking, this list will capture all of the project deliverables currently satisfied and those that will be completed in the foreseeable future.

- Review all of the basic project materials, which includes the following items:
    - Source code for the VisualCMI tool.
    - Sample 2D Quadrilateral Meshes
- Generate a `node.js` project using the VisualCMI source code as a base and place the code in the [`LLNL-Collaboration/uiuc2016`](https://github.com/LLNL-Collaboration/uiuc2016) repository.
- Implement a few rudimentary test cases for the VisualCMI code to kickstart the project's testing suite.
- Set up a Docker environment and install Conduit in this environment, following [these instructions](http://software.llnl.gov/conduit/building.html) to do so.
- Translate one of the sample meshes into the [Conduit Blueprint](http://software.llnl.gov/conduit/blueprint_mesh.html) format.
- Extend VisualCMI to support reading basic [Conduit Blueprint](http://software.llnl.gov/conduit/blueprint_mesh.html) meshes with quadrilateral elements.
    - Create a test case to verify that the translated mesh can be properly visualized in VisualCMI.
