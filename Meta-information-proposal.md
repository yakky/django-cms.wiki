# django CMS Meta information proposal

The goal is to provide both a strategy that django CMS implements to handle meta information, and guidelines for developers to implement their own code into custom or third party application.

It's not possible to provide a definitive guide to Meta information (either targeted at SEO or at communication with other platforms) as the real implementation of the existing formats and specifications is subject to frequent changes, and most of the meta information are highly dependent on the communication strategies of the actual content they relate to.

This proposal defines general guidelines and outline the tools django CMS and its ecosystem will provide.

## Basic SEO

**Effective** SEO strategies require much more than publishing meta information, as SEO involves both human and machine readable content, in-page content structure, on-site and off-site optimisations.

django CMS can only provide tools and guidelines for machine readable content.

The basic items of a proper machine readable content factors are:

 * Page title (as in ``<title>`` tag content)
 * Page description
 * Page slug
 * Sitemap
 * Canonical URLs
 * Images naming and meta descriptors (``alt`` attribute)
 * Link management (especially the ``rel="nofollow"`` attribute)
 * Content redirection
 * Robots.txt file handling

### django CMS role

django CMS has direct control only over the first five items, the rest depending on other applications or project architectural decisions.

#### Page title

This must be completely customisable and language dependent; maximum recommended length is 70 characters.

#### Page description

This must be completely customisable and language dependent; maximum recommended length is 150 characters.

#### Sitemap

The sitemap should represent the complete content structure for the entire website project; sitemaps can be either common for all the languages in the website or different ones for each language.

#### Canonical URLs

Each page 