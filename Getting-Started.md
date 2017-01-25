Currently Lyrics can be used by embedding it in your Java application, we will be adding more ways to use it in the future.


# Embedding in Java application


There are two ways of using Lyrics through your Java application:

## lyrics-core

    <dependency>
        <groupId>com.flipkart.rome</groupId>
        <artifactId>lyrics-core</artifactId>
        <version>LATEST</version>
    </dependency>

Using lyrics-core requires the creation of a `TypeModel` object which defines the java type to be constructed and a `java.io.File` object encapsulating the base target folder inside which the generated class will be placed according to the specified package.

Configurations are to be passed by constructing an object of `Tune` and passing it to the constructor of `Song`.

    Tune tune = new DefaultTune();
    
    Song song = new Song(tune);
    
    TypeModel type = new TypeModel(`Various parameters`);
    song.createType("Test", "com.lyrics", type, new File("file://path/to/target/folder"));


***


## lyrics-json

    <dependency>
        <groupId>com.flipkart.rome</groupId>
        <artifactId>lyrics-json</artifactId>
        <version>LATEST</version>
    </dependency>

Using lyrics-json requires a target folder and one or multiple source folders containing JSON files. Generated types are placed inside the target folder using the directory structure of the source folders as the package structure.

Configurations are to be passed by constructing an object of `Tune` and passing it to the constructor of `Lyrics`.

    Tune tune = new DefaultTune();
    
    Lyrics lyrics = new Lyrics(tune, new File("file://path/to/target/folder"));
    
    File[] sourceFolders = new File[] { a, b, c }
    lyrics.compose(false, sourceFolders);