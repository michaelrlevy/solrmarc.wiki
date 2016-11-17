### The Old Config Properties file
The previous versions of SolrMarc would be provided with a configuration properties file, and a file of MARC records as inputs.  The configuration file would: 
 - define specifics of how the MARC records being read should be pre-processed
 - define where locally defined custom methods could be found
 - define what directories should be searched for scripts and translations maps
 - define how to connect to the Solr index
 - define which other property file(s) contain the actual index specifications.  

While it was useful to have all of these definitions in one place, having multiple, slightly different configurations is cumbersome, and requires several near-duplicate configuration files. 

### Command line options 
For the sake of backwards-compatibility, this new version of SolrMarc can read and operate from the the same configuration property files.  However you can also specify each of those settings independently via command line arguments.  

     -reader_opts "file containing MARC Reader options"
     -dir  "directory to look in for scripts, mixins, and translation maps"
     -solrURL "URL of Remote Solr to use"
     -config "index specification file to use"

The "-reader_opts" option (or "-r" ) lists a file containing just the configuration options for the MarcReader such as: 
 -  marc.to_utf_8 = (true|false)
 -  marc.permissive = (true|false)
 -  marc.default_encoding = (UTF8|MARC8|BESTGUESS|...)

The "-dir" option can define one or more directories (separated by comma or semi-colon or vertical bar) where configuration information can be found.  The directories are searched in the order they are listed, and the first match is returned.  If this option is omitted, than it is set to be the location of the solrmarc_core jar file, and even if it is provided, the location of the solrmarc_core jar is appended as the last entry in the list of search directories.   

This list of directories is used to search:
 - for the reader_options file
 - for beanshell indexing scripts (in dir_in_list/index_script)
 - for translation maps (in dir_in_list/translation_maps)
 - for java source code to compile (in dir_in_list/index_java/src)
 - for jar files needed for custom indexing methods (in dir_in_list/lib_local)

The "-solrURL" option (or "-u" ) specifies the URL of the running Solr server to which records are to be sent.  The SolrInputDocuments records will be sent to the specified URL using the SolrJ library.   If you specify the special case string of "stdout" rather than sending the records to Solr, it will print out what would have been sent in a human-readable way.  If you specify the special case string of "devnull" it will perform all of the work of indexing the records, and building the SolrInputDocuments, and then throw them away.  The "devnull" mode might be useful for performance testing, or perhaps for debugging.

The "-config" option (or "-c" ) specifies the file (or files) that contain the index specifications to be used in indexing.  If multiple files are desired merely list them separated by commas.  The files will be processed in the order they appear in the option.  If a subsequent index specification file defines a index specification for the same field as appears in an earlier file, the earlier specification will be overridden and replaced.
