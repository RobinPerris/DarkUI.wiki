> [Wiki](Home) ▸ **Tabbed document interface**

`DarkDockPanel` is the control you use to create a tabbed document interface. The dock panel itself contains 4 `DarkDockRegion` controls - Left, Right, Bottom, and Document. Each of these regions can be assigned `DarkDockContent` which will then be further divided in to a `DarkDockGroup` control which allows for tabbing between visible content.

Ultimately the majority of this functionality occurs under the hood. All you really need to care about is creating the `DarkDockPanel` on the form you want to have your tabbed interface, and then creating the various documents and tool windows which it will contain.

### Creating a DarkDockPanel

The `DarkDockPanel` control is easy enough to add. It'll appear in the toolbox with all the other DarkUI components and can be simply dragged on to a form.

![Toolbox](http://i.imgur.com/Eg1XFwW.png)

It won't look like much, but set the `Dock` property to `Fill` and we'll go over how to create content for it.

### Initialising message filters

One of the core concepts for the dock panel control is having single-pixel borders between components whilst allowing users to easily re-size content without struggling to grasp the splitters.

To achieve this the docking library uses an interface called `IMessageFilter` to pre-filter all incoming windows events and checks for splitter interaction before letting the events bubble down.

Enabling this functionality is fairly simple. The `DarkDockPanel` exposes two message filters: `DockContentDragFilter` and `DockResizeFilter`. The former deals with drag & drop functionality for tool windows whilst the latter deals with the resize splitters for regions.

Adding these to your application is done like this.

```csharp
Application.AddMessageFilter(DockPanel.DockContentDragFilter);
Application.AddMessageFilter(DockPanel.DockResizeFilter);
```

With the `DockContentDragFilter` in place you'll be able to click & drag the tool window headers within your dock panel and drag them around to other dock groups and regions.

![Content drag](http://i.imgur.com/WDxTQs6.png)

With the `DockResizeFilter` in place your single-pixel borders will actually act like they're 5 pixels wide, making them much easier for users to interact with. Dragging these splitters will also give you a nice semi-transparent guideline.

![Region splitter](http://i.imgur.com/b7gIcJ0.png)