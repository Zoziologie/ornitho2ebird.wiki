# ornitho2eBird FAQ

## Issues with taxonomic matching

We automatically match the taxon ID from ornitho to the corresponding eBird common name to facilitate taxonomy alignment. If you encounter any issues, please report them via a [GitHub issue](https://github.com/Zoziologie/ornitho2ebird/issues/15). Following recent taxonomy updates, some mismatches may still occur.

**Important:** make sure that the taxonomy language selected in ornitho2eBird matches the one used in your eBird settings.

During your first imports, you may still need to [manually match species names](https://support.ebird.org/en/support/solutions/articles/48000907878-upload-spreadsheet-data-to-ebird#anchorCleanData), even when they appear identical. The eBird import tool remembers your corrections, so the number of required fixes will decrease over time, although some recurring mismatches may persist for unclear reasons.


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

In the ornitho2ebird interface, we display unit in meters, but ebird requires distance in miles. Therefore the export csv should contains distance in miles. 


## German tutorial

A helpful video tutorial by [@lukassobotta6257](https://www.youtube.com/@lukassobotta6257)

[![image](https://github.com/user-attachments/assets/7e30e56e-4ea2-40f1-9f07-f901e9f48ef5)](https://www.youtube.com/watch?v=d9JmbH7uVBE)
