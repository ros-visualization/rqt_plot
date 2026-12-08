Tutorial
========

This tutorial plots the pose of a `turtlesim <https://docs.ros.org/en/rolling/p/turtlesim/>`_ turtle while it drives in circles.

.. code-block:: console

   $ sudo apt install ros-rolling-rqt-plot ros-rolling-turtlesim

Open a new terminal for each step, and source ROS 2 in each one.

1. Start turtlesim and drive the turtle
---------------------------------------

.. code-block:: console

   $ ros2 run turtlesim turtlesim_node

In a second terminal, make the turtle drive in circles:

.. code-block:: console

   $ ros2 topic pub -r 10 /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 2.0}, angular: {z: 1.8}}"

2. Start rqt_plot
-----------------

.. code-block:: console

   $ ros2 run rqt_plot rqt_plot

The plot is empty.
``rqt_plot`` can also be given the fields on the command line, but today they are usually lost at startup: see :ref:`Known issues`.

3. Plot the position of the turtle
----------------------------------

The pose of the turtle is published on ``/turtle1/pose``:

.. code-block:: console

   $ ros2 topic list -t | grep pose
   /turtle1/pose [turtlesim_msgs/msg/Pose]

Type ``/turtle1/pose/x`` in the ``Topic`` box and press ``Enter``.
Then do the same with ``/turtle1/pose/y``.
Two curves go up and down while the turtle drives in circles.

Type ``/turtle1/pose`` without a field: the ``+`` button stays disabled, and its tooltip says ``no field specified in topic name '/turtle1/pose'``.
Type ``/turtle1/pose/`` with the trailing ``/`` and press ``Enter``: the other fields of the pose are added, ``theta``, ``linear_velocity`` and ``angular_velocity``.

4. Make the time axis wider
---------------------------

The time axis shows only 1 second (see :ref:`Known issues`).
To show about 10 seconds:

* with Matplotlib, choose the magnifier in the toolbar, and draw a narrow box with the right mouse button: the narrower the box, the more it zooms out. Choose the magnifier again to finish.
* with PyQtGraph, scroll down with the mouse wheel over the plot.

``theta`` jumps from 3.14 to -3.14 at each turn, and ``linear_velocity`` and ``angular_velocity`` are flat at 2.0 and 1.8:

.. image:: images/rqt_plot.png
   :alt: rqt_plot showing the x, y and theta fields of a turtlesim pose
   :width: 600

5. Pause, clear and remove
--------------------------

* Click the pause button: the plot stops. Click it again: it goes on, with the data that arrived meanwhile.
* Uncheck ``autoscroll``: the plot stops following the newest data, and you can zoom and pan on older data.
* Click the clear button: the curves are erased and start again.
* Click the arrow of the ``-`` button and choose ``/turtle1/pose/theta`` to remove it, or ``All``.

6. Plot an array
----------------

Publish a ``sensor_msgs/msg/JointState`` with a stamp:

.. code-block:: console

   $ ros2 topic pub -r 10 /joint_states sensor_msgs/msg/JointState "{header: {stamp: now}, name: [a, b], position: [0.5, 1.5]}"

``/joint_states/position`` can't be plotted: its tooltip says ``'position' is a nested type but no index provided``.
Add ``/joint_states/position[0]`` and ``/joint_states/position[1]``: two flat lines at 0.5 and 1.5.

Without ``header: {stamp: now}``, the stamp is 0 and the curves are out of the view: see :ref:`Choosing what to plot`.

7. Change the backend
---------------------

Click the gear icon in the title bar.
The ``Plot Options`` dialog chooses between PyQtGraph and MatPlot, and turns on the markers of the data points.
PyQtGraph is disabled when it isn't installed:

.. code-block:: console

   $ sudo apt install python3-pyqtgraph

8. Restart
----------

Close ``rqt_plot`` and start it again.
It restores the backend and autoscroll.
It tries to restore the fields too, but they are usually lost (see :ref:`Known issues`): add them again from the window.
``-e`` starts without them:

.. code-block:: console

   $ ros2 run rqt_plot rqt_plot -e
