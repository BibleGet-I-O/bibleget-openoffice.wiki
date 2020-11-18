Premise, I'm only talking about the x64 build, because for my own sanity I need to tackle one thing at a time.
Since I'm rewriting some plugin code in order for the build to work on Ubuntu, I'm taking it one step at a time and just worrying about x64 for now (which I believe will be the majority of platforms out there, I don't think hardly anyone will be using an x86 Linux nowadays).

In order for the Linux build to succeed, the following steps were necessary:

1. Once the JCEF files are downloaded and placed into the user folder, environment variables need to be set (for example in the user's .bashrc profile):
    ```bash
    export LD_LIBRARY_PATH=~/.BibleGetOpenOfficePlugin/JCEF
    export LD_PRELOAD=libcef.so
    ```
2. System dependencies need to be met. There are packages needed by Chromium:
    ```bash
    apt-get update && atp-get instal gconf-service libasound2 libatk1.0-0 libatk-bridge2.0-0 libc6 libcairo2 libcups2 libdbus-1-3 libexpat1 libfontconfig1 libgcc1 libgconf-2-4 libgdk-pixbuf2.0-0 libglib2.0-0 libgbm-dev libgtk-3-0 libnspr4 libpango-1.0-0 libpangocairo-1.0-0 libstdc++6 libx11-6 libx11-xcb1 libxcb1 libxcomposite1 libxcursor1 libxcursor-dev libxdamage1 libxext6 libxfixes3 libxi6 libxrandr2 libxrender1 libxss1 libxtst6 ca-certificates fonts-liberation libappindicator1 libnss3 lsb-release xdg-utils
    ```
3. Chromium requires a version of libnss3.so and libnssutils3.so of at least 3.22. In OpenOffice 4.1.7 these are still at version 3.14, however in OpenOffice 4.1.8 (just released a few days ago) these have been updated to version 3.29. So this should no longer be a problem in OpenOffice 4.1.8. Copying a more recent version to OpenOffice 4.1.7 might actually prevent correct functioning of document signing, so should probably be avoided. I think we should test against 4.1.8 for the Linux build in order to avoid this problem.

4. `jcef_helper` and `chrome-sandbox` need to be made executable after they're copied to the `~/.BibleGetOpenOfficePlugin/JCEF` folder

This process should currently be automated by the plugin...