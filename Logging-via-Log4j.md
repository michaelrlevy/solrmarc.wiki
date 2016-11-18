SolrMarc uses log4j for logging as it is running. Rather than the usual practice of searching for the log4j.properties file in the Java classpath, SolrMarc will look in the directory or directories specified via the `-dir` command line argument.  

The simple_install_package.zip contains a usable version of the log4j.properties file.  That one will send the logging output to stdout only, but it contains a commented out definition that would also append the output to a rolling log file.

The logging level is set to DEBUG, in general for the classes of SolrMarc, but then most of the classes that actually do a significant amount of logging the log level is set to INFO.  This makes it easy to turn on debugging for a specific section.

    log4j.logger.org.solrmarc=DEBUG
    log4j.logger.org.solrmarc.index.extractor.impl.java.JavaValueExtractorUtils=INFO
    log4j.logger.org.solrmarc.index.utils.FastClasspathUtils=INFO
    log4j.logger.org.solrmarc.marc.MarcHandler=INFO
    log4j.logger.org.solrmarc.tools.PropertyUtils=INFO
    log4j.logger.org.solrmarc.index.mapping.impl.TranslationMappingFactory=INFO
    log4j.logger.org.solrmarc.driver.Indexer=INFO
    log4j.logger.org.solrmarc.driver.IndexDriver=INFO
    log4j.logger.org.solrmarc.driver.IndexerWorker=INFO
    log4j.logger.org.solrmarc.driver.ThreadedIndexer=INFO
    log4j.logger.org.solrmarc.driver.ChunkIndexerWorker=INFO
    log4j.logger.org.solrmarc.index.indexer.FullConditionalParser=INFO
    log4j.logger.org.solrmarc.index.indexer.VerboseSymbolFactory=INFO
    log4j.logger.org.apache=INFO
