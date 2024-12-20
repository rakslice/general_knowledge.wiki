The Internet Archive in general and its Wayback Machine in particular are very clunky sites with dated design, and that leads one to assume they are very unmaintained or stilted/perfunctory in terms of features. However there is a lot of neat functionality in there if you're willing to put up with it.

**1. The Wayback Machine lets you search by filename within a site**

The normal Wayback Machine URL for an archived page, which takes you to the page with the calendars to select a date, is `https://web.archive.org/web/*/` followed by the address of the original page. For instance, archives of:

```
https://www.yahoo.com/tech/two-early-unreal-games-are-now-permanently-free-via-the-internet-archive-190501047.html
```

can be found at

```
https://web.archive.org/web/*/https://www.yahoo.com/tech/two-early-unreal-games-are-now-permanently-free-via-the-internet-archive-190501047.html

```

However if you replace everything after a `/` in part of the path with a `*`,

```
https://web.archive.org/web/*/https://www.yahoo.com/tech/*
```

you are taken to a page that shows a list of all of the archived URLs that start with that path, up to a limit of 10000.

This page provides a filter box, on the right just above the listing, where you can add further space separated text strings to filter within the up-to-10000 URLs shown in the page.

Obviously you can add the `*` starting from right after the first `/`, but if you're hitting the limit of 10000 and that's an issue for finding what you're looking for, add it deeper into the URL so the search is hopefully more selective.


**2. You can go directly to the latest archived version of a page**

Leaving out the `/*` or the date in the Wayback Machine URL, so in other words `https://web.archive.org/web/` followed immediately by the address of the original page, takes you directly to the _most recent_ archived copy of the page.

**3. You can download individual files out of an archive or disk image**

Start from the original page for an item in the archive.

- For instance: 
https://archive.org/details/Slackware_Linux_3.0_Walnut_Creek_October_1995

You click "SHOW ALL" in the "DOWNLOAD OPTIONS" box on the right to go to a page with the available file downloads for the item. 

- For instance: https://archive.org/download/Slackware_Linux_3.0_Walnut_Creek_October_1995

Where allowed, you can click on the main links there to download any of the files listed.

However for any archive files (e.g. `.zip`, `.tar.gz`, etc.) or optical disc images (e.g. `.iso`) that appear, there will be another link to the right, with the text `(View Contents)`.  Click on this to be taken to a page with the contents of that one archive file or disk image.

- For instance: https://ia801303.us.archive.org/view_archive.php?archive=/31/items/Slackware_Linux_3.0_Walnut_Creek_October_1995/Slackware%20Linux%203.0%20%28Walnut%20Creek%29%20%28October%201995%29%20%28Disc%201%29.iso

The listing in this page is a fully expanded directory tree; you can click on the line items for individual files for just that file. Line items that are not a link are directories.

The site adds content types for common file extensions, so for instance clicking on a `.txt` file will display the contents of the text file within your browser; use your context menu "Save Link As..." or similar to download such files instead of viewing, as you would on any web site with a directory index.

**4. You, dear regular person, can upload things to the archive**

Anybody can upload stuff.

You can only put general uploads into the various Community Collections for different types of media, but because of that those collections are evidently not only used for "open source" or whatever else the label might say.

At a certain point in time they disabled surfacing generally uploaded items in such collections through the regular Internet Archive site search.  Of course you can still find whatever is indexed through regular web search engines. 

On common web search engines (google, duckduckgo, bing, etc.):

```
site:archive.org "Your search here"
```

