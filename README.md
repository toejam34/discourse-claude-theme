# Claude

The Claude theme for the TurboRenault Discourse forum. It is a layer of styling that sits on top of the forum's own components, mainly VisualEffects. and SidebarEffect., so it needs those attached to look right.

All the styling is in `stylesheets/claude.scss`. The desktop and mobile files both just import it. It must not move to `common/common.scss`: Discourse loads a Git theme's common styles before those of components made by hand on the forum, so VisualEffects. would override it.

Two add-ons go with it, each in its own repo:

- [discourse-claude-christmas](https://github.com/toejam34/discourse-claude-christmas): snow and decorations
- [discourse-claude-login-help](https://github.com/toejam34/discourse-claude-login-help): help text on the sign-in window

## Install

In Discourse, go to Admin > Themes & components > Themes > Install > From a git repository, and enter:

    https://github.com/toejam34/discourse-claude-theme

Then attach the components you want in the theme's settings.
