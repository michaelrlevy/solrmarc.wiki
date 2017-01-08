## Introduction ##

In the previous version of SolrMarc, there were quite a number of pre-defined custom methods to handle common indexing tasks that were more complex than could be handled in a field-based indexing specification.   Nearly all of those methods can now be easily handled using the new, more powerful index specification, however for backwards compatibility purposes, these methods have been re-created for this new version of SolrMarc.   In most cases the new implementation merely uses a carefully crafted field-based index specification to construct an Indexer object that performs the same indexing task as the original version.  This page lists some of the pre-defined indexing routines included for backwards-compatibility sake along with a short description of what each of them does, plus a representation of how the same task can be accomplished via a field-based index specification.  For more details on how to call these functions, see the [IndexProperties](IndexProperties.md) page.

The rest of this page was copied from the previous version, it needs some work

If the type of processing you need is not available, you may write your own custom indexing method ([WritingCustomMethods](WritingCustomMethods.md)) or a custom indexing script ([WritingCustomScripts](WritingCustomScripts.md)).

This page may get out of date - the most complete information can be found in the javadocs (once we have them all written) or in the source code.

# Pre-Defined Custom Indexing Methods #

**getAllSubfields(fieldSpec, separator)**:
> operates similarly to the standard indexing specification, but it provides a little more power. If your author field specification was as follows:

> `author_person_search = 100abcdefghijklmnopqrstuvwxyz:700abcdefghijklmnopqrstuvwxyz`

> You could shorten it and make it easier to read thusly:

> `author_person_search = custom, getAllSubfields(100:700,  " ")`

> Or, if you needed to be sure that only alphabetic subfields would be included:

> ` author_person_search = custom, getAllSubfields(100[a-z]:700[a-z],  " ") `

> This method is now entirely unnecessary.  To implement the two examples above you can do the following (respectively):

> ` author_person_search = 100:700

> ` author_person_search = 100[a-z]:700[a-z]

> Or if you need something other than the default subfield seperator of " " 

> ` author_person_search = 100[a-z]:700[a-z], join(" : ")

**getAllAlphaSubfields(fieldSpec)**:
> For _each_ occurrence of a MARC field in the `fieldSpec` list, concatenate all alphabetic subfield contents, using a space separator.

> `title_full_display = custom, getAllAlphaSubfields(245)`

> For each MARC 245 field, concatenate all alphabetic subfield values, then add a field named full\_title\_display to the Solr document with the concatenated value.

> Similarly this method is also mostly unnecessary. To implement the example above you can do the following:

> `title_full_display = 245[a-z]`

> It is possible that with a long list of fields from which you want all alphabetic subfields, this method _could_ be more concise, than the direct field specification.  

**getAllAlphaSubfields(fieldSpec, first|join|all)**:
> As above, but using "first" "join" or "all" to indicate handling of multiple occurrences of field values

> `title_uniform_display = custom, getAllAlphaSubfields(130:240, first)`

> If the MARC record has a 130 field, concatenate all alphabetic subfield values, then add a field named title\_uniform\_display to the Solr document with the concatenated value.  If there is no 130 field in the MARC record, look for a 240 field, concatenate all alphabetic subfield values, then add a field named title\_uniform\_display to the Solr document with the concatenated value.
> "join" - all the values indicated by the !fieldSpec will be concatenated into a single value.
> "all" - each value indicated by the fieldSpec will be a separate field in the Solr document.

> This method simply should not be used any more. Since even custom methods allow the use of the `first` modifier, even if you decide that `getAllAlphaSubfields` more concisely expresses what you want, you can add the `first` operator to that:

> `title_uniform_display = custom, getAllAlphaSubfields(130:240), first`

> `title_uniform_display = 130[a-z]:240[a-z], first)`

**getAllAlphaExcept(fieldSpec)**:
> For _each_ occurrence of a MARC field in the `fieldSpec` list, concatenate the alphabetic subfield contents _except_ the ones specified, using a space separator.

> `geographic_search = custom, getAllAlphaExcept(651vxyz:691vxyz)`

> For each MARC 651 and 691 field, concatenate all the subfields from a to u, in order of occurrence, and add a field to the Solr document named geographic\_search with the concatenated value.
> Currently, the !fieldSpec may be one or more letters: it will not recognize regular expressions and it will include all alpha if there are no subfields specified.

> Since direct field specifications now support regular expressions for the subfield specification, this method is no longer needed.  To implement the example above you can use the complement character class character to specify the subfields you _don't want_:

> `geographic_search = 651[^vxyz0-9]:691[^vxyz0-9]`

**getAllSearchableFields(lowerBound, upperBound)**:
> retrieves the contents of all fields/subfields where the field tag is greater or equal to the lower bound parameter, and less than the upper bound parameter. This is useful for grabbing all data from all fields to put into a default, catch-all search field.  Usually you would want to specify 100 as the lower bound and 900 as the upper bound thusly:

> `marc_text = custom, getAllSearchableFields(100, 900)`

> There is not yet a simple direct field specification that can express what this method achieves. However the following method should be used, since this method returns one single String consisting of all the matching fields concatenated together, its possible that a phrase search will return an erroneous match across fields.

**getAllSearchableFieldsAsSet(lowerBound, upperBound)**:
> retrieves the contents of all fields/subfields where the field tag is greater or equal to the lower bound parameter, and less than the upper bound parameter. This is useful for grabbing all data from all fields to put into a default, catch-all search field.  Usually you would want to specify 100 as the lower bound and 900 as the upper bound thusly:

> `marc_text = custom, getAllSearchableFields(100, 900)`

> There is not yet a simple direct field specification that can express what this method achieves.  So this method is still useful and needed.

**getEra**:
> gets the era field values from 045a, which contains a coded time period (see http://www.loc.gov/marc/bibliographic/bd045.html ).  When combined with a translation map provided by the SolrMarc code, values are end-user friendly.  For example:
> > `composition_era_facet = custom, getEra, composition_era_map.properties`

> This method is reads the era specification values and interpolates between them it is still useful and needed.  However it is *not implemented* in new SolrMarc's backward compatibility class SolrIndexer.  It is available in a downloadable java file that can be placed in the index_java directory.

**getFullTextUrls**:

> gets the URLs for the full text of a resource described by the MARC record.
> For each MARC 856 field,
> > if the second indicator is 0, _each_ subfield u is added to the Solr document.
> > if the second indicator is 2, no value is added to the Solr document.
> > otherwise, subfields 3 and z are examined.  If _none_ of the following text is present, then subfield u is added to the Solr document
      * abstract
      * description
      * sample text
      * table of contents
> > `url_fulltext = custom, getFullTextUrls`

**getLinkedField(fieldSpec)**:

> allows you to retrieve the linked original-language version of a given field, if such an original language version exists, a 880 field. For example, items that are originally in Chinese, Japanese, Korean, Arabic, Hebrew, or Russian, the cataloger usually transliterates the title and author fields from their original language into a latin-alphabet, phonic representation of the original title or author string, placing the original title or author in a 880 field with a tag indicating that that entry is linked to the transliterated title or author string in the main body of the MARC record.  For the example record below, if you wanted to extract the original version of the title, you could use the following specification:

> `linked_title_display = custom, getLinkedField(245abc)`

> This method simply should not be used any more. Since the new index specification language supports prefixing a field specification with the special characters "LNK" which specifies that the original language version of the specified field should be used:

> `linked_title_display = LNK245abc`

**getLinkedFieldCombined(fieldSpec)**:
> operates similarly to `getLinkedField`, including not only the original language version of the specified field, but also the cataloger created transliterated version. This would be done for fields used for searching so that a user could search by title by specifying either the transliterated version or the original language version. For the example record, if you wanted to extract the original and the transliterated versions of the title, you could use the following specification:

> `title_text = custom, getLinkedFieldCombined(245a)`

> Which would extract `“紫禁城宮殿”` and “Zi jin cheng gong dian” for the field `title_text`.

> Similar to the getLinkedField method, this method simply should not be used any more. Since the new index specification language supports prefixing a field specification with the special characters "LNK" which specifies that the original language version of the specified field should be used:

> `linked_title_display = 245a:LNK245a`

**getSortableAuthor**:
> A sortable author value is added to the Solr document.  This value is a string containing the concatenated values of:
    1. the main entry author, if there is one (fields 100, 110 or 111)
> > 2. the main entry uniform title (240), if there is one - not including non-filing chars as noted in 2nd indicator of the 240
> > followed by
> > 3. the 245 title, not including non-filing chars as noted in ind 2 of the 245


> NOTE: in your Solr schema.xml file, you'll want to ensure this field has the desired properties.  Do you want sorting to be case sensitive?  Do you want it to normalize diacritics?  Do you want it to remove preceding or trailing whitespace?  You may want to use the alphaOnlySort field type provided in the standard Solr schema.xml file.

**getSupplUrls**:
> gets the URLs for the full text of a resource described by the MARC record.
> For each MARC 856 field,
> > if the second indicator is 0, no value is added to the Solr document.
> > if the second indicator is 2, _each_ subfield u is added to the Solr document.
> > otherwise, subfields 3 and z are examined.  If _any_ of the following text is present, then subfield u is added to the Solr document
      * abstract
      * description
      * sample text
      * table of contents
> > `url_suppl = custom, getSupplUrls`

**getTitle**:

> Create a Solr field containing the 245a (and 245b, if it exists, concatenated with a space between the two subfield values), with trailing punctuation removed.  Removed punctuation includes space, comma, slash, semicolon, colon, trailing period if it is preceded by at least three letters, and single square bracket characters if they are the start and/or end chars of the cleaned string

> This method simply should not be used any more. Since the new index specification language supports a rich set of query modifiers, it is simple to achieve what the above described results.

title = 245ab, clean

**getSortableTitle**:
> retrieves the value from the 245a subfield, and then strips off any "non-sorting characters" at the beginning of the string, according to the MARC records indicators at the head of the field.

> NOTE: in your Solr schema.xml file, you'll want to ensure this field has the desired properties.  Do you want sorting to be case sensitive?  Do you want it to normalize diacritics?  Do you want it to remove preceding or trailing whitespace?  You may want to use the alphaOnlySort field type provided in the standard Solr schema.xml file.

> This method simply should not be used any more. Since the new index specification language supports a rich set of query modifiers, it is simple to achieve what the above described results.

> `title_sort = 245a, clean, stripInd2, toLower, stripPunct, stripAccent`

> which can also be specified using the shortcut modifier `titleSortLower`

> `title_sort = 245a, titleSortLower`

**removeTrailingPunct(fieldSpec)**:
> creates a list of entries extracted from the fields/subfields specified by the `fieldSpec` parameter, and then post-processes all of the entries in the list to remove any trailing punctuation from the entries.  So if you were defining a index entry like this

> `title_display = 245a`

> but you were unhappy with the colons, commas, and slashes which appear on the entries that end up being stored in the index, you could change the index specification to be:

> `title_display = custom, removeTrailingPunct(245a)`

> The specific characters that are removed are: space, comma, slash, semicolon, colon, trailing period if it is preceded by at least three letters, and single square bracket characters if they are the start and/or end chars of the cleaned string.

> This method simply should not be used any more. Since the new index specification language supports a rich set of query modifiers, it is simple to achieve what the above described results.

> ` title_display = 245a, clean`