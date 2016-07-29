To try dragome backend you will need to follow the steps below. It current requires projects sources but gradle setup is on the way.  

## Eclipse - (Import and launch)
* Must have Dragome Backend source project or the [1] jar  file imported in eclipse.
* Must have Libgdx source project or the jar file imported in eclipse .
* Must have DragomeSDK source project or the jar file imported in eclipse.
  * Two ways to use in eclipse when you have the source project:
    * For non maven stuff, DragomeSDK requires some dependecies, download them at [release](https://github.com/xpenatan/gdx-dragome-backend/releases) or [here](https://github.com/xpenatan/gdx-dragome-backend/releases/download/LIB/DragomeSDK.Dependencies.zip). It contains the libs and the project settings (put in dragome source folder and import).
    * Import dragome as maven project (pom).
  * [Not Required] May need to have the forked [Dragome project] (https://github.com/xpenatan/dragome-sdk) (There is a chance it has modifications that is not yet in official branch).
* Eclipse Jetty plugin is recommended to be able to easy launch and test in the browser. Two plugins that works fine is [Plugin 1](http://eclipse-jetty.github.io/) and [Plugin 2] (http://xzer.github.io/run-jetty-run-updatesite/nightly/). Your free to use any jetty plugin as you like.
  * When lanching look for context in plugin launch configuration to know the http link for testing. Ex: http://localhost:8080/[CONTEXT]/index.html
* Explore the test project to see how it works. Currently you will need to copy assets manually to webapp folder.

[1] Release and Nightlies jars will be available soon.