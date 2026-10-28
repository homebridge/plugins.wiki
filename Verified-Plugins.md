<p align="center">
  <a href="https://github.com/homebridge/homebridge"><img src="https://raw.githubusercontent.com/homebridge/branding/latest/logos/homebridge-color-round-stylized.png" height="140" alt="Logo"></a>
</p>

<span align="center">

# Plugins

</span>

<!-- (This page is the single source of truth for the verification requirements: the plugins repo README, the verification request issue template, and the homebridge-plugin-template README all link here rather than carrying their own copies.)
[comment]: <> (If you have a suggestion for additional requirements or think a requirement should be removed, please start a discussion on the plugins repo.) -->

Homebridge plugins marked as **verified** have been reviewed by the Homebridge project team to ensure they meet various requirements that encourage best practices and a trouble-free user experience.

There are currently **701** verified plugins.

## Current Requirements

- **General**
  - The plugin must be of type [dynamic platform](https://developers.homebridge.io/#/#dynamic-platform-template).
  - The plugin must not offer the same nor less functionality than that of any existing **verified** plugin.
- **Repo**
  - The plugin must be published to NPM and the source code available on a GitHub repository, with issues enabled.
  - A GitHub release should be created for every new version of your plugin, with release notes.
- **Environment**
  - The plugin must run on all [supported LTS versions of Node.js](https://github.com/homebridge/homebridge/wiki/How-To-Update-Node.js), at the time of writing, this is Node `v22` and `v24`.
  - The plugin must successfully install and not start unless it is configured.
  - The plugin must not execute post-install scripts that modify the users' system in any way.
  - The plugin must not require the user to run Homebridge in a TTY or with non-standard startup parameters, even for initial configuration.
- **Codebase**
  - The plugin must implement the [Homebridge Plugin Settings GUI](https://developers.homebridge.io/#/config-screen/schema).
  - The plugin must not contain any analytics or calls that enable you to track the user.
  - If the plugin needs to write files to disk (cache, keys, etc.), it must store them inside the Homebridge storage directory.
  - The plugin must not throw unhandled exceptions, the plugin must catch and log its own errors.

These verification requirements were last updated on 2026-05-05. Existing verified plugins will have met the requirements at the time of verification and not necessarily the current requirements.

## How To Get Your Plugin Verified

See https://github.com/homebridge/plugins

## Verified Plugins

The Homebridge team has verified these plugins [list of verified plugins](https://developers.homebridge.io/analytics/?verified=true), which is updated daily.