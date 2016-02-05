## Solving "Plugin execution not covered by lifecycle configuration: org.antlr:antlr3-maven-plugin:3.4:antlr" for m2e plugin in Eclipse Mars

This issue arises because m2e is missing antlr connector plugin. To solve this issue we need to install that connector from m2e marketplace. The steps provided below is based on Mac OSX (other operating system should have similar menu choices):

1. Open Eclipse Preference window by selecting "Eclipse > Preferences...",
2. Look for tree item "Maven > Discovery",
3. By the time this guide is written, the default catalog URL is "http://download.eclipse.org/technology/m2e/discovery/directory-1.6.xml". Click the "Open Catalog" button. It will open the m2e marketplace window that shows you all available connector plugins,
4. Choose "antlr",
5. Click "Finish" and follow the installation instructions,
6. Restart Eclipse and your POM file should not show any error message.


