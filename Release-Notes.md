## Updating from 1.4.0
As outlined in [#32](https://github.com/engram-design/FeedMe/issues/32), due to renaming the JS and CSS resources for this plugin, they will fail to be found by the plugin. As such, there will be broken functionality, and in some cases will cause the plugin not to function correctly.

To resolve this, please remove the entire `feedme` folder from your plugin directory, and re-add with a version later than `1.4.0`.