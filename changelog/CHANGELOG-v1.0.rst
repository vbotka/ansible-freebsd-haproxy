========================================
vbotka.freebsd_haproxy 1.0 Release Notes
========================================

.. contents:: Topics


1.1.1
=====

Release Summary
---------------
Default template update.


1.1.0
=====

Release Summary
---------------
Ansible 2.22 upgrade. Update template. ast_to_haproxy filter removed.

Major Changes
-------------
* Supported 14.5, 15.1, and 15.2
* Update the default template.
* Add default variables.
* Update handlers. Do not restart and reload if already started.

Minor Changes
-------------
* Update README.md
* Add Best Practices Guide to README.md

Breaking Changes / Porting Guide
--------------------------------
* The experimantal ast_to_haproxy filter was removed. Use a template instead.



1.0.1
=====

Release Summary
---------------
Start HAProxy when enabled and not running. Add var haproxy_start
(default=false).

1.0.0
=====

Release Summary
---------------
Initial release.


0.0.1
=====

Release Summary
---------------
Initial commit.
