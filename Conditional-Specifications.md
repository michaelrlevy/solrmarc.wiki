One of the new features of this version of SolrMarc is conditional specifications, which specify that a particular value should only be included in the specified field of the Solr index if the provided condition evaluates as true.  This allows the creation of more complex index specifications that previously would have required a custom indexing method to implement.

The syntax for a conditional specification is to have a field based specification followed by a question mark followed by a conditional expression.  The expression can test the either of the indicator values of a data field ( `ind1` or `ind2` ) or a subfield value of a data field or test a specific character (or range of characters) for a control field.  The operation can be one of the following:  `==`, `!=`, `matches`, `contains`, `startsWith` or `endsWith`.

    upc_text = 024a ? (ind1 == 1)
    lc_call_number = 999a ? ($w == "LC")
    recordings_and_scores_facet =  000[6] ? ([6] matches "[cdj]")

You can also combine several conditions using the boolean operators:  `&&` (for AND) and `||` (for OR)

    publication_date = 264c ? (ind2 == 1 || ind2 == 4)
    subject_facet = 600[a-z] ? (ind2 != 7 || (ind2 == 7 && $2 matches "fast|lcsh|tgn|aat"))
    music_catagory_facet = 999a[0-1] ?($a matches "M.*" & $w = "LC")

The condition can also reference a different data field or control field in the same record.

    journal_title_sort_facet = 245ab ? (000[7] == 's' )

this adds the contents of the `245 a` and `b` subfields only if the record is a journal (as indicated by character position 7 of the leader being the letter 's')

    video_runtime = 008[18-20] ? (000[6] == "g" && [33] == 'v' && [18-20] matches "[ 0-9][ 0-9][0-9]")

This will check whether an item is a video (with character 6 of the leader being "g" and position 33 of field 008 being 'v') if it is, it will check characters 18 through 20 of field 008, and if they are numeric, extract the value as the runtime of the video.

Note that the following specification only applies the condition to the second field specification:

     publication_date = 260c:264c ? (ind2 == 1 || ind2 == 4)

If you want the same conditional expression to be applied to several field specifications, you can group the field specifications inside curly braces followed by the conditional expression.

     subject_text = {600[a-z]:650[a-z]}?(ind2!=7||(ind2 == 7 && $2 matches "fast|lcsh|tgn|aat"))

this checks whether a given subject corresponds to a desired subject classification scheme.

Let's say now you would like to creates a field that contains the 7th character of the leader, but only if 852$b is "ebook"

     test_string1 = 000[6]?(852 $b matches "ebook")

However, you really want that field to contain a human friendly string. You can apply a map in the normal way:

     test_string2 = 000[6]?(852 $b matches "ebook"), (map.format) 

So that if you have this format mapping:

     map.format.t = Manuscript language material

The result for a field where 852$b is "ebook" and the 7th leader character is "t" will be that test_string2 will be populated with "Manuscript language material"
