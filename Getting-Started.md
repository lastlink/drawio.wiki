## Notes:
* I know this will be rejected since this is close contribution
* I've updated this from the prs so all you have to do is update the plugin `src/main/webapp/plugins/sql.js` file to install it locally.
* I'm aware that using a native tool for your db may be better for uml diagrams.
* There are many workflows that this works, you can do [code share](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio) from vscode for collaboration after importing your drawio file from a sql table schema export
* It's easiest to setup in the drawio desktop, to use the plugin https://github.com/jgraph/drawio-desktop
  * `git clone --recursive https://github.com/jgraph/drawio-desktop.git` 1 gb clone btw
  * `npm install`
  * update `drawio/src/main/webapp/plugins/sql.js` with changes from [branch](https://github.com/lastlink/drawio/blob/patch-2/src/main/webapp/plugins/sql.js)
  * `npm start` run application 
  * add plugin in `Extras > Plugins > Add` select sql
  * close application and reopen. Plugin is installed
* you can find the menu buttons in `File > Export As > To SQL` or `Arrange > Insert > From SQL`
## References
* #3083, #3092, #3091 