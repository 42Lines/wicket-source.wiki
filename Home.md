# About Wicket-Source and SourceOpener

This set of tools provides full-circle visibility into the HTML and Java components used by a Wicket application, so you can jump directly to a component to make changes. It is meant primarily as a web developer tool.

There are three parts.

1. Wicket Module "wicketsource" - records where in the code each component is constructed. Adds an HTML attribute.
2. Firebug Extension "WicketSource" - displays html attribute and lets you click to open.
3. Eclipse plugin "Source Opener" - listens for clicks from Firefox and opens the file to that line.

## Wicket Module wicket-source

Versioning of everything is based off of Wicket version ala wicketstuff's recommendations.  So, the following resources are matched to the 1.5.1 version of Wicket.  The downloads area contains [wicketsource-1.4.18](https://github.com/downloads/42Lines/wicket-source/wicketsource-1.4.18.02.jar) if you need it; the other two parts are not dependent on wicket version and are inter-compatible.

[wicketsource-1.5.1.01-SNAPSHOT.jar](https://github.com/downloads/42Lines/wicket-source/wicketsource-1.5.1.01-SNAPSHOT.jar) plugs in to your Wicket application to record the class and line number where each component is created. It produces an html attribute on each dom node, like so:   `wicketsource="net.simsa.photo.web.MainMenuPanel:35" `

Usage, in your **WicketApplication** class (choose any debug condition you wish, but the instantiation listener most closely matches the behavior specified here).

     if (getDebugSettings().isLinePreciseReportingOnNewComponentEnabled()) {
        // wicket 1.4
        addComponentInstantiationListener(new AttributeModifyingInstantiationListener()); 
        // or wicket 1.5
        getComponentInstantiationListeners().add(new AttributeModifyingInstantiationListener()); 
     }

Usage, in the base **Page** class for the application:


     private AttributeModifyingComponentVisitor locationTagger = 
         new AttributeModifyingComponentVisitor(); // member variable
     @Override
     protected void onBeforeRender() {
       super.onBeforeRender(); // goes first so repeating views/grids/datatables have rendered children.
       if (getApplication().getDebugSettings().isOutputMarkupContainerClassName()) {
     	locationTagger.addClassNameVisitor(this);
       }
     }

Obviously, whatever debug check you do around each of those two parts, ensure that the matching debug flag is set to true in your dev environment or you won't see any useful output.  The process used to discover instantiation locations is a bit slow and should not be used in a production environment.


## WicketSource Firebug Extension for Firefox 7

This is a Firebug extension, so yes, you need [Firebug](http://getfirebug.com/) as well.

The [WicketSource](https://github.com/downloads/42Lines/wicket-source/wicketsource@gmail.com.xpi) (click to install) firebug extension lets you inspect an element and request that the file be opened in Eclipse.

Inspect an element with Firebug, and then flip over to the WicketSource tab to see where in the Java code its Wicket component was created. Click the hyperlink to send a request to Eclipse to open the file (you'll need the Eclipse plug-in below for that to work).

![Firebug Extension Screenshot, 2011-10-25](https://github.com/42Lines/wicket-source/raw/master/docs/firebug_extension_screenshot_20111025.png)


## SourceOpener Eclipse Plug-in for Eclipse Indigo

The [SourceOpener](https://github.com/downloads/42Lines/wicket-source/net.simsa.sourceopener_1.5.1.01-SNAPSHOT.jar) plugin for Eclipse is the final step. To install, copy the jar into your \eclipse\dropins folder and restart Eclipse. Then go to the menu "Window", "Show View", "Other", "Source Opener", "Recent File Locations", and put the resulting tab wherever you like.

The listener starts up by default, so it should be usable immediately. The first open-file click from Firefox will be briefly slow while the search engine initializes; the rest should be quite fast.

Double-click any item in the "Recent File Locations" tab, to reopen to that same line.

![Eclipse Plug-in Screenshot 2011-10-25](https://github.com/42Lines/wicket-source/raw/master/docs/eclipse_plugin_screenshot_20111025.png)

WicketSource for Firebug and SourceOpener for Eclipse communicate across a port. You can set a different port through the preferences (make sure they both match!) and optionally require a password as well.

You can also stop and start the listener in Eclipse (red square to stop, green play button to start). It will pick up preference changes automatically, so you may never need to manually stop or start it.

Enjoy!
