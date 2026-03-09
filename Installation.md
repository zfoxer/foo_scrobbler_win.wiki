# Foo Scrobbler for Windows

## Installation Guide

Foo Scrobbler for Windows (foo_scrobbler_win) is installed locally in foobar2000 by following the steps below.

First, open the settings panel from the menu bar: **File → <span style="color:red;">[1]</span> Preferences → <span style="color:red;">[2]</span> Components**, or press **Control + P**. You will see the Components section.

![foobar2000 Components Pane](screenshots/install.png)

Next, click the Install <span style="color:red;">[3]</span> button to open the file selection dialog. Locate the unzipped component package (for example from **foo_scrobbler_win-1.0.5-bin.zip**) inside your **Downloads** folder or the directory where you extracted it.

Select the file named **foo_scrobbler_win.fb2k-component** located inside the **foo_scrobbler_win-1.0.5-bin** folder.

After clicking **Open**, click <span style="color:red;">[4]</span> OK, and finally, a confirmation dialog will appear asking to restart foobar2000. Click <span style="color:red;">[5]</span> **OK**.

After foobar2000 restarts, return to the Components section. You should now see Foo Scrobbler listed among the installed components.

The component preferences can be found under:

**File → Preferences → Advanced → Tools → Foo Scrobbler**

More detailed configuration and technical documentation are available in the main wiki pages.

To verify that the component loaded correctly, open the foobar2000 console window from the menu bar: **View → Console**. The console will show that Foo Scrobbler (foo_scrobbler_win) is loaded and will display runtime logging output while scrobbling to Last.fm.

If you use antivirus or third-party security software, it may incorrectly flag the component. In this case, add an exception or temporarily disable the security software to allow the component to load.

Finally, authenticate with your Last.fm account using the menu entry:

**Playback → Last.fm → Authenticate**

[Last.fm Authentication Guide](https://github.com/zfoxer/foo_scrobbler_win/wiki/LFM_Auth).

You are now ready to start scrobbling.