Below is a list of available patterns and a brief description of each. You can view an example of each pattern [here](https://supertheme-v1.sandbox.wvu.edu/demo). In Edit Mode, each pattern contains additional instructions for use. For those not listed here, see the instructions when viewing in Edit Mode. 

## WVU Masthead

Each page is required to have a masthead. If you want to link to your college/unit, enter the name and URL in the gold bar above the search box. If you don't want this label, delete the default content/leave it blank. 

If you have an alternate wordmark for the masthead, upload your wordmark and label it with ```masthead-logo```. The masthead background color will automatically switch to blue, as this is the only color combination that will meet our accessibility guidelines.

## Nav

Each page is required to have a navigation bar. If you want to use dropdown menus, type in ```nav_dropdowns``` in the nav field in your site's custom data.

The nav now contains social media icons by default. In Edit Mode, simply enter the URL of each respective social media account you want to link to. If it the URL field has content in it, that icon will display. If not i.e. you delete the default content, the icon won’t show up. 

## Hero

There are two ways to use the Hero Unit. If you want to use a large background image, leave the photo region blank. The typography and layout will automatically adjust. To use your own background image, upload the image and label it with the page slug + ```hero-background```. So if your page is named "Home" you would label it ```home-hero-background.``` Otherwise keep the photo in the designated photo region.

## Admin Hero

This is if you have a site that is purely informational and/or don't have photos that meet our photo guidelines. Just enter a quick intro sentence and list relevant action items to the right.

## Lede Paragraph

This is meant to introduce content. Make it short and sweet. No links.

## Anytych

This creates 1-4 panels of the same type of content. If you want to have only one panel, just make sure the first panel has content and delete the content in the other panels. The layout will magically adjust to accommodate the number of active panels. Likewise, if you want content in the first two panels, leave the 3rd and 4th blank.

Use the single-panel anytych for other purposes e.g. to show a map or location. Put your map image in the image region and describe/link to your location in the content region.

Use the single-panel anytych as a general purpose content block by removing the photo and putting content in the content region. This could be useful for a general announcement or "Contact Us" pattern that doesn't require a photo.

## Advertisements

Loops through child pages and grabs a photo and short headline from each. Make sure each advert is using the "advertisement" template and label it with the name of the page you wish it to appear on. So if you wan the advertisment to display on a page titled "Home" label the advert with ```home```.

Note you can also add advertisements to the main content area or sidebar on a back page by using the Radius Snippet. Just enter this snippet: ```<r:partial name="so-custom-patterns/advertsAnywhere" />```

## Action Hero

The Action hero is meant as a call-out for a single action. Any secondary action can be listed in the postscript region.

## Backpage Body

Inserts a main body area and optional sidebar. See instructions in Edit Mode.

## Testimonial

Displays the latest profile e.g. the top child page under the root testimonial page.

## Featurettes

This works similar to the anytych, but is based on specifying a parent page ID in your page properties in the ```featurettes_id``` field. It will then loop through that page's children and pull the necessary info to create a pattern that looks like the anytych. If there are more than 4 children, the panels will be displayed in rows of 4.

## Super-Nav

This patterns has up to 7 columns for a super nav. Like the triptych, these panels are all optional. Note this will show up on every page. You probably only want to use it in one of the 3 "default_content" regions in your site settings.