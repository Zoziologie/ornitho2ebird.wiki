Welcome to the biolovision2ebird FAQ!

## Issue withe the taxonomic matching?

In order to avoid having to [manually fix](https://support.ebird.org/en/support/solutions/articles/48000907878-upload-spreadsheet-data-to-ebird#anchorCleanData) the difference of taxonomy between eBird and Biolovision, we are automatically matching the original website taxonomy to eBird (clements). This means that you should have no matching to do. However with taxonomic update, this might not always be the case. Please [let me know with a github issue](https://github.com/Zoziologie/biolovision2ebird/issues/new?title=Taxonomic%20Issue) of any discrepency that you face and species fixes required.

eBird import tool remember any fixes that you submitted. Thus, if you make a wrong one, it will remember it for futur upload. [Contact me](https://github.com/Zoziologie/biolovision2ebird/issues/new?title=Taxonomic%20Issue) so that we can find a solution. 

## Long processing time?

Get familiar with this page, you'll see it often!

![image](https://user-images.githubusercontent.com/7571260/211102908-324066df-616a-4bea-895a-59dcbf7e7b0e.png)

eBird often takes several days (up to a week) to process your data. There is nothing you can do, just be patient and go check from time to time the [my import page](https://ebird.org/import/status/all.htm).

## Location not attached to the hotspot

Even after selecting correctly the hotspot on the biolovision2eBird interface, once imported, the checklist location is not attached to the hotspot. The name and GPS location are the same as the hotspot, but there is no link on the checklist. 

This is a known problem which I have no solution. I have tried rounding the GPS location, changing the name... the matching happening at the import is a blackbox and I don't know why it's not working.
Solution: [Edit location of the checklist and merge to the hotspot](https://support.ebird.org/en/support/solutions/articles/48000850891-choosing-and-managing-locations-in-ebird#anchorMergeLocation). The [Zoziologie chrome extension](https://github.com/Zoziologie/Zoziologie-Chrome-Extension) adds a link to the  mylocation page directly from the checklist which can be useful to edit multiple checklists at the same time.

## Make multiple checklist "ready-for-export"

A manual checking of each checklists is highly recommended! In particular, adding observer number to make the checklist from "historical" to "traveling/stationary" is making a huge difference in its impact to model species distributions. 
However, in some case, you might have good reasons to want to do this "ready for export" for all checklists. In this case, you need to enter the following command in the [browser console](https://www.google.com/search?q=open+browser+console):

```js
app.$children[0].forms.forEach((card) => {card.exportable = true;});
```

## German tutorial

A nice demonstration of how to use biolovision2eBird made by [@lukassobotta6257](https://www.youtube.com/@lukassobotta6257)

[![image](https://github.com/user-attachments/assets/7e30e56e-4ea2-40f1-9f07-f901e9f48ef5)](https://www.youtube.com/watch?v=d9JmbH7uVBE)
