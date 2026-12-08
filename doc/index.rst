rqt_plot
========

``rqt_plot`` plots numeric fields of ROS 2 topics over time.
It is an `rqt <https://docs.ros.org/en/rolling/p/rqt/>`_ plugin: it runs in its own window, or inside ``rqt`` next to other plugins.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-plot
   $ ros2 run rqt_plot rqt_plot

Type a field like ``/turtle1/pose/x`` in the ``Topic`` box and press ``Enter``, or the ``+`` button.

.. image:: images/rqt_plot.png
   :alt: rqt_plot showing the x, y and theta fields of a turtlesim pose
   :width: 600

Follow :doc:`tutorials` to plot the pose of a turtlesim turtle step by step.

.. toctree::
   :maxdepth: 2

   self
   tutorials
   Package information </standards>

1. Running it
-------------

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Command
     - Description
   * - ``ros2 run rqt_plot rqt_plot``
     - Opens ``rqt_plot`` in its own window.
   * - ``rqt -s rqt_plot``
     - The same, from ``rqt``.
   * - ``rqt``
     - Opens ``rqt``: add the plot from ``Plugins > Visualization > Plot``.
       Several plots can be open at the same time.

Command line options:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Option
     - Description
   * - ``-P``, ``--pause``
     - Starts paused.
   * - ``-e``, ``--empty``
     - Starts without the fields of the last session.
   * - ``topics``
     - Fields to plot, like ``/turtle1/pose/x /turtle1/pose/y``.
       ``/turtle1/pose/x:y`` and ``/turtle1/pose/x,/turtle1/pose/y`` are short forms of the same.
       See :ref:`Known issues`: today these fields are usually lost at startup.

.. _Choosing what to plot:

2. Choosing what to plot
------------------------

A field is the topic name followed by the path to a number in the message, separated by ``/``.
The ``+`` button is enabled only when the field can be plotted; its tooltip says why not.
The ``Topic`` box completes topic names.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Field
     - Plots
   * - ``/turtle1/pose/x``
     - The ``x`` field of the ``turtlesim_msgs/msg/Pose`` messages on ``/turtle1/pose``.
   * - ``/odom/pose/pose/position/x``
     - A field of a nested message.
   * - ``/turtle1/pose/``
     - All the number fields of the message, one curve each. The trailing ``/`` is needed.
   * - ``/joint_states/position[0]``
     - An element of an array. Arrays can only be plotted one element at a time.
   * - ``/flag/data``
     - A ``bool``, plotted as 0 or 1.

Strings and arrays without an index can't be plotted.
The topic must be published when the field is added: ``rqt_plot`` reads the message type from the publishers.

Each field is a curve. Its time is:

* the ``header.stamp`` of the message, if the message has a header;
* the time the message arrived, if it hasn't.

Both are in seconds since ``rqt_plot`` started.
A message with a header but no stamp (``stamp`` 0) is plotted about 1.8e9 seconds in the past, out of the view.

3. The window
-------------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Control
     - Description
   * - ``+``
     - Adds the field typed in the ``Topic`` box. Same as ``Enter``.
   * - ``-``
     - Removes one field, or ``All``.
   * - ``autoscroll``
     - Follows the newest data. Uncheck it to look at older data.
   * - Pause
     - Stops updating the plot. Data that arrives while paused is still plotted when resumed.
   * - Clear
     - Erases the data of all curves.
   * - Gear icon in the title bar
     - Chooses the plotting backend and turns on the markers of the data points.

When autoscroll is on, the time axis keeps its width and follows the newest data.
To change the width, zoom:

* with Matplotlib, choose the magnifier in the toolbar and draw a box: with the left button to zoom in, with the right button to zoom out;
* with PyQtGraph, use the mouse wheel.

The fields, the backend and autoscroll are saved when ``rqt_plot`` closes, and restored the next time (but see :ref:`Known issues`).

4. Plotting backends
--------------------

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Backend
     - Description
   * - PyQtGraph
     - Fast. Used by default when it's installed: ``sudo apt install python3-pyqtgraph``.
   * - Matplotlib
     - Slower, with a toolbar to zoom, pan and save the plot as an image. Installed with ``rqt_plot``.

.. _Known issues:

5. Known issues
---------------

* Fields given on the command line, and the fields of the last session, are added when ``rqt_plot`` starts,
  usually before it has discovered the topics: they are ignored, and the plot starts empty (`#4 <https://github.com/ros-visualization/rqt_plot/issues/4>`_).
  Add the fields from the window instead.
* When the plot has no data, at startup or after Clear, the time axis shrinks to 1 second, and stays at that width when data arrives.
  Zoom out to make it wider.
* A message with a header but no stamp is plotted out of the view (see :ref:`above <Choosing what to plot>`).
* If a topic name is the start of another one, like ``/point`` and ``/point/shifted``, the fields of the second one can't be plotted
  (`#68 <https://github.com/ros-visualization/rqt_plot/issues/68>`_).
* An array index larger than the array is accepted, but its curve stays empty, and a warning is printed at every update.
