To simplify the specification of BWCPS instances, this project provides an Eclipse Sirius editor with basic element creation tools. The Streams diagram view allows the creation and modification of _Stream_, _EdgeDevice_, _Node_, _NodeType_, _NodeLink_, and _AggregatedNodeLink_ model elements.

## Tools Palette
![Tools palette for the BWCPS Sirius Stream editor.](https://raw.githubusercontent.com/SENSIDL-PROJECT/BWCPS-Streams/master/bundles/de.fzi.bwcps.stream.metamodel.editor/doc/ui/ToolsPalette.png)

_EdgeDevices, Gateways, Sinks_, and _Streams_ are created by selecting the corresponding tool and clicking on a free spot in the model canvas. To create a _Node_ and simultaneously deploy it to a specific _EdgeDevice_, first select the tool and the click on an existing _EdgeDevice_ on the canvas.

![Tab in Node properties view for reviewing NodeType properties.](https://raw.githubusercontent.com/SENSIDL-PROJECT/BWCPS-Streams/master/bundles/de.fzi.bwcps.stream.metamodel.editor/doc/ui/NodeTypePropertyTab.png)
![Node colors according to the NodeType set.](https://raw.githubusercontent.com/SENSIDL-PROJECT/BWCPS-Streams/master/bundles/de.fzi.bwcps.stream.metamodel.editor/doc/ui/NodeTypeColors.png)

To set the _NodeType_ for a Node, select an existing _NodeType_ from the list in the main properties overview or use the tool "Create and set NodeType" to create a new _NodeType_ and automatically set the type of the selected node to the new _NodeType_. Properties of the _NodeType_ of any _Node_ can be reviewed under the "NodeType" tab in the properties window. _Nodes_ are colored according to the type of the NodeType assigned to it. Nodes with a SinkNodeType are depcicted in red, Nodes with a SinkSourceNodeType orange, and Nodes assigned a SourceNodeType green.

NodeLinks and AggregatedNodeLinks are created by selecting the tool, clicking on the source Node and finally selecting a target Node.

## Execute BWCPS Analysis from Graphical Editor

To start the BWCPS Timeliness and Bandwidth Analysis in place from the editor, execute a click with the right mouse button anywhere in the model canvas and select **_Validate Diagram_**. Results of the analysis are displayed in the diagram and also in the [Eclipse Problems View](https://help.eclipse.org/2020-06/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Freference%2Fref-31a.htm). The results displayed are either shown as information or as warning. Hovering the mouse pointer over the information/warning icon displays further context of the analysis result:
![Informational and Warning results of an analysis being displayed for Streams and Nodes.](https://raw.githubusercontent.com/SENSIDL-PROJECT/BWCPS-Streams/master/bundles/de.fzi.bwcps.stream.metamodel.editor/doc/ui/DiagramResultsReporting.png)