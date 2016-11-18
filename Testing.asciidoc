## Data-driven testing via indextest.txt ##

Any changes, extensions, patches and bug fixes made to SolrMarc should be accompanied by one or more automated tests to ensure that the desired results are produced, and that subsequent changes do not inadvertently break that functionality.  One easy way to create such tests is through the data-driven test class ParameterizedIndexTest.

The data defining each test and the expected results for that test are in a file called indextest.txt that lives in the test/data folder.  The tests are run via an ant target "test" which reads the indextest.txt file in the test/data directory and extracts the test data for each defined test.  Then for each test it builds a MultiValuedIndexer object, reads the specified test MARC record, runs that indexer on that record and compares the result produced to the expected value.

Steps:

  1. Clone the SolrMarc project locally.
  1. Make sure the existing tests run by the command:  `ant test`
  1. Add set of lines to the indextest.txt file in the test/data folder.  

You can use any of the test data provided in the SolrMarc project, or provide your own.

Each set of lines specifies the index specification to test, the record to use for the test, an optional set of additional properties for the MarcReader, and the expected results (which must be the last value in the set)

For example:

    record: u60.mrc
    indexSpec: 999i
    expect: X000872036|X000872037

This example will pass the index specification "999i" to the parser to build a MultiValuedIndexer object, then read the MARC record file u60.mrc, and extract the first record from that file.  That record is the passed to the indexer object which (in this case) extracts the two values for the 999i subfield and compares that against the expected result.
  
The MarcReader that is created will use the following settings by default:
    
    marc.to_utf_8 = true
    marc.permissive = true
    marc.default_encoding = MARC8
    marc.include_errors = true

If you want to define additional properties in your test, add a line to the test specification like the following :

    readerProps: marc.default_encoding = UTF-8, marc.unicode_normalize=C 

If you want to use a test record that is _not_ the first one in the specified MARC record file, merely append the desired record id to the `record:` specification thusly:

    record: specTestRecs.mrc(u8)

which will read the file `specTestRecs.mrc` and scan forward through the file until it finds the record with id `u8`

Similarly rather than directly giving the indexSpec that is to be tested you can reference an existing index properties file, and specify which field definition therein should be used for the test.  This can be useful in cases where the index specification refers to a translation map that is defined elsewhere within that index specification file.

    indexSpec: oclc_pattern_map_test.properties(oclc_num)

which will process the entire index specification file `oclc_pattern_map_test.properties` and use the field definition `oclc_num` to run the test.

Lastly the expected results are specified all on one line.  If the test should return multiple values, they should be listed separated by the vertical bar character "|" .  By default the test merely expects the set of values returned to match those specified in any order.  If order is important, then you can place the special string `*ordered*` at the start of the expected value as shown in the following example:

    #32 test sorted results
    record: demoRecs.mrc(u6867336)
    indexSpec: 650a, sort(str, asc)
    expected:*ordered*Battles|Families|Northmen|Vikings

Not even though this test returns four values, the `*ordered*` specification only occurs once at the start.

Run the tests with the ant "test" target. Two ways you can do this:
     From the command line, from the top level directory of the SolrMarc project, type
 `ant test`
     From your IDE, run the ant test target in the top level build.xml ant file.

The JUnit code that is used for these tests is org.solrmarc.test.ParameterizedIndexTest.