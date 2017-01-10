Thanks to Evgeny for an excellent terminal!

It took me a while to settle on this profile which I think is closer to what has become the 'standard' in the terminal world. Posting here in the hope that it is useful to others. 

Features include:

* **Ctrl-plus/minus/0** etc for dynamic font size adjustment
* **Shift-insert** to insert PRIMARY selection (ie whatever you just selected with the mouse) Requires **xvkdb** or **xdotool**
* **Ctrl-Shift-c/v** for copy/paste CLIPBOARD selection
* Clicking on a URL just copies the URL to the CLIPBOARD
* **Ctrl-f1** etc to select the nth tab
* **Ctrl-tab** to select the next tab; **CtrlShift-tab** for the previous
* **Ctrl-g / f** to toggle on/off the tab bar and the menu bar

From bob dot hepple at gmail dot com:

Put this in `$HOME/.config/termit/rc.lua`:

```
    defaults = {}
    defaults.windowTitle = 'Termit'
    defaults.tabName = 'Terminal'
    defaults.encoding = 'UTF-8'
    defaults.wordChars = '+-AA-Za-z0-9,./?%&#:_~'
    defaults.scrollbackLines = 4096
    defaults.font = 'Monospace 8'
    defaults.geometry = '80x24'
    defaults.hideSingleTab = false
    defaults.showScrollbar = true
    defaults.fillTabbar = false
    defaults.hideMenubar = false
    defaults.allowChangingTitle = true
    defaults.visibleBell = false
    defaults.audibleBell = false
    defaults.urgencyOnBell = false
    defaults.matches = {['http[^ ]+'] = function (url) os.execute ("echo '"..url.."' | xclip -i -selection clipboard") end}
    
    setOptions(defaults)
    
    function get_primary()
        os.execute ("type xvkbd && xvkbd -text '\\m2' || xdotool click 2")
    end
    
    function changeTabFontSize(delta)
        tab = tabs[currentTabIndex()]
        setTabFont(string.sub(tab.font, 1, string.find(tab.font, '[0-9.]+$') - 1)..(tab.fontSize + delta))
    end

    bindKey('Ctrl-t', nil) -- needed for bash
    bindKey('CtrlShift-t', openTab)
    bindKey('CtrlShift-Tab', prevTab)
    bindKey('Ctrl-Tab', nextTab)
    bindKey('CtrlShift-f', toggleMenubar)
    bindKey('CtrlShift-g', toggleTabbar)
    bindKey('CtrlShift-v', paste)
    bindKey('CtrlShift-c', copy)
    bindKey('Shift-Delete', copy)
    bindKey('Ctrl-Insert', copy)
    bindKey('Shift-Insert', function() get_primary() end)
    bindKey('Ctrl-F1', function () activateTab(1) end)
    bindKey('Ctrl-F2', function () activateTab(2) end)
    bindKey('Ctrl-F3', function () activateTab(3) end)
    bindKey('Ctrl-F4', function () activateTab(4) end)
    bindKey('Ctrl-F5', function () activateTab(5) end)
    bindKey('Ctrl-F6', function () activateTab(6) end)
    bindKey('Ctrl-F7', function () activateTab(7) end)
    bindKey('Ctrl-F8', function () activateTab(8) end)
    bindKey('Ctrl-F9', function () activateTab(9) end)
    
    bindKey('CtrlShift-equal', function () changeTabFontSize(1) end)
    bindKey('Ctrl-equal', function () changeTabFontSize(1) end)
    bindKey('Ctrl-minus', function () changeTabFontSize(-1) end)
    bindKey('Ctrl-0', function () setTabFont(defaults.font) end)
    
    setKbPolicy('keycode')
```