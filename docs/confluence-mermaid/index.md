---
title: "Live Mermaid Diagrams for Confluence: documentation (TrueRows)"
---

# Live Mermaid Diagrams for Confluence

Write Mermaid text in a Confluence page and see it drawn. The diagram stays as text in the page, so it is quick to change and easy to review.

## Add a diagram

In the page editor, type `/mermaid` (or open **+ Insert** and search for *Mermaid*) and pick **Mermaid diagram**. The editor opens:

- the Mermaid text on the left (up to 30,000 characters), the drawing on the right as you type
- if there is a mistake, **Error on line N** with **Go to line**
- 16 templates to start from: flowchart, sequence, class, state, ER, Gantt, pie, mind map, timeline, C4 and more (a template can be undone)
- caption, alignment (left, centre, right), fit to the page width or natural size, theme, and an optional panel showing the source

Press **Save** (or Ctrl+Enter). To change a diagram later, edit the page, select the diagram and choose Edit.

## On the page

Hover over a diagram for its toolbar:

- **Full size** opens it in a large window where you can zoom and drag to pan
- **SVG** and **PNG** download the diagram
- **Source** shows the Mermaid text

With the theme set to **Auto**, diagrams follow Confluence's light or dark mode. Or choose Default, Neutral, Dark, Forest or Base.

## Diagram types

All of Mermaid 11's built-in diagram types: flowcharts, sequence, class, state, ER, Gantt, pie, user journeys, Git graphs, mind maps, timelines, quadrant and XY charts, requirement, C4, kanban, block, sankey, packet, architecture and radar. Plugin diagram types that are not part of Mermaid itself (such as ZenUML) are not included.

## PDF and Word export

A page exported to PDF or Word shows the diagram's caption and its Mermaid source as a code block (the drawing itself cannot be exported from the app's frame). Download the diagram as SVG or PNG if you need the picture.

## Permissions and privacy

The app runs on Atlassian Forge. It asks for no Confluence permissions and sends nothing outside Atlassian: Mermaid is bundled in the app and draws in your browser. The diagram's text and options are stored by Confluence in the page, as the macro's settings; the app stores nothing else. Full details: [privacy policy](../../privacy/confluence-mermaid/).

## Support

Email **truerows@hobbyhack.net**. We answer within two business days.
