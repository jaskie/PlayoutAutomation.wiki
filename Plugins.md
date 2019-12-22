Some specific functionality can be achieved using plugins.
Currently following plugins are available with binary releases:
# CGElementsController
It allows basic CG elements to be inserted over channel's video. It includes station logo, parental sign and informational crawl. These elements can be added automatically during rundown creation using added media properties using simple rules:
* Logo - if added media category item is not Commercial or Sponsored, default logo will be set.
* Parental - it's transferred directly from added media property,
* Crawl - can be `Never`, for `Show` or `AllButCommercials`, it's configurable in TVPlay.Config.exe for engines.

Detalied configuration and usage is described [here](/jaskie/PlayoutAutomation/wiki/_plugins/CgElementsController.md).

# NowPlayingNotifier
This plugin is able to load Caspar template (Flash animation) with particular item type and show graphic with current, next, and yet next event names. See its documentation [here](/jaskie/PlayoutAutomation/wiki/_plugins/CgElementsController.md).
# Router
Plugin allows Nevion and Blackmagic Design router control from TVPlay GUI. It allows to assign specified router input for each live event on rundown. Details and configuration is described [here](/jaskie/PlayoutAutomation/wiki/_plugins/Router.md).
