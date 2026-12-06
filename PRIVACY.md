# Privacy

ModularDropdown keeps transient DOM references and open-state lifecycle in memory.
It does not make network requests, persist browser data, identify users, transfer
content or define retention policies. Consumer-provided menu content and actions
remain governed by the respective application. Closed/detached menus release their
viewport listeners and the shared observer stops when no menus are open.
