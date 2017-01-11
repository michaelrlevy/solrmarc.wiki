The previous version of SolrMarc supported a couple of specification modifier operators, `first`, `join`, `all`, and the special purpose operator `deleteRecordIfFieldEmpty`   This new version adds many more specification modifiers.  They are listed below with a description of what they do:

The first set of specification modifier operators are only applicable to field-based specifications.  
         join(" : ")  -  Join all specified subfields of a given field in a single Solr 
                         field, using the provided string as a separator between each 
                         subfield.  If more than one subfield code is specified then 
                         this is the default operation, with a single space as the default 
                         separator string.
         
         separate  -     For each specified subfield of a given field, generate a separate
                         Solr field.  If only a single subfield is specified, then this is
                         the default operation.                

         substring(start, end) - After extracting data from the specified subfield(s) 
                         extract a substring of the result from offset 'start' to offset
                         'end-1'.

         untrimmed -     As each specified subfield is extracted, _do not_ strip off 
                         leading and trailing spaces. The default is to always strip off 
                         leading and trailing spaces.

         cleanEnd  -     After all specified subfields are joined together, strip off 
                         trailing punctuation from the result.

         cleanEach -     For each specified subfield strip off trailing punctuation, 
                         before joining the subfields together.

         stripAccent -   Strip all accent marks of all characters in the specified 
                         subfield(s) as they are built into a Solr field.

         stripPunct -    Strip all punctuation characters from the specified subfield(s) 
                         replacing them with the space character.  Then collapse multiple 
                         consecutive spaces to one space.

         stripInd2 -     If the value of indicator 2 of the field is a digit greater than
                         zero, strip off that many characters from the $a subfield as it
                         is added to the Solr field.  This removes so-called "non-filing" 
                         characters that shouldn't be used for sorting the item, 
                         removing, for instance, words such as "The " or "A " 

         toUpper -       Change all alphabetic characters to their uppercase version.

         toLower -       Change all alphabetic characters to their lowercase version.

         toTitleCase -   Change the generated field to be "Title Case" where the initial 
                         letter of each word is changed to uppercase.  Note: this operator
                         _will_ capitalize words such as "the", "and" and "of".

         titleSortUpper - Shorthand equivalent of specifying the modifiers:  stripPunct, 
                          stripInd2, stripAccent, cleanEach, cleanEnd, toUpper

         titleSortLower - Shorthand equivalent of specifying the modifiers:  stripPunct, 
                          stripInd2, stripAccent, cleanEach, cleanEnd, toLower

         format("format string") - A powerful method for specifying exactly how the 
                          specified subfields of the field being processed should be 
                          formatted.  The details of the format string will added at a 
                          later date, but an example is:
                          url_display = 856uz, format("$u|$z")
                          

The second set of specification modifier operators are applicable to custom method specification as well as field-based specifications.

         unique -    If multiple, identical fields are generated, delete the duplicate 
                     entries, sending only the unique values to Solr.  Note for field-
                     based specifications this modifier is treated as the default value.
         
         notunique - If multiple identical fields are generated, keep them all and send 
                     all of them to Solr. This would be useful for field-based 
                     specifications where "unique" is the default.

         first -     If multiple fields are generated, only use the first one to create a 
                     field for Solr. This is useful when the Solr field being constructed 
                     is not multi-valued.

         notfirst - If multiple fields are generated, delete the first one and use the 
                    rest to create a fields for Solr. 

         all -      If multiple fields are generated send them all to Solr.  This is the 
                    default operation.  This modifier is only supported for backwards-
                    compatibility purposes.  

         sort(num, asc) -    Sort all of the fields that are generated in ascending order 
                             numerically.
         
         sort(str, desc) -   Sort all of the fields that are generated in descending order 
                             alphabetically.
         
         sort(length, asc) - Sort all of the fields that are generated in ascending order
                             based on the length of the field.

         DeleteRecordIfFieldEmpty - Special purpose operator.  If the specification 
                                    generates no fields for the current record, then 
                                    cause the record to be deleted. 

Some of the above operators have mutually exclusive meanings of each other, so consequently only one such operator can be used on a given index specification.

