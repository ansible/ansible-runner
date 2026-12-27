.. _architecture:

Architecture and ecosystem
==========================

Ansible Runner is the execution adapter between an application and the Ansible
process it launches. It prepares the command, controls its execution, and
makes its output, status and structured events available to the caller.
Ansible-core interprets the playbook and executes tasks using the available
plugins and modules, including those supplied by installed collections.

Where Runner fits
-----------------

* `ansible-core <https://github.com/ansible/ansible>`_ provides the automation
  engine. Runner invokes its commands, such as ``ansible`` and
  ``ansible-playbook``.
* `AWX <https://github.com/ansible/awx>`_ provides job orchestration and
  presents results to users. It prepares job inputs and uses Runner to execute
  them and capture results. CI systems and other applications can use the
  same Runner interfaces without AWX.
* `Ansible Navigator <https://github.com/ansible/ansible-navigator>`_ provides
  a user-facing interface for developing and running Ansible automation. It
  uses Runner's Python interfaces to run playbooks and other Ansible commands.
* `Ansible Builder <https://github.com/ansible/ansible-builder>`_ builds
  execution environment (EE) images containing Ansible, collections and their
  dependencies. Runner uses an existing EE image at execution time rather than
  building it.
* `Receptor <https://github.com/ansible/receptor>`_ can transport jobs and
  their results between hosts. Runner provides the streaming interfaces for
  those jobs; it does not select or manage a pool of execution nodes.

None of AWX, Navigator, Builder or Receptor is required to run a local
Ansible job with Runner.

Life of a playbook job
----------------------

The command line and Python interfaces share the same underlying job
execution path. A typical playbook invocation flows through these components::

    CLI or Python caller
             |
             | job inputs and options
             v
    RunnerConfig (command, environment, working directory)
             |
             v
    Runner ---- launches ----> Ansible process (local or in an EE)
       ^                              |
       +------- output / events -----+
       |
       +----> artifact directory
       +----> callbacks and plugins

1. **Prepare inputs.** The ``ansible-runner run`` command delegates to
   :func:`ansible_runner.interface.run`. For Python callers, both
   :func:`ansible_runner.interface.run` and
   :func:`ansible_runner.interface.run_async` initialize the task through
   ``init_runner()``. Inputs can be supplied directly or organized in a
   private data directory containing project content, inventory and environment
   settings. See :ref:`inputdir`.
2. **Prepare execution.** :class:`~ansible_runner.config.runner.RunnerConfig`
   reads configuration, prepares the inventory, environment and working
   directory, constructs the Ansible command, and applies any required
   command wrapping (such as process isolation or an SSH agent). Runner's
   ``awx_display`` stdout callback is configured here so that Ansible can emit
   event information. Other Python helpers, such as ``run_command()``, have
   their own configuration path but also use the Runner execution object.
3. **Run Ansible.** :class:`~ansible_runner.runner.Runner` starts the
   prepared command using ``pexpect`` or ``subprocess``, depending on the
   configured runner mode. For EE execution, the prepared command invokes a
   container engine with the selected image and the required mounts; Ansible
   itself runs inside the container. See :ref:`execution_environments`.
4. **Collect output and events.** For a typical captured playbook invocation,
   the Ansible callback writes partial event data and emits event markers in stdout.
   :class:`~ansible_runner.utils.OutputEventFilter` extracts the event
   information from the output. Runner combines it with the partial event data
   and writes complete event records to ``job_events`` in the artifact
   directory, unless the event handler indicates that a record should not be
   persisted. The records tie Ansible events to their corresponding stdout.
   See :ref:`artifactevents` and :ref:`runner.event_handler`.
5. **Report results.** Runner reports status changes to registered callbacks
   and plugins. At the end of a completed invocation it writes a status and
   return code to the artifact directory, alongside event records and output
   files (unless output files are suppressed). Callers can inspect those
   artifacts after execution or, with the Python interface, use the Runner
   object's properties and callbacks. See :ref:`artifactdir`,
   :ref:`runner.events` and :ref:`externalintf`.

For a different execution host
------------------------------

The same execution path can be split across hosts using three streaming
stages implemented in ``ansible_runner.streaming``::

    transmit --- job data ---> worker --- results ---> process
                               |
                               +-- Runner executes Ansible

The transmitter packages job options and inputs into a stream. The worker
unpacks them on its execution host and calls the Runner interface, streaming
status changes, events and artifacts back. The processor consumes that result
stream, dispatches callbacks and writes artifacts at the receiving end.
Receptor is one way to transport the streams; the transport is separate from
the command execution and event handling inside Runner.

See :ref:`remote_jobs` for command examples and details of directory cleanup
and artifact locations.
