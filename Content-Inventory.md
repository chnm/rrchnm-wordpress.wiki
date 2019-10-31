# Home

Most of the homepage content is hard-coded. Update requests should be brought to the theme designer. Below is the content that can be managed through the Wordpress dashboard.

**RRCHNM Events**

This content is the latest post in the "Events" category.

**News**

This content is the latest post in the "News" category.

**Featured Project**

This is a randomly selected page in the "Featured" category.

# Who We Are

This listing of past and present RRCHNM members uses the ["Who We Are" custom page template, `staff.php`](https://github.com/chnm/rrchnm-wordpress/blob/master/staff.php).

The introduction is the content of the "Who We Are" page, controlled by the default Wordpress editor. 

Each person on this page has a Wordpress user account and is organized using the User Tags plugin. [Read further documentation on managing individual users here.](https://github.com/chnm/rrchnm2016/wiki/User-Tagging)

The top-level filter headings on the left (division, role, position) are [hard-coded in the page template](https://github.com/chnm/rrchnm-wordpress/blob/master/staff.php#L24). The template then uses `get_terms([HEADING])` to [find and output the related user tags](https://github.com/chnm/rrchnm-wordpress/blob/master/staff.php#L24-L40).

The avatars on the right are displayed by using `get_term_by()` to find a filter term, passing it to  `get_objects_in_term()` to create an array of the found users, then outputting them using custom function [`rrchnm_staff_member()`](https://github.com/chnm/rrchnm-wordpress/blob/master/functions.php#L91-L117). Affiliate and alumni users are identified using User Tags. The following snippet demonstrates how the page template creates an array of affiliate IDs: 

```
<?php 
$affiliatedTerm = get_term_by('slug', 'affiliate', 'position');
$affiliateIDs = get_objects_in_term( $affiliatedTerm->term_id, 'position' ); 
?>
```

Each avatar links to Wordpress's `author.php` for its respective user.

## Individual Profile Pages

The profile page is controlled by the theme's [`author.php`](https://github.com/chnm/rrchnm-wordpress/blob/master/author.php). Here is a listing of user data and the plugins that power them:

* Avatar: Cimy User Extra Fields
* Job Title: Cimy User Extra Fields
* Description: Default Wordpress user field
* Projects: Co-Authors Plus

# What We Do

This page uses the ["What We Do" custom page template, `projects.php`](https://github.com/chnm/rrchnm-wordpress/blob/master/staff.php).

The introduction is the content of the "What We Do" page, controlled by the default Wordpress editor. 

[The filters on the left are a list of the child categories of the "Projects" category](https://github.com/chnm/rrchnm-wordpress/blob/master/projects.php#L3-L9). Each of the headings is a second-level child of "Projects", and the individual filters are third-level children.

The projects on the right are organized with featured projects up top and the rest listed below. Featured projects are identified using the "featured" category. The project images are associated with the pages via the `post_thumbnail()` functionality. The descriptions are custom meta fields dedicated to providing succinct project descriptions to be used in similar listings.

Each project exists as its own page. [Read further documentation on managing individual project pages here.](https://github.com/chnm/rrchnm2016/wiki/Populating-Project-Pages)

# Work With Us

All of this page's content can be managed from the Wordpress dashboard, but requires some HTML knowledge to update. It should consist of full-width introductory paragraph, button linking to a contact form, and then two columns of institutions that have worked with RRCHNM. The markup for adding an institution is as follows:

```
<span class="entity">Collaborator name</span><span class="project"><a href="[Collaborator link if applicable]">Project name</a></span>
```

# Our Story

The pages listed in the "Our Story" left navigation are organized via a Wordpress menu. To access it, go to "Appearance > Menus". Look for the dropdown menu reading "Select a menu to edit:" and find the "About Us" menu.

# Collaborate with RRCHNM

This is a page that contains an introduction managed through the page interface, as well as a shortcode that embeds a form created with the "Contact Form 7" Wordpress plugin. To edit the form, go to "Contact > Contact Forms" and edit "Work With Us".