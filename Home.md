# FireFeed

**Summary:** This is a project I'm currently working on that is nowhere near even beta.

**Purpose/Role:** Create a community-driven CMS package (like wordpress or drupal) that already implements the more common web services that other packages normally address solely(CMS, Blogs, Chat, Forums) and does so through independent modules that can be upgraded or edited in place, if needed.  The same mechanism that loads the primary application will be duplicated in another directory/init phase so that others can extend their sites without having to interfere with their site's primary logic.

The core modules currently reside in the 'elements' directory and those that extend the system through non-core modules or 'plug-ins' will be encouraged to do so in the 'modules' or 'extensions' directory (those don't exist yet).

Ultimately, I want the package to provide users with a networking and CMS site that encourages participation from many people and in many ways.  Any interest group or organization should be able to fire up a "FireFeed" site, get others to join it, and easily create content together that is accessible and attractive to the public while maintaining an independent social network service from any plain, old PHP hosting service with an SSL cert.  

The data is addressed using a simple, common-styled syntax and can be accessed through inclusion of php/data.php.

Primary index page for the site is html/index.html where the core modules will be loaded for the public according to site configuration.

I'll doc the file structures and module layouts soon.