The purpose of the [Homebridge Plugins](https://github.com/homebridge-plugins) GitHub organization is to host unmaintained plugins. We will act as an intermediary to finding a plugin for a new maintainer. We will not maintain these plugins - this is a safe, temporary ownership assignment. We've noticed that plugins may result in having multiple iterations, like when `nest-cam` became unmaintained, `nest-cam2` came around. We are trying to prevent this situation from arising as it becomes confusing for users as to which version is the most up-to-date.

## For Users

Any plugins hosted here are NOT affiliated with the Homebridge project. We are not the authors or maintainers of any plugin here. These plugins may still work, but we are not responsible for supporting or maintaining them. We are simply holding ownership until someone offers to keep these plugins. Any issues created on these repositories will most likely go unanswered. We may be able to address matters regarding security advisories for dependencies.

## Transfer Your Unmaintained Plugin

If, for any reason, you can no longer maintain your plugin, please reach out to the Homebridge collaborators on Discord or open an issue at:

- [https://github.com/homebridge/plugins](https://github.com/homebridge/plugins/issues/new?assignees=&labels=request-transfer&projects=&template=3_transfer-request.yml&title=Transfer+Request%3A+homebridge-)

Essentially you transfer ownership over to this organization, and we will give you admin access to your plugin's repo. You can still continue to maintain on an irregular basis if you so choose. However, the assumption will be made that you are no longer committed to the plugin. We will hold onto the plugin and if someone comes along and requests to become the new maintainer, we will transfer ownership over to that person. However, we can request that you (the original plugin author) still be given admin access.

## Request To Maintain Plugin

### Available Plugins

If you are interested in taking over one of the unmaintained plugins below, please submit a request [here](https://github.com/homebridge/plugins/issues/new?assignees=&labels=request-maintain&projects=&template=4_maintain-request.yml&title=Maintain+Request%3A+homebridge-).

| Plugin                                                                                                                                  |
| --------------------------------------------------------------------------------------------------------------------------------------- |
| [homebridge-arlo](https://github.com/homebridge-plugins/homebridge-arlo) / [node-arlo](https://github.com/homebridge-plugins/node-arlo) |
| [homebridge-blinkcameras](https://github.com/homebridge-plugins/homebridge-blinkcameras)                                                |
| [homebridge-flume](https://github.com/homebridge-plugins/homebridge-flume)                                                              |
| [homebridge-roomba2](https://github.com/homebridge-plugins/homebridge-roomba2)                                                          |
| [homebridge-thermobit](https://github.com/homebridge-plugins/homebridge-thermobit)                                                      |
| [homebridge-tp-link-powerline](https://github.com/homebridge-plugins/homebridge-tp-link-powerline)                                      |

### Unavailable Plugins

We also maintain old plugin repos that are no longer needed since they are now published from a new repository. These are listed here, but they do not need a new owner.

| Plugin                                                                             | New Repo                                                                                   | NPM Replacement                                                            |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| [homebridge-gree-ac](https://github.com/homebridge-plugins/homebridge-gree-ac)     | [homebridge-gree-airconditioner](https://github.com/eibenp/homebridge-gree-airconditioner) | [homebridge-gree-ac](https://www.npmjs.com/package/homebridge-gree-ac)     |
| [homebridge-purpleair](https://github.com/homebridge-plugins/homebridge-purpleair) | [homebridge-purpleair](https://github.com/tillkruss/homebridge-purpleair)                  | [homebridge-purpleair](https://www.npmjs.com/package/homebridge-purpleair) |
