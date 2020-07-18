NcML-Java object binding allows you to read a NetCDF file directly to a Java object. To do so, you will need to [download and install NetCDF](https://www.unidata.ucar.edu/downloads/netcdf/) include one Maven dependency to your project:

```xml
<dependency>
  <groupId>hsousa.netcdf</groupId>
  <artifactId>ncml-io</artifactId>
  <version>0.1-SNAPSHOT</version>
</dependency>
```

There is no released version yet, so you will have to build it from the source -- just clone this project and run `mvn install`.

This dependency will provide you with all the classes and transitive dependencies to read and write NetCDF files. You will then need to generate the code to do the actual object binding. You could write the classes and annotations yourself but, trust me, you will want to generate them. Start from a sample of the file you would like to read. The generation requires an NcML header file, which can be generated from a complete file or a header file. To generate a header NcML from a file, run the following command:

```shell
ncdump -h -x your_file.nc > your_header.xml
```

Now you have an NcML header. You may want to adjust it, see [[Additional features]] if the classes don't match what you envisioned. Then generate the code. Currently there is no automated task to do that. To generate manually, add artifact ncml-schemagen as a dependency (I suggest in scope test) and use the following code (adjusting paths and names to your taste):

```java
URL schemaURL = new File("/path/to/my_file_header.xml").toURI().toURL(); // or however you wish
NCMLCodeGenerator generator = new NCMLCodeGenerator(schemaURL);
generator.setModelPackage("com.example");
generator.setRootGroupName("MyFile"); // the root group is anonymous, so give it a name
generator.generateSources(new File("src/main/java");
```

The default code generation will provide you with some pieces of data:

1. An annotated interface which corresponds to the header file. Any object that implements this interface can represent a file. If you choose so, a file can be read through a proxy that implements this interface, so that only the interface is required for interacting with NetCDF files.
2. A NetCDF wrapper object that wraps the netcdf-java library objects directly and implements the interface above. This allows for customization of the implementation, such as additional properties or methods.
3. A serializable value object. You can use this object to create NetCDF content from scratch.

Additional templates can be provided in order to generate more classes or any other type of file from the NcML header.

## Reading files

Once your classes are generated, you can read your file with two simple lines:

```java
NetcdfFile netcdf = NetcdfFiles.open("/path/to/my_file.nc"); // read-only
MyFile myFile = new MyFileWrapper(netcdf.getRootGroup());
// done! Now you can read any property, e.g.:
String someAttribute = myFile.getSomeAttribute();
ucar.ma2.Array someVariableValue = myFile.getSomeVariable().getValue(); // variable attributes are also available
```

Currently the `NetcdfWrapper` implementation of the interface allows you to only read the data. `NetcdfFile` allocates resources, so make sure to [close()](https://docs.oracle.com/javase/8/docs/api/java/io/Closeable.html#close--) it after usage. If you would like an object which you can also modify (mofications are not persisted to the file immediately) use the (TODO: link) `NetcdfReader` class:

```java
NetcdfReader<?> ncReader = new NetcdfReader<>(rootType);
MyFile myFile = ncReader.read(new File("/path/to/my_file.nc"), false);
```

Here, `myFile` is a proxy that implements the interface and holds any value that you change.

## Writing files

You can write a file from the `NetcdfWrapper` implementation, a proxy, or you may want to create an object from scratch in order to write it to a new file. For that, use the value object, named `MyFileVO` in this example. Then write any of the files with a `NetcdfWriter`:

```java
NetcdfWriter writer = new NetcdfWriter();
NetcdfFile file = writer.write(editedModel, new File("/path/to/my_other_file.nc");
```

That's it! No hassle, no need to learn how to manipulate NetCDF files. Check out [[Additional features]] for details on the generated classes, templates and more.