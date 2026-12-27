.. ansible-runner documentation master file, created by
   sphinx-quickstart on Tue May  1 10:47:37 2018.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

Ansible Runner
==============

Ansible Runner is a tool and Python library that helps when interfacing with Ansible directly or as part of another system.
It can invoke Ansible locally or inside an execution environment. The goal is to provide a stable and consistent interface
abstraction to Ansible. This allows **Ansible** to be embedded into other systems that don't want to manage the complexities
of the interface on their own (such as CI/CD platforms, Jenkins, or other automated tooling).

**Ansible Runner** represents the modularization of the part of `Ansible AWX <https://github.com/ansible/awx>`_ that is responsible
for running ``ansible`` and ``ansible-playbook`` tasks and gathers the output from it. It does this by presenting a common interface that doesn't
change, even as **Ansible** itself grows and evolves.

Part of what makes this tooling useful is that it can gather its inputs in a flexible way (see :ref:`intro`). It also has a system for storing the
output (stdout) and artifacts (host-level event data, fact data, etc) of the playbook run.

There are two primary interfaces to **Runner**:

* The :ref:`standalone command line tool <standalone>` (``ansible-runner``), which can run in the foreground or in the background
* The :ref:`Python module interface <python_interface>`

Both interfaces support :ref:`execution environments <execution_environments>` and :ref:`remote job execution <remote_jobs>`.
See :ref:`architecture` for how these pieces fit together.

**Ansible Runner** can also be configured to send status and event data to other systems using a plugin interface, see :ref:`externalintf`.

Examples of this could include:

* Sending status to Ansible AWX
* Sending events to an external logging service


.. toctree::
   :maxdepth: 1
   :caption: Contents:

   intro
   architecture
   install
   community
   porting_guides/porting_guide
   external_interface
   standalone
   python_interface
   execution_environments
   remote_jobs
   modules


Indices and tables
==================

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`
