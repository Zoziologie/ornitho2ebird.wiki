# ornitho2eBird FAQ

## Issues with taxonomic matching

ornitho2eBird writes eBird's **scientific name** for every species (columns Genus and Species) and leaves the common name empty. eBird recognises scientific names whatever the language of your eBird account, so there is normally nothing to match after import.

A few exceptions:

- **Rock Pigeon (*Columba livia*) and Common Snipe (*Gallinago gallinago*)**: eBird's importer does not recognise these two names on its own. The first time, choose the species on eBird's [Fix species](https://support.ebird.org/en/support/solutions/articles/48000907878-upload-spreadsheet-data-to-ebird#anchorCleanData) page. eBird remembers your choice for all later imports.
- **Species the app could not link to eBird** keep the name from your source website. The export page lists them. Match them once on the Fix species page as well.
- **After eBird's yearly taxonomy update** (usually October), a few species may need matching for a short while, until ornitho2eBird is updated.

If eBird asks you to match another species, or a species ends up as the wrong taxon, please [open an issue](https://github.com/Zoziologie/ornitho2ebird/issues) with the species name and your source website.

The tests behind this are documented in [#38](https://github.com/Zoziologie/ornitho2ebird/issues/38).

## Long processing time

Get familiar with this page, you will see it often.

![image](https://user-images.githubusercontent.com/7571260/211102908-324066df-616a-4bea-895a-59dcbf7e7b0e.png)

eBird may take several days, sometimes up to a week, to process your data. This is normal and cannot be sped up. You can check the status of your uploads on the [My Imports page](https://ebird.org/import/status/all.htm).

## Location not linked to a hotspot

Even when you correctly select a hotspot in the ornitho2eBird interface (in the map of Checklist details), the imported checklist may not be linked to that hotspot. The name and GPS coordinates may match, but the checklist remains unlinked.

This is a known issue with no clear solution. The matching process during import is a black box, and attempts such as rounding coordinates or modifying names do not consistently resolve the problem.

**Workaround:**  
[Edit the checklist location and merge it with the hotspot](https://support.ebird.org/en/support/solutions/articles/48000850891-choosing-and-managing-locations-in-ebird#anchorMergeLocation).

The [Zoziologie Chrome extension](https://github.com/Zoziologie/Zoziologie-Chrome-Extension) adds a direct link to the “My Locations” page from each checklist, which can help when editing multiple checklists.


## Distance unit

The app shows distances in kilometres. The exported CSV contains miles, because eBird's import format requires them; eBird then displays the distance in the units of your account.


## German tutorial

A helpful video tutorial by [@lukassobotta6257](https://www.youtube.com/@lukassobotta6257). It was recorded with an earlier version: the "eBird taxonomy language" setting it shows no longer exists, and species no longer need to be matched by hand.

[![image](https://github.com/user-attachments/assets/7e30e56e-4ea2-40f1-9f07-f901e9f48ef5)](https://www.youtube.com/watch?v=d9JmbH7uVBE)
