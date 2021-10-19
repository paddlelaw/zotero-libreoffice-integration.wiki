Welcome to the zotero-libreoffice-integration wiki!

checkjre in windows

```
 try {
    // Create WSH(WindowsScriptHost) shell, available on Windows only
    shell = new ActiveXObject("WScript.Shell");

    if (shell != null) {
    // Read JRE version from Window Registry
      try {
        javaVersion = shell.regRead
        ("HKEY_LOCAL_MACHINE\\Software\\JavaSoft\\Java Runtime Environment\\CurrentVersion");
      } catch(e) {
      // handle exceptions raised by 'shell.regRead(...)' here
      // so that the outer try-catch block would receive only
      // exceptions raised by 'shell = new ActiveXObject(...)'
      }
    } 
  } catch(e) {
   window.alert(" Creating ActiveX controls thru script is disabled \n in InternetExplorer security options \n To enable it: \n a. Go to the 'Tools -->; Internet Options' menu\n b. Select the 'Security' tab\n c. Select zone (Internet/Intranet)\n d. Click the 'Custom Level..' button which will display the\n 'Security Settings' window.\n e. Enable the option 'Initialize and script ActiveX controls\n not marked as safe' ");

    activeXDisabled = true;
  } 

  // Check whether we got required (1.4+) Java Plugin
  if ( (javaVersion != null) && (javaVersion.indexOf("1.4") != -1) ) {
    pluginDetected = true;
  }

}
```

对比 

```
/**
 * Check if JRE is installed on Windows
 */
function checkJRE() {
	var isInstalled = false,
		keys = ['Java Runtime Environment', 'JRE'],
		wrk = Components.classes["@mozilla.org/windows-registry-key;1"]
			.createInstance(Components.interfaces.nsIWindowsRegKey);

  for (let key of keys) {
    try {
        wrk.open(Components.interfaces.nsIWindowsRegKey.ROOT_KEY_LOCAL_MACHINE,
          `Software\\JavaSoft\\${key}`,
          Components.interfaces.nsIWindowsRegKey.ACCESS_READ | Components.interfaces.nsIWindowsRegKey.WOW64_32);
        isInstalled = isInstalled || !!wrk.readStringValue("CurrentVersion");
    } catch (e) {
      Zotero.debug(`32-bit java not found under key ${key}.`);
    }
	}
  wrk.close();
	
	if (!isInstalled) {
    for (let key of keys) {
      try {
          wrk.open(Components.interfaces.nsIWindowsRegKey.ROOT_KEY_LOCAL_MACHINE,
            `Software\\JavaSoft\\${key}`,
            Components.interfaces.nsIWindowsRegKey.ACCESS_READ | Components.interfaces.nsIWindowsRegKey.WOW64_64);
          isInstalled = isInstalled || !!wrk.readStringValue("CurrentVersion");
      } catch (e) {
        Zotero.debug(`64-bit java not found under key ${key}.`);
      }
    }
    wrk.close();
	}
	
	if (isInstalled) {
		wizard.getPageById("intro").next = "openoffice-installations";
		
		if(wizard.currentPage.pageid === "jre-required") {
			wizard.canAdvance = true;
			wizard.advance();
		}
	} else {
		wizard.getPageById("intro").next = "jre-required";
	}
}

```