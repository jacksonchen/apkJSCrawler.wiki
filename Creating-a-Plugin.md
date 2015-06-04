These are the prerequisites to write a plugin that works with apkJSCrawler:

1. The plugin will accept the keyword (to find APKs to download) and the output directory
2. The plugin is expected to save the APKs and HTMLs to the corresponding APKs in a temporary directory
3. The plugin will return the temporary paths to the APKs and HTMLs, and the comments. If the plugin doesn't return comments, then it should return null for comments.
4. The HTML file that the plugin saves requires a "-{plugin-name}.html" extension at the end of the name of the HTML file. This way the core can determine which plugin the HTML file came from.