The Parent theme supports 3 locations for its menus: **Primary Menu**, **Footer Menu** and **Secondary Menu**.    

Typically, WordPress allows 1 menu per theme location so that you will see the same 'main' menu in the Primary Location and the same Footer Menu on each page you visit.

If you look at the screenshot of our homepage below, please notice 2 sections: (**A**) represents the **Primary Menu** and (**B**) represents the **Footer Menu**. 

![Homepage Menu Sections](https://snag.gy/6oj3AN.jpg)
_SCREENSHOT A_

But what happens if certain sections or pages require their own, unique menus to occupy that space, how do you switch out one menu for another in a theme location that normally allows for a single menu to exist?

Section (**C**) in the screenshot above highlights a group of pages - sections - within the main site that each require their own menu to be used in the **Secondary Menu** location.

The screenshot below shows 2 such sections within the site, pages that belong to Barker Library and pages that belong to the Lewis Music Library. Each has a secondary menu (**C**) and notice how both menus are different.

![Baker and Lewis Sections](https://snag.gy/d503cV.jpg)
_SCREENSHOT B_

To understand the setup of a unique secondary menu, let's login and look at what needs to happen on the backend.

If you were to Edit the Barker page above, you would see some variation of the screenshot below (note: your WP Admin page might look different but all Meta Boxes are drag-and-droppable and can form any configuration you please.) 5 sections will be involved in the process of setting up a **secondary menu**, **A** - **E**.

![Barker WP-Admin](https://snag.gy/5dDwOM.jpg)
_SCREENSHOT C_

Firstly, in **Box A**, the Default Template must be selected.

Secondly, in **Box B**, the **Enable Menu Replacement** box must be checked, after which **Box C**, **DuoGeek** must be selected.

![DuoGeek Menu Manager](https://snag.gy/c416F8.jpg)
_SCREENSHOT D_

As seen in the screenshot above, we must enter the new menu name and a 'description.'

After clicking Save Location, we move on to **Appearance/Menus** in **Box D** of _SCREENSHOT C_ above.

![Menu](https://snag.gy/lZkR38.jpg)
_SCREENSHOT E_

By creating the **Barker Menu** in the **DuoGeek Menu Manager**, in the previous step, that menu now populates the dropdown in Step (**A**), which we now select. Step (**B**) involves standard menu creation whereby we add pages, posts, custom-links, etc., (in this case, it would just be pages) to the menu we are creating. And Step (**C**) we would just make sure the proper menu is selected, in this case, **Barker Menu**.

When we return to _SCREENSHOT C_, we move to the 2 dropdowns in Box (**B1**), and select **Secondary Menu**, in the top dropdown. In the bottom dropdown, **Select new menu**, we choose **Barker Menu**. 

The final step, in box (**E**), requires us to check the top box titled "This page has a Secondary Menu."

