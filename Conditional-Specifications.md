One of the new features of this version of SolrMarc is conditional specifications, which specify that a particular value should only be included in the specified field of the Solr index if the provided condition evaluates as true.  This allows the creation of more complex index specifications that previously would have required a custom indexing method to implement.

The syntax for a conditional specification is to have a field based specification followed by a question mark followed by a conditional expression.  

    upc_text = 024a ? (ind1 == 1)

The expression can test the either of the indicator values of a data field ( `ind1` or `ind2` ) or a subfield value of a data field or test a specific character (or range of characters) for a control field.  The operation can be one of the following:  ==, !=, matches, contains, startsWith or endsWith.

You can also combine several conditions using the boolean operators:  && (for AND) and || (for OR)

    publication_date = 260c:264c ? (ind2 == 1 || ind2 == 4)
    lc_call_number = 999a ? ($w == "LC")

