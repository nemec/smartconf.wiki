# Custom sources that are available for use:

Feel free to add your own.

* XmlStreamConfigurationSource (built-in to smartconf): Allows loading configs from a stream with an [XmlSerializer](http://msdn.microsoft.com/en-us/library/system.xml.serialization.xmlserializer.aspx)
* XmlFileConfigurationSource (built-in to smartconf): Allows loading config files from disk using an [XmlSerializer](http://msdn.microsoft.com/en-us/library/system.xml.serialization.xmlserializer.aspx)
* [CommandLineConfigurationSource](https://github.com/nemec/smartconf.sources/tree/master/CommandLine): Parse the command line arguments to a program using the [CommandLine](https://github.com/gsscoder/commandline) library and merge them into the smartconf pipeline.