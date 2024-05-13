## Notes:
* See [pr#4122](https://github.com/jgraph/drawio/pull/4122)
* All you have to do is update the plugin `src/main/webapp/plugins/sql.js` file to install it locally.
* There are many workflows that this works, you can do [code share](https://marketplace.visualstudio.com/items?itemName=hediet.vscode-drawio) from vscode for collaboration after importing your drawio file from a sql table schema export
* It's easiest to setup in the drawio desktop, to use the plugin https://github.com/jgraph/drawio-desktop
  * `git clone --recursive https://github.com/jgraph/drawio-desktop.git` 1 gb clone btw, or just download it https://github.com/jgraph/drawio-desktop/archive/refs/heads/dev.zip and unzip it, but don't download precompiled from Releases b/c you can't modify the plugins.
  * download and install [nodejs](https://nodejs.org/)
  * open command line (powershell, command line, bash, terminal).
  * cd to open the directory/folder of the `drawio-desktop` folder in the command line. `cd <path>/drawio-desktop`
  * `npm install`
  * update `drawio/src/main/webapp/plugins/sql.js` with changes from [branch](https://github.com/lastlink/drawio/blob/patch-2/src/main/webapp/plugins/sql.js)
  * `npm start` run application 
  * add plugin in `Extras > Plugins > Add` select sql
  * close application and reopen. Plugin is installed
* you can find the menu buttons in `File > Export As > To SQL` or `Arrange > Insert > From SQL`