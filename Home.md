# Welcome to the calc_collab wiki!

This page documents the intended structure of =CALC COLLAB.  Initially we are proposing one wiki per calculation template with a template being a single widget or a collection widgets that are arranged in a worflow.  Widgets are a single block that performs one or more data operations and are easily dropped and dragged onto a workflow.  (Widget? in Dataiku, Node in KNIME, ?? in Alteryx).

# Git vs Data Management Tool Hubs
First of all it is intended that Git is used in the first place to describe the need and functionality of any widget or workflow.  This is to ensure that the engineering / real world application of the template is described generally in one location, before platform specific examples are stored at the next level.

Data management tool (eg KNIME, Dataiku, Alteryx) hubs are to then store the tailored template, be it a widget, workflow or other.  Any platform specific details on how to integrate or use the tool should be kept alongside the template in the data management tool hub.
