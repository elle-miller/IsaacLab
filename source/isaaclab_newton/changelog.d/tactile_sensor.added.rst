* Added :class:`~isaaclab_newton.sensors.TactileSensor`, :class:`~isaaclab_newton.sensors.TactileSensorCfg`,
  and :class:`~isaaclab_newton.sensors.TactileSensorData` wrapping Newton's experimental
  :class:`newton.sensors.SensorTactile` for CUDA-graph-safe hydroelastic normal surface deformation sensing
  and optional 2D max-pooled tactile maps, along with :meth:`~isaaclab_newton.physics.NewtonManager.add_tactile_sensor`
  and :meth:`~isaaclab_newton.physics.NewtonBackend.add_tactile_sensor`.
* Updated :class:`~isaaclab_newton.physics.HydroelasticSDFCfg` to expose the full Newton 1.9
  ``HydroelasticSDF.Config`` options (``normal_matching``, ``anchor_contact``, ``moment_matching``,
  ``pressure_func``, ``pressure_data``, ``mc_edge_clamp_min``, and ``generate_damping``).
