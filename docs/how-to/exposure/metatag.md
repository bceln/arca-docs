# Metatags

The [Metatag module](https://www.drupal.org/project/metatag) and its various submodules produce HTML tags that tell search engines and other automated systems what your site is about, and how to deal with it.

This is important for search engine optimization, Google Scholar harvesting, automatic page previews in social sharing, and other functions.

While it mostly works out of the box, you need to do some configuration to customize its actions.

## Search engine customization

Search engines look for various meta tags that allow them to more readily classify your content. Make sure that the various fields in your Global (`admin/config/search/metatag/global`) and Content (`admin/config/search/metatag/node`) configurations are populated with the appropriate tokens. 

If a field is empty and you want it populated, click the "Browse available tokens" link near the top of the page to get a list of tokens and their meanings, which you can paste into a given field.

## Google Scholar

In both the "Global" (`admin/config/search/metatag/global`) and "Content" sections (/admin/config/search/metatag/node), make sure the "Citation PDF URL" option is toggled ON.

Your Google Scholar fields should be pre-populated, but they should look like this:

| Title                        | [node:title]                                               |
|------------------------------|------------------------------------------------------------|
| Author                       | [islandoratokens:agent_author]                             |
| Publication date             | [node:field_origin_information:0:entity:field_date_issued] |
| Jounral title                | [node:field_publication_volume_title]                      |
| ISSN                         | [node:field_issn]                                          |
| ISBN                         | [node:field_isbn]                                          |
| Volume                       | [node:field_publication_number]                            |
| Issue                        | [node:field_publication_number]                            |
| First page                   | [node:field_extent_first_page]                             |
| Last page                    | [node:field_extent_last_page]                              |
| Dissertation institution     | [node:field_institution]                                   |
| Technical report institution | [node:field_institution]                                   |
| Technical report number      | [node:field_publication_number]                            |
| PDF URL                      | [islandoratokens:pdf_url]                                  |

