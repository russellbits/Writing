brother_dustfish_cosmetic_fixes.md

Now that we have installed the Graffiti-UI system, let's re-examine some elements on the site that have been affected:
1. The small image of the book in the top of the sidebar that opens a zoomed in version in a modal now shows a bevel around itself; likely because of a button effect from Graffiti UI. Remove those effects on that particular <button>
2. Links in the sidebar as well as the buttons should match/work around the hyperlink color in the text of the chapters.
3. The light/dark switch is no longer transparent against its background

Write a prompt that I can hand off to a Pi coding agent to build this as a single sub-directory project on a LAMP stack.


## Second round

Some more cosmetic changes:
1. On mobile: The Sidebar is pushed down on the screen (it looks like by) the Table of Contents tab. That tab should be absolutely positioned and be at a z-index so that it always appears at the top of the screen on the top layer and not scroll and not move other elements. The book cover on the sidebar when on mobile should be flush with the top of the screen
2. The "100% human written" ribbon is being slightly covered by the TOC tab. Simply make the text two sizes smaller, bold and move the ribbon 10px left and up.
3. Responsive sizes. The sidebar converts to cover mode around 1400px right now. Let's change that. It should convert based on the cover size (which is 900px x 1245px). At 900 and below, the sidebar should convert to "cover mode" and the image of the cover should be fit to the width of the screen (and still flush with the top).

## 4th round
Make the Table of Contents tab more of a trapezoid shape with the long end being at the top of the screen. When the tab is clicked on, it should appear to scroll down the page with the appearing table of contents until it is just offscreen on the bottom, leaving the table of contents modal overlay behind. When the user clicks anything on the table of contents overlay, it should slide back up to the top with the "Table of Contents" tab top flush with the top of the screen.