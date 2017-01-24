### Defining Custom Methods

The previous version of SolrMarc provided several pre-defined custom indexing methods that are described on [this Wiki page](https://github.com/solrmarc/solrmarc/wiki/Predefined-Custom-Methods)

It also allowed users to create their own custom indexing methods, and reference them in their index specification.   However the way such methods needed to be created made them a little cumbersome and convoluted to create.  You either needed to create a new class that extended the class SolrIndexer, containing _all_ of your custom methods, and then use the complicated ant-based build system to generate a local project that could then compile this custom class, or you needed to create a separate project containing your custom methods, and compile them into a stand-alone Java jar library and then reference this jar in your config.properties file.   

Consequently many users instead decided to rely on the custom indexing scripts written in the Java-like scripting language: Beanshell, which worked, but such methods are somewhat harder to debug, and are also somewhat slower than compiled Java code would be.   

### The New Way
This new version of SolrMarc adds a new, easy way of adding custom indexing methods that can then be referenced in your index specification.  You simply create a java source file for a class that contains one or more public methods that accept a org.marc4j.marc.Record object as a parameter, plus zero or more String objects as parameters, and that returns a String or a Collection&lt;String&gt;   For instance, create a file named MyCustomClass.java like this:
     
     import java.util.Collection;
     import java.util.ArrayList;
     import org.marc4j.marc.Record;
     import org.marc4j.marc.VariableField;

     public class MyCustomClass
     {
         public Collection<String> getFieldMatchingPattern(org.marc4j.marc.Record record, String pattern)
         {
              Collection<String> result = new ArrayList<String>();
              List<VariableField> matches = record.find(pattern);         
              for (VariableField vf : matches)
              {
                  result.add(vf.toString());
              }
          }
      }

and then simply place that file in the index_java/src directory for your installation.   All java source files found there will be compiled dynamically when SolrMarc is run, and the resulting class files will be added to the program's classpath for use in that run of SolrMarc.

Note: To use this new feature which dynamically compiles custom indexing methods, you _must_ have a Java Development Kit(JDK) installed, not just the usual Java Runtime Environment(JRE).  If you do not have a JDK, you'll receive an error message stating:

     Java environment at JAVA_HOME = /directory/containing/java  does not have a Java compiler.
     Any custom mixin routines will not be compiled and will not be available.

One way to determine whether you have a JDK installed is to type type command: `javac -version`

### Using Custom Index Methods

This above method could then be referenced in the index specification as follows:

     field_match = custom(MyCustomClass), getFieldMatchingPattern("[Jj]efferson")

which would add a Solr field named `field_match` containing the entire MARC field, if the MARC field contains either `Jefferson` or `jefferson`

You can also have multiple different index specifications for different fields that use the same custom indexing method and merely invoke it with different parameters.

Additionally if there is no other custom indexing method with the same name, you can omit the class name after the `custom` keyword:

     field_match = custom, getFieldMatchingPattern("[Jj]efferson")

Furthermore if the name of the custom indexing method starts with the letters `get` or `extract` you can further shorten the way in which you reference it as follows:

     field_match = getFieldMatchingPattern("[Jj]efferson")

     
### Creating Custom Mapping Methods

Similar to the above, you can also create a custom mapping method, which could be used to "map" data that had already been extracted through some other method.  The custom mapping method _must_ accept a Collection&lt;String&gt; as the first parameter, followed by zero or more String objects as parameters, and _must_ return a Collection&lt;String&gt;.

     import java.util.Collection;
     import java.util.ArrayList;
     import org.marc4j.marc.Record;
     import org.marc4j.marc.VariableField;

     public class MyCustomClass
     {
         public Collection<String> mapFieldMatchingPattern(Collection<String> extractedValues, 
                                                           String pattern, String replace)
         {
              Collection<String> result = new ArrayList<String>();
              for (String value : extractedValues)
              {
                  String newValue = value.replaceAll(pattern, replace);
                  if (!newValue.equals(value))
                  {
                      result.add(newValue);
                  }
              }
          }
      }

Note that you can define more than one custom index method and/or more than one custom mapping method in the same class.   All of the public index methods and public mapping methods will be made available for use when the class containing them is compiled.

### Using Custom Mapping Methods

This above method could then be referenced in the index specification as follows:

     field_match = 100a, custom_map(MyCustomClass, mapFieldMatchingPattern("[Jj]efferson", "JEFFERSON"))

which would add a Solr field named `field_match` containing the entire MARC field, if the MARC field contains either `Jefferson` or `jefferson`
