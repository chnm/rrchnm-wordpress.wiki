# Home

Most of the homepage content is hard-coded. Update requests should be brought to the theme designer. Below is the content that can be managed through the Wordpress dashboard.

**RRCHNM Events**

This content is the latest post in the "Events" category.

**News**

This content is the latest post in the "News" category.

**Featured Project**

This is a randomly selected page in the "Featured" category.

# Who We Are

The introduction is the content of the "Who We Are" page. Each person on this page has a Wordpress user account. The filters on the left are managed by the User Tags plugin. [Read further documentation on managing users here.](https://github.com/chnm/rrchnm2016/wiki/User-Tagging)

# What We Do

The introduction is the content of the "What We Do" page. Each project exists as its own page. The filters on the left are page categories. [Read further documentation on managing individual project pages here.](https://github.com/chnm/rrchnm2016/wiki/Populating-Project-Pages)

# Work With Us

All of this page's content can be managed from the Wordpress dashboard, but requires some HTML knowledge to update. It should consist of full-width introductory paragraph, button linking to a contact form, and then two columns of institutions that have worked with RRCHNM. The markup for adding an institution is as follows:

```
<span class="entity">Collaborator name</span><span class="project"><a href="[Collaborator link if applicable]">Project name</a></span>
```

# Our Story

The pages listed in the "Our Story" left navigation are organized via a Wordpress menu. To access it, go to "Appearance > Menus". Look for the dropdown menu reading "Select a menu to edit:" and find the "About Us" menu.

# Collaborate with RRCHNM

This is a page that contains an introduction managed through the page interface, as well as a shortcode that embeds a form created with the "Contact Form 7" Wordpress plugin. To edit the form, go to "Contact > Contact Forms" and edit "Work With Us".